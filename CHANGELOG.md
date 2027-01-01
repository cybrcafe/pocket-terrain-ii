# Pocket Terrain II releases

## [2.7.0 · Start with an empty sky](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.7.0)

In 2.6.2 you started with one landscape. In 2.7.0 you can build a coast from several islands, put a room on a hillside or leave the land out entirely. **New scenes open on an empty sky.** Your first prop can go straight into the scene without creating a floor.

### Scene building and the shared library

- **Create → B → L2** opens terrain. The 120 familiar layouts are available as building pieces alongside six generated landforms. Move, turn, resize, copy or hide islands, rolling landscapes, rooms and grids independently. Each grid keeps its own line spacing, thickness and color.
- **Menu → Moods** changes the atmosphere without replacing the objects or their finishes. All 32 moods share the same library. Smart suggestions still follow the mood.
- Browse **811 model entries** in 14 categories plus All, with the original 91 pack labels retained. L1/R1 jump three categories. X/Y skip between packs or letters. From All, Down then Right finds **Animals → Blue Tang**. L3 switches to the 36 built-in sprites.
- The scene limit rises from **12 to 32 props**, shared by models and sprites. Terrain and planted vegetation have separate budgets. Grounded props follow the surface while Free props keep their position.

### Outliner and group editing

- **Edit → B** lists props and terrain together. R2 jumps between sections. Use L2 for Solo, hold Y to compare with the full scene and return without changing what was hidden. R1 copies an item and R3 asks before removing it.
- Mark props with **Right**, then **A** on additional rows. Move, turn or resize them around a shared pivot. Save up to six named sets per scene with their pivots. Each member keeps its own identity and animation track.
- **L3** opens Arrange. Line up centers, even out gaps between different sizes, spread a selection or match an anchor along world or camera axes. In the group preview, **L2** opens Repeat. Set spacing, turn and copy count, then apply the entire row in one undo step.
- Cube Cut adds one adjustable circular recess or through-hole to a cube. You can change the opening later.

### Terrain Lab and planting

- Select editable terrain in the Outliner and press **Right**. Start with Islands, Ridgeline, Dunes, Terraces, Eroded or Mesas. Adjust the seed, height, shoreline, frequency, detail and erosion on that piece alone.
- **Y** opens Sculpt. Raise, lower, smooth or level the ground. Paint a feathered mask to erode a ravine while leaving the rest of the hillside untouched.
- **R1** opens Land Surface. Blend materials by height and slope, change cliff coverage and grain, and tune the scale, angle, bump and distortion of a pattern.
- Plant individual pines, oaks, blossoms or palms, or brush in a grove at three densities. Set slope and water limits. The preview shows which roots fit and which spots are too wet, steep or crowded. Roots follow later terrain edits.

### Light, sky and fog

- Place one local lamp and set the color at its center and edge, brightness, range and falloff. Adjust vegetation shadows, softness, ambient light and color bounce. The lamp can move and change color and power during a shot.
- Layer moving clouds and control their coverage, height, size, drift, evolution and shadows. Add a halo, a rainbow or a phased moon. Shared Haze brings distant sky, land and water together.
- **Sky & Fog → Down → R1 → R2** opens Valley Fog. Set density, top height, feathering and tone so mist collects between islands while the peaks stay clear. The cross-section shows where the mist ends.

### Water Lab

- **Sky & Fog → Down → R1 → Down** opens Water Lab. Try Cove, Surf, Gale, Ink Lake or Opal. One adjustable waterline can surround several islands, flood a room or stretch across a scene without land.
- Set water color, wind direction, ripple length, strength and speed. Adjust shallow-water clarity, reflections, shoreline foam and sun glint. Set speed to zero for a still surface. Choose **Off** in Plane to drain it.
- Shore foam follows the terrain. Where reflections overlap, the nearer reflected surface wins. Reflections use what the camera can see, so hidden or offscreen objects can disappear from the water.

### 108 finishes and a deeper Material Lab

