`nano-bench` benchmarks and compares multiple functions with bootstrap confidence intervals
and significance testing.

# Usage

```txt
$ npx nano-bench --help
Usage: nano-bench [options] <file> [methods...]

Benchmark and compare code.

Arguments:
  file                               File to benchmark.
                                     If "self", returns its file name to stdout
                                     and exits
  methods                            function names to benchmark; omit to run
                                     all (one name = baseline, no significance
                                     test)

Options:
  -V, --version                      output the version number
  -m, --ms <ms>                      measurement time in milliseconds (default:
                                     50)
  -i, --iterations <iterations>      measurement iterations (overrides --ms)
  --min-iterations <min-iterations>  minimum number of iterations (default: 1)
  -e, --export <name>                name of the export (default: "default")
  -a, --alpha <alpha>                significance level (default: 0.05)
  --correction <method>              post-hoc multiple-comparison correction
                                     (choices: "none", "holm", "bonferroni",
                                     default: "holm")
  -s, --samples <samples>            number of samples (default: 100)
  -p, --parallel <n>                 rounds of n concurrent calls, for
                                     asynchronous functions (-s counts rounds)
  --order <order>                    sample order: one sample of each function
                                     per round, or each function in turn
                                     (choices: "interleaved", "sequential",
                                     default: "interleaved")
  --isolate                          measure each function in its own process
  --repeat <n>                       with --isolate: processes per function
                                     (default: 1)
  --gc <mode>                        force a garbage collection: once before
                                     sampling, or before each sample (choices:
                                     "none", "once", "each", default: "none")
  --params <values>                  comma-separated parameter values for a
                                     factory export (overrides its params)
  -b, --bootstrap <bootstrap>        number of bootstrap samples (default: 1000)
  --seed <seed>                      bootstrap RNG seed (32-bit integer;
                                     default: random)
  --json <file>                      write results to a JSON file
  --label <label>                    free-form run label recorded in the JSON
  -H, --host                         record os.hostname() in the JSON
  --host-name <name>                 record a custom machine name in the JSON
                                     (overrides --host)
  -o, --observe                      emit User Timing marks at phase boundaries
                                     (PerformanceObserver/DevTools)
  -v, --verbose                      show significance test statistics and
                                     critical values
  --histogram                        show a distribution histogram per function
  --chart <type>                     histogram orientation (choices: "columns",
                                     "bars", default: "columns")
  --bins <bins>                      histogram bin count (default: auto, scaled
                                     to samples and terminal size)
  --no-emoji                         use ASCII fastest/slowest markers (F/S)
                                     instead of emoji
  --smoke                            run each function once to verify the
                                     module, then exit (non-zero on failure)
  --self                             print the file name to stdout and exit
  -h, --help                         display help for command
```

Name one or more functions after the file (the `[methods...]` argument) to
benchmark just those; omit them to run every function in the export. A single
name runs as a **baseline** &mdash; reported with no significance test.

Pass `--smoke` to validate a module before a long run: each selected function
is called once (`n = 1`) and reported ok/failed with a rough duration. The exit
code is non-zero if any function throws or rejects, and the tool exits promptly
even if the module holds live handles (servers, watchers). Measurement and
statistics options are ignored.

**Measurement:**

- `--samples` &mdash; number of measurements. Default: `100`.
- `--bootstrap` &mdash; bootstrap resamples (usually larger than `--samples`). Default: `1000`.
- Iterations per sample:
  - `--ms` &mdash; measurement time in milliseconds. Default: `50`.
    - The tool runs trials to find an iteration count exceeding this time.
    - Note: 100 samples at 50ms each takes at least 5 seconds.
    - `--min-iterations` &mdash; minimum iterations per sample. Default: `1`.
  - `--iterations` &mdash; fixed iteration count, overriding `--ms` (skips calibration).
