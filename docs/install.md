[Pocket Terrain II](../README.md) / Install

# Install Pocket Terrain II 2.7.0

[Version 2.7.0](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.7.0) is available for Brick Pro, Linux and Windows. For AYN Thor, use the [earlier Android beta](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.5.0) only for a fresh installation. The playable files are under **Assets** on each release.

## Windows x64 · beta

1. Download the [Windows x64 beta ZIP](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.7.0/Pocket-Terrain-II-v2.7.0-Windows-x64-beta.zip) and extract the entire archive.
2. Connect your controller before starting the app, or use the [keyboard controls](controls.md).
3. Open `Windows/PocketTerrainII.exe`. Keep `SDL2.dll` beside it. If Windows reports a missing DLL, extract the full ZIP again.

## Linux x64

Install the SDL 2 runtime (`libSDL2-2.0.so.0`) from your distribution. The build requires glibc 2.38 or newer. Extract the [Linux x64 ZIP](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.7.0/Pocket-Terrain-II-v2.7.0-Linux-x64.zip), connect your controller and open a terminal in the extracted `Linux` folder.

```sh
chmod +x PocketTerrainII
./PocketTerrainII
```

Both desktop builds use the **Ultra Mix++** title screen. Open **Help → Settings** with **Start**, then **Y** (`Enter`, then `Y`) to adjust resolution and reflections for this session.

## TrimUI Brick Pro with NextUI

1. Close the app. If you are updating, back up your current `Pocket Terrain II.pak` outside `Tools`.
2. Extract the [Brick Pro manual install ZIP](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.7.0/Pocket-Terrain-II-v2.7.0-Brick-Pro-NextUI.zip). Merge its `Tools` folder into the SD card root. Replace only the matching Pak. The file to check is `Tools/tg5040/Pocket Terrain II.pak/launch.sh`.
3. Leave `.userdata` intact. If you use a local sprite catalog, keep it at `.userdata/tg5040/terrain-pocket/props2d.tpa`. The 36 built-in sprites work without it.
4. Open **Tools → Pocket Terrain II**. To roll back, close the app and restore the backed-up Pak. [2.6.2](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.6.2) is the previous release. The [2.49 Brick release](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.49) is also available.

The separate `Pocket.Terrain.II.pak.zip` asset is for the NextUI Pak Store. Use the manual ZIP for the steps above.

## AYN Thor ARM64 · 2.5.0 beta 8

**Fresh installations only.** Beta 8 has a different signing certificate from beta 7. If an earlier beta is installed, keep it and its data. This APK cannot update beta 7 in place.

On a Thor without a prior installation, open the [2.5.0 beta 8 APK](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.5.0/Pocket-Terrain-II-v2.5.0-Thor-beta8-arm64.apk) in Android's file manager and follow the installer prompts. The shaded scene belongs on the upper screen and the controls and wireframe on the lower screen when Android makes that display available.

Thor beta 8 keeps scenes and animation in memory only. There is no signed 2.7.0 Android update.

## Save and export in 2.7

Press **Start → R1** to open Scenes. Save in a new slot and keep backups before updating. Features introduced in 2.7.0 may require a newer scene format. See [save and export](scenes.md).

## Verification and credits

2.7.0 passed native Linux checks and ARM64 emulation with raw and mapped virtual controllers. Native Windows and physical Brick Pro checks are pending. Thor remains an earlier beta.

Compare the hash for your exact filename with the [2.7.0 checksums](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.7.0/Pocket-Terrain-II-v2.7.0-SHA256SUMS.txt) or the [2.5.0 checksums for Thor](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.5.0/SHA256SUMS.txt). Use `Get-FileHash` in PowerShell or `sha256sum` on Linux. See the [2.7.0 notices](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.7.0/Pocket-Terrain-II-v2.7.0-Notices.txt) and [2.5.0 notices](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.5.0/Pocket-Terrain-II-v2.5.0-Notices.txt) for credits.

[Make your first scene →](first-scene.md)
