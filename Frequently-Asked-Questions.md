### What is a "Detail Level"?

A Detail Level is one row of the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) — one LOD layer of the generator. The table lists them coarsest-first: row 0 is the lowest-detail layer (farthest from the player), the last row is the highest-detail layer (the one you play on).

Detail Level 0 has a special status. It's the structural base for many generator operations: a child chunk can't be shown until its coarser parent in the previous layer has been fully loaded and hidden. The gameplay surface happens at the last level — design your game so actors never leave that level.

### What should I pay attention to for materials?

It depends on the look you're going for:

- **Realistic / smooth transitions.** Use a [Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#busemultimaterial) on the finest LODs with a [Material Index](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) per block. One master material blends up to 256 slots smoothly across block boundaries. The [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools#material-converter-window) window builds this setup for you.
- **Classic / planar look.** Use separate [World Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) per block type — no multi-material. Faster on the GPU, but hard edges between adjacent materials.

A constraint with multi-materials: use `WorldPosition` or `LocalPosition` nodes for textures, not `TexCoord`. The texture coordinates are packed with per-block data and won't give you what you expect. Same rule applies to custom material expressions in the [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) suite — they're designed around WorldPosition/LocalPosition.

### How do I author noise for biomes?

Three options, in order of convenience:

1. **[Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor)** — a Blueprint-scriptable version of the FastNoise2 node graph, with ~49 exposed node types. Editable in Unreal, can be swapped at runtime, and supports player-controlled world creation if you want.
2. **[WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window)** noise pickers — a lot of fields in biome editing accept either a Blueprint Noise Editor reference or a raw FastNoise2 Base64 string.
3. **The [FastNoise2 NoiseTool](https://github.com/Auburn/FastNoise2/releases)** — the external authoring tool from the FastNoise2 project. Export a Base64 string and paste it into a noise field.

The [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) page walks through common noise building blocks; [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) covers how to combine them into full biomes.

### The generator is stuttering — where do I start?

Open the [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) overlay or the Debug Stats editor mode and check:

- **Threads — first number**. Persistently high = primary pool is full. Movement too fast, thread count too low, or cache cold.
- **ChunkTasksOpen**. Persistently &gt;100 = queue growing faster than threads can drain it.
- **PolyCount**. Climbing without bound = too many chunks with too much detail.
- **MemorySaveSize**. Large = terraforming data accumulating in RAM. Trigger a save.

Tuning guide:

- Enable [UseCache](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) with a sensible [MaxCacheMemUse](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache). Huge difference on re-entry.
- Raise [File Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads) so the file-pregen pipeline has room to warm the cache ahead of the player.
- Lower [Sector Count](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#sector-count) on distant LODs if visual range is overly generous for the platform.
- Reduce the number of overlapping biomes — see the "less is more" note on [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table).

### How do I add a playable character that the generator tracks?

Any actor can drive chunk streaming by implementing the [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) interface and registering itself with the generator on begin play. See the [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) page for a worked example using a ThirdPersonCharacter.

### I renamed a material — will my existing saves still work?

Not automatically. Material / mesh / biome **indices** are what get written to save files, so renaming or reordering asset references can desync the save. The generator provides utilities for this: `ReadSaveMaterialMapping`, `ValidateSaveMapping`, `RemapSaveIndices`, `WriteSaveMaterialMapping` — see the [Save Repair](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#save-repair-and-migration) section on the Terraforming page.

Prevention is simpler: if you uncheck [Only Transparent Usage](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#only-transparent-usage), every material has to be explicitly listed in [World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs), which pins the indices.

### Can I have multiple generators in the same level?

Yes. The [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor is a regular `AActor`, so you can have as many as the hardware supports. Each one has its own thread pool, cache, and save folder — use separate [Cache Target](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) and [Save Target](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) paths so they don't step on each other.

Common use cases: split a main world and a "cut-off piece" from the fragmentation system (see [CheckAndFragmentWorld](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#fragmentation)), or run a simulation ChunkWorld side-by-side with a rendering one.

### How do I enable ray tracing?

Toggle per-LOD via `Shadows` + engine-level ray tracing. The plugin maintains a ray-tracing segment budget ([Max Ray Tracing Segments](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) on the actor) to prevent GPU Shader Binding Table overflows — if the active world overflows, new chunks silently skip RT geometry. Monitor `TotalRayTracingSegments` in Debug Stats.

### Where's the Discord?

https://discord.gg/GfNJUjvGM9 — best place for real-time questions, bug reports, and build notes.
