[Pocket Terrain II](../README.md) / Controls

# Controls · 2.7.0

| Action | Controller | Keyboard |
| --- | --- | --- |
| Moods | Menu or Guide | `M` |
| Confirm / back | A (right) / B (bottom) | `A` / `B` |
| Other face actions | X (top) / Y (left) | `X` / `Y` |
| Up / down / left / right | D-pad | `W` / `S` / `Z` / `C` |
| Move | Left stick | `I` up, `K` down, `J` left, `O` right |
| Orbit or look | Right stick | Arrow keys |
| Previous / next shelf | L1 / R1 | `L` / `R` |
| Triggers | L2 / R2 | `Q` / `E` |
| Stick clicks | L3 / R3 | `F` / `H` |
| Rear buttons | L4 / R4 | `U` / `P` |
| Toggle Shift | Tap Select | Tap `Tab` |
| Help / Settings | Start / Start then Y | `Enter` / `Enter` then `Y` |
| [Scenes](scenes.md) / Gallery | Start, R1 / then Y | `Enter` → `R` / then `Y` |
| Camera bookmarks | Start, L1 | `Enter`, `L` |
| Quit | Select + Start | `Esc` or `Tab` + `Enter` |

On a desktop gamepad, use **Select + L3** if the system reserves Guide. In the editor, tap **Select** again to clear the **Shift** badge before changing shelves.


## Build your first scene

New scenes open on the Sky & Fog shelf with an empty sky. Menu chooses the mood. The same models are available in every mood. R1 cycles shelves and L1 goes back.

1. Change to **Create** and press **B**. Choose **L2** for terrain. Use the D-pad to preview a piece of land and **A** to add it. Add another to build up a coastline. You can also start with models and no land.
2. Press **B** again. From All, press **Down** for Animals and **Right** for Blue Tang. The smaller tag reads Reef Fish. Press **A** to choose it. Move the blinking preview with the left stick and press **A** to place it.
3. In **Edit**, press **B** for the Outliner. Select a prop or terrain with **A**. Use **X** to hide, **Y** to lock and **R3** to request removal. On a prop, **R1** duplicates it. **L4** opens History. X undoes and Y redoes.
4. Try **Sky & Fog → Down → R1 → Down** for Water Lab. Right previews Cove. Move through the rows with Up and Down and adjust with Left and Right. A commits the plane and B cancels. For Valley Fog, use **Sky & Fog → Down → R1 → R2** instead. Unlock the relevant layer if needed.

Models and sprites share 32 places. Terrain and planted vegetation use separate budgets. On a busy scene, try the lower detail setting or hide what you are not editing.

## Shape and shade

Tap Select in Edit to latch Shift. Left stick moves the prop, right stick turns it and L1/R1 change size. Tap Select again to return to the usual camera controls.

On a solid object, open **Edit → X** for Materials. In that browser, **Select → L2** opens Cyber-Café Originals and **Select → R2** opens Blends. Up and Down switch families. Left and Right choose a finish. Turn the preview with the right stick, hold Y to compare and press X to edit the recipe. A applies and B backs out.

For a row of props, open **Edit → B**, highlight a prop and press Right. Mark others with A. Leave the cursor on the anchor and click L3 for Arrange. Use Repeat Group in the group preview when you want copies.

## Save, animate and export

**Start → R1** opens Scenes. X finds an empty save slot. A opens naming and Start saves. On desktop F2 lets you type a name. Y opens the gallery. On the Open tab use A to select and A to confirm. Use a fresh slot when updating. Keep your original files for rollback. Versions up to PTSC 32 are readable here. Earlier apps cannot open newer formats. Imported sprites still need the matching local catalog.

**Start → L1** opens camera bookmarks. From Sky & Fog use **Down → R1 → R1 → A** to open Animate. Up and Down select a track. A sets a key. Move the selected object, scrub to a later frame, then press A again. X plays or pauses. B drops a pending pose. For a flying shot, select Camera and use **R2 → L3** to fly. The left stick moves and the right stick aims. L3 switches the left stick to height and zoom.

With two keys on an object or camera, pause and press **R2 → X** for Tracks. Left and Right jump between keys. On the starting key press **L2** to edit timing, then **X** for Path. Choose a moving curve instead of Step for a visible arc. Bend sideways with Left or Right and lift or dip with Up or Down. L1/R1 scrub a frame. R2 plays or pauses the segment. Hold Y to compare. A applies timing and path together. B cancels. In Tracks, click R3 on a key to retime it.

Open Scenes and choose PNG for a clean image. Desktop Clip exports a numbered PNG sequence. Check the range in Tracks before rendering. Let exports finish before closing.


[Save, recover and export](scenes.md)
