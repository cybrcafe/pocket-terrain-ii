[Pocket Terrain II](../README.md) / Scenes

# Pocket Terrain II 2.6.0

This guide covers 2.6 on Brick Pro, Windows and Linux. The separate 2.5 Thor beta still uses session-only scenes.

## Keep a scene

From the editor, press **Start**, then **R1** for **Scenes**. On a keyboard use **Enter**, then **R**. Use L1 and R1 (L and R) to change tabs. B goes back.

1. On **Save**, use Left or Right to choose one of 32 numbered slots. Up and Down jump four slots. On desktop use Z/C and W/S.
2. Press A to name it. Keep the suggested name, or use the D-pad to highlight a character and A to add it. X erases one character, Y clears the name, and SP adds a space. Titles can be up to 20 characters.
3. Press Start (Enter) to write the file. An occupied slot asks for another A before replacing it. Wait for **Saved**. A second copy of the old version is available in Open.
4. On **Open**, check the thumbnail, world, foundation, object count and key count. Press A, then A to confirm. X swaps between the current and previous file. A damaged scene or a missing local sprite leaves the editor intact.

A scene holds one world, its land, plane, lighting and sky recipes, seeds and borrowed pools, layer locks, object identities, positions, rotations, sizes, Free or Grounded placement, finishes, camera framing and Free Camera position. All committed camera and object keys, curves and the playhead travel with the scene. Finish a live preview or commit a key before saving. Reopening starts paused with a fresh undo list for the loaded world. Other worlds, undo history, display settings, transient auditions, ambient animation time and the local sprite art itself stay outside the file.

## Manage the gallery

**Start → R1 → Y** opens the gallery. Desktop uses **Enter → R → Y**. Move with the D-pad (W/S and Z/C). L1/R1 (L/R) page through eight thumbnails at a time. X stars a scene. Y cycles All Slots, Favorites and Deleted.

Press A on a scene to open, rename, duplicate or delete. Rename edits the stored title. Duplicate uses a vacant slot, keeps the saved animation and starts unstarred. Deleting a manual save moves it into Deleted. There is one deleted copy per slot, separate from Previous and automatic recovery. Check the warning before deleting again. Choose a deleted scene and press A to restore to an available slot.

## Manage objects

In **Edit**, press **B** for the Outliner. Up/Down browses all 12 possible entries. **A** selects a row and closes. **B** returns without changing selection. The keys column counts authored keys. X hides or shows an object. Hidden objects keep their place and count toward the limit. Y locks or unlocks direct edits and key changes. A locked object can still play and follow the terrain if grounded.

L1 renames the row. Type a name with the scene keyboard and press Start to keep it. Clear and keep to return to the model name. R1 copies the object nearby with its finish, shape, pose and placement mode. Each copy gets an independent empty animation track. If there is no room, no copy is made. These changes support History.

## Save favorite picks

In Worlds, the Model or 2D Props browser, and the Material Library or Lab, press **Select** (Tab) to open Saved. X stars or unstars the item shown at the top. Left/Right toggles Favorites and Recent. Up/Down chooses a row. A previews it back in the picker. Confirm there normally to use it. Y removes the highlighted reference from that list. B returns. Switchable World picks point to an aesthetic. A borrowed model still needs its donor pool available. Local sprites still need their matching catalog.

Each library holds 32 favorites and 12 recent picks. The personal lists live in Library.ptlist in your data folder. They do not use a scene slot. Lab favorites keep the adjusted recipe. Starring a saved scene in Gallery is separate.

## Bookmark a camera

Press **Start → L1** (Enter → L) and choose one of six slots per scene. X stores the current view. A stores into an empty slot or recalls a saved one. Y clears. Confirm before replacing or clearing a view. Orbit marks retain their target, including the position of a focused object. Free marks restore your flight position, direction and lens. Recalling a mark does not move objects or write animation keys. Save the scene to carry these views to another device.

## Adjust light

On **Sky & Fog**, press **Y → R1** (Y → R). Switch between Sky and Lighting with L1/R1. Adjust with the D-pad. Angle and Rise turn the light relative to the world’s original direction. Power goes from 25% to 175%. Ambient tints the light. Fog distance adds depth haze. Native keeps the authored atmosphere. X resets the active panel. A commits both panels as one undo step. B cancels. Sky lock protects both.

## Animate and Present

