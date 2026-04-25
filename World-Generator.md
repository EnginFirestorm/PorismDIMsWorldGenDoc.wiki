The **ChunkWorld** is the actor you drop into your level to bring the voxel world to life. It is the central hub of the plugin: it owns the worker threads, schedules generation tasks, talks to the disk cache, dispatches terraform edits, and tells the renderer where chunks belong in world space. Because it is an ordinary actor, you can spawn several instances side by side — different seeds, different World Generator Definitions, different scales — and they operate independently.

The actor you place is always **ChunkWorld**, but under the hood there is a four-level inheritance chain. Every level adds a feature set on top of the previous one. Knowing which level a property belongs to helps you understand when it applies, and which level to pick as a parent class when you extend the world generator with your own Blueprint or C++ subclass:

- **ChunkWorldCore** — core chunk generation, worker threads, mesh component creation. Pick this as parent for a small, fixed-size world that never streams.
- **ChunkWorldBase** — adds save/load, networking, chunk-lifecycle events, and per-block custom data on top of Core. A good fit for small worlds with persistence and multiplayer.
- **ChunkWorldShell** — adds streaming, LOD, walkers, and automatic refresh on top of Base. Pick this if you need a large world but all data comes in via transfer or terraforming (no procedural generation).
- **ChunkWorld** — adds the full generation pipeline, disk cache, and startup templates on top of Shell. This is the class you will use 99% of the time, and the one we'll focus on below.

All properties documented below live on **ChunkWorld** unless the "Level" note marks them otherwise.

![Demo](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5a1da2ca-5b8a-4dae-8004-017f527c2a92)

The generator is also the entry point for **terraforming exchanges** — reading and writing blocks at runtime, transferring regions between worlds, fragmenting floating islands, and applying templates. See the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) page for the full model; everything there ultimately routes through the functions on this actor.

---

# World Gen Def

This category holds the variables that define **what** the world is: its seed, the rules that generate it, and the components used to render it. Most of these properties are read once during `StartGen()` — changing them at runtime has no effect until you stop and restart the generator.

## Seed

The seed drives every deterministic noise lookup in the world. Two generators with the same `Seed`, the same `WorldGenDefType`, and the same plugin version will produce pixel-identical terrain — useful for multiplayer (host and clients must agree), for regression testing, and for sharing worlds as a number instead of a save file.

`Seed` is a plain `int`, so `0` is a valid value. Leave it at `0` during development for reproducible debugging, then randomize it on new-game start (`FMath::Rand()` or a time-derived value) so your players do not all get the same world. Be aware that changing the seed mid-project invalidates every existing cache file and every terraformed save that was built on top of the old terrain.

## World Gen Def Type

This points at the World Gen Def class that defines noise layers, biomes, materials, meshes, and rendering behaviour. The generator instantiates the class into the runtime World Gen Def instance during `StartGen()`. See [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) for what goes inside.

The indirection between **type** (a class) and **instance** (an object) exists so you can swap in a completely different set of world rules by assigning a new class here — e.g. an overworld definition vs. a cave-system definition — without touching the actor itself. Swapping the type after a save has been written can corrupt block indices, because material and mesh indices are baked into save files. Always stop the generator before changing this, and consider calling `ValidateSaveMapping()` / `RemapSaveIndices()` if the new definition reuses an old save folder.

## World Gen Def

This is the **runtime instance** of the World Gen Def Type, auto-created when `StartGen()` runs. You normally do not assign it — it is populated for you. It is exposed so that Blueprint and C++ code can read configuration back (block sizes, material list, LOD count, etc.) without going through the class default object.

If you need to patch values at runtime (for example, overriding a texture list from a mod), the safe window is inside the `OnClientReceiveWorldGenDef` event on the client, or right after calling `StartGen()` on the server before the first chunks complete. Writing to it after the world is populated does not retroactively change generated terrain.

## Mesh Component

**Mesh Component** is the chunk component class used to instantiate the mesh components that render chunks. For the vast majority of projects you leave this on the default class. The one reason to override it is if you are extending the chunk component itself — to add custom collision channels, custom decals, or project-specific rendering logic — in which case you point this at your subclass.

## Component Count

Defines how many chunk component instances the generator allocates up front. Each component can render one chunk at a time, and they are recycled as the view window moves. **Component Count** has a minimum of **2** for a reason: one component is usually locked by the render thread while another is being prepared, so going below two causes stalls.

Increasing this value adds parallelism in the rendering pipeline — a component is idle while another uploads vertex data — but costs memory per component. For large worlds with high LOD counts, 4–8 is a reasonable range. For a tiny test scene, the default of 2 is fine. If you see chunks visibly "popping" in late, try bumping this up before touching thread counts.

## Root Mesh Component

A plain Static Mesh Component used as the actor's root. Chunk components sync their transforms from it, so moving the ChunkWorld actor moves the whole world. You generally do not touch this property — assign a root mesh in the Blueprint derived from ChunkWorld if you want a placeholder visible in the editor when the generator is stopped.

## Startup Structure Template

A soft reference to a structure template asset. If set, the template is placed at block-world position `(0, 0, 0)` the moment `StartGen()` finishes spinning up. This is the cleanest way to drop a player spawn pad, a tutorial house, or a starter structure without having to poll for the chunk at the origin to exist first.

Because it is a soft reference, the asset is loaded only when the property is used, so you can reference heavy templates without paying the memory cost on cook. If you need to apply the template manually (e.g. after clearing a save), call `ApplyStartupTemplateCentered()`.

