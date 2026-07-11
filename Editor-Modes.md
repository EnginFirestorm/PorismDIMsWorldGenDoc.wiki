# Editor Modes

The plugin ships four **editor modes** that plug into Unreal's standard mode framework. Each one is a dedicated tool that takes over the viewport so you can interact with a ChunkWorld directly in the editor, sculpt voxels, extract and replay regions, monitor live runtime statistics, or bake terrain into static meshes.

All four are activated the same way: open the **Mode selector** in the top-left of the level editor viewport and pick the mode you want. Once a mode is active, its toolkit panel appears in the left-hand panel (where Landscape, Foliage, and similar tools would normally be).

| Mode | Mode ID | What it is for |
|------|---------|----------------|
| ChunkWorld Brush (Modular) | `EM_ChunkWorldBrushModular` | Paint, erase, and replace voxels and meshes interactively. |
| Template Tool (Modular) | `EM_ChunkWorldTemplateModular` | Extract voxel regions into reusable assets and place them back. |
| ChunkWorld Debug Stats | `EM_ChunkWorldDebugStats` | Live read-out of cache, threading, and layer stats for any hovered ChunkWorld. |
| Static Mesh Export | `EM_ChunkWorldExport` | Bake a marked region into standard `UStaticMesh` assets. |

---

# ChunkWorld Brush (Modular)

The Brush mode is the primary sculpting tool. It turns the viewport into a direct-manipulation workspace where you hover over a ChunkWorld, see a live preview of the brush footprint, and apply material/mesh changes with a single click.

**Mode ID:** `EM_ChunkWorldBrushModular`
**Activation:** Mode selector → *ChunkWorld Brush (Modular)*.

## Toolkit layout

When the mode is active, the left panel shows a toolkit with four stacked regions:

<img width="1500" alt="Brush" src="https://github.com/user-attachments/assets/2682dfcb-60a4-4ed8-a13b-c60441279953" />

Each settings section is collapsible, collapse the ones you are not currently touching to keep the panel compact.

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Apply brush at the current cursor position. |
| `Ctrl + RMB` | Copy the material (and/or mesh, depending on mode) from the block under the cursor into the active selection slot. |
| `Ctrl + Shift` (held) | Continuous brush, applies at a fixed rate (5 applications / second) while held. |
| `Shift + MouseWheel` | Adjust brush size. |
| `Ctrl + MouseWheel` | Adjust scroll offset (vertical height of the brush relative to the hovered surface). |

The *Control Hints* panel at the bottom of the toolkit always shows these bindings, so you do not need to memorize them.

## Brush Shape

Pick the volumetric shape the brush will carve out on every application.

| Shape | Notes |
|-------|-------|
| Sphere | Default. Smooth rounded footprint, good for organic terrain. |
| Cube | Axis-aligned box. Cube shapes expose **per-axis X/Y/Z size** so you can flatten the brush into a slab. Use for floors, walls, and rectangular rooms. |
| Cylinder | Vertical cylinder. Great for pillars, mine shafts, wells. |
| Cone | Tapered cone. Good for spires, hats, trees' upper crowns. |
| Octahedron | Diamond shape. Less common but useful for crystalline or faceted looks. |

Size is adjusted live with `Shift + MouseWheel`. For **Cube** you can switch to per-axis mode and dial X/Y/Z independently.

## Brush Mode

Controls what the brush actually writes. The toolkit auto-hides the *Mesh Selection* and *Mesh Data Config* sections when you pick *Material Only*, and hides *Material Selection* when you pick *Mesh Only*, so the panel always matches your current mode.

| Mode | What it does | When to use |
|------|--------------|-------------|
| **Material Only** | Paints (or erases) voxel material IDs. No meshes are touched. | Bulk terrain reshaping, color painting, repainting an existing region with a new material. |
| **Mesh Only** | Places (or removes) mesh instances. Voxels are untouched. | Decorating finished terrain with rocks, props, foliage, architectural pieces. |
| **Material & Mesh** | Both at once, writes the selected material into the voxel and drops the selected mesh at the same location. | Compound building blocks (for example a "wooden plank" voxel that always carries the plank mesh). |

Erasing is achieved by applying an *empty* (air) material and/or no mesh, the operation logic handles the three-way paint / erase / replace decision based on the current selection.

## Material Selection

A standard Unreal asset-picker for the material you are currently painting. Two useful shortcuts:

- **Eyedropper via `Ctrl + RMB`**: point at an existing block and right-click to copy its material into the slot. This is the fastest way to match what is already in the world.
- The picker filters to materials that the target ChunkWorld already knows about (see [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list)). Materials outside the set will not be selectable.

## Mesh Selection

Asset-picker for a Static Mesh to place when in *Mesh Only* or *Material & Mesh* mode. A toggle reveals the **Mesh Data Config** section for advanced placement.

### Mesh Data Config

Per-instance placement offsets applied *on top of* the snapped voxel position:

- **Position Offset**: local XYZ offset in Unreal units.
- **Rotation Offset**: pitch/yaw/roll offset in degrees.
- **Scale Offset**: per-axis scale multiplier.

Use this for placing meshes that do not sit neatly on a voxel center, for example, a doorway mesh that should hang between two blocks.

## Scroll Offset

Moves the effective brush height up or down relative to the surface under the cursor.

- Adjust live with `Ctrl + MouseWheel`.
- Toggle **Snap to surface** to re-zero the offset whenever you hover over a new face.

Use this when you need to paint in the air above terrain (for example, tree canopies) or carve below the visible surface without moving the camera.

## Live preview

As you move the cursor with the mode active, a **preview actor** is spawned on the fly showing exactly what the next `Ctrl + LMB` will produce, same shape, same material, same mesh, same offsets. The preview is destroyed when the mode exits.

The **wireframe visualization** draws a colored outline around the affected voxels:

| Color | Meaning |
|--------|---------|
| Green | Paint (adding material where there was none, or adding a mesh). |
| Red | Erase (removing material or mesh). |
| Orange | Replace (overwriting existing material/mesh with a different one). |

## Recommended workflows

- **Carving a cave:** Brush Shape *Sphere*, Brush Mode *Material Only*, select the "air" / empty material, hold `Ctrl + Shift` and drag to sweep out a tunnel.
- **Laying a stone path:** Brush Shape *Cube* with Y set to 1 (flat slab), Brush Mode *Material & Mesh*, material = stone, mesh = flagstone prop. `Ctrl + LMB` along the path.
- **Planting trees:** Brush Shape *Sphere* (small), Brush Mode *Mesh Only*, mesh = tree, Mesh Data Config scale offset randomized, apply one-by-one.

---

# Template Tool (Modular)

The Template Tool is for reusable, transform-aware structures from your world. Extract a region once into a structure template asset, then drop it back in anywhere (even in a different level), rotated or mirrored as needed. Templates are placed at block precision, not chunk-aligned, so the placement anchors on the exact block under your cursor.

**Mode ID:** `EM_ChunkWorldTemplateModular`
**Activation:** Mode selector → *Template Tool (Modular)*.

## Toolkit layout

<img width="1500" alt="Template" src="https://github.com/user-attachments/assets/a43a292e-e28e-459e-b0c9-fd15e04cdaa1" />

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Set **corner A** during extraction *or* place the template when placement is armed. |
| `Ctrl + RMB` | Set **corner B** during extraction. |
| `Ctrl + MouseWheel` | Adjust scroll offset (height). |

The toolkit knows whether you are in *extract* or *place* intent based on which panel you are interacting with, setting a corner arms extract mode, clicking Arm in *Template Place* switches intent to placement.

## Workflow, extracting a region

1. With the tool active, hover the cursor over the first corner of the region and press `Ctrl + LMB`. A wireframe box appears showing corner A.
2. Move to the opposite corner (diagonal, any axis) and press `Ctrl + RMB`. The box now spans from A to B.
3. In the **Region Selection** panel you can fine-tune the corner coordinates numerically if you need exact bounds.
4. Open **Template Extract**, type a name for the new asset, and click **Extract**.
5. A new template asset is written to the Content Browser at the configured path. The blocks, meshes, and asset references inside the region are all captured.
6. The tool **auto-arms** the newly extracted template for placement, you can immediately start dropping copies without having to pick it from the asset browser.

## Workflow, placing a template

1. In **Template Place**, pick an existing template asset (or rely on auto-arm from a recent extract).
2. Click **Arm**. The tool switches into placement mode and the preview actor shows the template footprint under your cursor.
3. Adjust **Transform** as needed:
   - **Rotation X / Y / Z** in 90° steps (0, 90, 180, 270).
   - **Mirror X / Y / Z** checkboxes.
4. Move the cursor to the target anchor location, the preview updates in real time.
5. Press `Ctrl + LMB` to place.

You can keep placing as many copies as you like without re-arming. Change the transform in between placements to get rotated or mirrored variants from the same template.

