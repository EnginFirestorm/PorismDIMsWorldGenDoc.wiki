# Welcome to the PorismDIMsWorldGenerator Wiki!

This documentation aims to familiarize you with the functions and features of this World Generator, providing you with a better understanding of the product and enabling you to create wonderful worlds on your own in the future.

![mix](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/69f88336-1ef8-49f2-ad6f-3f67ec7058e4)

## First of all

If you have any problems or questions, please visit us on our Discord! We are happy to help: https://discord.gg/GfNJUjvGM9

Now, let's address some fundamental topics:

## Understanding the World Generator

This product is a versatile 3D voxel simulator for Unreal Engine 5. The plugin's purpose is to enable your game to generate worlds from noise during runtime, with full support for modification (terraforming), LOD streaming, collisions, shadows, multi-threading, caching, save/load, and multiplayer replication.

## Who is the Generator For?

Whether you're a beginner or an advanced C++ developer, it doesn't matter much. All relevant configuration variables and functions are embedded, commented, and documented within Unreal's Blueprint system. With the provided example assets, even beginners can generate their first world within a few hours. Additionally, since the plugin's source code is included with the purchase, advanced C++ developers have plenty of opportunities to keep themselves engaged.

## Any Considerations?

The plugin prioritizes performance and multi-threaded throughput. While that's great for players, it might occasionally surprise developers, because not every Unreal feature behaves identically on a chunked voxel mesh. If you hit one of those surprises, ask on Discord; we usually have either a workaround or an upcoming fix.

The plugin is under active development, so things will keep growing and shifting between versions. We try to keep the wiki honest about what exists today, and we recommend backing up your project and saves before upgrading the plugin. After updates, deleting your `Binaries`, `Build`, and `Intermediate` folders before reopening the project avoids a class of issues. See [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions) for the recurring ones.

---

## What are the Features?

To avoid delving too deep, here are some brief descriptions:

### [FastNoise2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification)

One of the fastest noise frameworks developed for CPUs, benefiting from the SIMD commands available on CPUs. It offers excellent performance. Feel free to check out the repository and give it a star: [FastNoise2 GitHub](https://github.com/Auburn/FastNoise2), [our modified fork](https://github.com/EnginFirestorm/FastNoise2).

### [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor)

Offers the possibility to prepare FastNoise scripts directly in Unreal. Around 49 noise operations are exposed as Blueprint-pure functions. You can build noise graphs visually inside Unreal, swap them at runtime, and even expose them to players for custom worlds. The additional advantage is that you can now calibrate the generator in the finished game before starting.

### [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window)

A dedicated Slate editor window (Window → Porism Tools → WorldGen Configuration) that replaces the default Blueprint editor for *WorldGenDef* assets. Thumbnail previews, drag-and-drop, a tree-based 12-stage biome instruction editor, DataTable sync, and reference remapping on removal: the recommended entry point for most users.

### [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes)

Three editor modes ship with the plugin:

- **ChunkWorld Brush**: sculpt voxel worlds directly in the viewport with configurable shapes, continuous painting, and live preview.
- **Template Tool**: extract regions as reusable structure template assets and place them back with rotation and mirror transforms.
- **ChunkWorld Debug Stats**: live performance monitor that auto-targets the ChunkWorld you hover over.

### [Shape Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools)

The generator offers a selection of multiple mesh concepts and customization options: plain cubes for max performance, cubes with optional bevels and soft normals, honeycomb prisms, and smoothed marching-cubes-style organic terrain. Build the look your game needs.

### [Instanced Static Mesh Support](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-meshes)

Meshes placed on blocks (trees, decorations, props) are rendered via ISM for scalable performance. Per-instance rotation, scale, and position randomization are supported.

### [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming)

The system allows for runtime world modification, offering a range of functions to replace blocks, query positions, transfer regions between worlds, fragment terrain into floating islands, and repair save data after asset renames. Sync and async batch variants are available, and there is a non-blocking read helper for HUDs that returns immediately instead of waiting on disk I/O.

### [Fragmentation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming)

When a terraform edit disconnects a piece of the world (mining out the ground under a rock, cutting a bridge), the plugin can detect the disconnected sub-structure and spawn it as its own ChunkWorld actor. You decide which materials count as load-bearing, which ride along, and how small a fragment has to be to split off. Floating islands, falling rocks, and breakable structures all use this.

### [Cross-World Transfer](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming)

Move regions between two ChunkWorlds at runtime, with optional transfer of biomes, switch values, and custom block data. Useful for instancing dungeons, picking up structures, or staging a level edit on a separate generator and dropping it into the live world.

### [Chunk Templates](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#templates-as-assets)

Extract any region of your world as a reusable template asset, then place it back anywhere with rotation and mirror transforms. Templates are shareable across projects, version-control friendly (a single asset file), and survive cross-world placement when the target world has the matching materials.

### [Custom Block Values](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System#custom-block-values)

Each block can carry a small array of custom integer values for gameplay state: HP, ownership, faction, age, damage. They live alongside the block in the save, but compress out completely when they sit at their default value, so the save file stays small until the player actually starts changing things.

### [Biome Configurations](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table)

You can configure the generator to define various biomes based on noise settings. The recommended way to author biomes is the **Biome Combined Panel** in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window): a guided editor that exposes a biome's *Domain* (where the biome lives in the world), an optional *Dual Switch* for picking between two interior variations, the *GenA* and *GenB* generator branches, per-biome ocean overrides, and a 13-stage tree of material, mesh, and template instructions. The same data can also be edited as a DataTable directly, but the panel makes the relationships between stages and instructions much easier to see. The result is randomized mixing or deliberate placement, your choice.