> *In the Details Panel this lives under the **Chunk World Template** category, not World Gen Def.*

## Max Deferred ISM Updates Per Frame

**Max Deferred ISM Updates Per Frame** (default **4**) caps how many Instanced Static Mesh rebuilds can run in a single frame for non-LastLayer LODs. The LastLayer (highest detail) is always processed immediately — this budget applies only to the lower-detail LODs where popping is acceptable.

Tune this down (1–2) if you see frame spikes when the view crosses LOD boundaries. Tune it up (8+) on strong desktop hardware to resolve LOD changes faster at the cost of occasional hitches. Setting this to `0` disables the budget entirely and processes every queued ISM update per frame — fine for editor but almost never what you want at runtime.

## Max Deferred Chunk Destructions Per Frame

**Max Deferred Chunk Destructions Per Frame** (default **256**) limits chunk destruction work per frame. Destroying a chunk involves tearing down render resources, freeing ISM slots, and potentially returning collision bodies to the pool — all of which can spike the game thread if batched too aggressively.

LastLayer destructions are prioritized inside this budget (they free up fine-detail resources and components your player is about to re-enter). If you see frame drops right after moving quickly through terrain, reduce this number; if you see memory bloat because old chunks aren't being released fast enough, raise it.

## ISM Pool Growth Per Miss

**ISM Pool Growth Per Miss** (default **4**) controls how aggressively the ISM collision-body pool grows when it runs out of free bodies. Each "miss" (a chunk wants a collision body but none is free) grows the pool by this many slots.

`1` is a gentle learner — the pool settles on the true steady-state size over many misses, wasting little memory. `4` is an aggressive learner — it jumps to a comfortable size quickly, trading a little memory overhead for faster convergence. Use higher values if your world has bursty chunk-activity patterns (e.g. teleporting, fast vehicles).

## Max Deferred Collision Setups Per Frame

**Max Deferred Collision Setups Per Frame** (default **16**) governs how many chunks can have their collision bodies initialized per frame for non-LastLayer LODs. Collision setup involves PhysX/Chaos body creation and can be one of the heavier per-chunk costs.

If your game uses physics-heavy objects that spawn on top of newly-created chunks, a higher number ensures collision is ready sooner. If you are CPU-bound on the game thread, lower this.

## Max Merged Proxy GPU Inits Per Frame

**Max Merged Proxy GPU Inits Per Frame** (default **8**) limits GPU resource initialization work per frame for MergedProxy chunks. MergedProxies are only used on **parent** chunks (the lower-LOD aggregates), not on LastLayer, so this budget controls the rate at which distant terrain fills in after you move.

Raise this if distant terrain pops in too slowly for your taste. Lower it on GPU-bound platforms (mobile, low-end integrated) where those initializations are the frame-time culprit.

## Max Ray Tracing Segments

**Max Ray Tracing Segments** (default **32000**) is a hard cap on the total number of ray-tracing segments the world may emit at any one time. The Shader Binding Table (SBT) has a finite size, and exceeding it causes a crash — especially on drivers that do not fall back gracefully.

Set to `0` to disable the cap entirely, but only do so if you have measured your worst-case scene and know it fits. Keep an eye on the RT segment count in [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) — if it is steadily near the limit, either reduce view range, reduce LOD count, or turn RT off for the far LODs.

## Max Instances Per ISM

**Max Instances Per ISM** (default **2048**) is the maximum number of instances an Instanced Static Mesh component will hold before a new ISM is spawned alongside it. Larger numbers mean fewer draw calls (good for GPU) but longer per-instance update times (bad if you edit instances often). The default is a reasonable balance; raise to 4096+ for dense forest biomes, lower to 512 if you terraform individual instances a lot.

## Virtual Thread Stack

**Virtual Thread Stack** (default **32 MiB**) is the stack size allocated to each worker thread for temporary buffers used during noise evaluation, meshing, and biome interpolation. The reason this is explicit is that some very-deep recursive noise setups (fractal octaves, warped domains) can blow a default 1 MiB stack.

If you see crashes with "stack overflow" after a noise editor change, double this value. If you are running on memory-constrained platforms and your noise graphs are simple, halving it saves a little per worker thread.

## Save Arena Size

**Save Arena Size** (default **1 MiB**) is the pool-allocator arena that backs the in-memory save buffers — the structures that hold pending save data before it is written to disk. Pool allocators are faster than ad-hoc allocations for the bursty allocation patterns of save I/O.

If you terraform huge volumes in a single frame and see save-related stalls or allocator failures, raise this. The default is enough for typical per-block edits.

> *In the Details Panel this property lives under the **Chunk World Memory** category, alongside Cache Arena Size and Custom Data Arena Size.*

---

# Chunk World Features

These are the master switches. Each one toggles a subsystem on or off. Most of them can be changed at runtime, unlike the generation configuration above.

## Use Chunk Auto Refresh

*(AChunkWorldShell and above)*

`UseChunkAutoRefresh` (default **true**) is the master switch for streaming. When `true`, the generator checks walker positions every refresh cycle and queues chunks to load or unload based on each walker's view range. Flip it to `false` and streaming pauses — useful as a "freeze world" toggle when opening a menu, during cinematics, or to take a deterministic screenshot.

Because toggling it does not destroy any state, turning it back on resumes from the exact chunk topology you had. Do not confuse this with `UseChunkNoiseGenerator`, which is about *what* gets generated, not *whether* anything gets queued.

## Use Chunk Noise Generator

