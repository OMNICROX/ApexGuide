# Apex Guide

In-game guidebook mod for [Apex Ascension](https://www.curseforge.com/minecraft/modpacks/apex-ascension)
(Minecraft 1.20.1, Forge). Other mods and resource packs add the pages;
[GregTech Apex Additions](https://github.com/OMNICROX/GregTech-Apex-Additions) ships a guide for its machines.

- Engine: fork of [GuideME](https://github.com/AppliedEnergistics/GuideME) 20.1 (LGPL-3.0), relocated to
  `com.omnicrox.apexguide`, so it runs next to GuideME.
- UI: ported from [GuideNH](https://github.com/GTNewHorizons/GuideNH) (LGPL-3.0) by HFstudio.
- Bundled (shaded, relocated): Apache Lucene (Apache-2.0), SnakeYAML (Apache-2.0), directory-watcher (Apache-2.0).

## Requirements
- Minecraft 1.20.1, Forge 47+

## Building
```
./gradlew build
```
Needs JDK 17. The jar ends up in `build/libs`.

`./gradlew runClient` starts a client with a small test mod. With GregTech Apex Additions checked out next to this
folder (`../GregTech-Apex-Additions`), its guide pages are copied into the test mod so the UI can be checked on real
pages.

## Versions
`main.update.bugfix`: 1.0.0 is a main release, 1.1.0 an update with new features, 1.1.1 bug fixes only. Versions
below 1.0.0 are betas. Every version is a [release](../../releases) with its jar and its changes; all changes are
also in [CHANGELOG.md](CHANGELOG.md).

## License
LGPL-3.0, see [LICENSE.md](LICENSE.md); GuideNH's licence text is in `LICENSE-GuideNH.txt`, notices of the bundled
libraries in `src/main/resources/NOTICE`.

## The Apex mods

| Mod | Job |
| --- | --- |
| [Apex Lib](https://github.com/OMNICROX/ApexLib) | Shared code for the mods below. Does nothing on its own. |
| [GregTech Apex Additions](https://github.com/OMNICROX/GregTech-Apex-Additions) | GregTech content: machines, materials, GTNH-style multiblocks, the Ascension Gate. |
| [Apex Core](https://github.com/OMNICROX/ApexCore) | The pack's own recipe changes and integrations, moved out of KubeJS. |
| [Apex Guide](https://github.com/OMNICROX/ApexGuide) | The in-game guidebook. |
| [GTNH ArchitectureCraft Shapes](https://github.com/OMNICROX/GTNH-Architecture-Shapes) | Sawbench shapes for building. |
