# Frequently Asked Questions

---

### What is a .ddd file?

A `.ddd` file is a binary download from a digital tachograph. Depending on what was requested, it can contain driver identity, vehicle information, daily activity records (driving, work, rest, availability), GNSS (GPS) positions, events, faults, and digital signatures used to check the data's integrity.

There is no standard consumer tool to open `.ddd` files on a normal computer. This application is designed to fill that gap.

---

### What's the difference between driver card and VU files?

| | Driver Card | Vehicle Unit (VU) |
|---|---|---|
| **Source** | Downloaded from the driver's personal tachograph card | Downloaded from the tachograph unit installed in the vehicle |
| **Contains** | That driver's activities across the vehicles used | Activities of the drivers who used that vehicle |
| **Typical use** | Driver monitoring | Fleet management, vehicle usage analysis |

The application detects the file type and adapts the section tree accordingly (VU-specific sections such as sensor pairings, company locks, and detailed speed blocks only appear for VU files). Detection is content-based, so a driver-card image wrapped inside a VU download is still recognised and shown as a driver card.

---

### What about `.V1B`, `.C1B`, `.TGD`, or `.ESM` files?

These are mostly **the same EU tachograph download with a different file extension**, chosen by a country or by the download software rather than by a different data standard:

- **`.V1B`** — vehicle unit (mass memory), French naming.
- **`.C1B`** — driver card, French naming.
- **`.TGD`** — vehicle or driver file, Spanish naming.
- **`.ESM`** — vehicle or driver file produced by some third-party download tools.

The tachograph content is defined by the EU specifications (Annex 1B / Annex 1C), not by the extension. When the file holds the **raw binary download**, it is the same data as a `.ddd`, and you can open it by choosing **All Files** in the open dialog (or renaming it to `.ddd`).

The reader parses **raw binary downloads only**. It does **not** decompress archives or convert proprietary/wrapped exports. Some `.ESM` (and occasionally other) files wrap or compress the payload, or emit a non-binary export — for those you must extract the raw download first. If a file does not open, you can open an issue with an anonymized sample so the case can be checked.

---

### What do G1, G2, and G2.2 mean?

These are the three generations of digital tachographs:

