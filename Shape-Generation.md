# Shape Generation

The generator does not lock you into one block shape. You pick from four geometry templates depending on the look your game needs, and you can mix them across LOD layers so a stylised near-view sits comfortably alongside a cheaper distant view. The four templates share the cache and save system, so the choice of shape does not affect persistence.

## The four templates

- **Plain cubes (ChunkBasic)**: axis-aligned cube blocks with no optional features. The cheapest path, the best polygon-optimisation ratio, and the classic Minecraft-style look. Pick this for performance-critical layers, mobile builds, or distant LODs.
- **Cubes with bevels and soft normals (ChunkCubic)**: cube blocks with optional bevels (chamfered edges), crumple (random per-vertex offsets for an imperfect look), soft normals (smooth shading across faces), and a re-normal pass that corrects lighting after the deformations. A safe general-purpose default that covers most stylised games.
- **Hexagonal prisms (ChunkHexagonal)**: each block is a six-sided column, producing honeycomb-style terrain. Useful for strategy-style games, magic or arcane aesthetics, or anything that wants a non-square grid.
- **Smoothed organic terrain (ChunkSmooth)**: a smoothed grid of corner, face, and edge vertices that produces marching-cubes-style organic surfaces. Suited to natural landscapes, caves, and anything that should not look blocky up close.

Each template comes with its own optional features (bevels and crumple on Cubic, polygon density and refine passes on Smooth, none on Basic and Hexagonal) and its own recommended collision algorithm. The full per-template reference lives on [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools).

## Picking per LOD

You set the chunk type per LOD layer in the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table). A common layout is Smooth on the closest layer where the player sees the surface, Cubic in the middle as the polygon budget tightens, and Basic on the distant layers where the geometry just has to suggest a silhouette. Mixing templates across LODs is supported and does not cost anything beyond the per-template features themselves.

For details on how multiple templates coexist, see [Multiple Shape Calculation Approaches](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multiple-Shape-Calculation-Approaches).

![TODO: Side-by-side comparison of the four chunk types showing the same terrain rendered with each template.]()

## Where to go next

- **Per-template options and properties**: [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools).
- **Mixing templates across LODs**: [Multiple Shape Calculation Approaches](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multiple-Shape-Calculation-Approaches).
- **Per-LOD configuration table**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **Materials and shading on top of the geometry**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
