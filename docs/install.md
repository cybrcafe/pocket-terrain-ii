[Pocket Terrain II](../README.md) / Install

# Install Pocket Terrain II 2.5.0

Choose the named download for your device in [Releases](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.5.0). The repository contains guides and store metadata. The playable files are in the release assets.

## Windows x64

1. Download the **Windows-x64** ZIP and extract the entire archive.
2. Connect your controller before starting the app, or use the [keyboard controls](controls.md).
3. Open `Windows/PocketTerrainII.exe`. Keep `SDL2.dll` beside it. If Windows reports a missing DLL, extract the full ZIP again.

## Linux x64

Install the SDL 2 runtime (`libSDL2-2.0.so.0`) from your distribution. The build requires glibc 2.38 or newer. Extract the **Linux-x64** ZIP, connect your controller and open a terminal in the extracted `Linux` folder.

```sh
chmod +x PocketTerrainII
./PocketTerrainII
```

Both desktop builds use the **Ultra Mix++** title screen. Open **Help → Settings** with **Start**, then **Y** (`Enter`, then `Y`) to adjust resolution and reflections for this session.

## TrimUI Brick Pro with NextUI · beta

1. Close the app. If you are updating, back up your current `Pocket Terrain II.pak` outside `Tools`.
2. Extract the **Brick-Pro-NextUI-beta** ZIP. Merge its `Tools` folder into the SD card root. Replace only the matching Pak. The file to check is `Tools/tg5040/Pocket Terrain II.pak/launch.sh`.
3. Leave `.userdata` intact. If you use a local sprite catalog, keep it at `.userdata/tg5040/terrain-pocket/props2d.tpa`. The 36 built-in sprites work without it.
4. Open **Tools → Pocket Terrain II**. To roll back, close the app and restore the backed-up Pak. The [2.49 Brick release](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.49) is also available.

The separate `Pocket.Terrain.II.pak.zip` asset is for the NextUI Pak Store. Use the manual ZIP for the steps above.

## AYN Thor ARM64 · Android beta 8

**Fresh installations only.** Beta 8 has a different signing certificate from beta 7. If an earlier beta is installed, keep it and its data. This APK cannot update beta 7 in place.

On a Thor without a prior installation, open the **Thor-beta8-arm64** APK in Android's file manager and follow the installer prompts. The shaded scene belongs on the upper screen and the controls and wireframe on the lower screen when Android makes that display available.

## Verification and credits

Windows and Linux passed native launch checks with virtual controller and keyboard input. The Brick launcher ran under ARM64 emulation. The Thor checks covered APK signing and the dual-display renderer on a development computer. Physical handheld tests and Android runtime tests are pending.

Compare the hash for your exact filename with [SHA256SUMS.txt](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.5.0/SHA256SUMS.txt). On Windows use `Get-FileHash` in PowerShell. On Linux use `sha256sum`. See the [third-party notices](https://github.com/cybrcafe/pocket-terrain-ii/releases/download/v2.5.0/Pocket-Terrain-II-v2.5.0-Notices.txt) for credits.

[Make your first scene →](first-scene.md)
