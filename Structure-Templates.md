# Structure Templates

Structure templates are reusable assemblies of blocks and decorative meshes that the generator can place into your world at specific locations. Unlike procedural terrain generation, templates give you precise control over their placement and composition.

## What are structure templates?

A structure template is a single asset file containing:

- A collection of blocks (with materials) arranged in 3D space.
- Decorative or functional meshes positioned relative to those blocks.
- Metadata controlling how the template is placed and rotated.

The key distinction: **templates are block-precision**. When placed, a template's anchor lands on an exact block coordinate in world space, not aligned to chunk boundaries. This gives you sub-chunk control over placement.

# Creating templates

To create a structure template:

1. Enter the [Template Tool](Editor-Modes#template-tool-modular) in Editor Modes.
2. Build your structure by placing blocks and meshes in the editor.
3. Use the tool to extract and save the structure as a template asset.
4. The asset stores block data and mesh offsets in a compact, version-control-friendly format.

## Block precision

Templates are anchored to block coordinates, not chunk boundaries. The anchor point (controlled by [Anchor Offset](#anchor-offset)) can be placed at any block within the template's bounds. The result is that templates land on the exact block under your cursor (or under the procedural spawn point), they can overlap each other on partial blocks, and the [transform options](#random-rotation-and-mirror) below preserve the block-level alignment of the original template.

## Asset format

Structure templates are stored as single asset files. This format ensures:

- Clean version control integration (single blob, no external dependencies).
- Portability between worlds (if materials and meshes exist in the target world).
- Efficient runtime loading during generation.

A template asset can be placed in different worlds, provided the target world contains the same material definitions (by index or name), the same mesh assets, and compatible scale and coordinate systems. If materials or meshes are missing in the target world, placement fails with an error.

# Placement methods

Structure templates can be placed in two ways.

## Manual placement (editor)

Use the [Template Tool](Editor-Modes#template-tool-modular) to manually position a template at any location in your world. This is useful for handcrafted structures like buildings, landmarks, or puzzle elements.

## Procedural placement (generation)

Reference a template from a biome's configuration. During world generation, the biome can spawn multiple instances of the template using procedural rules:

- **Spawn Noise**: a 3D noise function determines where templates attempt to spawn within the biome.
- **Foundation Validation**: the generator checks that ground conditions are suitable before placement.
- **Random Transforms**: each placement can be randomly rotated and mirrored.

See [Biome Configurations, Templates](Biome-Configurations#templates-the-13th-stage) for the biome-side configuration and the per-biome overrides that let one template asset behave differently in different biomes.

## Startup template (one-shot at world start)

The [World Generator](World-Generator) actor exposes a **Startup Structure Template** property, a soft reference to a single template asset. If set, the template is placed at block-world position `(0, 0, 0)` the moment `StartGen()` finishes spinning up. This is the cleanest way to drop a player spawn pad, a tutorial house, or a starter structure without polling for the chunk at the origin to exist first.

Because it is a soft reference, the asset is loaded only when the property is used, so you can reference heavy templates without the memory cost on cook. The Blueprint-callable function `ApplyStartupTemplateCentered` re-applies the template at any time (for example after a `DeleteSave`, or for a "reset the starter area" menu item).

# Template entry properties

Each template available to the world lives as an entry on the [Templates sub-category](WorldGen-Config-Window#the-nine-sub-categories) of the Resources section in the WorldGen Config Window. The entry's detail editor exposes the following fields.

## Template Id and Template asset

- **Template Id**: a string identifier biomes use to reference this entry. Pick something short and stable (`oak_tree`, `ruined_arch`, `goblin_camp`).
- **Template**: a soft reference to a structure template asset, the one you extracted with the [Template Tool](Editor-Modes#template-tool-modular).

## Placement Mode and Mesh Placement Mode

How air entries inside the template are handled when placed:

- **WithoutAir**: fill only where the template has data. Existing blocks and meshes outside the template's data are untouched. Destructive to existing blocks and meshes inside the data, but air spots stay air.
- **WithAir**: include air entries too. Carves caves and clears meshes inside the template's footprint. Fully destructive to existing content within the template's bounds.
- **OnlyFillEmpty**: place only where the world is currently empty. Additive, never overwrites existing blocks or meshes.

The two modes are independent for blocks and meshes (separate `PlacementMode` and `MeshPlacementMode` fields on the template entry), so you can carve caves with one and additively drop meshes with the other.

## Cross-type clearing

- **Blocks Clear Meshes** (default on): when a template places a block, any mesh in the same block slot is removed.
- **Meshes Clear Blocks** (default off): when a template places a mesh, any block in the same slot is cleared.

These rules cover the common cases: a stone wall placed by a template removes a flower in the same slot, but a placed lantern leaves the wall behind. Toggle them when your template needs different semantics.

## Placement Priority and Forbid Overlap

- **Placement Priority** (int): lower values are placed first. Helps when templates overlap and you want a deterministic order.
- **Forbid Overlap** (bool): when on, prevents other templates from spawning inside this one's footprint. Useful for hand-placed landmarks that should stay clean.

## Anchor Offset

Block coordinates relative to the template bounds, controlling the placement anchor. Default is the template's center, offset to put the anchor at a corner, on the foundation, or wherever fits the template's intended use. The anchor decides which block under the cursor (or under the procedural spawn point) becomes the reference for placement.

## Random Rotation and Mirror

- **Random Rotation X / Y / Z**: per-axis stepping mode (None, Step 90 degrees, Step 180 degrees). Each axis picks among the discrete options at placement time.
- **Max Rotation Steps X / Y / Z**: caps the number of steps the random rotation can take. With Step 90 and Max Steps 2, the rotation can be 0 or 90 degrees only, never 180 or 270.
- **Random Mirror X / Y / Z**: per-axis random mirroring. Helps create visual variety with the same template (left-handed vs. right-handed variant).

> Templates use a per-axis stepping mode here, which is different from the per-step granularity used on [individual mesh entries](Instanced-Static-Mesh-Support#random-rotation-step-size-and-random-max-rotation-steps). Templates rotate the whole assembly in coarse increments to keep the structure readable, meshes can rotate freely in fine increments because they are individual props.

These transformations preserve block-level alignment of the original template.

## Ground Check Mode

Before placing a template procedurally, the generator validates ground conditions using one of four modes:

| Mode | Behavior |
|------|----------|
| **None** | No ground check, placement always attempts. Skip validation entirely. |
| **Center** | Checks only the template's anchor point. Ideal for trees and overlapping structures that do not need a foundation. |
| **Corners** | Checks the four bounding-box corners. Good for small rectangular buildings. |
| **Grid** | Samples a grid of test points across the footprint with configurable [Grid Spacing](#grid-spacing). Use for large structures where you want to fail placement if any part is mid-air. |

When a ground check fails (uneven terrain, gaps, etc.), the system can fill gaps below the template by placing **foundation blocks** up to a maximum depth.

## Grid Spacing

Spacing in blocks between foundation validation checks in Grid mode. Default 4 blocks. Smaller values catch more uneven terrain at higher validation cost.

## Height Ignore Threshold

Small height differences in blocks that the validator tolerates without rejecting placement. Useful for rocky terrain where a few blocks of variation should not stop a template from spawning.

## Max Foundation Depth

Maximum depth in blocks the system is willing to fill with foundation material to make ground match. Acts as a safety valve so a template does not bury itself by trying to fill an entire chasm.

## Default Foundation Material Index

The material the system places as foundation when ground gaps need filling. Picked through the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) and references the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list). Per-biome overrides on the [biome template entry](Biome-Configurations#template-detail-editor-the-right-panel) let the same template use different foundation materials in different biomes (a tree on grass uses soil, the same tree in a snow biome uses packed snow).

## Default Ground Filter Indices and Invert Default Ground Filter

Which materials count as valid ground:

- **Default Ground Filter Indices** (`TArray<int32>`): the whitelist of accepted materials.
- **Invert Default Ground Filter** (bool): flips the whitelist into a blacklist (placement allowed everywhere **except** these materials).

A tree might whitelist grass and soil, a stone shrine might blacklist sand. Per-biome overrides on the [biome template entry](Biome-Configurations#template-detail-editor-the-right-panel) replace these per biome.

## Default Surface Indicator Material Index

The material the template uses as a visible surface marker during placement validation. Default `-1`, which means "air". Rare in use, most projects can leave it alone.

## Default Use 2D Surface Noise

When on, the template's [Spawn Noise](Biome-Configurations#template-detail-editor-the-right-panel) is evaluated only at the topmost block of each XY column instead of every block in the volume. Significantly cheaper for flat worlds where the surface is well-defined. Per-biome [Use 2D Surface Noise Override](Biome-Configurations#template-detail-editor-the-right-panel) lets a biome force this on or off without touching the template asset.

# Random Template Selector

A list of weighted template selectors lives on the [Template Selectors sub-category](WorldGen-Config-Window#the-nine-sub-categories) of Resources. Each selector picks one of several template entries based on per-entry weights. Biomes that want one of several structural variants reference the selector instead of a concrete template, see [Resource Selectors](Biome-Configurations#resource-selectors) for the broader pattern.

# Large templates (multi-chunk)

A template whose extent plus foundation is bigger than one chunk of the finest LOD layer cannot spawn through the normal per-chunk path, it has to be written into several chunks at once. The generator detects this automatically, size is the trigger: such a template shows an orange **[LARGE]** tag in the Templates list and in the biome tree, and only then reveals the **Large Template (multi-chunk)** settings group on the entry.

The world-level master switch is **Enable Large Templates** on the ChunkWorld actor (Chunk World Features, on by default). It only matters when the WorldGenDef actually contains [LARGE] templates.

Because a large structure spans chunks that generate at different times, the entry gets two decisions the small path never needs:

- **Validation Floor** (default *Material 2*): how far along every chunk under the template's footprint must be before the spawn is allowed to plan. *None* accepts ungenerated chunks unchecked (they receive their piece later), *Shape* / *Material 1* / *Material 2* demand progressively more committed data for solidity and surface probes. A violated floor always refuses the spawn.
- **On Incomplete** (default *Give Up*): what happens when part of the footprint is already too far along to receive its piece. *Give Up (all or nothing)* skips the spawn entirely, *Place Incomplete* spawns anyway and the too-late chunks simply miss their slice.

One property of the system to know before you compare two runs: whether a large structure spawns depends on which chunks are already generated at planning time, so the same seed does not guarantee the same large structures when the world streams in a different order (different flight path, different hardware). Small templates are not affected. If a large template refuses to appear, turn on [Show Debug Template Center Blocks](Debug-Tools#template-debug), the yellow, brown, and blue beacon colours are the large-path rejection reasons.

# Where to go next

- **Create templates in the editor**: [Editor Modes, Template Tool](Editor-Modes#template-tool-modular).
- **Configure templates inside a biome (per-biome overrides for foundation, ground, surface)**: [Biome Configurations, Templates](Biome-Configurations#templates-the-13th-stage).
- **The visual editor for the Templates list**: [WorldGen Config Window, Resources](WorldGen-Config-Window#2-resources-section).
- **Procedural placement flow with worked examples**: [A Guide about Biome Generation](A-Guide-about-Biome-Generation).
- **Stochastic template picks**: [Random Template Selector](#random-template-selector) and [Resource Selectors](Biome-Configurations#resource-selectors).
- **Materials referenced by foundations and ground filters**: [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list).
