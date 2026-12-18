# Structure Templates

Structure templates are reusable assemblies of blocks and decorative meshes that the generator can place into your world at specific locations. Unlike procedural terrain generation, templates give you precise control over their placement and composition.

## What are structure templates?

A structure template is a single asset file containing:

- A collection of blocks (with materials) arranged in 3D space.
- Decorative or functional meshes positioned relative to those blocks.
- Metadata controlling how the template is placed and rotated.

The key distinction: **templates are block-precision**. When placed, a template's anchor lands on an exact block coordinate in world space, not aligned to chunk boundaries. This gives you sub-chunk control over placement.

<p><img width="896" alt="A large building template of the MicroBuilder example map placed on a hillside, with tree templates around and inside it" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Structure-Templates/template-in-terrain.jpg" /></p>

# Creating templates

To create a structure template:

1. Enter the [Templates tool](Editor-Modes#templates) in the **ChunkWorld Tools** editor mode.
2. Build your structure by placing blocks and meshes in the editor.
3. Use the tool to extract and save the structure as a template asset.
4. The asset stores block data and mesh offsets in a compact, version-control-friendly format.

<p><img width="520" alt="The Templates tool of the ChunkWorld Tools mode: Region Selection with the two corners, Extraction with the asset name and Extract to New Asset, Placement with the template picker" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Structure-Templates/templates-tool.png" /></p>

## Block precision

Templates are anchored to block coordinates, not chunk boundaries. The anchor point (controlled by [Anchor Offset](#anchor-offset)) can be placed at any block within the template's bounds. The result is that templates land on the exact block under your cursor (or under the procedural spawn point), they can overlap each other on partial blocks, and the [transform options](#random-rotation-and-mirror) below preserve the block-level alignment of the original template.

## Asset format

Structure templates are stored as single asset files. This format ensures:

- Clean version control integration (single blob, no external dependencies).
- Portability between worlds (if materials and meshes exist in the target world).
- Efficient runtime loading during generation.

A template asset can be placed in different worlds. Its materials and meshes are matched to the lists of the target world by asset, so a different order of those lists does not matter. A block whose material or mesh the target world does not have is placed as air, and the placement report counts those blocks.

# Placement methods

Structure templates can be placed in two ways.

## Manual placement (editor)

Use the [Template Tool](Editor-Modes#templates) to manually position a template at any location in your world. This is useful for handcrafted structures like buildings, landmarks, or puzzle elements.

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

<p><img width="896" alt="The Templates list of the Micro Builder definition and the detail editor of one template: Template, Placement, Random Transform, Ground Validation, Surface Detection and Ground Filter" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Structure-Templates/template-entry.png" /></p>

## Template Id and Template asset

- **Template Id**: a string identifier biomes use to reference this entry. Pick something short and stable (`oak_tree`, `ruined_arch`, `goblin_camp`).
- **Template**: a soft reference to a structure template asset, the one you extracted with the [Template Tool](Editor-Modes#templates).

## Placement Mode and Mesh Placement Mode

How air entries inside the template are handled when placed:

- **WithoutAir** (in the picker **Replace World with Filled Template**, the default): fill only where the template has data. Existing blocks and meshes outside the template's data are untouched. Destructive to existing blocks and meshes inside the data. Where the template holds air, the world keeps what it had.
- **WithAir** (in the picker **Replace World with All Template**): include air entries too. Carves caves and clears meshes inside the template's footprint. Fully destructive to existing content within the template's bounds.
- **OnlyFillEmpty** (in the picker **Fill Empty World with Filled Template**): place only where the world is currently empty. Additive, never overwrites existing blocks or meshes.

The two modes are independent for blocks and meshes (separate `PlacementMode` and `MeshPlacementMode` fields on the template entry), so you can carve caves with one and additively drop meshes with the other.

<p><img width="896" alt="The same building template in the three placement modes. WithoutAir and OnlyFillEmpty leave the hill standing in its yard, WithAir clears the yard down to the template's floor" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Structure-Templates/placement-modes.jpg" /></p>

## Cross-type clearing

- **Blocks Clear Meshes** (default on): when a template places a block, any mesh in the same block slot is removed.
- **Meshes Clear Blocks** (default off): when a template places a mesh, any block in the same slot is cleared.

These rules cover the common cases: a stone wall placed by a template removes a flower in the same slot, but a placed lantern leaves the wall behind. Toggle them when your template needs different semantics.

## Placement Priority and Forbid Overlap

- **Placement Priority** (int): lower values are placed first. Helps when templates overlap and you want a deterministic order.
- **Forbid Overlap** (bool): when on, prevents other templates from spawning inside this one's footprint. Useful for hand-placed landmarks that should stay clean.

## Anchor Offset

Block coordinates relative to the template's center, controlling the placement anchor. `(0, 0, 0)` is the center and the default. Offset it to put the anchor at a corner, on the foundation, or wherever fits the template's intended use. The anchor decides which block under the cursor (or under the procedural spawn point) becomes the reference for placement.

## Random Rotation and Mirror

- **Random Rotation X / Y / Z**: per-axis stepping mode, **None (0°)**, **90° Steps** or **180° Steps**. Each axis picks among the discrete options at placement time.
- **Max Rotation Steps X / Y / Z**: caps how far the random rotation of an axis on **90° Steps** can go, and is only shown for such an axis. `0` is the full circle (0, 90, 180 or 270 degrees), `1` allows up to 90 degrees, `2` up to 180.
- **Random Mirror X / Y / Z**: per-axis random mirroring. Helps create visual variety with the same template (left-handed vs. right-handed variant).

> Templates use a per-axis stepping mode here, which is different from the per-step granularity used on [individual mesh entries](Instanced-Static-Mesh-Support#random-rotation-step-size-and-random-max-rotation-steps). Templates rotate the whole assembly in coarse increments to keep the structure readable, meshes can rotate freely in fine increments because they are individual props.

These transformations preserve block-level alignment of the original template.

## Ground Check Mode

Before placing a template procedurally, the generator validates ground conditions using one of four modes:

| Mode | Behavior |
|------|----------|
| **None** | No ground check, placement always attempts. Skip validation entirely. |
| **Center** | Checks only the template's anchor point. Ideal for trees and overlapping structures that do not need a foundation. The picker calls it **Center Only**, and it is what a new entry starts on. |
| **Corners** | Checks the four bounding-box corners. Good for small rectangular buildings. The picker calls it **Corners Only**. |
| **Grid** | Samples a grid of test points across the footprint with configurable [Grid Spacing](#grid-spacing). Use for large structures where you want to fail placement if any part is mid-air. |

Uneven ground under a template does not fail the ground check as long as there is ground within the maximum foundation depth: the system fills the gaps below the template with **foundation blocks**. Only when no ground lies within that depth is the placement rejected.

<p><img width="896" alt="A template footprint from above with the checked blocks for Center Only, Corners Only and Grid, and a side view where foundation blocks fill the gap under the template and a small bump of ground is tolerated" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Structure-Templates/ground-check.png" /></p>

## Grid Spacing

Spacing in blocks between foundation validation checks in Grid mode. Default 4 blocks. Smaller values catch more uneven terrain at higher validation cost.

## Height Ignore Threshold

Small height differences in blocks that the validator tolerates without rejecting placement. Default `2`. Useful for rocky terrain where a few blocks of variation should not stop a template from spawning.

## Max Foundation Depth

Maximum depth in blocks the system is willing to fill with foundation material to make ground match. Default `3`, and `0` switches the foundation off. Acts as a safety valve so a template does not bury itself by trying to fill an entire chasm.

## Default Foundation Material Index

The material the system places as foundation when ground gaps need filling. The row is only shown while a ground check is active and Max Foundation Depth is above 0. Picked through the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) and references the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list). Per-biome overrides on the [biome template entry](Biome-Configurations#template-detail-editor-the-right-panel) let the same template use different foundation materials in different biomes (a tree on grass uses soil, the same tree in a snow biome uses packed snow).

## Default Ground Filter Indices and Invert Default Ground Filter

Which materials count as valid ground:

- **Default Ground Filter Indices**: the list of materials the filter tests the ground against.
- **Invert Default Ground Filter** (default on): on, the list is a blacklist and placement is allowed everywhere **except** on these materials. Off, it is a whitelist and the template can only stand on them.

A new entry therefore starts as a blacklist with an empty list, which allows all solid ground. A tree might whitelist grass and soil, a stone shrine might blacklist sand. Per-biome overrides on the [biome template entry](Biome-Configurations#template-detail-editor-the-right-panel) replace these per biome.

## Default Surface Indicator Material Index

The material that marks the surface for the placement validation. Default `-1`, which means "air". A surface is where this material sits directly above a different block, so with the default the template looks for air over ground. Rare in use, most projects can leave it alone.

## Default Use 2D Surface Noise

When on, which is the default, the template's [Spawn Noise](Biome-Configurations#template-detail-editor-the-right-panel) is evaluated only at the topmost block of each XY column instead of every block in the volume. Significantly cheaper for flat worlds where the surface is well-defined. Per-biome [Use 2D Surface Noise Override](Biome-Configurations#template-detail-editor-the-right-panel) lets a biome force this on or off without touching the template asset.

# Random Template Selector

A list of weighted template selectors lives on the [Template Selectors sub-category](WorldGen-Config-Window#the-nine-sub-categories) of Resources. Each selector picks one of several template entries based on per-entry weights. Biomes that want one of several structural variants reference the selector instead of a concrete template, see [Resource Selectors](Biome-Configurations#resource-selectors) for the broader pattern.

# Large templates (multi-chunk)

A template whose extent plus foundation is bigger than one chunk of the finest LOD layer cannot spawn through the normal per-chunk path, it has to be written into several chunks at once. The generator detects this automatically, size is the trigger: such a template shows an orange **[LARGE]** tag in the Templates list and in the biome tree, and only then reveals the **Large Template (multi-chunk)** settings group on the entry.

The world-level master switch is **Enable Large Templates** on the ChunkWorld actor (Chunk World Features, on by default). It only matters when the WorldGenDef actually contains [LARGE] templates.

Because a large structure spans chunks that generate at different times, the entry gets two decisions the small path never needs:

- **Validation Floor** (default *Material 2*): how far along every chunk under the template's footprint must be before the spawn is allowed to plan. *None* accepts ungenerated chunks unchecked (they receive their piece later). The other three demand more and more finished data: *Shape* waits until form and biome of a chunk are settled, *Material 1* until the materials of the chunk itself and its ocean are settled, *Material 2* until the materials that reach across chunk borders are settled as well. A violated floor always refuses the spawn.
- **On Incomplete** (default *Give Up*): what happens when part of the footprint is already too far along to receive its piece. *Give Up (all or nothing)* skips the spawn entirely, *Place Incomplete* spawns anyway and the too-late chunks simply miss their slice.

<p><img width="896" alt="A template tagged LARGE in the Templates list and its detail editor with the extra group Large Template (multi-chunk): Validation Floor and On Incomplete" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Structure-Templates/large-template.png" /></p>

One property of the system to know before you compare two runs: whether a large structure spawns depends on which chunks are already generated at planning time, so the same seed does not guarantee the same large structures when the world streams in a different order (different flight path, different hardware). Small templates are not affected. If a large template refuses to appear, turn on [Show Debug Template Center Blocks](Debug-Tools#template-debug), the yellow, brown, and blue beacon colours are the large-path rejection reasons.

# Where to go next

- **Create templates in the editor**: [Editor Modes, Templates tool](Editor-Modes#templates).
- **Configure templates inside a biome (per-biome overrides for foundation, ground, surface)**: [Biome Configurations, Templates](Biome-Configurations#templates-the-13th-stage).
- **The visual editor for the Templates list**: [WorldGen Config Window, Resources](WorldGen-Config-Window#resources-section).
- **Procedural placement flow with worked examples**: [A Guide about Biome Generation](A-Guide-about-Biome-Generation).
- **Stochastic template picks**: [Random Template Selector](#random-template-selector) and [Resource Selectors](Biome-Configurations#resource-selectors).
- **Materials referenced by foundations and ground filters**: [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list).
