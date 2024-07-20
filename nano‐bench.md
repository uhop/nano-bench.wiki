`nano-bench` is a small utility to benchmark code.

# Usage

It supports the following options:

```txt
$ npx nano-bench --help
Usage: nano-bench [options] <file>

Small utility to benchmark and compare code.

Arguments:
  file                               File to benchmark.
                                     If "self", returns its file name to stdout and exits

Options:
  -V, --version                      output the version number
  -m, --ms <ms>                      measurement time in milliseconds (default: 50)
  -i, --iterations <iterations>      measurement iterations (overrides --ms)
  --min-iterations <min-iterations>  minimum number of iterations (default: 1)
  -e, --export <name>                name of the export in the file (default: "default")
  -a, --alpha <alpha>                significance level (default: 0.05)
  -s, --samples <samples>            number of samples (default: 100)
  -p, --parallel                     take samples in parallel asynchronously
  -b, --bootstrap <bootstrap>        number of bootstrap samples (default: 1000)
  --self                             print the file name to stdout and exit
  -h, --help                         display help for command
```

Explanation of the options:

* `--samples` &mdash; how many measurements should be taken. Defaults to `100`.
* `--bootstrap` &mdash; how many bootstrap samples should be taken. Usually ths number is larger than `--samples`. Defaults to `1000`.
* Iterations per sample:
  * `--ms` &mdash; how long should the measurement take in milliseconds. Defaults to `50`.
    * If specified the utility does trial runs to detect how many iterations should be taken per sample
      to exceed the specified time in milliseconds.
    * Don't forget that if 100 samples are required and each sample takes at least 50ms then
      the measurement will take at least `50 * 100 = 5000` milliseconds.
    * `--min-iterations` &mdash; the minimum number of iterations per sample. Defaults to `1`.
      * It is used to make sure that the measurement will take at least `--min-iterations` iterations.
  * `--iterations` &mdash; if specified it overrides `--ms` option. It is a way to specify the number of
    iterations that should be taken per sample without the calibration.
* `--alpha` &mdash; the significance level, which defines the confidence interval.
  Defaults to `0.05`, which means 95% confidence interval.
* `--parallel` &mdash; if specified the measurement will be done in parallel. Defaults to `false`.
  * This can be useful for benchmarking asynchronous code.
* `--export` &mdash; the name of the export to use. Defaults to `default`.
* `--self` &mdash; if specified the utility will print its file name to `stdout` and exit.
  * It is used to run the utility in other interpreters or in Deno, Bun, etc.

# File format

The file should contain an object with functional properties that should be benchmarked and compared.
Usually this object is exported as the default or it can be a named export (see `--export` option above).

Each function should take a single argument that is the number of iterations to be performed
(see [Concepts](./Concepts.md) for details).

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

The `n` parameter is specified by the `--iterations` option or determined by trial runs using
the `--ms` option.

# Output

The utility outputs the effective options: confidence interval, number of samples, number of bootstrap samples, etc.

Example:

![nano-bench](https://github.com/uhop/nano-bench/wiki/images/nano-bench-sample.png)

The main table shows the results of the measurement and the confidence intervals:

* `name` &mdash; the name of the function.
* `median` &mdash; the median time in milliseconds.
* `+` and `-` &mdash; the confidence interval in milliseconds.
* `op/s` &mdash; the number of operations per second as an alternative representation of `median`.
* `batch` &mdash; the number of iterations per sample.

If the difference between measured functions is statistically significant then
the significance matrix is printed:

* `#` &mdash; the 1-based index of the function.
* `name` &mdash; the name of the function.

The `N` by `N` matrix, where `N` is the number of functions, shows what functions are significantly
different from each other highlighting the differences.

# Deno, Bun, etc.

If you want to run the utility in Deno, Bun, etc. you can specify `self` as the `file` argument
or the `--self` option.
In this case the utility will print out its file name to `stdout` and exit. It allows running
the utility with alternative JavaScript interpreters.

Examples with `bash`:

```bash
$ npx nano-bench benchmark.js
$ bun `npx nano-bench --self` benchmark.js
$ deno run --allow-read --allow-hrtime `npx nano-bench --self` benchmark.js
$ deno run -A `npx nano-bench --self` benchmark.js
$ node `npx nano-bench --self` benchmark.js
```
