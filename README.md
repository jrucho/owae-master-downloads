# OWAE Master — Public Beta

OWAE Master is a standalone audio mastering app for macOS and Windows. This repository contains download links and release packages only; it does not contain the app or plug-in source code.

## Download v1.4.0

- [OWAE Master for Windows x64](https://github.com/jrucho/owae-master-downloads/releases/download/v1.4.0/OWAE-Master-Windows-x64.zip) — portable standalone app for Windows 10 (22H2) or Windows 11 on x64. Not a plug-in.
- [OWAE Master for macOS](https://github.com/jrucho/owae-master-downloads/releases/download/v1.4.0/OWAE-Master.zip) — standalone app for Apple Silicon, macOS 14 or later.
- [OWAE Master VST3 for macOS](https://github.com/jrucho/owae-master-downloads/releases/download/v1.4.0/OWAE-Master-VST3.zip) — the `OWAE Master.vst3` bundle by **Owaega** for Apple Silicon and Intel, macOS 14 or later.
- [SHA-256 checksums](https://github.com/jrucho/owae-master-downloads/releases/download/v1.4.0/SHA256SUMS.txt) · [Release notes](https://github.com/jrucho/owae-master-downloads/releases/tag/v1.4.0)

The standalone app masters automatically and offers A/B previews, editable song tabs, presets, saved projects, local M3U/M3U8 import, and batch WAV export. In **Split Recording**, use **− / +** to zoom into the source waveform for frame-accurate cuts. Your original audio isn't changed.

## Install

**Windows:** The workspace and Split Recording now follow the Mac layout while keeping Windows file dialogs and shortcuts. Extract the whole ZIP, keep the `Engine` folder beside `OWAE Master.exe`, and open the EXE. No installer or separate .NET or Swift installation is needed. Windows import supports WAV, FLAC, and MP3. The beta is unsigned, so Windows may show a SmartScreen warning.

**macOS standalone:** Unzip the download and open `OWAE Master.app`. Drag it to Applications if you want to keep it there.

**VST3:** Quit your DAW, unzip the download, and copy the whole `OWAE Master.vst3` bundle into `~/Library/Audio/Plug-Ins/VST3`. If a copy is already in `/Library/Audio/Plug-Ins/VST3`, keep only one. In Ableton Live, enable **Use VST3 Plug-In System Folders** under **Settings → Plug-Ins** and click **Rescan**. Look for **OWAE Master** under **Owaega** and unfold the device to see its controls. There’s no separate plug-in window. This download is not an Audio Unit for Logic Pro or GarageBand.

**Gatekeeper:** The macOS beta downloads are ad hoc signed and not notarized. macOS may block them; see [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445#openanyway).
