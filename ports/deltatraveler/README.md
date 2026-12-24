# DELTATRAVELER — PS Vita

An unofficial PS Vita / PS TV port of DELTATRAVELER Classic 3.0.13, based on the [Radical](https://github.com/xob0t/radical) engine reimplementation with original managed game logic compiled ahead of time.

## v1.0

The [dedicated GitHub release](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/tag/deltatraveler%2Fv1.0) includes the VPK, reproducible port source, updated native patchers, and the 21-trophy guide. See [changelog](CHANGELOG.md) and [build manifest](manifest.json).

- [VPK](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv1.0/Deltatraveler-PSVita-v1.0.vpk)
- [Port source](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv1.0/Deltatraveler-PSVita-v1.0-Source.zip)
- [Trophy guide](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv1.0/Deltatraveler-PSVita-v1.0-Trophy-Guide.md)
- [Windows x64 patcher](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv1.0/Deltatraveler-PSVita-v1.0-Patcher-Windows.zip) (native Win32 EXE)
- [Linux x64 patcher](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv1.0/Deltatraveler-PSVita-v1.0-Patcher-Linux.zip) (native GTK 3 executable)
- [Patcher source](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv1.0/Deltatraveler-PSVita-v1.0-Patcher-Source.zip)

### Installation

1. Install the VPK on a homebrew-enabled Vita or PS TV.
2. Extract and run the matching native patcher. Select your separately obtained original **Windows Classic 3.0.13** ZIP or extracted game folder, choose the output ZIP and click Prepare game data. The default lossless compact mode generates the exact textures locally and reduces installed files from approximately 474 MiB to 211 MiB. No original game data or audio is bundled in the patcher. An original full-sized data fallback is also available.
3. Extract the complete output so radical-data/deltatraveler/Data and its typetrees folder stay together at ux0:/radical-data/deltatraveler/ (or ux0:/data/radical-data/deltatraveler/). Do not combine compact resource files with another pack. Existing full-sized prepared data and saves remain compatible.
4. Install required homebrew system dependencies separately, including your own libshacccg.suprx if required; local native trophies require a compatible local trophy plugin. The release includes neither component.

Original game downloads: [Team Cinnabun](https://interdream.teamcinnabun.com/other/). Original game, soundtrack, game data and proprietary dependencies are not distributed here.

### Testing

Physical Vita owner playtesting completed the Obliteration route on an earlier preview. Linux and Vita3K regression routes verify deterministic game state, original title artwork and menu behavior, packed textures, and native save publication. Full Pacifist completion and sustained 60 Hz on physical hardware still need independent validation. Motion mode targets 60 Hz presentation while preserving the original 30 Hz game logic. Linux native GUI and CLI patcher behavior verified; Windows EXE is cross-built but not runtime-tested on Windows.

The reusable, game-independent [OtterUI native toolkit](https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/deltatraveler%2Fv0.8/OtterUI-Source.zip) remains separately available.

### Credits

DELTATRAVELER and original assets: Team Cinnabun and original contributors. Radical: [xob0t and contributors](https://github.com/xob0t/radical), MIT. Trophy icon/reference: DeltaruneVita contributors. Vita port adaptations: OtterPorts. Unofficial fan port; third-party components retain their applicable licenses.
