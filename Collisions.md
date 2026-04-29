# Collisions

The generator builds collision geometry per LOD layer alongside the rendered mesh. Several algorithms are available so you can pick the one that matches the chunk type and the kind of physics interactions your game needs.

## Algorithms

- **Box (greedy box merge)**: combines axis-aligned blocks into the smallest possible set of box bodies. Cheap, fast queries, ideal for cubic chunk types.
- **Convex**: convex tetrahedra. Works for beveled and crumpled chunks where the surface is no longer axis-aligned.
- **Hex-specific (Hex Box, Hex Box 5)**: shaped specifically for hexagonal chunk geometry, with a five-primitive variant for non-equilateral hexes.

The choice is made per LOD layer, so you can have a different algorithm on the playing surface than on the distant layers. The full table of options lives on the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) page.

## Per-material overrides

On top of the per-LOD setting, every material can override the global collision profile and the collision-enabled mode. That lets you keep specific blocks from colliding (water that the player can swim through), give certain materials a custom profile (toxic sludge that triggers damage volumes), or attach unique behaviour to a single block type. The material-level settings win over the LOD-level settings when both are present.

The override fields live on the World Material Defs entries; see [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) for the full reference.

## Tracing for specific materials
A common pattern is wanting traces that only hit certain world materials. For example, a "block detection" trace that ignores everything except solid terrain, or a tool-specific trace that only registers on harvestable materials. The right way to set this up is with a Trace Channel.

Create a new trace channel under Project Settings → Engine → Collision → Trace Channels with default response Ignore. Then create a collision profile that Blocks that trace channel, and assign that profile to the materials you want to be hittable via the per-material override described above. From Blueprint or C++, use LineTraceByChannel (or its sphere/box variants) with your new trace channel. Only materials carrying the blocking profile will return hits while everything else in the world is silently ignored.

Object channels can look like a tempting alternative because the editor exposes them in the same Collision panel, but they behave differently. LineTraceForObjects filters hits by the component's ObjectType, not by the response table, so giving a material a profile that blocks a custom object channel will not make LineTraceForObjects find it unless the component's ObjectType is also changed, which the per-material override does not do. Stick with trace channels for trace-side filtering and you'll avoid the mismatch.

## Recommendations

For most games, enable collision generation only on the two finest LOD layers: the one the player walks on and the next one out as a safety net. Distant LODs do not need collision and the bodies cost both memory and per-frame query time.

Mesh instances placed by the generator can also carry collision through their material's collision profile, so a dropped mesh with a stone material picks up stone collision automatically.

## Where to go next

- **Per-LOD collision settings**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **Per-material overrides**: [World Generator Definition, World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs).
- **Mesh placement and ISM collision**: [Instanced Static Mesh Support](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Instanced-Static-Mesh-Support).
- **Tuning collision body counts under load**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).
