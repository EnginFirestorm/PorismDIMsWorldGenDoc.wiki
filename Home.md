# Welcome to the PorismDIMsWorldGenerator Wiki!

This documentation aims to familiarize you with the functions and features of this World Generator, providing you with a better understanding of the product and enabling you to create wonderful worlds on your own in the future.

![mix](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/69f88336-1ef8-49f2-ad6f-3f67ec7058e4)

## First of all

If you have any problems or questions, please visit us on our Discord! We are happy to help: https://discord.gg/GfNJUjvGM9

Now, let's address some fundamental topics:

## Beta Warning

The plugin is currently in beta. While we use it ourselves and ship it as honestly as we can, there are a few things to keep in mind when you purchase or rely on it:

### Bugs leading to editor crashes or data loss

These are possible even in later releases, but we have to acknowledge an increased risk during ongoing development — especially around multi-threaded edits. If you notice anything, please report it directly on Discord.

### Missing or planned features

We document existing features here, but some descriptions may hint at additional diversity that is already visible in the actual product. Such cases are usually planned expansions. We try to keep the wiki honest about what exists today, so if something is missing or unclear, please tell us.

### Product pricing

There may be price adjustments leading up to the release, growing along with the number of features.

### Updates may require project cleanup

After a plugin update, deleting your `Binaries`, `Build`, and `Intermediate` folders before reopening the project avoids a class of issues. See [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions) for the recurring ones.

### Functionality changes

Each plugin update may bring both improvements and risks to your project. You might need to fix parts of your project after an update, or the generator's results might shift slightly. Back up your project and saves before upgrading.

## Understanding the World Generator

This product is a versatile 3D voxel simulator for Unreal Engine 5. The plugin's purpose is to enable your game to generate worlds from noise during runtime, with full support for modification (terraforming), LOD streaming, collisions, shadows, multi-threading, caching, save/load, and multiplayer replication.

## Who is the Generator For?

Whether you're a beginner or an advanced C++ developer, it doesn't matter much. All relevant configuration variables and functions are embedded, commented, and documented within Unreal's Blueprint system. With the provided example assets, even beginners can generate their first world within a few hours. Additionally, since the plugin's source code is included with the purchase, advanced C++ developers have plenty of opportunities to keep themselves engaged.

## Any Considerations?

The plugin prioritizes performance and multi-threaded throughput. While that's great for players, it might occasionally surprise developers — not every Unreal feature behaves identically on a chunked voxel mesh. If you hit one of those surprises, ask on Discord; we usually have either a workaround or an upcoming fix.

---

## What are the Features?

To avoid delving too deep, here are some brief descriptions:

### FastNoise2

