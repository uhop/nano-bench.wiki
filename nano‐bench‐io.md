`nano-bench-io` benchmarks slow (ms-scale and up) functions one call per run &mdash;
no batching &mdash; so the run-to-run distribution and its tail stay visible. It
reports the bootstrap median confidence interval plus p90/p99 tail percentiles,
flags slow outliers, and shares the significance tests, histograms, JSON export,
and `--smoke` pre-flight with [nano-bench](nano‐bench).

Use it for I/O-bound and other slow operations where one call is directly
measurable and the tail is the story; use [nano-bench](nano‐bench) for
nanosecond-scale hot loops, where batching defeats timer resolution.

# Usage

```txt
$ npx nano-bench-io --help
Usage: nano-bench-io [options] <file> [methods...]

Benchmark slow (ms-scale) functions per run: distributions and tails, no
batching.

Arguments:
  file                         File to benchmark.
                               If "self", returns its file name to stdout and
                               exits
  methods                      function names to benchmark; omit to run all (one
                               name = baseline, no significance test)

Options:
  -V, --version                output the version number
  -w, --warmup <runs>          discarded warmup runs per function (omitted:
                               auto-detected; 0 disables detection) (default: 0)
  --min-runs <runs>            minimum measured runs per function (default: 10,
                               or 30 with --stable)
  -t, --budget <ms>            time budget per function in milliseconds
                               (default: 5000)
  -r, --runs <runs>            exact number of runs (overrides the stop policy)
  --stable <pct>               run until the median CI width is <= pct% of the
                               median at two checks in a row (overrides
                               --budget)
  --settle <pct>               run until every pair's median ratio CI shows a
                               difference of at least pct% or rules one out, at
                               two checks in a row (overrides --budget)
  --max-runs <runs>            hard cap on measured runs (default: 1000)
  --in-flight <n>              closed loop: keep n calls in flight for each load
                               phase
  --rate <r>                   open loop: start r calls per second, latency
                               counted from each call's intended start
  --phase <ms>                 load phase length in milliseconds (with
                               --in-flight or --rate) (default: 1000)
  --max-in-flight <n>          with --rate: calls allowed in flight; a call due
                               past it is dropped (default: 1000)
  --order <order>              run order: one run of each function per round, or
                               each function in turn (choices: "interleaved",
                               "sequential", default: "interleaved")
  --isolate                    measure each function in its own process
  --repeat <n>                 with --isolate: processes per function (default:
                               1)
  --gc <mode>                  force a garbage collection: once after warmup, or
                               before each run (choices: "none", "once", "each",
                               default: "none")
  --params <values>            comma-separated parameter values for a factory
                               export (overrides its params)
  -c, --command                treat the arguments as shell commands to
                               benchmark, not a module file
  --prepare <cmd>              shell command run (untimed) before every run in
                               command mode
  -M, --metrics                collect per-run system metrics (rusage; Linux
                               /proc for commands)
  --clusters                   split multimodal distributions into clusters
                               (dip-test gated)
  -e, --export <name>          name of the export (default: "default")
  -a, --alpha <alpha>          significance level (default: 0.05)
  --correction <method>        post-hoc multiple-comparison correction (choices:
                               "none", "holm", "bonferroni", default: "holm")
  -b, --bootstrap <bootstrap>  number of bootstrap samples (default: 1000)
  --seed <seed>                bootstrap RNG seed (32-bit integer; default:
                               random)
  --json <file>                write results to a JSON file
  --label <label>              free-form run label recorded in the JSON
  -H, --host                   record os.hostname() in the JSON
  --host-name <name>           record a custom machine name in the JSON
                               (overrides --host)
  -v, --verbose                show significance test statistics and critical
                               values
  --histogram                  show a distribution histogram per function
  --chart <type>               histogram orientation (choices: "columns",
                               "bars", default: "columns")
  --bins <bins>                histogram bin count (default: auto, scaled to
                               samples and terminal size)
  --no-emoji                   use ASCII fastest/slowest markers (F/S) instead
                               of emoji
  --smoke                      run each function once to verify the module, then
                               exit (non-zero on failure)
  --self                       print the file name to stdout and exit
  -h, --help                   display help for command
```

**Run policy** (per function; see **Run order** below for how it counts rounds):

- Default &mdash; keep running while runs &lt; `--min-runs` (10) _or_ elapsed &lt;
  `--budget` (5000 ms); capped by `--max-runs` (1000).
