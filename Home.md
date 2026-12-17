# Welcome to the PorismDIMsWorldGenerator Wiki!

This documentation aims to familiarize you with the functions and features of this World Generator, providing you with a better understanding of the product and enabling you to create wonderful worlds on your own in the future.

![mix](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/69f88336-1ef8-49f2-ad6f-3f67ec7058e4)

## First of all

If you have any problems, questions, or feature requests in regards to the plugin, feel free to reach out to us on our Discord! We are happy to help, and we gladly pick up feature requests: https://discord.gg/GfNJUjvGM9

Now, let's address some fundamental topics:

## Understanding the World Generator

This product is a versatile 3D voxel simulator for Unreal Engine 5. It generates worlds from noise at runtime and lets you keep full runtime control: terraform blocks, stream chunks across LOD layers, place meshes and structures. Multi-threading, caching, save/load, collisions, shadows, and multiplayer replication are built in, so you can focus on gameplay while the generator handles the heavy lifting. The plugin currently supports **Unreal Engine 5.7 and 5.8** and ships for Windows 64-bit, Linux, Linux ARM64, and Android.

There is also a **[Lite Version](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Lite-Version)**, the same generator cut down to what a single-player game needs. This wiki documents the full product, and that page lists exactly which features Lite leaves out.

## Who is the Generator For?

Whether you're a beginner or an advanced C++ developer, it doesn't matter much. All relevant configuration variables and functions are embedded, commented, and documented within Unreal's Blueprint system. With the provided example assets, even beginners can generate their first world within a few hours. Additionally, since the plugin's source code is included with the purchase, advanced C++ developers have plenty of opportunities to keep themselves engaged.

## Any Considerations?

The plugin prioritizes performance and multi-threaded throughput. While that's great for players, it might occasionally surprise developers, because not every Unreal feature behaves identically on a chunked voxel mesh. If you hit one of those surprises, ask on Discord, we usually have either a workaround or an upcoming fix.

The plugin is under active development, so things will keep growing and shifting between versions. We try to keep the wiki honest about what exists today, and we recommend backing up your project and saves before upgrading the plugin. After updates, deleting your `Binaries`, `Build`, and `Intermediate` folders before reopening the project avoids a class of issues. See [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions) for the recurring ones.

---

## What are the Features?

To avoid delving too deep, here are some brief descriptions:

### [FastNoise2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/FastNoise2)

