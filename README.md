# MyLyrics

## Original project

- Original repository: https://github.com/Mediaportal-Plugin-Team/mediaportal-mylyrics
- Original author(s): mackey, yoavain
- Licence: GNU GPL v3 (see LICENSE).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

My Lyrics plugin for MediaPortal 1.39 (x86 + x64)

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly
is AnyCPU, so the same DLL runs in both clients.

## Installation

Ready-made package: `dist/MyLyrics-v2.2.2.312.mpe1` - install it from MediaPortal Configuration via
*Extensions -> File -> Install package*.

Do not use the online catalogue tile for this plugin: it still offers the old
upstream build, which is not MediaPortal 1.39 compatible.

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (use the x64 program folder for the 64-bit client, the x86
installation path for the 32-bit client).

```
msbuild source/LyricsEngine/LyricsEngine.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* builds against MediaPortal 1.39 (Release) with 0 errors
* loads in both the x86 and the x64 MediaPortal 1.39 test client
* package validated structurally and installed headless via MpeCore

Origin and licence: see `NOTICE.md`.

## Skins

The package ships only the plugin payload and no `%Skin%` files. The maintained
MediaPortal 1.39 skins carry this plugin's layouts and media.

<!-- final-verification-screenshots -->
## Screenshots

Curated fullscreen screenshots from the MediaPortal 1.39 end-to-end verification (MyLyrics, x64, 1920x1080, seeded test data):

| Skin | View | Screenshot |
| --- | --- | --- |
| Apollo | Interaction state | ![MyLyrics - Apollo - Interaction state](docs/screenshots/x64-Apollo-interact-02.png) |
| Apollo | Main window | ![MyLyrics - Apollo - Main window](docs/screenshots/x64-Apollo-main-01.png) |
| Ares | Interaction state | ![MyLyrics - Ares - Interaction state](docs/screenshots/x64-Ares-interact-02.png) |
