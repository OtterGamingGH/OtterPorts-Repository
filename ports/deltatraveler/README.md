# DELTATRAVELER — PS Vita

An unofficial PS Vita port of DELTATRAVELER Classic 3.0.13, based on the [Radical](https://github.com/xob0t/radical) engine reimplementation with original managed game logic compiled ahead of time.

## v0.8 (beta)

Physical Vita playtesting reached the final boss of Section 3 on the Obliteration route. Full completion and the Pacifist route still need verification. See the [dedicated GitHub release](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/tag/deltatraveler%2Fv0.8), [changelog](CHANGELOG.md) and [build manifest](manifest.json). **Downloads:**

- [VPK](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv0.8/Deltatraveler-PSVita-v0.8.vpk)
- [Source checkpoint ZIP](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv0.8/Deltatraveler-PSVita-v0.8-Source.zip)

Both assets are hosted on the dedicated versioned release; SHA-256 digests match the v0.8 build. The earlier rolling release remains available for legacy download links. The native patchers and their source are included in this dedicated release.

### Native data patcher 1.1 (recommended)

- [Windows x64 patcher](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv0.8/Deltatraveler-PSVita-Patcher-Windows.zip) (standalone EXE)
- [Linux x64 patcher](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv0.8/Deltatraveler-PSVita-Patcher-Linux.zip) (standalone executable)
- [Patcher source](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv0.8/Deltatraveler-PSVita-Patcher-Source.zip)

Extract and run the native desktop patcher, choose the original Windows Classic 3.0.13 ZIP or extracted folder, select the output ZIP and click **Prepare game data**. It validates 276 game files, generates the two matching Unity schemas locally from pinned metadata and creates the Vita filesystem layout. No browser, WebView, Python or command-line setup required. Linux uses your desktop GTK 3 runtime; Windows uses Win32 controls. All 278 produced files matched the reference in Linux native GUI tests for both input modes; Windows executable cross-built but not runtime-tested on Windows.

The reusable [OtterUI native toolkit](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv0.8/OtterUI-Source.zip) is available separately with a checksum example.

### Installation

- A homebrew-enabled Vita or PS TV and the port VPK.
- Separately obtained matching original DELTATRAVELER Classic 3.0.13 Windows game data, staged using the GUI patcher above (or Radical build tools). Original game downloads: [Team Cinnabun](https://interdream.teamcinnabun.com/other/).
- The Vita shader compiler dependency `libshacccg.suprx`, installed separately from your own system if needed; it is not included.
- Install the VPK and retain the staged `radical-data/deltatraveler/Data` tree at `ux0:/radical-data/deltatraveler/Data` or `ux0:/data/radical-data/deltatraveler/Data`. Raw PC game files alone are not the complete staged data; use the patcher and keep the accompanying typetrees folder. Existing preview installations can update the VPK without replacing their data or saves.

The original game, soundtrack, game data, firmware and shader compiler are not distributed here.

### Known limitations

This is a beta port. Full story completion, the Pacifist route and sustained physical Vita performance benchmarks remain unverified. Report the exact build, hardware or emulator, reproduction steps and logs when filing an issue.

### Credits

DELTATRAVELER and original assets: Team Cinnabun and the original game's contributors. Radical: [xob0t and contributors](https://github.com/xob0t/radical), MIT. Vita port adaptations: OtterPorts. This project is unofficial and not affiliated with the game creators. Third-party components retain their applicable licenses.