`UseChunkNoiseGenerator` (default **true**) controls whether new chunks run through the noise pipeline. With it on, new chunks get terrain, biomes, and structures as defined in your [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition). With it off, new chunks are initialized to pure air — useful if you are filling the world entirely by terraforming, transferring from another world, or applying templates.

This is the property to flip if you want an empty sandbox. Existing chunks on disk are untouched either way; this flag only affects the "blank chunk" initialization path.

## Show Debug Data

`ShowDebugData` (default **true**) shows the performance HUD overlay at the top of the viewport. It lists frame time, view range, pending tasks, memory stats, and chunk counts per LOD. Read [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) for the full breakdown of what each number means.

Leave this on during development; turn it off for shipping builds unless you are exposing a debug console to players.

![Workload](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/806a57e6-0894-4122-8d9a-e08512376d21)

## Debug Colors

`DebugColors` (default **false**) replaces material rendering with solid per-LOD debug colors. Useful for visualizing which LOD each chunk is running at, catching LOD bleed-through, or debugging meshing artefacts without the distraction of textures.

## Show Debug Chunk Lines

`ShowDebugChunkLines` (default **false**) draws wireframe outlines around world structures. The color tells you what boundary you are looking at:

- **Chunk outlines** use the LOD color, matching what `DebugColors` shows.
- **Batch outlines** are cyan (groups of chunks scheduled together).
- **File outlines** are yellow (cache/save file boundaries — important when you are tuning cache or investigating terraforming that crosses file edges).

![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43bf8589-18e2-436f-af62-01b5b7767566)

## Show Debug Chunk Collision

`ShowDebugChunkCollision` (default **false**) overlays the generated collision geometry on top of the mesh. **Green** means a simple box body; **magenta** means a triangle-mesh body. If you see magenta where you expected green you are generating more expensive collision than necessary; if you see it missing entirely you have a collision gap.

## Show Debug Template Center Blocks

`ShowDebugTemplateCenterBlocks` (default **false**) draws debug lines where template noise layers hit — one line per placed template. Critical when you are authoring structure placement noise and need to see *where* the generator decided to spawn your templates before they actually finish spawning. See the noise modification guide for context on what produces these hits.

## Debug Template Center Lifetime

`DebugTemplateCenterLifetime` (default **300s**) is how long each debug line persists. Lower it if you are traversing the world quickly and do not want stale lines cluttering the view; raise it during static authoring work.

## Activate Chunk Update Events

*(AChunkWorldBase and above)*

`ActivateChunkUpdateEvents` (default **false**) enables the `OnChunkCreate`, `OnChunkUpdate`, and `OnChunkDelete` events documented below. These events are **async** (they fire on the worker thread that completed the chunk), and the dispatch itself has a small but measurable latency cost — so they are off by default.

Turn it on when you need to react to chunk lifecycle: spawning loot actors inside new chunks, tracking visited area, building a server-side chunk authority map. Leave it off for pure-client projects that do not need the hook.

