# Discwright

DVD and Blu-ray authoring for Apple Silicon Macs: menus, timelines, chapters, subtitles and sound
tracks, built into a disc folder or image and burned to a disc.

- **Download:** the `.dmg` in [Releases](https://github.com/guidelamuta/discwright-releases/releases) — open it and drag Discwright into **Applications**.
- **Requirements:** a Mac with Apple silicon, macOS 11 or later.
- **First launch:** right-click Discwright → Open (it isn't from the App Store). It then downloads the free disc tools it uses (about 24 MB, once).
- **Updates:** automatic, once a day, or Help → Check for Updates. Every update is signed (EdDSA) and the app only installs what carries the matching signature. `appcast.xml` here is the feed it checks.

## Disc tools and their source code

Discwright runs free programs to encode video and write discs: ffmpeg/ffprobe (with x264),
dvdauthor/spumux and tsMuxeR. They are downloaded by the app from the
[`tools` release](https://github.com/guidelamuta/discwright-releases/releases/tag/tools), which
also holds `disc-tools-1-sources.zip`: the complete source of the GPL programs, the tsMuxeR
change and the build scripts. Each program keeps its own licence (GPL 2.0 or later, Apache 2.0);
the licence texts are in the tools package (`LICENSES/`) and the app's Help → Disc Tools →
Licences and Sources.

This repository has no source code of the app itself.
