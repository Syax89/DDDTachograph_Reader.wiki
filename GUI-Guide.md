# GUI Guide — Tacho Explorer

The desktop application (**Tacho Explorer**, `app/gui.py`) provides a two-pane explorer for digital tachograph data: a section tree on the left and, on the right, either an Excel-style data table or an interactive chart.

---

## Launching the Application

- **Windows**: double-click `TachoReader.exe`.
- **macOS**: open `TachoReader.app` (see [Installation](Installation) if Gatekeeper blocks the first launch).
- **From source**: `python -m app.gui` from the repository root (Python 3.10+). Running `app/gui.py` by path is not supported — like the CLI, it needs the module invocation so the package root is importable.

---

## Product Tour

![Product tour](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/product-tour.gif)

*Activity dashboard · daily activity timeline · speed dashboard · detailed speed graph. Preview uses anonymized test data.*

---

## Top Bar

| Control | Action |
|---------|--------|
| **📂 Open DDD file** | Opens a file dialog to select a `.ddd` file |
| **📤 Export** | Drop-down menu: PDF (.pdf), Excel (.xlsx), CSV (.csv), JSON (.json) |
| File label | Name of the currently loaded file |
| Generation badge (right) | A dot plus the detected generation label (`● G1 (Digital)`, `● G2 (Smart)`, `● G2.2 (Smart V2)`, or `● Unknown`) |
| Integrity status | Colour-coded text shown **only when the file is not fully verified** — see below |

Parsing runs in a background thread, so a progress bar appears in the status bar while a file is loading and the window stays responsive.

### Integrity status and the trust classification

The status reflects the available certificate-chain and data-signature results. A readable file is **not** necessarily authenticated — a fully verified file shows **no** warning (its absence is the "all good" signal), and anything else is surfaced. Inspect the **File Integrity** dialog for the full detail:

- **Verified**: the whole download is cryptographically anchored to a trusted root **and** every applicable data signature verified.
- **Partial / unverified**: the data is readable, but its authenticity is **not** proven. This includes a chain that is only *locally* consistent (for example a card whose MSCA→Card link holds but that is not anchored to a trusted ERCA root), a missing ERCA root, an untrusted signing key, or EF signatures that were skipped or unavailable. A locally-consistent chain is reported as **unverified**, never as verified.
- **Invalid Certificate Chain**: the signature check ran and failed (possible tampering or a corrupted download).
- **Parse error / corrupt**: the parser could not recover the expected structural data. This is about the structural walk, not about whether *any* data is readable — a failed or unverified signature chain can coexist with decoded records that are still shown.

Clicking the status text in the status bar opens a **File Integrity** dialog with the collected details, which can include:

- **TREP completeness** — which mandatory download sections are present, missing, or suspect (VU downloads).
- **Cryptographic validation** — the chain result (ERCA → MSCA → Card/VU) and, for cards, the EF signature tally.
- **Recovered data** — anything reconstructed by best-effort salvage, and values recovered heuristically (both flagged as low confidence).
- **Parse warnings** — parser phases that failed (the decoded data is still shown, not discarded).
- **Unknown / unparsed bytes** and any **decoder failures**.

---

## Section Tree (Left Pane)

The tree is organised by generation. A file only shows the generations and sections it actually contains — a G1 driver card will not show the G2.2 or VU groups.

Typical top-level nodes:

| Node | Contents |
|------|----------|
| **📄 File Info** | File name, source/origin (Driver Card, Driver Card *from VU download*, or Vehicle Unit (VU)), generation, integrity label |
| **⚠️ Decoder Failures** | Shown only when one or more tag decoders failed |
| **🧩 Raw / Unparsed Data** | Shown only for corrupt/partial/non-standard files: undecoded byte ranges with offset, length, and hex |
| **👤 Driver / Cardholder** | Card-holder identity (driver-card files that carry data) |
| **📡 Sensor / 🚚 Vehicle** | VU files: sensor pairs, or vehicle identity (VIN, plate, registration nation, tachograph) |
| **⚠️ CORRUPTED / PARTIAL FILE** | VU files that are genuinely incomplete: completeness, missing/implausible sections, salvage |
| **📦 Generation 1 / 2 / 2.2** `[annex]` | The decoded sections for each generation present (e.g. *Daily Activities*, *Detailed Speed*, *VU Identifications*, events, faults, places, GNSS, and many more) |
| **🔐 Security & Certificates** | Signature-verification summaries (card EF and VU TREP), EF signature details, and decoded certificates |

Nation fields (registration, issuing, sensor) are shown with their **full English country name** (e.g. *Italy*, *Germany*) rather than the raw code.

---

## Daily Activities

Selecting the **Daily Activities** parent node opens an **activity dashboard**: KPI cards (total drive/work/rest hours, active days) plus a table grouped by month with per-month totals.

Expanding the node lists one entry per day. Selecting a day opens the **activity timeline chart** (all times are UTC):

- A 24-hour timeline with coloured bands for **Drive**, **Work**, **Available**, and **Rest/Break**.
- Periods with no recorded data are left **blank** — the chart does not draw them as zero-value activity.
- Out-of-scope periods and specific-condition markers appear as triangles.
- For **driver-card** files there is a single **Cardholder** timeline (one card); for **VU** files the activity is split into two vehicle-unit slots, **Slot 1** and **Slot 2**, so two drivers recording at once are not flattened together.
- For **driver-card** files, the info line also shows the **vehicle(s) driven that day** — a single plate, or every plate with its start–end window when the driver changed vehicle during the day.

