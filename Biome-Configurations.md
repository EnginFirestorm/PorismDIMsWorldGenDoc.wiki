# Biome Configurations

Biomes describe the visible parts of your generated world: where cliffs end and forests begin, which materials show up under what noise conditions, where templates spawn, which decorations cover the surface. Each biome is its own self-contained recipe: a domain noise that says where the biome lives, optional dual-switch noise for interior variations, generator branches that build the surface, ocean overrides if the biome should behave differently from the global ocean, and a tree of instructions that paint materials, place meshes, and spawn templates.

## Authoring biomes

The recommended way to author biomes is the **Biome Combined Panel** in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window). The panel walks you through one biome at a time:

- **Domain**: a noise field that decides where the biome is active in the world.
- **Dual Switch**: an optional second noise that picks between two interior variations, so a single biome can have two flavours that blend in or stand apart.
- **Gen A and Gen B**: the two generator branches that produce the actual surface inside the biome (one per dual-switch outcome).
- **Per-biome ocean overrides**: if this biome should override the global ocean settings (different height, different material, no ocean at all).
- **A 13-stage instruction tree**: stages of material, mesh, and template instructions that fire in order, with conditions and noise filters per instruction, so you can paint surfaces and place meshes with whatever rules you need.

The same data is also editable as a DataTable directly, but the panel makes the relationships between stages and instructions much easier to see.

## How instructions work

Each instruction stage runs in order. An instruction picks a position (a block, a layer, a region near the surface), checks its noise filter and any material or mesh filters, and applies a material change, places a mesh, or spawns a template. Reordering instructions inside a stage changes how the result composes, the panel exposes up and down arrows on each instruction so you can see the order at a glance.

The full reference for the biome row structure (every field, every flag) lives on [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table).

## Mixing and placement

Two biomes can overlap if their domain noises overlap, which gives you blends between regions. Or you can place biomes deliberately by anchoring their domain to a specific shape (a sphere, a cone, a cube), which is useful for handcrafted areas inside an otherwise procedural world. Mixed and deliberate placement can coexist: the same world can have procedural forest-grass-desert transitions and a single hand-placed boss arena.

For a guided walkthrough of building a biome from scratch, see [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).

## Where to go next

- **The full row structure**: [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table).
- **Author biomes visually**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).
- **Build a biome step by step**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Author the noise graphs that drive domains and generators**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) and [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification).
- **Where the biome list lives in the world definition**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).
