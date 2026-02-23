`nano-watch` continuously benchmarks a single function, showing live statistics and memory usage.

# Usage

It supports the following options:

```txt
$ npx nano-watch --help
Usage: nano-watch [options] <file> [method]

Small utility to continuously benchmark code.

Arguments:
  file                       File to benchmark
                             If "self", returns its file name to stdout and exits
  method                     Method name to benchmark

Options:
  -V, --version              output the version number
  -m, --ms <ms>              milliseconds per iteration (default: 500)
  -i, --iterations <number>  number of iterations (default: Infinity)
  -e, --export <name>        name of the export in the file (default: "default")
  --self                     print the file name and exit
  -h, --help                 display help for command
```

Explanation of the options:

* `--ms` &mdash; how long should every measurement take in milliseconds. Defaults to `500`.
* `--iterations` &mdash; how many samples should be taken. Defaults to `Infinity`.
  * After every iteration the table is updated.
  * The iterations can be stopped with <kbd>Ctrl</kbd> + <kbd>C</kbd>.
* `--export` &mdash; the name of the export to use. Defaults to `default`.
* `--self` &mdash; print the script path to `stdout` and exit (for running with Deno, Bun, etc.).

The optional `method` argument selects a single function from an object export
compatible with [nano-bench](./nano‐bench). See [nano-bench's file format](./nano‐bench#file-format) for details.

# File format

`nano-watch` accepts the same file format as [nano-bench](./nano‐bench).

If `method` is not specified, the export itself must be a function. Example:

```js
export default n => {
  const a = 'a',
    b = 'b';
  for (let i = 0; i < n; ++i) {
    const x = a + '-' + b;
  }
};
```

# Output

The utility prints a table to the console, updated after every measurement
(each taking at least `--ms` milliseconds).

Example:

![nano-watch](https://github.com/uhop/nano-bench/wiki/images/nano-watch-sample.png)

First, the utility calibrates the function to determine the batch size (how many
iterations per call). Then it runs the benchmark and displays:

* `#` &mdash; the iteration number.
* `time` &mdash; the time in milliseconds of the last iteration.
* Running statistics:
  * `mean` &mdash; the [mean](https://en.wikipedia.org/wiki/Mean) value.
  * `stdDev` &mdash; the [standard deviation](https://en.wikipedia.org/wiki/Standard_deviation).
  * `median` &mdash; the [median](https://en.wikipedia.org/wiki/Median) value.
  * `skewness` &mdash; the [skewness](https://en.wikipedia.org/wiki/Skewness).
  * `kurtosis` &mdash; the [kurtosis](https://en.wikipedia.org/wiki/Kurtosis).
    * The [excess kurtosis](https://en.wikipedia.org/wiki/Kurtosis#Excess_kurtosis) is used.
* `op/s` &mdash; the number of operations per second as an alternative representation of time values
  (`time`, `mean`, `median`).
* Memory-related data obtained with [process.memoryUsage()](https://nodejs.org/api/process.html#processmemoryusage):
  * Used memory in bytes (`heapUsed`).
  * Total memory in bytes (`heapTotal`).
  * Resident set size in bytes (`rss`) &mdash; total physical memory used by the process.

Live updates require a [TTY](https://nodejs.org/api/tty.html) output.
If redirected to a file, only the final table is printed; use `--iterations` to limit the run.

# Deno, Bun, etc.

Use `--self` to get the script path for running with alternative interpreters:

```bash
$ npx nano-watch benchmark.js concat
$ bun `npx nano-watch --self` benchmark.js concat
$ deno run --allow-read --allow-hrtime `npx nano-watch --self` benchmark.js concat
$ deno run -A `npx nano-watch --self` benchmark.js concat
$ node `npx nano-watch --self` benchmark.js concat
```