- `--order` &mdash; how samples are collected. `interleaved` (the default) takes one
  sample of each function per round and rotates which function goes first, so
  drift in the machine's state over the run (heat, clock speed, background load)
  lands on every function alike. `sequential` collects each function's samples in
  turn, as versions before 2026-09-24 did.
- `--isolate` &mdash; measure each function in its own process. See
  [Separate processes](#separate-processes).
- `--repeat` &mdash; with `--isolate`, the number of processes per function.
  Default: `1`.
- `--gc` &mdash; force a garbage collection outside the timed window: `once`
  before sampling, or `each` before every sample. Garbage left by one function,
  or by the benchmark's own setup, can otherwise be collected during another
  function's sample. Default: `none`. Node, Bun, and Deno each provide a
  collector without extra flags; a runtime without one gets a note.
- `--parallel` &mdash; for asynchronous functions, run each sample as a round of
  `n` calls started together. See [Concurrent calls](#concurrent-calls).

**Statistics** (see [Concepts](./Concepts#statistics)):

- `--alpha` &mdash; significance level for the confidence interval and tests. Default: `0.05` (95% CI).
- `--seed` &mdash; pin the bootstrap RNG seed (32-bit integer). If omitted, a seed is generated and recorded in the JSON, so a saved run stays reproducible.
- `--correction` &mdash; post-hoc multiple-comparison correction: `none`, `holm` (default), or `bonferroni`. See [Significance and correction](#significance-and-correction) below.
- `--verbose` (`-v`) &mdash; show the test statistic, critical value, and per-comparison &alpha;.

**Output:**

- `--json` &mdash; write results to a JSON file (see [Saving and comparing results](#saving-and-comparing-results)).
- `--label` &mdash; free-form run label recorded in the JSON.
- `--host` / `--host-name` &mdash; record the machine name in the JSON (opt-in).
- `--histogram` / `--chart` / `--bins` &mdash; per-function distribution chart (see [Distribution histograms](#distribution-histograms)).
- `--no-emoji` &mdash; ASCII fastest/slowest markers (`F`/`S`) for terminals with shaky emoji widths.
- `--observe` &mdash; emit [User Timing](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/User_timing) marks at calibration and sampling phase boundaries (see [User Timing API integration](#user-timing-api-integration) below). Default: off.

**Misc:**

- `--smoke` &mdash; run each selected function once to verify the module, then exit (non-zero on failure).
- `--export` &mdash; name of the export to use. Default: `default`.
- `--self` &mdash; print the script path and exit (for Deno, Bun, etc.).

# File format

The file exports an object of functions to benchmark and compare.
By default the `default` export is used; use `--export` to select a named export.

Each function takes `n`, the iteration count (see [Concepts](./Concepts) for details).

Example &mdash; what is the fastest way to concatenate two strings:

```js
export default {
  strings: n => {
    const a = 'a',
      b = 'b';
    for (let i = 0; i < n; ++i) {
      const x = a + '-' + b;
    }
  },
  backticks: n => {
    const a = 'a',
      b = 'b';
    for (let i = 0; i < n; ++i) {
      const x = `${a}-${b}`;
    }
  },
  join: n => {
    const a = 'a',
      b = 'b';
    for (let i = 0; i < n; ++i) {
      const x = [a, b].join('-');
    }
  }
};
```

`n` is set by `--iterations` or determined automatically via `--ms`.

## Parameterized files

To see how functions scale, export a factory that takes one value and returns the object of
functions, and the values to run it with:

```js
export const params = [100, 1000, 10000];

export default size => {
  const data = Array.from({length: size}, (_, i) => i); // untimed setup
  return {
    'for loop': n => {
      let sum = 0;
      for (let k = 0; k < n; ++k) for (let i = 0; i < data.length; ++i) sum += data[i];
      return sum;
    },
    reduce: n => {
      let sum = 0;
      for (let k = 0; k < n; ++k) sum += data.reduce((a, b) => a + b, 0);
      return sum;
    }
  };
};
```

The factory runs once per value, so its setup stays outside the timing. Each value runs in its
own process as its own comparison, with every other option passed through, and a closing
`Scaling:` table gives the median per call for every function and value. `--params 10,100`
overrides the file's list; numbers are read as numbers and anything else as text. With
`--json out.json`, each value writes `out-<value>.json` and records `params.param`.

# Output

Shows the effective options followed by the results table.

The run ends with an explicit `process.exit(0)` once reporting (and the
`--json` write) completes, so a module holding live handles (servers,
watchers) can't keep a finished run alive &mdash; piped output can't stall on a
process that never exits.

Example:

![nano-bench](https://github.com/uhop/nano-bench/wiki/images/nano-bench-sample.png)

While measuring, a progress bar under the table shows the phase (calibrating,
sampling, bootstrapping), how far it has got, and the time left; it disappears
when the table is final.

The main table shows measurements, confidence intervals, and spread:

- `name` &mdash; the name of the function.
- `median` &mdash; the median time for one call.
- `CI` `+` and `-` &mdash; the median's confidence interval: how precisely the median is
  known. It narrows as samples accumulate.
- `spread` `+` and `-` &mdash; the range most samples fall in: how noisy the runs are.
  For more information, see [Concepts](Concepts#confidence-interval-and-spread).
- `op/s` &mdash; the number of operations per second as an alternative representation of `median`.
- `batch` &mdash; the number of iterations per sample.

Under the table, a warning marks any function whose samples look multimodal (a
dip test, p &lt; 0.05). That usually means some batches paid a garbage collection
or a slow path, so the median describes only the fast clump; measure such code
with [nano-bench-io](nano‐bench‐io), which times one call per run and reports the
tail.

A contention warning (`N of M samples were preempted`) names a common cause: for
each sample of a synchronous function, `nano-bench` compares the CPU time its
thread used with the elapsed time, and a sample that got less than 90% of it was
preempted by another program. The warning appears when 10% or more of a
function's samples were; rerun when the machine is quiet. It can't see slowdowns
that don't take the CPU away, such as a busy sibling hyperthread, and it doesn't
apply to async functions or `--parallel`.

Those slowdowns are large, so run one benchmark at a time. On a 2-core, 4-thread
laptop CPU, two concurrent copies of a CPU-bound benchmark ran 8.5% slower in
every run with no warning, and four copies slowed benchmarks by 25&ndash;30%
while the warning fired in a quarter to a half of the runs. For the method, see
[Parallel benchmark processes](https://github.com/uhop/nano-bench/blob/main/dev-docs/parallel-processes.md).

When two or more functions are measured, a `Significance:` line names the test
(Mann-Whitney U for two functions, Kruskal-Wallis H for three or more), the
&alpha;, and the post-hoc method and correction. If the difference is
significant, a matrix follows:

- `#` &mdash; the 1-based index of the function.
- `name` &mdash; the name of the function.

The N×N matrix shows which pairs differ significantly, with the percentage or
ratio difference; the fastest function is marked 🐇 and the slowest 🐢.

# Separate processes

Functions measured in one run share a process, so they share its JIT decisions,
code layout, and heap, and one function can change what another measures. In
`bench/bench-substrings.js`, the variants that allocate triggered garbage
collections that flattened the shared input string, and `using index` measured
20% faster beside them than alone. `--isolate` measures each function in its own
process instead:

- The parent calibrates once and passes the same batch size to every process.
- Each process runs one function for `--samples` samples, plus one that is
  dropped: a fresh process's first sample pays for JIT warmup.
- `--repeat N` runs N processes per function. `--order` sets the order they start
  in: `interleaved` (the default) runs one process of each function per round,
  rotating which goes first; `sequential` runs all of one function's processes
  first.
- With `--repeat` above 1, the significance test compares per-process medians
  (N per function), because pooling the samples would count a per-process offset
  as independent evidence. A line reports which function was fastest in each
  round of processes, and with `--verbose` each function's per-process medians
  follow it.

The results file records `params.isolate`, `params.repeat`, and each function's
`processSizes`, and [nano-bench-compare](nano‐bench‐compare) repeats the
per-process test from them. Each extra process costs roughly its startup (about
0.15 seconds on Node.js) plus its samples. `--isolate` can't be combined with
`--parallel`.

# Concurrent calls

`--parallel N` measures an asynchronous function with neighbors in flight, such
as a request handler or a cache lookup under load. Each sample becomes a round
of `N` calls started together; the round ends when all of them settle, and the
next one starts after a 5&nbsp;ms window. `--samples` counts rounds, so the
following command records 1,000 latencies for each function:

```bash
npx nano-bench bench-cache.js --parallel 10 --samples 100
```

Every latency runs from a call's start to its settling, and the summary table
describes all of them. Calls in one round share the load, so they aren't
independent samples: the significance test compares one median per round, and
the output says so. Functions still take turns round by round, as `--order`
sets.

For a synchronous function, `--parallel` only runs the calls of a round one
after another. The option also changes what is measured, so don't use it to
finish a run faster. It can't be combined with `--isolate`.

# Significance and correction

For **two** functions, `nano-bench` runs the
[Mann-Whitney U test](https://en.wikipedia.org/wiki/Mann%E2%80%93Whitney_U_test)
(two-sided, tie-corrected), and reports the **effect size** next to the verdict:
[Cliff's &delta;](https://en.wikipedia.org/wiki/Effect_size#Effect_size_for_ordinal_data)
with a magnitude label (negligible / small / medium / large, Romano et al.
thresholds) and its probability-of-superiority reading &mdash; how often the
faster function wins a random pair of runs (Vargha-Delaney A&#8321;&#8322;,
derived from the same rank sums, ties half-counted). Significance says a
difference _exists_; the effect size says whether it is _big enough to care_. For **three or more**, it runs the
[Kruskal-Wallis H test](https://en.wikipedia.org/wiki/Kruskal%E2%80%93Wallis_one-way_analysis_of_variance)
omnibus and, if that is significant, a Conover-Iman pairwise post-hoc to find
which pairs differ. A second matrix then gives Cliff's &delta; for every pair with
its magnitude label, whether or not the omnibus found a difference.

Running many pairwise comparisons inflates the chance of a false "significant".
`--correction` controls this family-wise error rate over the post-hoc pairs:

- `holm` (default) &mdash; the [Holm step-down](https://en.wikipedia.org/wiki/Holm%E2%80%93Bonferroni_method) procedure; uniformly more powerful than Bonferroni, so it is the default.
- `bonferroni` &mdash; the classic single-step correction; more conservative, kept for familiarity.
- `none` &mdash; uncorrected post-hoc.

The correction touches only the significance test, never the confidence
interval's &alpha;. Add `--verbose` to print the statistic, critical value, and
per-comparison &alpha;. See [Concepts → Statistics](./Concepts#statistics) for the
rationale.

# Distribution histograms

A median and confidence interval cannot show multimodality, skew, or outlier
tails (GC pauses, JIT warmup). `--histogram` draws each function's sample
distribution inline, on a **shared** range and bin set so the shapes are
comparable:

```bash
$ npx nano-bench bench.js --histogram               # vertical columns (default)
$ npx nano-bench bench.js --histogram --chart bars  # horizontal, side by side
$ npx nano-bench bench.js --histogram --bins 24     # override the bin count
```

- `--chart columns` (default) stacks per-function histograms as a ridgeline; `--chart bars` lays them out horizontally side by side on a shared vertical axis.
- `--bins N` overrides the automatic bin count (which scales with the sample count and is capped to the terminal size).
- Each chart marks the median (▾) and mean (▿); a mean sitting where few samples landed prompts a "may be multimodal" nudge. Clamped outliers are reported as a note, not silently dropped.
- `--no-emoji` swaps the nudge glyph for terminals with shaky emoji widths.

# Saving and comparing results

`--json <file>` writes the run &mdash; raw samples, summaries, parameters, and
environment &mdash; to a JSON file. [nano-bench-compare](./nano%E2%80%90bench%E2%80%90compare)
then views or compares saved runs, **recomputing** significance from the raw
samples (no re-measuring):

```bash
$ npx nano-bench bench.js --json before.json --label before
# ...change the code...
$ npx nano-bench bench.js --json after.json --label after

$ npx nano-bench-compare before.json after.json   # before/after, paired by name
```

- `--label <text>` annotates the run (used as its display name when comparing).
- `--host` records `os.hostname()`; `--host-name <name>` records a custom name. Both are opt-in (the JSON is shareable).
- `--seed <n>` pins the bootstrap RNG seed; otherwise a seed is generated and recorded, so every saved run reproduces exactly on recompute.

See the [nano-bench-compare](./nano%E2%80%90bench%E2%80%90compare) page for the full
comparison workflow (paired vs. pooled, the environment-diff banner).

# User Timing API integration

The `--observe` flag emits `performance.mark` and `performance.measure` entries
at calibration and sampling phase boundaries. Marks are written to the standard
performance timeline and are observable via `PerformanceObserver` or visible in
DevTools / `node --inspect` traces &mdash; useful for correlating benchmark
variability with GC pauses, V8 optimization events, etc.

Mark and measure names follow the convention `nano-bench/<label>/<phase>`,
where `<label>` is the function's exported name and `<phase>` is one of:

- `find-level` &mdash; calibration (auto-discovery of batch size).
- `rounds` &mdash; interleaved sample collection (the default), with the label
  `all` because a round covers every function: `nano-bench/all/rounds`.
- `series` &mdash; sequential sample collection (`--order sequential`).
- `series-par` &mdash; parallel sample collection (when `--parallel` is set).

Each phase produces a start mark `nano-bench/<label>/<phase>:start` and a
measure `nano-bench/<label>/<phase>` with the duration.

## Consumer example

```js
import {PerformanceObserver} from 'node:perf_hooks';

const obs = new PerformanceObserver(list => {
  for (const e of list.getEntries()) {
    console.log(`${e.name}: ${e.duration.toFixed(2)} ms`);
  }
});
obs.observe({entryTypes: ['measure']});
```

## Cost

Marks have a small fixed cost per phase (no per-sample overhead), so leaving
`--observe` on does not affect measurement accuracy. The default is off purely
to keep the perf timeline buffer empty for users who don't need the
integration.

## Library API

The runner functions exported from `nano-benchmark/bench/runner.js`
(`findLevel`, `benchmarkSeries`, `benchmarkSeriesPar`, `benchmarkRounds`, `measure`, `measurePar`)
all accept an `observe` option (`boolean | string`):

- `false` / `undefined` &mdash; no instrumentation (default).
- `true` &mdash; emit marks with the default label `"default"`.
- string &mdash; emit marks with the given label.

```js
import {measure} from 'nano-benchmark/bench/runner.js';

const fn = n => {
  let s = 0;
  for (let i = 0; i < n; ++i) s += i;
};
const stats = await measure(fn, {nSeries: 50, observe: 'sum-loop'});
```

`measure` / `measurePar` thread the option through to their inner `findLevel`
and `benchmarkSeries(Par)` calls, so a single `observe` argument produces both
calibration and sample-collection entries.

# Deno, Bun, etc.

Use `--self` to get the script path for running with alternative interpreters:

```bash
$ npx nano-bench benchmark.js
$ bun `npx nano-bench --self` benchmark.js
$ deno run --allow-read --allow-hrtime `npx nano-bench --self` benchmark.js
$ deno run -A `npx nano-bench --self` benchmark.js
$ node `npx nano-bench --self` benchmark.js
```