One of the fastest noise frameworks developed for CPUs, benefiting from the SIMD commands available on CPUs. It offers excellent performance. We ship **v1.1.1**, on a fork that adds fifteen nodes of our own (erosion, billow and hybrid-multifractal fractals, response curves, slope, box and sphere domains, and cheap fixed-configuration cellular variants). Content written for the older library is carried across by a one-time conversion. Feel free to check out the repository and give it a star: [FastNoise2 GitHub](https://github.com/Auburn/FastNoise2), [our modified fork](https://github.com/EnginFirestorm/FastNoise2).

### [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor)

Offers the possibility to prepare FastNoise scripts directly in Unreal. 97 noise operations are exposed as Blueprint-pure functions, across seven categories including six shorthand bundles for the patterns you build over and over. You can build noise graphs visually inside Unreal, swap them at runtime, and even expose them to players for custom worlds. The additional advantage is that you can now calibrate the generator in the finished game before starting.

### [Noise Preview](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Noise-Preview)

A noise field is a text box, and a text box tells you nothing about the world it describes. The Noise Preview window shows a 2D slice of the field as an image and, beside it, a small world generated from that same field by the real generator. Dock it next to a noise Blueprint's node graph and the picture follows every compile, so an edit and its consequence are on screen together. Bake either half straight into a height map when it looks right.

### [Noise Text Format](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Noise-Text-Format)

A noise graph exists in three interchangeable forms: a Blueprint, a compact FastNoise2 string, and readable `.fnoise` text. Every noise field carries a menu that converts between all three, in either direction, including building a fresh Blueprint asset from whatever is on the clipboard. The text form is the one you can actually read, review, put in a diff, or paste into a chat when you want somebody to change something for you. Nothing is stored before the library itself has accepted it, so a bad paste leaves the field exactly as it was.

### [Height Maps](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Height-Maps)

Bake a noise graph into a fixed field of values on the block grid, then read it instead of computing it. That is how a continent you drew by hand, a landscape sculpted in another tool, or a 16-bit heightmap from anywhere at all becomes terrain, and it is markedly cheaper than the graph it replaces (a nearest-filtered 2D map is one memory read). Every noise field in the config window has a height map lane that either replaces the noise or folds into it with Add, Multiply, Min, or Max. Baking also writes an ordinary texture asset, so the road runs both ways: out to UE's Landscape and other tools, and back in again.

### [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window)

A dedicated Slate editor window (Window → Porism Tools → WorldGen Configuration) that brings every part of a world configuration into one place. Instead of digging through hundreds of nested properties on a Blueprint asset, you get a tree view that walks you through biomes, materials, meshes, templates, and LOD layers. Every asset slot shows a thumbnail, drag-and-drop swaps things in seconds, and removing an entry remaps every reference that pointed at it so your biomes do not silently break. We recommend it as the default way to author a world, the underlying assets stay editable in their normal Blueprint or DataTable form for anything advanced.

### [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes)

One editor mode, **ChunkWorld Tools**, takes over the viewport so you can interact with a ChunkWorld directly, and a row of buttons at the top of its panel switches between five tools. They cover sculpting voxels and meshes with a configurable brush, extracting reusable regions into [Structure Templates](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Structure-Templates) and placing them back with rotation and mirror transforms, baking a noise graph into a [Height Map](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Height-Maps), exporting a marked region into standard `UStaticMesh` assets, and a live performance monitor that auto-targets whichever ChunkWorld you hover over.

### [Generator Variants](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Generator-Variants)

The ChunkWorld actor exists in four levels of capability, so you can pick the smallest one that covers what your game actually needs and skip the runtime cost of the rest. The lightest variant is enough for small fixed-size worlds that fully load on demand. Adding save/load, custom per-block data, and chunk-lifecycle events comes with the next level. Above that you get streaming and walker-based view-range management for large worlds, and the full variant on top brings the procedural generation pipeline, file caching, and startup templates. When you place an actor or pick a parent class for your own subclass, you choose how much machinery to bring along, properties documented across the wiki are tagged with the level they belong to so you always know which variant exposes them.

### [Shape Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Shape-Generation)

The generator offers a selection of multiple mesh concepts and customization options: plain cubes for max performance, cubes with optional bevels and soft normals, honeycomb prisms, and smoothed marching-cubes-style organic terrain. Build the look your game needs.

### [Multiple Shape Calculation Approaches](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multiple-Shape-Calculation-Approaches)

The generator supports swapping rendering strategies, all sharing the cache and save system. You can change chunk types per LOD layer, or swap the whole approach by restarting the generator. Because every approach reads from the same underlying voxel data, you never lose blocks, materials, or terraforming history when switching strategies.

### [Instanced Static Mesh Support](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Instanced-Static-Mesh-Support)

Meshes placed on blocks are rendered via Instanced Static Mesh for scalable performance, with per-instance rotation, scale, and position randomization. They cover everything from decoration (trees, grass, props) to building blocks with their own collision profile, and a per-instance offset lets them sit centered, raised, or half-buried in the ground.

### [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming)

The world is editable at runtime. Set or clear blocks at any position, place and remove meshes, write custom per-block values for gameplay state, and read back everything the same way. Single-block calls and batch variants both exist, so you can swing a pickaxe one block at a time or drop an explosion that touches a few thousand blocks in one frame, and there is a non-blocking read variant for HUDs that returns immediately instead of waiting on disk I/O. All edits respect the cache and save system, so changes survive a session and replicate cleanly across machines.

### [Fragmentation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Fragmentation)

When a terraform edit disconnects a piece of the world (mining out the ground under a rock, cutting a bridge), the plugin can detect the disconnected sub-structure and spawn it as its own ChunkWorld actor. You decide which materials count as load-bearing, which ride along, and how small a fragment has to be to split off. Floating islands, falling rocks, and breakable structures all use this.

### [Structure Templates](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Structure-Templates)

Extract any region of your world as a reusable template asset, then place copies back anywhere with rotation and mirror transforms. Templates are placed at block precision (not chunk precision), so a small house drops onto the exact block you point at. They are shareable across projects, version-control friendly (a single asset file), and survive cross-world placement when the target world has the matching materials. Structures bigger than a single chunk spawn through their own [multi-chunk path](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Structure-Templates#large-templates-multi-chunk).

### [Custom Block Values](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Custom-Block-Values)

Each block can carry a small array of custom integer values for gameplay state: HP, ownership, faction, age, damage. They live alongside the block in the save, but compress out completely when they sit at their default value, so the save file stays small until the player actually starts changing things.

### [Biome Configurations](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Biome-Configurations)

You can configure the generator to define various biomes based on noise settings. The recommended way to author biomes is the **Biome Combined Panel** in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window): a guided editor that exposes a biome's *Domain* (where the biome lives in the world), an optional *Dual Switch* for picking between two interior variations, the *Gen A* and *Gen B* shape noises that switch selects between, per-biome ocean overrides, and 12 instruction stages plus a template stage for material, mesh, and structure placement. The same data can also be edited as a DataTable directly, but the panel makes the relationships between stages and instructions much easier to see. The result is randomized mixing or deliberate placement, your choice.

### [LOD and View Range Configuration](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/LOD-and-View-Range)

You have complete control over the appearance and features of chunks. You can define their shape, supported features, and rendering methods. A dynamic LOD concept allows you to use extended viewing distances without significantly affecting gameplay performance. Automatic view-range adaptation based on frame time, clamped to configured min/max.

### [Flat Worlds and Planets](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Flat-Worlds-and-Planets)

By default, the World Generator treats +Z as up and lays terrain out on a flat axis grid. **Planet Mode** on the WorldGenDef switches "up" to a radial direction from the world origin, which unlocks the around-center ocean mode and aligns decoration meshes to the surface normal of the planetoid rather than to world Z. The terrain shape itself still comes from your noise graphs: building a sphere is up to you, Planet Mode just lets the related systems behave consistently with a radial concept of up. The per-axis behavior controls (each X, Y, Z axis can be set to follow the player infinitely, anchor at zero, or render only a single chunk thick) cover the more common flat and 2.5D layouts.

### [Multi-Material and Seamless Material Blending](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Material-and-Seamless-Material-Blending)

A voxel world looks blocky out of the box, with hard seams wherever two materials meet. The plugin replaces that with a multi-material system that smoothly blends materials across the corners of each triangle, so grass fades into dirt, stone gives way to sand, and snow stipples onto rock without any visible boundary. The blending happens per pixel and reads packed per-vertex data the generator already writes during meshing, so you get the smooth look without authoring custom blend logic. Materials are organized into groups of up to 256 slots, each backed by its own master material, and a world can use several groups in parallel when it needs a wider palette.

### [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools)

Setting the multi-material system up by hand would mean wiring slot blends, vertex factory data, and per-axis projections through dozens of material nodes. A **Build Multi-Material** button in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) does the whole assembly for you: pick a Multi-Material group, press the button, and the plugin generates the master material with all slots wired up, ready to drop on the ChunkWorld. The plugin also ships custom material expression nodes (triplanar mapping, polygon normal, mesh-relative position, chunk material blend, chunk blend alphas) so you can hand-author your own master material when you need control beyond what the automated build produces.

