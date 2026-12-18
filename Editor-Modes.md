# Editor Mode: ChunkWorld Tools

The plugin ships **one editor mode**, called **ChunkWorld Tools**, that plugs into Unreal's standard mode framework. It takes over the viewport so you can interact with a ChunkWorld directly in the editor: sculpt voxels, extract and replay regions, bake noise into height maps, bake terrain into static meshes, and watch live runtime statistics.

Activate it the same way as Landscape or Foliage: open the **Mode selector** in the top-left of the level editor viewport and pick **ChunkWorld Tools**. Its panel appears in the left-hand area, and a **row of tool buttons runs along the top of that panel**. The tool you pick decides what the rest of the panel shows and what the viewport does.

<p><img width="282" alt="The Mode selector of the level editor opened, with ChunkWorld Tools marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/mode-selector.png" /></p>

**Mode ID:** `EM_ChunkWorld`

<p><img width="520" alt="The panel of the ChunkWorld Tools mode with the row of tool buttons on top and the Brush tool up: target line, Brush Mode and Mode, Brush Shape, Material Settings, Mesh Settings and the shortcuts" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/tools-panel-brush.png" /></p>

| Tool | What it is for |
|------|----------------|
| [Brush](#brush) | Paint, erase, and replace voxels and meshes interactively. |
| [Templates](#templates) | Extract voxel regions into reusable assets and place them back. |
| [Height Map Bake](#height-map-bake) | Sample a noise graph over a marked region and write it out as a [Height Map](Height-Maps) asset. |
| [Static Mesh Export](#static-mesh-export) | Bake a marked region into standard `UStaticMesh` assets. |
| [Debug Stats](#debug-stats) | Live read-out of cache, threading, and layer stats for any hovered ChunkWorld. |

> **These used to be separate editor modes** (`EM_ChunkWorldBrushModular`, `EM_ChunkWorldTemplateModular`, `EM_ChunkWorldDebugStats`, `EM_ChunkWorldExport`), each with its own entry in Unreal's mode list. They are now tools inside the single mode above, so the mode list carries one ChunkWorld entry instead of a cluster of them. Nothing a tool does has been taken away, and Height Map Bake joined them as a fifth.

## Switching tools

Only the active tool is built, and only the active tool sees the viewport. Switching tools shuts the previous one down completely, exactly as leaving the mode does.

Whatever a tool put into the level while it ran (the preview actor of the Brush and Template tools, a running preview of the Height Map Bake tool) is removed again at that moment, so you can move between tools freely without leaving anything behind.

The mode also remembers which tool you were using. Leave the mode, come back, and you land where you left off rather than on whichever tool happens to be first.

---

# Brush

The Brush is the primary sculpting tool. It turns the viewport into a direct-manipulation workspace where you hover over a ChunkWorld, see a live preview of the brush footprint, and apply material and mesh changes with a single click.

## Toolkit layout

The panel shows a stack of collapsible sections. Collapse the ones you are not currently touching to keep it compact.

<p><img width="1500" alt="Brush" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/brush.png" /></p>

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Apply brush at the current cursor position. |
| `Ctrl + RMB` | Copy the material from the block under the cursor into the active selection slot. |
| `Ctrl + Shift` (held) | Continuous brush, applies at a fixed rate (5 applications / second) while held. No mouse button needed, so dragging the cursor sweeps a stroke. |
| `Shift + MouseWheel` | Adjust brush size. |
| `Ctrl + MouseWheel` | Adjust position offset (vertical height of the brush relative to the hovered surface). |

The *Control Hints* panel at the bottom of the toolkit always shows these bindings, so you do not need to memorize them.

<p><img width="896" alt="The level viewport with the Brush tool up: under the cursor the preview shows the blocks a sphere brush would paint, in the selected material and with a green wireframe" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/brush-preview.png" /></p>

## Brush Shape

Pick the volumetric shape the brush will carve out on every application.

| Shape | Notes |
|-------|-------|
| Sphere | Default. Smooth rounded footprint, good for organic terrain. |
| Cube | Axis-aligned box. Cube shapes expose **per-axis X/Y/Z size** so you can flatten the brush into a slab. Use for floors, walls, and rectangular rooms. |
| Cylinder | Vertical cylinder. Great for pillars, mine shafts, wells. |
| Cone | Tapered cone. Good for spires, hats, trees' upper crowns. |
| Octahedron | Diamond shape. Less common but useful for crystalline or faceted looks. |

Size is adjusted live with `Shift + MouseWheel`. For **Cube** you can switch to per-axis mode and dial X/Y/Z independently. Two of the shapes share the labels *Radius* and *Height* with two others, so hover them for the tooltip when it is not obvious which pair you are on.

<p><img width="896" alt="The brush preview in its five shapes, Sphere, Cube, Cylinder, Cone and Octahedron, and a Cube with Size Z 1 as a flat slab" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/brush-shapes.jpg" /></p>

## Mode, what the brush writes

Two controls decide the outcome together, and they are independent of each other.

**Brush Mode** picks which lane is touched. The toolkit auto-hides the *Mesh Selection* and *Mesh Data Config* sections when you pick *Material Only*, and hides *Material Selection* when you pick *Mesh Only*, so the panel always matches your current mode.

| Brush Mode | What it touches |
|------|--------------|
| **Material Only** | Voxel material IDs. Meshes are left alone. |
| **Mesh Only** | Mesh instances. Voxels are left alone. |
| **Material & Mesh** | Both at once, for compound building blocks (for example a "wooden plank" voxel that always carries the plank mesh). |

<p><img width="896" alt="One flat cube brush applied in the three Brush Modes. Right: Material Only wrote a slab of brick blocks. Middle: Material & Mesh wrote the bricks and a cactus mesh on every one of them. Left: Mesh Only placed the cactus meshes and left the blocks alone" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/brush-modes-result.jpg" /></p>

**Mode** picks what happens in that lane.

| Mode | What it does |
|------|--------------|
| **Paint** | Writes the current selection wherever the shape reaches. |
| **Erase** | Clears what is there. **Erase honours Brush Mode exactly as Paint does**: *Material Only* leaves your hand-placed meshes standing, *Mesh Only* leaves the materials. |
| **Replace** | Repaints only blocks that already carry something, and leaves air alone. Use it to recolor an existing structure without growing it. |

Brush writes go through the permanent [save lane](Save-and-Cache-System), not the cache, so an erase is a real edit that survives the session. It lands in the world's [Save Target](Save-and-Cache-System#save-target) folder on disk, not in the level and not in an asset.

## Material Selection

A standard Unreal asset-picker for the material you are currently painting.

- **Eyedropper via `Ctrl + RMB`**: point at an existing block and right-click to copy its material into the slot. This is the fastest way to match what is already in the world.
- The picker does not restrict you to the target world's palette, but it **warns when the chosen material is not in that world's [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list)**, because painting with an unregistered material writes air instead. Add it under *Resources, Materials* in the [WorldGen Config Window](WorldGen-Config-Window#the-nine-sub-categories) first.

## Mesh Selection

Asset-picker for a Static Mesh to place when in *Mesh Only* or *Material & Mesh* mode. A toggle reveals the **Mesh Data Config** section for advanced placement.

### Mesh Data Config

Per-instance placement offsets applied *on top of* the snapped voxel position:

- **Position Offset**: local XYZ offset in Unreal units.
- **Rotation Offset**: pitch/yaw/roll offset in degrees.
- **Scale Offset**: per-axis scale multiplier.

Use this for placing meshes that do not sit neatly on a voxel center, for example a doorway mesh that should hang between two blocks.

## Scroll Offset

Moves the effective brush height up or down relative to the surface under the cursor.

- Adjust live with `Ctrl + MouseWheel`.
- Toggle **Snap to surface** to re-zero the offset whenever you hover over a new face. While snap is on the manual offset is greyed out, because the snap overwrites it on every hover.

Use this when you need to paint in the air above terrain (tree canopies) or carve below the visible surface without moving the camera.

## Live preview

As you move the cursor, a **preview actor** is spawned on the fly showing exactly what the next `Ctrl + LMB` will produce: same shape, same material, same mesh, same offsets. The preview is destroyed when you switch tools or leave the mode.

The **wireframe visualization** draws a colored outline around the affected voxels:

| Color | Meaning |
|--------|---------|
| Green | Paint (adding material where there was none, or adding a mesh). |
| Red | Erase (removing material or mesh). |
| Orange | Replace (overwriting existing material/mesh with a different one). |

<p><img width="896" alt="The brush preview in the three colours of the Mode: green for Paint, red for Erase, orange for Replace" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/brush-colors.jpg" /></p>

## Recommended workflows

- **Carving a cave:** Brush Shape *Sphere*, Brush Mode *Material Only*, Mode *Erase*, hold `Ctrl + Shift` and drag to sweep out a tunnel.
- **Laying a stone path:** Brush Shape *Cube* with Size Z set to 1 (flat slab), Brush Mode *Material & Mesh*, material = stone, mesh = flagstone prop. `Ctrl + LMB` along the path.
- **Recoloring a finished building:** Brush Mode *Material Only*, Mode *Replace*, so the shape stays exactly as built and only the material changes.
- **Planting trees:** Brush Shape *Sphere* (small), Brush Mode *Mesh Only*, mesh = tree, scale and offset set in *Mesh Data Config*, apply one-by-one.

---

# Templates

The Template tool is for reusable, transform-aware structures from your world. Extract a region once into a structure template asset, then drop it back in anywhere (even in a different level), rotated or mirrored as needed. Templates are placed at block precision, not chunk-aligned, so the placement anchors on the exact block under your cursor.

## Toolkit layout

<p><img width="1500" alt="Template" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/template.png" /></p>

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Set **corner A** during extraction *or* place the template when placement is armed. |
| `Ctrl + RMB` | Set **corner B** during extraction. |
| `Ctrl + MouseWheel` | Adjust position offset (height). |

The toolkit knows whether you are in *extract* or *place* intent based on which panel you are interacting with, setting a corner arms extract mode, clicking **Arm Placement** in *Placement* switches intent to placement. Click the button again to disarm it, for example to mark a second region without placing anything.

## Workflow, extracting a region

1. With the tool active, hover the cursor over the first corner of the region and press `Ctrl + LMB`. A wireframe box appears showing corner A.
2. Move to the opposite corner (diagonal, any axis) and press `Ctrl + RMB`. The box now spans from A to B.
3. In the **Region Selection** panel you can fine-tune the corner coordinates numerically if you need exact bounds.
4. Open **Extraction**, type a name for the new asset, and click **Extract to New Asset**.
5. A new template asset is written to the Content Browser folder `/Game/ChunkTemplates`. Without a name it is called `Template_` followed by the two corners of the region. The blocks, meshes, and asset references inside the region are all captured.
6. The tool **auto-arms** the newly extracted template for placement, you can immediately start dropping copies without having to pick it from the asset browser.

<p><img width="896" alt="The level viewport with the Templates tool up: the green box of a marked region from corner A to corner B" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/template-region.png" /></p>

<p><img width="520" alt="The Templates tool with a marked region: Region Selection with the two corners, Extraction with the asset name and the button Extract to New Asset marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/template-extract-panel.png" /></p>

## Workflow, placing a template

1. In **Placement**, pick an existing template asset (or rely on auto-arm from a recent extract).
2. Click **Arm Placement**. The tool switches into placement mode and the preview actor shows the template footprint under your cursor.
3. Adjust **Transform** as needed:
   - **Rot X / Y / Z** in quarter turns, so 0, 1, 2, 3 mean 0°, 90°, 180°, 270°. These are turn counts, not degrees.
   - **Mirror X / Y / Z** checkboxes.
4. Move the cursor to the target anchor location, the preview updates in real time.
5. Press `Ctrl + LMB` to place.

<p><img width="896" alt="The level viewport with an armed template: its blocks drawn under the cursor inside the box of its footprint" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/template-place-preview.png" /></p>

You can keep placing as many copies as you like without re-arming. Change the transform in between placements to get rotated or mirrored variants from the same template.

## Preview Core

Placement preview uses the same system that drives the Brush preview, so what you see is a real voxelization of what you would commit, not an approximation. Enable or disable it from the Preview Core section and tweak its dimensions if the template is much larger than the default preview bounds.

---

# Height Map Bake

This tool samples a noise graph over a region you mark and writes the result out as a [Height Map](Height-Maps) asset, together with the texture it was cooked from. Baking replaces the cost of evaluating a graph with the cost of a memory read, and freezes the field: the map no longer changes when the graph does.

<p><img width="520" alt="The Height Map Bake tool before a graph is picked: the Noise To Bake field and nothing else" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/height-map-bake-empty.png" /></p>

There is a [second route to the same bake](Height-Maps#where-a-bake-is-started) from any noise field's own menu in the [WorldGen Config Window](WorldGen-Config-Window). **With a ChunkWorld in the level, use this tool**, because it reads *Base Block Size*, *Noise Scale* and the *Seed* off the generator instead of asking you to type them, and those numbers are what make a map land on the blocks it was taken from.

<p><img width="520" alt="The Height Map Bake tool with a graph picked and a region marked: the region in blocks and chunks, the live cost lines, Blocks Per Texel, Memory Budget with Fit, Shape, Plane, Preview In The World and Bake To Height Map" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/height-map-bake-panel.png" /></p>

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Set **corner A** on the hovered chunk. |
| `Ctrl + RMB` | Set **corner B** on the hovered chunk. |

## Workflow

1. **Pick a graph** in *Noise To Bake*. Until you do, the panel shows nothing else: the corner marking, the wire-box preview, and the *Region (chunk-grid)* section are all switched off, because there would be nothing to bake the marked region out of.
2. **Mark the region** with `Ctrl + LMB` and `Ctrl + RMB`, or type *Corner A (chunk)* and *Corner B (chunk)* directly. The region snaps to the chunk grid.
3. **Set the resolution.** *Blocks Per Texel* says how many world blocks one cell covers, so 1 is a cell per block and 4 is a quarter of the cells on each axis. The panel shows the resulting cell count and payload size live as you edit the region. You can also take the question from the other end: type a *Memory Budget (MB)*, press **Fit**, and the tool sets the finest *Blocks Per Texel* that stays under it.
4. **Pick *Shape***, plane or volume. *Storage* starts at 16 bit for both, [which element type to use](Height-Maps#which-element-type) says when 8 bit is the better pick.
5. **Bake To Height Map...** opens the shared [bake configurator](Height-Maps#the-bake-configurator) for the texture and asset settings, then Unreal's own save dialog.

## The world has to have run once

The region is marked on the chunk grid, and a chunk grid is a property of the LOD layers a generator builds when it starts. On a world that has never run, `Ctrl + LMB` and `Ctrl + RMB` do nothing and the typed corner fields have nothing to convert. The *Region (chunk-grid)* section says so above the corner controls.

Inside this tool the only thing that starts a generator is **Preview In The World**, so press that once and then mark the region. A generator that already runs works as well, the example generator Blueprints carry a **TryStartGen** button in their Details panel for that.

## Preview In The World

**Preview In The World** flies you through the picked graph on its own, so you can judge a field before committing it to a map. While it runs, the world's *Gen Only Test* slot holds the previewed graph, and your own value comes back when the preview ends or you leave the mode.

Three things are worth knowing while a preview runs:

- **Saving is safe, by any route.** The WorldGenDef on disk always holds your own value, whether you use the Config Window's *Save*, `Ctrl + S`, *Save All*, or an autosave. The Config Window says so when you save with a preview running, because the slot you see in it and the slot that lands in the file are briefly different things.
- **Pressing Play turns the preview off**, so the session generates from the world's own biomes. The panel says why afterwards. Press *Preview In The World* again to carry on.
- **The panel keeps a yellow line** for as long as the preview is on. Compiling the WorldGenDef Blueprint mid-preview is fine, the preview follows it. The line only turns red, with the values to retype, when the slot cannot be given back at all, which happens when the WorldGenDef is deleted, renamed, or reparented mid-preview.

Preview needs the **full ChunkWorld class**, because that is the only [generator variant](Generator-Variants) whose noise pipeline reads the *Gen Only Test* slot. On a level whose generator is one of the smaller variants the button is greyed out and the panel says which class it found. **Baking works on every variant**, because a bake never asks the world for a graph.

---

# Static Mesh Export

The Static Mesh Export tool bakes a region of a ChunkWorld into regular `UStaticMesh` assets. Mark a chunk-aligned region, press one button, and the marked terrain lands in your Content Browser as standard meshes, with materials, UVs, and collision already set up. That bridges the voxel generator to everything that speaks static mesh: DCC tools like Blender or ZBrush, asset packaging, and engine features the runtime voxel mesh cannot use, most notably **Nanite** and **Mesh Distance Fields**. The exported copy is a snapshot: it looks like the terrain, but it no longer terraforms, streams, or fragments.

<p><img width="520" alt="The Static Mesh Export tool: the target line in green, the region with its two corners, and the Export group with the estimate and the Export to Static Mesh button" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/static-mesh-export-panel.png" /></p>

## How it targets

A selected ChunkWorld actor always wins. Without a selection, the tool automatically targets the single ChunkWorld in the level. If the level holds several ChunkWorlds, select the one you want first. The panel shows **Target:** followed by the actor's name in green when a target is resolved, and a red hint when it is not.

Unlike the Brush, targeting does not depend on hit boxes or rendered geometry, so you can mark regions whose chunks have not generated yet. The generator itself has to have run once, because the chunk grid comes from its LOD layers.

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Set **corner A** on the hovered chunk. |
| `Ctrl + RMB` | Set **corner B** on the hovered chunk. |

The cursor projects onto whatever geometry it hits, with a fallback onto a horizontal plane at world-origin height when it hits nothing, so marking also works over empty space.

## Marking the region

The region is chunk-aligned: corners snap to the chunk grid, and the **Region (chunk-grid)** section lets you fine-tune both corners numerically when you need exact bounds. While hovering you see a yellow-orange preview box, the committed selection is drawn green, and a cyan grid on top of it shows how the region will be sliced into output tiles. **Clear Selection** resets both corners.

<p><img width="896" alt="The level viewport with the Static Mesh Export tool up: the marked region as a green box with the cyan grid of the tiles it will be cut into" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/export-region.png" /></p>

## Export settings

The **Export** section holds the settings, all of which persist between editor sessions:

- **Target Folder** (default `/Game/ChunkExports`): where the assets are created. Type a path or pick one via the "..." button.
- **Base Name** (default `ChunkExport`): the asset name. A single tile uses it as-is, multiple tiles get a suffix with the tile's chunk-grid origin (`ChunkExport_0_4_0`).
- **Chunks / Tile** (default `1`, up to 64): edge length of one output tile in chunks. The region is sliced into tiles of this size and each tile becomes one asset, so the default `1` gives you one asset per chunk. Raise it to bundle larger pieces into a single mesh.
- **UV Tiles / Block** (default `1.0`): density of the box-projected UV channel, in texture tiles per block edge.
- **Enable Nanite** (default off): enables Nanite on the produced assets. Best paired with ChunkSmooth geometry. The panel warns when the source is a low-poly block shape that Nanite handles poorly.
- **Export Collision** (default off): copies the chunk's already-computed collision bodies into the asset (greedy-merged boxes for block shapes, convex pieces for smooth terrain), so the export skips a fresh physics cook.
- **Auto-Generate Missing** (default on): generates not-yet-generated chunks in the region before exporting instead of aborting. See [below](#auto-generating-missing-chunks). It is greyed out while no world is running, because there would be nothing to generate with.
- **Flip Faces** (default off): reverses the triangle winding in case exported faces come out inside-out in your target setup.

<p><img width="520" alt="The Export group of the Static Mesh Export tool with its eight settings: Target Folder, Base Name, Chunks / Tile, UV Tiles / Block, Enable Nanite, Export Collision, Auto-Generate Missing and Flip Faces" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/export-settings.png" /></p>

Below the settings, a live estimate shows the tile count and the projected triangle, collision-primitive, and memory totals for the current region (values with `~` are extrapolated for very large regions). Yellow warnings appear when a tile would exceed a healthy collision-primitive count, when Nanite meets non-smooth geometry, or when parts of the region lie outside what the generator can reach.

**Export to Static Mesh** starts the export and reports progress in a modal dialog.

## What the export produces

One `UStaticMesh` asset per tile, each containing a single LOD. Vertices are welded across chunk borders, UVs are box-projected along the dominant axis of each face, and polygons are grouped into one material slot per resolved material. Empty tiles are skipped rather than written as empty assets. When the export finishes, the Content Browser jumps to the new assets.

<p><img width="896" alt="What one export of a region of 2 x 2 x 2 chunks leaves in the target folder: one static mesh per tile, named by the chunk-grid position of the tile, with the one empty tile left out" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/exported-meshes.png" /></p>

Which materials the slots carry depends on the layer's rendering mode:

- A layer with normal per-block materials keeps the material assets you assigned, one slot per material.
- A [Multi-Material](Multi-Material-and-Seamless-Material-Blending) layer collapses each material group into a single slot carrying the group's master material (see [Limitations](#limitations)).
- A [Simple Material](LOD-and-View-Range#use-simple-material) layer gets savable color instances, built from the **Simplified Base Material** and each material's **Simplified Color**, one slot per distinct color.

The assets are created **unsaved**, finish with *Save All* (`Ctrl + Shift + S`).

Export into a folder that holds no earlier export of the same region. Where a name is already taken, Unreal gives the new asset the next free number at the end of its name, and for a tile that number is its Z position in the chunk grid. A second export of the same region then leaves `ChunkExport_13_-9_6` next to `ChunkExport_13_-9_4`, both holding the tile at Z `4`. Delete the old assets first or pick another **Target Folder** or **Base Name**.

Geometry is read from the [Poly Cache](Save-and-Cache-System#poly-cache) rather than re-meshed, each chunk from the finest LOD layer that holds valid geometry for it. If you have disabled **Poly Cache Enabled** on the actor, the tool temporarily enables it for the export (it reads from the world's [save data](Save-and-Cache-System), so the world needs a Save Target) and restores your setting afterwards.

## Auto-generating missing chunks

If parts of the region have never been generated and **Auto-Generate Missing** is on, the tool spawns a small fleet of temporary walkers that "fly through" the missing area, let the running generator fill it in, and exports once everything is ready. This needs the generator to be running, so start it before exporting an ungenerated region. Generation that stalls times out (60 seconds without progress, 10 minutes overall) and exports what is finished, with a note telling you to visit the remainder and re-export.

## Limitations

- **Voxel terrain only.** Placed mesh instances (trees, props, [Instanced Static Mesh](Instanced-Static-Mesh-Support) decoration) are not part of the export. You get the terrain surface and its collision.
- **Multi-Material blending does not survive the export.** The seamless blend reads packed per-vertex data that a standard static mesh does not carry, so the group master material assigned to the exported slot may not render correctly. The export warns when this applies, plan on assigning a conventional material to the exported mesh.
- **Templates are baked in.** Structures placed through the [template system](Structure-Templates) export as ordinary terrain, they are not separable assets afterwards.
- **Collision-heavy tiles.** Thousands of collision primitives in a single asset make Unreal's physics interaction and Details Panel crawl. When the warning appears, lower **Chunks / Tile** or disable **Export Collision**.

---

# Debug Stats

A read-only live monitor for runtime metrics of any ChunkWorld in the scene. Useful when you are tuning cache size, thread count, or investigating per-layer cost in a complex world.

## How it targets

You do **not** click a ChunkWorld to select it. Simply hover the mouse over a ChunkWorld actor in the viewport, the panel automatically switches its target to whichever ChunkWorld is under the cursor. Move off it and the last target remains displayed until you hover another.

This makes A/B comparison trivial: sweep the mouse between two ChunkWorlds and watch the numbers swap.

## What the panel shows

All values update live at editor tick rate.

- **Target World**: name of the currently-monitored ChunkWorld actor.
- **Per-Layer Statistics** for each LOD layer in the world:
  - Chunks, polygons, vertices and mesh instances, each as *loaded* and *active*.
  - The same four counts again for the **Shadows** group (chunks that cast shadows) and the **Collision** group (chunks that have collision).
  - **Materials**: how many chunks use each material.
  - **Collision Profiles**: every profile and collision mode in use on the layer, with its chunk count.
- **Total Statistics**: the same groups summed across all layers.
- **Cache Statistics** per cache:
  - Reads and writes.
  - Data and total memory in MB, with the number of files and arenas in memory.
- **Thread Statistics**
  - Thread counts for **Primary**, **Secondary** and **File**.
  - Open chunk tasks per layer.
  - Pending queues for collision and render, each with the number of terraform updates among them.
  - The current View Range Factor.

<p><img width="420" alt="The Debug Stats tool with its target world and the four sections Per-Layer Statistics, Total Statistics, Cache Statistics and Thread Statistics, the last two open" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Editor-Modes/debug-stats-panel.png" /></p>

See the dedicated [Debug Stats](Debug-Stats) page for a field-by-field walk-through.

---

# Templates as assets

Every template extracted by the Template tool becomes a regular asset in your Content Browser, just like a Static Mesh or Material. A few practical implications worth knowing:

- **Share templates across projects.** Asset references inside templates are soft, so you can save a folder of templates alongside shared assets and reuse them in any world that has those assets.
- **Cross-world placement.** If world B's material table has the needed materials but in a different order, the template auto-remaps the indices for you. A block whose asset world B does not have is placed as air, and the placement report counts those blocks.
- **Version control friendly.** A template is a single asset file, you can branch, diff, and review them like any other asset.

---

## Where to go next

- **Configuring chunk shapes and materials**: [LOD and View Range](LOD-and-View-Range) for the per-layer geometry, [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) for the brush palette source.
- **What a baked height map is and how to read one**: [Height Maps](Height-Maps).
- **Runtime equivalents**: [Terraforming](Terraforming), the same edits but from Blueprint at runtime.
- **Performance monitoring**: [Debug Stats](Debug-Stats), what the Debug Stats tool displays, in detail.
- **Custom shaders for voxels**: [Material Tools](Material-Tools), the material expressions that make the painted materials look right.
- **Where the exporter reads its geometry from**: [Save and Cache System, Poly Cache](Save-and-Cache-System#poly-cache).
- **The world generator itself**: [World Generator](World-Generator), the actor these tools operate on.

If you only use the tools as shipped, ignore the internals and have fun sculpting.
