# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/nano-benchmark.svg
[npm-url]: https://npmjs.org/package/nano-benchmark
[node-ci-img]: https://github.com/uhop/nano-bench/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/nano-bench/actions/workflows/tests.yml

`nano-benchmark` provides command-line utilities for micro-benchmarking code
with nonparametric statistics and significance testing.
[Node](https://nodejs.org), [Deno](https://deno.land/) and [Bun](https://bun.sh/) are supported.

Three utilities are available:

- [nano-watch](./nano‐watch) &mdash; continuously benchmarks a single function,
  showing live statistics and memory usage.
- [nano-bench](./nano‐bench) &mdash; benchmarks and compares multiple functions,
  calculating confidence intervals and statistical significance.
- [nano-bench-compare](./nano%E2%80%90bench%E2%80%90compare) &mdash; views and
  compares saved results (JSON), recomputing significance from the raw samples
  &mdash; for before/after comparisons across runs.

See [Concepts](./Concepts) for background on the approach.

# Deno, Bun, etc.

Use `--self` to get the script path for running with alternative interpreters:

```bash
$ npx nano-bench benchmark.js
$ bun `npx nano-bench --self` benchmark.js
$ deno run --allow-read --allow-hrtime `npx nano-bench --self` benchmark.js
$ deno run -A `npx nano-bench --self` benchmark.js
$ node `npx nano-bench --self` benchmark.js
```