![OnChunkEvents](https://github.com/user-attachments/assets/f8383313-4293-423c-9a22-703394b31b47)

## Activate Chunk Edit Functions

`ActivateChunkEditFunctions` (default **false**) enables the `OnChunkCreateEdit` and `OnChunkUpdateEdit` events — the *modifiable* variants that let you mutate a chunk's instance mesh data before it is finalized. Requires `ActivateChunkUpdateEvents` to also be true, because the edit events share the same dispatch pipeline.

Use this if you want to inject custom mesh instances into chunks at generation time (e.g. seeded treasure chests, procedural signposts). The trade-off is that your Blueprint runs on the worker thread — keep it pure math, no UObject spawning, no physics.

---

# Chunk World Per (Performance)

The performance category controls **dynamic view-range adaptation**. The generator measures frame time and adjusts how far it streams chunks to keep your FPS in a target band. These settings tune that feedback loop. Don't fight it — if you find yourself setting the factors to `1.0` / `1.0` to disable adaptation, you probably actually want to pin the view range in the [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) and reduce LOD count instead.

## Target Frame Time Min

`TargetFrameTimeMin` (default **0.01s = 100 FPS**) is the lower threshold. When the smoothed frame time drops **below** this value, the generator concludes the GPU/CPU has headroom and increases the view range — up to `FrameViewRangeFactorMax`.

## Target Frame Time Max

`TargetFrameTimeMax` (default **0.015s ≈ 67 FPS**) is the upper threshold. When the smoothed frame time goes **above** this value, the generator concludes things are struggling and reduces the view range — down to `FrameViewRangeFactorMin`.

A healthy rule of thumb is `Max ≈ 1.5 × Min`, which leaves a dead band in the middle where nothing changes. A dead band is what stops the range from oscillating chunk-by-chunk; too narrow and the view range flaps constantly, too wide and the player sees underused hardware.

## Frame View Range Factor Min

`FrameViewRangeFactorMin` (default **0.25**) is the floor multiplier on the configured view range. Even under very heavy load, the generator will not stream in less than 25% of your base view range — otherwise the world visibly collapses and the experience gets worse despite the FPS win. Raise this if you never want a visible distance reduction; lower it if you are willing to accept a tight view in return for smooth frames.

## Frame View Range Factor Max

`FrameViewRangeFactorMax` (default **1.5**) is the ceiling multiplier. On strong hardware, the generator can push view range to 150% of the configured value when frame budget is available. Raise this on PC-only titles targeting high-end GPUs; lower it (to 1.0) if you want a strict visual spec regardless of hardware.

## View Range Task Brake

`ViewRangeTaskBrake` (default **200**) is a guard rail on view-range expansion. If the pending task queue has more than this many open jobs, view range will **not** expand even if FPS is good. The logic: good FPS with a huge backlog is fake headroom — the generator simply hasn't finished catching up yet, and expanding now would push it further behind.

Raise this if you have a very large thread count and your pipeline absorbs bursts easily. Lower it if you observe view range climbing faster than generation can keep up (chunks visibly missing at the frontier).

## Chunk Out Of Range

`ChunkOutOfRange` (default **20**) is the number of refresh cycles a chunk must be out of every walker's range before it gets unloaded. The effective unload delay is `ChunkOutOfRange × ChunkRefreshTime` (from `WorldGenDef`), so if `ChunkRefreshTime` is 0.25s, a chunk stays in memory for 5 seconds after the player leaves.

Keep this a small multiplier. Raising it helps if the player oscillates across a boundary (e.g. shuffling at the edge of a chunk) and you want to avoid churn; lowering it tightens memory use at the cost of regenerating chunks on re-entry.

## Max Chunks Per Step

`MaxChunksPerStep` (default **500**) is the maximum number of chunks that can be planned in a single `CheckChunkPoses()` cycle. `CheckChunkPoses` is the loop that reads each walker's position and schedules the load/unload set.

Higher values improve CPU utilization in the planning pass at the cost of a theoretical ordering problem: if the scheduler plans outer chunks before inner ones finish, a fast-moving player can momentarily see a donut of terrain. Lowering it enforces stricter inside-out ordering but leaves CPU on the table. For most cases the default is fine.

![CheckChunkPoses](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/de1d920f-95d8-4a0d-b7d1-46049222db53)

---

# Chunk World Threads

This category controls how the generator partitions work across worker threads. There are three pools: **primary** (near walker), **secondary** (far), and **file** (cache warming). Getting these right is the single biggest knob for scaling to your hardware.

## Max Pri Tasks

`MaxPriTasks` (default **2**) is the number of worker threads dedicated to **primary** generation — chunks within `PrimaryRange` of any walker. These are the chunks your player is about to see or walk into, so they get priority access to the CPU.

On a 6-core CPU, 2–3 is a reasonable starting point. On a 16-core beast, 4–6. Don't oversubscribe; remember Unreal Engine itself has its task graph, audio, and render threads.

## Max Sec Tasks

`MaxSecTasks` (default **2**) is for **secondary** generation — chunks beyond `PrimaryRange`. These are the outer view frontier. They matter less for immediate playability but still need to keep up so the far view fills in.

A common configuration is `MaxPriTasks == MaxSecTasks` on beefy hardware, or `MaxPriTasks > MaxSecTasks` on leaner hardware where you want to sacrifice far-terrain latency for near-terrain responsiveness.

## Primary Range

`PrimaryRange` (default **2.0**, in chunks) is the radius around each walker where chunks are considered "primary". A value of 2.0 means a 5×5×5 cube of chunks (counting the walker chunk) is primary; everything else is secondary.

Enlarge this if your game has fast movement (vehicles, teleports) so a wider bubble stays hot. Shrink it on mobile to minimize the thread pressure.

## Max File Tasks

*(AChunkWorld only)*

`MaxFileTasks` (default **8**) is the number of threads dedicated to **file pregeneration** — a.k.a. cache warming. These threads run ahead of the primary/secondary work and write chunk files to disk before the player arrives, so when the player actually gets there the data is a cheap disk read instead of a full regeneration.

A higher number fills the cache faster, making first-time exploration smoother at the cost of I/O bandwidth. If the player revisits areas often, the default is plenty. If the player always explores new territory (an infinite exploration game), raise this.

![Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9b2b4e46-ace7-4c27-8bee-5144adc08d81)

## Max File Seed Requests Per Call

`MaxFileSeedRequestsPerCall` (default **1**, min **1**) is how many batch keys the pipeline seeds per call to `SeedFileRequestsAtFrontier()`. Each seed kicks off a chain of dependent tasks; seeding many at once builds a deeper pipeline quickly, but if you over-seed you starve the primary/secondary queues for the worker threads they need.

Leave at `1` unless you have specifically profiled frontier-expansion stalls. On a very wide machine with a lot of file tasks free, 2–4 can help.

---

# Chunk World Cache

The cache category handles **disk persistence of generated data**. Unlike saves (which hold terraformed blocks), the cache holds the raw noise output. Cached chunks load from disk faster than they regenerate, so cache is pure speed-up — deleting it is always safe.

![CacheUse](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/293e81c5-b44c-4e67-a22c-bb79cb539637)

## Use Cache

*(AChunkWorld only)*

`UseCache` (default **true**) enables disk caching of generated chunks. When a chunk is requested and a valid cache file exists for the current seed, the generator reads the cache instead of running noise. This can cut re-entry CPU cost by an order of magnitude.

The only reasons to turn this off are: (a) you are debugging the generation pipeline and want to be sure noise actually runs every time; (b) you are running on a platform with prohibitively slow or write-limited disk and the extra CPU is cheaper than the I/O. In all other cases, leave it on.

![Workload2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/07e3ed6e-c403-4645-9851-959511c5ecf2)

## Max Cache Mem Use

*(AChunkWorld only)*

`MaxCacheMemUse` (default **1024 MiB**) caps how much cache data lives in RAM at any time. When the in-memory cache grows past this, the oldest unreferenced entries are evicted to disk (LRU eviction).

The default works for most projects. If you have a memory-rich platform (32+ GB systems), raising this reduces disk reads on re-entry. On memory-starved targets, drop it — the trade is more frequent disk hits, but the cache still works.

## Cache Target

*(AChunkWorld only)*

`CacheTarget` is the folder path where cache files live. Two important patterns:

1. **Per-seed folders.** Make `CacheTarget` a subfolder named after the seed (e.g. `Saved/ChunkCache/Seed_123456/`). This ensures the cache always matches the world; delete a seed's folder and you wipe just that world's cache.
2. **Platform-appropriate roots.** On shipping builds, put this under `FPaths::ProjectSavedDir()` or a per-user folder — not inside the cook where it would be read-only.

If you leave `CacheTarget` empty, the generator uses its default location. You can always open that location via `OpenCacheFolder()` or clear it via `DeleteCache()`.

## Cache Arena Size

`CacheArenaSize` (default **128 MiB**) is the pool allocator arena for `DriveCache` and `MeshCache` buffers. Like `SaveArenaSize`, this is a performance knob — larger arenas mean fewer global allocations during bursty cache I/O.

Raise this only if you see cache-related allocator pressure in profile traces. 128 MiB is plenty for the vast majority of projects.

> *In the Details Panel this lives under the `ChunkWorldMemory` category, not `ChunkWorldCache`.*

## Save Target

*(AChunkWorldBase and above)*

`SaveTarget` is the folder path for **save files** — the persistent record of every block the player has terraformed. Unlike cache, saves cannot be deleted without losing player-authored content.

Treat this the same as `CacheTarget` for path discipline: under `FPaths::ProjectSavedDir()`, per-slot subfolders if your game has save slots, and *never* nested inside `CacheTarget` (because `DeleteCache()` would then nuke saves too).

## Custom Data Arena Size

`CustomDataArenaSize` (default **1 MiB**) is the arena for `CustomSave` — the per-block custom integer data you attach via `SetBlockCustomValueByBlockWorldPos`. Each block can have up to a handful of custom integer slots for things like block age, damage state, faction ownership.

The arena is small by default because custom data is heavily compressed: blocks with default values do not consume any arena space. Raise this only if your game uses custom data densely (many non-default values across many blocks).

> *In the Details Panel this also lives under `ChunkWorldMemory`.*

## Auto Save

`AutoSave` (default **true**) controls whether modified chunks are flushed to disk automatically. With it on, terraformed chunks go out on a background cadence so that memory can be reclaimed as chunks leave range.

Turn this off only if you want to buffer all changes until the player explicitly saves (via `ManualSave()`). The catch: with `AutoSave = false`, modified chunks stay in RAM forever until you either save manually or unload the world — keep an eye on memory use.

![ManualSave](https://github.com/user-attachments/assets/991199ad-c510-4bb1-9a9e-ed2e727bf431)

---

# Chunk World Debug

This is the debug group in the editor's property panel — it reshuffles the visualization flags already listed under [Chunk World Features](#chunk-world-features) for convenience. There are no properties unique to this category; the fields `ShowDebugData`, `DebugColors`, `ShowDebugChunkLines`, `ShowDebugChunkCollision`, `ShowDebugTemplateCenterBlocks`, and `DebugTemplateCenterLifetime` all surface here as well.

![Notes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/fe27e015-bc78-469a-ab1a-cc4e0c0d25ff)

---

# Blueprint Functions

Everything below is Blueprint-callable. Grouped by purpose.

## Lifecycle

### StartGen

Starts (or restarts) the generator. Reads `WorldGenDefType`, instantiates `WorldGenDef`, allocates worker threads and mesh components, opens cache/save files, and queues the first wave of chunks around every registered walker. Safe to call even if no walkers are registered yet — the world will begin generating the moment the first walker is added.

### StopGen

Requests a graceful shutdown. Stopping is not instantaneous — worker threads must complete their current tasks, pending saves must flush, and mesh components must release GPU resources. This takes **multiple frames**. Poll `IsRunning()` to know when shutdown is complete, especially before doing anything destructive like calling `DeleteSave()` or swapping `WorldGenDefType`.

### IsRunning

Returns `true` while the generator is active, `false` when fully stopped. This is the primary synchronization primitive for "wait for the generator to be idle" workflows.

> Older projects may show **`IsRuning`** (one `n`) in their Blueprint graphs. That's a deprecated alias on `AChunkWorldShell` that still compiles but emits a deprecation warning. Replace it with `IsRunning` when you encounter it.

## Queries

### GetChunkThreadCount

Returns the total thread count — the sum of `MaxPriTasks`, `MaxSecTasks`, and `MaxFileTasks`. Useful for UI and for setting external thread counts (e.g. your own async tasks) such that you don't oversubscribe.

### GetOpenTaskCount

Returns the number of pending generation tasks. Watch this to know whether the generator is keeping up. A steady climb means you are over-budget on threads or over-wide on view range; a climb that drops back to near-zero after movement stops is healthy.

### GetChunkLayerCount

Returns the LOD count — the number of detail layers the world is configured for. Each layer is a coarser representation of the terrain, used progressively as distance increases. Layer 0 is `LastLayer` (full detail); the last index is the coarsest.

![GetChunkLayerCount](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/2abb7e13-aa97-4536-8429-5260b279d701)

### GetChunkLayerData

Takes a layer index and returns an `FChunkDataParams` with the layer's block size, chunk size, and other metrics. Use this for coordinate conversions when you care about a specific LOD, or for authoring UI that visualizes LOD boundaries.

## Walker Management

*(AChunkWorldShell and above)*

A **walker** is any `UObject` implementing the `IChunkWorldWalker` interface — typically a player controller, a pawn, or an AI that should cause chunks to stream in around it. See [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) for interface requirements.

### AddChunkWorldWalker

Adds a single walker to the list. After this call, the generator starts streaming chunks around the walker's reported position within its configured range.

### RemoveChunkWorldWalker

Removes a walker from the list. Streaming for the region around it pauses immediately; chunks that are out of range of any remaining walker begin unloading on the next refresh.

### SetChunkWorldWalkers

Replaces the entire walker list in one call. Atomic; useful when you need to hot-swap the walker set (e.g. switching between singleplayer and multiplayer modes).

### ChangeChunkReportLock

Acquires or releases a thread-safe lock over chunk reporting. Pass `true` to take the lock, `false` to release. Use this when you need a consistent snapshot across multiple queries — for example, when reading multiple chunk states to produce a minimap that must not tear.

> *In the Details Panel this lives under the `ChunkWorldTeraform` category (it's grouped with terraforming operations in the source), even though conceptually it fits with walker management.*

## Coordinate Conversion

Voxel worlds have four coordinate spaces and you will convert between them constantly. Here is the quick map:

- **UE World Pos** — Unreal's standard `FVector` in centimetres.
- **Block World Pos** — `FIntVector` indexing a single block in the world's block grid.
- **Block Chunk Pos** — `FIntVector` giving a block's index inside its containing chunk (0..chunkSize-1).
- **Chunk Grid Pos** — `FIntVector` indexing chunks themselves.

The conversion helpers form a complete web between these spaces:

- `UEWorldPosToBlockWorldPos` / `BlockWorldPosToUEWorldPos` — UE ↔ block world.
- `BlockWorldPosToBlockChunkPos` / `BlockChunkPosToBlockWorldPos` — block world ↔ block-within-chunk (paired with a chunk grid pos).
- `BlockWorldPosToChunkGridPos` / `ChunkGridPosToBlockWorldPos` — block world ↔ chunk grid.
- `BlockChunkPosToBlockChunkIndex` / `BlockChunkIndexToBlockChunkPos` — 3D block-in-chunk to flat index.

And for material/mesh indirection:

- `MaterialToMaterialIndex` / `MaterialIndexToMaterial` — `UMaterialInterface*` ↔ stored integer index.
- `MeshToMeshIndex` / `MeshIndexToMesh` — `UStaticMesh*` ↔ stored integer index.

The integer-vs-object split is important for save/cache efficiency: saves hold integers, which are small and stable across sessions; the actual asset references live in the `WorldGenDef`. See [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) for how the index lists are built.

## Terraforming — Reading Blocks

All terraform operations go through the generator. The full conceptual model is in [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming); this section is the API reference.

### GetBlockValueByBlockWorldPos

Reads a single block value at `blockWorldPos`. The `ERessourceType` enum selects what you are asking for: `MaterialIndex`, `MeshIndex`, `BiomeSwitchIndex`, or `CustomData`. For `CustomData`, `customDataIndex` selects which custom slot (0-based).

**Blocking call.** If the chunk is mid-generation or being edited, this waits. Safe for gameplay decisions that can afford a short stall; unsafe for every-frame HUD updates.

### GetBlockValueByBlockWorldPosLevel

Same as above but queries at a specific `detailLevel`. Occasionally useful if you want to read the aggregate (coarse LOD) value rather than the finest-resolution value.

### GetBlockValuesByBlockWorldPos

Batch version — takes a `TArray<FIntVector>` and returns a `TArray<int>`. Vastly more efficient than calling the single-block version in a loop because chunk locks are acquired once per unique chunk instead of once per block.

### GetMeshDataByBlockWorldPos

Reads the `FMeshData` for a block — the transform and parameters of an instanced static mesh at that position. Same blocking/batch/level variants exist as for material reads.

### ReportBlockCountsByChunkGridPos

Takes a chunk grid position and returns a `TMap<int, int>` mapping `materialIndex → count`. Efficient way to summarize a chunk's contents for minimap, inventory accounting, or biome tagging.

### ReportMeshCountsByChunkGridPos

Same, but for meshes — `TMap<meshIndex, count>`.

## Terraforming — Non-Blocking Reads

### TryGetBlockValueByBlockWorldPos

Uses `CCacheManager::TryRead` under the hood: reads the block if the chunk's read lock is free, otherwise returns the `DefaultMaterial` immediately. Never stalls.

> *In the Details Panel and BP function palette this lives under the `ChunkWorldDebug` category (the source groups non-blocking reads with the debug API to discourage using them for gameplay).*

**Use case:** HUD overlays, per-frame debug readouts, crosshair material labels. **Never** use this for gameplay-critical decisions — the `DefaultMaterial` fallback is a lie by contract, and your game logic will make the wrong call when two threads happen to clash.

## Terraforming — Writing Blocks

### SetBlockValueByBlockWorldPos

Sets the material at `blockWorldPos` to `materialIndex`. To clear a block to air, pass `EmptyMaterial` (the integer constant `0x000FFFFF`, **not** `-1`). `refreshChunks` (default `true`) controls whether the affected chunk's mesh is re-generated immediately; set to `false` if you are about to write many blocks and want to batch the refresh.

### SetMeshDataByBlockWorldPos

Sets the `FMeshData` at a block position. Same `refreshChunks` semantics.

### SetBlockValuesByBlockWorldPos / SetMeshDatasByBlockWorldPos

Synchronous batch variants. Pass parallel arrays of positions and values. Chunk refresh happens once per affected chunk after all writes, which makes this dramatically faster than a loop of single-block writes.

### SetBlockValuesByBlockWorldPosAsync / SetMeshDatasByBlockWorldPosAsync

Async batch variants — enqueue the writes on a worker thread and return immediately. Use these for large brushes (explosions, terraforming tools) where you do not need the write to be observable on the next line of Blueprint.

### SetBlockCustomValueByBlockWorldPos

*(AChunkWorldBase and above)*

Sets a custom integer value at a block, for custom slot `index` (default 0). Custom data is intended for per-block gameplay state: damage, ownership, timers. **Default values are auto-compressed** — if you set a slot to its default value, it consumes no storage, which is why `CustomDataArenaSize` can be so small.

### GetChunkWorldHitByHitResult

Converts an `FHitResult` into an `FChunkWorldHit` — a struct with the block-world position, face, material/mesh references, and correctness flags (`ChunkWasReadyToUse`, `CheckSuccess`). See the full field list on the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#chunk-world-hit) page.

The `useLocation` flag is currently a reserved parameter — the implementation dispatches on the chunk's internal collision layout regardless of what you pass. Pass `false` for now.

## Cache Management

### DeleteCache

*(AChunkWorld only)*

Deletes every file inside the `CacheTarget` folder. Saves are untouched. The generator must be stopped before calling this — otherwise cache files may be in use. Useful for forcing full regeneration during debugging or after a noise modification that invalidates existing cache.

### OpenCacheFolder

*(AChunkWorld only)*

Opens `CacheTarget` in the host OS's file browser. Editor convenience for manual inspection.

### DeleteSave

*(AChunkWorldBase)*

Deletes every file inside `SaveTarget`. The in-memory RAM cache remains — so if the generator is currently running, terraformed changes still exist in memory and will be rewritten on next save. For a clean wipe, stop the generator first.

### OpenSaveFolder

Opens `SaveTarget` in the file browser.

### ManualSave

Forces an immediate flush of all modified chunks to disk. **Blocks the game thread** until the write completes — acceptable at the end of a scene, before a quit, or after large terraforming operations, but do not call this every frame.

### DeleteFolder

Static helper to delete an arbitrary folder path. Use this for custom save/slot management where you have folders not covered by `CacheTarget` / `SaveTarget`.

## Save Repair

When you rename materials or meshes in your [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition), existing saves reference the old integer indices. These functions detect and fix the mismatch without forcing a wipe.

### ReadSaveMaterialMapping

Reads the material / mesh / biome path list that was stored alongside the save. Returns `true` if the mapping file exists. Fills the output arrays with the asset paths as they were when the save was written.

### WriteSaveMaterialMapping

Writes the current `WorldGenDef`'s mapping to the save folder. Call this after the first save of a new world — it records what the indices mean, so you can later detect drift.

### ValidateSaveMapping

Compares the stored mapping against the current `WorldGenDef` and returns `true` if everything still lines up. On mismatch, returns `false` and fills a report describing what moved or is missing. Call this on world load and prompt the player (or automatically fix) if it fails.

### RemapSaveIndices

Takes three `TMap<int, int>` (material, mesh, biome) remapping old→new indices and rewrites every save file in place. The generator must be stopped first. Returns `true` on full success. This is the safe migration path after you've renamed assets in your `WorldGenDef`.

## Transfer & Fragmentation

### TransferToWorld

Copies a region of this world into a `target` generator at `sourceOriginInTarget`. `rotationAxis` rotates the copied region in 90° steps (values `-3` to `+3`); `mirrorXYZ` mirrors along each axis independently. `refresh` controls whether the target's chunks re-mesh immediately.

**Important constraint:** `AChunkWorld` (the class that does procedural generation) **blocks** this call on the target side. Transferring into a procedurally-generated world would leave a merge boundary that is impossible to reconcile. Use `AChunkWorldShell` as the target class when you need transfer — a Shell world has no procedural gen, so transfer is the only way to populate it and there is nothing to conflict with.

### CheckAndFragmentWorld

Starting at `blockPos`, flood-fills in the 6 cardinal directions and, if a disconnected piece is found (floating island), spawns it as a new actor of `targetClass`. `maxBlocks` is the fragment size cap; `maxNonStable` allows fragments to include up to this many blocks that are not fully stable before cutoff. `transferBiomes` and `transferCustom` control whether biome and custom data travel with the fragment.

Returns `FFragmentationResult` describing what was moved. Because flood-fill only checks cardinal directions (not diagonals), touching-only-at-a-corner blocks are considered disconnected — which usually matches player intuition about "floating" pieces.

### CleanupEmptyChunks

Scans every chunk and removes any that contain only air. Returns the number of chunks removed. If the scan finds **zero** remaining chunks, the generator auto-stops and the actor destroys itself — useful for "end of level" logic where you want the world to vanish after the player removes all blocks.

## Debug

### GetDebugStats

Fills an `FChunkWorldDebugStats` with the full, thread-safe snapshot of generator state: pending tasks, thread utilization, memory use, chunk counts per LOD, RT segment count, cache hit rates, and more. This is the structure to sample for custom dashboards and for writing debug UI. See [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) for the field reference.

### ReadDebugStats

Legacy version that fills a set of separate arrays instead of one struct. Prefer `GetDebugStats` for new code; this exists for backward compatibility with pre-refactor Blueprint graphs.

## Networking

*(AChunkWorldBase and above)*

### BindNewClientGenerator

Called on the server when a new `APlayerController` joins. Returns an `AChunkWorldNetManager*` that brokers chunk data between this ChunkWorld and the client. The client then replicates streaming and terraforming through this manager.

You do not call this directly from gameplay code — it is invoked from your game mode or player-join handler when you want the client to join this particular world. For multi-world servers (e.g. an overworld and a dungeon generator), you pick which ChunkWorld to bind the client to.

## Template

### ApplyStartupTemplateCentered

Applies `StartupStructureTemplate` at block-world position `(0, 0, 0)`. Returns `true` on success. Useful for re-applying the starter structure after a `DeleteSave()`, or for games where the player can choose to "reset the starter area" from a menu.

---

# OnChunk Events

The generator dispatches events at key points in the chunk lifecycle. There are two categories, and they have **very different threading rules** — mixing them up is the most common source of bugs in first-time use.

## OnChunkVisibilityChange

*(AChunkWorldCore and above — always active)*

Fires on the **game thread** when a chunk becomes visible or hidden. Arguments:

- `chunkBlockWorldPos` — the chunk's position in block-world coordinates.
- `detailLevel` — which LOD layer the chunk is at.
- `visible` — `true` for show, `false` for hide.

Because this runs on the game thread, it is safe to spawn actors, raise UMG widgets, call Blueprint nodes that touch UObjects, or perform physics queries. The cost: the game thread is the serialization point, so very expensive work here directly stalls your frame.

## OnChunkCreate / OnChunkUpdate / OnChunkDelete

*(AChunkWorldBase and above — require `ActivateChunkUpdateEvents = true`)*

Fire on **worker threads**, not the game thread. Arguments include the chunk position, detail level, and for create/update the array of `FInstanceMeshInfos` describing the chunk's mesh instances.

**You cannot spawn actors or touch physics here.** Use the events to compute state (decide what loot to spawn, flag a chunk as "known"), then marshal back to the game thread. The idiomatic Blueprint pattern is a `Delay(0.0)` node right after the event entry — it moves execution onto the game thread at the next tick.

`OnChunkCreate` fires the first time a chunk has data; `OnChunkUpdate` fires when an existing chunk's data changes (e.g. after terraforming or after a neighbor re-meshes); `OnChunkDelete` fires when a chunk is released (moved out of range or unloaded).

## OnChunkCreateEdit / OnChunkUpdateEdit

*(AChunkWorldBase and above — require `ActivateChunkEditFunctions = true`)*

The **modifiable** siblings of the Create and Update events. They receive the mesh instance array as an `out` parameter, meaning your Blueprint or C++ implementation can insert, modify, or remove mesh instances before the chunk is finalized.

Use this to stamp custom decorations onto generated chunks: torches on dungeon walls, signposts at biome edges, plants in specific noise bands. The catch is that you are running on a worker thread, so keep the code pure (no Blueprint nodes that touch actors, no asset loads, no physics). Compute-only.

## OnClientReceiveWorldGenDef

*(AChunkWorldBase and above)*

Fired on the **client** before `StartGen()` runs, with the replicated `UWorldGenDef*` as the argument. This is your window to patch `WorldGenDef` on the client — for example, swapping texture variants for a user's quality preference without re-running generation.

After this event returns, `StartGen()` proceeds and the world comes online. Subsequent edits to `WorldGenDef` are not guaranteed to take effect, so do all client-side patching here.

---

# Where to go next

- **The class that defines what gets generated**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) — terrain, biomes, materials, meshes, LOD, and template rules.
- **Chunk and block configuration**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) — the data table format for chunk type and block definitions.
- **Streaming around an actor**: [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) — the interface any actor implements to drive chunk streaming around its position.
- **Reading and writing blocks at runtime**: [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) — conceptual model and common recipes.
- **Performance monitoring**: [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) — field-by-field breakdown of the on-screen HUD.
- **The visual editor for everything above**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).

