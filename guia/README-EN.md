# Bolacha Studio

**DVD and Blu-ray authoring on the Mac: menus, timelines, chapters, subtitles and multiple sound tracks, built as a folder, an image or a burned disc.**

For making real DVDs and Blu-ray discs, with menus that work on a living-room player. You import
the videos, build timelines with chapters, design the menus (from the library looks or from a
layered `.psd`), link the buttons and try everything with a virtual remote. Then the app writes the
disc folder (VIDEO_TS or BDMV), an `.iso` image, or burns the disc directly.

---

## Install

1. Open the `.dmg`. If macOS says it was not opened, click **OK** or **Done** (not *Move to Trash*), go to
   **System Settings → Privacy & Security**, click **Open Anyway** and type the Mac's password.
2. Drag **Bolacha Studio** into the **Applications** folder. If a version is
   already there, choose **Replace**.
3. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: allow
   it the same way, in **System Settings → Privacy & Security → Open Anyway** (even if you already
   allowed the `.dmg`). On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"
   ```

## Updates

The app looks for a new version once a day. When it finds one, it shows what changed and asks
before installing; it updates itself and opens again. To check now: **Bolacha Studio → Check for
Updates…**. Save your project before installing an update.

## What's new in 3.0 (version 2026.12.17)

The window was rebuilt: it is now a native Mac app, in English or Portuguese, in the system's
colours (light or dark and the accent colour chosen on the Mac). The engine that makes the disc is
the same as in 2.x.

- **Seven pages** in the sidebar, one per stage: Project, Timelines, Menus, Flow, Disc, Preview and
  Build. The card at the foot of the sidebar always shows the disc space and Disc Check.
- **2.x projects open in 3.0.**
- **App files in Documents:** menu templates, layered menus, auto-saves, prepared copies, the sample
  and subtitle styles live in **Documents/Bolacha Studio**. On first launch, what was in the app's
  old folder is moved there. The disc tools and the settings stay where they were.
- **Gone:** the Console, workspaces, interface size and status-bar tips.

---

## How to use

**Help → Getting Started…** shows the eight steps and ticks each one off as the project gets there:

1. **New project:** on the **Project** page, choose DVD (NTSC or PAL) or Blu-ray, or open the sample
   (**File → Open the Sample Project**).
2. **Import** the videos, music and pictures (**Import**, or drag them from the Finder onto the
   window). **Import Folder…** turns each video into a timeline, with the subtitles and sound that
   share its name.
3. **Make a timeline** for each video and **mark the chapters** on the **Timelines** page (the `M`
   key at the cursor, one chapter every so many minutes, or **List…** to paste a list of times and names).
4. **Make the menus** on the **Menus** page: pick one of the 20 cinematic looks under **Look**
   (each brings its scene, colours and lettering), use a template, or import a layered `.psd`
   (**New → Layered Menu (.psd)…**). **Make Buttons…** makes a button for each timeline, playlist or
   chapter.
5. **Link the buttons:** in the button's panel (**Goes to**), by dragging a timeline from the **Link
   by Dragging** list onto the button, or by pulling the links on the **Flow** page.
6. **Choose what plays first** when the disc goes in (usually the main menu), on the **Disc** page.
7. **Disc Check** lists broken links and other problems and takes you to each one.
8. **Preview** tries the disc with the remote. Then the **Build** page makes the folder, the image
   or burns the disc.

**View → Find a Command…** (Cmd+K) finds any command by name, and **Edit → History…** (Cmd+Y) shows
every change, to go back to any point. The shortcuts are in **Help → Keyboard Shortcuts…**. Auto-save
(in Settings) keeps a copy of the project every few minutes.

## Layered menus (.psd)

A layered `.psd` becomes a menu: each group named `[Button] Name` is a button, the `[Highlight]`
layers inside it are its highlight (the shape that lights up when the button is chosen), and the
other visible layers make the background. After editing the file, **Menu → Update from Layered
File** brings the changes in and keeps the links. **Help → Layered Menu Sample…** makes a ready
example to open in your image editor.

## Sound, subtitles and languages

- Each timeline takes several sound and subtitle tracks (`.srt`, image scripts, or `.sup` on
  Blu-ray), each with its language, written onto the disc.
- Sound with more than two channels goes on the disc in 5.1 (AC-3, 448 kb/s on DVD and 640 on
  Blu-ray) and is marked **5.1** on the timeline; the rest is stereo. On a DVD, when a track is 5.1
  in one timeline, the track with the same number is written in 5.1 in all of them.
- When the 5.1 came as six mono sounds (six files, or six tracks inside the video), use **Join Six
  Sounds into 5.1…**: the app knows the files by their names (L, R, C, LFE, Ls, Rs), you check the order
  and choose the timeline where it takes the place of the video's sound. The joined sound, lossless, is
  kept in Documents › Bolacha Studio › Joined Sound, and the project needs it. The originals don't change.
- When the video's sound came as two mono tracks (left and right), **Join Two Sounds into Stereo…** does
  the same with the two; without it, only the first would go on the disc.
- **Sound Levels**, on the **Disc** page, measures the disc's sounds and says when one is much louder or
  quieter than the others (6 dB or more), or silent. **Even Out on the
  Disc** raises or lowers each one as a whole, without distorting, only in the copy that goes on the disc:
  the files don't change, and **Original Volume** undoes it.
- **Uncompressed sound on Blu-ray:** in **Disc → Film sound**, **Uncompressed** writes the sound as PCM
  (48 kHz, 24-bit), the same as the original. It takes more room: each hour is about 1 GB in stereo and
  3 GB in 5.1. Each film carries up to three 5.1 tracks this way; any past that, and the menus, are AC-3.
- **Forced subtitles:** tick **Forced** on one of a timeline's subtitle tracks and it shows even with
  subtitles off, like the foreign lines of a dubbed film. One per timeline. When there is a full subtitle
  track too, it needs those lines as well, because a player shows one track at a time.
- A DVD holds up to 99 menus; Disc Check says so when there are more.
- **HDR** video (HDR10, HLG, phones) is converted to ordinary brightness and colours, which is what
  the disc carries. Dolby Vision with no ordinary picture inside (profile 5) can't be converted.
- **Interlaced** video (tapes, 50i/60i cameras) keeps its smooth motion on a DVD and on a 25 or 29.97
  Blu-ray when its frame rate is the disc's; otherwise it is made into whole pictures. The app looks at
  the pictures themselves, and the file's details, in Project, say what will be done.
- **24-frame film stored in 29.97 video** (tapes and older TV masters) is recognised when it is imported,
  and on a 23.976 Blu-ray the original frames are recovered.
- Older `.srt` subtitles not saved as UTF-8 (Windows, Mac or UTF-16) keep their accents.
- Buttons can switch the sound track and the subtitles, for a setup menu or a "With Commentary"
  button, say.
- **Subtitle Style** sets the font, size, colour, outline, shadow and position, the same on DVD and
  Blu-ray.

## Keeping and handing over

- **File → Gather the Project in a Folder…** makes a folder with the project and copies of everything it
  uses (videos, sounds, pictures, subtitles, fonts, extra files), to archive or take to another Mac. The
  originals stay where they are, and the folder opens from anywhere.
- **File → PDF Report…** puts the disc on paper, for the client: the format, each film's length, chapters,
  sounds and subtitles, the menus' pictures and the problems Disc Check finds. Once this project's image is
  built, it carries the image's check code too.
- **The image's check code (SHA-256)** shows on the **Build** page when the `.iso` is ready, and in a
  `.sha256` file beside it. Whoever receives the image works out the code of the file that arrived; if it
  is the same, it arrived whole. In Terminal, inside the folder: `shasum -a 256 -c NAME.iso.sha256`.

## Burning the disc

The **Build** page makes the disc folder (VIDEO_TS or BDMV), the `.iso` image or burns the disc,
with a progress bar and the time left. Every image is opened and checked once it is ready. Building
again encodes only what changed: a film or menu the same as last time is reused as it is (to encode
everything from scratch, delete the disc folder, in Movies/Bolacha Studio unless you chose another).
To burn, the same page burns this project, an image or a disc folder, shows the burner and the disc,
can do a test burn, and checks the burned disc file by file.

- **More than one burner plugged in:** choose which one under **Burner**.
- **Burn with:** macOS (the usual way, which reads the disc back at the end) or **cdrecord**, which
  talks to the burner directly. cdrecord is for burners macOS can't use, such as some in old USB
  enclosures that answer macOS incompletely. When the app spots such a burner, it picks cdrecord by
  itself.

## Disc tools

On **first launch**, the app downloads the free tools it uses to encode the video and write the
discs: ffmpeg, dvdauthor/spumux, tsMuxeR and cdrecord (about 24 MB, only once; needs the internet).
The package is checked by its fingerprint (SHA-256) before use. **Help → Disc Tools…** shows the
tools and their versions, downloads them again if needed and, under **Licences and Source Code**,
shows their licences and where each one's source code is. Each tool has its own licence (GPL,
Apache, CDDL); the source code of all of them is published beside the package on the downloads page
(`disc-tools-3-sources.zip`).

The licences of the libraries the app itself uses are in **Help → Licences** (the file
`Bolacha Studio.app/Contents/Resources/LICENCAS-TERCEIROS.txt`).

## Command line

The engine that makes the disc lives inside the app and answers from the Terminal (its answers come
as lines of JSON):

```
"/Applications/Bolacha Studio.app/Contents/Resources/engine/bolacha-engine" selftest
"/Applications/Bolacha Studio.app/Contents/Resources/engine/bolacha-engine" tools --install
```

`selftest` checks the tools and playback and makes a test DVD and Blu-ray (the same as **Help → Run
Self-Test…**). `tools --install` downloads the disc tools without opening the window.

## Requirements

- A Mac with Apple silicon and macOS 14 (Sonoma) or later.
- **On first launch**, the app downloads the disc tools (only once, about 24 MB; needs the
  internet).
- To burn discs: a DVD or Blu-ray burner connected to the Mac.
- Copy protection (CSS, AACS) is not applied; only licensed plants do that.

## Licence

Bolacha Studio © 2026 Guilherme Delamuta is free software under the GNU Affero General Public
License, version 3 (the `LICENSE` file, also in **Help → Credits**): you may use, copy, change and
share it, and whoever shares a changed version, or offers it to others over a network, must share its source
code under the same licence.
It comes with no warranty. The source code of each version is on its release page on GitHub
(`BolachaStudio-<version>-source.zip`).

## Credits

Bolacha Studio is built with free programs and libraries. **Help → Credits** shows the list inside
the app.

- **ffmpeg and ffprobe**, by the FFmpeg developers, and **x264**, by the x264 project (GPL 2.0 or later): encode the video and sound.
- **dvdauthor and spumux**, by Scott Smith and contributors (GPL 2.0 or later): put the DVD and its menus together.
- **tsMuxeR**, by its contributors (Apache 2.0): puts the Blu-ray files together.
- **cdrecord (cdrtools)**, by Joerg Schilling (CDDL 1.0): the second way to burn.
- **libpng** (libpng licence) and **FreeType** (FreeType licence; portions of this software are copyright © The FreeType Project, www.freetype.org).
- About 60 Rust libraries (**image**, **psd**, **rodio**, **serde**, **ab_glyph** and others; MIT, Apache 2.0, Zlib, BSD): the engine that makes the disc.
- The **Ubuntu Light** font (Canonical, Ubuntu Font Licence): the text of menus and subtitles when no font is chosen.
- **OndaKit**, the window's base (AGPL 3), and **Sparkle**, by the Sparkle Project (MIT): automatic updates.

The full notices of each piece are in the `LICENCAS-TERCEIROS.txt` file inside the app and in the
disc tools' `LICENSES` folder.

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
