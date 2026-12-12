# Zhongyu Chinese Copybook Generator (Electron Edition)

> **This repository has been merged into [zhongyu_copybook](https://github.com/pollybird/zhongyu_copybook) and is no longer updated.**
> Chinese copybooks are now part of "Zhongyu Copybook Generator" 3.0.0, where English and Chinese copybooks can be switched in one app. Get the latest version and installers from the merged repository:
> GitHub <https://github.com/pollybird/zhongyu_copybook> | GitCode <https://gitcode.com/pollybird/zhongyu_copybook> | Gitee <https://gitee.com/pollybird/zhongyu_copybook>

[中文](README.md) | **English**

A desktop application that generates Chinese character copybooks. Enter Chinese text, pick a grid type and a generation mode, preview in real time, then print directly or export to PDF.

Current version: **2.0.3** (rewritten from PyQt6 to Electron since 2.0.0, see [UPGRADE.md](UPGRADE.md))

Copyright (c) 2026 Taizhou Jiangyan Zhongyu Information Technology Co., Ltd. · Website: https://www.tzzhy.cn/

## Features

- **Four grid types**: Mi-character Grid, Tian-character Grid, Hui-character Grid, Composition Paper
- **Four generation modes**: Trace, Copy, Trace + Copy, Copybook Only
- **Real-time preview**: Canvas-rendered 595×842 pages, PageUp/PageDown paging
- **Screen OCR**: select any screen area and automatically fill the input box with the recognized text; supports Simplified Chinese / English / English + Chinese
- **Multiple tabs**: edit several projects at once, with a prompt when closing unsaved tabs
- **Custom header fields**: up to 3 (e.g. Class, Name, No.), with title and page-number support
- **Project files**: `.zyzcb` format, bidirectionally compatible with the original PyQt6 v1.0.0, with file association registered (double-click to open)
- **Print & Print Preview**: no need to export a PDF first — **Ctrl+P** opens the system print dialog directly; the preview window lets you check each page, zoom, and follow page numbers while scrolling
- **Automatic Chinese/English UI** (new in 2.0.1): follows the system language — Chinese UI on Chinese systems, English as the fallback for everything else; the `.zyzcb` project file format is unaffected
- **PDF export**: multi-page A4 with high-resolution tracing/grid rendering; printing and exporting share the same A4 rendering pipeline for identical output
- **System fonts**: automatically detects all installed system fonts

## Font Recommendation

To ensure the best display and printing quality, **it is recommended that users install the following fonts on their own**:

- **Tian Yingzhang Regular Script (田英章楷书)** — standard regular script, suitable for students to practice
- **Founder Hard-tip Calligraphy Regular Script (方正硬笔书法楷体)** — hard-tip calligraphy style with clear strokes
- **Founder Hard-tip Regular Script Simplified (方正硬笔楷书简体)** — standard hard-tip regular script

After installing the fonts, they will be available in the **Settings → Font** dropdown menu.

> Without these fonts, the application falls back to system default fonts (KaiTi, SimSun, etc.), which may not look as good as professional calligraphy fonts.

## Tech Stack

- Electron 33 + electron-vite 2 + Vite 5 (plain JavaScript, no frontend framework)
- Canvas 2D layout rendering, tesseract.js offline OCR (bundled tessdata_fast language data)
- electron-builder cross-platform packaging (Windows NSIS, Linux AppImage/deb/rpm, macOS zip/dmg)

## Development

```bash
# Install dependencies (a registry mirror is recommended in mainland China)
npm install --registry=https://registry.npmmirror.com
# If the Electron binary download is slow:
# export ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/

# Development mode
npm run dev

# Build
npm run build

# Package installer for the current platform (output to dist/)
npm run dist

# Specific platform / architecture
npx electron-builder --linux AppImage deb rpm   # optional --x64 / --arm64
npx electron-builder --win nsis
npx electron-builder --mac zip
```

Requires Node.js 18 or later.

## Usage

1. Enter the Chinese text for the copybook in the **Input Content** box on the left, or click **Screen OCR** to capture text from the screen automatically
2. Adjust font, font size, and position offsets
3. Choose a grid type (Mi-character / Tian-character / Hui-character / Composition Paper) and a generation mode (Trace / Copy / Trace + Copy / Copybook Only)
4. Set the title and custom header fields
5. Set the page number format and position
6. Save / load `.zyzcb` project files
7. Click **Export PDF** to generate the copybook file, or use **File menu → Print / Print Preview** to print directly

### Print & Print Preview

- **File → Print (Ctrl+P)**: renders all pages of the current project, then opens the system print dialog — pick a printer and print directly
- **File → Print Preview**: opens a standalone preview window to check each page, with zoom (fit width / 40%~200%) and page numbers that follow scrolling; you can also click **Print** right in that window
- Printing and PDF export share the same A4 rendering pipeline (192 DPI), so the output is identical

### Screen OCR

- Click the **Screen OCR** button below the input box and choose the recognition language (Simplified Chinese / English / English + Chinese)
- Once the screen is frozen, drag to select the text area to recognize
- **Enter** or double-click to confirm, **Esc** to cancel; the recognized text is filled into the input box automatically
- OCR language data is bundled — no network required

### Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+N | New project |
| Ctrl+O | Open project |
| Ctrl+S | Save project |
| Ctrl+Shift+S | Save As |
| Ctrl+P | Print |
| Ctrl+F | Export PDF |
| PageUp / PageDown | Preview paging |
| Alt+F / Alt+E / Alt+H | Open File / Edit / Help menu |

## Directory Structure

```
├── src/
│   ├── main/              # Main process (windows, menus, IPC, OCR, print & PDF export)
│   ├── preload/           # Preload scripts (contextIsolation safe bridge)
│   ├── renderer/          # Renderer process (index.html main UI, print.html print rendering, preview.html print preview, sel.html screen selection)
│   └── shared/            # i18n.js shared translation module, version.js single source of version (main + renderer)
│       └── src/
│           ├── engine/    # copybook.js layout engine, zyzcb-format.js project file I/O
│           └── assets/    # agreement texts
├── tests/                 # Automated tests (node:test, run with npm test)
├── resources/             # Icons, OCR language data (ocr-data)
└── out/                   # Build output
```

## License

[Apache-2.0](LICENSE)