### [Transparency Polygons](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Transparency-Polygons)

Voxel rendering normally hides every face that sits behind another solid block. That is fine for opaque blocks, but for glass, water, ice, or leaves you actually want to see through to the blocks behind. With transparency support enabled, the generator emits the extra polygons that would normally be culled (the back side of the transparent block itself, and the faces of opaque neighbors that face into it), so the view through the transparent material is rendered correctly instead of showing void. The setting is per-LOD, so you can keep the effect on the close layers where the player notices it and disable it on distant LODs to save vertices.

### [Raytracing](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Raytracing)

Raytracing is supported and integrates with the chunk geometry without extra work. A ray-tracing segment budget prevents Shader Binding Table overflows on large worlds, so you can keep the world view-range wide without watching the SBT cap.

### [Collisions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Collisions)

Self-explanatory, there's really nothing more to add. Per-LOD collision generation with multiple algorithms (greedy box merge, convex, hex-specific). On top of that, every material can override the global collision profile and enabled-mode, so you can keep water non-colliding, give toxic sludge a custom profile, or attach unique behavior to a specific block. We recommend enabling collision generation only on the two finest LODs.

### [Save and Cache System](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System)

Stores generated chunks in memory and on disk for faster retrieval, significantly improving performance. Storage space is not an issue due to a fast compression function. The Poly Cache adds a second layer of reuse: finished chunk polygons are stored alongside the save, so revisited terrain skips the mesh rebuild entirely. Save functions are similar to caching, but specific to terraforming data: these are stored separately, so a save folder is portable between computers without taking the cache along. If you rename or reorder asset references in your world definition after a save was already written, the plugin ships Blueprint-callable repair helpers (validate, read, remap, write the asset mapping) that you wire into your own save-load flow to translate old indices to new ones, the plugin does not auto-repair silently because a generic policy would risk picking the wrong replacement, so the call is yours to make per project.

