# World Generator

The **ChunkWorld** is the actor you drop into your level to bring the voxel world to life. It is the central hub of the plugin: it owns the worker threads, schedules generation tasks, talks to the disk cache, dispatches terraform edits, and tells the renderer where chunks belong in world space. Because it is an ordinary actor, you can spawn several instances side by side, different seeds, different WorldGenDefs, different scales, and they operate independently.

The actor you place is always **ChunkWorld**, but under the hood there is a four-level inheritance chain. Every level adds a feature set on top of the previous one. Knowing which level a property belongs to helps you understand when it applies, and which level to pick as a parent class when you extend the world generator with your own Blueprint or C++ subclass:

- **ChunkWorldCore**: core chunk generation, worker threads, mesh component creation. Pick this as parent for a small, fixed-size world that never streams.
- **ChunkWorldBase**: adds save/load, networking, chunk-lifecycle events, and per-block custom data on top of Core. A good fit for small worlds with persistence and multiplayer.
- **ChunkWorldShell**: adds streaming, LOD, walkers, and automatic refresh on top of Base. Pick this if you need a large world but all data comes in via transfer or terraforming (no procedural generation).
- **ChunkWorld**: adds the full generation pipeline, disk cache, and startup templates on top of Shell. This is the class you will use 99% of the time, and the one we'll focus on below.

All properties documented below live on **ChunkWorld** unless the "Level" note marks them otherwise.

![Demo](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5a1da2ca-5b8a-4dae-8004-017f527c2a92)

The generator is also the entry point for **terraforming exchanges**: reading and writing blocks at runtime, fragmenting floating islands, applying templates, and merging the loaded chunks of one ChunkWorld into another. See the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) page for the full model, everything there ultimately routes through the functions on this actor.

---

# World Gen Def

This category holds the variables that define **what** the world is: its seed, the rules that generate it, and the components used to render it. Most of these properties are read once during `StartGen()`: changing them at runtime has no effect until you stop and restart the generator.

## Seed

The seed drives every deterministic noise lookup in the world. Two generators with the same `Seed`, the same `WorldGenDefType`, and the same plugin version will produce pixel-identical terrain, useful for multiplayer (host and clients must agree), for regression testing, and for sharing worlds as a number instead of a save file.

`Seed` is a plain `int`, so `0` is a valid value. Leave it at `0` during development for reproducible debugging, then randomize it on new-game start (`FMath::Rand()` or a time-derived value) so your players do not all get the same world. Be aware that changing the seed mid-project invalidates every existing cache file and every terraformed save that was built on top of the old terrain.

## World Gen Def Type

This points at the WorldGenDef class that defines noise layers, biomes, materials, meshes, and rendering behavior. The generator instantiates the class into the runtime WorldGenDef instance during `StartGen()`. See [WorldGen Config Window](WorldGen-Config-Window) for the visual editor that authors what goes inside.

The indirection between **type** (a class) and **instance** (an object) exists so you can swap in a completely different set of world rules by assigning a new class here, e.g. an overworld definition vs. a cave-system definition, without touching the actor itself. Swapping the type after a save has been written can corrupt block indices, because material and mesh indices are baked into save files. Always stop the generator before changing this, and consider calling `ValidateSaveMapping()` / `RemapSaveIndices()` if the new definition reuses an old save folder.

## World Gen Def

This is the **runtime instance** of the World Gen Def Type, auto-created when `StartGen()` runs. You normally do not assign it, it is populated for you. It is exposed so that Blueprint and C++ code can read configuration back (block sizes, material list, LOD count, etc.) without going through the class default object.

If you need to patch values at runtime (for example, overriding a texture list from a mod), the safe window is inside the `OnClientReceiveWorldGenDef` event on the client, or right after calling `StartGen()` on the server before the first chunks complete. Writing to it after the world is populated does not retroactively change generated terrain.

## Mesh Component

**Mesh Component** is the chunk component class used to instantiate the mesh components that render chunks. For the vast majority of projects you leave this on the default class. The one reason to override it is if you are extending the chunk component itself, to add custom collision channels, custom decals, or project-specific rendering logic, in which case you point this at your subclass.

## Component Count

Defines how many chunk component instances the generator allocates up front as its base pool. These base components host collision and terraforming work, and they carry a freshly streamed chunk for the tick or two before its group's own render component exists (see [Chunk Group Size](#chunk-group-size) below, terrain rendering itself is routed per group, not through this pool). **Component Count** has a minimum of **2** for a reason: one component is usually busy while another is being prepared, so going below two causes stalls.

