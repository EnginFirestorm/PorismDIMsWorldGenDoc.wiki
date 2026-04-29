# Structure Templates

Structure templates are reusable assemblies of blocks and decorative meshes that the generator can place into your world at specific locations. Unlike procedural terrain generation, templates give you precise control over their placement and composition.

## What Are Structure Templates?

A structure template is a single asset file containing:
- A collection of blocks (with materials) arranged in 3D space
- Decorative or functional meshes positioned relative to those blocks
- Metadata controlling how the template is placed and rotated

The key distinction: **templates are block-precision**. When placed, a template's anchor lands on an exact block coordinate in world space, not aligned to chunk boundaries. This gives you sub-chunk control over placement.

## Creating Templates

To create a structure template:

1. Enter the **Template Tool** in [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#template-tool-modular)
2. Build your structure by placing blocks and meshes in the editor
3. Use the Tool to extract and save the structure as a template asset
4. The asset stores block data and mesh offsets in a compact, version-control-friendly format

## Placement Methods

Structure templates can be placed in two ways:

### Manual Placement (Editor)
Use the Template Tool to manually position a template at any location in your world. This is useful for handcrafted structures like buildings, landmarks, or puzzle elements.

### Procedural Placement (Generation)
Reference a template from a biome's configuration. During world generation, the biome can spawn multiple instances of the template using procedural rules:
- **Spawn Noise**: A 3D noise function determines where templates attempt to spawn within the biome
- **Foundation Validation**: The generator checks that ground conditions are suitable before placement
- **Random Transforms**: Each placement can be randomly rotated and mirrored

See [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) for biome template configuration.

## Block precision

Templates are anchored to block coordinates, not chunk boundaries. The anchor point (controlled by *Anchor Offset*) can be placed at any block within the template's bounds. The result is that templates land on the exact block under your cursor (or under the procedural spawn point), they can overlap each other on partial blocks, and the transform options below preserve the block-level alignment of the original template.

## Transformation

When placing a template, you can apply transformations:

### Rotation
- Supported in 90-degree increments per axis
- Applied independently on X, Y, and Z axes
- Useful for orienting structures to match terrain or aesthetic requirements

### Mirroring
- Optional random mirroring on X, Y, or Z axes
- Can be enabled independently per axis
- Helps create visual variety with the same template

These transformations preserve block-level alignment.

## Foundation Validation

Before placing a template procedurally, the generator validates ground conditions using one of four modes:

| Mode | Behavior |
|------|----------|
| **None** | No ground check; placement always attempts |
| **Center Only** | Checks only the template's anchor point |
| **Corners Only** | Checks the four corner points of the template footprint |
| **Grid** | Checks a configurable grid of points (GridSpacing controls density) |

When a ground check fails (uneven terrain, gaps, etc.), the system can fill gaps below the template by placing **foundation blocks** up to a maximum depth.

## Asset Format

Structure templates are stored as single asset files. This format ensures:
- Clean version control integration (single blob, no external dependencies)
- Portability between worlds (if materials and meshes exist in the target world)
- Efficient runtime loading during generation

## Cross-World Placement

A template asset can be placed in different worlds, provided:
- The target world contains the same material definitions (by index or name)
- The target world contains the same mesh assets
- Environmental conditions (scale, coordinate systems) are compatible

If materials or meshes are missing in the target world, placement will fail with an error.

## Procedural placement configuration

When you reference a template from a biome, you add a Biome Template entry to that biome's template list and configure how it should spawn. The main pieces of configuration are a Spawn Noise field that decides where the template attempts to spawn (3D FastNoise; the template is placed wherever the noise crosses a positive value), a foundation-material and ground-filter pair that controls what counts as suitable ground, and the optional override of the template's default rotation, mirror, and surface-detection settings on a per-biome basis.

See [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) for the procedural-generation flow end to end.

## Key settings at a glance

- **Anchor Offset**: block coordinates relative to the template bounds, controlling the placement anchor.
- **Grid Spacing**: spacing in blocks between foundation validation checks in Grid mode (default 4 blocks).
- **Random Rotation X / Y / Z**: per-axis stepping mode (None, Step 90°, Step 180°).
- **Random Mirror X / Y / Z**: per-axis random mirroring.
- **Ground Check Mode**: None, Center, Corners, or Grid.
- **Height Ignore Threshold**: small height differences in blocks that the validator tolerates without rejecting placement.
- **Max Foundation Depth**: maximum depth in blocks the system is willing to fill with foundation material to make ground match.

The full property reference lives on [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).

## Where to go next

- **Create templates in the editor**: [Editor Modes, Template Tool](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#template-tool-modular).
- **Configure templates inside a biome**: [Biome Configurations](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Biome-Configurations) and [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table).
- **Full property reference**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).
- **Procedural generation flow with templates**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
