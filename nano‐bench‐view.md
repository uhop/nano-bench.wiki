`nano-bench-view` serves a browser viewer for saved [nano-bench](./nano‐bench) results JSON
files. The viewer plots each function's sample distribution and repeats the summary,
the comparability warnings, and the significance matrix of
[nano-bench-compare](./nano‐bench‐compare), computed by the same code from the same saved
samples.

> [!WARNING]
> The server is a development tool. It isn't hardened and isn't meant for general web serving:
> it serves every file under the root folder, without authentication, to anyone who can reach
> it, and anyone who can reach it can write results files under `nano-bench-results/`. You are
> responsible for its security, and outside `localhost` you are on your own.

# Installation

The server comes from [tape-six](https://www.npmjs.com/package/tape-six), an optional peer
dependency. Install it next to `nano-benchmark`:

```bash
npm install --save-dev tape-six
```

Without it, `nano-bench-view` prints that install command and exits with status 1.

# Usage

```txt
$ npx nano-bench-view --help
Usage: nano-bench-view [options] [files...]

Serve a browser viewer for nano-bench results JSON files found under the root
folder.

Arguments:
  files                results files to open directly (must be inside the root
                       folder)

Options:
  -V, --version        output the version number
  -r, --root <folder>  root folder to serve and search for results (default: the
                       current folder)
  --host <host>        interface to listen on (default: "localhost")
  -p, --port <port>    port to listen on (default: 3000)
  --show-dot-files     show dot-files in folder listings
  --trace              log every request
  -h, --help           display help for command

The server is a development tool: it is not hardened and must not serve the open web.
You are responsible for its security; outside localhost, you are on your own.
```

- `files` &mdash; results files to open directly. The printed viewer URL carries one
  `?view=<path>` parameter for each file.
- `--root` &mdash; the folder to serve. The viewer lists every nano-bench results file under
  it, skipping dot-folders and `node_modules`.
- `--host` &mdash; the interface to listen on. Anything other than `localhost`, `127.0.0.1`, or
  `::1` exposes the server beyond this machine and prints a warning at startup.
- `--port` &mdash; the port. If it is in use, the command says so; pick another one.
- `--show-dot-files` &mdash; list dot-files in folder listings.
- `--trace` &mdash; log every request.

## Remote machines

When the results live on another machine, run `nano-bench-view` there and forward its port
over SSH instead of listening on a public interface:

```bash
ssh -L 3000:localhost:3000 HOST
npx nano-bench-view
```

Replace `HOST` with the remote machine. Then open `http://localhost:3000/` in a local browser.

# The viewer

The root URL opens the results picker. It lists the result files on the server with their
series, creation time, and runtime. Select one file to view it, or several to compare them. A
file input opens results from the local computer; the browser reads them and uploads nothing.

A view shows these sections:

- **Files** &mdash; source file, creation time, runtime, OS, CPU, and parameters of each file,
  including a parameter value and a load mode.
- **Warnings** &mdash; differences in environment, parameters, or function bodies across
  files, as in `nano-bench-compare`, and a note for a distribution that looks multimodal.
- **Summary** &mdash; median, CI, spread, op/s, and batch size of each series, recomputed
  from the samples with the recorded seed. All rows share one time unit.
- **Scaling** &mdash; when the files are runs of one
  [parameterized file](./nano‐bench#parameterized-files), the median of every function at
  every value.
- **Load** &mdash; for a [nano-bench-io load run](./nano‐bench‐io#load), the calls and calls
  per second of each function, and for an open loop the dropped calls, the median service time,
  and the harness's start lag.
- **Settle** &mdash; for a `nano-bench-io --settle` run, each pair's verdict with its ratio
  CI.
- **Metrics** &mdash; for a `nano-bench-io -M` run, the median per run of each system metric.
- **Clusters** &mdash; for each distribution the dip test flags as multimodal, its clusters
  from a kernel density estimate: weight, median with its CI, and range. A color swatch marks
  each cluster, and the histogram colors the cluster's bars to match. The number of modes is a
  heuristic.
- **Distribution** &mdash; one histogram row per series, with the median as a line, the
  median's CI as a bar on top of it, and the spread shaded. Hold the pointer over a column to see its range and count.
- **Significance** &mdash; the test, the effect size for a pair (or a matrix of them for three or more), and the pairwise matrix. Read
  a row against a column: the row is faster or slower than the column.

Several files are compared as in `nano-bench-compare`: same-named series pair across files.

## Axis modes

The distribution chart has five modes:

- **Auto** &mdash; logarithmic when the pooled 1st&ndash;99th percentile range spans more
  than 20 times, otherwise linear.
- **Linear** &mdash; one linear axis for every series.
- **Log** &mdash; one logarithmic axis for every series.
- **Per row** &mdash; each series on its own linear axis. Use it when series are orders of
  magnitude apart: shapes become comparable, positions don't.
- **Violin** &mdash; a smoothed density of each series, mirrored around its row and scaled to its
  own peak, on one axis (logarithmic when Auto would be).

The chosen mode is kept in the page URL (`axis=linear`, `log`, `rows`, or `violin`), so a
shared link opens with it.

## Theme

The page follows the operating system's light or dark theme. The switch in the header
overrides it with **Light** or **Dark**; **Auto** returns to the system setting. The choice is
saved in the browser.

# Running benchmarks in a browser

The same server runs [bench files](./nano‐bench) in the browser. The start page lists the bench
files under the root, named `bench/bench-*.js` or `*.bench.js`. Select one to run it. To run a
file from the local computer, click **Open a bench file…** or drop the file on the page. To run
a few lines, paste them into **Paste bench code** and click **Run the pasted code**.

A run proceeds as follows:

1. Each function loads in its own iframe, with its own global object and module instance. The
   iframes share the tab's thread and heap.
2. Each function is calibrated to 50&nbsp;ms per sample.
3. The runner takes one sample of each function per round, rotating which one goes first, as
   `nano-bench` does. A progress bar and a table of medians so far show the run.
4. The results are saved to `nano-bench-results/<bench>-<browser>.json` under the root and open
   in the viewer. If saving fails, the page shows them with a download link.

**Run each function in a cross-site frame** loads every function's iframe from the other
loopback name: `127.0.0.1` for a page on `localhost`, and the other way round. A browser that
isolates sites then gives each function its own process, so one function's garbage and JIT
state stay away from another's. Chromium with site isolation and desktop Firefox do this
(measured 2026-09-24); WebKit does not. The option needs the page on `localhost` or
`127.0.0.1`; in a run URL it is `frames=cross`. The results record which kind of frame ran and
whether the frames were cross-origin isolated.

Keep the tab visible while it runs: the runner pauses while the tab is hidden and records how
many times it paused. **Stop** ends the run early and keeps the samples taken so far.

To change the sample length or count, add `ms` or `samples` to the run URL. To run a named
export other than `default`, add `export`:

```txt
http://localhost:3000/--nano-bench/web-app/?run=bench/bench-sort.js&samples=50
```

## Timer precision

The server sends every page with the headers that make it cross-origin isolated. Isolation
gives `performance.now()` a step of 5&nbsp;&micro;s in Chromium and 20&nbsp;&micro;s in Firefox
and Playwright's WebKit, instead of 100&nbsp;&micro;s or 1&nbsp;ms (measured 2026-09-24). The results record whether the page was
isolated and the step it measured.

Browsers isolate a page only when it comes over HTTPS or from `localhost`. To run benchmarks on
a remote machine, open the page through an SSH tunnel, as described in
[Remote machines](#remote-machines). Opened as `http://HOST:3000/`, the run still works, but the
page shows a warning with the timer step, and the viewer and `nano-bench-compare` repeat it for
the saved file.

## Limitations

- A local, dropped, or pasted bench file runs from a blob URL, so it can't import other local files. Bare imports
  resolve through the project's import map. To bench a file with relative imports, put it
  under the root.
- Browsers expose no CPU time, so the contention warning of `nano-bench` isn't available.
- To run the page from the command line, use [nano-bench-playwright](./nano‐bench‐playwright)
  or [nano-bench-puppeteer](./nano‐bench‐puppeteer).

# Folder listings

A folder URL without an `index.html` file shows a directory listing: folders first, then
files, with size and modification time. JSON files carry a **view** link into the viewer. The
root lists at `/?list`, because `/` itself opens the viewer.

# Example

```bash
npx nano-bench bench-strings-concat.js --json runs/before.json
# ...change the code...
npx nano-bench bench-strings-concat.js --json runs/after.json

npx nano-bench-view runs/before.json runs/after.json
```
