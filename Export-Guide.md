# Export Guide — Formats and Best Practices

The DDD Tachograph Reader produces four exports. They fall into two groups:

- **JSON** — the **full structured result** of the parser, intended for machines and for archival of the parsed data. It carries every decoded field, the coverage accounting, the signature-verification results, and the raw tag data.
- **Excel / CSV / PDF** — **formatted reports** built on a shared presentation layer (readable timestamps, humanised column names, full English country names for nations, nested structures rendered as text). They are for reading and sharing; they are *not* a byte-for-byte dump of the file.

All three formatted reports present the same sections consistently.

---

## JSON (.json)

**What it contains**: the complete parsed result — `metadata`, `driver`, `vehicle`, all activity records, vehicles used, events, faults, places, calibrations, GNSS data, VU records, the `coverage` accounting, `signature_verification` / `ef_signature_verification`, certificates, and `raw_tags`.

**Best for**:
- Programmatic processing and integration (import this, not the CSV)
- Full-fidelity archival of the *parsed* data for later re-analysis
- Developers who need the complete structure

**How to export**:
- GUI: **Export → JSON (.json)**
- CLI: `python -m app.cli file.ddd --json output.json`

Binary fields are serialized as hex by a bytes-aware encoder, so a JSON export does not fail on raw `bytes` fields.

