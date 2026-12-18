### What is a "Detail Level"?

A Detail Level is one row of the [LOD stack](LOD-and-View-Range#the-lod-stack), one LOD layer of the generator. The stack lists them coarsest-first: row 0 is the lowest-detail layer (farthest from the player), the last row is the highest-detail layer (the one you play on).

Detail Level 0 has a special status. It's the structural base for many generator operations: a coarser parent chunk stays visible until all its finer child chunks are ready, and only then the children take its place. Gameplay happens on the finest layer, so design your game so actors never leave the area where that layer is loaded.

<p><img width="896" alt="Top view of three Detail Levels around a walker: large chunks of Detail Level 0 reach farthest, finer chunks cover less ground, the last and finest level surrounds the walker" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Frequently-Asked-Questions/detail-levels.png" /></p>

### What should I pay attention to for materials?

It depends on the look you're going for:

- **Realistic / smooth transitions.** Use [Multi Material](Multi-Material-and-Seamless-Material-Blending#per-lod-activation) on the finest LODs with a Material Index per block. It works on [ChunkSmooth](Shape-Generation#chunksmooth) layers only. One master material blends up to 256 slots smoothly across block boundaries. The [Build Multi-Material](Material-Tools#part-1-build-multi-material) button builds this setup for you.
- **Classic / planar look.** Use separate [World Materials](Multi-Material-and-Seamless-Material-Blending#the-materials-list) per block type, no multi-material. Faster on the GPU, but hard edges between adjacent materials.

<p><img width="896" alt="The multi-material example map from one camera: separate World Materials per block give patches with hard edges, Multi Material lets the ground materials run into each other" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Frequently-Asked-Questions/planar-and-multi-material.jpg" /></p>

A constraint with multi-materials: use `WorldPosition` or `LocalPosition` nodes for textures, not `TexCoord`. The texture coordinates are packed with per-block data and won't give you what you expect. Same rule applies to custom material expressions in the [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) suite, they're designed around WorldPosition/LocalPosition.

### How do I author noise for biomes?

Three options, in order of convenience:

1. **[Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor)**: a Blueprint-scriptable version of the FastNoise2 node graph. Editable in Unreal, can be swapped at runtime, and supports player-controlled world creation if you want.
2. **[WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window)** noise pickers, a lot of fields in biome editing accept either a Blueprint Noise Editor reference or a raw FastNoise2 Base64 string.
3. **The [FastNoise2 NoiseTool](https://github.com/Auburn/FastNoise2/releases)**: the external authoring tool from the FastNoise2 project. Export a Base64 string and paste it into a noise field.

Whichever you pick, you are not locked in. The menu on every noise field converts a graph between Blueprint, FastNoise2 string and a readable text form, see [Noise Text Format](Noise-Text-Format), and a finished noise can be baked into a [Height Map](Height-Maps). The [Noise Preview](Noise-Preview) window shows any of them as a 2D slice and as a small running world while you edit.

The [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) page walks through common noise building blocks, [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) covers how to combine them into full biomes.

### The generator is stuttering, where do I start?

Open the [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) overlay or the [Debug Stats tool](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#debug-stats) and check:

- **Threads, first number**. Persistently high = primary pool is full. Movement too fast, thread count too low, or cache cold.
- **ChunkTasksOpen**. Persistently &gt;100 = queue growing faster than threads can drain it.
- **PolyCount**. Climbing without bound = too many chunks with too much detail.
- **DriveSave and MeshSave on the `RAM` line**. Large = terraforming data accumulating in RAM. Trigger a save with the **Manual Save** node, or check that Auto Save is on.

<p><img width="896" alt="The overlay of Show Debug Data with the lines to check first marked: PolyCount, Threads with ChunkTasksOpen, and the RAM line" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Frequently-Asked-Questions/hud-stutter-lines.png" /></p>

Tuning guide:

- Enable [UseCache](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) with a sensible [MaxCacheMemUse](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache). Huge difference on re-entry.
- Raise [Max File Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads) so the file-pregen pipeline has more threads to warm the cache ahead of the player.
- Try the **Recommended** tier in the [WorldGen Render Settings](Performance-Tuning#worldgen-render-settings) window when the frame time is the problem rather than the generator.
- Lower [Sector Count](LOD-and-View-Range#per-layer-view-range) on distant LODs if visual range is overly generous for the platform.
- Reduce the number of overlapping biomes, see the "less is more" note on [Biome Configurations, Performance recommendations](Biome-Configurations#performance-recommendations).

### How do I add a playable character that the generator tracks?

Any actor can drive chunk streaming by implementing the [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) interface and registering itself with the generator on begin play. See the [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) page for a worked example using a ThirdPersonCharacter.

### I renamed a material, will my existing saves still work?

Not automatically. Material / mesh / biome **indices** are what get written to save files, so renaming or reordering asset references can desync the save. The generator provides utilities for this: `ReadSaveMaterialMapping`, `ValidateSaveMapping`, `RemapSaveIndices`, `WriteSaveMaterialMapping`: see the [Save Repair](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#save-repair-and-migration) section on the Terraforming page.

Prevention is simpler: [every material belongs in the Materials list](Multi-Material-and-Seamless-Material-Blending#every-material-belongs-in-the-list) from the start, which pins the indices before the first save exists.

### Can I have multiple generators in the same level?

Yes. The [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor is a regular `AActor`, so you can have as many as the hardware supports. Each one has its own thread pool, cache, and save folder, use separate [Cache Target](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) and [Save Target](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) paths so they don't step on each other.

Common use cases: split a main world and a "cut-off piece" from the fragmentation system (see [CheckAndFragmentWorld](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#fragmentation)), or run a simulation ChunkWorld side-by-side with a rendering one.

### How do I enable ray tracing?

Toggle per-LOD via `Shadows` + engine-level ray tracing. The engine side is two rows in the [WorldGen Render Settings](Performance-Tuning#worldgen-render-settings) window, **Hardware Ray Tracing** and **Ray Tracing Proxies**. The plugin maintains a ray-tracing segment budget ([Max Ray Tracing Segments](World-Generator#max-ray-tracing-segments) on the actor) to prevent GPU Shader Binding Table overflows, if the active world overflows, new chunks skip RT geometry and the Output Log reports it with a warning tagged `[RT-CAP DENIED]`.

### How do I give my world a different graphic style?

With a [Style Pack](WorldGen-Config-Window#style-section). A pack replaces the meshes and materials of a world definition, and if you want its block shape and its fog as well, while terrain, biomes and saves stay the same. Set **Active Style** on the Style page of the Config Window, or call **Set Style** on the generator before it starts. **New Style From Current** turns what you have today into a first pack to start from.

### What happens when I update from 1.0.3?

Make a backup first. The editor then offers to convert your old noise strings once, the generated caches are rebuilt once while your saved changes to the world are kept, and terrain can look slightly different, most of all on distant LOD layers. The full list is under [Updating from 1.0.3 to 1.1.0](Known-bug-and-solutions#updating-from-103-to-110).

### The generator does not start, what do I check?

Read the Output Log first. Before a world starts, the generator checks its definition. When a check fails it stops, shows a red message on screen and names every problem it found. The last log line reads `StartGen ABORTED: <N> index errors in WorldGenDef '<name>'`, and the lines above it say what to fix:

- **An index that points nowhere.** An instruction, an ocean material or a random selector names a material or mesh index the lists do not have, or an entry of the Meshes list has lost its mesh asset. Fix the entry in the [WorldGen Config Window](WorldGen-Config-Window).
- **`RefinePasses=... requires BlockCount ...`** A ChunkSmooth layer needs a [Chunk Block Size](LOD-and-View-Range#chunk-block-size) of at least [Refine Passes](Shape-Generation#refine-passes) + 4 on every axis that is not flat.
- **`BlockCount ... must be even`** A layer with a [Shape Upscale Mode](LOD-and-View-Range#shape-upscale-mode) needs an even Chunk Block Size.
- **`ChunkFactor ...`** A chunk of that layer came out smaller than one base chunk. Raise **Chunk Size Multi**, which must not go below 1, or **Block Size Multi** on that layer.

Two more stops have a message of their own:

- A dialog **VirtualThreadStack (N MiB) is too small** names the value to set in [Virtual Thread Stack](World-Generator#virtual-thread-stack).
- `Save chunk-layout validation FAILED` and `Save mapping validation FAILED` mean the world has a save that no longer fits its definition. When the chunk layout changed, delete the save folder. When the material or mesh lists changed, repair the save with the [Save Repair](Terraforming#save-repair-and-migration) functions or delete it. The layout check runs in the editor only.

### I edited the LOD layers or biomes and the world ignores it

Check whether the definition has a DataTable linked. A **Chunks DataTable** or **Biomes DataTable** with at least one row wins, and the internal list is then not read at all. The [WorldGen Config Window](WorldGen-Config-Window#datatable-workflow) always edits the list that is in use and names it in the tree and in the Biomes Overview. The trap is an edit made somewhere else, in the Details panel or in the class defaults of the Blueprint, to the list that is not in use.

### Use Multi Material is on, but nothing changes

Multi-material rendering exists for [ChunkSmooth](Shape-Generation#chunksmooth) layers only. On a Basic, Cubic or Hexagonal layer the generator ignores [Use Multi Material](LOD-and-View-Range#use-multi-material) without a message and draws the layer with its separate materials.

### My multi-material ground shows the grey default material on Windows

The master material of the group binds more textures than DirectX 12 allows in one shader. About twenty materials with three textures each are enough for that. Vulkan binds more, so the same world can look right on Linux. Set the group's **Texture Layout** to *Packed* or *Texture Arrays* and build again, see [Texture limits](Multi-Material-and-Seamless-Material-Blending#texture-limits).

### The water surface of my smooth world is uneven

[Crumple](Shape-Generation#crumple-1) moves every vertex of a ChunkSmooth layer a little, and that includes the vertices of a water surface. Switch on **Empty Lock Axis Z** on the water material, see [Empty / Transparent Lock Axis](Multi-Material-and-Seamless-Material-Blending#empty--transparent-lock-axis-x--y--z). The vertices where the water meets air then keep their height and the surface stays level.

### Smooth terrain looks faceted, how do I get round shapes?

The plugin's own block class for ChunkSmooth starts with [Crumple](Shape-Generation#crumple-1) on and [Use Soft Normals](Shape-Generation#use-soft-normals-1) off, which gives an irregular surface with flat shading. For round shading switch Crumple off and Use Soft Normals on in the **Block Definition** of the LOD layer.

### A biome instruction behaves differently in the distance

**Range** and **Thickness** count blocks of the base size. On a coarser LOD layer the generator divides both by the layer's block factor and drops the remainder. On a layer whose blocks are four times as large, a Range of `8` becomes 2 of those larger blocks, which is the same distance. A Range of `6` becomes 1 and loses a third of its reach, and a Range below `4` becomes `0`. When a rule looks right nearby and wrong far away, compare its two values with the block factor of the far layer. See [Thickness and Range](Biome-Configurations#thickness-and-range).

### The frame rate drops when the wind moves trees and grass

Wind is World Position Offset. While it moves the instanced and deco meshes, Unreal redraws their shadow map pages every frame. Two settings of the [LOD layer](LOD-and-View-Range#instanced-mesh-collision-and-shadows) decide how much that costs:

- **IM Shadow Cache** on *Rigid* stops the redraw. The meshes still sway, their shadows stand still.
- **IM Wind Disable Distance** ends the wind beyond a distance from the camera, and the redraw with it.

For the whole project, the row **Shadow Sway Reach** in the [WorldGen Render Settings](Performance-Tuning#worldgen-render-settings) window sets how far from the camera the shadows sway along. A red on-screen line `[VSM] Non-Nanite Marking Job Queue overflow` comes from the engine's virtual shadow maps and not from the plugin. Its own text says that performance may be affected.

### My own mesh materials are grey in the packaged game

A material carries a usage flag for every way it is drawn, **Used with Nanite** for a Nanite mesh for example. The editor sets a missing flag by itself the moment it needs it, so everything looks right there. A packaged game cannot do that and draws the default material instead. Its log names each case: `Material <name> missing usage flag <flag>! Default Material will be used in game.` Open the material, tick the flag under **Usage**, and save it.

### Where's the Discord?

https://discord.gg/GfNJUjvGM9, best place for real-time questions, bug reports, feature requests, and build notes.
