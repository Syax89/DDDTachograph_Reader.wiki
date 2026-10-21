# Troubleshooting

---

## "File not recognized" or parsing fails

**Symptom**: the application shows an error when loading a file, or the parsed data is empty.

**Possible causes and fixes**:

1. **The file is not a raw tachograph download**: the reader expects the raw binary download from a card or vehicle unit. Files with other extensions such as `.esm`, `.tgd`, `.c1b`, and `.v1b` are usually the *same* EU download under a different name — open them via **All Files** in the dialog (or rename to `.ddd`). See the [FAQ](FAQ) for the exception: files whose payload is wrapped or compressed must be extracted first, because the reader does not decompress or convert proprietary exports.
2. **File is corrupted or truncated**: for VU downloads the reader reports TREP completeness and, when data is genuinely missing, shows a **CORRUPTED / PARTIAL FILE** view with what could be recovered. If the file looks truncated or fails at the very first bytes, **download it again** from the card/unit rather than trying to repair it.
3. **Unsupported or non-standard data**: a file may parse only partially if it uses record formats the parser does not recognise (for example a newer or manufacturer-specific tag layout). The reader reports the blocks it could not interpret as unparsed byte ranges in the **Raw / Unparsed Data** section. It does **not** guarantee that a gap in the parsed output means the file is a known, simply-unsupported generation — only that those bytes were not decoded — so inspect the ranges rather than assuming a specific cause.

---

## Unparsed / Unknown data

**Symptom**: a file parses, but some bytes are reported as unknown.

**What this means**: regions could not be interpreted by the parser. They are classified as padding **or** tracked unknown ranges and listed in **Raw / Unparsed Data** — never silently dropped.

**What to do**:

- Inspect the reported unknown/unparsed ranges, and check the **File Integrity** dialog for **salvage** entries and **parse warnings** (a failed parser phase can leave data undecoded). These are the signals that tell you what the bytes are.
- Do **not** assume a small unknown range is harmless padding. Only runs of a single padding byte (`0x00`, `0xFF`, `0x55`) are classified as padding; anything else is genuinely undecoded and may matter.
- If a large portion is unknown, the file may use a new or proprietary tag format. Open an issue (with anonymized details) so support can be added.

---

## Integrity warning: partial chain or "Missing ERCA"

**Symptom**: the file's integrity status shows a partial/unverified result or a missing-root note instead of a clean "verified" state.

**Explanation**: a trusted root certificate needed to complete the file's signature chain is not available, so the chain is only **partially anchored** or **local-only** (a chain that is internally consistent but not anchored to a trusted root). The data is still **readable**, but its **authenticity is not proven** — a locally consistent chain is not by itself trustworthy.

**What to do**: the application ships with root certificates in the repository's [`certs/`](https://github.com/Syax89/DDDTachograph_Reader/tree/master/certs) folder:

```
certs/
├── EC_PK.bin, EC_PK.pem, EC_PK.txt   # G1 (Annex 1B) ERCA public key (+ description)
├── ERCA Gen2 (1) Root Certificate.pem (+ .txt description)
└── README.txt                        # expected file names and formats
```