## Preview Core

Placement preview uses the same system that drives the Brush preview, so what you see is a real voxelization of what you would commit, not an approximation. Enable or disable it from the Preview Core section and tweak its dimensions if the template is much larger than the default preview bounds.

---

# ChunkWorld Debug Stats

A read-only live monitor for runtime metrics of any ChunkWorld in the scene. Useful when you are tuning cache size, thread count, or investigating per-layer cost in a complex world.

**Mode ID:** `EM_ChunkWorldDebugStats`
**Activation:** Mode selector → *ChunkWorld Debug Stats*.

## How it targets

You do **not** click a ChunkWorld to select it. Simply hover the mouse over a ChunkWorld actor in the viewport, the toolkit automatically switches its target to whichever ChunkWorld is under the cursor. Move off it and the last target remains displayed until you hover another.

This makes A/B comparison trivial: sweep the mouse between two ChunkWorlds and watch the numbers swap.

## What the toolkit shows

All values update live at editor tick rate.

- **Target**: name of the currently-monitored ChunkWorld actor.
- **Cache stats**
  - Size (entries / memory footprint).
  - Hit / miss rate.
- **Thread stats**
  - Number of active worker threads.
  - Queue depth (pending generation tasks).
- **Per-layer (LOD) breakdown** for each LOD layer in the world:
  - Block count.
  - Polygon count.
  - Vertex count.
  - Mesh instance count.
  - Sub-breakdowns for instances that cast shadows, and for instances that have collision.
- **Total aggregate** across all layers.

See the dedicated [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) page for a field-by-field walk-through.

---

# Static Mesh Export

The Static Mesh Export mode bakes a region of a ChunkWorld into regular `UStaticMesh` assets. Mark a chunk-aligned region, press one button, and the marked terrain lands in your Content Browser as standard meshes, with materials, UVs, and collision already set up. That bridges the voxel generator to everything that speaks static mesh: DCC tools like Blender or ZBrush, asset packaging, and engine features the runtime voxel mesh cannot use, most notably **Nanite** and **Mesh Distance Fields**. The exported copy is a snapshot: it looks like the terrain, but it no longer terraforms, streams, or fragments.

**Mode ID:** `EM_ChunkWorldExport`
**Activation:** Mode selector → *Static Mesh Export*.

![TODO: Screenshot of the Static Mesh Export toolkit with a marked region (green box) and the cyan tile grid visible in the viewport.]()

## How it targets

A selected ChunkWorld actor always wins. Without a selection, the mode automatically targets the single ChunkWorld in the level. If the level holds several ChunkWorlds, select the one you want first. The toolkit shows **Target: <name>** in green when a target is resolved, and a red hint when it is not.

Unlike the Brush, targeting does not depend on hit boxes or rendered geometry, so you can mark regions of a world that has not generated yet.

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Set **corner A** on the hovered chunk. |
| `Ctrl + RMB` | Set **corner B** on the hovered chunk. |

The cursor projects onto whatever geometry it hits, with a fallback onto a horizontal plane at world-origin height when it hits nothing, so marking also works over empty space.

## Marking the region

The region is chunk-aligned: corners snap to the chunk grid, and the **Region (chunk-grid)** section lets you fine-tune both corners numerically when you need exact bounds. While hovering you see a yellow-orange preview box, the committed selection is drawn green, and a cyan grid on top of it shows how the region will be sliced into output tiles. **Clear Selection** resets both corners.

## Export settings

The **Export** section holds the settings, all of which persist between editor sessions:

