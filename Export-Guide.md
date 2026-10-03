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
    "app_version": "2.7.1"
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
| **Summary** | Overview with file, driver, and vehicle info, plus byte-accounted/unknown coverage |
| **TREP Signatures** | Per-block (TREP) signature verification details — present only for VU files |
| **VU Certificates** | The VU (CVC) certificates found in the file, when present. Driver-card certificates instead appear as the ordinary *Driver Card Certificates* data-section sheet. |
| **One sheet per data section** | Daily activities, events, faults, places, GNSS records, etc. |

Sheets have styled headers, alternating row stripes, auto-filters, and frozen header rows. **Each data section is capped at 50,000 rows**; a section with more rows is truncated and **a warning is written to the log**. The shortened sheet itself carries no in-workbook "truncated" marker, so use JSON when you need the complete parsed rows.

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

**What it contains**: a formatted **landscape A4** report with a cover page (summary stats — total drive/work/rest hours, active days, event count) followed by the data section tables. The activity records are also rendered as a **monthly report**: each month on its own page, with daily Drive / Work / Rest / Available / Unknown columns, daily totals, monthly subtotals, and monthly activity tables with durations formatted as HH:MM. **Each data section — including the transformed monthly activity output — is capped at 1,500 rows.** Longer sections are truncated; ordinary data sections carry an on-page note ("Truncated to 1500 rows…"), but monthly activity tables do not carry that note, so do not rely on the PDF alone for a complete record. Use **JSON** (uncapped) when you need every parsed row.

**Best for**:
- Reports for record-keeping
- Printed records for physical archives

**How to export**:
- GUI: **Export → PDF (.pdf)**
- CLI: `python -m app.cli file.ddd --pdf report.pdf` (uses `reportlab`, installed by `requirements.txt`)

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
| "Send me everything" | `--all` (JSON + PDF + Excel + CSV) |

---

## See also

- [CLI Guide](CLI-Guide) · [GUI Guide](GUI-Guide)
- Source: [`app/export.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/export.py) · [`core/utils/report_format.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/utils/report_format.py)