The default of 2 is right for almost every project. Rendering granularity and pop-in behaviour are governed by [Chunk Group Size](#chunk-group-size) and the LOD stack.

## Chunk Group Size

Terrain is rendered through one chunk component per coordinate group, and **Chunk Group Size** (default `2, 2, 2`) decides how large such a group is. It is counted in merge units, not in chunks: with a 2x2x2 merge, a `(2, 2, 2)` group already spans 4x4x4 chunks. Because every group component covers a compact region and reports its exact bounds, Unreal can frustum- and occlusion-cull the terrain per group.

The trade-off runs in both directions. Smaller groups cull more precisely and keep each group's draw-command rebuild small, larger groups mean fewer scene primitives for the engine to walk each frame. The setting is independent of chunk size and LOD granularity on purpose: if you want coarser terrain, coarsen those, this knob is only about grouping. In 2.5D worlds the Z axis degenerates on its own, you do not need to lower it there.

## Static Cache Settle Ticks and Static Cache Rebuilds Per Tick

Once a group's contents stop changing, its draw commands are cached so a finished, static world costs the render thread next to nothing. Two knobs pace that caching:

- **Static Cache Settle Ticks** (default `30`): how many ticks a group must stay unchanged before its commands are re-cached. While a region is still streaming in, it keeps drawing through the dynamic path, correct, just without the cache win, and re-caches once it has settled. Bounds updates are not debounced, they stay immediate so culling tracks the growing world.
- **Static Cache Rebuilds Per Tick** (default `1`): caps how many groups may rebuild in the same tick. Each rebuild is a full proxy recreate, allowing several in one tick stacks them into a single-frame hitch. Raise only on CPUs with workers to spare.

## Root Mesh Component

A plain Static Mesh Component used as the actor's root. Chunk components sync their transforms from it, so moving the ChunkWorld actor moves the whole world. You generally do not touch this property, assign a root mesh in the Blueprint derived from ChunkWorld if you want a placeholder visible in the editor when the generator is stopped.

## Startup Structure Template

A soft reference to a structure template asset. If set, the template is placed at block-world position `(0, 0, 0)` the moment `StartGen()` finishes spinning up. This is the cleanest way to drop a player spawn pad, a tutorial house, or a starter structure without having to poll for the chunk at the origin to exist first.

Because it is a soft reference, the asset is loaded only when the property is used, so you can reference heavy templates without the memory cost on cook. If you need to apply the template manually (e.g. after clearing a save), call `ApplyStartupTemplateCentered()`.

> *In the Details Panel this lives under the **Chunk World Template** category, not World Gen Def.*

## Max Deferred ISM Updates Per Frame

**Max Deferred ISM Updates Per Frame** (default **4**) caps how many Instanced Static Mesh rebuilds can run in a single frame for non-LastLayer LODs. The LastLayer (highest detail) is always processed immediately, this budget applies only to the lower-detail LODs where popping is acceptable.

Tune this down (1-2) if you see frame spikes when the view crosses LOD boundaries. Tune it up (8+) on strong desktop hardware to resolve LOD changes faster at the cost of occasional hitches. Setting this to `0` disables the budget entirely and processes every queued ISM update per frame, fine for editor but almost never what you want at runtime.

## Max Deferred Chunk Destructions Per Frame

**Max Deferred Chunk Destructions Per Frame** (default **256**) limits chunk destruction work per frame. Destroying a chunk involves tearing down render resources, freeing ISM slots, and potentially returning collision bodies to the pool, all of which can spike the game thread if batched too aggressively.

LastLayer destructions are prioritized inside this budget (they free up fine-detail resources and components your player is about to re-enter). If you see frame drops right after moving quickly through terrain, reduce this number, if you see memory bloat because old chunks aren't being released fast enough, raise it.

## ISM Pool Growth Per Miss

**ISM Pool Growth Per Miss** (default **4**) controls how aggressively the ISM collision-body pool grows when it runs out of free bodies. Each "miss" (a chunk wants a collision body but none is free) grows the pool by this many slots.

`1` is a gentle learner, the pool settles on the true steady-state size over many misses, wasting little memory. `4` is an aggressive learner, it jumps to a comfortable size quickly, trading a little memory overhead for faster convergence. Use higher values if your world has bursty chunk-activity patterns (e.g. teleporting, fast vehicles).

## Max Deferred Collision Setups Per Frame

**Max Deferred Collision Setups Per Frame** (default **16**) governs how many chunks can have their collision bodies initialized per frame for non-LastLayer LODs. Collision setup involves PhysX/Chaos body creation and can be one of the heavier per-chunk costs.

If your game uses physics-heavy objects that spawn on top of newly-created chunks, a higher number ensures collision is ready sooner. If you are CPU-bound on the game thread, lower this.

## Max Merged Proxy GPU Inits Per Frame

**Max Merged Proxy GPU Inits Per Frame** (default **8**) limits GPU resource initialization work per frame for MergedProxy chunks. MergedProxies are only used on **parent** chunks (the lower-LOD aggregates), not on LastLayer, so this budget controls the rate at which distant terrain fills in after you move.

Raise this if distant terrain pops in too slowly for your taste. Lower it on GPU-bound platforms (mobile, low-end integrated) where those initializations are the frame-time culprit.

## Max Ray Tracing Segments

**Max Ray Tracing Segments** (default **32000**) is a hard cap on the total number of ray-tracing segments the world may emit at any one time. The Shader Binding Table (SBT) has a finite size, and exceeding it causes a crash, especially on drivers that do not fall back gracefully.

Set to `0` to disable the cap entirely, but only do so if you have measured your worst-case scene and know it fits. Keep an eye on the RT segment count in [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats), if it is steadily near the limit, either reduce view range, reduce LOD count, or turn RT off for the far LODs.

## Max Instances Per ISM

**Max Instances Per ISM** (default **2048**) is the maximum number of instances one instancing bucket holds before the next is started. On the plugin's own instancing backend (the default, see [Use Legacy UE Instancing](Instanced-Static-Mesh-Support#use-legacy-ue-instancing)) it pre-sizes each pool shard. On the legacy path it is the per-ISM-component split threshold. Larger numbers mean fewer, heavier buckets, the default is a reasonable balance, raise for dense forest biomes, lower to 512-1024 if memory per bucket matters more.

## Virtual Thread Stack

**Virtual Thread Stack** (default **32 MiB**) is the stack size allocated to each worker thread for temporary buffers used during noise evaluation, meshing, and biome interpolation. The reason this is explicit is that some very-deep recursive noise setups (fractal octaves, warped domains) can blow a default 1 MiB stack.

If you see crashes with "stack overflow" after a noise editor change, double this value. If you are running on memory-constrained platforms and your noise graphs are simple, halving it saves a little per worker thread.

## Save Arena Size

**Save Arena Size** (default **1 MiB**) is the pool-allocator arena that backs the in-memory save buffers, the structures that hold pending save data before it is written to disk. Pool allocators are faster than ad-hoc allocations for the bursty allocation patterns of save I/O.

If you terraform huge volumes in a single frame and see save-related stalls or allocator failures, raise this. The default is enough for typical per-block edits.

> *In the Details Panel this property lives under the **Chunk World Memory** category, alongside Cache Arena Size and Custom Data Arena Size.*

---

# Chunk World Features

These are the master switches. Each one toggles a subsystem on or off. Most of them can be changed at runtime, unlike the generation configuration above.

## Use Chunk Auto Refresh

*(AChunkWorldShell and above)*

`UseChunkAutoRefresh` (default **true**) is the master switch for streaming. When `true`, the generator checks walker positions every refresh cycle and queues chunks to load or unload based on each walker's view range. Flip it to `false` and streaming pauses, useful as a "freeze world" toggle when opening a menu, during cinematics, or to take a deterministic screenshot.

Because toggling it does not destroy any state, turning it back on resumes from the exact chunk topology you had. Do not confuse this with `UseChunkNoiseGenerator`, which is about *what* gets generated, not *whether* anything gets queued.

## Use Chunk Noise Generator

`UseChunkNoiseGenerator` (default **true**) controls whether new chunks run through the noise pipeline. With it on, new chunks get terrain, biomes, and structures as defined in your [WorldGenDef configuration](WorldGen-Config-Window). With it off, new chunks are initialized to pure air, useful if you are filling the world entirely by terraforming, transferring from another world, or applying templates.

This is the property to flip if you want an empty sandbox. Existing chunks on disk are untouched either way, this flag only affects the "blank chunk" initialization path.

## Debug visualization toggles

The actor exposes six debug settings under **Chunk World Features**, five visualization toggles plus one lifetime value. Each one paints a different aspect of the generator's state on top of the viewport. The detailed walk-through (with screenshots and use cases) lives on [Debug Tools](Debug-Tools).

- **Show Debug Data** (default `true`): the on-screen HUD overlay (frame time, view range, pending tasks, memory, chunk counts per LOD). See [Debug Tools, On-screen HUD](Debug-Tools#on-screen-hud) and [Debug Stats](Debug-Stats) for the field-by-field breakdown.
- **Debug Colors** (default `false`): replaces material rendering with solid per-LOD colors. See [Debug Tools, Debug colors](Debug-Tools#debug-colors).
- **Show Debug Chunk Lines** (default `false`): wireframe outlines around chunk, batch, and cache-file boundaries. See [Debug Tools, Wireframe outlines](Debug-Tools#wireframe-outlines).
- **Show Debug Chunk Collision** (default `false`): collision-shape overlay (green = box body, magenta = triangle mesh). See [Debug Tools, Collision overlay](Debug-Tools#collision-overlay).
- **Show Debug Template Center Blocks** (default `false`): debug lines wherever a template was placed during generation. See [Debug Tools, Template debug](Debug-Tools#template-debug).
- **Debug Template Center Lifetime** (default `300s`): how long each template debug line persists.

![Workload](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/806a57e6-0894-4122-8d9a-e08512376d21)

![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43bf8589-18e2-436f-af62-01b5b7767566)

## Activate Chunk Update Events

*(AChunkWorldBase and above)*

`ActivateChunkUpdateEvents` (default **false**) enables the `OnChunkCreate`, `OnChunkUpdate`, and `OnChunkDelete` events documented below. These events are **async** (they fire on the worker thread that completed the chunk), and the dispatch itself has a small but measurable latency cost, so they are off by default.

Turn it on when you need to react to chunk lifecycle: spawning loot actors inside new chunks, tracking visited area, building a server-side chunk authority map. Leave it off for pure-client projects that do not need the hook.

![OnChunkEvents](https://github.com/user-attachments/assets/f8383313-4293-423c-9a22-703394b31b47)

## Activate Chunk Edit Functions

`ActivateChunkEditFunctions` (default **false**) enables the `OnChunkCreateEdit` and `OnChunkUpdateEdit` events, the *modifiable* variants that let you mutate a chunk's instance mesh data before it is finalized. Requires `ActivateChunkUpdateEvents` to also be true, because the edit events share the same dispatch pipeline.

Use this if you want to inject custom mesh instances into chunks at generation time (e.g. seeded treasure chests, procedural signposts). The trade-off is that your Blueprint runs on the worker thread, keep it pure math, no UObject spawning, no physics.

---

# Chunk World Per (Performance)

The performance category controls **dynamic view-range adaptation**. The generator measures frame time and adjusts how far it streams chunks to keep your FPS in a target band. The properties below define the feedback loop. For the tuning recipes that go with them (which knob to touch on which symptom), see [Performance Tuning](Performance-Tuning#tuning-by-use-case).

- **Target Frame Time Min** (default `0.01s`, 100 FPS): lower frame-time threshold. Below this, view range expands toward `FrameViewRangeFactorMax`.
- **Target Frame Time Max** (default `0.015s`, ~67 FPS): upper frame-time threshold. Above this, view range shrinks toward `FrameViewRangeFactorMin`. Keep `Max ~= 1.5 * Min` to give the controller a dead band so it does not oscillate.
- **Frame View Range Factor Min** (default `0.25`): floor multiplier on the configured view range. Even under heavy load the generator will not stream less than this fraction of your base range.
- **Frame View Range Factor Max** (default `1.5`): ceiling multiplier on the configured view range. On strong hardware the generator can push to this fraction.
- **View Range Task Brake** (default `200`): has no effect, kept for API compatibility. The balancer gates view-range growth on saturation: the range only expands when the previous streaming pass finished everything in range, which keeps the queue from spiraling. The Output Log tells you where you stand: `ChunkWorld: View range saturated` is the one-shot all-clear that every chunk in range became Ready, and a `SATURATION STALL` warning names the chunks that never got there when something blocks the pass.
- **Chunk Out Of Range** (default `20`): refresh cycles a chunk must be out of every walker's range before it unloads. Higher values smooth oscillation at the cost of memory.
- **Max Chunks Per Step** (default `500`): maximum chunks planned per `CheckChunkPoses()` cycle. Higher values improve planning throughput but can briefly produce out-of-order loading.

![CheckChunkPoses](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/de1d920f-95d8-4a0d-b7d1-46049222db53)

For per-symptom tuning examples (fast movement, large worlds, weak hardware, detail-rich worlds, stability stress tests), see [Performance Tuning, Tuning by Use Case](Performance-Tuning#tuning-by-use-case).

---

# Chunk World Threads

The generator partitions work across three thread pools: **primary** (near walkers), **secondary** (far), and **file** (cache warming). Tuning these is the single biggest lever for scaling to hardware. Per-CPU recipes live on [Performance Tuning, Tuning by Use Case](Performance-Tuning#tuning-by-use-case).

- **Max Pri Tasks** (default `2`): worker threads for primary generation (chunks within **Primary Range** of any walker, defined below). 2 to 3 on a 6-core CPU, 4 to 6 on a 16-core. Do not oversubscribe, UE itself has task-graph, audio, and render threads.
- **Max Sec Tasks** (default `2`): worker threads for secondary generation (chunks beyond Primary Range). Equal to `MaxPriTasks` on beefy hardware, lower on leaner hardware to favor near-terrain responsiveness.
- **Primary Range** (default `2.0`, in chunks): radius around each walker that counts as primary. `2.0` covers a 5x5x5 cube. Enlarge for fast movement, shrink on mobile.
- **Max File Tasks** *(AChunkWorld only, default `8`)*: threads dedicated to **file pregeneration** (cache warming ahead of the player). Higher fills the cache faster at the cost of I/O bandwidth.
- **Max File Seed Requests Per Call** (default `1`, min `0`): batch keys the file pipeline seeds per `SeedFileRequestsAtFrontier()` call, and at the same time the cap on concurrent [visibility-driven pregeneration](Save-and-Cache-System#cache-system) slots. `0` disables all proactive pregeneration, the file pipeline then only reacts to direct chunk-task demands (useful for measurement and debugging). Leave at `1` unless you have profiled frontier-expansion stalls.

![Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9b2b4e46-ace7-4c27-8bee-5144adc08d81)

---

# Chunk World Cache

The cache holds the **raw noise output** for every generated chunk. Unlike saves (which hold terraformed blocks), the cache is pure speed-up: deleting it is always safe, the generator just regenerates what it needs. The full conceptual model and the Save Repair workflow live on [Save and Cache System](Save-and-Cache-System).

![CacheUse](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/293e81c5-b44c-4e67-a22c-bb79cb539637)

The properties on the actor:

- **Use Cache** *(AChunkWorld only, default `true`)*: enables disk caching. Reading a cached chunk skips noise evaluation, an order-of-magnitude speed-up on re-entry. Leave on except when debugging the generation pipeline. See [Use Cache](Save-and-Cache-System#use-cache).
- **Poly Cache Enabled** (default `true`): memoizes each chunk's finished polygon output (terrain mesh, collision data, mesh-instance transforms), so revisiting a chunk skips the polygon rebuild entirely. A few KB per chunk of disk and RAM in exchange for a major CPU reduction on revisits. Safe to toggle at runtime. See [Poly Cache](Save-and-Cache-System#poly-cache). *(In the Details Panel this lives under `ChunkWorldMemory`.)*
- **Max Cache Mem Use** *(AChunkWorld only, default `1024 MiB`)*: cap on cache data in RAM. LRU eviction kicks in past the cap. See [Max Cache Mem Use](Save-and-Cache-System#max-cache-mem-use).
- **Cache Target** *(AChunkWorld only)*: folder path for cache files. Use a per-seed subfolder under `FPaths::ProjectSavedDir()`. See [Cache Target](Save-and-Cache-System#cache-target).
- **Cache Arena Size** (default `128 MiB`): pool allocator arena for cache I/O buffers. See [Cache Arena Size](Save-and-Cache-System#cache-arena-size). *(In the Details Panel this lives under the `ChunkWorldMemory` category.)*
- **Save Target** *(AChunkWorldBase and above)*: folder path for save files. Same path discipline as Cache Target, never nest one inside the other. See [Save Target](Save-and-Cache-System#save-target).
- **Save Arena Size** (default `1 MiB`): pool allocator arena for in-memory save buffers. See [Save Arena Size](Save-and-Cache-System#save-arena-size). *(In the Details Panel this lives under `ChunkWorldMemory`.)*
- **Custom Data Arena Size** (default `1 MiB`): arena for per-block custom integer data. Heavy compression keeps the default small, raise only on dense custom-data usage. See [Custom Data Arena Size](Save-and-Cache-System#custom-data-arena-size). *(Also under `ChunkWorldMemory` in the Details Panel.)*
- **Auto Save** *(AChunkWorldBase and above, default `true`)*: flushes modified chunks to disk on a background cadence. Off means modified chunks stay in RAM until explicit save. See [Auto Save](Save-and-Cache-System#auto-save).

![Workload2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/07e3ed6e-c403-4645-9851-959511c5ecf2)

![ManualSave](https://github.com/user-attachments/assets/991199ad-c510-4bb1-9a9e-ed2e727bf431)

---

# Chunk World Debug

A convenience grouping in the editor's Details Panel that re-exposes the [debug visualization toggles](#debug-visualization-toggles) from Chunk World Features. There are no unique properties here, only the same six settings surfaced for one-click access.

![Notes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/fe27e015-bc78-469a-ab1a-cc4e0c0d25ff)

---

# Blueprint Functions

Everything below is Blueprint-callable. Grouped by purpose.

## Lifecycle

### StartGen

Starts (or restarts) the generator. Reads `WorldGenDefType`, instantiates `WorldGenDef`, allocates worker threads and mesh components, opens cache/save files, and queues the first wave of chunks around every registered walker. Safe to call even if no walkers are registered yet, the world will begin generating the moment the first walker is added.

### StopGen

Requests a graceful shutdown. Stopping is not instantaneous, worker threads must complete their current tasks, pending saves must flush, and mesh components must release GPU resources. This takes **multiple frames**. Poll `IsRunning()` to know when shutdown is complete, especially before doing anything destructive like calling `DeleteSave()` or swapping `WorldGenDefType`.

### IsRunning

Returns `true` while the generator is active, `false` when fully stopped. This is the primary synchronization primitive for "wait for the generator to be idle" workflows.

> Older projects may show **`IsRuning`** (one `n`) in their Blueprint graphs. That's a deprecated alias on `AChunkWorldShell` that still compiles but emits a deprecation warning. Replace it with `IsRunning` when you encounter it.

## Queries

### GetChunkThreadCount

Returns the total thread count, the sum of `MaxPriTasks`, `MaxSecTasks`, and `MaxFileTasks`. Useful for UI and for setting external thread counts (e.g. your own async tasks) such that you don't oversubscribe.

### GetOpenTaskCount

Returns the number of pending generation tasks. Watch this to know whether the generator is keeping up. A steady climb means you are over-budget on threads or over-wide on view range, a climb that drops back to near-zero after movement stops is healthy.

### GetChunkLayerCount

Returns the LOD count, the number of detail layers the world is configured for. Each layer is a coarser representation of the terrain, used progressively as distance increases. Layer 0 is the coarsest. The last index is `LastLayer`, the full-detail gameplay layer.

![GetChunkLayerCount](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/2abb7e13-aa97-4536-8429-5260b279d701)

### GetChunkLayerData

Takes a layer index and returns the chunk data parameters for that layer (block size, chunk size, and other metrics). Use this for coordinate conversions when you care about a specific LOD, or for authoring UI that visualizes LOD boundaries.

## Walker Management

*(AChunkWorldShell and above)*

Four functions manage the registered walker list: `AddChunkWorldWalker`, `RemoveChunkWorldWalker`, `SetChunkWorldWalkers`, and `ChangeChunkReportLock`. The conceptual model and the per-walker view-range scaling live on [Multi-Actor Streaming](Multi-Actor-Streaming#registering-walkers). The [Chunk World Walker](Chunk-World-Walker) interface lists what each walker has to implement.

> *In the Details Panel `ChangeChunkReportLock` lives under the `ChunkWorldTeraform` category (grouped with terraforming operations in the source), even though conceptually it fits with walker management.*

## Coordinate Conversion

Voxel worlds have four coordinate spaces and you will convert between them constantly. Here is the quick map:

- **UE World Pos**: Unreal's standard world-space position, in centimeters.
- **Block World Pos**: a block index per axis in the world's block grid.
- **Block Chunk Pos**: a block index inside its containing chunk (0..chunkSize-1).
- **Chunk Grid Pos**: an index per axis at chunk granularity.

The conversion helpers form a complete web between these spaces:

- `UEWorldPosToBlockWorldPos` / `BlockWorldPosToUEWorldPos`: UE ↔ block world.
- `BlockWorldPosToBlockChunkPos` / `BlockChunkPosToBlockWorldPos`: block world ↔ block-within-chunk (paired with a chunk grid pos).
- `BlockWorldPosToChunkGridPos` / `ChunkGridPosToBlockWorldPos`: block world ↔ chunk grid.
- `BlockChunkPosToBlockChunkIndex` / `BlockChunkIndexToBlockChunkPos`: 3D block-in-chunk to flat index.

And for material/mesh indirection:

- `MaterialToMaterialIndex` / `MaterialIndexToMaterial`: `UMaterialInterface*` ↔ stored integer index.
- `MeshToMeshIndex` / `MeshIndexToMesh`: `UStaticMesh*` ↔ stored integer index.

The integer-vs-object split is important for save/cache efficiency: saves hold integers, which are small and stable across sessions, the actual asset references live in the `WorldGenDef`. See [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) and [Instanced Static Mesh Support, Mesh entry properties](Instanced-Static-Mesh-Support#world-mesh-entry-properties) for how the index lists are built.

## Terraforming Read and Write API

Every terraform operation goes through functions on this actor. The full conceptual model, the four resource types, the blocking / non-blocking trade-off, batch and async patterns, and the `FChunkWorldHit` struct are documented on [Terraforming](Terraforming). The functions themselves:

**Reading blocks** *(AChunkWorldBase and above)*:
- `GetBlockValueByBlockWorldPos` and `GetBlockValueByBlockWorldPosLevel`: blocking single-block reads, optionally at a specific LOD.
- `GetBlockValuesByBlockWorldPos`: blocking batch read.
- `GetMeshDataByBlockWorldPos`: same set of variants for mesh data.
- `ReportBlockCountsByChunkGridPos`, `ReportMeshCountsByChunkGridPos`: per-chunk summary maps `index -> count`.
- `TryGetBlockValueByBlockWorldPos`: non-blocking read. Returns `DefaultMaterial` if the chunk lock is busy. *(In the Details Panel grouped under `ChunkWorldDebug` to discourage gameplay use.)*

**Writing blocks** *(AChunkWorldBase and above)*:
- `SetBlockValueByBlockWorldPos`, `SetMeshDataByBlockWorldPos`: single writes. Pass `EmptyMaterial` (`0x000FFFFF`, not `-1`) to clear a block to air. `refreshChunks` (default `true`) controls immediate re-mesh.
- `SetBlockValuesByBlockWorldPos`, `SetMeshDatasByBlockWorldPos`: synchronous batch variants. One mesh refresh per affected chunk.
- `SetBlockValuesByBlockWorldPosAsync`, `SetMeshDatasByBlockWorldPosAsync`: fire-and-forget batch variants on a worker thread.
- `SetBlockCustomValueByBlockWorldPos`: write a custom integer slot. Default values are auto-compressed, see [Custom Block Values](Custom-Block-Values).

**Hit conversion**:
- `GetChunkWorldHitByHitResult`: converts an `FHitResult` into a populated `FChunkWorldHit`. Field reference on [Terraforming, FChunkWorldHit](Terraforming#chunk-world-hit). The `useLocation` flag is currently reserved, pass `false`.

## Cache and Save Management

The Blueprint-callable file-management functions. Workflow examples, per-seed cache patterns, and save-slot recipes live on [Save and Cache System](Save-and-Cache-System#cache-and-save-management-from-blueprint).

- `DeleteCache` *(AChunkWorld only)*: erases every file in `CacheTarget`. Saves untouched. Stop the generator first.
- `OpenCacheFolder` *(AChunkWorld only)*: opens `CacheTarget` in the OS file browser.
- `DeleteSave` *(AChunkWorldBase)*: erases every file in `SaveTarget`. Stop the generator first for a clean wipe.
- `OpenSaveFolder`: opens `SaveTarget` in the OS file browser.
- `ManualSave`: blocks the game thread, flushes pending edits to disk. Use at scene boundaries, not every frame.
- `DeleteFolder`: static helper for arbitrary folder paths outside `CacheTarget` and `SaveTarget`.

## Save Repair

Save files store **integer indices** into the material, mesh, and biome lists. Renaming or reordering an asset in the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) or [Meshes list](Instanced-Static-Mesh-Support#world-mesh-entry-properties) breaks the linkage. These functions detect and repair the drift without forcing a wipe, the full workflow lives on [Save Repair after asset renames](Save-and-Cache-System#save-repair-after-asset-renames).

- `ReadSaveMaterialMapping`: reads the mapping that was stored alongside the save.
- `WriteSaveMaterialMapping`: writes the current `WorldGenDef`'s mapping to the save folder.
- `ValidateSaveMapping`: compares stored mapping against the current `WorldGenDef`. Returns `true` on full match, otherwise fills a report describing what moved.
- `RemapSaveIndices`: rewrites every save file in place using three old-to-new index maps. Stop the generator first.

## Transfer and Fragmentation

- `TransferToWorld`: copies a region of this world into a `target` generator at `sourceOriginInTarget`, with optional `rotationAxis` (90-degree steps, -3 to +3), `mirrorXYZ` per axis, and `refresh` for immediate re-mesh on the target. `AChunkWorld` blocks this on the target side because the merge boundary cannot be reconciled with procedural generation, use `AChunkWorldShell` as target when transfer is needed. Full conceptual model on [Terraforming](Terraforming).
- `CheckAndFragmentWorld`: flood-fills from `blockPos` in the six cardinal directions, spawns disconnected pieces as new `targetClass` actors. The full Stable / Passive / Chain Same Type / Chain Any rules and the parameter reference live on [Fragmentation, How the check works](Fragmentation#how-the-check-works) and [Fragmentation, Calling it from Blueprint](Fragmentation#calling-it-from-blueprint).
- `CleanupEmptyChunks`: scans every chunk and removes any that contain only air. Returns the number removed. If the scan finds zero remaining chunks, the generator auto-stops and the actor destroys itself, useful for "end of level" logic where the world should vanish after the player removes all blocks.

## Debug

- `GetDebugStats`: fills an `FChunkWorldDebugStats` with the full thread-safe snapshot of generator state. The structure to sample for custom dashboards. Field reference on [Debug Stats](Debug-Stats).
- `ReadDebugStats`: legacy version that fills a set of separate arrays instead of one struct. Prefer `GetDebugStats` for new code, kept for backward compatibility with pre-refactor Blueprint graphs.

## Networking

*(AChunkWorldBase and above)*

- `BindNewClientGenerator`: called on the server when a new `APlayerController` joins. Returns an `AChunkWorldNetManager*` that brokers chunk data between this ChunkWorld and the client. Full handshake flow on [Networking and Multiplayer](Networking-and-Multiplayer).

## Template

- `ApplyStartupTemplateCentered`: applies `StartupStructureTemplate` at block-world position `(0, 0, 0)`. Returns `true` on success. Useful for re-applying the starter structure after a `DeleteSave()`, or for "reset the starter area" menu items. The property and workflow are documented on [Structure Templates, Startup template](Structure-Templates#startup-template-one-shot-at-world-start).

---

# OnChunk Events

The generator dispatches events at key points in the chunk lifecycle. There are two categories, and they have **very different threading rules**: mixing them up is the most common source of bugs in first-time use.

## OnChunkVisibilityChange

*(AChunkWorldCore and above, always active)*

Fires on the **game thread** when a chunk becomes visible or hidden. Arguments:

- `chunkBlockWorldPos`: the chunk's position in block-world coordinates.
- `detailLevel`: which LOD layer the chunk is at.
- `visible`: `true` for show, `false` for hide.

Because this runs on the game thread, it is safe to spawn actors, raise UMG widgets, call Blueprint nodes that touch UObjects, or perform physics queries. The cost: the game thread is the serialization point, so very expensive work here directly stalls your frame.

## OnChunkCreate / OnChunkUpdate / OnChunkDelete

*(AChunkWorldBase and above, require `ActivateChunkUpdateEvents = true`)*

Fire on **worker threads**, not the game thread. Arguments include the chunk position, detail level, and for create/update the array of `FInstanceMeshInfos` describing the chunk's mesh instances.

**You cannot spawn actors or touch physics here.** Use the events to compute state (decide what loot to spawn, flag a chunk as "known"), then marshal back to the game thread. The idiomatic Blueprint pattern is a `Delay(0.0)` node right after the event entry, it moves execution onto the game thread at the next tick.

`OnChunkCreate` fires the first time a chunk has data, `OnChunkUpdate` fires when an existing chunk's data changes (e.g. after terraforming or after a neighbor re-meshes). `OnChunkDelete` fires when a chunk is released (moved out of range or unloaded).

## OnChunkCreateEdit / OnChunkUpdateEdit

*(AChunkWorldBase and above, require `ActivateChunkEditFunctions = true`)*

The **modifiable** siblings of the Create and Update events. They receive the mesh instance array as an `out` parameter, meaning your Blueprint or C++ implementation can insert, modify, or remove mesh instances before the chunk is finalized.

Use this to stamp custom decorations onto generated chunks: torches on dungeon walls, signposts at biome edges, plants in specific noise bands. The catch is that you are running on a worker thread, so keep the code pure (no Blueprint nodes that touch actors, no asset loads, no physics). Compute-only.

## OnClientReceiveWorldGenDef

*(AChunkWorldBase and above)*

Fired on the **client** before `StartGen()` runs, with the replicated `UWorldGenDef*` as the argument. This is your window to patch `WorldGenDef` on the client, for example, swapping texture variants for a user's quality preference without re-running generation.

After this event returns, `StartGen()` proceeds and the world comes online. Subsequent edits to `WorldGenDef` are not guaranteed to take effect, so do all client-side patching here.

---

# Operational Notes

A few hard-won pieces of wisdom for anyone doing anything beyond the basics:

- **Many properties bind only at `StartGen()`.** If you change a thread count, arena size, or component count at runtime, call `StopGen()`, wait for `IsRunning() == false`, then `StartGen()` again.
- **Save/cache changes require the generator stopped.** `DeleteSave`, `DeleteCache`, and `RemapSaveIndices` can corrupt files if called on a running generator.
- **`OnChunk*` events are async by default.** If your Blueprint crashes or behaves weirdly inside one, the first thing to check is that you aren't doing game-thread work (actor spawn, physics query, UObject allocation) on a worker thread. Insert a `Delay(0.0)` to marshal back.
- **Dynamic view-range adaptation is automatic.** `TargetFrameTimeMin/Max` and `FrameViewRangeFactorMin/Max` form a closed-loop controller. Don't try to "help" by also modifying view range manually in your game code, you will fight the controller and get oscillation.
- **`ViewRangeTaskBrake` prevents runaway expansion.** If you see view range climbing but chunks missing, either lower the brake threshold (be pickier about what "good FPS" means) or increase your thread count so the pipeline actually keeps up.
- **Fastest re-entry to a previously-visited area:** enable `UseCache` and set `CacheTarget` to a per-seed folder. The second trip through an area will be disk-bound, not CPU-bound.
- **Watch `MaxRayTracingSegments`** in [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) if you ship with ray tracing on. Hitting the limit does not degrade gracefully, it crashes.

---

# Where to go next

- **The visual editor for the WorldGenDef**: [WorldGen Config Window](WorldGen-Config-Window), terrain, biomes, materials, meshes, LOD, and template rules in one place.
- **Per-LOD configuration**: [LOD and View Range](LOD-and-View-Range), per-layer geometry, sizing, and feature switches.
- **Per-template options**: [Shape Generation](Shape-Generation), Bevels, Crumple, Smooth, Hex.
- **Streaming around an actor**: [Chunk World Walker](Chunk-World-Walker), the interface any actor implements to drive chunk streaming around its position.
- **Reading and writing blocks at runtime**: [Terraforming](Terraforming), conceptual model and common recipes.
- **Performance monitoring**: [Debug Stats](Debug-Stats), field-by-field breakdown of the on-screen HUD.
- **Biome configuration**: [Biome Configurations](Biome-Configurations), every biome field, the 12-stage instruction system, templates.