- `--runs` (`-r`) &mdash; an exact run count, overriding the stop policy.
- `--stable <pct>` &mdash; adaptive: run until the bootstrap CI on the median is
  &le; pct% of the median at two checks in a row. It checks every 10 runs from
  `--min-runs`, which defaults to 30 with `--stable`, and `--max-runs` caps it.
  Stopping on the first narrow CI picks runs that happened to cluster, so the
  reported CI would miss the true median more often than α says. With the floor
  and the second check, a 95% CI covered it in 90&ndash;96% of simulated runs. For the measurement, see
  [Stopping on a stable CI](https://github.com/uhop/nano-bench/blob/main/dev-docs/stable-stopping.md).
- `--settle <pct>` &mdash; stop on the question instead of on precision: keep
  running rounds until every pair of functions is settled against &plusmn;pct%
  at two checks in a row. A pair is settled when the CI of the ratio of its
  medians shows a difference of at least pct% either way, or shows that the
  difference is smaller than that. A `Settle:` block then gives each pair's
  verdict and ratio CI; when `--max-runs` stops the run first, a note names the
  pairs still open, which usually means their difference sits near the
  threshold. It needs two or more functions and interleaved order, and can't be
  combined with `--runs`, `--stable`, or `--isolate`. Each pair's CI uses
  `--alpha` on its own, without a correction for the number of pairs.
- `--gc` &mdash; force a garbage collection: `once` after warmup, or `each`
  before every run, after `prepare()` and outside the timed window. Not
  available with `-c`, where a collection in nano-bench-io would not reach the
  commands.
- `--warmup` (`-w`) &mdash; discarded warmup runs before measurement (fills
  caches, JIT, connections). When omitted, warmup is **auto-detected** after
  collection: a windowed rank screen drops leading runs that read
  significantly slower than the rest (capped at a quarter of the runs) and a
  note reports the count &mdash; pin it with `--warmup N` or keep everything
  with `--warmup 0`. An explicit flag always disables detection.

**Run order:**

- `--order interleaved` (the default) &mdash; each round runs every function
  once, rotating which goes first, so drift over a long run lands on every
  function alike. The stop policy counts rounds: `--runs`, `--min-runs`, and
  `--max-runs` are rounds, the budget is `--budget` times the number of
  functions for the whole loop, a `--stable` check passes only when every
  function meets the target, and `--warmup N` discards N rounds. Warmup
  detection still reads each function's own runs.
- `--order sequential` &mdash; each function's runs in turn, each with its own
  policy.
- `--isolate` &mdash; each function runs its whole policy in its own process, so
  no function's allocations or collections reach another, and `-M` metrics
  belong to that function's process alone. Every run is kept; warmup detection
  runs per process. Not available with `-c`, where every command already runs
  in its own process.
- `--repeat N` &mdash; with `--isolate`, N processes per function, started in
  `--order` order. With N above 1 the significance test compares per-process
  medians, and a line reports which function had the fastest median in each
  round of processes.

The remaining options behave exactly as in [nano-bench](nano‐bench).

# File format

The same module format as [nano-bench](nano‐bench) &mdash; an object of functions,
each taking `n` and looping. `nano-bench-io` always passes `n = 1` (one call is
directly measurable at ms scale, and batching would erase the per-run
distribution); keep the loop anyway so the same file works in every tool.

Additionally, the module may export `prepare()` / `teardown()` (named exports,
sync or async). They are awaited **untimed** around every run, warmup included
&mdash; use them to reset state so every run measures the same thing (drop a
cache, open a fresh connection, recreate a temp file):

```js
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

export const prepare = async () => {
  /* reset state before each run */
};

export default {
  fetchPage: async n => {
    for (let i = 0; i < n; ++i) await sleep(10);
  }
};
```

A [parameterized file](./nano‐bench#parameterized-files), a factory export plus `params`,
works here too: each value runs in its own process, and a `Scaling:` table closes the run.

# Load

By default each function runs one call at a time. To measure under load, pick one of two
loops:

- `--in-flight N` &mdash; a **closed loop**: N calls are always running, and each finished call
  starts the next one. Latency is each call's own duration. When the target slows down, the
  loop slows its own arrivals too, so slow periods get fewer samples than they deserve (the
  effect is called coordinated omission).
- `--rate R` &mdash; an **open loop**: a call starts every 1/R seconds, whether or not earlier
  calls have finished. Latency counts from when each call was _supposed_ to start, so a
  backlog shows up in the tail. The time from the actual start (the service time) is kept
  too. When `--max-in-flight` calls (default 1000) are still running, a call that falls due
  is dropped and counted instead.

Functions take turns in phases of `--phase` milliseconds (default 1000): each function gets
`--budget` / `--phase` phases, rotated round by round (`--order interleaved`) or in turn
(`--order sequential`). `--warmup N` discards the first N phases of each function.
`prepare()` and `teardown()` run around each phase, and `--gc each` collects before each
phase.

After the summary table, a `Load:` table shows the calls and calls per second each function
sustained; an open loop adds the dropped calls, the median service time, and the median
start lag of the harness itself. Calls in one phase share the load, so the significance test
compares per-phase medians. With two functions and too few phases for the test to reach
&alpha;, a note says so.

```bash
npx nano-bench-io api-bench.js --in-flight 8             # 8 calls in flight, 5 phases of 1 s
npx nano-bench-io api-bench.js --rate 200 -t 10000       # 200 calls/s, 10 phases each
```

Load can't be combined with `--runs`, `--min-runs`, `--max-runs`, `--stable`, `--settle`,
`--isolate`, or `-M`. Commands (`-c`) work under load.

# Command mode

`-c` / `--command` benchmarks whole commands instead of module functions &mdash;
hyperfine's niche, with nonparametric statistics and tail percentiles:

```bash
$ npx nano-bench-io -c 'node script.js' 'bun script.js'
$ npx nano-bench-io -c -w 2 --prepare 'sync' 'tar xf big.tar'
```

- Each command runs via the system shell; stdout/stderr are discarded (child
  output would garble the live table and skew timing).
- `--prepare <cmd>` runs untimed before every run &mdash; the canonical
  cold-cache recipe.
- A run **fails** when the child exits non-zero or dies by a signal:
  `--smoke` reports it per command; a measured run aborts with the error.
- Series are named by the command string; the JSON records
  `source: {commands}` and a `bodyHash` of the command text. All stop
  policies, percentiles, outlier notes, significance tests, and histograms
  work exactly as in module mode.

# System metrics

`-M` / `--metrics` collects per-run system metrics and prints their medians in
a second table; with `--json` the raw per-run readings are persisted too:

- **Module mode** &mdash; per-run `process.resourceUsage()` deltas: CPU user/sys
  time, minor/major page faults, voluntary/involuntary context switches.
  Works on Node, Bun, and Deno.
- **Command mode (Linux)** &mdash; `/proc/[pid]/{io,status}` of the
  **command's process tree**: peak RSS (max of any single process), logical
  and physical read/write bytes, and read/write syscall counts (summed over
  the tree). The wrapper shell that spawns the command is excluded &mdash; its
  readings never pass as the command's. Polling uses an adaptive backoff
  (every 1 ms for the command's first 100 ms, then 5 ms, then 25 ms past 3 s)
  and the last successful poll wins &mdash; a sliver of trailing activity can
  be missed, negligible for genuinely slow processes. A command living only a
  few ms typically yields no reading: a per-command note reports the capture
  count (`metrics captured in N of M runs`), and below half the runs the row
  is left blank rather than showing a fake median over a slow-run-biased
  minority. On other platforms command metrics are skipped with a note.

# Clusters

Latency distributions are often multimodal (fast path vs slow path, cache hit
vs miss) &mdash; one median then lies the same way one mean does. Every run set
is gated by **Hartigan-style dip test** (bootstrap-calibrated against the
uniform null, seeded): when it flags multimodality, a note suggests
`--clusters`, and `--clusters` splits the samples at the KDE density minima
(Gaussian kernel, Silverman bandwidth) and reports each cluster apart:

```txt
Clusters: mixed — 2 modes (heuristic; dip test p < 0.01)

╭───┬────────┬─────────┬─────────┬─────────┬─────────┬─────────╮
│ # │ weight │ median  │    +    │    −    │   min   │   max   │
╞═══╪════════╪═════════╪═════════╪═════════╪═════════╪═════════╡
│ 1 │    75% │  8.36ms │ +0.58ms │ −0.63ms │  7.48ms │  9.26ms │
├───┼────────┼─────────┼─────────┼─────────┼─────────┼─────────┤
│ 2 │    25% │ 30.35ms │ +0.17ms │ −0.17ms │ 30.15ms │ 30.56ms │
╰───┴────────┴─────────┴─────────┴─────────┴─────────┴─────────╯
```

The **mode count is a heuristic** &mdash; per-cluster medians, bootstrap CIs,
weights (the fast-path/slow-path split), and min/max bounds are reported for
you to confirm, never asserted as ground truth. The same gate and flag exist on
[nano-bench-compare](./nano‐bench‐compare) for saved runs.

# Output

While measuring, a progress bar under the table follows the stop policy: runs
done out of `--runs`, the slower of `--min-runs` and `--budget` by default, or
the latest CI width against the `--stable` target.

The summary table extends [nano-bench](nano‐bench)'s with `p90` / `p99` columns
and a `runs` column (batch is always 1). After the table:

- **Outlier notes** &mdash; slow-side outliers by modified z-score (&gt; 3.5):
  when all of them are the first runs, caching/warmup is suspected (consider
  `--warmup`); scattered slow runs suggest interference from other programs.
  Notes only &mdash; no sample is ever silently dropped.
- **Coarse-tail note** &mdash; below 100 runs, p99 lands on the few slowest runs;
  the note says so instead of letting the number over-promise.

Significance testing, histograms (`--histogram`), and JSON export (`--json`)
work exactly as in [nano-bench](nano‐bench); the results file records
`params.mode: "macro"` and per-series `reps: 1`, and
[nano-bench-compare](nano‐bench‐compare) reads it unchanged.

# Deno, Bun, etc.

Use `--self` to get the script path for running with alternative interpreters:

```bash
$ npx nano-bench-io benchmark.js
$ bun `npx nano-bench-io --self` benchmark.js
$ deno run -A `npx nano-bench-io --self` benchmark.js
```
