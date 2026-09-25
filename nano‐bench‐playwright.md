`nano-bench-playwright` runs a [bench file](./nano‐bench) in browsers that
[Playwright](https://www.npmjs.com/package/playwright) drives. It serves the
[browser runner](./nano‐bench‐view#running-benchmarks-in-a-browser) on `localhost`, runs the file
in each browser in turn, and prints each browser's results as
[nano-bench-compare](./nano‐bench‐compare) does. Playwright's `webkit` is a WebKit
build of Playwright's own, separate from Safari and Epiphany. To measure those engines, open the
page in them.

# Installation

The driver and the server are optional peer dependencies. Install them next to
`nano-benchmark`, together with the browsers:

```bash
npm install --save-dev tape-six playwright
npx playwright install chromium firefox webkit
```

Without the driver or the server, the command prints the install command and exits with status 1.
A browser that fails to launch is reported with the command that installs it.

# Usage

```txt
$ npx nano-bench-playwright --help
Usage: nano-bench-playwright [options] <file>

Run a bench file in browsers driven by Playwright: one iframe per function,
interleaved rounds. Results are saved under nano-bench-results/ in the root
folder.

Arguments:
  file                     bench file to run (must be inside the root folder)

Options:
  -V, --version            output the version number
  -b, --browser <names>    comma-separated browsers: chromium, firefox, webkit
                           (default: "chromium")
  -m, --ms <ms>            measurement time in milliseconds (default: 50)
  -s, --samples <samples>  number of samples (default: 100)
  -e, --export <name>      name of the export (default: "default")
  -r, --root <folder>      folder to serve (default: the current folder)
  --headed                 show the browser windows
  --timeout <seconds>      give up on a browser after this long (default: never)
  -v, --verbose            show significance test statistics and critical values
  --histogram              show a distribution histogram per function
  --no-emoji               use ASCII fastest/slowest markers (F/S) instead of
                           emoji
  -h, --help               display help for command
```

- `--browser` &mdash; one or more browsers, separated by commas. The browsers are `chromium` (the default), `firefox`, and `webkit`.
- `--ms` &mdash; the measurement time of one sample, in milliseconds.
- `--samples` &mdash; the number of samples of each function.
- `--export` &mdash; the export that holds the functions.
- `--root` &mdash; the folder to serve. The bench file must be inside it, and bare imports resolve
  through its import map.
- `--headed` &mdash; show the browser windows instead of running headless.
- `--timeout` &mdash; give up on a browser after this many seconds. By default, a run has no
  time limit.
- `--verbose`, `--histogram`, and `--no-emoji` &mdash; passed to
  [nano-bench-compare](./nano‐bench‐compare), which prints the results.

# How a run works

1. The command starts the server on a free `localhost` port. The page is therefore cross-origin
   isolated, and its timer steps 5&ndash;20&nbsp;&micro;s.
2. For each browser, one after another, it opens the page, which runs every function in its own
   iframe in interleaved rounds. Browsers run one at a time, because parallel runs share cores and
   the turbo budget and bias each other.
3. On a terminal, a progress bar follows the run.
4. The page saves its results to `nano-bench-results/<bench>-<browser>.json` under the root, and
   the command prints them.
5. At the end, the command lists the saved files. The exit status is 1 when a browser failed to
   launch, the run reported an error, or the timeout expired.

To compare the browsers with each other, pass the saved files to
[nano-bench-compare](./nano‐bench‐compare). Functions with the same name pair across files.

# Examples

```bash
npx nano-bench-playwright bench/bench-sort.js
npx nano-bench-playwright bench/bench-sort.js -b chromium,firefox,webkit -s 50
npx nano-bench-compare nano-bench-results/bench-sort-*.json
```
