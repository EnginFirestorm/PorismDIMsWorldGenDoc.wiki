On this page, we'll delve deeper into the **World Generator Definition**: the place where every noise, material, mesh, template, biome reference, and LOD layout lives. The [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#world-gen-def-type) actor picks one of these as its definition and compiles a runtime instance from it when generation starts.

This is an extensive information package, so most variables on this class influence the appearance of the generator's results. A few of them, primarily anything that defines the data layout, will alter or potentially disrupt your game data when modified. We'll point those out as we go.

Most settings on this class influence the **appearance** of the generated world and can be changed without invalidating save files. A few settings (`Chunk Block Size`, `Base Block Size`, `Axis Behavior`) determine the **data layout** and will invalidate existing caches and saves if changed.

![EveryOne](https://github.com/user-attachments/assets/4fedd879-5240-42ed-b488-c345a0e6da1c)

> **Recommended workflow**: Edit this class from the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window), not the default Blueprint editor. The Config Window has thumbnails, drag-and-drop, a tree-based biome editor, noise-picker widgets, and a DataTable sync workflow that you won't get in the standard Details Panel.

---

# Biome Checks

![BiomeChecks](https://github.com/user-attachments/assets/634599e5-7b50-4803-87ff-9c133657933c)

## World Biomes DT (BiomeDualData)

DataTable holding your biome definitions, one row per biome. See [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) for the full reference.

The Config Window can keep biomes as an **inline array** instead of an external DataTable, whichever is more convenient. Toggling between the two modes is a one-click action.

## World Biome Offset X / Y / Z

Three noise fields (FastNoise2 string or FastNoise Blueprint). They apply per-axis offsets to the biome domain evaluations, which softens transitions between neighboring biomes without requiring heavy domain overlaps. Leaving them empty saves CPU time for axes where biomes extend infinitely (for example, a flat-world Z axis).

When you reduce an axis (say remove one layer of biome offset):

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/86631b91-d344-4e1c-9de8-43b7f200ef75)
![WorldBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/bd2c7c23-92ff-4210-944a-bb27784d780e)

![WorldGeneratorDefinitionLessBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d587074-86ce-47a7-933e-87e9ec28e6ff)
![WorldBiomOffset2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d3129af2-848e-4030-b6f8-4ad72a06bb94)

---

# Chunk Behavior

![ChunkBehaviour](https://github.com/user-attachments/assets/0ebd03a0-3743-4fdd-85eb-27a0cddf7179)

## World Chunks DT (ChunkDataParams)

DataTable holding your LOD layer definitions, one row per layer. See [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) for the full reference. Like biomes, this can alternatively be an inline array in the Config Window.

## Chunk Block Size

Number of blocks per chunk on each axis. Before changing it, understand the implications:

### CPU Stack

Generation uses thread-local buffers proportional to chunk size. A jump from 32³ to 64³ increases per-thread memory requirement roughly 6–7× (neighbor overhangs are not linear). Too small a stack → stack overflow. See [Virtual Thread Stack](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads) on the actor.

### Block Overhead

Every chunk actually processes `ChunkBlockSize + 2` blocks on each axis, the extra blocks are needed to compute the borders correctly without cross-chunk fetches during mesh building. Smaller chunks therefore do **more** wasted work per block (relatively). 16³ chunks have roughly twice the overhead ratio of 32³.

### Visibility Checks

Small chunks mean more chunks overall, which means more per-frame visibility / streaming checks. With wide view ranges and many biomes this adds up quickly.

### Terraforming

Smaller chunks are cheaper to rebuild when a block changes, because the mesh update is local. This argues for *smaller* chunks on the finest (gameplay) LOD, 24³ or 16³, and larger chunks on distant LODs.

## Base Block Size

Size of one block at detail level 0 (the finest LOD) in Unreal units. Affects how noise results map to actual sizes on the map, a noise value of 20,000 stays 20,000 world units whether your base block is 10, 25, 50, or 100.

![WorldGeneratorDefinition2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c1dd3b19-57b3-4d57-86ae-c9a9ad6320a6)
![WorldGeneratorDefinitionBaseBlockSize](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/96b5a3f8-8d44-452b-9eda-06f0721add69)

**Changing this invalidates cache and save data**: the world's material distribution depends on it.

## Axis Behavior X / Y / Z

Per-axis controls for how chunks are loaded. Three options:

### Infinity

The standard: the map follows the player infinitely (up to the integer / file-system limits). Use this for any axis you want to be "endless".

### ZeroOrientation

The axis is anchored at origin and does not follow the player. Useful for planar worlds, ring worlds, or fixed-height games. Going too far on this axis hits a visible edge.

![WorldGeneratorDefinitionAxeZeroOrientation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/60e47c39-7f01-45f8-9c3a-cd3a9e4c026f)

### SingleChunk

Only one chunk of the coarsest LOD is rendered on this axis. Useful for 2.5D scenes with a shallow depth.

![WorldGeneratorDefinitionSingleChunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c0f88a98-7ab1-444f-b519-82e4b6a7af12)

---

# Shaping

![Shaping](https://github.com/user-attachments/assets/3cce408c-10fb-41cf-b707-e678bfdebeb2)

## Gen Only Test

A special debug field. When a noise (string or Blueprint) is set here, `StartGen()` generates **only** that noise pattern, ignoring all biomes. Useful for dialing in a single noise before you wire it into a biome. See also the [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) for authoring noise graphs.

## World Gen

A FastNoise2-encoded string (or Blueprint reference) describing a **global** terrain shaping pass applied across all biomes. Use this for cross-biome features, continents, oceans, global cave systems, that would be expensive to duplicate in every biome domain.

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/ee2a1d7f-6077-4c8e-8d72-fd14a68d1d71)
![WorldGenNote](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c40fc111-edc1-4f53-ba82-ff6d8a0bad03)

Reducing from 10 to 1:

![WorldGeneratorDefinitionLessWorldGen](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5e00fc2e-72a9-4ef8-a205-b97b0bde2f7c)
![WorldGenNote2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9a63ac9b-df4a-4075-af92-0babf34c0ab7)

Changing from 1 to 5:

![WorldGeneratorDefinitionLessWorldGen2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/af1755a3-3514-4be1-b467-50499a24b998)
![WorldGenNote3](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/422ea334-b0f9-4c0f-9574-47a050096da8)

## Noise Scale

A 3-vector that multiplies the coordinates fed into the noise generator, per axis. Combined with the actor's own scale, it lets you stretch block density on one axis without rewriting noise commands. The concept was added originally to support hexagons (which don't fit into a square grid), but it's useful anywhere you want axis-asymmetric density.

