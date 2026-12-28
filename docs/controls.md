[Pocket Terrain II](../README.md) / Controls

# Controls

These controls cover 2.6.2 on Brick Pro, Linux and Windows. Thor beta 8 uses the [2.5.0 controls](https://github.com/cybrcafe/pocket-terrain-ii/blob/62d51366bb7be4543c914273168982521bdc3179/docs/controls.md).
**Use the D-pad for menus and the right stick for the camera.** On desktop, the arrow keys steer the camera. Use `W`, `S`, `Z`, `C` to move through menus.

The app shows Nintendo-style face positions. On an Xbox-style pad, follow the position of the button. For example, the app’s **A** means the right face button.

| Action | Controller | Keyboard |
| --- | --- | --- |
| Worlds | Menu or Guide | `M` |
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

## Save and export

In **Scenes**, use **L1/R1** (`L` / `R`) to switch between Save, Open, Recover, PNG and the desktop-only Clip tab. PNG saves a clean still. Clip exports 120 numbered PNGs at 24 fps. See [Scenes](scenes.md) for opening a backup or moving a save to another device.

In Worlds, Models, 2D Props, Materials or Material Lab, press **Select** (`Tab`) to see Favorites and Recent. **X** stars the current item. **A** previews a pick back in the browser.

## Follow the active shelf

With Shift off, **R1** cycles **Sky & Fog → Create → Edit → Sky & Fog**. **L1** goes the other way. The footer changes with the shelf.

### Create

- **B** opens the browser. Choose a palette with up/down and a model with left/right. Turn the preview with the right stick.
- **A** chooses the model. Move the blinking preview with the left stick and press **A** again to place it. A scene holds **12 objects**.
- In the browser, press **L3** to switch between 3D models and 2D props. For sprites, **L1** selects a flat sign and **R1** a camera-facing cutout.
- **R4** opens [Animate](first-scene.md). Without a rear button, tap **Select** then D-pad **Up** on Create.

### Edit

Use **left/right** to select an object. Up/down changes its shape. Move with the left stick. **X** opens Materials and **Y** rerolls the selected finish. In Materials, browse groups with up/down and finishes with left/right. Press **X** on a patterned finish for Material Lab. **A** applies and **B** backs out.

**B** opens the [Outliner](scenes.md#manage-objects). Browse with up/down, select with **A** or go back with **B**. Press **X** to hide or show, **Y** to lock or unlock, **L1** (`L`) to rename, or **R1** (`R`) to make a copy with its own empty track.

Tap **Select** for Shift Edit. The camera stays still while you work.

| Shift Edit | Controller | Keyboard |
| --- | --- | --- |
| Move / turn and tilt | Left / right stick | `I J K O` / arrows |
| Switch horizontal rotation between yaw and roll | D-pad up or down | `W` or `S` |
| Shrink / grow | L1 / R1 | `L` / `R` |
| Lower / raise a Free object | L2 / R2 | `Q` / `E` |
| Toggle Free / Grounded | A | `A` |

To set a Free object on the ground, tap **Select** (`Tab`) in Edit and press **A** to switch it to Grounded.

### Sky & Fog

- **Y** opens cloud and sky color controls. Press **Y** again to [build a background](scenes.md#build-a-background) when the sky is visible. Use **L1/R1** (`L`/`R`) for layers, the D-pad (`W/S` and `Z/C`) for fields and values, **A** to keep or **B** to cancel. From Sky, **R1** (`R`) opens Lighting to adjust sun direction, strength, ambient tint and fog distance. **A** on the shelf rerolls land, **B** rerolls sky and **X** rerolls both. In a menu, follow its confirm and back hints.
- **D-pad Up** previews Smart Randomize. **Y** rerolls the suggestion. Hold **X** to compare with the original, then press **A** to apply or **B** to cancel.
- Tap **R4** to toggle a lock. Hold it to choose Land or Sky. On a mapped controller without R4, use **Shift + R1** here. Desktop also accepts `P`.

## Animate

While paused, move the object with the left stick and turn with the right. Hold **Select** (`Tab`) and use **L1/R1** (`L` / `R`) for size or **L2/R2** (`Q` / `E`) for height. Changing height makes the draft Free. **A** keys it at the current frame. **B** discards the draft.

Press **R2** (`E`) alone on the paused timeline for [Key Tools](scenes.md#animate-and-present). Copy or paste keys, choose Once, Loop or Ping Pong, or choose **Present** for a continuous full-screen loop. **B** returns to the paused frame.

## History and camera

**L4** (`U`) opens the 12-step History. **X** undoes, **Y** redoes and **B** returns. Without L4, go to Create or Sky & Fog, tap **Select**, then press D-pad **Right**.

**Start → A** (`Enter`, `A`) opens Free Camera. Move with the left stick, look with the right, descend or rise with **L2/R2** and hold **R1** to travel faster. **B** restores the previous Orbit view.

**Start → L1** (`Enter`, `L`) opens six bookmarks for this scene. Press **X** to store the current view, **A** to recall a saved view or **Y** to clear one.

Tap **Select**, then **Menu** (`Tab`, `M`) to hide the interface. Repeat to show it. To inspect the geometry instead, open **Start → Y** and choose **Wireframe** in Settings on a single screen.

[First scene](first-scene.md) · [Foundations and planes](foundations.md) · [Synthwave grid colors](synthwave.md)