Open **Animate** with R4 from Create or shifted Edit. From Create you can also use Select + Up. Press X to play or pause, Start to rewind, and Left or Right to step through frames. L1 and R1 jump 15 frames. Up or Down moves through your objects and Camera. Renamed objects share their Outliner name with their track. Locked objects can still play or provide a copied key.

While paused, use the sticks to set up a pose. For an object, hold Select and use L1/R1 to resize or L2/R2 for height. Changing height puts the draft in Free placement. Scrub to the frame where you want the pose and press A. B discards a direct edit. Y changes the outgoing curve between Step, Linear and Ease. A small graph below the ruler follows the active interval. Hold L2 for help.

**R2 alone opens Key Tools** on the paused timeline. Up or Down chooses a tool. B goes back.

* **Copy Key** takes the key at the playhead, including its outgoing curve. Move to another frame, open Key Tools again and choose **Paste Key**. Pasting over a key or onto another object asks for confirmation. A complete object key includes the model, material and transform. Its destination keeps its own name, visibility and lock. Camera keys stay on Camera. The clipboard is temporary for this scene. Key or cancel any uncommitted pose on the active track before using Copy, Paste or Present.
* **Playback** uses Left and Right to choose Once, Loop or Ping Pong. Press A to keep the choice in this scene. Playback and key changes support History. A larger curve graph shows the outgoing interval and current playhead position.
* **Present** starts at frame zero and hides the interface. Ping Pong plays forwards and backwards. Once and Loop both repeat forwards in this view. Scenes without keys still show ambient movement. B or Menu returns to the original paused frame. Presentation leaves the scene and History intact.
* Desktop **Clip** always exports one forward pass of five seconds at 24 fps.

On the keyboard, P opens Animate from Create, E opens Key Tools, W/S navigate tracks or rows, Z/C step or change values, A confirms, B goes back, X plays or pauses, Y changes interpolation, and Enter rewinds. Hold Q for help.

## Recover changes

The app writes edited scenes to a separate recovery slot for each world after a short pause, periodically during longer edits and on normal exit. **Recover** initially points to the most recently written world. Browse by world, press X for the previous generation, and press A twice to open. Save a recovered scene into a named slot to keep it. If storage is full or unavailable, look for the warning and keep the app open until you have a confirmed save. A power loss before the next checkpoint can lose recent edits.

## Export

**PNG** renders a shaded wallpaper without the interface, guide lines or placement preview. Use Left and Right to choose the size and A to export. It uses the editor camera, including a live Free Camera view. Brick has 320×240 and 640×480. Ultra Mix++ has 640×360, 960×540, 1280×720 and 1920×1080.

On Windows and Linux, **Clip** exports five seconds of committed object and camera animation to a new numbered folder. At 24 frames per second this is 120 PNGs, frame-0000.png through frame-0119.png. The key at 5 seconds sets the last interpolation target. Clip ignores the temporary Free Camera override. Choose a size and press A. B stops between frames and keeps completed frames. Allow up to about 800 MB free for a full-size clip. Import the numbered images at 24 fps in a video editor. The sequence is silent.

## Find your files

This version saves PTSC 2 scenes and can open PTSC 1 previews. Earlier previews cannot open PTSC 2 files. Keep the entire original data folder backed up.

Each data folder has **Scenes** for .ptscene files and **Exports** for numbered photos and clip folders.

| Target | Data folder |
| --- | --- |
| NextUI on Brick Pro | SD card → .userdata/tg5040/terrain-pocket |
| Linux | ~/PocketTerrainII |
| Windows | %LOCALAPPDATA%/PocketTerrainII |

For a portable copy, close the receiving app, back up its Scenes directory, and copy a named .ptscene file into a vacant scene-01.ptscene through scene-32.ptscene position. The title is inside the file. The same scene uses 4:3 on Brick and 16:9 on Ultra Mix++. Keep a separate backup before any device or app changes. A scene referencing a local sprite needs the matching art, group, name and pivot on the receiving device. A reordered catalog works. The old Brick Plane preference and optional props2d.tpa remain in place.

## Existing worlds

All 32 worlds and 120 starting views remain. Three first-visit arrangements have more room around their focal objects. Dreamcore separates the turbine and doorway in Rolling Horizon. Downtown Girl reveals the book stack in Split Level. Yokai Temple opens the sightline to the bamboo in Pond Approach. Opening a saved scene uses your own placement.