If a certificate generation is genuinely missing, obtain it from the official **EU Joint Research Centre** digital tachograph pages at [dtc.jrc.ec.europa.eu](https://dtc.jrc.ec.europa.eu/) and place it in `certs/` using the names described in `certs/README.txt`. **Do not disable signature verification, and do not substitute arbitrary or untrusted keys** — either would defeat the point of the check. If verification still cannot complete, treat the file's authenticity as unproven and report it if you believe the certificate should be present.

---

## Integrity warning: "Invalid Certificate Chain"

**Symptom**: the integrity status shows a red failure.

**Explanation**: the signature check ran and **failed**. This can indicate tampering **or** a corrupted download.

**What to do**: if you trust the source of the file, download it again from the card/unit and re-check. If the failure persists, treat the file's authenticity as unverified. Open the **File Integrity** dialog for the full breakdown (TREP completeness, chain result, EF signatures).

---

## GUI won't start

**Symptom**: running `python -m app.gui` errors out, or no window appears.

Work through these in order:

1. **Use the same virtual environment for everything.** Activate the venv you installed into, then run with its interpreter. Mixing a system Python with a venv installs is the most common cause of "module not found":
   ```bash
   # POSIX
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   python -m app.gui
   ```
   ```powershell
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   python -m app.gui
   ```

2. **Python version**: the application requires **Python 3.10 or later**:
   ```bash
   python --version
   ```

3. **Tcl/Tk / display problems** (these are OS components, not pip packages — reinstalling requirements will not fix them):
   - **macOS**: a Python installed via Homebrew needs matching Tk bindings. Install the Tk package that matches your interpreter's version (for example `brew install python-tk@3.12` for Python 3.12; the plain `python-tk` formula tracks Homebrew's default Python). Recreate the venv afterwards so it picks up Tk. Confirm the binding directly by running `python -m tkinter` — it should open a small test window.
   - **Linux**: install Tk for your distribution (for example `sudo apt install python3-tk`), and make sure you have a graphical display. A headless server or an SSH session without X forwarding (and without `$DISPLAY`) cannot show the window; run the GUI where a desktop session is available.
   - Error text like `No module named '_tkinter'` or `no display name and no $DISPLAY environment variable` points to one of the above — not to a missing pip package.

4. **Missing Dependencies**: install everything with the same interpreter:
   ```bash
   python -m pip install -r requirements.txt
   ```

---

## The Window Seemed Frozen While Opening a File (macOS)

**Symptom**: after choosing a file in the macOS file dialog the window stops
responding for several seconds — the progress bar sits still and clicks do nothing —
and then the file appears.

**What changed**: opening a file no longer lets the render pump the Tk event loop on
macOS. The window repaints with idle tasks only and moves the busy bar itself, the
parse starts only after the system file dialog has closed, the garbage collector is
paused while a file is parsed and drawn, and the tree column is fitted from a
handful of measurements instead of one per node. Linux and Windows never had this
behaviour and are unchanged.

**If it still happens**: the reader notices a real stall by itself, and there are
two ways to capture more.

1. **`~/ddd-reader-stall-report.txt`** — written by the application on its own when
   the main thread stays in the same place for three seconds, once per session, and
   its path is printed to standard error. It holds the platform, the Python and Tk
   versions, the stack the window was stuck in and the last recorded load steps — no
   file names, paths, card numbers or driver data — and a normal session writes no
   report at all. A system dialog waiting for you and Tk's own event loop are not
   treated as stalls. Attach it to an issue.
2. **`DDD_TRACE_LOAD=1`** writes a live trace of each open to
   `~/ddd-reader-load-trace.txt`: the extension, size, generation and record counts
   of each stage, never contents, names or directories. Start the application from
   the Terminal so the variable reaches it:

   ```bash
   DDD_TRACE_LOAD=1 /Applications/TachoReader.app/Contents/MacOS/TachoReader
   ```

   Open two files in a row and send that file back with the stall report.

`DDD_PUMP_MODE=events` puts the old event-pumping render back for one run, which is
how to confirm that the pump is the cause; `DDD_PUMP_MODE=idle` restores the default
on macOS. It is a support switch, not a setting to keep.

---

## "ImportError: No module named X"

**Symptom**: a Python import error when running from source — most often `ModuleNotFoundError: No module named 'core'`.

**Cause and fix**:

- **`No module named 'core'` or `No module named 'app'`** means you ran a file by path (`python app/cli.py`, `python app/gui.py`) instead of as a module. Run it as a module from the repository root:
  ```bash
  python -m app.cli file.ddd
  ```
  ```bash
  python -m app.gui
  ```
- For any other missing package, install the requirements **into the active virtual environment**:
  ```bash
  python -m pip install -r requirements.txt
  ```

Note: `reportlab` is only needed for PDF export and `openpyxl` only for Excel export — JSON output and CSV export work without them. `cryptography` is **required** for normal parsing and is installed by `requirements.txt`.