### [Replication](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer)

As usual, it's a very individual topic, but all the necessary functions for communication between server and client are provided, along with a small example and terraform support. Configurable binary protocol.

### [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning)

The generator exposes a sizeable set of tuning knobs (thread counts per pool, frame-time targets for view-range adaptation, deferred-work budgets per frame, cache memory ceilings, ISM pool growth) so you can adapt it to anything from a vehicle racing game with kilometers of streaming to a mobile build that needs to be stingy with everything. The dedicated tuning page walks through the common scenarios and explains which numbers to read in the debug stats before turning a knob.

### [Fully Multithreaded](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Fully-Multithreaded)

Supports up to 20 threads for improved performance, with most tasks handled in separate thread pools (primary, secondary, file pre-generation) to minimize impact on gameplay. There is no hard limit on the number of threads, but it's not necessarily efficient for a single generator instance to manage more.

### [Multi-Actor Streaming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Actor-Streaming)

Register any number of actors with the generator via the Chunk World Walker interface. Players, vehicles, bosses, cameras, each drives chunk streaming around itself. Per-walker view-range multipliers let you wire up setting sliders or adaptive quality.

### [Debug Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Tools)

The generator carries a set of debug visualizations you toggle on the actor: a live performance HUD that prints frame time, pending tasks, memory, and per-LOD chunk counts, per-LOD debug colors that replace materials with solid colors so you can see at a glance which layer a piece of terrain belongs to, wireframe outlines for chunk, batch, and cache-file boundaries, collision-shape overlays that distinguish box and trimesh bodies, and template-spawn markers that draw a line where each placed template anchored. They are all switches you flip on the actor when you need them, so they add zero overhead in shipping builds.

---

## Where to go next

- **First-time users**: [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) for getting the demo running and adding your own character.
- **Configuring your world**: [WorldGen Config Window](WorldGen-Config-Window) is the visual editor. Then [Biome Configurations](Biome-Configurations) for the per-biome details and [LOD and View Range](LOD-and-View-Range) for the per-layer settings.
- **Sculpting and templates**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes).
- **Runtime API**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor reference, plus [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming).
- **Noise authoring**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) to build a graph, [Noise Preview](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Noise-Preview) to see what it builds, [Noise Text Format](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Noise-Text-Format) to move one around, plus the guides [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) and [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Hand-drawn or imported terrain**: [Height Maps](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Height-Maps).
- **Multiplayer setup**: [Networking and Multiplayer](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer).
- **Save and cache**: [Save and Cache System](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System).
- **Performance tuning**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning) and [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).
- **Materials**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
- **Troubleshooting**: [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) and [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions).
- **If nothing fits**, Discord is fastest: https://discord.gg/GfNJUjvGM9

## Roadmap

You can read the current status of future developments for yourself here: https://github.com/users/EnginFirestorm/projects/3/views/1