One of the fastest noise frameworks developed for CPUs, benefiting from the SIMD commands available on CPUs. It offers excellent performance. Feel free to check out the repository and give it a star: [GitHub Repository Link](https://github.com/Auburn/FastNoise2), Fork: [Modified Repository Link](https://github.com/EnginFirestorm/FastNoise2).

### [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor)

Offers the possibility to prepare FastNoise scripts in Unreal. ~49 noise operations exposed as Blueprint-pure functions. Build noise graphs visually inside Unreal, swap them at runtime, even expose them to players for custom worlds. Also has the additional advantage that you can now calibrate the generator in the finished game before starting.

### [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window)

A dedicated Slate editor window (Window → Porism Tools → WorldGen Configuration) that replaces the default Blueprint editor for *WorldGenDef* assets. Thumbnail previews, drag-and-drop, a tree-based 12-stage biome instruction editor, DataTable sync, reference remapping on removal — the recommended entry point for most users.

### [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes)

Three editor modes ship with the plugin:

- **ChunkWorld Brush** — sculpt voxel worlds directly in the viewport with configurable shapes, continuous painting, and live preview.
- **Template Tool** — extract regions as reusable structure template assets and place them back with rotation and mirror transforms.
- **ChunkWorld Debug Stats** — live performance monitor that auto-targets the ChunkWorld you hover over.

### Shape generation

The generator offers a selection of multiple mesh concepts and customization options ([Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools)): plain cubes for max performance, cubes with optional bevels and soft normals, honeycomb prisms, and smoothed marching-cubes-style organic terrain. Build the look your game needs.

### Instanced Static Mesh Support

Meshes placed on blocks — trees, decorations, props — are rendered via ISM for scalable performance. Per-instance rotation, scale, and position randomization are supported. This feature will be extended in the course of the next versions.

### [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming)

The system allows for runtime world modification, offering a range of functions to replace blocks, query positions, transfer regions between worlds, fragment terrain into floating islands, and repair save data after asset renames. Sync and async batch variants are available, and there is a non-blocking read helper for HUDs.

### [Biome Configurations](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table)

You can configure the generator to define various biomes based on noise settings. Each biome has a **Domain** noise (where it lives), an optional **Dual Switch** for interior variation, **GenA / GenB** generators, per-biome ocean overrides, and a 12-array instruction system for material and mesh placement. Templates and decorative meshes plug in too. This allows for randomized mixing or deliberate placement, your choice.

### Transparence Polygons

It is possible to set the generator so that certain materials are transparent and require additional polygons accordingly. Controlled per-LOD so you can disable it on distant layers.

### Multiple shape calculation approaches

The generator supports swapping rendering strategies, all sharing the cache and save system. You can change chunk types per LOD, or swap whole approaches by restarting the generator. It is already possible to strongly influence the appearance of the mesh with the help of certain settings.

### [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools)

Custom material expressions for voxel-specific needs — triplanar mapping (blend, hard, hard-multi), polygon normal, mesh relative position, chunk material blending (up to 256 slots), chunk blend alphas. A Material Converter window automates the setup of multi-material shaders.

### [LOD and view range configuration](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)

You have complete control over the appearance and features of chunks. You can define their shape, supported features, and rendering methods. A dynamic LOD concept allows you to use extended viewing distances without significantly affecting gameplay performance. Automatic view-range adaptation based on frame time, clamped to configured min/max.

### Raytracing

Self-explanatory, though it must be said that the generator works significantly better with raytracing than without. Dynamic shadows without raytracing can generally be very demanding for the engine. A ray-tracing segment budget prevents Shader Binding Table overflows on large worlds.

### Collisions

Self-explanatory, there's really nothing more to add. Per-LOD collision generation with multiple algorithms (greedy box merge, convex, hex-specific). We recommend enabling it only on the two finest LODs.

### Cache and Save System

Stores generated chunks in memory and on disk for faster retrieval, significantly improving performance. Storage space is not an issue due to a fast compression function. Save functions are similar to caching, but specific to terraforming data — these are stored separately, allowing for easy world transfer between computers. Save-repair utilities handle asset renames gracefully.

### Replication

As usual, it's a very individual topic, but all the necessary functions for communication between server and client are provided, along with a small example and terraform support. Configurable binary protocol.

### Fully multithreaded

Supports up to 20 threads for improved performance, with most tasks handled in separate thread pools (primary / secondary / file pregeneration) to minimize impact on gameplay. There is no hard limit on the number of threads, but it's not necessarily efficient for a single generator instance to manage more.

### Multi-Actor Streaming

Register any number of actors with the generator via the [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) interface. Players, vehicles, bosses, cameras — each drives chunk streaming around itself. Per-walker view-range multipliers let you wire up setting sliders or adaptive quality.

---

## Where to go next

- **First-time users**: [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) — getting the demo running and adding your own character.
- **Configuring your world**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) — the visual editor. Then [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition), [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table), [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) for the underlying structures.
- **Sculpting and templates**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes).
- **Runtime API**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor reference, and [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming).
- **Noise authoring**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor), plus the guides [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) and [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Performance**: [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).
- **Materials**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
- **Troubleshooting**: [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) and [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions).
- **If nothing fits** — Discord is fastest: https://discord.gg/GfNJUjvGM9

## Roadmap

You can read the current status of future developments for yourself here: https://github.com/users/EnginFirestorm/projects/3/views/1