**Example structure** — an *abridged* excerpt of a real export, produced by running the CLI on the public synthetic sample `mock_g2_card.ddd` (a mock G2 driver card generated from this repository's generator). Only the metadata and coverage keys are shown; a real export carries far more:

```json
{
  "metadata": {
    "filename": "mock_g2_card.ddd",
    "generation": "G2 (Smart)",
    "integrity_check": "Invalid Certificate Chain",
    "app_version": "<reader version>"
  },
  "coverage": {
    "byte_accounted_pct": 100.0,
    "unknown_bytes": 0,
    "unknown_pct": 0.0,
    "structurally_identified_pct": 100.0
  }
}
```

This real fragment shows that byte accounting and authenticity are **independent**: the sample is 100% byte-accounted yet reports **Invalid Certificate Chain**, because coverage is a statement about how bytes map to structures, not about whether the signature chain is trusted. Remember that reader output is **not anonymized** — a real export contains the actual identity, activity, and vehicle values.

> The original `.ddd` binary remains the authoritative artifact for archival and any legal purpose. A JSON or formatted export reflects one parse and is **not** a cryptographic replacement for the signed original.

---

## Excel (.xlsx)

**What it contains**: a multi-sheet workbook:

| Sheet | Contents |
|-------|----------|
| **Summary** | Every summary fact (file, driver, vehicle, coverage), the parse/integrity problem rows tinted, a warnings-and-limits block, and an index of every sheet with its row count and an internal link |
| **TREP Signatures** | Per-block (TREP) signature verification details — present only for VU files |
| **VU Certificates** | The VU (CVC) certificates found in the file, when present. Driver-card certificates instead appear as the ordinary *Driver Card Certificates* data-section sheet. |
| **Daily Activities** | One row per day: date, odometer, Drive/Work/Rest/Available/Unknown/Total |
| **Monthly Activities** | The monthly subtotal rows of the same report, one highlighted row per month |
| **One sheet per data section** | Events, faults, places, GNSS records, calibrations, etc. |
| **Key/value sheets** | Card application, VU information, sensor identification, IC chip, … |

Sheets have a wrapped header band, a frozen header row, auto-filters, hidden
gridlines, alternating row stripes, print setup (landscape, fit to one page wide,
header repeated) and column widths that leave room for the filter button.

**Typed cells.** A column is typed only when its meaning is known, and a value only
when it is exactly the shape the report prints: day dates and UTC timestamps become
date/date-time cells (a timestamp keeps its zone in the format, `2024-11-26 04:28Z`,
because Excel has no time zones), odometers and measured speeds become numbers, and
the activity duration columns become `[h]:mm` durations so a monthly `48:00` stays a
duration. Identifiers — card numbers, licence numbers, VINs, serials, plates,
certificate references, hex material, codes and counters — stay text and keep their
exact characters, and `N/A`, placeholders or malformed values are never guessed into
a date or a number.

**Row limit.** Each data section is capped at **50,000 report rows**, counted on the
shared report rows *including* the monthly subtotals and applied before the
daily/monthly split. A capped section now **discloses the cut inside the workbook**:
on its own sheet ("Row limit: 3 of 7 rows exported …") and in the Summary, with the
exported and available row counts and a pointer at the JSON export or the original
file. The key/value sheets, the TREP signature list and the VU certificate list are
not capped.

**Known limitation — very long Summary values.** Excel cannot make a row taller than
409.5 pt, about 27 wrapped lines at the Summary's column width. A Summary value
longer than that is clipped visually, on screen and in print, while the cell keeps
the full text. No data is lost — the same value is in the JSON — but the row cannot
be read in one glance.

**Best for**:
- Sharing reports with non-technical staff
- Filtering and sorting data by date or activity type
- Pivot-table analysis

**How to export**:
- GUI: **Export → Excel (.xlsx)**
- CLI: `python -m app.cli file.ddd --excel report.xlsx`

---

## CSV (.csv)

**What it contains**: all data sections in **one file**, written **section-block style** rather than as a single rectangular table:

- A `DDD TACHOGRAPH REPORT` title and a summary field/value block,
- then, for each section, a `=== SECTION NAME ===` title row, an optional description, its own header row, its rows, and a blank separator line.

Format details:

- **Semicolon-delimited** (`;`) — not comma-delimited.
- **UTF-8 with BOM** (`utf-8-sig`), so Excel opens accents correctly.

Because it is block-structured, CSV is well suited to quick inspection and to record-oriented pipelines. For a single machine-readable structure, use **JSON** instead.

**Best for**:
- Quick data inspection in a spreadsheet
- Feeders that read one section block at a time

**How to export**:
- GUI: **Export → CSV (.csv)**
- CLI: `python -m app.cli file.ddd --csv report.csv`

---

## PDF (.pdf)

**What it contains**: an A4 **landscape** report in three parts.

1. **Cover** — file name, source and generation, when the report was generated, the
   activity period taken from the daily records (UTC, and explicitly not a claim
   about the download's retention period), the identity facts, the file state
   (integrity, download completeness and every partial-parse warning the parser
   recorded) and a totals grid: Drive, Work, Rest, Available, Unknown and Total in
   `h:mm`, plus days with activity, events and faults.
2. **Operational sections** — **Daily Activities** month by month (each month on its
   own page, `h:mm` durations, bold shaded monthly subtotals), then the remaining
   record sections in their usual order.
3. **Technical Appendix** — signature checks, certificates, calibrations and
   workshops, unit/sensor/card identification, and a closing *File & Parse Details*
   block (file size, byte coverage, reader version).

Records wider than ten columns (calibrations, certificates, power interruptions, VU
identifications) are printed as one field/value card per record, numbered, instead of
being squeezed into unreadable columns; a card longer than a page repeats its record
number and header. Blank and header-only trailing pages are gone, and a long file
name is shortened in the footer rather than run into the page number.

**Row limit.** Each list section — the daily activity table and every record table —
stops at **1,500 rows** and says so on the page, naming the rows exported and
pointing at the JSON export. The monthly subtotal rows are rows of the same cap, so a
month cut before its subtotal is labelled as partial instead of being shown with an
empty name, and a capped section whose retained rows carry no displayable value still
discloses the cut. The cover's totals are computed from **every** daily record in the
input, so they can exceed the capped tables below them. Dictionary sections and the
special TREP / VU-certificate lists are not capped. Use **JSON** when you need every
parsed row.

**Best for**:
- Reports for record-keeping
- Printed records for physical archives

**How to export**:
- GUI: **Export → PDF (.pdf)**
- CLI: `python -m app.cli file.ddd --pdf report.pdf` (uses `reportlab`, installed by `requirements.txt`)

---

## GPX and KML (.gpx, .kml)

GNSS positions for a map application (generation 2 / 2.2 files; generation 1 records none, so its file is empty but valid). The route, taken from the positions recorded every 3 h of accumulated driving, is a track; the start and end of each daily work period, border crossings and load/unload operations are waypoints. Positions without a valid fix are left out and no driver name or card number is written. Use **Export → GPX / KML** in the window or `--gpx` / `--kml` on the command line; they are not part of `--all`.

---

## Value handling in the formatted reports

The formatted formats apply a shared presentation layer, so they differ from the raw decoded values:

- **Formula-like text is neutralized.** CSV and Excel cells that begin with `=`, `+`, `-`, or `@` (and are not plain numbers) are prefixed with a quote/apostrophe so spreadsheets treat them as text, not formulas. This applies to **every** CSV row, including the `=== SECTION NAME ===` title rows: in the raw CSV those titles carry a leading apostrophe (for example `'=== DAILY ACTIVITIES ===`). The apostrophe is the neutralizer, not part of the section name — a spreadsheet hides it, but a plain-text reader will see it.
- **Nested values are flattened** to compact text (for example card numbers, GNSS positions, and vehicle registrations become readable strings) rather than raw structures.
- **Sentinel/"not available" values** (the tachograph `0xFFFFFF` / `0xFFFFFFFF` integers) are shown as the literal text **`N/A`**, not as raw integers. Absent nested structures (for example an empty card slot, or a blank plate/card number) are the *separate* case that renders as an **em-dash**.
- **Not every raw byte is present.** Unknown/unparsed bytes and internal bookkeeping fields are not reproduced in the formatted reports — the **Byte-accounted vs structurally identified** figures in the summary, and any listed unparsed ranges, are where that information lives. Use JSON (and the original binary) when you need the complete data.

---

## Choosing the Right Format

| Need | Best Format |
|------|------------|
| "I need the raw data for my own scripts" | JSON |
| "My boss wants a spreadsheet to review" | Excel |
| "We need a printable report" | PDF |
| "I'm importing into our ERP system" | JSON (or CSV for block-oriented feeders) |
| "I want the route on a map" | GPX or KML |
| "Send me everything" | `--all` (JSON + PDF + Excel + CSV) |

---

## See also

- [CLI Guide](CLI-Guide) · [GUI Guide](GUI-Guide)
- Source: [`app/export.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/export.py) · [`core/utils/report_format.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/utils/report_format.py)
