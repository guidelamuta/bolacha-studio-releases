<img src="assets/bolacha-studio-icone.png" width="96" align="right" alt="">

# Bolacha Studio

**DVD and Blu-ray authoring on the Mac: menus, timelines, chapters, subtitles and multiple sound tracks, built as a folder, an image or a burned disc.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![Bolacha Studio](assets/bolacha-studio-en.png)

## Features

- DVD (NTSC or PAL) and Blu-ray (1080p and 1080i), with menus that work on a living-room player
- Menus from the library or from a layered `.psd`; buttons made automatically for each timeline or chapter
- Several sound and subtitle tracks per timeline, each with its language; buttons that switch sound and subtitles
- A flowchart of the links, Disc Check (it even flags tracks with no language) and a virtual remote to test before burning
- Builds the folder (VIDEO_TS or BDMV), an `.iso` image or burns straight to disc, checking it file by file

## Download and install

- **Download:** [version 2026.12.26 (.dmg)](https://github.com/guidelamuta/bolacha-studio-releases/releases/download/v2026.12.26/BolachaStudio-2026.12.26.dmg) · [release page](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/v2026.12.26)
- **Requirements:** Apple silicon Mac · macOS 14 (Sonoma) or later · a DVD or Blu-ray burner to burn discs
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway* (macOS may ask this for the `.dmg` first, and then for the app); on macOS 14, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"`. [Step by step](#install)
- **Updates:** automatic, or from the Bolacha Studio menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.

## Install

1. Download the `.dmg` above (or from [Releases](https://github.com/guidelamuta/bolacha-studio-releases/releases/latest)), open
   it and drag **Bolacha Studio** into **Applications**.
2. **First launch (app not verified by Apple).** The app has no paid Apple signature, so the first time macOS
   blocks it, saying it cannot verify the developer. macOS may block the `.dmg` itself first, and then the app: allow
   each one the same way, and never click *Move to Trash*. To allow it:
   - **macOS 15 (Sequoia) or later:** try to open the app once and close the warning. Go to **System Settings →
     Privacy & Security**, scroll to the bottom and click **Open Anyway** next to the app's name. Confirm with
     **Open Anyway** and type your Mac password.
   - **macOS 14 (Sonoma):** right-click the app in Applications → **Open** → **Open**.
   - **Or, once and for all, in Terminal:**
     ```
     xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"
     ```
   This is only needed the first time. After that the app opens normally and updates arrive without the warning.
3. On first launch the app downloads the free disc tools it uses (about 24 MB, only once).

(Called Discwright up to 1.1 and Bolacha in 1.2; when opened, it renames itself in the Applications folder.)

## Updates

The app updates itself: it looks for a new version once a day (or from the Bolacha Studio menu → *Check for Updates…*).
Every update is signed (EdDSA) and the app only installs what carries the matching signature. `appcast.xml` in
this folder is the feed it checks, and the [version history](CHANGELOG.md) says what changed in each one.

## Support

Bolacha Studio is free and stays free. If it helps your work, you can support it with a coffee:
[buymeacoffee.com/guidelamuta](https://buymeacoffee.com/guidelamuta) (also in Help → *Support Bolacha Studio*).
A donation is a gift: it buys no licence, feature or support.

## Issues and suggestions

Open an [issue](https://github.com/guidelamuta/bolacha-studio-releases/issues/new/choose) with the version, your macOS,
the disc type and what happened.

## Licences and credits

Bolacha Studio © 2026 Guilherme Delamuta is free software under the [GNU Affero General Public License, version 3](LICENSE):
you may use, copy, change and share it, and whoever shares a changed version, or offers it to others over a
network, must share its source code under the same licence. It comes with no warranty. The source code of each
version sits beside the `.dmg`, on its [release page](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/v2026.12.26) (`BolachaStudio-<version>-source.zip`).

Bolacha Studio runs free programs to encode video and write discs, all built from their official source and
downloaded by the app from the [`tools`](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/tools)
release, which also holds `disc-tools-3-sources.zip` (the complete source, the tsMuxeR change and the build scripts):

- **ffmpeg, ffprobe** (FFmpeg developers) · **x264** (x264 project) — GPL 2.0+
- **dvdauthor, spumux** (Scott Smith and contributors) — GPL 2.0+
- **tsMuxeR** (its contributors) — Apache 2.0
- **cdrecord / cdrtools** (Joerg Schilling) — CDDL 1.0
- **libpng** — libpng licence · **FreeType** — FreeType licence (portions of this software are copyright © The FreeType Project, www.freetype.org)
- About 65 Rust libraries in the engine (**image**, **psd**, **rodio**, **serde**, **ab_glyph** and others) — MIT, Apache 2.0, Zlib, ISC, BSD
- **Ubuntu Light** (Canonical, Ubuntu Font Licence), the text of menus and subtitles when no font is chosen
- **OndaKit** (the window's base) — AGPL 3
- **Sparkle** (Sparkle Project) — MIT

The full notices are in **Help → Credits** and **Help → Licences**, in `LICENCAS-TERCEIROS.txt` inside the app and in the tools'
`LICENSES` folder. The app collects no personal data. This repository holds the installers and the page; the source code comes with each version.

## Terms of use and trademarks

Bolacha Studio is free and provided as is, without warranty of any kind; you use it at your own risk. DVD and
Blu-ray Disc are trademarks of their respective owners, named only to say which formats the app works with.
Bolacha Studio is an independent project: it is not certified, licensed or endorsed by the owners of those
trademarks or formats. Mac and macOS are trademarks of Apple Inc.
