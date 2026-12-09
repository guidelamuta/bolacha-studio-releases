# Bolacha Studio

**DVD and Blu-ray authoring on the Mac: menus, timelines, chapters, subtitles and multiple sound tracks, built as a folder, an image or a burned disc.**

For making real DVDs and Blu-ray discs, with menus that work on a living-room player. You import
the videos, build timelines with chapters, design the menus (from the library looks or from a
layered `.psd`), link the buttons and try everything with a virtual remote. Then the app writes the
disc folder (VIDEO_TS or BDMV), an `.iso` image, or burns the disc directly.

---

## Install

1. Open the `.dmg` and drag **Bolacha Studio** into the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"
   ```

## Updates

The app looks for a new version once a day. When it finds one, it shows what changed and asks
whether to install it; it updates itself and opens again. To check right away: menu
**Help → Check for Updates…**. Save your project before installing an update.

---

## How to use

**Help → Getting Started** shows the eight steps and ticks each one off as your project gets there:

1. **New project:** choose DVD (NTSC or PAL) or Blu-ray.
2. **Import** the videos, music and pictures (drag them from the Finder onto the window).
   **Import Folder** turns each video into a timeline, with the subtitles and sound files that share
   its name.
3. **Make a timeline** for each video and **add chapters** (the `*` key at the playhead, or
   **Add Chapters Every…**).
4. **Make the menus:** pick a look in the **Library**, or import a layered `.psd`
   (**Menu → Import Layered Menu**). **Make Buttons** makes a button for every timeline or chapter.
5. **Link the buttons:** in **Properties → Goes to**, by dragging a timeline onto a button, or by
   pulling links in the **Flowchart**.
6. **Choose First Play**, what starts when the disc goes in (usually the main menu).
7. **Disc Check** lists broken links and other problems and takes you to each one.
8. **Preview** tries the disc with the virtual remote. Then **Build** writes the folder, the image
   or burns the disc.

**Find a Command** (Cmd+K) finds any command by name. **Help → Keyboard Shortcuts** lists the
shortcuts.

## Layered menus (.psd)

A layered `.psd` becomes a menu: each group named `[Button] Name` is a button, the `[Highlight]`
layers inside it are its highlight (the shape that lights up when the button is chosen), and
every other visible layer is the background. After editing the file, **Update from Layered
File** brings the changes in and keeps the links. **Help → Layered Menu Sample** makes a ready
sample to open in your image editor.

## Sound, subtitles and languages

- Each timeline takes several sound and subtitle tracks (`.srt`, picture scripts, or `.sup` on
  Blu-ray), each with its language, written onto the disc.
- Buttons can switch the sound track and subtitles, for example on a set-up menu or a
  "With commentary" button.
- **Subtitle Style** sets the font, size, colour, outline, shadow and position, the same on DVD and
  Blu-ray.

## Burning the disc

**Build** writes the disc folder (VIDEO_TS or BDMV) or the `.iso` image, with a progress bar and
the time left. Each image is opened and checked once it is made. Building again encodes only what
changed: a film or menu that is the same as last time is used as it is (to encode everything from
scratch, delete the disc's folder in Movies/Bolacha Studio). The **Burn Disc** window (File
menu) burns this project, an image or a disc folder, shows the drive and the disc, can do a test
burn, and checks the burned disc file by file.

- **More than one burner plugged in:** choose which one under **Burner**.
- **Burn with:** burns through macOS (the usual way, which reads the disc back at the end) or through
  **cdrecord**, which talks to the drive directly. cdrecord is for burners macOS can't use, such as
  some in old USB enclosures that give macOS incomplete answers. When the app spots one of those, it
  picks cdrecord by itself.

## Disc tools

On **first launch**, the app downloads the free tools it uses to encode video and write discs:
ffmpeg, dvdauthor/spumux, tsMuxeR and cdrecord (about 24 MB, only once; needs internet). The package is
checked by its fingerprint (SHA-256) before use. **Help → Disc Tools** shows the tools and their
versions, downloads them again if needed, and opens their licences and source information. Each
tool keeps its own licence (GPL, Apache, CDDL); the source code of all of them is published beside
the package, on the downloads page (`disc-tools-3-sources.zip`).

The licences of the libraries built into the app are in
`Bolacha Studio.app/Contents/Resources/Licenses.txt`.

## Command line

```
"/Applications/Bolacha Studio.app/Contents/MacOS/Bolacha Studio" --self-test
"/Applications/Bolacha Studio.app/Contents/MacOS/Bolacha Studio" --install-tools
"/Applications/Bolacha Studio.app/Contents/MacOS/Bolacha Studio" --check-disc "<disc folder>" "<image.iso>"
```

`--self-test` checks the tools and playback and builds a test DVD and Blu-ray (the same as
**Help → Run Self-Test**). `--install-tools` downloads the disc tools without opening the window.

## Requirements

- Mac with Apple silicon and macOS 14 (Sonoma) or later.
- **On first launch**, the app downloads the disc tools (only once, about 24 MB; needs internet).
- To burn discs: a DVD or Blu-ray burner connected to the Mac.
- Copy protection (CSS, AACS) is not applied; only licensed replication plants can apply it.

## Licence

Bolacha Studio © 2026 Guilherme Delamuta is free software under the GNU Affero General Public
License, version 3 (the `LICENSE` file, also in **Help → About and Credits**): you may use, copy, change and
share it, and whoever shares a changed version, or offers it to others over a network, must share its source
code under the same licence.
It comes with no warranty. The source code of each version is on its release page on GitHub
(`BolachaStudio-<version>-source.zip`).

## Credits

Bolacha Studio is made with free programs and libraries. **Help → About and Credits** shows the
list inside the app.

- **ffmpeg and ffprobe**, by the FFmpeg developers, and **x264**, by the x264 project (GPL 2.0 or later): encode the picture and sound.
- **dvdauthor and spumux**, by Scott Smith and contributors (GPL 2.0 or later): put the DVD and its menus together.
- **tsMuxeR**, by its contributors (Apache 2.0): writes the Blu-ray files.
- **cdrecord (cdrtools)**, by Joerg Schilling (CDDL 1.0): the second way to burn.
- **libpng** (libpng licence) and **FreeType** (FreeType licence; portions of this software are copyright © The FreeType Project, www.freetype.org).
- **egui and eframe**, by Emil Ernerfeldt and contributors, and about 150 other Rust libraries (MIT, Apache 2.0, Zlib, ISC, BSD): the interface and the rest of the app.
- Interface fonts: **Ubuntu Light** (Canonical, Ubuntu Font Licence), **Hack** (MIT), **Noto Emoji** (OFL) and **emoji-icon-font** (MIT).
- **Sparkle**, by the Sparkle Project (MIT): automatic updates.

The full notices of each piece are in `Licenses.txt` inside the app and in the disc tools'
`LICENSES` folder.

## Support

Bolacha Studio is free and stays free. If it helps your work, you can contribute a donation of any
size, from **Help → Support Bolacha Studio** or at <https://buymeacoffee.com/guidelamuta>. A
donation is a gift: it buys no licence, feature or support.

## Terms of use and trademarks

Bolacha Studio is free and provided as is, without warranty of any kind; you use it at your own
risk. Always check a finished disc before delivering or duplicating it. The rights to the films,
music and pictures put on a disc are the responsibility of whoever makes it.

DVD and Blu-ray Disc are trademarks of their respective owners, named here only to say which
formats the app works with. Bolacha Studio is an independent project: it is not certified,
licensed or endorsed by the owners of those trademarks or formats. Mac and macOS are trademarks of
Apple Inc.
