# DDD Tachograph Reader — User Manual

Welcome to **DDD Tachograph Reader**, an open-source tool for reading, exploring, verifying, and exporting digital tachograph downloads (`.ddd` and equivalent raw downloads). This manual is for drivers, fleet managers, workshops, and analysts who need to look inside a tachograph file.

For the current version and its notes, see the [latest release](https://github.com/Syax89/DDDTachograph_Reader/releases/latest) and the [release history (CHANGELOG)](https://github.com/Syax89/DDDTachograph_Reader/blob/master/CHANGELOG.md). Release news is maintained there, not on this wiki.

---

## Table of Contents

| Section | Description |
|---------|-------------|
| [Installation](Installation) | Pre-built builds and running from source on Windows, macOS, or Linux |
| [GUI Guide](GUI-Guide) | Using the Tacho Explorer desktop application |
| [CLI Guide](CLI-Guide) | Command-line usage for scripting and automation |
| [Export Guide](Export-Guide) | Export formats: JSON, Excel, CSV, PDF |
| [FAQ](FAQ) | Frequently asked questions |
| [Troubleshooting](Troubleshooting) | Common problems and solutions |
| [Releases](https://github.com/Syax89/DDDTachograph_Reader/releases/latest) · [Changelog](https://github.com/Syax89/DDDTachograph_Reader/blob/master/CHANGELOG.md) | Download and release history |

---

## What the tool does

- **Reads** driver-card downloads and vehicle-unit (VU) downloads from all three digital tachograph generations.
- **Explores** the parsed data through a tree of sections: identity, activities, vehicles used, places, events, faults, GNSS, VU records, calibrations, and more.
- **Opens on a summary** — the file and its period, its integrity, the cardholder, the vehicle and the activity totals in one page — and its main parts can be used from the keyboard.
- **Speaks 34 languages**, with a separate switch for translating the labels decoded from the file.
- **Charts** daily activity timelines — driving, work, availability and rest, plus the minutes that are none of them — and (for VU files) per-day detailed speed graphs.
- **Verifies** the cryptographic signature chain and card data signatures where the required trusted roots are available, and clearly reports where they are not.
- **Reports** TREP download completeness for VU files and flags partial/corrupted downloads instead of silently dropping data.
- **Exports** to JSON (complete parsed data), Excel (typed cells and a Summary index), CSV, and PDF (cover, sections and a Technical Appendix).
- **Help built in** — the project's links and an About box, in the macOS menu bar and from a Help button on Windows and Linux.

### How to use it

1. **Install:** download a pre-built build for your platform, or run from source — see the [Installation guide](Installation).
2. **Open a file:** in the GUI, click **Open DDD file** (or drop a `.ddd` file on the window, or pick one from **Recent files**) and choose a `.ddd` download; or run `python -m app.cli yourfile.ddd` from the repository root.
3. **Explore:** pick a section in the left-hand tree; the summary, tables and charts appear on the right.
4. **Export:** use the Export menu (GUI) or the `--json` / `--excel` / `--csv` / `--pdf` flags (CLI). Exported reports are always English.

---

## What Is a .ddd File?

A `.ddd` file is a binary download from a digital tachograph. It can contain:

- **Driver information**: name, card number, issuing country, expiry date
- **Vehicle information**: VIN, registration plate, country of registration
- **Daily activities**: driving, work, rest, and availability periods with timestamps
- **GNSS positions**: GPS coordinates recorded during trips (G2/G2.2)
- **Events and faults**: driving without card, power interruptions, sensor faults
- **Digital signatures**: the cryptographic chain (ERCA → MSCA → Card/VU) used to check integrity

The same underlying download is sometimes distributed with other extensions (`.V1B`, `.C1B`, `.TGD`, `.ESM`); see the [FAQ](FAQ).

The tool supports all three generations of digital tachographs:

- **G1 (Generation 1)**: classic digital tachographs, Annex 1B (Reg. 3821/85)
- **G2 (Generation 2)**: Smart Tachograph V1, Annex 1C ([Reg. EU 2016/799](https://eur-lex.europa.eu/eli/reg_impl/2016/799/oj/eng))
- **G2.2 (Generation 2.2)**: Smart Tachograph V2 — the same Annex 1C of Reg. EU 2016/799, as amended by [Reg. EU 2021/1228](https://eur-lex.europa.eu/eli/reg_impl/2021/1228/oj/eng) (which introduced the second version) and [Reg. EU 2023/980](https://eur-lex.europa.eu/eli/reg_impl/2023/980/oj/eng) (transitional provisions, including OSNMA)

---

## Quick Start

1. **Download** the build for your platform from [GitHub Releases](https://github.com/Syax89/DDDTachograph_Reader/releases/latest):
   - Windows: `TachoReader-v<version>-windows-x64.zip`
   - macOS: `TachoReader-v<version>-macos.dmg`
   - Linux (x86_64): `TachoReader-v<version>-linux-x86_64.flatpak`
2. **Launch** the application (extract the zip and run `TachoReader.exe` on Windows; open the DMG and drag `TachoReader.app` to Applications on macOS; `flatpak install --user` the bundle and run `io.github.Syax89.TachoReader` on Linux — see [Installation](Installation) for the unsigned-app prompts and the Flatpak sandbox).
3. **Click "Open DDD file"** and select your `.ddd` file.
4. **Explore** the parsed data, open the activity or speed charts, and export to PDF, Excel, CSV, or JSON.

For command-line usage, see the [CLI Guide](CLI-Guide).

---

## Scope, privacy, and limits

- **Local and private:** all parsing and verification happen on your own computer. There is no upload, telemetry, or data sharing. Note that **exports are not anonymized** — they contain the real decoded values from the file.
- **Read-only:** parsing **reads** the original `.ddd` file rather than modifying it. Choose export destinations that are distinct from the source file, because an explicitly named export can overwrite an existing file. Keep the original binary for archival and legal purposes; a JSON or report export is not a cryptographic substitute for it.
- **Not a compliance tool:** the tool decodes activity records and checks digital signatures. Its Regulation (EC) No 561/2006 analysis (`--rules`, driver cards) is **indicative only**; it is not a legal determination and does not assess fines.
- **The export is yours to name:** loading a file never modifies it, but an export destination you name yourself can overwrite an existing file. Save to a distinct path and keep the original `.ddd`.
- **Integrity is reported, not guaranteed:** when the required trusted roots or signatures are unavailable, the data is still readable but its authenticity is **not** proven. The application reports the result rather than assuming trust from readable data.

---

## See also

- [Installation](Installation) · [GUI Guide](GUI-Guide) · [CLI Guide](CLI-Guide) · [Export Guide](Export-Guide) · [FAQ](FAQ) · [Troubleshooting](Troubleshooting)
- Source: [github.com/Syax89/DDDTachograph_Reader](https://github.com/Syax89/DDDTachograph_Reader) · [Installation from source](https://github.com/Syax89/DDDTachograph_Reader#from-source-developers)
