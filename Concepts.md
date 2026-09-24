# Measuring

This package is designed for micro-benchmarks &mdash; comparing implementations of the same
functionality to find which is faster. The goal is to measure the code, not the benchmark overhead.

Some benchmark suites wrap code in a function, but the call itself can cost more than
the code being measured. `nano-benchmark` avoids this:

- Measured functions live in a separate module, which can include initialization code
  that should not be measured.
- Each function takes an iteration count as a parameter, so the call overhead and any
  setup are amortized over many iterations.

A measured function looks like this:

```js
const fn = n => {
  // some additional initialization code
  for (let i = 0; i < n; ++i) {
    // the measured fragment
  }
};
```

A measured module looks like this:

```js
// imports and an optional initialization code

export default {
  fn1: n => {
    /* the code similar to above */
  },
  fn2: n => {
    /* the code similar to above */
  },
  fn3: n => {
    /* the code similar to above */
  }
};
```

# Statistics

The guiding principle: **timing data is not normal, so don't treat it as if it were.**
Execution times have a hard lower bound (the code cannot run in negative time), a long
right tail (GC pauses, JIT warmup, scheduler preemption, cache misses), and are often
multimodal (a fast path and a slow path). Mean and standard deviation &mdash; which
assume a symmetric, light-tailed distribution &mdash; are misleading on data like this.
nano-bench therefore uses **nonparametric** methods throughout: it assumes nothing about
the shape of the distribution.

## Nonparametric statistics

[Nonparametric](https://en.wikipedia.org/wiki/Nonparametric_statistics) methods make no
distributional assumption. Instead of fitting a normal curve, nano-bench works from the
samples directly &mdash; ranks for significance, resampling for the confidence interval,
quantiles for the point estimate.

## Median vs. mean

Because the distribution is asymmetric, the [median](https://en.wikipedia.org/wiki/Median)
describes the typical run far better than the [mean](https://en.wikipedia.org/wiki/Mean):
a single GC spike drags the mean but barely moves the median. nano-bench reports the
median and a [quantile](https://en.wikipedia.org/wiki/Quantile)-based confidence interval.
(`nano-watch` still shows mean, standard deviation, [skewness](https://en.wikipedia.org/wiki/Skewness),
and [kurtosis](https://en.wikipedia.org/wiki/Kurtosis) &mdash; useful as shape diagnostics,
not as the headline number.)

## Confidence interval and spread

Both intervals come from
[bootstrapping](<https://en.wikipedia.org/wiki/Bootstrapping_(statistics)>): the samples
are resampled with replacement many times (`--bootstrap`, default 1000). They answer two
different questions, and the summary tables show both:

- **CI** &mdash; how precisely the median is known. It is the bootstrap percentile
  confidence interval of the median: the &alpha;/2 and 1&nbsp;&minus;&nbsp;&alpha;/2
  percentiles of the resampled medians. It narrows as runs accumulate (roughly with the
  square root of their number), which is what `nano-bench-io --stable` waits for.
- **Spread** &mdash; how noisy the runs are: the range most runs fall in, estimated as the
  mean over resamples of the &alpha;/2 and 1&nbsp;&minus;&nbsp;&alpha;/2 quantiles. More
  runs make it more exact, never narrower.

The reported median is the mean of the resampled medians. None of this needs a normal
assumption or a closed-form standard error. The resampling RNG is seeded (`--seed`, or an
auto-recorded seed), so both intervals are reproducible &mdash; the same samples always
yield the same numbers.

## Statistical significance

A visible difference between two medians may be real or may be noise. nano-bench tests it
rather than leaving the judgement to the eye:

- **Two functions** &mdash; the
  [Mann-Whitney U test](https://en.wikipedia.org/wiki/Mann%E2%80%93Whitney_U_test)
  (two-sided, tie-corrected): a rank-based test of whether one distribution tends to
  produce larger values than the other.
- **Three or more functions** &mdash; the
  [Kruskal-Wallis H test](https://en.wikipedia.org/wiki/Kruskal%E2%80%93Wallis_one-way_analysis_of_variance)
  as an omnibus ("do _any_ of these differ?"); if it is significant, a **Conover-Iman**
  pairwise post-hoc identifies _which_ pairs differ. The result is the N×N matrix.

The threshold is `--alpha` (default 0.05). `--verbose` prints the test statistic and its
critical value.

## Multiple comparisons

Each pairwise test has its own chance of a false positive, so testing many pairs inflates
the overall ("family-wise") error rate: at α = 0.05, ten independent comparisons have a
~40% chance of at least one spurious "significant". nano-bench corrects the Kruskal-Wallis
post-hoc for this with `--correction`:

- **`holm`** (default) &mdash; the
  [Holm step-down](https://en.wikipedia.org/wiki/Holm%E2%80%93Bonferroni_method) procedure.
  It controls the family-wise error rate while being uniformly more powerful than
  Bonferroni (it never rejects fewer true differences), which is why it is the default.
- **`bonferroni`** &mdash; the classic single-step correction (test each pair at α/m). More
  conservative; kept because it is the most recognizable name to cite.
- **`none`** &mdash; no correction.

The correction adjusts only the significance threshold, never the confidence interval's α
(a CI is one interval, not a family). The two-function Mann-Whitney case is a single
comparison and needs no correction.

## Plot the shape first

A median and a confidence interval cannot reveal multimodality, skew, or the size of the
tail &mdash; and those are exactly what you want to see when tuning hot code. `--histogram`
draws each function's sample distribution inline, on a shared scale so the shapes are
directly comparable, and flags when the mean lands where few samples did (a sign the
distribution may be multimodal). Look at the shape before trusting a single number.

## Comparing across runs

Significance is a pure function of the samples, so a saved run can be re-tested later
without re-measuring. [nano-bench-compare](./nano%E2%80%90bench%E2%80%90compare)
recomputes the same tests from the stored samples to answer "did this get faster between
versions?" &mdash; with one caveat it surfaces loudly: a difference measured on a different
CPU, runtime, or OS may be the _environment_, not the code, so it warns whenever the
compared runs' environments disagree.

## Other tests

A [Kolmogorov-Smirnov](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test)
two-sample test is available in the library API (`src/significance/kstest.js`) for
comparing whole distributions, but is not wired into the CLI.

# Continuous measurements

Continuous benchmarking reveals memory leaks and performance regressions in long-running
servers, e.g., from caching or garbage collection.

`nano-watch` does this using online algorithms that update statistics incrementally
without storing all measurements.
