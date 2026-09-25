`nano-bench-suite` runs several [bench files](./nano‐bench#file-format), each in its own
process, over one or more passes. It closes with a table: the fastest function in each file,
and in how many passes it was fastest with a significant difference. Significance is measured
within one process, so passes over fresh processes are what show that a direction holds.

# Usage

```txt
$ npx nano-bench-suite --help
Usage: nano-bench-suite [options] <files...>

Run several benchmark files, each in its own process, over one or more passes.

Arguments:
  files          benchmark files or glob patterns

Options:
  -V, --version  output the version number
  --passes <n>   passes over all files (default: 1)
  --io           run nano-bench-io instead of nano-bench
  -h, --help     display help for command

Options after -- go to every run, e.g.: -- -s 200 --gc each
```

- **Files** &mdash; file names or glob patterns. A pattern is expanded by the tool, so a quoted
  pattern works where the shell doesn't expand it. A pattern that matches nothing is an error.
- `--passes` &mdash; how many times to run every file. Default: `1`.
- `--io` &mdash; run [nano-bench-io](./nano‐bench‐io) for every file instead of
  [nano-bench](./nano‐bench).
- Everything after `--` goes to every run: `-- -s 200 --gc each`.

# Examples

```bash
npx nano-bench-suite 'bench/bench-*.js'                 # every file once
npx nano-bench-suite 'bench/bench-*.js' --passes 5      # do the directions hold?
npx nano-bench-suite --io 'bench/io-*.js' -- -r 50      # nano-bench-io, 50 runs per function
```

To run it as the package's benchmark script, add
`"bench": "nano-bench-suite 'bench/bench-*.js'"` to `package.json`.

# Output

Each run's output appears as it would on its own, under a `----- file (pass 2 of 5) -----`
header. The closing `Suite:` table has one row per file:

- **fastest** &mdash; the function that was fastest in the most passes.
- **held** &mdash; in how many passes that function was fastest with a significant difference,
  or `—` for a file with one function.

A [parameterized file](./nano‐bench#parameterized-files) gets a row per value, marked with the
value in brackets.

The exit status is 1 when any run failed; a line counts the failed runs, and their rows are
missing from the table.
