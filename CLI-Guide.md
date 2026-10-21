# Command-Line Interface (CLI) Guide

The command-line interface lives in `app/cli.py`. Run it **as a module from the repository root**:

```bash
python -m app.cli file.ddd
```

> **Do not run it as a file path.** `python app/cli.py` (or `python app/cli.py --help`) fails with `ModuleNotFoundError: No module named 'core'`, because the repository root is not then on the import path. Alternatively, run `python -m app.cli` always.

`app/main.py` is a **compatibility entry point** that just delegates to the same CLI (`from app.cli import main`). It is not a separate, "advanced", or "minimal" CLI — it accepts exactly the same options.

The CLI output is always **English**: the interface language and the *Translate file
contents* preference do not apply to it, and neither do they change the files it
writes.

---

## Basic Usage

### Default: the JSON on standard output

```bash
python -m app.cli file.ddd
```

With no output flags, the CLI prints the **compact human summary** and the **full JSON**. The JSON owns standard output and the summary goes to standard error, so the parsed structure can be piped straight into another tool while a human reading the terminal still sees both:

```bash
python -m app.cli file.ddd | jq '.metadata.integrity_check'
```

### Summary only

```bash
python -m app.cli file.ddd --summary
```

Prints the same human summary but suppresses the JSON on stdout.

### JSON output to a file

```bash
python -m app.cli file.ddd --json output.json
```

`--json` (and `--pdf`, `--excel`, `--csv`) accept an **optional** path. If you omit it, an auto-named file is created **in the current working directory**:

```bash
python -m app.cli file.ddd --json
# Creates something like: file_20260612_143022.json
```

Auto names are `<basename>_<timestamp>.<ext>` and are second-granular: a second run in the same second gets a numeric suffix (`file_20260612_143022_1.json`) so an auto name never overwrites. This non-colliding behaviour applies **only to auto names** — an **explicit** path is used exactly as given (so `--json report.json` **can overwrite** an existing file), with one exception: `-` means standard output.

```bash
python -m app.cli file.ddd --json - > parsed.json
```

When a file is written, the CLI also prints the generated-file list (unless `--quiet`).

### Export formats

```bash
python -m app.cli file.ddd --excel report.xlsx   # multi-sheet workbook
python -m app.cli file.ddd --pdf   report.pdf    # formatted PDF report
python -m app.cli file.ddd --csv   report.csv    # section-block CSV
```

PDF and Excel need `reportlab` and `openpyxl`. Both are installed by
`requirements.txt` and included in the packaged builds; in a source checkout without
one of them that format is skipped, the failure is reported on standard error as a
`Warning: …` line (for a missing `reportlab`: `Warning: PDF export requires
reportlab (pip install reportlab): …`; other failures read `Warning: … generation
failed: …`), the other formats are still written, and the process exits `1`. CSV and JSON need nothing extra.

### All formats at once

```bash
python -m app.cli file.ddd --all output_dir/
```

`--all` writes JSON, PDF, Excel, and CSV. Rules:

- With an explicit directory, the four files are written into it (created if needed). If the path exists and is **not** a directory, the CLI stops with an error.
- With no value (`--all`), the directory is `<basename>_output`.
- An **explicit** format path overrides `--all` for that format. For example, `--all out/ --json custom.json` writes `custom.json`, and the PDF/Excel/CSV into `out/`.

### Verbose output

```bash
python -m app.cli file.ddd --verbose --summary
```

`-v` / `--verbose` raises the parser's own diagnostics to debug level and prints full tracebacks on errors.

---

## Complete Option Reference

| Flag | Argument | Description |
|------|----------|-------------|
| `file` | path (positional) | Path to the `.ddd` file to analyze |
| `--json` | `[FILE]` | Generate JSON output (optional output path; auto-named if omitted) |
| `--pdf` | `[FILE]` | Generate PDF report (optional output path) |
| `--excel` | `[FILE]` | Generate Excel report (optional output path) |
| `--csv` | `[FILE]` | Generate CSV report (optional output path) |
| `--all` | `[DIR]` | Generate all formats into a directory (default `<basename>_output`) |
| `--summary` | — | Show the compact text summary on screen |
| `--version` | — | Print the reader version (`TachoReader 2.9.0`) and exit |
| `-v`, `--verbose` | — | Verbose debug output |
| `-q`, `--quiet` | — | Suppress screen output (the default summary+JSON stdout and the generated-file list); `--json -` still writes the JSON to standard output |

### What `--quiet` does and does not do

- **Suppresses** the default summary+JSON stdout, an explicitly requested `--summary`, and the "generated files" listing.
- **Does not suppress** `--json -`: that flag explicitly asks for the JSON on standard output, so `-q --json -` still prints the payload there. This is the one exception; redirect it if only the file matters (`--json out.json --quiet`).
- **Does not suppress** warnings and errors, which always go to **standard error**. So a run that only writes files can still print messages to stderr.

### Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success (also `--help` and `--version`) |
| `1` | File not found, a parsing error, a file that carries no decodable tachograph structure (`Error: no tachograph structure was decoded` — no card, VU or certificate record could be decoded from it), an export failure, or an invalid `--all` path (exists but is not a directory, or the output directory cannot be created) |
| `2` | Command-line usage error (argparse) — for example a missing positional `file` or an unknown option |

Usage errors are reported by argparse, which exits `2`; the file/parse/export failures above exit `1`. There is no separate code for a "successful parse with warnings" — warnings go to stderr but do not change the exit status.

---

## Machine-readable use

For scripting, pipe the default stdout straight into a parser (the summary goes to standard error), or ask for a JSON file and parse that:

```bash
python -m app.cli file.ddd | jq '.driver'
python -m app.cli file.ddd --json - | jq '.metadata.integrity_check'

python -m app.cli file.ddd --json parsed.json --quiet
jq '.activities[].date' parsed.json
```

`--quiet` keeps stdout clean while `--json parsed.json` writes the structured result, and `--json -` writes it to stdout. The JSON is written with a bytes-aware encoder, so binary fields are rendered as hex rather than failing.

---

## Batch processing

The CLI processes one file per invocation. Loop in the shell:

```bash
for f in DDD/*.ddd; do
  python -m app.cli "$f" --json "${f%.ddd}.json" --quiet
done
```

Here each `--json` target is an **explicit** path, so it is written exactly as derived from the loop variable (and would overwrite a file of the same name). Pick output names you control, or use `--json` **without an output path** to let the CLI generate non-colliding auto names in the current directory (that already suppresses the default summary and JSON stdout; add `--quiet` if you also want to suppress the generated-file listing).

---

## See also

- [Export Guide](Export-Guide) · [GUI Guide](GUI-Guide) · [Troubleshooting](Troubleshooting)
- Source: [`app/cli.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/cli.py) · [`app/main.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/main.py)
