# Noise Preview

A noise field is a text box or an asset picker, and neither of them tells you what the graph inside actually builds. The Noise Preview window answers that: it shows a slice of the field as an image, and next to it a small world generated from that same field by the real generator.

Open it from **Window, Porism Tools, Noise Preview**, or from any noise field's **▾** menu with **Preview this noise**, or simply by opening a noise Blueprint from the Content Browser.

![TODO: Screenshot of the Noise Preview window docked beside a noise Blueprint graph, 2D slice on the left and the 3D world on the right.]()

It is a dockable tab, and **docking it beside a noise Blueprint's node graph is what it is for**. The picture follows every compile, so an edit and its result are on screen at the same time. Opening a noise Blueprint from the Content Browser also lands you directly in its `GetNoiseRef` graph rather than on the class defaults, with the preview already open beside it.

---

## The two halves

| Half | What it shows |
|---|---|
| **2D slice** | One plane through the noise, as an image. Grey is the value: dark is low, light is high, normalised to the range that plane actually covers, so a graph with a tiny output range is still readable. |
| **3D world** | A small world generated from that field by the real generator, running in [Gen Only Test](Debug-Tools#gen-only-test) mode. Blocky on purpose (*ChunkBasic*, one layer): the question is what the field does, and plain cubes put the least between the graph and your eye. |

**Shape only.** The 3D half has no biomes, no materials, no meshes, and no templates, the same thing *Gen Only Test* means everywhere else in this product. Nothing you see there is affected by your biome setup, and nothing you do there touches your world.

**One region, not two.** The slice is cut out of exactly the box the 3D half is generating, one image cell per block. There is no zoom, no resolution, and no centre to set. What you bake is what you were looking at.

**Block zero is your block zero.** The box reaches the same distance either way from the world origin, so a position read off this window is the position in your own world. Nothing here is offset.

---

## Controls

### The world constants

**Seed**, **Noise Scale**, **Base Block Size** and **Noise Coord Offset** are the numbers both halves read the graph with. They sit above both on purpose: the same values have to reach the slice and the world, or the two would show different places. *Noise Coord Offset* in particular is the one that is invisible until it is wrong, leave it at zero unless your world sets it. The same three constants are described on the [WorldGen Config Window](WorldGen-Config-Window#shaping).

### The slice

- **Plane**: which world plane the slice is cut along. *XY* is constant along Z, the usual one for terrain. *XZ* and *YZ* are the vertical cuts, where caves and overhangs are visible.
- **Slice (blocks)**: where that plane sits on the axis it is constant along. Its range is the box, and it follows the box when the box changes size.
- **Brightness**: two ways to grey the picture. **Fit to this cut** stretches the greyscale over the range this cut actually covers, so even a graph with a tiny output is readable. **Absolute (-1 to 1)** pins black and white to −1 and +1 instead. That is the one for comparing two versions of a graph, because an edit that only scales the whole field then changes the picture instead of producing an identical one.
- **Show solid / air**: colours the picture by what the generator would build, **red becomes rock, blue stays air**. Remember the sign, a sample **above** zero is air. Brightness inside each colour still follows the value, so the shape stays readable. There is nothing to set, the surface is the generator's own.

### The box

- **Radius (chunks)**: how far the box reaches out from the world origin, in chunks of 16 blocks. The same distance in both directions, so the origin sits exactly in the middle. Radius 32 is 64 chunks and exactly 1024 blocks across, which is a real generation job, and the line under the control says what it will cost before you pay it.
- **Radius per axis**: gives Y and Z their own radius. Worth switching on when hunting for planes: wide in X and Y, a few chunks tall, costs a fraction of a cube.
- **± X / Y / Z**: moves the field one chunk under the box, so a large world can be walked through without generating all of it. It shifts *Noise Coord Offset*, which is why the numbers beside the box keep telling the truth.
- **Frame the box**: puts the whole box back in view after flying around inside it.
- **Rulers**: the block numbers along the box's edges. Every edge carries them, always outside the volume. That is a lot of text to read past while judging terrain, so one click takes them off and the box keeps its outline.
- **Background**: the preview scene's sky and floor plane. Off by default, because the floor sits at world Z zero, which is the middle of this box, so it cut every preview in half. The lighting is unaffected either way, and the switch changes nothing in your other asset editors.

### Baking from the preview

- **Map size**: how much wider than the box a baked [Height Map](Height-Maps) reaches, still centred on the world origin. Two covers twice the edge length at the same one-cell-per-block resolution, so more world, not more detail. The 3D view draws the larger area as a second, dimmer outline.
- **Bake 2D... / Bake 3D...**: writes the slice, or the whole box, to a height map asset. The same cells, the same values. Either button opens the shared [bake configurator](Height-Maps#the-bake-configurator) with its live cost line, then Unreal's own save-asset dialog.

---

## The string row

Under the controls sits **Noise string**, the graph being previewed, in the form a noise field stores. It offers the same round trip the [field menu](Noise-Text-Format#the-field-menu) does:

| Button | What it does |
|---|---|
| **Copy** | Puts the compact FastNoise2 string on the clipboard. |
| **Copy .fnoise** | The [readable form](Noise-Text-Format), the one that carries a height map reference, and the one to paste into a chat when asking for a change. |
| **Paste** | Shows what is on the clipboard, string or `.fnoise` text, in this window. Nothing else is touched until one of the two buttons beside it is pressed. |
| **Send to field** | Writes what is being previewed into the noise field this window was opened from, as a string, clearing that field's Blueprint half. Only offered when the window came from a field. |
| **Overwrite Blueprint** | Replaces the graph inside the previewed Blueprint and reloads that Blueprint's editor, so an open graph never keeps showing the old version. |

---

## What it does and does not touch

Nothing in this window is written anywhere else: the preview world is transient, its cache is memory-only, and closing the tab takes it down. The window's own settings are the deliberate exception, like every Porism window it reopens as you left it, across editor restarts.

If you want to fly a graph through the world you are actually building, rather than through a box of its own, that is the [Height Map Bake tool's](Editor-Modes#preview-in-the-world) *Preview In The World* button instead.

---

## Where to go next

- **Building the graph you are looking at**: [Blueprint Noise Editor](Blueprint-Noise-Editor).
- **Getting a graph in or out as text**: [Noise Text Format](Noise-Text-Format).
- **Turning what you see into a fixed field**: [Height Maps](Height-Maps).
- **What the sign of the output means per slot**: [Biome Configurations](Biome-Configurations) and [A Guide about Noise Modification](A-Guide-about-Noise-Modification).
- **The debug field the 3D half runs on**: [Debug Tools, Gen Only Test](Debug-Tools#gen-only-test).
