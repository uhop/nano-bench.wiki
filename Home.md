# nano-benchmark

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/nano-benchmark.svg
[npm-url]: https://npmjs.org/package/nano-benchmark
[node-ci-img]: https://github.com/uhop/nano-bench/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/nano-bench/actions/workflows/tests.yml

`nano-benchmark` provides command-line utilities for benchmarking JavaScript code &mdash; hot
loops, ms-scale operations, whole commands, and code in browsers &mdash; with nonparametric
statistics and significance testing.
[Node](https://nodejs.org), [Deno](https://deno.land/), and [Bun](https://bun.sh/) are supported,
and bench files also run in browsers.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/nano-bench)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fnano-bench&type=wikis).

# Documentation

**CLI tools**

- [nano-watch](nano‐watch) &mdash; continuously benchmarks a single function,
  showing live statistics and memory usage.
- [nano-bench](nano‐bench) &mdash; benchmarks and compares multiple functions,
  calculating confidence intervals and statistical significance.
- [nano-bench-io](nano‐bench‐io) &mdash; benchmarks slow (ms-scale) functions and whole
  commands one run at a time &mdash; distributions and tail percentiles (p90/p99), no batching,
  optionally under load.
- [nano-bench-compare](nano‐bench‐compare) &mdash; views and compares saved
  results (JSON), recomputing significance from the raw samples &mdash; for
  before/after comparisons across runs.
- [nano-bench-view](nano‐bench‐view) &mdash; serves a browser viewer for saved results:
  distribution plots, summary, and significance. The same page runs bench files in a browser.
- [nano-bench-playwright](nano‐bench‐playwright) and
  [nano-bench-puppeteer](nano‐bench‐puppeteer) &mdash; run a bench file in browsers from the
  command line and print the results.
- [nano-bench-suite](nano‐bench‐suite) &mdash; runs several bench files, each in its own
  process, over one or more passes, and reports how often each file's fastest function held.

**Background**

- [Concepts](Concepts) &mdash; background on the approach and the statistics
  behind it.

**Reference**

- [Release notes](Release-notes) &mdash; full release history.

# Deno, Bun, etc.

Use `--self` to get the script path for running with alternative interpreters:

```bash
$ npx nano-bench benchmark.js
$ bun `npx nano-bench --self` benchmark.js
$ deno run --allow-read --allow-hrtime `npx nano-bench --self` benchmark.js
$ deno run -A `npx nano-bench --self` benchmark.js
$ node `npx nano-bench --self` benchmark.js
```
