`nano-watch` continuously benchmarks a single function, showing live statistics and memory usage.

# Usage

```txt
$ npx nano-watch --help
Usage: nano-watch [options] <file> [method]

Continuously benchmark code.

Arguments:
  file                       File to benchmark.
                             If "self", prints its file name to stdout and exits
  method                     Method name to benchmark

Options:
  -V, --version              output the version number
  -m, --ms <ms>              measurement time in milliseconds (default: 500)
  -i, --iterations <number>  number of iterations (default: Infinity)
  -e, --export <name>        name of the export (default: "default")
  --self                     print the file name to stdout and exit
  -h, --help                 display help for command
```

- `--ms` &mdash; measurement time in milliseconds. Default: `500`.
- `--iterations` &mdash; number of samples. Default: `Infinity`.
  - The table updates after each iteration.
  - Stop with <kbd>Ctrl</kbd> + <kbd>C</kbd>.
- `--export` &mdash; name of the export to use. Default: `default`.
- `--self` &mdash; print the script path and exit (for Deno, Bun, etc.).

The optional `method` argument selects a function from an object export
(see [nano-bench file format](./nano‐bench#file-format)).

# File format

`nano-watch` accepts the same file format as [nano-bench](./nano‐bench).

Without `method`, the export must be a function:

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

Prints a live-updating table, refreshed after each measurement (≥ `--ms` milliseconds).

A bounded run (`--iterations`) ends with an explicit `process.exit(0)`, so a
module holding live handles (servers, watchers) can't keep a finished run
alive.

Example:

![nano-watch](https://github.com/uhop/nano-bench/wiki/images/nano-watch-sample.png)

After calibrating the batch size (iterations per call), it displays:

- `#` &mdash; the iteration number.
- `time` &mdash; the time in milliseconds of the last iteration.
- Running statistics:
  - `mean` &mdash; the [mean](https://en.wikipedia.org/wiki/Mean) value.
  - `stdDev` &mdash; the [standard deviation](https://en.wikipedia.org/wiki/Standard_deviation).
  - `median` &mdash; the [median](https://en.wikipedia.org/wiki/Median) value.
  - `skewness` &mdash; the [skewness](https://en.wikipedia.org/wiki/Skewness).
  - `kurtosis` &mdash; the [kurtosis](https://en.wikipedia.org/wiki/Kurtosis).
    - The [excess kurtosis](https://en.wikipedia.org/wiki/Kurtosis#Excess_kurtosis) is used.
- `op/s` &mdash; the number of operations per second as an alternative representation of time values
  (`time`, `mean`, `median`).
- Memory-related data obtained with [process.memoryUsage()](https://nodejs.org/api/process.html#processmemoryusage):
  - Used memory in bytes (`heapUsed`).
  - Total memory in bytes (`heapTotal`).
  - Resident set size in bytes (`rss`) &mdash; total physical memory used by the process.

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
