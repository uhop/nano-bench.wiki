# Release notes

Long-form release history for `nano-benchmark`. The
[README](https://github.com/uhop/nano-bench#release-history) carries
cliff-notes; this page is the canonical record covering features, internal
changes, dependency moves, and tooling work.

## 1.0.16 (2026-05-04)

**User Timing API integration.** The `nano-bench` CLI gains a new
`-o` / `--observe` flag that emits `performance.mark` and `performance.measure`
entries at calibration and sampling phase boundaries. Marks are written to the
standard performance timeline and are observable via `PerformanceObserver` or
visible in DevTools / `node --inspect` traces — useful for correlating
benchmark variability with GC pauses, V8 optimization events, etc. Mark and
measure names follow `nano-bench/<function-name>/<phase>`, where phase is
`find-level` (calibration) or `series` / `series-par` (sample collection).
Marks have a small fixed cost per phase (no per-sample overhead), so leaving
`--observe` on does not affect measurement accuracy. Default is off purely to
keep the perf timeline buffer empty for users who don't need the integration.
The deliberate decision to **not** wire `--observe` into `nano-watch` is
because its sample loop is unbounded by default; library users who want to
instrument continuous monitoring should manage their own buffer via the
library API. See the
[nano-bench wiki page](https://github.com/uhop/nano-bench/wiki/nano%E2%80%90bench#user-timing-api-integration)
for the full reference.

**Library API.** The orchestrating runner functions
(`findLevel`, `benchmarkSeries`, `benchmarkSeriesPar`, `measure`,
`measurePar`) accept a new `observe` option (`boolean | string`):
`false` / `undefined` for no instrumentation (default), `true` for the default
label `"default"`, or a string for a custom label. `measure` / `measurePar`
thread the option through to their inner `findLevel` and
`benchmarkSeries(Par)` calls, so a single `observe` argument produces both
calibration and sample-collection entries. Five public function signatures
were refactored from inline-destructured to named-`opts` form so the JSDoc
typedefs attach cleanly.

**`Stats` constructor narrowing.** The `Stats` class constructor (re-exported
from the package main) now reads explicit fields (`data`, `reps`, `time`,
`sorted`) from its argument object instead of using `Object.assign(this,
object)`. The behavioural difference is narrow: extra properties passed at
construction are now silently dropped where they would previously have been
attached to the instance. In practice `Stats` is a result wrapper (constructed
internally and returned to callers), not an extension point, so this should
not break consumers. The change came from adopting `js-check` (see below) and
removing the dynamic-property-assignment trap that produced its only noise.

**`js-check` infrastructure.** Added `tsconfig.check.json` plus an
`npm run js-check` script (and a CI step) that uses `tsc` with `checkJs` +
`noUnusedLocals` + `noUnusedParameters` + `noImplicitReturns` +
`allowUnreachableCode: false` + `allowUnusedLabels: false` to catch unused
vars, undeclared refs, and forgotten return paths in `.js` source files.
Zero new runtime dependencies; reuses TypeScript as a linter. Triage on the
existing 26-file source tree produced 3 errors / 0 real findings, all the
same dynamic-property-assignment pattern on `Stats` (which the constructor
narrowing above resolved as a side-effect). The check runs in CI alongside
`npm test`.

**CI / dependabot housekeeping.** The CI workflow was renamed from
`node.js.yml` to `tests.yml` and gained a top-level `permissions: contents:
read` declaration. The redundant `codeql.yml` was dropped (we now rely on
GitHub's default code scanning). The dependabot config picked up grouping for
both `npm` and `github-actions` ecosystems plus `versioning-strategy:
'increase-if-necessary'` for npm, so dependency updates land as one bundled
PR per ecosystem per cycle instead of one PR per package. Repo description
and topic list on GitHub were brought into line with the npm `description`
and `keywords`, both updated to fold in the cross-runtime story (Node, Deno,
Bun) alongside the statistics angle.

**Dependencies.** Bumped `console-toolkit` 1.2.15 → 1.3.0,
`tape-six` 1.7.13 → 1.9.0, `tape-six-proc` 1.2.8 → 1.2.9, and
`prettier` 3.8.1 → 3.8.3. Added `typescript` 6.0.3 and `@types/node` 25.6.0
as devDeps to back the new `js-check` step. Test count grew from 211 to 218
asserts (+7 covering the new `observe` paths across `findLevel` /
`benchmarkSeries` / `benchmarkSeriesPar` / `measure`).

## Earlier releases

- 1.0.15: _Updated dependencies._
- 1.0.14: _Fixed Kruskal-Wallis post-hoc (Conover-Iman) pairwise comparison
  bug: corrected rank variance computation and critical value distribution.
  Added regression test._
- 1.0.13: _Improved CLI help texts and documentation for brevity and clarity._
- 1.0.12: _Added AI coding skills for writing benchmark files (write-bench,
  write-watch), shipped via npm. Added findLevel() tests. Expanded test
  suite._
- 1.0.11: _Fixed MedianCounter.clone() bug, expanded test suite (204 tests),
  added CodeQL workflow, multi-OS CI matrix, and new Windsurf workflows._
- 1.0.10: _Added Prettier lint scripts, GitHub issue templates, Copilot
  instructions, and Windsurf workflows._
- 1.0.9: _Updated dependencies._
- 1.0.8: _Updated dependencies._
- 1.0.7: _Updated dependencies._
- 1.0.6: _Updated dependencies._
- 1.0.5: _Updated dependencies._
- 1.0.4: _Updated dependencies + added more tests._
- 1.0.3: _Updated dependencies._
- 1.0.2: _Added the `--self` option._
- 1.0.1: _Added "self" argument to utilities so it can be used with Deno,
  Bun, etc._
- 1.0.0: _Initial release._