- **Edit → X** opens Materials. The library now has seven Classic finishes, 48 procedural bases, 20 layered Blends and **33 Cyber-Café Originals**. Press **Select → R2** for Blends or **Select → L2** for Originals. Turn the preview with the right stick, press L3 to see it in the scene, hold Y to compare and press X to edit.
- Combine two patterns. Give veins, ribs, freckles, loops, twill, scales or cracks their own mix, size and angle. Use the second pattern for color, raised detail or an inlay. Adjust relief, highlights, reflection, tint and transmission on compatible objects. Terrain uses pigment and relief.
- In Material Lab, **L2** opens Align. Keep a texture attached to one object or anchor it in world space to continue a pattern across several pieces. Shift the pattern without moving the model.
- From the browser, **L2** opens Paint Objects to sample a finish and apply it to several unlocked objects. **Start** opens Light Study to preview the surface and lamp together. A keeps both in one edit and B returns to the draft.

### Viewfinder, animation and export

- **Start → L1 → Left or Right** previews the six camera bookmarks. Cycle through occupied views, toggle center or thirds guides and compare with the original framing. Bring a saved view into Animate with **R2 → Y** on Camera.
- On the Camera track, **R2 → L3** starts a Free Camera move. Fly with the left stick and aim with the right. Click L3 to adjust height and zoom. Mix Free Camera and Orbit keys in one shot.
- Pause Animate and press **R2 → X** for Tracks. See camera, prop, sun and lamp keys together, spot uncommitted poses and jump to the previous or next key on a row.
- **L2** previews the timing curve between keys. Choose Step, Linear, Ease, Ease In or Ease Out. Press **X** for Path on a camera or prop. Use Left/Right to bend the route and Up/Down to lift or dip it. Hold Y to compare at the same frame. A keeps timing and path together. A Step segment holds its pose. On a moving segment, check the route for obstacles before exporting.
- **R3** opens Retime. Shift one key, ripple a row or move later keys across the whole scene. Keys stay in order. Preview the first and last frame and frame rate for desktop PNG sequences. The export range stays fixed when you retime a shot.

### Controls, performance and compatibility

- Press **Down** on Sky & Fog for Labs. Jump directly to Land, Sky, Time, Files, Edit or Coat. On desktop, use **W/S/Z/C** for the D-pad, **L/R** for shoulders and **Q/E** for triggers.
- Undo shares unchanged object data across the 12 history steps. Material and water rendering skip unnecessary work. For a crowded scene, try lower detail or hide objects outside the shot.
- **Back up your scenes before updating.** Earlier projects retain their original look. Use **Start → R1 → X** to find an empty slot, then name and save a copy there. Motion paths require PTSC 32. Keep the original file and any matching local sprite catalog for rollback.
- Release checks matched 629 reference images on both native Linux and emulated ARM64, covering 120 starting views, 445 animation frames and 64 material comparisons. Both virtual controller layouts passed. A scene saved in 2.6.2 opened in 2.7.0 and matched after saving and reopening a separate copy.

### Downloads and testing

- **TrimUI Brick Pro / NextUI** — Use the Brick-Pro-NextUI ZIP for manual installation. Close the app, back up your Pak outside Tools, merge the Tools folder and leave .userdata intact. Pocket.Terrain.II.pak.zip is for Pak Store. Tested under ARM64 emulation with virtual raw and mapped controllers. Physical hardware testing is pending.
- **Linux x64** — Tested on Linux with SDL 2. Requires glibc 2.38 or newer.
- **Windows x64 beta** — Extract the entire folder and keep SDL2.dll with PocketTerrainII.exe. Native Windows testing is pending.
- **AYN Thor** — The [existing 2.5.0 beta](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.5.0) remains available. No Android update in this release.

[Getting started](https://github.com/cybrcafe/pocket-terrain-ii/blob/main/docs/first-scene.md) · [Previous release](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.6.2)

## [2.6.2 · Build your own background](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.6.2)

Three panoramic layers, more Liminal interiors, new model details and gallery improvements.

## [2.6.0 · Save your worlds](https://github.com/cybrcafe/pocket-terrain-ii/releases/tag/v2.6.0)

Named scenes, recovery, PNG export, camera bookmarks and the Outliner.

[Earlier releases and checksums](https://github.com/cybrcafe/pocket-terrain-ii/releases)
