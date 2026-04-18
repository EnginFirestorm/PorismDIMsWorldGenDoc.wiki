# Welcome to the PorismDIMsWorldGenerator Wiki

This documentation covers the plugin's features and how to use them — from placing your first generator actor to customizing biomes, materials, LOD layers, and runtime terraforming.

> ⚠️ **Work in progress — not yet an official release.** The current wiki content is a rewrite-in-progress. Individual pages may still contain gaps, outdated screenshots, or descriptions that do not exactly match the shipping plugin. If something looks off, please ping us on Discord before relying on it in production: https://discord.gg/GfNJUjvGM9

![mix](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/69f88336-1ef8-49f2-ad6f-3f67ec7058e4)

## Get help

If you hit a question, bug, or odd behavior, the fastest channel is Discord: https://discord.gg/GfNJUjvGM9

---

# Before you dive in

## Beta notice

The plugin is still in beta. A few things to keep in mind:

- **Editor crashes and data loss are possible**, especially around multi-threaded edits. Report anything you see on Discord.
- **Feature descriptions may outpace implementation.** Some things hinted at in docs are planned expansions. We try to keep the wiki honest about what exists today, but if something is missing, please tell us.
- **Pricing may change leading up to release**, especially as features grow.
- **Updates may require project cleanup.** Deleting `Binaries`, `Build`, and `Intermediate` folders after updates avoids a class of issues (see [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions)).
- **Updates can shift behavior.** An update may change visuals, performance, or save compatibility. Back up your project / saves before upgrading the plugin.

## What the plugin is

A versatile 3D voxel simulator for Unreal Engine 5. It generates worlds from noise at runtime, supports modification (terraforming), LOD / streaming, collisions, shadows, multi-threading, caching, save/load, and multiplayer replication.

## Who it's for

Whether you're a beginner or an experienced C++ developer doesn't really matter — every Blueprint-relevant function is exposed with tooltips, and the plugin ships with demo content you can take apart. Beginners can have a running world in a couple of hours. C++ developers have the full source to extend or specialize.

## Any considerations?

The plugin prioritizes performance and multi-threaded throughput. That's great for players, but occasionally surprising for developers — not every Unreal feature behaves identically on a chunked voxel mesh. If you hit one of those surprises, ask on Discord; we usually have either a workaround or an upcoming fix.

---

# Features at a glance

### Noise-driven world generation

Powered by **[FastNoise2](https://github.com/Auburn/FastNoise2)**, one of the fastest CPU-side noise frameworks available (SIMD-accelerated). The plugin uses a lightly modified fork ([here](https://github.com/EnginFirestorm/FastNoise2)) and integrates tightly with FastNoise's native data format.

### [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor)

A Blueprint-scriptable wrapper around FastNoise2. ~49 noise operations exposed as Blueprint-pure functions. Build noise graphs visually inside Unreal, swap them at runtime, even expose them to players for custom worlds.

### [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window)

A dedicated Slate editor window (Window → Porism Tools → WorldGen Configuration) that replaces the default Blueprint editor for `WorldGenDef` assets. Thumbnail previews, drag-and-drop, a tree-based 12-stage biome instruction editor, DataTable sync, reference remapping on removal — the recommended entry point for most users.

### [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes)

Three editor modes ship with the plugin:

- **ChunkWorld Brush** — sculpt voxel worlds directly in the viewport with configurable shapes, continuous painting, and live preview.
- **Template Tool** — extract regions as reusable `UChunkStructureTemplate` assets and place them with rotation/mirror transforms.
- **ChunkWorld Debug Stats** — live performance monitor that auto-targets the ChunkWorld you hover over.

### Shape and style variations

Multiple chunk geometry templates ([Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools)): `ChunkBasic` (plain cubes, max performance), `ChunkCubic` (cubes with optional bevels, crumple, soft normals, re-normal), `ChunkHexagonal` (honeycomb prisms), and `ChunkSmooth` (smoothed / marching-cubes-style organic terrain). Build the look your game needs.

### Instanced Static Mesh integration

Meshes placed on blocks — trees, decorations, props — are rendered via ISM for scalable performance. Full per-instance rotation, scale, and position randomization.

### [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming)

Runtime block / mesh / custom-data reads and writes. Sync and async batch variants. Non-blocking read helper for HUDs. Fragmentation (split world into disconnected pieces), cross-world transfer, save repair utilities.

### Biome system

A flexible, order-sensitive biome pipeline ([World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table)). Each biome defines a **Domain** noise (where it lives), an optional **Dual Switch** (interior variation), **GenA / GenB** generators, per-biome ocean overrides, and a 12-array instruction system (Universal / BranchA / BranchB × Material / Mesh × Pass1 / Pass2) with filter-based conditions for material and mesh placement. Templates and decorative meshes plug in too.

### Transparency support

Selected materials can be flagged transparent; the generator adds the extra polygons so back-faces render correctly. Controlled per-LOD so you can disable it on distant layers.

### Multiple shape calculation approaches

The generator supports swapping rendering strategies, all sharing the cache and save system. You can change chunk types per LOD, or swap whole approaches by restarting the generator.

### [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools)

Custom material expressions for voxel-specific needs — triplanar mapping (blend, hard, hard-multi), polygon normal, mesh relative position, chunk material blending (up to 256 slots), chunk blend alphas. A Material Converter window automates the setup of multi-material shaders.

### Biome configuration

Flexible positioning via noise — random biome mixing or deliberate placement, your choice. Can be edited via the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) (recommended) or directly in a DataTable.

### LOD and view range configuration

Dynamic LOD, definable per layer ([World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)). Extended view distances without sacrificing gameplay performance. Automatic view-range adaptation based on frame time, clamped to configured min/max.

### Ray Tracing

Works out of the box — ray tracing actually suits the plugin better than standard shadows, because dynamic shadows on voxel terrain can be demanding. A ray-tracing segment budget prevents Shader Binding Table overflows on large worlds.

### Collisions

Per-LOD collision generation with multiple algorithms (greedy box merge, convex, hex-specific). Recommendation: enable only on the two finest LODs.

### Cache and save system

In-memory + on-disk cache for generated chunks: dramatically faster re-entry. Parallel save system for terraformed data; save folders are portable between machines. Save-repair utilities for handling asset renames gracefully.

### Replication

Server / client communication for generator state and terraforming changes, with small built-in examples. Configurable binary protocol.

### Fully multi-threaded

Multiple worker thread pools (primary / secondary / file pregeneration), each configurable. Most work stays off the game thread. Automatic load balancing via priorities.

### Multi-actor streaming

Register any number of actors via the [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) interface. Players, vehicles, bosses, cameras — each drives chunk streaming around themselves. Per-walker view-range multipliers for setting sliders and adaptive quality.

---

# Where to go next

- **First-time users**: [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) — getting the demo running and adding your own character.
- **Configuring your world**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) — the visual editor. Then [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition), [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table), [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) for the underlying structures.
- **Sculpting and templates**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes).
- **Runtime API**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor reference, and [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming).
- **Noise authoring**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) + the guides: [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification), [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Performance**: [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).
- **Chunk geometry and features**: [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools).
- **Materials**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
- **Troubleshooting**: [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) and [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions).

## Roadmap

Current development status and priorities: https://github.com/users/EnginFirestorm/projects/3/views/1
