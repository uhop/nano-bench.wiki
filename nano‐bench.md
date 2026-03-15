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

# Deno, Bun, etc.

Use `--self` to get the script path for running with alternative interpreters:

```bash
$ npx nano-bench benchmark.js
$ bun `npx nano-bench --self` benchmark.js
$ deno run --allow-read --allow-hrtime `npx nano-bench --self` benchmark.js
$ deno run -A `npx nano-bench --self` benchmark.js
$ node `npx nano-bench --self` benchmark.js
```
