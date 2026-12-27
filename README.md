# MONOLITH

[![CI](https://github.com/DanielMellen-University/MONOLITH/actions/workflows/headless.yml/badge.svg?branch=main)](https://github.com/DanielMellen-University/MONOLITH/actions/workflows/headless.yml)
![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=flat-square)
![CMake 3.16+](https://img.shields.io/badge/CMake-3.16%2B-064F8C?style=flat-square)
![Linux](https://img.shields.io/badge/platform-Linux-555555?style=flat-square)
[![License: MIT](https://img.shields.io/badge/license-MIT-8fd19a?style=flat-square)](https://github.com/DanielMellen-University/MONOLITH/blob/main/LICENSE)

MONOLITH is a small desktop environment that runs as one Linux program. It is written in C++23 on SDL2 and draws everything itself inside a single window: a window manager with overlapping windows, a taskbar, a Start menu and desktop icons, plus nine built-in apps. Its files live in their own filesystem under `~/.monolith/`, kept apart from the rest of your home folder. You start one binary and work inside it.

Most of what a desktop normally gets from the operating system is built here instead. The window manager handles dragging, resizing, focus, z-order and session restore. Apps talk to the shell through one controller interface and never call each other. Every file save goes through an atomic writer, so a failed save leaves the old file as it was. That makes the repo a compact look at event routing, UI state and safe file I/O in modern C++.

MONOLITH is finished at 1.0.2. Its successor is [M0N0LITH-2](https://github.com/DanielMellen-University/M0N0LITH-2), written in [Relic](https://github.com/DanielMellen-University/Relic).

![MONOLITH desktop with the Text Editor, Terminal and Filesystem open. The Terminal lists and reads files, makes a folder that shows up in Filesystem, and Snake is launched from the Start menu.](docs/demo.gif)

**Status:** 1.0.2 (November 2026). See the [roadmap](docs/ROADMAP.md).

## Quick start

MONOLITH builds on Linux. You need a C++23 compiler (CI uses GCC 13 on Ubuntu 24.04), CMake 3.16 or newer, pkg-config, Python 3, SDL2, and SDL2_ttf 2.0.18 or newer.

On Ubuntu, Debian or Pop!_OS:

```bash
sudo apt install build-essential cmake pkg-config python3 libsdl2-dev libsdl2-ttf-dev
```

Build:

```bash
git clone https://github.com/DanielMellen-University/MONOLITH.git
cd MONOLITH
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

The first build downloads `stb_image.h` (used for PNG and JPEG wallpapers) and checks its SHA-256, so it needs network access. See [Building](docs/development/building.md) for the dependency list and common build errors.

Run from the repository root so the bundled font and sample wallpapers in `assets/` are found (without the font, MONOLITH looks for DejaVu Sans in the system font folders):

```bash
./build/monolith
```

To run the headless test suite that CI runs:

```bash
ctest --test-dir build --output-on-failure
```

On first launch, with no saved session, MONOLITH creates `~/.monolith/fs/` and opens Terminal, Filesystem, Text Editor (on `welcome.txt`) and Settings. When you quit, it saves your open windows to `~/.monolith/session.txt` and restores them next time.

## Apps

| App | What it does | Guide |
|-----|--------------|-------|
| Terminal | Command line for the internal filesystem: `ls`, `cd`, `cp`, `mv`, `rm`, `cat`, `open`, history, Tab completion | [terminal.md](docs/apps/terminal.md) |
| Text Editor | Plain text editor with syntax colors, undo, Find and Replace | [text-editor.md](docs/apps/text-editor.md) |
| Filesystem | Graphical file browser: create, rename, delete, copy, cut, paste, filter | [filesystem-browser.md](docs/apps/filesystem-browser.md) |
| Drawing | Pixel sketching with pen, eraser, fill, line, rectangle and color picker; saves `.modr` files | [drawing.md](docs/apps/drawing.md) |
| Settings | Desktop color, wallpaper image and fit, clock format, text size | [settings.md](docs/apps/settings.md) |
| Snake | Classic Snake on a 20x20 board with a saved high score | [snake.md](docs/apps/snake.md) |
| Minesweeper | Three difficulties with saved best times | [minesweeper.md](docs/apps/minesweeper.md) |
| Pong | One player against a simple AI, first to 5 | [pong.md](docs/apps/pong.md) |
| Breakout | Five rows of bricks, three lives | [breakout.md](docs/apps/breakout.md) |

Every app can run in several windows at once. Open them from the Start menu (games are under **Games**) or from the desktop icons.

## Features

- **Windows.** Drag by the title bar, resize from any edge or corner, and minimize, maximize or close from the title bar buttons. Click a window to bring it to the front.
- **Taskbar and Start menu.** One taskbar button per window and a clock. The Start menu opens with the Start button or Ctrl+Escape, and you can type to filter it.
- **Desktop icons.** Terminal, Filesystem, Editor, Drawing and Settings sit on the left. Double-click to open one.
- **Keyboard.** Alt+Tab and Alt+Shift+Tab switch windows.
- **Files.** Text files open in the Text Editor and `.modr` drawings open in Drawing. A file is open in at most one window at a time.
- **Sessions.** On quit, MONOLITH saves open windows, their positions and the files open in Editor and Drawing, and restores them on the next launch.
- **Appearance.** Settings changes the desktop color, wallpaper image and fit, 12 or 24 hour clock, and text size.

## Limits

- Linux only. CI builds on Ubuntu 24.04.
- The desktop is a fixed 1280x720 window. It does not resize.
- Windows do not snap or tile.
- The nine apps are compiled in. There is no way to install other apps.
- The internal filesystem has paths, files and folders, but no permissions or owners.
- Session restore brings back the window layout and open files, not unsaved edits.
- The Text Editor opens documents up to 16 MiB and 65,536 lines. A Drawing canvas is at most 4096 pixels per side.
- Settings offers six background colors and three wallpaper fit modes. There is no file picker for wallpapers; you type the path.

More limits are listed in [internals/limits.md](docs/internals/limits.md).

## How it works

```mermaid
flowchart TD
    Main["main.cpp<br/>SDL2 setup, event loop, session save on quit"]
    WM["WindowManager<br/>frames, drag and resize, focus, taskbar, Start menu, desktop icons, wallpaper, sessions"]
    Reg["AppRegistry<br/>one table for the Start menu, desktop icons and session restore"]
    Apps["Apps, one App object per window<br/>Terminal, Text Editor, Filesystem, Drawing, Settings, Snake, Minesweeper, Pong, Breakout"]
    Ctl["IWindowController<br/>how an app asks the shell to open a file, change settings or notify others"]
    FS["Filesystem<br/>virtual paths mapped to ~/.monolith/fs/"]
    DS["DesktopSettings<br/>~/.monolith/desktop_settings.txt"]
    AW["Atomic writer<br/>write a temp file, sync, rename into place"]
    Host[("Host disk under ~/.monolith/")]

    Main --> WM
    WM --> Reg
    WM --> Apps
    Apps -- "calls" --> Ctl
    Ctl -- "handled by" --> WM
    Apps -- "read and write files" --> FS
    WM --> DS
    FS --> AW
    DS --> AW
    AW --> Host
```

- **One SDL window.** The whole desktop is drawn inside a fixed 1280x720 SDL window. The window manager draws frames, the taskbar and the Start menu, and gives each app a client rectangle to render into.
- **Native apps.** Each app is a C++ class implementing the `App` interface (`render`, `handleEvent`, `update`, plus focus, resize and file callbacks). Apps never call each other. They ask the shell for things through `IWindowController`, for example "open this path" or "set the wallpaper".
- **Internal filesystem.** Apps use virtual paths like `/home/monolith/notes.txt`. The `Filesystem` class maps them to `~/.monolith/fs/` on the host. Terminal, Text Editor, Filesystem, Drawing and Settings share one `Filesystem` instance.
- **Atomic writes.** Every write goes to a hidden temporary file next to the target and is renamed into place only after it is fully written and synced, so a failed save never leaves a half-written file.
- **App registry.** One table in `src/window/AppRegistry.hpp` drives the Start menu, the desktop icons and session restore.

The diagram leaves out the smaller helpers: the text texture cache, clip helpers, and the session and Start menu filter code. Read [Architecture](docs/architecture.md) for the full picture.

## Assurance

[MONOLITH-FV-AUDIT](https://github.com/DanielMellen-University/MONOLITH-FV-AUDIT) is a separate record of a bounded check against this repository at v1.0.1 (`446e107`). The [assurance summary](https://github.com/DanielMellen-University/MONOLITH-FV-AUDIT/blob/main/docs/05-assurance-summary.md) lists the runs and their limits.

The check is TLA+ models run in TLC, an ASan/UBSan pass over the headless tests, short libFuzzer runs of the terminal lexer and the `.modr` codec, and a CBMC smoke harness. TLC checked small finite models (window lifecycle, atomic workspace publication, two cooperating writers). The fuzz runs sample finite inputs for ten seconds each. CBMC checked an isolated harness only. It could not parse the lexer translation unit, so it did not check MONOLITH source.

This is not whole-program formal verification. The models leave SDL, OS locks, and rename as assumptions. No MONOLITH source was changed for the audit.

## Documentation

| Page | Contents |
|------|----------|
| [Documentation hub](docs/README.md) | Index of every doc |
| [Using the desktop](docs/desktop.md) | Windows, taskbar, Start menu, desktop icons, shortcuts |
| [Architecture](docs/architecture.md) | Window manager, app model, rendering, input |
| [Filesystem](docs/filesystem.md) | Virtual paths, host storage, file API |
| [Limits](docs/internals/limits.md) | Every fixed size and count limit |
| [App guides](docs/README.md#apps) | One page per app |
| [Development](docs/README.md#development) | Building, testing, CI, repo layout, contributing |
| [Roadmap](docs/ROADMAP.md) | Current release, what 1.0 includes, and what it leaves out |
| [Changelog](CHANGELOG.md) | Change history |

## Scope

Despite the name, MONOLITH is a normal Linux application, not an operating system kernel. It has no custom language of its own. The related language project is [Relic](https://github.com/DanielMellen-University/Relic). The successor desktop is [M0N0LITH-2](https://github.com/DanielMellen-University/M0N0LITH-2) (MONOLITH 2), in its own repository.

## License

MIT. See [LICENSE](LICENSE).