---

## Drag & drop does nothing

**Symptom**: dropping a `.ddd` file on the window has no effect, and the empty pane
shows no "or drop it here" hint.

**Explanation**: drag & drop comes from the optional `tkinterdnd2` package and the
`tkdnd` binary it ships with. When either is missing, the application starts
normally with the feature silently off — no hint, nothing else changed.

**What to do**: when running from source, install the requirements
(`python -m pip install -r requirements.txt`) and restart; the packaged builds
include it. **Open DDD file** and the recent-files list always work.

---

## The language did not change

**Symptom**: a language was picked but the window still shows the old one, or the
tick jumped back.

**Explanation**: switching language restarts the application window in the new
language and reopens the file you were viewing. The switch is refused — and the
menu returns to the active language — while a file is being parsed, drawn or
exported, so no work is lost. The same happens if the per-user settings file cannot
be written; a warning is shown.

**What to do**: wait until the file is on screen (or the export finished) and choose
the language again. If the warning returns, make sure the settings file is writable:
`%APPDATA%\TachoReader\settings.json` on Windows,
`~/Library/Application Support/TachoReader/settings.json` on macOS,
`~/.config/TachoReader/settings.json` on Linux (`$XDG_CONFIG_HOME/TachoReader/settings.json` when `XDG_CONFIG_HOME` is set).

The **Translate file contents** tick under the language list is different: it does
not restart anything, it re-renders the open file in place, so it changes the cells
rather than the window's own text.

---

## Recent files is empty, or a file disappeared from it

**Symptom**: the empty pane shows no **Recent files**, or a file used yesterday is
missing.

**Explanation**: the list holds the last 8 files that were parsed **successfully**,
and only shows the ones that still exist. A file on an unplugged USB stick or a
deleted download is hidden without being forgotten, so it returns once the drive is
mounted again; a file that failed to parse is never added.

**What to do**: open the file from its current location; it is recorded again. The
history lives in the same per-user `settings.json` as the language.

---

## "Export Unavailable" when saving a PDF or Excel file

**Symptom**: the Export menu shows a warning instead of asking where to save.

**Explanation**: PDF export needs `reportlab` and Excel export needs `openpyxl`. When
one is missing — typically in a source checkout — that format is unavailable and the
dialog says so. CSV and JSON keep working.

**What to do**: `python -m pip install -r requirements.txt`, or install the single
package. The packaged Windows, macOS and Linux builds include both.

---

## Performance tips for large files

Large `.ddd` files (many days of data, or VU files with detailed speed blocks) may take longer to process:

1. **Use the CLI for batch processing**: it is faster than the GUI for processing many files in a shell loop.
2. **Export to JSON first, then analyze**: parse once to JSON, then use the JSON for repeated analysis instead of re-parsing the binary `.ddd`.
3. **The GUI stays responsive**: a progress bar in the status bar keeps moving while a file loads, and Open/Export are disabled only until the file is on screen. If the window really does freeze on macOS while a file opens, see [The Window Seemed Frozen While Opening a File](#the-window-seemed-frozen-while-opening-a-file-macos) — the reader writes a report you can send.

---

## Still having issues?

1. Run with verbose logging to capture detailed error information (same interpreter/venv):
   ```bash
   python -m app.cli file.ddd --verbose --summary
   ```
2. Check the [FAQ](FAQ) for other common questions.
3. Open a [GitHub issue](https://github.com/Syax89/DDDTachograph_Reader/issues) with the verbose output and a description of your environment (OS, Python version, file generation).

> **Before posting anything, redact it.** `.ddd` files, exports (JSON/Excel/CSV/PDF), console logs, and screenshots can all contain personal data — names, card numbers, plates, and GPS positions. Anonymize or strip these first. Never share a real driver's file, and do not attach a full unredacted report.

---

## See also

- [Installation](Installation) · [FAQ](FAQ)
- Source: [`certs/README.txt`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/certs/README.txt) · [`app/cli.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/cli.py) · [`core/utils/logger.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/utils/logger.py)
