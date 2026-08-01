# Multiple Shape Calculation Approaches

The four shape templates the generator ships with all read from the same underlying voxel data: blocks, materials, mesh placements, and terraforming history are stored in one common format, and each template just renders them differently. That means swapping the template a layer uses, or even mixing several templates across different LOD layers, never touches the data itself.

## What you can change without losing data

- **Per-LOD chunk type**: each layer in the [LOD stack](LOD-and-View-Range#the-lod-stack) can pick a different template. ChunkSmooth on the close layer, ChunkCubic in the middle, ChunkBasic on the distance is a typical mix, and you can change those choices at any point without affecting the saved blocks.
- **Whole-world template change**: stopping the generator, switching the chunk type on every layer, and starting again gives you a completely different look from the same world data. The cache regenerates because the geometry changed, but the save (terraformed blocks, mesh placements, custom values) carries over untouched.
- **Iterating on the look**: you can experiment with a build over a long-running save without committing to one template. The data layer is decoupled from the rendering layer.

The cache and save system handle the bookkeeping for you: the cache invalidates the visual data it stored when the rendering changes, the save keeps the player's edits, and the next run rebuilds the visual data with the new template choice.

## Where to go next

- **The four templates and their per-template options**: [Shape Generation](Shape-Generation).
- **Set the chunk type per LOD**: [LOD and View Range, Block Shape per LOD](LOD-and-View-Range#block-shape-per-lod).
- **The cache and save layer that keeps your data**: [Save and Cache System](Save-and-Cache-System).
