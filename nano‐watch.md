`nano-watch` is a small utility to continuously run and monitor a benchmarked code.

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
* `--self` &mdash; if specified the utility will print its file name to `stdout` and exit.
  * It is used to run the utility in other interpreters or in Deno, Bun, etc.

Note that the utility support an optional parameter: `method`. It assumes that the exported
value is an object compatible with [nano-bench](./nano‐bench) and we want to run
a single function out of it.

See [nano-bench's file format](./nano‐bench#file-format) for details.

# File format

`nano-watch` expects a file in the same format as [nano-bench](./nano‐bench) does.

If `method` is not specified it is assumed that the export is a single function that should
be benchmarked. Example:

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

The utility prints the table to the console. The table is updated after every measurement,
which takes at least `--ms` milliseconds.

Example:

![nano-watch](https://github.com/uhop/nano-bench/wiki/images/nano-watch-sample.png)

First, the utility calibrates the measured function to find out how many times to call it.
That number is called a "batch size".

Then the utility runs the benchmark and prints the result in the table. The following data
is shown:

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
  * Resident set size in bytes (`rss`).
    * The amount of space occupied in the main memory device (that is a subset of the total
      allocated memory) for the process, including all C++ and JavaScript objects and code.

The periodic updates are provided only if the output is a [TTY](https://nodejs.org/api/tty.html) device.
If the output is redirected to a file only the final table is printed. When using a file, it is
advised to use `--iterations` to limit the number of iterations.

# Deno, Bun, etc.

If you want to run the utility in Deno, Bun, etc. you can specify `self` as the `file` argument
or use the `--self` option.
In this case the utility will print out its file name to `stdout` and exit. It allows running
the utility with alternative JavaScript interpreters.

Examples with `bash`:

```bash
$ npx nano-watch benchmark.js concat
$ bun `npx nano-watch --self` benchmark.js concat
$ deno run --allow-read --allow-hrtime `npx nano-watch --self` benchmark.js concat
$ deno run -A `npx nano-watch --self` benchmark.js concat
$ node `npx nano-watch --self` benchmark.js concat
```