### [Transparence Polygons](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)

It is possible to set the generator so that certain materials are transparent and require additional polygons accordingly. Controlled per-LOD so you can disable it on distant layers.

### [Multiple Shape Calculation Approaches](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools)

The generator supports swapping rendering strategies, all sharing the cache and save system. You can change chunk types per LOD, or swap whole approaches by restarting the generator.

### [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools)

Custom material expressions for voxel-specific needs: triplanar mapping (blend, hard, hard-multi), polygon normal, mesh relative position, chunk material blending (up to 256 slots), chunk blend alphas. A Material Converter window automates the setup of multi-material shaders, so you rarely have to wire the slot-blend chain by hand.

### [LOD and View Range Configuration](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)

You have complete control over the appearance and features of chunks. You can define their shape, supported features, and rendering methods. A dynamic LOD concept allows you to use extended viewing distances without significantly affecting gameplay performance. Automatic view-range adaptation based on frame time, clamped to configured min/max.

### [Raytracing](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning)

Self-explanatory, though it must be said that the generator works significantly better with raytracing than without. Dynamic shadows without raytracing can generally be very demanding for the engine. A ray-tracing segment budget prevents Shader Binding Table overflows on large worlds.

### [Collisions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)

Self-explanatory, there's really nothing more to add. Per-LOD collision generation with multiple algorithms (greedy box merge, convex, hex-specific). On top of that, every material can override the global collision profile and enabled-mode, so you can keep water non-colliding, give toxic sludge a custom profile, or attach unique behaviour to a specific block. We recommend enabling collision generation only on the two finest LODs.

### [Cache and Save System](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System)

Stores generated chunks in memory and on disk for faster retrieval, significantly improving performance. Storage space is not an issue due to a fast compression function. Save functions are similar to caching, but specific to terraforming data: these are stored separately, allowing for easy world transfer between computers. Save-repair utilities handle asset renames gracefully, so renaming or reordering materials does not corrupt existing player saves.

### [Replication](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer)

As usual, it's a very individual topic, but all the necessary functions for communication between server and client are provided, along with a small example and terraform support. Configurable binary protocol.

### [Fully Multithreaded](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning)

Supports up to 20 threads for improved performance, with most tasks handled in separate thread pools (primary, secondary, file pre-generation) to minimize impact on gameplay. There is no hard limit on the number of threads, but it's not necessarily efficient for a single generator instance to manage more.

### [Multi-Actor Streaming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker)

Register any number of actors with the generator via the Chunk World Walker interface. Players, vehicles, bosses, cameras, each drives chunk streaming around itself. Per-walker view-range multipliers let you wire up setting sliders or adaptive quality.

---

## Where to go next

- **First-time users**: [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) for getting the demo running and adding your own character.
- **Configuring your world**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) is the visual editor. Then [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition), [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table), and [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) for the underlying structures.
- **Sculpting and templates**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes).
- **Runtime API**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor reference, plus [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming).
- **Noise authoring**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor), plus the guides [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) and [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Multiplayer setup**: [Networking and Multiplayer](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer).
- **Save and cache**: [Save and Cache System](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System).
- **Performance tuning**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning) and [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).
- **Materials**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
- **Troubleshooting**: [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) and [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions).
- **If nothing fits**, Discord is fastest: https://discord.gg/GfNJUjvGM9

## Roadmap

You can read the current status of future developments for yourself here: https://github.com/users/EnginFirestorm/projects/3/views/1
