# GUI Guide — Tacho Explorer

The desktop application (**Tacho Explorer**, `app/gui.py`) provides a two-pane explorer for digital tachograph data: a section tree on the left and, on the right, either a summary panel, an Excel-style data table or an interactive chart.

---

## Launching the Application

- **Windows**: double-click `TachoReader.exe`.
- **macOS**: open `TachoReader.app` (see [Installation](Installation) if Gatekeeper blocks the first launch).
- **Linux**: `flatpak run io.github.Syax89.TachoReader`.
- **From source**: `python -m app.gui` from the repository root (Python 3.10+). Running `app/gui.py` by path is not supported — like the CLI, it needs the module invocation so the package root is importable. A file path opens it directly: `python -m app.gui file.ddd`.

`--version` prints the reader version and exits, which is a quick way to check
what you have installed.

---

## Product Tour

![Product tour](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/product-tour.gif)

*Activity dashboard · daily activity timeline · speed dashboard · detailed speed graph. Preview uses anonymized test data. The captures show the chart views; where the window chrome differs from a capture, the text below describes the current build.*

---

## Top Bar

| Control | Action |
|---------|--------|
| **Open DDD file** (icon + label) | Opens a file dialog to select a `.ddd` file |
| **Export** (icon + label) | Drop-down menu: PDF (.pdf), Excel (.xlsx), CSV (.csv), JSON (.json), GPX (.gpx), KML (.kml) |
| **Language** (globe + current language) | Opens the language menu — see [Languages](#languages) |
| **Help** | Opens the Help window with the project's links (Windows and Linux only — on macOS it is a menu, see [Help and About](#help-and-about)) |
| File label | Name of the currently loaded file |
| Generation badge (right) | A dot plus the detected generation label (`G1 (Digital)`, `G2 (Smart)`, `G2.2 (Smart V2)`, or `Unknown`) |
| Integrity status | The verdict, or a warning — see below; shortened with an ellipsis when the bar is narrow, and readable in full on hover |
| Integrity banner | Appears only when there is something to report; click it (or Tab to it and press Return/Space) for the full detail |

Toolbar buttons lead with an icon from the icon set shipped with the application
and keep their label; the icon file is chosen for the display scale, so a
high-DPI screen draws a larger image instead of stretching a small one.

A file is parsed while the window stays responsive: a progress bar appears in the
status bar and keeps moving until the file is on screen. Open and Export are
disabled meanwhile, and a second open, a drop or a language switch during a load
is refused rather than queued.

If a file fails to parse, the error appears once loading has finished, and the
previous file's name, generation badge and integrity banner are cleared so they
cannot be mistaken for the file that just failed. A previously loaded file stays
on screen and exportable, with a status line naming it; with nothing loaded
before, the pane returns to the empty state.

### Integrity status and the trust classification

The status reflects the available certificate-chain and data-signature results. A readable file is **not** necessarily authenticated — a fully verified file shows **no** warning (its absence is the "all good" signal), and anything else is surfaced. Inspect the **File Integrity** dialog for the full detail:

- **Verified** / **Verified (VU Chain)**: the whole download is cryptographically anchored to a trusted root **and** every applicable data signature verified.
- **Partial**: `Partial (VU — chain ok)`, `Partial (VU — unsigned bytes outside the signed sections)` — the chain itself holds, but part of the download lies outside the signed sections, so not every byte carries a proof.
- **Unverified**: `Unverified (Missing ERCA Root)`, `Unverified (Local Chain Only — ERCA Missing)`, `Unverified (VU — TREP ok, no ERCA anchor)` — the data is readable, but its authenticity is **not** proven. This includes a chain that is only *locally* consistent (for example a card whose MSCA→Card link holds but that is not anchored to a trusted ERCA root), a missing ERCA root, an untrusted signing key, or EF signatures that were skipped or unavailable. The words never claim more than was checked: a locally-consistent chain is reported as **unverified**, never as verified.
- **Invalid Certificate Chain**: the signature check ran and failed (possible tampering or a corrupted download).
- **Parse error / corrupt**: the parser could not recover the expected structural data. This is about the structural walk, not about whether *any* data is readable — a failed or unverified signature chain can coexist with decoded records that are still shown.

A note is not a warning. Two facts about the *form* of a file appear in the same banner without turning it into a problem: a card image downloaded through the vehicle unit (the two leading bytes are the transfer header the saving tool kept — see [Download Completeness](#download-completeness--corrupted-files)), and a card whose first record is not the record a standard download starts with. A file whose only findings are such notes shows a neutral **{count} note(s) — click for details** banner with a document icon; the dialog then states the form of the file and how many of its signatures could not be verified. It never says the file is complete or authentic.

The integrity banner is reachable from the keyboard while it is showing a warning:
it draws a visible focus and opens on `Return` or `Space` as well as on a click.
The dialog collects the details, which can include:

- **TREP completeness** — which mandatory download sections are present, missing, or suspect (VU downloads).
- **Cryptographic validation** — the chain result (ERCA → MSCA → Card/VU) and, for cards, the EF signature tally.
- **Recovered data** — anything reconstructed by best-effort salvage, and values recovered heuristically (both flagged as low confidence).
- **Parse warnings** — parser phases that failed (the decoded data is still shown, not discarded).
- **Unknown / unparsed bytes** and any **decoder failures**.

### Help and About

Where the entry point sits depends on the platform; the contents do not.

- **macOS** — a **Help** menu in the menu bar holding the project's addresses.
  macOS adds its own search field to that menu. **About** stays where macOS puts
  it, in the application menu (the one named after the application), and shows the
  reader's name, version, licence and credits. `Cmd+?` opens the same Help window
  instead of an empty system panel.
- **Windows and Linux** — a **Help** button at the end of the toolbar opens one
  window with the same text and the same addresses. `Esc` closes it.

The addresses are the project on GitHub, **Report an issue**, **Releases**, and
**Buy me a coffee** (the optional donation link the project publishes). They open
in your browser; on macOS the system opener is asked directly, so following a link
adds no second application icon to the Dock. Only one Help window is open at a
time — choosing Help again brings the open one forward.

---

## Before a File Is Open

The right pane starts on an empty state rather than a blank table: an **Open a DDD
file** heading with the same open action as the toolbar, and below it **Recent
files** — the last 8 files that were parsed successfully, each with its name in
bold and its folder underneath. Clicking one reopens it.

- A file that is no longer there (an unplugged USB stick, a deleted download) is
  hidden without being forgotten, and reappears when it is back.
- A file that failed to parse is never added.
- Long names are broken at their underscores so they wrap instead of being cut.

When drag & drop is available, a muted **or drop it here** line sits under the
button. Dropping a `.ddd` file on the window opens it through the same path as the
dialog, so the busy handling, the recent-files entry and the error reporting are
identical. It takes **one file**: dropping several opens the first and the status
bar says so, dropping a folder opens nothing and says why, and a drop that arrives
while a file is loading or being drawn is ignored rather than queued. Drag & drop
comes from the optional `tkinterdnd2` package; if it or its platform binary is
missing, the window starts normally with the feature off and no hint is shown —
see [Troubleshooting](Troubleshooting).

---

## Summary — the view a file opens on

A loaded file opens on **Summary**, the first node in the tree. It is one page of
labelled rows, in this order:

| Block | What it shows |
|-------|---------------|
| **File** | File name and the period the records cover |
| **Integrity** | The verdict, download completeness and any recovered-data note |
| **Cardholder** | Card-holder identity (driver-card files that carry data) |
| **Vehicle** | VIN, plate, registration nation, tachograph facts (VU files) |
| **Totals** | Drive, Work, Rest, Available, Unknown and Total in `h:mm`, plus days with activity |

The order is deliberate: a warning can never sit below the fold of a small window.
Each block header carries an icon, and a value wider than the panel is revealed in
full when you hover over it — translated integrity verdicts are long, and they are
never silently clipped.

---

## Section Tree (Left Pane)

The tree is organised by generation. A file only shows the generations and sections it actually contains — a G1 driver card will not show the Generation 2 or Generation 2.2 nodes. Every node carries an icon from the shipped set, and nodes that no fixed pane width can fit (a fully expanded G2.2 card, most translated names) get a horizontal scrollbar.

Typical top-level nodes:

| Node | Contents |
|------|----------|
| **Summary** | The view a file opens on: file and period, integrity, cardholder, vehicle, activity totals |
| **File Info** | File name, source/origin (Driver Card, Driver Card *from VU download*, or Vehicle Unit (VU)), generation, integrity label, decoder failures |
| **Decoder Failures** | Shown only when one or more tag decoders failed |
| **Driver / Cardholder** | Card-holder identity (driver-card files that carry data) |
| **Sensor / Vehicle** | VU files: sensor pairs, or vehicle identity (VIN, plate, registration nation, tachograph) — or the sensor identification of a vehicle unit that reports one |
| **CORRUPTED / PARTIAL FILE** | VU files that are genuinely incomplete: completeness, missing/implausible sections, salvage |
| **Generation 1 [Annex 1B]**, **Generation 2 [Annex 1C]**, **Generation 2.2 [Annex 1C · 2023/980]** | The records the file of that generation carries, one node per record type, named after the record: daily activities and detailed speed as expandable day lists, everything else as a table. Only the generations the file actually reaches appear |
| **Decode units**, **Co-Driver Activities**, **Manufacturer Extensions** | Shown only when the file has them: how every byte of a vehicle-unit download was accounted for, an observed co-driver activity array, and record types with no regulation-defined layout, listed with their raw bytes |
| **Security & Certificates** | Signature results, decoded certificates, card chip identification, and EF signature verification details |
| **Raw / Unparsed Data** | Every byte range the structural walk could not decode, with its offset, length and hex preview — shown only when there is one |

Nation fields (registration, issuing, sensor) are shown with their **full country name** (e.g. *Italy*, *Germany*) rather than the raw code — in the interface language when **Translate file contents** is ticked, otherwise in English.

---

## Daily Activities

Selecting the **Daily Activities** parent node opens an **activity dashboard**: KPI cards (total drive/work/rest hours, active days) plus a table grouped by month with per-month totals.

Expanding the node lists one entry per day. Selecting a day opens the **activity timeline chart** (all times are UTC):

- A 24-hour timeline with coloured bands for **Drive**, **Work**, **Available**, and **Rest/Break**.
- A fifth row, **Unknown**, when the day holds minutes that are none of them: a period with no card inserted, an activity code the reader does not recognise, or a day whose status at midnight is missing. Those minutes are painted in the chart's neutral colour and counted in the totals, so the timeline and the dashboard agree. A day with no such minutes keeps the four rows.
- Activity names — in the bands, the legend and the tooltips — follow the selected interface language.
- Out-of-scope periods and specific-condition markers appear as triangles.
- For **driver-card** files there is a single **Cardholder** timeline (one card); for **VU** files the activity is split into two vehicle-unit slots, **Slot 1** and **Slot 2**, so two drivers recording at once are not flattened together.
- For **driver-card** files, the info line also shows the **vehicle(s) driven that day** — a single plate, or every plate with its start–end window when the driver changed vehicle during the day.

Each day also has a **Daily Detail** window. Open it with the button next to the *Daily Activities* chart heading, by double-clicking the day node in the tree, or by selecting the day node and pressing `Return`. It renders the day as a scrolled, time-ordered report of activity changes, markers, events, and shared entries. For VU files it provides a **slot toggle** (a *Slot 1* / *Slot 2* button) to switch between the two vehicle-unit slots. A change that carries **no** slot value (for example a heuristic G1 VU change) is treated as *unassigned* and appears in **both** slot views — it is never invented into Slot 1 and never dropped — while each view still counts it only once.

Each day also keeps a raw-record child table (time, activity type, card slot, crew status, distance or odometer). Its kilometre column is labelled **Odometer km** for a vehicle-unit day, which stores an odometer reading, and **Distance km** for a card day, which stores the kilometres driven that day.

![Activity dashboard](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/01_activity_dashboard.png)

![Daily activity timeline](https://raw.githubusercontent.com/Syax89/DDDTachograph_Reader/master/docs/screenshots/02_activity_timeline.png)

---

## Detailed Speed (VU files)

Selecting **Detailed Speed** opens a **speed dashboard** (KPI cards + per-day statistics). Expanding it lists each day; selecting a day opens the **speed graph** (all times UTC):

- The min–max speed envelope as a filled band under a 2 px mean line, with horizontal gridlines carrying the km/h scale. The plot opens on the hours the day has samples in.
- **Zoom**: `+` / `−` buttons, and **click-and-drag** across the chart to zoom to a selection (60 seconds is the closest zoom); zooming still reaches the full day.
- **Hover** shows the exact time (UTC) and speed under the cursor.
- **Overspeeding events** recorded by the file are flagged as red dots with hover details. Red marks only what is above the limit — a segment that crosses the limit is cut at the crossing.
- The authorised speed limit (from the most recent calibration, otherwise the built-in default) is drawn as a dashed reference line.
- Stretches the unit recorded nothing in are **shaded and explained in the legend**, so a hole is not read as a vehicle standing still; the "internal gaps" figure counts those holes.
- Above the plot, cards show the day's maximum and average speed, time above the limit, time moving and the number of overspeeding events the unit recorded. Those events are recorded by the unit and their peak can be higher than any sampled speed.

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
- **Filter**: type in the filter box to show only matching rows, or press `Ctrl+F` to focus it.
- **Resizable columns**: columns auto-fit on first load, then keep the width you set; you can widen a column past the window edge and scroll horizontally. Scrollbars appear only while the content does not fit.
- **Copy**: select a row and press `Ctrl+C` (`Cmd+C` on macOS) to copy it as tab-separated text.
- **Record count**: shown next to the section title.

The internal record-type code is not shown as a column — it belongs to the record, not to the reader, and the exports keep it. A section's record tally is shown as names and counts ("Vu Calibration Record ×2") rather than hex keys, and every calibration purpose is named, including *Entry of VRN by company* and *Time adjustment without calibration*, with reserved and manufacturer-specific bytes reported as such.

**Filtering and sorting affect the on-screen table only** — they never alter the underlying parsed data, so an export sees the whole parse, not the filtered view. Each format then applies its own limits: PDF and Excel are previews with row caps, CSV is uncapped text, and JSON is the complete parsed result. See the [Export Guide](Export-Guide).

Values are formatted for readability: timestamps as `YYYY-MM-DD HH:MMZ` for UTC values (the trailing `Z` marks UTC; a timestamp carrying any other offset is shown without the offset suffix), coordinates with 5 decimals, nations as full country names, and the tachograph "not available" sentinel values (`0xFFFFFF` / `0xFFFFFFFF`) shown as the literal text **`N/A`**. Absent nested structures (such as an empty card slot or a blank plate) are the *separate* case shown as an **em-dash**.

For summaries, a value that does not fit its column is revealed in full by hovering
over it.

---

## Keyboard

| Key | Action |
|-----|--------|
| `Tab` / `Shift+Tab` | Move focus through the toolbar, the tree and the table; while a warning is showing, the integrity banner is in the chain |
| `↑` `↓` `←` `→` | Move through the tree, opening and collapsing nodes |
| `Return` | On a day node, open the Daily Detail; on other rows, open or collapse; on the banner, open the integrity details |
| `Space` | On the integrity banner, open the details |
| `Ctrl+F` | Focus the filter box when the current view has one |
| `Ctrl+C` / `Cmd+C` | Copy the selected table row as tab-separated text |
| `Cmd+?` (macOS) | Open the Help window |
| Double-click | Open a day node, like `Return` |

---

## Languages

The interface ships in 34 languages: English, the 23 other official EU languages, Norwegian, Icelandic, Russian, Ukrainian, Belarusian, Turkish, Serbian, Bosnian, Albanian and Macedonian.

1. Click the **language button** in the top bar — it shows the current language in its own script.
2. Choose **Language** and pick one. Every language is listed in its own language, in three columns, with the active one ticked.
3. The window restarts in the new language and **reopens the file that was showing**. The choice is remembered the next time you start the program.

A switch is refused while a file is loading or an export is running, so no work is lost. English is the default and the source text: anything a catalog does not translate falls back to English, and the program never picks a language from the operating system on its own.

**Translate file contents** is the second entry in the same menu, below a separator. With it on, values *decoded from the file* are translated too: activity names, country names, record purposes, specific conditions, event and fault descriptions, signature statuses, card and chip labels. It is off by default, so every cell shows exactly what the decoder produced, and turning it on re-renders the open file without a restart.

Free text carried by the file (driver, company and workshop names, addresses, plates), identifiers and codes, timestamps and the exported reports are never translated — exports are always English.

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
| **PDF** | A4 landscape report: cover with identity, file state and activity totals, the operational sections, then a Technical Appendix. Wide records print as field/value cards; a list section is capped at 1,500 rows and says so on the page |
| **Excel** | Multi-sheet workbook (.xlsx) with typed cells (dates, timestamps, numbers, durations), a Summary sheet that indexes every sheet, and the activity report split into `Daily Activities` and `Monthly Activities` |
| **CSV** | All sections in one semicolon-separated UTF-8 file, separated by titled blocks |
| **JSON** | The complete parsed structure with all decoded fields — not a byte copy of the original file |
| **GPX / KML** | GNSS positions for a map: the route as a track, daily work period places, border crossings and load/unload operations as waypoints. No driver or card identifier is written; a generation 1 file gives an empty, valid document |

Exports are always English. A progress bar shows while a file is written; click a
format, choose a save location, and the file is produced. Filtering and sorting on
screen do not affect what is exported. For what each format contains, its row
limits, the typed-cell rules and the known Excel row-height limitation, see the
[Export Guide](Export-Guide).

---

## See also

- [Installation](Installation) · [CLI Guide](CLI-Guide) · [Export Guide](Export-Guide) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)
- Source: [`app/gui.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/gui.py) · [`app/ui_text.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/ui_text.py) · [`core/utils/report_format.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/utils/report_format.py) · [`core/parser/trep_inventory.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/parser/trep_inventory.py)