## Noise Coordinate Offset

`NoiseCoordinateOffset` (`FIntVector`, default `(0, 0, 0)`) applies a global offset, in blocks, to every noise coordinate lookup. Shifts the entire generation result without affecting cache keys or chunk positions, useful for aligning a pre-authored noise graph to a specific in-world origin, or for small-nudge experiments without re-authoring the noise. For example, `(0, 0, 100)` shifts the terrain pattern upward by 100 blocks.

![XYFlat](https://github.com/user-attachments/assets/957a3a0f-aff2-47bc-b593-a79d1a4c686c)
![ZFlat](https://github.com/user-attachments/assets/696cd4cc-ce4f-4206-8ace-4ca83dff6c8f)

---

# Shape Painting (Ocean)

![Shapepainting](https://github.com/user-attachments/assets/088309d1-bb3b-426b-8bad-b05c622a7120)

Configures the global ocean layer that sits on top of the biome output. Individual biomes can override these values via [Overwrite World Ocean](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table).

## Generate Ocean Flat

When enabled, fills with water below a flat height Z. Recommended when the world is not round.

![WaterFlat](https://github.com/user-attachments/assets/9f9970e2-063f-4be3-a53a-ee752ec423e4)

## Generate Ocean Around Center

When enabled, fills with water around a fixed center point. Use this for planetoid worlds.

![WaterBall](https://github.com/user-attachments/assets/cae25787-c6c3-4875-86d9-147f09512216)

## Starting Ocean Height

Z-height (for flat) or radius (for around-center) at which the ocean begins. For flat oceans, pick a starting height that sits cleanly on chunk size boundaries to avoid stepping artifacts, for example, with a 32³ chunk and 64-unit blocks, values like 0, -64, or -128 are fine.

## Ocean Default Material / Material Index

The material used by the ocean surface. `Ocean Default Material Index` is only relevant when the nearest LOD uses a [Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#busemultimaterial); it picks which slot of the master multi-material represents water.

## Respect Air Bubbles Ocean (global)

When enabled, the ocean does not flood cavities that are disconnected from the surface. Cave interiors stay dry even when they sit below the ocean's nominal height. This adds a flood-fill step during generation.

## Maximum Ocean Cavity Expansion

Limits how far the flood-fill connectivity check can travel. Higher values allow connecting to more deeply nested pockets; lower values are faster.

## Planet Mode

**Planet Mode** switches the concept of "up" from +Z to radial from the world origin. Affects deco mesh normal checks and alignment, ocean-around-center behaviour, and any generator-side logic that asks "which way is up?". Turn it on for planetoid worlds where gravity conceptually points toward the origin; leave it off for flat or near-flat levels.

---

# Painting

![Painting](https://github.com/user-attachments/assets/cbdbf495-1c45-42c9-9e5f-3f2065c56c67)

## Only Transparent Usage

When enabled, [World Material Defs](#world-material-defs) only needs to contain transparent materials. Non-transparent materials are implicitly added from biome instructions.

When **disabled**, you must register every material you plan to use, either for biomes or for terraforming, here in `WorldMaterialDefs`. This is the recommended setup for larger projects: it fixes the material indices globally and prevents surprises when the biome order changes.

Hint: for terraforming support (setting blocks to arbitrary materials by index), materials must be in `WorldMaterialDefs`: otherwise the index could drift between sessions.

## World Mesh Material Defs

**World Mesh Material Defs** is a separate material list specifically for mesh collisions. Fields are the same as [World Material Defs](#world-material-defs), but the entries here are only used when a mesh entry has *Use Direct Instancing* enabled and you want per-material collision behaviour on the mesh instance. Leave empty if you're not using direct instancing with custom mesh-material collision profiles.

## Deprecated arrays

The following fields still exist on `UWorldGenDef` for backwards compatibility but are marked deprecated, don't use them in new work:

- `WorldMaterials`
- `TransparentMaterials`
- `TransparentMaterialIndexs`

Their behaviour has been folded into [World Material Defs](#world-material-defs) + `SupportTransparency` per entry. The Config Window does not surface these anymore; they only matter when migrating very old assets.

---

# World Material Defs

![Material](https://github.com/user-attachments/assets/a539fcb6-d0d9-402b-9425-d8d8751ec114)

A list of material definitions: the materials the generator knows about. Depending on the *Only Transparent Usage* setting, this holds only transparent materials or all materials used in the world.

## Material

The `UMaterialInterface` asset applied to blocks of this material.

## Material Index

Auto-assigned (usually the row index). Referenced everywhere, in biomes, in terraforming calls, in save data. Don't change it by hand; use the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) for safe reordering that updates all references.

## Support Transparency

When true, neighboring faces are still drawn behind this block (see [Transparency Support](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#transparency-support) on the LOD).

## Simplified Color

Fallback color used when a LOD has `bUseSimpleMaterial` enabled, or for distance-based simplification. The Config Window auto-samples this from the material thumbnail on Save.

The actual material used for simplified rendering is a separate field on the WorldGenDef itself: **Simplified Base Material**. This material must expose a Vector Parameter named *BaseColor*, the generator sets that parameter to each block's Simplified Color at runtime. If left empty, the engine's default material is used and every block renders gray.

## Collision Profile Name / Collision Enabled

Per-material collision overrides. Useful for water (no collision), toxic sludge (custom profile), etc. The material-level setting wins over the LOD-level collision when both are present.

## Empty / Transparent Lock Axis X / Y / Z

Fine-grained controls for smooth-normal chunks. Locks the vertex X/Y/Z axis when the adjacent block is empty or transparent, preventing stray geometry shifts at material boundaries.

## Fragment Stability / bPreferFragment

Controls the material's role during world fragmentation (the `CheckAndFragmentWorld` function on [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator)):

- **Stable**: structural; forms the connectivity backbone. Disconnected stable groups become separate fragments.
- **Passive**: dragged along with touching fragments; no chaining to other non-stable materials.
- **ChainSameType**: like Passive, but chains with same-material neighbors.
- **ChainAny**: like Passive, but chains with any non-stable neighbor.

**Prefer Fragment** controls tie-breaking when a passive block touches both a stable neighbor and a fragment.

---

# World Meshes

![Mesh](https://github.com/user-attachments/assets/c815c257-0c7a-4d15-88d1-aad3ec608c87)

A list of mesh entries. Each entry defines a mesh that can be placed into blocks via [biome instructions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#instructions) or [terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#mesh-data). Meshes are drawn as ISM (Instanced Static Mesh) for efficiency.

A World Mesh entry covers both cosmetic uses (trees, grass, props) and structural ones (collidable building blocks, half-buried objects): the entry carries its own background material, takes part in fragmentation through its **Fragment Stability** setting, and uses a transform offset that can place the mesh centered on the block, raised above it, or sunk into the ground. For purely surface-bound decorations that should not have collision and do not need to persist in the cache, use [Deco Meshes](#deco-meshes-and-bindings) instead.

## Mesh Index / Mesh / Mesh Type

- **Mesh Index** (field `MeshIndex`, sometimes shown as "Mesh Id" in older screenshots): Auto-assigned index used to reference this mesh in biomes / terraforming / templates.
- **Mesh**: The `UStaticMesh` asset.
- **Mesh Type**: The ISM component class, default `UInstancedStaticMeshComponent`. Override for custom ISM subclasses (e.g., foliage HISM with wind animation).

## Offset

Default transform (location, rotation, scale) applied to every instance, relative to the block's origin.

## Bevel Z Offset

When the mesh sits on a slope, the plugin nudges it vertically by this offset to avoid floating meshes. Currently does not apply to around-a-point orientation.

## Random Position Offset

Max random ± offset in block units. Breaks up grid patterns for grass and similar.

## Random Rotation Step Size / Random Max Rotation Steps

`RandomRotationStepSize` is the granularity, 90 → one of {0, 90, 180, 270}; 1 → any integer degree up to 360.

**Random Max Rotation Steps** caps the range, if Step Size is 5 and Max Steps is 10, final rotation is in [−50, 50]°. Use 0 for no cap (full rotation). (Note: this is a per-axis cap on [World Meshes](#world-meshes), not the same as *Max Rotation Steps X/Y/Z* on [World Templates](#world-templates), which use a stepping mode instead.)

## Random Scale Offset

Max scale increase (in percent). 50 → instances can be up to 50 % larger than base. Scale increase only, never decrease, to avoid 0-size instances.

## Rotate To Point / Point

When enabled, instances rotate to face the given world-space point. Useful for planet surfaces (trees that stand perpendicular to the ground). Works well with [CheckOnTopOfAround Point](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) in biome scans.

![Normal](https://github.com/user-attachments/assets/6c4dc064-eaf6-46b2-943c-b52789884dc8)
![Rotation](https://github.com/user-attachments/assets/8d47c27c-53c7-4e44-8e6c-570e8cf10393)

## Material / Material Index

Background material used for the block that contains this mesh (so terraforming a mesh block still has a reasonable fallback material underneath).

## Use Direct Instancing

When true, uses the lower-level direct-instancing path instead of ISM components. More efficient for simple low-poly meshes, but doesn't participate in some UE rendering features (e.g., Nanite).

## Fragment Stability / bPreferFragment

Same semantics as on [World Material Defs](#world-material-defs). Meshes default to **Passive**: they're usually not load-bearing.

---

# Random Mesh Selector

![RandomMesh](https://github.com/user-attachments/assets/17b9e87f-4c47-4270-a664-8a4210dabd67)

A list of weighted mesh selectors. Each selector picks one of several mesh IDs based on per-entry weights. Biome instructions and terraforming calls reference selectors by index (values ≥ *RandomMesh* = 0x00100000 in the output slot).

Example: if your selector has Tree with weight 1 and Grass with weight 100, the selector picks Tree 1/101 of the time and Grass 100/101 of the time. A single selector can combine flowers, grass tufts, and rare shrubs under one output slot for a natural-looking meadow.

The parallel **Random Material Selector** and **Random Template Selector** lists work the same way for materials and templates.

---

# World Templates

A list of structure template definitions. Templates are multi-block / multi-mesh structures (trees, buildings, ruins, traps) that the generator places according to biome rules or user actions.

Each entry defines:

- **Template Id**: string ID you reference from biomes.
- **Template**: soft reference to a structure template asset (extracted via the [Template editor mode](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#templates-as-assets)).
- **PlacementMode / MeshPlacementMode**: how air entries are handled during placement:
  - `WithoutAir`: fill only where template has data (destructive to existing blocks/meshes, but keeps air untouched).
  - `WithAir`: include air entries too (carves caves/clears meshes, fully destructive).
  - `OnlyFillEmpty`: place only where the world is currently empty (additive).
- **bBlocksClearMeshes** (default `true`) / **bMeshesClearBlocks** (default `false`), cross-type clearing when blocks and meshes coexist.
- **PlacementPriority**: lower value = placed first (helps when templates overlap).
- **bForbidOverlap**: prevent other templates from spawning inside this one.
- **AnchorOffset**: move the anchor away from the template center.
- **Random rotation / mirror**: *Random Rotation X / Y / Z* (stepping mode: None, Step 90°, or Step 180°, this is a stepping mode, not the same concept as the per-step granularity in [World Meshes](#world-meshes)), *Max Rotation Steps X / Y / Z* (caps the number of steps taken), *Random Mirror X / Y / Z*.
- **GroundCheckMode** (`EGroundCheckMode`), controls how the foundation is validated before placement:
  - `None`: skip ground validation entirely.
  - `Center`: check only the anchor point. Ideal for trees and overlapping structures that do not need a foundation.
  - `Corners`: check the four bounding-box corners. Good for small rectangular buildings.
  - `Grid`: sample a grid of test points across the footprint with configurable `GridSpacing` (1 = every block). Use for large structures where you want to fail placement if any part is mid-air.
- **Grid Spacing / HeightIgnoreThreshold / MaxFoundationDepth / DefaultFoundationMaterialIndex**: ground fill and tolerance parameters.
- **DefaultGroundFilterIndices / InvertDefaultGroundFilter**: which materials count as valid ground.
- **DefaultSurfaceIndicatorMaterialIndex**: the material used to mark "surface" for placement. −1 = air.
- **bDefaultUse2DSurfaceNoise**: evaluate the spawn noise only at the topmost block of each XY column. Significantly cheaper for flat worlds.

Biomes reference templates via [BiomeTemplates entries](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#templates), which can override several of these settings per biome.

---

# Cache Layout

Two fields that govern how the disk cache is structured. Both invalidate existing cache / save data if you change them, so set them before first generation and leave them alone afterwards.

## Chunk Cache File Size

**Chunk Cache File Size** (default 8, minimum 4) is the grid size of each on-disk cache file, in chunks per axis. A 3D generator stores File Size³ chunks per file (so the default 8 → 512 chunks per file); 2D generators store File Size². The file-pregen pipeline batches File Size / 2 chunks per axis at a time.

Leaving this at the default is nearly always correct. Raise it only if you have unusually small chunks and too many disk files; lower it if you have unusually large chunks and file I/O latency matters.

## Custom Feature Default Data

**Custom Feature Default Data** defines the default value of each [Block Custom Value](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#block-custom-value) slot. The array length must equal the number of custom feature slots you intend to use. As long as a block still holds the default value for a slot, it is compressed out of save data, so choosing sensible defaults (for example, 100 for "HP") keeps save files small until the player actually modifies those slots.

Changing this invalidates existing custom save data.

---

# Deco Meshes &amp; Bindings

Two additional arrays support **decorative meshes**: lightweight meshes (grass, flowers, leaves, pebbles) placed directly on block polygon surfaces. Decos are purely visual: no collision, no cache persistence. They regenerate on every chunk refresh.

- **World Deco Meshes**: list of decorative mesh entries. Each entry has a Static Mesh + transform + random-rotation / random-scale settings + a *Normal Mode* and *Normal Tolerance* (0–1). **Normal Mode** is a 9-way filter on the polygon's normal:
  - `ZPlus` / `ZZero` / `ZMinus`: upward-facing / horizontal-sideways / downward-facing (Z axis).
  - `XPlus` / `XZero` / `XMinus`: same split along the X axis.
  - `YPlus` / `YZero` / `YMinus`: same split along the Y axis.

  `Zero` variants target near-vertical surfaces on that axis; `Plus`/`Minus` variants target faces actually pointing along the axis. `NormalTolerance` is the allowed deviation from the preferred value (0 = exact match only, 1 = accept any angle).
- **Deco Binding List**: list of deco-to-material bindings. Each binding ties one or more material indices to a weighted list of deco meshes. Example: "on all grass materials, place grass-blade-A (weight 3), flower-B (weight 1), mushroom-C (weight 0.1)".

Biomes can also [filter deco bindings](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#deco-binding-filter) locally (blacklist/whitelist) without changing the global bindings.

Set `bAlignToPolygonNormal` on the deco entry to true for "tilted to the surface" decorations (grass on slopes) or false for "always upright" decorations (flowers on slopes).

---

# Multi-Material Groups

**Multi-Material Groups** is a list of material groups. Each group owns up to 256 material slots and holds a generated "master material" that blends between them via the [Chunk Material Blend](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools#chunk-material-blend) expression.

Each group:

- **GroupName**: display string.
- **BlendMode** (Opaque / Translucent / Masked / …).
- **bTwoSided**: render both faces.
- **ShadingModel** (DefaultLit / SingleLayerWater / Subsurface / …).
- **Generated Multi Material**: the final master material asset. Populated by the *Build Multi-Material* button in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).

The [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools#material-converter-window) window is the recommended way to build these groups: it converts Material Instances into Material Functions, creates the master material, and wires everything to `ChunkMaterialBlend` automatically.

---

## Where to go next

- **The actor that uses this class**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).
- **Configure biomes**: [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table), the rows referenced in Biome Checks.
- **Configure LOD layers**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table), and [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools) for per-LOD geometry options.
- **Author noise graphs**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor).
- **Build multi-material groups**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
- **The recommended visual editor for all of the above**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).
