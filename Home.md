`nano-benchmark` provides command-line utilities for micro-benchmarking code
with nonparametric statistics and significance testing.
[Node](https://nodejs.org), [Deno](https://deno.land/) and [Bun](https://bun.sh/) are supported.

Two utilities are available:

* [nano-watch](./nano‐watch) &mdash; continuously benchmarks a single function,
  showing live statistics and memory usage.
* [nano-bench](./nano‐bench) &mdash; benchmarks and compares multiple functions,
  calculating confidence intervals and statistical significance.

It is advisable to familiarize yourself with the underlying [concepts](./Concepts) first.

# Deno, Bun, etc.

Use `--self` to get the script path for running with alternative interpreters:

```bash
$ npx nano-bench benchmark.js
$ bun `npx nano-bench --self` benchmark.js
$ deno run --allow-read --allow-hrtime `npx nano-bench --self` benchmark.js
$ deno run -A `npx nano-bench --self` benchmark.js
$ node `npx nano-bench --self` benchmark.js
```
