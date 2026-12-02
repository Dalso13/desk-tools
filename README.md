# Desk Tools

English · [한국어](README.ko.md)

[![Latest release](https://img.shields.io/github/v/release/Dalso13/desk-tools?label=release)](https://github.com/Dalso13/desk-tools/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Dalso13/desk-tools/total)](https://github.com/Dalso13/desk-tools/releases)
![Platform](https://img.shields.io/badge/platform-macOS%2014%2B%20%7C%20Windows%2010%2B-lightgrey)

**A small toolbox that lives in your menu bar.**
Screenshots, clipboard history, sticky notes and the little converters you open every day — in one lightweight app for macOS and Windows.

![Desk Tools](docs/screenshot.png)

## Contents

- [Why Desk Tools](#why-desk-tools)
- [Features](#features)
- [Download](#download)
- [FAQ](#faq)
- [License](#license)

## Why Desk Tools

- **One app instead of five** — capture, clipboard, notes, color picker and converters, one shortcut away.
- **Light when idle** — sits in the menu bar at ~0% CPU. Windows only open when you need them.
- **Stays on your computer** — no account, nothing is sent anywhere. Works offline.
- **Same on Mac and Windows** — same tools, same shortcuts.

## Features

**Capture**
- **Screenshot** — area, window or full screen, then draw on it
- **Screen recording** — record video and turn it into a GIF
- **Board** — lay out several captures on one canvas and export
- **Ruler** — measure sizes and gaps on screen

**Clipboard**
- **Clipboard history** — text, colors and images, pasted back with a shortcut
- **Snippets** — saved text you can paste anywhere
- **Symbols** — arrows, punctuation and math symbols

**Notes**
- **Sticky notes** — Markdown notes pinned to your screen. Type `/` for headings, checklists and more. Each note is a plain `.md` file.

**Color, image & video**
- **Color picker** — pick from the screen, copy in several formats
- **Image converter** — batch convert, compress and resize to WebP, AVIF, JPEG or PNG
- **Video to GIF** — pick a range, size and frame rate

**Text**
- JSON formatter · JWT decoder · Base64 · Timestamp converter · UUID

Don't need some of them? Turn tools off in Settings — they disappear from menus and shortcuts too.

## Download

| Platform | Download |
|---|---|
| macOS 14+ (Apple Silicon) | [**DeskTools_aarch64.dmg**](https://github.com/Dalso13/desk-tools/releases/latest/download/DeskTools_aarch64.dmg) |
| Windows 10 / 11 (64-bit) | [**DeskTools_x64-setup.exe**](https://github.com/Dalso13/desk-tools/releases/latest/download/DeskTools_x64-setup.exe) |

These links always point to the latest version. Older versions and release notes are on the [Releases](https://github.com/Dalso13/desk-tools/releases) page.

## FAQ

### macOS asks for Screen Recording and Accessibility

Screen Recording is used by screenshot, recording, color picker and ruler. Accessibility lets clipboard, snippets and symbols paste straight into the app you were using.
You can change both later in System Settings › Privacy & Security.

### Windows says "Windows protected your PC"

The installer isn't code-signed yet, so SmartScreen shows a warning the first time. Click **More info → Run anyway**.

### Can I change the language?

Desk Tools follows your system language (English or Korean). You can change it in Settings › General › Language.

### How do I update?

When a new version is out, Desk Tools asks once when you open its window. You can also check anytime in Settings › About › Version.

### Where are my notes?

In the `Desk Tools Notes` folder inside your Documents folder, one `.md` file per note. You can change the folder in the Notes settings.

### Found a bug or have an idea?

Open an [issue](https://github.com/Dalso13/desk-tools/issues). Please include your OS and the app version (Settings › Version).

## License

Desk Tools is free to use. The source code is not public — see [LICENSE](LICENSE).

It's built on open-source software including [Tauri](https://tauri.app), [Svelte](https://svelte.dev), [CodeMirror](https://codemirror.net) and [FFmpeg](https://ffmpeg.org) (LGPL-2.1).
The full list is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
