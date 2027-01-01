[Pocket Terrain II](../README.md) / Scenes

# Scenes, surfaces and motion · 2.7.0

## Keep a scene

From the editor, press **Start**, then **R1** for **Scenes**. On a keyboard use **Enter**, then **R**. Use L1 and R1 (L and R) to change tabs. B goes back.

1. On **Save**, use Left or Right to choose one of 32 numbered slots. Up and Down jump four slots. On desktop use Z/C and W/S. Compare **In Editor** on the left with **On Disk** on the right. X finds the next empty slot without writing anything.
2. Press A to name it. Keep the suggested name, or use the D-pad to highlight a character and A to add it. X erases one character, Y clears the name, and SP adds a space. Titles can be up to 20 characters. On desktop, press F2 in a naming screen and start typing to replace the suggestion. Enter accepts the text and returns to the on-screen keyboard. Escape cancels typing. This works for object names and renamed scenes too.
3. Press Start (Enter) to write the file. For an occupied slot, check the slot number and both titles before pressing A again to replace. B cancels. Wait for **Saved**. A second copy of the old version is available in Open.
4. On **Open**, check the thumbnail, world, foundation, object count and key count. Press A, then A to confirm. X swaps between the current and previous file. A damaged scene or a missing local sprite leaves the editor intact.

Scenes include terrain objects, environment settings, materials, camera views, lights, props and committed animation. Finish or cancel a preview before saving. Undo history, display settings and local sprite art stay outside the file.

## Manage the gallery

**Start → R1 → Y** opens the gallery. Desktop uses **Enter → R → Y**. Move with the D-pad (W/S and Z/C). L1/R1 (L/R) page through eight thumbnails at a time. X stars a scene. Y cycles All Slots, Favorites and Deleted.

From Save, highlight an empty card in All Slots and press A to name the current scene. Start writes the file. B returns to the same card.

Press A on a scene to open, rename, duplicate or delete. Rename edits the stored title. Duplicate uses a vacant slot, keeps the saved animation and starts unstarred. Deleting a manual save moves it into Deleted. There is one deleted copy per slot, separate from Previous and automatic recovery. Check the warning before deleting again. Choose a deleted scene and press A to restore to an available slot.


## Manage objects

In **Edit**, press **B** for the Outliner. Select a prop or terrain with **A**. Use **X** to hide, **Y** to lock and **R3** to request removal. On a prop, **R1** duplicates it. **L4** opens History. X undoes and Y redoes.


Tap Select in Edit to latch Shift. Left stick moves the prop, right stick turns it and L1/R1 change size. Tap Select again to return to the usual camera controls.

## Materials

On a solid object, open **Edit → X** for Materials. In that browser, **Select → L2** opens Cyber-Café Originals and **Select → R2** opens Blends. Up and Down switch families. Left and Right choose a finish. Turn the preview with the right stick, hold Y to compare and press X to edit the recipe. A applies and B backs out.

For a row of props, open **Edit → B**, highlight a prop and press Right. Mark others with A. Leave the cursor on the anchor and click L3 for Arrange. Use Repeat Group in the group preview when you want copies.


Try **Select → R2** in Materials for Blends. In Material Lab, choose a second pattern and route it to pigment, embossing or inlay. Change its scale and angle independently. **Start** in the material browser opens Light Study.

## Bookmark a camera

**Start → L1** opens six camera slots. A stores the current framing in an empty slot or recalls a saved one. X replaces a saved view after confirmation. Y clears it.

## Build a background

On **Sky & Fog**, press **Y** to open the sky controls, then **Y** again for **Background**. Use the same Y key on desktop. The shortcut appears when the view has a usable sky and the sky is unlocked.

- Switch between layers with L1 and R1 (desktop L and R). Layer 1 draws first. Layer 3 is closest. All three sit behind the scene and turn with the camera. They take no object slots.
- D-pad Up/Down selects a field and Left/Right edits it (desktop W/S and Z/C). Set **Art** first. **Ink** picks a tint. **Pan** wraps around the horizon. **Rise** moves vertically. **Size** goes from 50% to 200%. **Pattern** selects one of eight variations.
- **Base** is shared by all three layers. Keep **World** to decorate the original skyline, choose **Plain** for its underlying gradient, or try Polar, Violet, Ember, Deep Sea or Midnight. Adjust cloud density in Sky. X clears just the selected layer, or resets Base when that field is selected.
- Y returns to the previous sky or lighting page with your draft intact. A keeps all changes in one undo step. B discards the whole draft. To remove a background, clear each layer and reset Base to World.

**Try a beach at dusk.** Choose Frutiger Aero → Beach. In Background press Up from Art to select Base, then set Violet. Pick Stars for layer 1. On layer 2 choose Moon, set Ink to Gold and move Pan left eight steps. On layer 3 pick Alps with Lilac ink. Try Skyline instead of Alps, then press A and save a scene.

The layers are panoramic scenery. They stay distant as you fly and have no collision or individual animation tracks. Enclosed rooms, underwater views and views with the sky disabled can hide this option. Backgrounds are kept with the scene if the view changes.

**File compatibility.** Back up your data. 2.7.0 reads older scenes. Motion paths require PTSC 32, so keep a separate copy for rollback.


## Animate and Present

From Sky & Fog use **Down → R1 → R1 → A** to open Animate. Up and Down select a track. A sets a key. Move the selected object, scrub to a later frame, then press A again. X plays or pauses. B drops a pending pose. For a flying shot, select Camera and use **R2 → L3** to fly. The left stick moves and the right stick aims. L3 switches the left stick to height and zoom.

With two keys on an object or camera, pause and press **R2 → X** for Tracks. Left and Right jump between keys. On the starting key press **L2** to edit timing, then **X** for Path. Choose a moving curve instead of Step for a visible arc. Bend sideways with Left or Right and lift or dip with Up or Down. L1/R1 scrub a frame. R2 plays or pauses the segment. Hold Y to compare. A applies timing and path together. B cancels. In Tracks, click R3 on a key to retime it.


Click R3 in Tracks for Retime. Choose one key, a ripple on the row, or a ripple across all rows. Left and Right adjust by a frame and L1/R1 by twelve. Hold Y to compare. Check the export range separately after a ripple.

## Recover changes

Use the Recover tab for a separate recovery copy. Confirm the correct scene and save it into a fresh named slot. If a save fails, keep the editor open and check available storage before trying again.

## Export

Open Scenes and choose PNG for a clean image. Desktop Clip exports a numbered PNG sequence. Check the range in Tracks before rendering. Let exports finish before closing.


## Find your files



- Brick Pro on NextUI — SD card `.userdata/tg5040/terrain-pocket`
- Linux — `~/PocketTerrainII`
- Windows — `%LOCALAPPDATA%/PocketTerrainII`

Keep your whole data directory, including Scenes and any local props2d.tpa. The download does not include user saves or optional catalogs.

To move a project, close the receiving app, back up its data and copy the .ptscene file into an unused scene-01.ptscene through scene-32.ptscene slot. Match any optional sprite catalog on both devices. Newer 2.7.0 features can require a newer format. Use a new save slot to keep your original for [2.6.2](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.6.2).
