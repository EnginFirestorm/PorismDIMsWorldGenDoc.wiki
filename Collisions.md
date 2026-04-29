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

## Recommendations

For most games, enable collision generation only on the two finest LOD layers: the one the player walks on and the next one out as a safety net. Distant LODs do not need collision and the bodies cost both memory and per-frame query time.

Mesh instances placed by the generator can also carry collision through their material's collision profile, so a dropped mesh with a stone material picks up stone collision automatically.

## Where to go next

- **Per-LOD collision settings**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **Per-material overrides**: [World Generator Definition, World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs).
- **Mesh placement and ISM collision**: [Instanced Static Mesh Support](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Instanced-Static-Mesh-Support).
- **Tuning collision body counts under load**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).
