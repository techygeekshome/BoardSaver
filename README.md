<div align="center">

<img src="https://raw.githubusercontent.com/techygeekshome/BoardSaver/main/icons/icon128.png" alt="Board Saver for Pinterest logo" width="96" height="96">

# Board Saver for Pinterest

**Save every image on a Pinterest board in full quality. Duplicates removed, one ZIP download.**

[![Version](https://img.shields.io/github/v/release/techygeekshome/BoardSaver?label=version&color=4c9bff)](https://github.com/techygeekshome/BoardSaver/releases)
[![Platform](https://img.shields.io/badge/browser-Chrome%20%7C%20Edge%20%7C%20Firefox-0078d4)](#%EF%B8%8F-download--install)
[![License](https://img.shields.io/badge/license-GPL--3.0-3fb950)](LICENSE)
[![Made by TechyGeeksHome](https://img.shields.io/badge/made%20by-TechyGeeksHome-b191f2)](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=boardsaver)
[![Support on Ko-fi](https://img.shields.io/badge/support-Ko--fi-ff5e5b)](https://ko-fi.com/techygeekshome)

[Download](#%EF%B8%8F-download--install) · [Features](#-what-it-does) · [Privacy](#-privacy) · [Full guide](https://techygeekshome.info/browser-extensions/board-saver/?utm_source=github&utm_medium=referral&utm_campaign=boardsaver) · [License](#-license)

</div>

---

## 🎬 See it in action

[![Board Saver for Pinterest demo video](https://img.youtube.com/vi/U-darF_RiPI/maxresdefault.jpg)](https://www.youtube.com/watch?v=U-darF_RiPI)

---

Save every image on a Pinterest board in one go, at the best quality Pinterest has. Board Saver skips the duplicates for you and hands you everything in a single ZIP file.

The full guide, with every step explained, is on [TechyGeeksHome](https://techygeekshome.info/browser-extensions/board-saver/?utm_source=github&utm_medium=referral&utm_campaign=boardsaver).

## 📸 Screenshots

<p float="left">
  <img src="https://raw.githubusercontent.com/techygeekshome/BoardSaver/main/screenshots/board-saver-collecting-pins.jpg" width="49%" />
  <img src="https://raw.githubusercontent.com/techygeekshome/BoardSaver/main/screenshots/board-saver-download-zip.jpg" width="49%" />
</p>
<p float="left">
  <img src="https://raw.githubusercontent.com/techygeekshome/BoardSaver/main/screenshots/board-saver-duplicates-removed.jpg" width="49%" />
  <img src="https://raw.githubusercontent.com/techygeekshome/BoardSaver/main/screenshots/board-saver-open-board.jpg" width="49%" />
</p>
<p float="left">
  <img src="https://raw.githubusercontent.com/techygeekshome/BoardSaver/main/screenshots/board-saver-results.jpg" width="49%" />
</p>

## ✨ What it does

- **Grabs the whole board**, including board sections, even on boards with thousands of pins. Sections become folders in the ZIP.
- **Full-size images**, not the shrunk-down copies Pinterest shows you.
- **Removes duplicates**: the same picture pinned twice, or a smaller copy of an image you already have. The biggest copy is kept.
- **You choose what goes in**: a preview grid with tick boxes and a minimum size filter.
- **One ZIP download**, numbered in board order, with an optional CSV of pin titles and links.
- **Video pins** can be included as MP4 files.

## ⬇️ Download & install

Pick the download for your browser from the [latest release](https://github.com/techygeekshome/BoardSaver/releases/latest).

| Browser | Download | Store listing |
|---|---|---|
| Chrome, Brave, Opera, Vivaldi | `BoardSaver-chrome.zip` | Not listed |
| Microsoft Edge | `BoardSaver-edge.zip` | Edge Add-ons, in review |
| Firefox | `BoardSaver-firefox.zip` | Firefox Add-ons, awaiting review |

`BoardSaver.zip` is the same package as the Chrome and Edge downloads.

### Chrome, Edge, Brave, Opera and Vivaldi

1. Unzip the download somewhere you'll keep it.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and pick the `board-saver` folder.

### Firefox

Board Saver is waiting for review on Firefox Add-ons, and that will be the easiest way to install it. Until then you can try it for the current session:

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and pick `BoardSaver-firefox.zip`.

Firefox removes temporary add-ons when it closes. Needs Firefox 142 or newer.

### Build it yourself

The code in this repo is the Chromium version. `manifest.firefox.json` is the Firefox manifest. Run `./build.sh` to make every package in `dist/`.

## 🧭 How to use

1. Open a Pinterest board (or one section of it).
2. Click the Board Saver icon. It counts the pins as it finds them.
3. A results tab opens and downloads each image at full size, with duplicates already taken out.
4. Untick anything you don't want and click **Download ZIP**.

## 🔒 Privacy

Everything runs inside your browser. Board Saver only talks to Pinterest to read the board and fetch the images. It has no account, no analytics and sends nothing anywhere else. The only thing it stores is your filter settings, on your own computer.

Guides and See what's new are links to our website. They are built in, and a page opens only when you click one. The link says which extension it came from, so we can count visits. It says nothing about you, and the extension itself sends nothing to us.

## ☕ Support

Board Saver for Pinterest is free and always will be. If it saved you some time, you can [buy us a coffee on Ko-fi](https://ko-fi.com/techygeekshome). Welcome, but never expected.

## 🐛 Support & contributing

Found a bug or have a request? [Open an issue](https://github.com/techygeekshome/BoardSaver/issues) or [get in touch](https://techygeekshome.info/contact/?utm_source=github&utm_medium=referral&utm_campaign=boardsaver). Pull requests are welcome.

## 📄 License

GPL-3.0. Free for everyone, including commercial use.

Board Saver is an independent tool made by [TechyGeeksHome](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=boardsaver). It is not affiliated with, endorsed by or connected to Pinterest. The images you save still belong to the people who made them.

© 2026 TechyGeeksHome.

---

<div align="center">

Made with ❤️ by [**TechyGeeksHome**](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=boardsaver)

[Website](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=boardsaver) · [YouTube](https://www.youtube.com/channel/UCtEuFj1SMLiuRoucD1hv8dA) · [X](https://x.com/TechyGeeks1) · [Instagram](https://www.instagram.com/andrewarmstrongtgh/)

</div>
