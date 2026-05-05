`nano-bench` benchmarks and compares multiple functions with bootstrap confidence intervals
and significance testing.

# Usage

```txt
$ npx nano-bench --help
Usage: nano-bench [options] <file>

Benchmark and compare code.

Arguments:
  file                               File to benchmark.
                                     If "self", returns its file name to stdout and exits

Options:
  -V, --version                      output the version number
  -m, --ms <ms>                      measurement time in milliseconds (default: 50)
  -i, --iterations <iterations>      measurement iterations (overrides --ms)
  --min-iterations <min-iterations>  minimum number of iterations (default: 1)
  -e, --export <name>                name of the export (default: "default")
  -a, --alpha <alpha>                significance level (default: 0.05)
  -s, --samples <samples>            number of samples (default: 100)
  -p, --parallel                     collect samples in parallel
  -b, --bootstrap <bootstrap>        number of bootstrap samples (default: 1000)
  -o, --observe                      emit User Timing marks at phase boundaries
                                     (PerformanceObserver/DevTools)
  --self                             print the file name to stdout and exit
  -h, --help                         display help for command
```

- `--samples` &mdash; number of measurements. Default: `100`.
- `--bootstrap` &mdash; bootstrap resamples (usually larger than `--samples`). Default: `1000`.
- Iterations per sample:
  - `--ms` &mdash; measurement time in milliseconds. Default: `50`.
    - The tool runs trials to find an iteration count exceeding this time.
    - Note: 100 samples at 50ms each takes at least 5 seconds.
    - `--min-iterations` &mdash; minimum iterations per sample. Default: `1`.
  - `--iterations` &mdash; fixed iteration count, overriding `--ms` (skips calibration).
- `--alpha` &mdash; significance level for the confidence interval. Default: `0.05` (95% CI).
- `--parallel` &mdash; collect samples in parallel. Useful for async benchmarks.
- `--observe` &mdash; emit [User Timing](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/User_timing) marks at calibration and sampling phase boundaries (see [User Timing API integration](#user-timing-api-integration) below). Default: off.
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

# Output

Shows the effective options followed by the results table.

Example:

![nano-bench](https://github.com/uhop/nano-bench/wiki/images/nano-bench-sample.png)

The main table shows measurements and confidence intervals:

- `name` &mdash; the name of the function.
- `median` &mdash; the median time in milliseconds.
- `+` and `-` &mdash; the confidence interval in milliseconds.
- `op/s` &mdash; the number of operations per second as an alternative representation of `median`.
- `batch` &mdash; the number of iterations per sample.

If differences are statistically significant, a significance matrix follows:

- `#` &mdash; the 1-based index of the function.
- `name` &mdash; the name of the function.

The N×N matrix shows which pairs differ significantly.

# User Timing API integration

The `--observe` flag emits `performance.mark` and `performance.measure` entries
at calibration and sampling phase boundaries. Marks are written to the standard
performance timeline and are observable via `PerformanceObserver` or visible in
DevTools / `node --inspect` traces &mdash; useful for correlating benchmark
variability with GC pauses, V8 optimization events, etc.

Mark and measure names follow the convention `nano-bench/<label>/<phase>`,
where `<label>` is the function's exported name and `<phase>` is one of:

- `find-level` &mdash; calibration (auto-discovery of batch size).
- `series` &mdash; sequential sample collection (default).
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
(`findLevel`, `benchmarkSeries`, `benchmarkSeriesPar`, `measure`, `measurePar`)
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