- **Target Folder** (default `/Game/ChunkExports`): where the assets are created. Type a path or pick one via the "..." button.
- **Base Name** (default `ChunkExport`): the asset name. A single tile uses it as-is, multiple tiles get a suffix with the tile's chunk-grid origin (`ChunkExport_0_4_0`).
- **Chunks / Tile** (default `1`, up to 64): edge length of one output tile in chunks. The region is sliced into tiles of this size and each tile becomes one asset, so the default `1` gives you one asset per chunk. Raise it to bundle larger pieces into a single mesh.
- **UV Tiles / Block** (default `1.0`): density of the box-projected UV channel, in texture tiles per block edge.
- **Enable Nanite** (default off): enables Nanite on the produced assets. Best paired with ChunkSmooth geometry. The toolkit warns when the source is a low-poly block shape that Nanite handles poorly.
- **Export Collision** (default off): copies the chunk's already-computed collision bodies into the asset (greedy-merged boxes for block shapes, convex pieces for smooth terrain), so the export skips a fresh physics cook.
- **Auto-Generate Missing** (default on): generates not-yet-generated chunks in the region before exporting instead of aborting. See [below](#auto-generating-missing-chunks).
- **Flip Faces** (default off): reverses the triangle winding in case exported faces come out inside-out in your target setup.

Below the settings, a live estimate shows the tile count and the projected triangle, collision-primitive, and memory totals for the current region (values with `~` are extrapolated for very large regions). Yellow warnings appear when a tile would exceed a healthy collision-primitive count, when Nanite meets non-smooth geometry, or when parts of the region lie outside what the generator can reach.

**Export to Static Mesh** starts the export and reports progress in a modal dialog.

## What the export produces

One `UStaticMesh` asset per tile, each containing a single LOD. Vertices are welded across chunk borders, UVs are box-projected along the dominant axis of each face, and polygons are grouped into one material slot per resolved material. Empty tiles are skipped rather than written as empty assets. When the export finishes, the Content Browser jumps to the new assets.

Which materials the slots carry depends on the layer's rendering mode:

- A layer with normal per-block materials keeps the material assets you assigned, one slot per material.
- A [Multi-Material](Multi-Material-and-Seamless-Material-Blending) layer collapses each material group into a single slot carrying the group's master material (see [Limitations](#limitations)).
- A [Simple Material](LOD-and-View-Range#use-simple-material) layer gets savable color instances, built from the **Simplified Base Material** and each material's **Simplified Color**, one slot per distinct color.

The assets are created **unsaved**, finish with *Save All* (`Ctrl + Shift + S`).

Geometry is read from the [Poly Cache](Save-and-Cache-System#poly-cache) rather than re-meshed, each chunk from the finest LOD layer that holds valid geometry for it. If you have disabled **Poly Cache Enabled** on the actor, the mode temporarily enables it for the export (a configured cache folder is required) and restores your setting afterwards.

## Auto-generating missing chunks

If parts of the region have never been generated and **Auto-Generate Missing** is on, the mode spawns a small fleet of temporary walkers that "fly through" the missing area, let the running generator fill it in, and exports once everything is ready. This needs the generator to be running, so start it before exporting an ungenerated region. Generation that stalls times out (60 seconds without progress, 10 minutes overall) and exports what is finished, with a note telling you to visit the remainder and re-export.

## Limitations

- **Voxel terrain only.** Placed mesh instances (trees, props, [Instanced Static Mesh](Instanced-Static-Mesh-Support) decoration) are not part of the export. You get the terrain surface and its collision.
- **Multi-Material blending does not survive the export.** The seamless blend reads packed per-vertex data that a standard static mesh does not carry, so the group master material assigned to the exported slot may not render correctly. The export warns when this applies, plan on assigning a conventional material to the exported mesh.
- **Templates are baked in.** Structures placed through the [template system](Structure-Templates) export as ordinary terrain, they are not separable assets afterwards.
- **Collision-heavy tiles.** Thousands of collision primitives in a single asset make Unreal's physics interaction and Details Panel crawl. When the warning appears, lower **Chunks / Tile** or disable **Export Collision**.

---

# Templates as assets

Every template extracted by the Template Tool becomes a regular asset in your Content Browser, just like a Static Mesh or Material. A few practical implications worth knowing:

- **Share templates across projects.** Asset references inside templates are soft, so you can save a folder of templates alongside shared assets and reuse them in any world that has those assets.
- **Cross-world placement.** If world B's material table has the needed materials but in a different order, the template auto-remaps the indices for you. If assets are outright missing, the placement report tells you which ones.
- **Version control friendly.** A template is a single asset file, you can branch, diff, and review them like any other asset.

---

## Where to go next

- **Configuring chunk shapes and materials**: [LOD and View Range](LOD-and-View-Range) for the per-layer geometry, [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) for the brush palette source.
- **Runtime equivalents**: [Terraforming](Terraforming), the same edits but from Blueprint at runtime.
- **Performance monitoring**: [Debug Stats](Debug-Stats), what the Debug Stats mode displays, in detail.
- **Custom shaders for voxels**: [Material Tools](Material-Tools), the material expressions that make the painted materials look right.
- **Where the exporter reads its geometry from**: [Save and Cache System, Poly Cache](Save-and-Cache-System#poly-cache).
- **The world generator itself**: [World Generator](World-Generator), the actor the editor modes operate on.

If you only use the tools as shipped, ignore the internals and have fun sculpting.
