# DELTATRAVELER — PS Vita

An unofficial experimental PS Vita port of DELTATRAVELER Classic 3.0.13, based on the [Radical](https://github.com/xob0t/radical) engine reimplementation with original managed game logic compiled ahead of time.

## Current preview

2026-12-24 Section 3 checkpoint. See [changelog](CHANGELOG.md) and [build manifest](manifest.json). **Downloads:**

- [VPK](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/Deltatraveler-Vita-Preview.vpk)
- [Source checkpoint ZIP](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/Deltatraveler-Radical-WIP-Source.zip)

Both assets are hosted on the rolling release and their SHA-256 digests match the verified preview build.

### Installation

- A homebrew-enabled Vita or PS TV and the port VPK.
- Separately obtained matching original DELTATRAVELER Classic 3.0.13 game data, staged with the port's Radical build tools and matching generated typetree schemas. Original game downloads: [Team Cinnabun](https://interdream.teamcinnabun.com/other/).
- The Vita shader compiler dependency `libshacccg.suprx`, installed separately from your own system if needed; it is not included.
- Install the VPK and retain the staged `radical-data/deltatraveler/Data` tree at `ux0:/radical-data/deltatraveler/Data` or `ux0:/data/radical-data/deltatraveler/Data`. Raw PC game files alone are not the complete staged data; follow the source archive's build notes and keep the accompanying typetrees folder. Existing preview installations can update the VPK without replacing their data or saves.

The original game, soundtrack, game data, firmware and shader compiler are not distributed here.

### Known limitations

This is a work-in-progress port; full story completion, all route outcomes and sustained physical Vita performance have not been verified. Report the exact build, hardware or emulator, reproduction steps and logs when filing an issue.

### Credits

DELTATRAVELER and original assets: Team Cinnabun and the original game's contributors. Radical: [xob0t and contributors](https://github.com/xob0t/radical), MIT. Vita port adaptations: OtterPorts. This project is unofficial and not affiliated with the game creators. Third-party components retain their applicable licenses.
