# OWAE Master — Public Beta

OWAE Master is a native macOS audio mastering app. This repository contains download links and release packages only; it does not contain the application or plug-in source code.

## Download v1.4.0

**macOS 14 or later.** The standalone app requires Apple Silicon; the VST3 supports Apple Silicon and Intel.

- [OWAE Master for macOS](https://github.com/jrucho/owae-master-downloads/releases/download/v1.4.0/OWAE-Master.zip) — standalone app with automatic mastering, song tabs, presets, batch WAV export, and recording cuts.
- [OWAE Master VST3](https://github.com/jrucho/owae-master-downloads/releases/download/v1.4.0/OWAE-Master-VST3.zip) — real-time plug-in by **Owaega**, now packaged with a macOS beta installer.
- [SHA-256 checksums](https://github.com/jrucho/owae-master-downloads/releases/download/v1.4.0/SHA256SUMS.txt) · [Release notes](https://github.com/jrucho/owae-master-downloads/releases/tag/v1.4.0)

The standalone app can save and reopen full mastering projects, import local M3U/M3U8 playlists in order, and remove saved versions or recent mixes without touching your audio. In **Split Recording**, pinch or use **− / +** to zoom into the source waveform for frame-accurate cuts.

## Install

**Standalone:** Unzip the download and open `OWAE Master.app`. Drag it to Applications if you want to keep it there.

**VST3:** Quit your DAW, unzip the download, and open `OWAE-Master-VST3-Beta.pkg`. It installs to `/Library/Audio/Plug-Ins/VST3`. If you previously put a copy in `~/Library/Audio/Plug-Ins/VST3`, move the old copy out before rescanning. In Ableton Live, enable **Use VST3 Plug-In System Folders** under **Settings → Plug-Ins** and click **Rescan**. Look for **OWAE Master** under **Owaega** and unfold the device to see its controls. There’s no separate plug-in window. This download is not an Audio Unit for Logic Pro or GarageBand.

**Gatekeeper:** The VST3 beta installer is unsigned and not notarized. The standalone app is ad hoc signed and not notarized. macOS may block these downloads; see [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445#openanyway).
