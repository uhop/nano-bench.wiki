# Release notes

Long-form release history for `nano-benchmark`. The
[README](https://github.com/uhop/nano-bench#release-history) carries
cliff-notes; this page is the canonical record covering features, internal
changes, dependency moves, and tooling work.

## 1.2.0 (2026-07-08)

**A new tool: `nano-bench-io` — macro benchmarking.** Slow (ms-scale and up)
work is measured one call per run — no batching — so the run-to-run
distribution and its tail stay visible: the summary adds **p90/p99** columns
next to the median and its bootstrap CI. Stop policies: at least `--min-runs`
(10) and `--budget` (5 s) per function by default, `-r` for an exact count, or
`--stable <pct>` — an adaptive stop that keeps running until the CI on the
median is tight enough, which no other tool in this niche has. Modules use the
same file format (functions are called with `n = 1`), plus optional
`prepare()` / `teardown()` named exports awaited untimed around every run.

**Command mode.** `nano-bench-io -c 'cmd1' 'cmd2'` benchmarks whole shell
commands — hyperfine's niche with nonparametric statistics. `--prepare <cmd>`
runs untimed before every run (the cold-cache recipe); a run fails on a
non-zero exit _or_ a fatal signal; child output is discarded.

**Warmup auto-detection.** Unless `--warmup` is explicit, a windowed
Mann–Whitney screen sizes the leading slow segment and discards it with a
quantified note (`--warmup N` pins, `--warmup 0` keeps everything). Slow-side
outlier notes distinguish caching from interference; a coarse-tail note fires
below 100 runs.

**Per-run system metrics — `-M`/`--metrics`.** Module mode reports
`process.resourceUsage()` deltas (CPU, page faults, context switches) on any
runtime; command mode reads the command's process tree from Linux `/proc`
(peak RSS, logical/physical I/O bytes, syscall counts) on an adaptive 1→5→25 ms
poll backoff, with capture-count notes and a majority guard so a few lucky
snapshots never masquerade as a median. Raw per-run readings persist into the
JSON, and `nano-bench-compare` renders them side by side.

**Cluster analysis — `--clusters`.** Every `nano-bench-io` /
`nano-bench-compare` run set is gated by a bootstrap-calibrated dip test; a
multimodal distribution (fast path vs slow path) gets a note, and `--clusters`
splits it at KDE density minima, reporting per-cluster weight, median with CI,
and min/max — the mode count is a labeled heuristic, never an assertion.

**Effect sizes.** Every two-series comparison in all three comparing tools now
prints Cliff's δ with a magnitude label and the probability the faster wins a
random pair of runs (Vargha–Delaney A₁₂, derived from the Mann–Whitney rank
sums; persisted in the JSON) — significance says a difference exists, the
effect size says how much.

**Smoke pre-flight — `--smoke`.** `nano-bench` and `nano-bench-io` run each
selected function once, report ok/failed with a duration, and exit non-zero on
any failure — validate a module before committing to a long collection run.

**Fixes.** Absolute module paths no longer mangle (`path.join` → `path.resolve`
in `nano-bench` and `nano-watch`); both measuring tools now exit explicitly
after reporting, so a module holding live handles (servers, watchers) can't
make a finished run read as hung. Library modules with only a default export
gained named mirrors (CJS destructuring).

Internal: fleet-standards sweep (retired AI-rules mirror files removed, wiki
sidebar + search index added, CI no longer fetches the wiki submodule), three
new wiki pages, new example modules (`io-sample`, `io-bimodal`, `io-warmup`),
the macro/metrics/clusters design record in `dev-docs/`, and dev-dependency
updates including TypeScript 7.

## 1.1.0 (2026-06-20)

**Save and compare results — `nano-bench-compare`.** A third binary that reads
results JSON and **recomputes** significance and confidence intervals from the
raw samples — it never benchmarks. Render one saved run, or compare a baseline
against a new run. By default it pairs same-named series across files (the
before/after case — one Mann–Whitney or Kruskal–Wallis per shared name);
`--pooled` runs a single k-sample omnibus over all series; with no shared name it
degrades to one omnibus so a single file still renders. Above the table it warns
on anything that could confound the verdict — differing runtime/engine, OS, CPU,
total memory, the run parameters, or a same-named function whose `bodyHash`
changed (code, not noise). `--alpha` / `--correction` override the recorded
values for the recompute.

**Results JSON export — `--json`.** `nano-bench --json <file>` writes a
schema-v1 results file: the raw normalized per-sample arrays (the source of
truth), the derived summaries, the run parameters, a snapshot of the
environment, and a per-function `bodyHash` (`sha256(fn.toString())`). `--label`
annotates the run; `-H, --host` / `--host-name <name>` record the machine
(opt-in — the file is shareable). The bootstrap RNG seed is **always recorded**
(`--seed <n>` to pin one, otherwise auto-generated), with a per-series
`mulberry32` stream, so a recompute reproduces the original intervals exactly.

**Distribution histograms — `--histogram`.** Render each function's sample
distribution inline in the terminal, on a shared range and bin set so the shapes
are directly comparable — multimodality, skew, and outlier tails a median+CI line
can't show. `--chart columns` (default, a stacked ridgeline) or `--chart bars`
(rotated, side by side on a shared axis); `--bins N` overrides the automatic
count (which scales with the sample size and is capped to the terminal). Median
(▾) and mean (▿) markers annotate each chart, with a nudge when the mean lands
where few samples did. Available on both `nano-bench` and `nano-bench-compare`.

**Multiple-comparison correction — `--correction`.** The Kruskal–Wallis
post-hoc (Conover–Iman pairwise) now controls its family-wise error rate by
default. `--correction holm` (default) applies the Holm step-down procedure —
uniformly more powerful than Bonferroni; `bonferroni` is the conservative
single-step alternative; `none` reproduces the previous uncorrected post-hoc. The
correction touches only the significance threshold, never the confidence
interval's α. `-v, --verbose` prints the test statistic, critical value, and
per-comparison α; the significance output now also names the test, α, and
post-hoc method on a `Significance:` line.

**Single-function baseline and method selection.** `nano-bench <file>
[methods…]` takes an optional list of function names — run a subset, or a single
function as a baseline (reported with no significance test, since there's nothing
to compare it against in isolation). A single-function file works the same way.
The selection logic lives in `src/bench/select-functions.js` and is unit-tested.

**`findLevel` termination fix.** The calibration ramp could run away on a
benchmark that ignores its `n` argument: the doubling used `n << 1` (32-bit,
wrapped negative past 2³⁰) and had no upper bound. Reps are now capped at
`Number.MAX_SAFE_INTEGER` and the step is `n * 2`, so a previously-hanging case
terminates.

**Internal.** Substantial refactor lifting the renderers and significance
selection out of `bin/` into `src/bench/` (`render/summary-table.js`,
`render/significance-table.js`, `render/histogram-chart.js`, `results/`,
`significance.js`, `pair-series.js`, `histogram.js`, `utils/prng.js`,
`utils/body-hash.js`) so `nano-bench` and `nano-bench-compare` share one renderer
and one serializer; new public exports (`computeSignificance`, `bootstrapSummary`,
`mulberry32`, `correctPairwise`, …). Added `emoji-regex` and
`get-east-asian-width` as direct dependencies so `console-toolkit` measures
wide-glyph widths faithfully (with `--no-emoji` as an ASCII fallback for terminals
with shaky emoji handling). `console-toolkit` bumped to 1.4.0; `js-check` extended
to cover `bin/`. Tests grew to 306 / 372 asserts across Node, Bun, and Deno.

## 1.0.16 (2026-05-04)

**User Timing API integration.** The `nano-bench` CLI gains a new
`-o` / `--observe` flag that emits `performance.mark` and `performance.measure`
entries at calibration and sampling phase boundaries. Marks are written to the
standard performance timeline and are observable via `PerformanceObserver` or
visible in DevTools / `node --inspect` traces — useful for correlating
benchmark variability with GC pauses, V8 optimization events, etc. Mark and
measure names follow `nano-bench/<function-name>/<phase>`, where phase is
`find-level` (calibration) or `series` / `series-par` (sample collection).
Marks have a small fixed cost per phase (no per-sample overhead), so leaving
`--observe` on does not affect measurement accuracy. Default is off purely to
keep the perf timeline buffer empty for users who don't need the integration.
The deliberate decision to **not** wire `--observe` into `nano-watch` is
because its sample loop is unbounded by default; library users who want to
instrument continuous monitoring should manage their own buffer via the
library API. See the
[nano-bench wiki page](https://github.com/uhop/nano-bench/wiki/nano%E2%80%90bench#user-timing-api-integration)
for the full reference.

**Library API.** The orchestrating runner functions
(`findLevel`, `benchmarkSeries`, `benchmarkSeriesPar`, `measure`,
`measurePar`) accept a new `observe` option (`boolean | string`):
`false` / `undefined` for no instrumentation (default), `true` for the default
label `"default"`, or a string for a custom label. `measure` / `measurePar`
thread the option through to their inner `findLevel` and
`benchmarkSeries(Par)` calls, so a single `observe` argument produces both
calibration and sample-collection entries. Five public function signatures
were refactored from inline-destructured to named-`opts` form so the JSDoc
typedefs attach cleanly.

**`Stats` constructor narrowing.** The `Stats` class constructor (re-exported
from the package main) now reads explicit fields (`data`, `reps`, `time`,
`sorted`) from its argument object instead of using `Object.assign(this,
object)`. The behavioural difference is narrow: extra properties passed at
construction are now silently dropped where they would previously have been
attached to the instance. In practice `Stats` is a result wrapper (constructed
internally and returned to callers), not an extension point, so this should
not break consumers. The change came from adopting `js-check` (see below) and
removing the dynamic-property-assignment trap that produced its only noise.

**`js-check` infrastructure.** Added `tsconfig.check.json` plus an
`npm run js-check` script (and a CI step) that uses `tsc` with `checkJs` +
`noUnusedLocals` + `noUnusedParameters` + `noImplicitReturns` +
`allowUnreachableCode: false` + `allowUnusedLabels: false` to catch unused
vars, undeclared refs, and forgotten return paths in `.js` source files.
Zero new runtime dependencies; reuses TypeScript as a linter. Triage on the
existing 26-file source tree produced 3 errors / 0 real findings, all the
same dynamic-property-assignment pattern on `Stats` (which the constructor
narrowing above resolved as a side-effect). The check runs in CI alongside
`npm test`.

**CI / dependabot housekeeping.** The CI workflow was renamed from
`node.js.yml` to `tests.yml` and gained a top-level `permissions: contents:
read` declaration. The redundant `codeql.yml` was dropped (we now rely on
GitHub's default code scanning). The dependabot config picked up grouping for
both `npm` and `github-actions` ecosystems plus `versioning-strategy:
'increase-if-necessary'` for npm, so dependency updates land as one bundled
PR per ecosystem per cycle instead of one PR per package. Repo description
and topic list on GitHub were brought into line with the npm `description`
and `keywords`, both updated to fold in the cross-runtime story (Node, Deno,
Bun) alongside the statistics angle.

**Dependencies.** Bumped `console-toolkit` 1.2.15 → 1.3.0,
`tape-six` 1.7.13 → 1.9.0, `tape-six-proc` 1.2.8 → 1.2.9, and
`prettier` 3.8.1 → 3.8.3. Added `typescript` 6.0.3 and `@types/node` 25.6.0
as devDeps to back the new `js-check` step. Test count grew from 211 to 218
asserts (+7 covering the new `observe` paths across `findLevel` /
`benchmarkSeries` / `benchmarkSeriesPar` / `measure`).

## Earlier releases

- 1.0.15: _Updated dependencies._
- 1.0.14: _Fixed Kruskal-Wallis post-hoc (Conover-Iman) pairwise comparison
  bug: corrected rank variance computation and critical value distribution.
  Added regression test._
- 1.0.13: _Improved CLI help texts and documentation for brevity and clarity._
- 1.0.12: _Added AI coding skills for writing benchmark files (write-bench,
  write-watch), shipped via npm. Added findLevel() tests. Expanded test
  suite._
- 1.0.11: _Fixed MedianCounter.clone() bug, expanded test suite (204 tests),
  added CodeQL workflow, multi-OS CI matrix, and new Windsurf workflows._
- 1.0.10: _Added Prettier lint scripts, GitHub issue templates, Copilot
  instructions, and Windsurf workflows._
- 1.0.9: _Updated dependencies._
- 1.0.8: _Updated dependencies._
- 1.0.7: _Updated dependencies._
- 1.0.6: _Updated dependencies._
- 1.0.5: _Updated dependencies._
- 1.0.4: _Updated dependencies + added more tests._
- 1.0.3: _Updated dependencies._
- 1.0.2: _Added the `--self` option._
- 1.0.1: _Added "self" argument to utilities so it can be used with Deno,
  Bun, etc._
- 1.0.0: _Initial release._
