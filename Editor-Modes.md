# Editor Modes

The plugin ships three **editor modes** that plug into Unreal's standard mode framework. Each one is a dedicated tool that takes over the viewport so you can interact with a ChunkWorld directly in the editor — sculpt voxels, extract and replay regions, or monitor live runtime statistics.

All three are activated the same way: open the **Mode selector** in the top-left of the level editor viewport and pick the mode you want. Once a mode is active, its toolkit panel appears in the left-hand panel (where Landscape, Foliage, and similar tools would normally be).

| Mode | Mode ID | What it is for |
|------|---------|----------------|
| ChunkWorld Brush (Modular) | `EM_ChunkWorldBrushModular` | Paint, erase, and replace voxels/meshes interactively. |
| Template Tool (Modular) | `EM_ChunkWorldTemplateModular` | Extract voxel regions into reusable assets and place them back. |
| ChunkWorld Debug Stats | `EM_ChunkWorldDebugStats` | Live read-out of cache, threading, and layer stats for any hovered ChunkWorld. |

All three modes are built on a **modular architecture** — they share foundational modules such as hover detection, input state tracking, scroll-offset handling, and preview-core management, and layer their own feature modules on top. You do not need to know anything about the modules to use the tools, but the architecture is described briefly at the bottom of the page for anyone who wants to extend the system.

Related pages:

- [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator)
- [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming)
- [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats)
- [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools)

---

# ChunkWorld Brush (Modular)

The Brush mode is the primary sculpting tool. It turns the viewport into a direct-manipulation workspace where you hover over a ChunkWorld, see a live preview of the brush footprint, and apply material/mesh changes with a single click.

**Mode ID:** `EM_ChunkWorldBrushModular`
**Activation:** Mode selector → *ChunkWorld Brush (Modular)*.

## Toolkit layout

When the mode is active, the left panel shows a toolkit with four stacked regions:

```
+------------------------------------------+
| Tool Header      — ChunkWorld Brush      |
+------------------------------------------+
| Tool Settings (collapsible sections):    |
|   - Brush Shape                          |
|   - Brush Mode                           |
|   - Material Selection                   |
|   - Mesh Selection                       |
|   - Mesh Data Config                     |
|   - Scroll Offset                        |
+------------------------------------------+
| Tool Controls (action buttons, feedback) |
+------------------------------------------+
| Control Hints (keyboard/mouse shortcuts) |
+------------------------------------------+
```

Each settings section is collapsible — collapse the ones you are not currently touching to keep the panel compact.

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Apply brush at the current cursor position. |
| `Ctrl + RMB` | Copy the material (and/or mesh, depending on mode) from the block under the cursor into the active selection slot. |
| `Ctrl + Shift` (held) | Continuous brush — applies at a fixed rate (5 applications / second) while held. |
| `Shift + MouseWheel` | Adjust brush size. |
| `Ctrl + MouseWheel` | Adjust scroll offset (vertical height of the brush relative to the hovered surface). |

The *Control Hints* panel at the bottom of the toolkit always shows these bindings so you do not need to memorise them.

## Brush Shape

Pick the volumetric shape the brush will carve out on every application.

| Shape | Notes |
|-------|-------|
| Sphere | Default. Smooth rounded footprint — good for organic terrain. |
| Cube | Axis-aligned box. Cube shapes expose **per-axis X/Y/Z size** so you can flatten the brush into a slab. Use for floors, walls, and rectangular rooms. |
| Cylinder | Vertical cylinder. Great for pillars, mine shafts, wells. |
| Cone | Tapered cone. Good for spires, hats, trees' upper crowns. |
| Octahedron | Diamond shape. Less common but useful for crystalline or faceted looks. |

Size is adjusted live with `Shift + MouseWheel`. For **Cube** you can switch to per-axis mode and dial X/Y/Z independently.

## Brush Mode

Controls what the brush actually writes. The toolkit auto-hides the *Mesh Selection* and *Mesh Data Config* sections when you pick *Material Only*, and hides *Material Selection* when you pick *Mesh Only*, so the panel always matches your current mode.

| Mode | What it does | When to use |
|------|--------------|-------------|
| **Material Only** | Paints (or erases) voxel material IDs. No meshes are touched. | Bulk terrain reshaping, colour painting, repainting an existing region with a new material. |
| **Mesh Only** | Places (or removes) mesh instances. Voxels are untouched. | Decorating finished terrain with rocks, props, foliage, architectural pieces. |
| **Material & Mesh** | Both at once — writes the selected material into the voxel and drops the selected mesh at the same location. | Compound building blocks (for example a "wooden plank" voxel that always carries the plank mesh). |

Erasing is achieved by applying an *empty* (air) material and/or no mesh — the Operation module handles the three-way paint / erase / replace logic based on the current selection.

## Material Selection

A standard Unreal asset-picker for the material you are currently painting. Two useful shortcuts:

- **Eyedropper via `Ctrl + RMB`** — point at an existing block and right-click to copy its material into the slot. This is the fastest way to match what is already in the world.
- The picker filters to materials that the target ChunkWorld already knows about (see [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)). Materials outside the set will not be selectable.

## Mesh Selection

Asset-picker for a Static Mesh to place when in *Mesh Only* or *Material & Mesh* mode. A toggle reveals the **Mesh Data Config** section for advanced placement.

### Mesh Data Config

Per-instance placement offsets applied *on top of* the snapped voxel position:

- **Position Offset** — local XYZ offset in Unreal units.
- **Rotation Offset** — pitch/yaw/roll offset in degrees.
- **Scale Offset** — per-axis scale multiplier.

Use this for placing meshes that do not sit neatly on a voxel centre — for example, a doorway mesh that should hang between two blocks.

## Scroll Offset

Moves the effective brush height up or down relative to the surface under the cursor.

- Adjust live with `Ctrl + MouseWheel`.
- Toggle **Snap to surface** to re-zero the offset whenever you hover over a new face.

Use this when you need to paint in the air above terrain (for example, tree canopies) or carve below the visible surface without moving the camera.

## Live preview

As you move the cursor with the mode active, a **preview actor** is spawned on the fly showing exactly what the next `Ctrl + LMB` will produce — same shape, same material, same mesh, same offsets. The preview is a throwaway ChunkWorldCore actor managed by the shared PreviewCore module; it is destroyed when the mode exits.

The **wireframe visualization** draws a coloured outline around the affected voxels:

| Colour | Meaning |
|--------|---------|
| Green | Paint (adding material where there was none, or adding a mesh). |
| Red | Erase (removing material or mesh). |
| Orange | Replace (overwriting existing material/mesh with a different one). |

## Recommended workflows

- **Carving a cave:** Brush Shape *Sphere*, Brush Mode *Material Only*, select the "air" / empty material, hold `Ctrl + Shift` and drag to sweep out a tunnel.
- **Laying a stone path:** Brush Shape *Cube* with Y set to 1 (flat slab), Brush Mode *Material & Mesh*, material = stone, mesh = flagstone prop. `Ctrl + LMB` along the path.
- **Planting trees:** Brush Shape *Sphere* (small), Brush Mode *Mesh Only*, mesh = tree, Mesh Data Config scale offset randomised, apply one-by-one.

---

# Template Tool (Modular)

The Template Tool is for reusable, transform-aware chunks of world. Extract a region once into a `UChunkStructureTemplate` asset, then drop it back in anywhere (even in a different level), rotated or mirrored as needed.

**Mode ID:** `EM_ChunkWorldTemplateModular`
**Activation:** Mode selector → *Template Tool (Modular)*.

## Toolkit layout

```
+------------------------------------------+
| Tool Header      — Template Tool         |
+------------------------------------------+
| Tool Settings:                           |
|   - Region Selection (corner A / B)      |
|   - Template Extract                     |
|   - Template Place                       |
|   - Transform (rotation / mirror)        |
|   - Preview Core                         |
+------------------------------------------+
| Tool Controls (placement buttons)        |
+------------------------------------------+
| Control Hints                            |
+------------------------------------------+
```

## Keyboard and mouse bindings

| Binding | Action |
|---------|--------|
| `Ctrl + LMB` | Set **corner A** during extraction *or* place the template when placement is armed. |
| `Ctrl + RMB` | Set **corner B** during extraction. |
| `Ctrl + MouseWheel` | Adjust scroll offset (height). |

The toolkit knows whether you are in *extract* or *place* intent based on which panel you are interacting with — setting a corner arms extract mode, clicking Arm in *Template Place* switches intent to placement.

## Workflow — extracting a region

1. With the tool active, hover the cursor over the first corner of the region and press `Ctrl + LMB`. A wireframe box appears showing corner A.
2. Move to the opposite corner (diagonal, any axis) and press `Ctrl + RMB`. The box now spans from A to B.
3. In the **Region Selection** panel you can fine-tune the corner coordinates numerically if you need exact bounds.
4. Open **Template Extract**, type a name for the new asset, and click **Extract**.
5. A new `.uasset` of type `UChunkStructureTemplate` is written to the Content Browser at the configured path. The blocks, meshes, and asset references inside the region are all captured.
6. The tool **auto-arms** the newly extracted template for placement — you can immediately start dropping copies without having to pick it from the asset browser.

## Workflow — placing a template

1. In **Template Place**, pick an existing `UChunkStructureTemplate` asset (or rely on auto-arm from a recent extract).
2. Click **Arm**. The tool switches into placement mode and the preview actor shows the template footprint under your cursor.
3. Adjust **Transform** as needed:
   - **Rotation X / Y / Z** in 90° steps (0, 90, 180, 270).
   - **Mirror X / Y / Z** checkboxes.
4. Move the cursor to the target anchor location — the preview updates in real time.
5. Press `Ctrl + LMB` to place.

You can keep placing as many copies as you like without re-arming. Change the transform in between placements to get rotated / mirrored variants from the same template.

## Preview Core

