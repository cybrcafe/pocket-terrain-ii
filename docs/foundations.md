[Pocket Terrain II](../README.md) / Foundations and planes

# Flood the Backrooms

A **foundation** gives a world its shape, such as a beach, hallway or room. A **plane** is a separate horizontal surface that can pass through that shape. Raise the water and the chair stays where you put it.

## Pick the room

Open **Worlds** with **Menu** (`M`). Select **Backrooms**, press **A**, choose **Concourse** and press **A** again. If you already have Backrooms open, **Menu → R1** (`M`, `R`) takes you straight to the current foundation.

## Set the waterline

1. Press **Menu → R1** (`M`, `R`) to open **Foundation** if it isn’t already open. Press **Select** (`Tab`) inside it for **Plane**.
2. On **Material**, use D-pad left or right (`Z` / `C`) to pick **Water**. From Native, go right twice.
3. Press down (`S`) for **Height**. Starting from zero, press right (`C`) three times for **+0.075**. Watch the water reach the chair in the live preview.
4. Press **A** to apply or **B** to discard the preview. One undo from [History](controls.md) takes you back to the dry floor.

![Plane preview showing Water at +0.075 above the Backrooms floor, with the chair and cabinet still in place](images/water-height.png)

**Native** restores the world's usual surface. **Off** removes the extra plane and disables height adjustment. Those choices can look very different on an island where Native includes an ocean. The other materials are Water, Rain Film, Ice, Snow, Leaves and Mirror. **X** resets the plane to Native.

## Change the shape instead

In **Foundation**, use up or down to preview other layouts and left or right to adjust width where supported. Land Scale ranges from **0.5× to 3×**. **X** resets the width. Rooms with a fixed floor plan keep their dimensions.

On supported land, **L1** (`L`) toggles **Rough** and **Smooth** shading. The same terrain keeps its shape. Grounded objects follow changes to the land beneath them. Free objects retain their position, so check their height if you change the layout.

## Borrow part of a world

In **Worlds**, highlight a different world and press **L1** (`L`) for **Borrow**. Choose a layer such as Sky, then press **A**. If you choose Land, pick the foundation you want from the source world. Press **B** to back out before applying.

Just want the props? Highlight the other world and press **X** to add its pool to your choices. Leave Worlds with **B** and open **Create → Models**. Press **X** on the same world in Worlds to stop borrowing its pool. Objects you already placed stay in the scene.

## Keep the flooded room

In 2.6, apply the plane with **A** and return to the editor. Open **Start → R1** (`Enter`, `R`), choose an empty slot on **Save**, press **A** to name it and press **Start** (`Enter`) to save. The [scene file](scenes.md) keeps the waterline, room, objects and animation together. Save the dry and flooded versions in different slots to keep both.

### Save just the foundation on Brick

In **Plane**, press **Y** to apply and save a foundation preset for the current world. There’s one slot per world. To recall it, return to that world, open **Foundation → Plane**, press **L1** and review the preview. Press **A** to apply or **B** to cancel.

This Brick preset stores the foundation and plane separately from your named scenes. To keep placed objects and animation too, use **Scenes → Save**. On AYN Thor beta 8 (2.5.0), changes last only for the current session.

[Customize a Synthwave grid](synthwave.md) · [Controls](controls.md)