---

# Operational Notes

A few hard-won pieces of wisdom for anyone doing anything beyond the basics:

- **Many properties bind only at `StartGen()`.** If you change a thread count, arena size, or component count at runtime, call `StopGen()`, wait for `IsRunning() == false`, then `StartGen()` again.
- **Save/cache changes require the generator stopped.** `DeleteSave`, `DeleteCache`, and `RemapSaveIndices` can corrupt files if called on a running generator.
- **`OnChunk*` events are async by default.** If your Blueprint crashes or behaves weirdly inside one, the first thing to check is that you aren't doing game-thread work (actor spawn, physics query, UObject allocation) on a worker thread. Insert a `Delay(0.0)` to marshal back.
- **Dynamic view-range adaptation is automatic.** `TargetFrameTimeMin/Max` and `FrameViewRangeFactorMin/Max` form a closed-loop controller. Don't try to "help" by also modifying view range manually in your game code — you will fight the controller and get oscillation.
- **`ViewRangeTaskBrake` prevents runaway expansion.** If you see view range climbing but chunks missing, either lower the brake threshold (be pickier about what "good FPS" means) or increase your thread count so the pipeline actually keeps up.
- **Fastest re-entry to a previously-visited area:** enable `UseCache` and set `CacheTarget` to a per-seed folder. The second trip through an area will be disk-bound, not CPU-bound.
- **Watch `MaxRayTracingSegments`** in [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) if you ship with ray tracing on. Hitting the limit does not degrade gracefully — it crashes.