Placement preview uses the shared PreviewCore module — the same system that drives the Brush preview — so what you see is a real voxelisation of what you would commit, not an approximation. Enable/disable it from the Preview Core section and tweak its dimensions if the template is much larger than the default preview bounds.

---

# ChunkWorld Debug Stats

A read-only live monitor for runtime metrics of any ChunkWorld in the scene. Useful when you are tuning cache size, thread count, or investigating per-layer cost in a complex world.

**Mode ID:** `EM_ChunkWorldDebugStats`
**Activation:** Mode selector → *ChunkWorld Debug Stats*.

## How it targets

You do **not** click a ChunkWorld to select it. Simply hover the mouse over a ChunkWorld actor in the viewport — the toolkit automatically switches its target to whichever ChunkWorld is under the cursor. Move off it and the last target remains displayed until you hover another.

This makes A/B comparison trivial: sweep the mouse between two ChunkWorlds and watch the numbers swap.

## What the toolkit shows

All values update live at editor tick rate.

- **Target** — name of the currently-monitored ChunkWorld actor.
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

# The `UChunkStructureTemplate` asset

Every template you extract is a `UChunkStructureTemplate`. These assets are **world-agnostic** — you can extract from world A and place into world B, provided B has the required materials / meshes (or auto-remapping succeeds against B's tables).

## Stored data

| Field | Type | Purpose |
|-------|------|---------|
| `SizeInBlocks` | `FIntVector` | Bounding box in block units. |
| `Blocks` | `TArray<FBlockTemplateEntry>` | Relative block positions + material indices (into `MaterialRefMap`). |
| `Meshes` | `TArray<FMeshTemplateEntry>` | Relative mesh positions + a per-instance `FMeshData`. |
| `MaterialRefMap` | `TArray<TSoftObjectPtr<UMaterialInterface>>` | Material assets referenced by the template, indexed by template-local material IDs. |
| `MeshRefMap` | `TArray<TSoftObjectPtr<UStaticMesh>>` | Mesh assets referenced by the template, indexed by template-local mesh IDs. |

## Key API

If you want to drive templates from code:

- `CaptureMappingFromWorld(World)` — build `MaterialRefMap` / `MeshRefMap` from a source world's asset tables. Called automatically by the editor mode during extraction.
- `IsMappingCompatibleWithWorld(World)` — returns `true` if every soft reference in the template resolves to an entry in the target world's tables.
- `ValidateAndRemapForWorld(World, OutReport) -> int32` — validates the mapping and auto-remaps internal IDs to match the target world. Returns the number of remapped indices.
- `FillFromWorldRegion(World, Min, Max)` — populate the template from a block-world region (extract).
- `PlaceIntoWorld(World, Anchor, OutReport, bRefresh, bValidateAndRemap)` — drop the template into a world at the given anchor.
- `CreateRuntimeInstance(Source, Outer)` — static factory that copies a template into a transient runtime instance. Use this when you want to mutate a template at runtime without touching the original asset (e.g., randomising a layout per-session).
- `GetMaterialAssetByTemplateId(MaterialId)` / `GetMeshAssetByTemplateId(MeshId)` — Blueprint-pure helpers that look an internal template ID up in the soft-reference map and return the actual `UMaterialInterface*` / `UStaticMesh*`. Useful for building previews or UI tooltips before placement.

## Practical implications

- **Share templates across projects.** Because the asset references are soft, you can save a folder of templates alongside shared assets and reuse them in any world that has those assets.
- **Cross-world placement.** If world B's material table has the needed materials but in a different order, `ValidateAndRemapForWorld` fixes the indices for you. If assets are outright missing, the report tells you which ones.
- **Version control friendly.** A template is a single `.uasset`; you can branch, diff, and review them like any other asset.

---

# Modular architecture (advanced)

Each editor mode is composed from small, independent modules. You do not need to know any of this to use the tools, but if you want to extend behaviour or write your own mode, here is the mental model.

The **shared foundation** modules are reused across modes:

- *HoverDetection* — ray-traces the viewport cursor against ChunkWorlds and exposes `PreviewBlockPosition` and `PreviewBlockNormal` to the other modules.
- *InputState* — tracks modifier keys (Ctrl / Shift / Alt) so every other module can query modal state without subscribing to the raw input system.
- *ScrollOffset* — turns `Ctrl + MouseWheel` into a consistent height offset signal.
- *PreviewCore* — spawns and manages the temporary preview actor that both Brush and Template tools use for real-time visualisation.

On top of this foundation, the **Brush** layers in modules for shape, mode, operation, preview styling, edge-detection wireframes, continuous application, material/mesh selection, and mesh-data config. The **Template Tool** layers in region selection, extraction, placement, transform, and shared wireframe drawing.

All in all, the Brush composes more than a dozen modules and the Template tool a similar set — each module is a self-contained class, so adding (say) a new brush shape means writing one new module that participates in the shape selection UI, without touching the rest of the system.

If you only use the tools as shipped, ignore all of this and have fun sculpting.