- **G1 (Generation 1)**: the original digital tachograph standard (Annex 1B of Reg. 3821/85).
- **G2 (Generation 2)**: first-generation Smart Tachograph (Annex 1C of [Reg. EU 2016/799](https://eur-lex.europa.eu/eli/reg_impl/2016/799/oj/eng)). Adds GNSS recording, remote communication, and new record types.
- **G2.2 (Generation 2.2)**: second-generation Smart Tachograph (Smart V2). It is the same Annex 1C of Reg. EU 2016/799 **as amended by [Reg. EU 2021/1228](https://eur-lex.europa.eu/eli/reg_impl/2021/1228/oj/eng)** (which introduced the second version) **and [Reg. EU 2023/980](https://eur-lex.europa.eu/eli/reg_impl/2023/980/oj/eng)** (transitional provisions, including OSNMA). It adds further record types (border crossings, load/unload operations, trailer registrations) and enhanced security; the reader parses corresponding sections such as *Trailer Registrations*.

**How the generation is detected** depends on the file:

- **VU downloads** start with a message header — a `0x76` byte followed by a TRTP/TREP marker. That marker selects the generation (the Annex 1C TRTP table maps the marker to G1, G2, or G2.2).
- **Driver cards** carry no such header. Their generation is decided from **decoded EF/application evidence** (generation-specific element files), not from a byte pair alone.

So the tool does not simply read a fixed two-byte header and stop — a card's generation is confirmed by decoding its contents.

---

### Why are some GNSS positions missing?

GNSS positions are recorded by the tachograph at intervals (for example on vehicle start, after accumulated driving, and on stop), not continuously. Not every minute of driving has a GPS coordinate, and G1 tachographs have no GNSS capability. Gaps in position data are normal and expected.

---

### What does "byte coverage" mean?

Coverage describes how the file's bytes are accounted for, and it is **not** the same as "decoded". The File Info panel and the reports show **two coverage rates plus the unknown-byte count** — easy to confuse, but they mean different things:

- **Byte-accounted coverage** — the proportion of the file structurally accounted for, **including bytes classified as Unknown**. It can be 100% even when some bytes are unknown.
- **Structurally identified coverage** — the proportion matched to known, non-padding structures. The report states plainly that this is **not** a semantic decoding rate.
- **Unknown bytes** — the raw count (and percentage) of bytes still classified as Unknown.

**Semantic decoding** is a separate *concept*, not a displayed metric: it is a useful way to think about coverage — how much data is actually interpreted into meaningful fields — but it is **not** a figure the tool computes or displays. It can generally be lower than the byte-accounted figure.

The reader sweeps bytes missed by the structural walk and classifies them as padding or tracked unknown ranges, so undecoded regions are listed rather than silently dropped. **Full byte accounting is not a claim that everything was semantically decoded, and it is not a proof of authenticity.**

---

### What happens with a corrupted or partial download?

The parser is deterministic-first and resilient: it decodes according to the specification wherever possible and falls back to best-effort recovery only when needed. For VU downloads it reports **TREP completeness** (which mandatory sections are present, missing, or suspect). If a file is genuinely partial or corrupted, the reader shows a **CORRUPTED / PARTIAL FILE** view listing what was recovered and what was discarded.

Anything reconstructed by salvage, and any value recovered heuristically, is flagged as **low confidence** so it is never confused with cleanly decoded data. An unusable value — an odometer at its "not available" sentinel, a timestamp outside the calendar the reader can render — is reported as not available beside the raw number it came from, and the record that carries it is still listed: the value is withheld, never the record. Plausibility windows only gate the recovery scan; they never delete a record the file declares. Reading a file successfully does **not** by itself mean the data is authentic — that depends on the signature checks below.

---

### Does the tool check driving-time rules (EU 561/2006)?

Partly, and only as an indication. The command line can check a driver card's recorded activity against the driving-time, break and rest rules of Regulation (EC) No 561/2006 (`tacho-cli card.ddd --rules`). Results are **infringements** or **indeterminate** where the data cannot decide, and several rules (crew mode, derogations, ferry/train interruptions) are not modelled. It is not a legal determination and does not estimate fines. See the [CLI Guide](CLI-Guide).

---

### Is my data secure? Are exports anonymous?

All processing is **local** — your `.ddd` files never leave your computer. There is no cloud upload, no telemetry, and no data sharing. Signature verification uses the ERCA root certificates bundled with the application in the `certs/` folder.

**Exports are not anonymized.** They contain the real decoded values (names, card numbers, plates, positions, etc.), so treat any export or report exactly like the original download. If you need to share something, anonymize it first.

---

### How do I report a bug?

Open an issue on the [GitHub repository](https://github.com/Syax89/DDDTachograph_Reader/issues). Please include:
- The operating system you're using
- The `.ddd` file generation (G1, G2, or G2.2)
- A description of what happened vs. what you expected
- Any error messages displayed

**Do not attach real personal data.** Redact or anonymize samples, reports, and logs before posting (see [Troubleshooting](Troubleshooting)).

---

### What regulations are supported?

- **Reg. 3821/85 (Annex 1B)**: original digital tachograph specification
- **EU 2016/799 (Annex 1C)**: Smart Tachograph (V1) data specification
- **[EU 2021/1228](https://eur-lex.europa.eu/eli/reg_impl/2021/1228/oj/eng)** (second version) and **[EU 2023/980](https://eur-lex.europa.eu/eli/reg_impl/2023/980/oj/eng)** (transitional provisions): amendments to Annex 1C of Reg. EU 2016/799 that together define the Smart Tachograph V2 data specification

These describe the data formats the parser understands; they are not a compliance guarantee.

---

### Can the tool edit or modify .ddd files?

No. Parsing **reads** the `.ddd` source rather than modifying it, so the original file stays intact. Keep export destinations distinct from the source file, however — an explicitly named export can overwrite an existing file (see the [CLI Guide](CLI-Guide)).

---

### Does the tool work on Linux?

Yes. Releases include a **Linux x86_64 Flatpak** (`io.github.Syax89.TachoReader`)
next to the native Windows and macOS builds. It needs Flatpak installed, and on a
Wayland session it runs through XWayland. The bundle is self-contained, gets
read/write access to your home directory and no network access, so files on USB
sticks or other mounts need an explicit override:

```bash
flatpak install --user ./TachoReader-vX.Y.Z-linux-x86_64.flatpak
flatpak run io.github.Syax89.TachoReader
flatpak override --user --filesystem=/run/media/$USER io.github.Syax89.TachoReader
```

It is an unsigned sideload rather than a Flathub listing, so updating means
installing the next release file. Running from Python source works too
(`python -m app.gui`, `python -m app.cli`). See [Installation](Installation) and
[Troubleshooting](Troubleshooting).

---

### In which languages is the interface available?

34: English, the 23 other official EU languages, Norwegian, Icelandic, Russian,
Ukrainian, Belarusian, Turkish, Serbian, Bosnian, Albanian and Macedonian. The
language button in the top bar lists them — each written in its own language — and
remembers your choice. English is the default and anything a translation does not
cover falls back to English.

Labels **decoded from the file** (activity names, country names, record purposes,
event descriptions) stay exactly as the decoder names them unless you tick
**Translate file contents** in the same menu. Free text from the file — names,
addresses, plates — identifiers and timestamps are never translated, and neither
are the exported reports: those are always English, so a report can be filed and
compared without depending on the interface language. See the [GUI Guide](GUI-Guide).

---

## See also

- [Installation](Installation) · [GUI Guide](GUI-Guide) · [CLI Guide](CLI-Guide) · [Export Guide](Export-Guide) · [Troubleshooting](Troubleshooting)
- Source: [`core/parser/deterministic.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/parser/deterministic.py) · [`core/utils/coverage.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/utils/coverage.py) · [`core/parser/trep_inventory.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/core/parser/trep_inventory.py)
