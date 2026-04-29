# Multiple Shape Calculation Approaches

The four shape templates the generator ships with all read from the same underlying voxel data: blocks, materials, mesh placements, and terraforming history are stored in one common format, and each template just renders them differently. That means swapping the template a layer uses, or even mixing several templates across different LOD layers, never touches the data itself.

## What you can change without losing data

- **Per-LOD chunk type**: each LOD layer in the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) can pick a different template. Smooth on the close layer, Cubic in the middle, Basic on the distance is a typical mix, and you can change those choices at any point without affecting the saved blocks.
- **Whole-world template change**: stopping the generator, switching the chunk type on every layer, and starting again gives you a completely different look from the same world data. The cache regenerates because the geometry changed, but the save (terraformed blocks, mesh placements, custom values) carries over untouched.
- **Iterating on the look**: you can experiment with a build over a long-running save without committing to one template. The data layer is decoupled from the rendering layer.

The cache and save system handle the bookkeeping for you: the cache invalidates the visual data it stored when the rendering changes, the save keeps the player's edits, and the next run rebuilds the visual data with the new template choice.

## Where to go next

- **The four templates and their per-template options**: [Shape Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Shape-Generation) and [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools).
- **Set the chunk type per LOD**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **The cache and save layer that keeps your data**: [Save and Cache System](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System).
