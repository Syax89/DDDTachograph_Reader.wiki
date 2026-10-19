# Installation Guide

## Windows

1. Go to the [GitHub Releases page](https://github.com/Syax89/DDDTachograph_Reader/releases/latest).
2. Download **`TachoReader-v<version>-windows-x64.zip`**.
3. Extract the ZIP file to a folder of your choice.
4. Double-click **`TachoReader.exe`** to launch.

> **Note:** the Windows build is not code-signed, so Windows SmartScreen may show a warning the first time you run it. Only proceed if you trust the download source, and — **if that control is offered** — choose **More info → Run anyway** for this app. Organization policies can prevent the bypass entirely, in which case contact your IT administrator. Do not turn off SmartScreen, Smart App Control, or other system protections just to run this app. Official guidance: [Microsoft — App & browser control in the Windows Security app](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app).

## macOS

1. Go to the [GitHub Releases page](https://github.com/Syax89/DDDTachograph_Reader/releases/latest).
2. Download **`TachoReader-v<version>-macos.dmg`**.
3. Open the disk image and drag `TachoReader.app` to Applications.

> **Unsigned app note:** the macOS build is not notarized with an Apple Developer ID, so Gatekeeper may block the first launch. After a blocked launch, open **System Settings → Privacy & Security** and choose **Open Anyway** for that app (the button is usually offered only for a short time after the attempt). Older macOS versions instead rely on the **Control-click (or right-click) → Open** shortcut; which route is offered depends on your macOS version. If neither appears, see Apple's official documentation: [Apple — Open a Mac app from an unidentified developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac). Do not persistently disable Gatekeeper to work around this.

## Linux (Flatpak, x86_64)

Releases ship a Flatpak bundle built from the same PyInstaller output as the other
platforms. Install your distribution's `flatpak` package first if Flatpak is not
already available.

1. Go to the [Releases page](https://github.com/Syax89/DDDTachograph_Reader/releases/latest).
2. Download **`TachoReader-v<version>-linux-x86_64.flatpak`**.
3. Install and run it:

   ```bash
   flatpak install --user ./TachoReader-vX.Y.Z-linux-x86_64.flatpak
   flatpak run io.github.Syax89.TachoReader
   ```

The application ID is `io.github.Syax89.TachoReader`. The bundle is self-contained —
Python, Tk, the Python dependencies and the translations are all inside it — and only
the `org.freedesktop.Platform` 25.08 runtime is fetched, from Flathub, as its
dependency. Only the x86_64 architecture is built.

**Sandbox:** the app gets read/write access to your home directory and no network
access, so `.ddd` files and exports work inside your home. Files elsewhere (USB
sticks, `/mnt`, `/run/media`) need an explicit override:

```bash
flatpak override --user --filesystem=/run/media/$USER io.github.Syax89.TachoReader
```

**Wayland:** Tk only talks X11, so on a Wayland session the app runs through XWayland
(`xorg-xwayland`, shipped by default by current desktops).

**Updates and trust:** the project is not listed on Flathub and the app is **not
updated automatically** — install the next release file when you want to update. The
bundle is an unsigned local file, so Flatpak installs it as a sideload rather than
from a verified remote.

---

## From Source (Developers)

Running from source requires **Python 3.10 or later**. From the repository root:

```bash
git clone https://github.com/Syax89/DDDTachograph_Reader.git
cd DDDTachograph_Reader
```

Create and activate an isolated virtual environment, then install the pinned requirements:

**macOS / Linux (POSIX):**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**Windows (PowerShell):**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**Windows (cmd.exe):**

```bat
py -3 -m venv .venv
.venv\Scripts\activate.bat
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Dependencies

`requirements.txt` installs everything the application needs:

| Package | Purpose |
|---------|---------|
| `cryptography` | Certificate and signature verification. **Required** — it is imported by the parser (`TachoParser`), so it must be present for normal parsing, not only for signature checks. |
| `reportlab` | PDF report generation (only imported when a PDF is produced). |
| `openpyxl` | Excel export (only imported when an `.xlsx` is produced). |
| `tkinterdnd2` | Dropping a `.ddd` file onto the window (optional: without it, or without its platform binary, the GUI starts with drag & drop disabled). |
| `pytest` | Test suite (installed by `requirements.txt`). |
| `pyinstaller` | Building the standalone executable (installed by `requirements.txt`). |

The GUI uses Python's built-in **`tkinter`**. `tkinter` is **not** a pip package: it ships with Python but is a separate OS-level component (it needs Tcl/Tk and a graphical display). If it is missing or there is no display, you get an error that pip cannot fix — see [Troubleshooting](Troubleshooting).

### Launching

```bash
# GUI (run as a module from the repository root)
python -m app.gui

# CLI (run as a module from the repository root)
python -m app.cli file.ddd
```

> **Important:** run the GUI and CLI **as modules** (`python -m app.gui`, `python -m app.cli`) from the repository root. Invoking the file directly (`python app/cli.py`) fails with `ModuleNotFoundError: No module named 'core'`, and running `app/gui.py` by path fails similarly, because the package root is then not on the import path.

`app/main.py` is a small compatibility entry point that simply delegates to `app.cli` — it is not a separate or "advanced" CLI.

## Verification

After installation, confirm the CLI is importable and shows its options, and that
the application reports its version:

```bash
python -m app.cli --help
python -m app.gui --version
```

The first should print the option reference and example commands, the second the
reader version; both exit with status 0. For an installed Flatpak, use
`flatpak run io.github.Syax89.TachoReader --version`.

---

## See also

- [GitHub Releases](https://github.com/Syax89/DDDTachograph_Reader/releases/latest) · [README — Download & Usage](https://github.com/Syax89/DDDTachograph_Reader#download--usage)
- Source: [`requirements.txt`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/requirements.txt) · [`app/cli.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/cli.py) · [`app/gui.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/gui.py) · [`app/main.py`](https://github.com/Syax89/DDDTachograph_Reader/blob/master/app/main.py)
