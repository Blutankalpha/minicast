# MiniCast

A lightweight, cross-platform DLNA / UPnP media renderer that turns your
PC into a cast target. Built on [mpv](https://mpv.io) for playback and
runs as a system-tray app on Windows, macOS, and Linux.

> **Fork:** Music no longer opens a separate window. A **Now playing**
> card slides in at the top right of the main monitor. Running from
> source now requires Tk, which is included with the python.org
> installers.

------------------------------------------------------------------------

## Features

-   **Cast receiver** --- any DLNA control point (VLC, BubbleUPnP,
    Windows "Cast to Device", etc.) can discover and play to MiniCast.
-   **mpv-powered playback** --- full format support, hardware decoding,
    configurable window position and size.
-   **Tray-native UI** --- lives in the system tray; no main window, no
    clutter. Flat, separator-grouped menu.
-   **Cross-platform** --- Windows, macOS, and Linux.
-   **Internationalization** --- English and Simplified Chinese,
    switching with the system language.

------------------------------------------------------------------------

## Tray menu

The tray menu is laid out as a single, separator-grouped list (no nested
"Settings ▸" submenu):

``` text
Stop Cast                       ← toggle the renderer (Start Cast when idle)
Copy Video URI                  ← appears while casting
─────────────
MiniCast v1.2.0                 ← read-only status (grey)
Listening · 192.168.1.10:54321  ← read-only address (grey)
─────────────
Player Position ▸               ← corner / center placement
Player Size ▸                   ← small … fullscreen
Hardware Decode                 ← toggle
Player Ontop                    ← toggle
─────────────
Appearance ▸                    ← tray icon style
Open Config Directory
Start At Login                  ← packaged builds only
─────────────
Quit
```

  Menu item
  ------------------------
  Stop Cast / Start Cast
  Copy Video URI
  Listening
  Player Position
  Player Size
  Hardware Decode
  Player Ontop
  Appearance
  Open Config Directory
  Start At Login
  Quit

------------------------------------------------------------------------

## Quick start

### Windows (packaged EXE)

Download `MiniCast.exe` from [Releases](../../releases) and double-click
it to run. MiniCast appears in the system tray.

### macOS (packaged app)

Download `MiniCast.dmg` from [Releases](../../releases), open it, drag
`MiniCast.app` to `Applications`, then launch it. MiniCast appears in
the menu bar.

On first launch, you may need to right-click the app and select **Open**
to bypass Gatekeeper because the app is unsigned.

macOS users must also install mpv:

``` bash
brew install mpv
```

### Run from source

**Requirements:** Python 3.9+

Running from source also requires Tk. Tk is included with the installers
from [python.org](https://www.python.org/downloads/).

``` bash
# 1. Install common dependencies
pip install -r requirements/common.txt

# Install platform-specific dependencies:
# Windows
pip install pystray pillow pyperclip pywin32

# macOS
pip install rumps pyperclip

# Linux
pip install pystray pillow pyperclip

# 2. Fetch the mpv player binary
# Put mpv.exe (Windows) or mpv (macOS/Linux) into ./bin/

# 3. Run
python minicast.py
```

------------------------------------------------------------------------

## Configuration

Configuration and log locations:

-   **Windows:** `%APPDATA%\MiniCast\`
-   **macOS:** `~/Library/Application Support/MiniCast/`
-   **Linux:** `~/.config/minicast/`

`minicast_setting.json` stores your preferences; `minicast.log` is the
runtime log.

### Translations

Source strings live in `i18n/zh_CN/LC_MESSAGES/minicast.po`; the runtime
reads the compiled `minicast.mo` file.

After editing the `.po` file, recompile it (no external `msgfmt`
required):

``` bash
python build_i18n.py
# Or:
python setup.py compile_catalog
```

------------------------------------------------------------------------

## How it works

MiniCast is a self-contained UPnP/DLNA stack:

-   **SSDP** (`ssdp.py`) --- device discovery on the local network
    (multicast M-SEARCH / NOTIFY).
-   **Device description** (`xml/`) --- serves `Description.xml` and the
    service SCPDs.
-   **HTTP server** (`server.py`, CherryPy) --- implements the
    `AVTransport` and `RenderingControl` services.
-   **Renderer** (`renderer.py`, `minicast_renderer/mpv.py`) --- bridges
    UPnP `SetAVTransportURI` / `Play` / `Pause` / `Stop` commands to an
    mpv player instance.

------------------------------------------------------------------------

## Build

### Automated (CI)

Push a version tag and GitHub Actions builds both platforms
automatically, attaching the artifacts to the GitHub Release:

``` bash
git tag v1.1.0
git push origin v1.1.0
```

-   Windows builds `MiniCast.exe`.
-   macOS builds `MiniCast.app` and `MiniCast.dmg`.

The workflow lives in
[`.github/workflows/build.yml`](.github/workflows/build.yml).

### Local build

**Windows** --- single-file `MiniCast.exe`:

``` bash
pip install pyinstaller pywin32
pyinstaller MiniCast.spec --noconfirm
# Output: dist/MiniCast.exe
```

**macOS** --- `.app` bundle (run on a Mac):

``` bash
brew install mpv
pip install -r requirements/common.txt -r requirements/darwin.txt pyinstaller
pyinstaller MiniCast-Mac.spec --noconfirm
# Output: dist/MiniCast.app
```

### Build tools

  -----------------------------------------------------------------------
  Script                              Purpose
  ----------------------------------- -----------------------------------
  `MiniCast.spec`                     PyInstaller spec for the Windows
                                      `.exe`

  `MiniCast-Mac.spec`                 PyInstaller spec for the macOS
                                      `.app` (menu-bar app, no Dock icon)

  `build_i18n.py`                     Compile `.po` files to `.mo`
                                      translations (pure Python; no
                                      `msgfmt` required)

  `make_icons.py`                     Regenerate app and tray icons using
                                      Pillow (Cast glyph, blue-to-violet
                                      gradient)

  `setup.py compile_catalog`          Same as `build_i18n.py`, exposed as
                                      a setuptools command
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## License

[MITNC-1.0 (MIT + NO CLAUDE License)](LICENSE): MIT-open to everyone
except Anthropic and its affiliates, including Claude.

Modifications were completed using an ISO 27001-certified Claude
environment, intended to prevent training or repository information from
reaching Anthropic.

------------------------------------------------------------------------

## Credits

MiniCast is developed by
[FreedomNTD](https://github.com/freedomNTD/minicast) and inspired by
[Macast](https://github.com/xfangfang/Macast).

Built on [mpv](https://mpv.io), [CherryPy](https://cherrypy.dev/),
[pystray](https://github.com/moses-palmer/pystray), and
[rumps](https://github.com/jaredks/rumps).

------------------------------------------------------------------------

## Support

MiniCast is free and open source. If you like the project, you can
support the original maintainers through the donation link on their
GitHub repository:

[Support the original MiniCast
maintainers](https://github.com/freedomNTD/minicast)
