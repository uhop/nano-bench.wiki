`nano-bench-view` serves a browser viewer for saved [nano-bench](./nano‐bench) results JSON
files. The viewer plots each function's sample distribution and repeats the summary,
the comparability warnings, and the significance matrix of
[nano-bench-compare](./nano‐bench‐compare), computed by the same code from the same saved
samples.

> [!WARNING]
> The server is a development tool. It isn't hardened and isn't meant for general web serving:
> it serves every file under the root folder, without authentication, to anyone who can reach
> it. You are responsible for its security, and outside `localhost` you are on your own.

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

- **Files** &mdash; source file, creation time, runtime, OS, CPU, and parameters of each file.
- **Warnings** &mdash; differences in environment, parameters, or function bodies across
  files, as in `nano-bench-compare`, and a note for a distribution that looks multimodal.
- **Summary** &mdash; median, CI, spread, op/s, and batch size of each series, recomputed
  from the samples with the recorded seed. All rows share one time unit.
- **Distribution** &mdash; one histogram row per series, with the median as a line, the
  median's CI as a bar on top of it, and the spread shaded. Hold the pointer over a column to see its range and count.
- **Significance** &mdash; the test, the effect size for a pair, and the pairwise matrix. Read
  a row against a column: the row is faster or slower than the column.

Several files are compared as in `nano-bench-compare`: same-named series pair across files.

## Axis modes

The distribution chart has four axis modes:

- **Auto** &mdash; logarithmic when the pooled 1st&ndash;99th percentile range spans more
  than 20 times, otherwise linear.
- **Linear** &mdash; one linear axis for every series.
- **Log** &mdash; one logarithmic axis for every series.
- **Per row** &mdash; each series on its own linear axis. Use it when series are orders of
  magnitude apart: shapes become comparable, positions don't.

## Theme

The page follows the operating system's light or dark theme. The switch in the header
overrides it with **Light** or **Dark**; **Auto** returns to the system setting. The choice is
saved in the browser.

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
