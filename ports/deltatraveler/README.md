# DELTATRAVELER — PS Vita

An unofficial experimental PS Vita port of DELTATRAVELER Classic 3.0.13, based on the [Radical](https://github.com/xob0t/radical) engine reimplementation with original managed game logic compiled ahead of time.

## Current preview

2026-12-24 Section 3 checkpoint. See [changelog](CHANGELOG.md) and [build manifest](manifest.json). **Downloads:**

- [VPK](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/Deltatraveler-PSVita.vpk)
- [Source checkpoint ZIP](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/Deltatraveler-PSVita-Source.zip)

Both assets are hosted on the rolling release and their SHA-256 digests match the verified preview build.

### Native data patcher 1.1 (recommended)

- [Windows x64 patcher](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/Deltatraveler-PSVita-Patcher-Windows.zip) (standalone EXE)
- [Linux x64 patcher](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/Deltatraveler-PSVita-Patcher-Linux.zip) (standalone executable)
- [Patcher source](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/Deltatraveler-PSVita-Patcher-Source.zip)

Extract and run the native desktop patcher, choose the original Windows Classic 3.0.13 ZIP or extracted folder, select the output ZIP and click **Prepare game data**. It validates 276 game files, generates the two matching Unity schemas locally from pinned metadata and creates the Vita filesystem layout. No browser, WebView, Python or command-line setup required. Linux uses your desktop GTK 3 runtime; Windows uses Win32 controls. All 278 produced files matched the reference in Linux native GUI tests for both input modes; Windows executable cross-built but not runtime-tested on Windows.

The reusable [OtterUI native toolkit](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/OtterUI-Source.zip) is available separately with a checksum example.

### Installation

- A homebrew-enabled Vita or PS TV and the port VPK.
- Separately obtained matching original DELTATRAVELER Classic 3.0.13 Windows game data, staged using the GUI patcher above (or Radical build tools). Original game downloads: [Team Cinnabun](https://interdream.teamcinnabun.com/other/).
- The Vita shader compiler dependency `libshacccg.suprx`, installed separately from your own system if needed; it is not included.
- Install the VPK and retain the staged `radical-data/deltatraveler/Data` tree at `ux0:/radical-data/deltatraveler/Data` or `ux0:/data/radical-data/deltatraveler/Data`. Raw PC game files alone are not the complete staged data; use the patcher and keep the accompanying typetrees folder. Existing preview installations can update the VPK without replacing their data or saves.

The original game, soundtrack, game data, firmware and shader compiler are not distributed here.

### Known limitations

This is a work-in-progress port; full story completion, all route outcomes and sustained physical Vita performance have not been verified. Report the exact build, hardware or emulator, reproduction steps and logs when filing an issue.

### Credits

DELTATRAVELER and original assets: Team Cinnabun and the original game's contributors. Radical: [xob0t and contributors](https://github.com/xob0t/radical), MIT. Vita port adaptations: OtterPorts. This project is unofficial and not affiliated with the game creators. Third-party components retain their applicable licenses.