Each day also has a **Daily Detail** window. Open it with the **?** button next to the *Daily Activities* chart heading, or by double-clicking the day node in the tree. It renders the day as a scrolled, time-ordered report of activity changes, markers, events, and shared entries. For VU files it provides a **slot toggle** (a *Slot 1* / *Slot 2* button) to switch between the two vehicle-unit slots. A change that carries **no** slot value (for example a heuristic G1 VU change) is treated as *unassigned* and appears in **both** slot views — it is never invented into Slot 1 and never dropped — while each view still counts it only once.

![Activity dashboard](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/01_activity_dashboard.png)

![Daily activity timeline](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/02_activity_timeline.png)

---

## Detailed Speed (VU files)

Selecting **Detailed Speed** opens a **speed dashboard** (KPI cards + per-day statistics). Expanding it lists each day; selecting a day opens the **speed graph**:

- The recorded speed curve over the day (**UTC**).
- **Zoom**: `+` / `−` buttons, and **click-and-drag** across the chart to zoom to a selection (60 seconds is the closest zoom).
- **Hover** shows the exact time (UTC) and speed under the cursor.
- **Overspeeding events** from the file are flagged as red markers with hover details.
- The authorised speed limit (from calibration, otherwise the built-in default) is drawn as a reference line with the over-speed zone shaded.
- **Gaps are gaps**: where speed samples are missing, the line is left broken instead of being drawn as zero speed, and the day summary reports the internal-gap duration.

![Speed dashboard](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/03_speed_dashboard.png)

![Detailed speed graph](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/04_speed_graph.png)

---

## Download Completeness & Corrupted Files

For **VU downloads**, completeness is reported against the mandatory TREP section(s) for that generation (present / missing / suspect, plus a completeness percentage). Only the Overview section is mandatory in a legal selective download; the other sections are requested per TRTP, so their absence alone does not make a file corrupt.

When a VU download is genuinely partial or corrupted, a **CORRUPTED / PARTIAL FILE** node is added and auto-selected. It lists the completeness, sections present, missing mandatory sections, sections whose data was discarded as implausible, and any data recovered by best-effort salvage.

A driver-card image wrapped inside a stand-alone VU download is **not** treated as corrupt — the reader detects it from its content and shows it as a normal driver card (File Info marks the origin as *Driver Card (from VU download)*).

---

## Data Table (Right Pane)

For non-chart sections the right pane shows a sortable grid:

- **Sort**: click any column header to sort; click again to reverse.
- **Filter**: type in the 🔎 filter box to show only matching rows.
- **Resizable columns**: columns auto-fit on first load, then keep the width you set; you can widen a column past the window edge and scroll horizontally.
- **Record count**: shown next to the section title.

**Filtering and sorting affect the on-screen table only** — they never alter the underlying parsed data, so the exporter sees the whole parse, not the filtered view. The exporter then applies each format's own limits: PDF and Excel reports have format-specific row caps; CSV is formatted rather than raw JSON. Use JSON for the complete parsed result, and see the [Export Guide](Export-Guide) for format details.

Values are formatted for readability: timestamps as `YYYY-MM-DD HH:MMZ` for UTC values (the trailing `Z` marks UTC; a timestamp carrying any other offset is shown without the offset suffix), coordinates with 5 decimals, nations as full country names, and the tachograph "not available" sentinel values (`0xFFFFFF` / `0xFFFFFFFF`) shown as the literal text **`N/A`**. Absent nested structures (such as an empty card slot or a blank plate) are the *separate* case shown as an **em-dash**.

---

## Reading coverage: byte-accounted vs decoded

File Info and the reports surface **two coverage rates plus the unknown-byte count**. None of them is an authenticity or "fully decoded" guarantee:

- **Byte-accounted coverage** — the share of the file accounted for structurally, **including bytes classified as Unknown**. It can be 100% while Unknown bytes remain.
- **Structurally identified coverage** — the share matched to known, non-padding structures. The panel labels it explicitly as **not a semantic decoding rate**.
- **Unknown bytes** — the raw count (and percentage) of bytes still classified as Unknown.
- **Semantic decoding** is a useful *concept* for reasoning about coverage — how much of the data is actually interpreted into meaningful fields — but it is **not** a figure the application computes or displays. In general it can be lower than the byte-accounted value.

When a file is incomplete or corrupt, the **Raw / Unparsed Data** node lists any undecoded ranges with offsets and hex, and the integrity dialog reports Unknown bytes and salvage — undecoded regions are never silently dropped.

---

## Export

The **Export** menu saves the currently loaded file's data:

| Format | Description |
|--------|-------------|
| **PDF** | Formatted report with cover summary, monthly activity tables, and section tables |
| **Excel** | Multi-sheet workbook (.xlsx), one sheet per data section |
| **CSV** | All sections in a single CSV, separated by titled blocks |
| **JSON** | Full structured output with all parsed fields |

Exports run on a background thread with a progress bar. Click a format, choose a save location, and the file is written. For details on each format, see the [Export Guide](Export-Guide).

---

## See also

- [Installation](Installation) · [CLI Guide](CLI-Guide) · [Export Guide](Export-Guide) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)
- Source: [`app/gui.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/gui.py) · [`core/utils/report_format.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/utils/report_format.py) · [`core/parser/trep_inventory.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/parser/trep_inventory.py)
