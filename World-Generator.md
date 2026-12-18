# World Generator

The **ChunkWorld** is the actor you drop into your level to bring the voxel world to life. It is the central hub of the plugin: it owns the worker threads, schedules generation tasks, talks to the disk cache, dispatches terraform edits, and tells the renderer where chunks belong in world space. Because it is an ordinary actor, you can spawn several instances side by side, different seeds, different WorldGenDefs, different scales, and they operate independently.

The actor you place is always **ChunkWorld**, but under the hood there is a four-level inheritance chain. Every level adds a feature set on top of the previous one. Knowing which level a property belongs to helps you understand when it applies, and which level to pick as a parent class when you extend the world generator with your own Blueprint or C++ subclass:

- **ChunkWorldCore**: core chunk generation, worker threads, mesh component creation. Pick this as parent for a small, fixed-size world that never streams.
- **ChunkWorldBase**: adds save/load, networking, chunk-lifecycle events, and per-block custom data on top of Core. A good fit for small worlds with persistence and multiplayer.
- **ChunkWorldShell**: adds streaming, LOD, walkers, and automatic refresh on top of Base. Pick this if you need a large world but all data comes in via transfer or terraforming (no procedural generation).
- **ChunkWorld**: adds the full generation pipeline, disk cache, and startup templates on top of Shell. This is the class you will use 99% of the time, and the one we'll focus on below.

All properties documented below live on **ChunkWorld** unless the "Level" note marks them otherwise.

<p><img width="896" alt="A world made with the plugin: bright green hills with mushroom-shaped trees, the mouth of a cave and a snow-capped mountain behind them" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/world-green-hills.jpg" /></p>

The generator is also the entry point for **terraforming exchanges**: reading and writing blocks at runtime, fragmenting floating islands, applying templates, and merging the loaded chunks of one ChunkWorld into another. See the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) page for the full model, everything there ultimately routes through the functions on this actor.

<p>
<img align="top" width="420" alt="The Details panel of a ChunkWorld actor, first half: the categories Chunk World Features, Chunk World Threads, Chunk World Cache and Chunk World Memory" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/details-categories-1.png" />
<img align="top" width="420" alt="The Details panel of a ChunkWorld actor, second half: the categories Chunk World Per, World Gen Def, Performance and Chunk World Template" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/details-categories-2.png" />
</p>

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

Defines how many chunk component instances the generator allocates up front as its base pool. One of them hosts the collision, another the terraforming work, and together they show a freshly streamed chunk for the tick or two before its group's own render component exists (see [Chunk Group Size](#chunk-group-size) below, terrain rendering itself is routed per group, not through this pool). That is why **Component Count** has a minimum of **2**.

The default of 2 is right for almost every project. Rendering granularity and pop-in behaviour are governed by [Chunk Group Size](#chunk-group-size) and the LOD stack.

## Chunk Group Size

Terrain is rendered through one chunk component per coordinate group, and **Chunk Group Size** (default `1, 1, 1`) decides how large such a group is. It is counted in merge units, not in chunks. A merge unit is one parent chunk, the coarser chunk that stands in for a block of finer ones: with a 2x2x2 merge, a `(2, 2, 2)` group already spans 4x4x4 child chunks. Because every group component covers a compact region and reports its exact bounds, Unreal can frustum- and occlusion-cull the terrain per group.

Leave it at the default unless you have measured a reason, the trade-off runs in both directions. Smaller groups cull more precisely and keep each group's draw-command rebuild small. Larger groups mean fewer scene primitives for the engine to walk each frame, and large ones such as `(4, 4, 4)` cause visible re-cache spikes. The default of one component per merge unit is the fastest on the GPU while the camera moves, because the virtual shadow map redraws a component's whole geometry whenever its bounds touch a new shadow page. What it costs is several times as many components. You notice that only while shaders are still compiling in a running world, as single long frames, and they are gone once the shaders are compiled. The setting is independent of chunk size and LOD granularity on purpose: if you want coarser terrain, coarsen those, this knob is only about grouping. In 2.5D worlds the Z axis degenerates on its own, you do not need to lower it there.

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

**Max Deferred ISM Updates Per Frame** (default **32**) caps how many instanced-mesh chunk operations run in a single frame, counted across all instancing buckets. One operation is one chunk's instances being added to or removed from a bucket. Chunks changed by terraforming come first, then the LastLayer (highest detail), then the rest. A bucket that cannot finish inside the budget keeps its remaining entries for the next tick, so a massive LOD swap spreads over several frames instead of landing in one.

Tune this down if you see frame spikes when the view crosses LOD boundaries. Tune it up on strong desktop hardware to resolve LOD changes faster at the cost of occasional hitches. Setting this to `0` disables the budget entirely and processes every queued operation per frame, fine for editor but almost never what you want at runtime.

> *In the Details Panel the per-frame budgets from here down to [Max Merged Proxy GPU Inits Per Frame](#max-merged-proxy-gpu-inits-per-frame), and [Max Instances Per ISM](#max-instances-per-ism), live under the **Performance** category.*

## Max Deferred Chunk Destructions Per Frame

**Max Deferred Chunk Destructions Per Frame** (default **256**) limits chunk destruction work per frame. Destroying a chunk involves tearing down render resources, freeing ISM slots, and potentially returning collision bodies to the pool, all of which can spike the game thread if batched too aggressively.

LastLayer destructions are prioritized inside this budget (they free up fine-detail resources and components your player is about to re-enter). If you see frame drops right after moving quickly through terrain, reduce this number, if you see memory bloat because old chunks aren't being released fast enough, raise it.

## ISM Pool Growth Per Miss

**ISM Pool Growth Per Miss** (default **1**) controls how aggressively the ISM collision-body pool grows when it runs out of free bodies. Each "miss" (a chunk wants a collision body but none is free) raises the pool's target size by this many slots, and idle ticks then pre-fill the pool up to that target.

`1` is a gentle learner, the pool settles on the true steady-state size over many misses, wasting little memory. Higher values catch up to peak demand in fewer bursts, but may overshoot and hold more idle bodies than strictly needed. Use them if your world has bursty chunk-activity patterns (e.g. teleporting, fast vehicles). `0` turns the learning off, the pool then stays at whatever size it has reached.

## Max Deferred Collision Setups Per Frame

**Max Deferred Collision Setups Per Frame** (default **16**) governs how many chunks can have their collision bodies initialized per frame. All layers share the budget and the LastLayer is served first. Collision setup involves Chaos body creation and can be one of the heavier per-chunk costs, the budget caps the spike when hundreds of chunks arrive at once on world load or fast movement.

If your game uses physics-heavy objects that spawn on top of newly-created chunks, a higher number (32 to 256) ensures collision is ready sooner. If you are CPU-bound on the game thread, lower this. `0` disables the budget.

Two companions sit next to it in the Details Panel:

- **Max Deferred Collision Bodies Per Frame** (default `0`, off): a per-frame cap on the number of collision bodies, terrain bodies and mesh-instance bodies together. The chunk budget above does not see how heavy a chunk is, one chunk can carry hundreds of instance bodies. A chunk is never split, it is set up whole or waits whole for the next frame. Chunks changed by terraforming always run at once.
- **Max Collision Shapes Per Body** (default `512`): upper bound on box shapes per physics body. A chunk profile with more shapes is split evenly into several bodies. It applies to the Box collision path only, see [Collisions](Collisions#what-each-algorithm-reads).

## Max Merged Proxy GPU Inits Per Frame

**Max Merged Proxy GPU Inits Per Frame** (default **8**) limits GPU resource initialization work per frame for MergedProxy chunks. MergedProxies are only used on **parent** chunks (the coarser chunks that stand in for a block of finer ones), not on the finest layer, so this budget controls the rate at which distant terrain fills in after you move.

Raise this if distant terrain pops in too slowly for your taste. Lower it on GPU-bound platforms (mobile, low-end integrated) where those initializations are the frame-time culprit. While a merged proxy is not ready yet the child chunks are drawn individually, so there are no visual gaps in the meantime.

## Game Thread and Render Thread Work Budget

The count budgets above cap how many units of work a frame may start. Two time budgets cap how long that work may take:

- **Game Thread Work Budget Ms** (default `4`): milliseconds per frame the game thread may spend on chunk work that can wait for the next frame, in this order: collision setups, the collision switches of LOD changes, chunk destructions and deferred instanced-mesh updates. Every operation still runs at least one unit per frame, terraform updates are never held back, and the count budgets stay as upper limits. `0` turns the time budget off and leaves the count budgets alone in charge.
- **Render Thread Work Budget Ms** (default `2`): milliseconds per frame the render thread may spend building and GPU-initialising merged proxies, the work Max Merged Proxy GPU Inits Per Frame counts. At least one build per frame always runs. `0` turns it off.

## Max Ray Tracing Segments

**Max Ray Tracing Segments** (default **32000**) is a hard cap on the ray-tracing segments the generator counts at any one time. It counts the terrain of chunks without a parent chunk (the chunks of the coarsest layer) and the meshes drawn with Use Direct Instancing, see [Raytracing, Segment budget](Multi-Material-and-Seamless-Material-Blending#segment-budget). The Shader Binding Table (SBT) has a finite size, and exceeding it causes a crash, especially on drivers that do not fall back gracefully.

Set to `0` to disable the cap entirely, but only do so if you have measured your worst-case scene and know it fits. Keep an eye on the Output Log: a section that is denied ray tracing by the cap writes a warning tagged `[RT-CAP DENIED]` with the current count against the limit. If those keep coming, either reduce view range, reduce LOD count, or take the coarsest layer out of ray tracing by switching its **Shadows** off.

## Max Instances Per ISM

**Max Instances Per ISM** (default **1024**) is the maximum number of instances one instancing bucket holds before the next is started. On the plugin's own instancing backend (the default, see [Use Legacy UE Instancing](Instanced-Static-Mesh-Support#use-legacy-ue-instancing)) it pre-sizes each pool shard. On the legacy path it is the per-ISM-component split threshold. The renderer re-processes all slots of a bucket every time new instances arrive, so smaller buckets mean less of that work per hand-over, and more buckets mean a little more render-thread work per frame. `0` removes the limit.

The plugin's own instancing backend has five more knobs in the same category. They are read while the world runs:

- **Instancing Trim Min Slack** (default `256`): a shard that has filled up is sealed and replaced by a fresh one. Slots in it that fall free later stay unused, and once a sealed shard carries at least this many of them it is compacted and trimmed.
- **Instancing Trim Min Slack Percent** (default `75`): a sealed shard is only trimmed once at least this share of its capacity is unused, on top of the slot count above. A mostly empty shard is cheap to trim, a half full one is not.
- **Instancing Trim Slots Per Frame** (default `0`, unlimited): at most this many slots are re-added by shard trims per frame, the shards over the budget wait for a later frame.
- **Instancing Spare Shards** (default `64`): fresh shards kept in stock, so a full shard is sealed and replaced instead of grown. Growing recreates the shard and redraws the cached shadows of all its instances.
- **Instancing Group Radius** (default `8`): a chunk's instances join the nearest open group of their mesh and LOD layer whose centre lies within this many chunks. Clumps far apart fill shards of their own, so a change redraws the shadows of its own area only. `0` keeps one group per mesh and layer.

## Virtual Thread Stack

**Virtual Thread Stack** (default **32 MiB**) is the size of the scratch arena every worker thread reserves up front for the temporary buffers used during noise evaluation, meshing, and biome interpolation. Larger values use more committed RAM per worker thread and leave more room for large or complex chunks. When the arena is too small for the chunk type and size of a layer, the generator refuses to start and the message names the size it needs.

If you are running on memory-constrained platforms and your chunks are small, halving it saves a little per worker thread. Its neighbor **Shared Pool Arena Size** (default `16 MiB` on Core and Base, the higher generator levels start larger) is the initial arena of the pool the chunks share. The pool grows on demand, so tune it only for unusual chunk bursts. Both take effect on the next `StartGen()`.

> *In the Details Panel both live under the **Chunk World Threads** category.*

## Save Arena Size

**Save Arena Size** (default **64 MiB**, **1 MiB** on ChunkWorldCore and ChunkWorldBase) is the pool-allocator arena that backs the in-memory save buffers, the structures that hold pending save data before it is written to disk. Pool allocators are faster than ad-hoc allocations for the bursty allocation patterns of save I/O.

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

*(AChunkWorld only)*

`UseChunkNoiseGenerator` (default **true**) controls whether new chunks run through the noise pipeline. With it on, new chunks get terrain, biomes, and structures as defined in your [WorldGenDef configuration](WorldGen-Config-Window). With it off, new chunks are initialized to pure air, useful if you are filling the world entirely by terraforming, transferring from another world, or applying templates.

This is the property to flip if you want an empty sandbox. Existing chunks on disk are untouched either way, this flag only affects the "blank chunk" initialization path.

## Debug visualization toggles

The actor exposes seven debug settings under **Chunk World Features**, five visualization toggles plus two distances for the template beacons. Each one paints a different aspect of the generator's state on top of the viewport. The detailed walk-through (with screenshots and use cases) lives on [Debug Tools](Debug-Tools).

- **Show Debug Data** (default `true`): the on-screen HUD overlay (frame time, view range, pending tasks, memory, chunk counts per LOD). See [Debug Tools, On-screen HUD](Debug-Tools#on-screen-hud) and [Debug Stats](Debug-Stats) for the field-by-field breakdown.
- **Debug Colors** (default `false`): replaces material rendering with solid per-LOD colors. See [Debug Tools, Debug colors](Debug-Tools#debug-colors).
- **Show Debug Chunk Lines** (default `false`): wireframe outlines around chunk, batch, and cache-file boundaries. See [Debug Tools, Wireframe outlines](Debug-Tools#wireframe-outlines).
- **Show Debug Chunk Collision** (default `false`): collision-shape overlay (red = box body, orange = convex body). See [Debug Tools, Collision overlay](Debug-Tools#collision-overlay).
- **Show Debug Template Center Blocks** (default `false`): beacons wherever a template was placed during generation, and where one was rejected. See [Debug Tools, Template debug](Debug-Tools#template-debug).
- **Debug Template Center View Distance** (default `20000`, in centimeters): beacons within this distance of the view are drawn in full every frame. Beyond it only large templates keep a distance-scaled far marker, so rare big structures stay visible on the horizon while common ones such as trees do not clutter the view.
- **Debug Template Center Far Marker Min Blocks** (default `16`): how large a template has to be, in blocks along its largest dimension, to get that far marker. `0` gives every template one.

Both distances are only editable while Show Debug Template Center Blocks is on.

![Workload](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/workload.png)

![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/debug2.png)

## Enable Large Templates

*(AChunkWorld only)*

**Enable Large Templates** (default **true**) is the master switch for templates that are larger than a chunk and therefore spawn across several chunks. It only matters when the WorldGenDef contains such templates, see [Structure Templates](Structure-Templates).

## Activate Chunk Update Events

*(AChunkWorldBase and above)*

`ActivateChunkUpdateEvents` (default **false**) enables the chunk events documented below: `OnChunkCreate`, `OnChunkUpdate`, `OnChunkDelete` and `OnChunkVisibilityChange`. Create, update and delete are **async** (they fire on a worker thread), and the dispatch itself has a small but measurable latency cost, so they are off by default.

Turn it on when you need to react to chunk lifecycle: spawning loot actors inside new chunks, tracking visited area, building a server-side chunk authority map. Leave it off for pure-client projects that do not need the hook.

![OnChunkEvents](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/on-chunk-events.png)

## Activate Chunk Edit Functions

`ActivateChunkEditFunctions` (default **false**) enables the `OnChunkCreateEdit` and `OnChunkUpdateEdit` events, the *modifiable* variants that let you mutate a chunk's instance mesh data before it is finalized. Requires `ActivateChunkUpdateEvents` to also be true, because the edit events share the same dispatch pipeline.

Use this if you want to inject custom mesh instances into chunks at generation time (e.g. seeded treasure chests, procedural signposts). The trade-off is that your Blueprint runs on the worker thread, keep it pure math, no UObject spawning, no physics.

---

# Chunk World Per (Performance)

The **Chunk World Per** category controls **dynamic view-range adaptation**. Do not confuse it with the category called **Performance**, which holds the frame budgets and instancing settings described [further up](#max-deferred-ism-updates-per-frame). The generator measures frame time and adjusts how far it streams chunks to keep your FPS in a target band. The properties below define the feedback loop. For the tuning recipes that go with them (which knob to touch on which symptom), see [Performance Tuning](Performance-Tuning#tuning-by-use-case).

- **Target Frame Time Min** (default `0.0166667s`, 60 FPS): lower frame-time threshold. Below this, view range expands toward `FrameViewRangeFactorMax`.
- **Target Frame Time Max** (default `0.0333333s`, 30 FPS): upper frame-time threshold. Above this, view range shrinks toward `FrameViewRangeFactorMin`. Keep a clear gap between the two, the band in between is the dead band that stops the controller from oscillating.
- **Unplayable Frame Time** (default `0.1s`, 10 FPS): frames at or above this are ignored by the shrinking side of the loop, whether it is a one-off hitch or the editor idling at a few FPS in the background. At such frame times shrinking the world would not make the game playable.
- **Frame View Range Factor Min** (default `0.5`): floor multiplier on the configured view range. Even under heavy load the generator will not stream less than this fraction of your base range.
- **Frame View Range Factor Max** (default `1.5`): ceiling multiplier on the configured view range. On strong hardware the generator can push the range up to this multiple.
- **View Range Task Brake** (default `200`): has no effect. It is not shown in the Details panel, only Blueprint can still reach it. The balancer gates view-range growth on saturation: the range only expands when the previous streaming pass finished everything in range, which keeps the queue from spiraling. The Output Log tells you where you stand: `ChunkWorld: View range saturated` is the one-shot all-clear that every chunk in range became Ready, and a `SATURATION STALL` warning names the chunks that never got there when something blocks the pass.
- **Chunk Out Of Range** (default `20`): how long a chunk must be out of every walker's range before it unloads, in units of 100 ms, so `20` is about 2 seconds and `100` about 10. The delay runs on wall-clock time and not on frames. Higher values smooth oscillation at the cost of memory.
- **Max Chunks Per Step** (default `500`): maximum chunks planned per planning pass. Higher values improve planning throughput but can briefly produce out-of-order loading.

<p><img width="896" alt="The frame time axis with its three thresholds: below Target Frame Time Min the view range factor grows, between Min and Max it holds, above Max it shrinks, and frames at or above Unplayable Frame Time are left out. The factor moves between 0.5 and 1.5" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/view-range-loop.png" /></p>

![CheckChunkPoses](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/check-chunk-poses.png)

For per-symptom tuning examples (fast movement, large worlds, weak hardware, detail-rich worlds, stability stress tests), see [Performance Tuning, Tuning by Use Case](Performance-Tuning#tuning-by-use-case).

---

# Chunk World Threads

The generator partitions work across three thread pools: **primary** (near walkers), **secondary** (far), and **file** (cache warming). Under the hood it is one set of worker threads, as many as the three values below add up to (12 with the defaults), and each value caps how many of them work on that kind of task at once. Tuning these is the single biggest lever for scaling to hardware. Per-CPU recipes live on [Performance Tuning, Tuning by Use Case](Performance-Tuning#tuning-by-use-case).

- **Max Pri Tasks** (default `2`): worker threads for primary generation (chunks within **Primary Range** of any walker, defined below). 2 to 3 on a 6-core CPU, 4 to 6 on a 16-core. Do not oversubscribe, UE itself has task-graph, audio, and render threads.
- **Max Sec Tasks** (default `2`): worker threads for secondary generation (chunks beyond Primary Range). Equal to `MaxPriTasks` on beefy hardware, lower on leaner hardware to favor near-terrain responsiveness.
- **Primary Range** (default `2.0`): how far around each walker chunks count as primary, as a multiple of the view distance of the finest LOD layer. That distance is the diagonal of the layer's [Sector Count](LOD-and-View-Range#per-layer-view-range) box, so `1.0` reaches exactly as far as the finest layer does and the default doubles it. A chunk nearer than its own edge length is always primary. Enlarge for fast movement, shrink on mobile.
- **Max File Tasks** *(AChunkWorld only, default `8`)*: threads dedicated to **file pregeneration** (cache warming ahead of the player). Higher fills the cache faster at the cost of I/O bandwidth.
- **Max File Seed Requests Per Call** (default `1`, min `0`): how many cache files the pre-generation queues ahead of the player in one go, and at the same time the cap on concurrent [visibility-driven pregeneration](Save-and-Cache-System#cache-system) slots. `0` switches all proactive pre-generation off, cache files are then only written when a chunk asks for them (useful for measurement and debugging). Higher values fill the cache faster but can starve the primary and secondary work. Leave it at `1` unless profiling shows that the cache does not keep up.

![Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/tasks.png)

---

# Chunk World Cache

The cache holds the **raw noise output** for every generated chunk. Unlike saves (which hold terraformed blocks), the cache is pure speed-up: deleting it is always safe, the generator just regenerates what it needs. The full conceptual model and the Save Repair workflow live on [Save and Cache System](Save-and-Cache-System).

![CacheUse](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/cache-use.png)

The properties on the actor:

- **Use Cache** *(AChunkWorld only, default `true`)*: enables disk caching. Reading a cached chunk skips noise evaluation, an order-of-magnitude speed-up on re-entry. Leave on except when debugging the generation pipeline. See [Use Cache](Save-and-Cache-System#use-cache).
- **Poly Cache Enabled** (default `true`): memoizes each chunk's finished polygon output (terrain mesh, collision data, mesh-instance transforms), so revisiting a chunk skips the polygon rebuild entirely. A few KB per chunk of disk and RAM in exchange for a major CPU reduction on revisits. Safe to toggle at runtime. See [Poly Cache](Save-and-Cache-System#poly-cache). *(In the Details Panel this lives under `ChunkWorldMemory`.)*
- **Max Cache Mem Use** *(AChunkWorld only, default `1024 MiB`)*: cap on cache data in RAM. LRU eviction kicks in past the cap. See [Max Cache Mem Use](Save-and-Cache-System#max-cache-mem-use).
- **Max Save Mem Use** *(AChunkWorld only, default `1024 MiB`)*: cap on save data in RAM, which includes the Poly Cache blobs of every rendered chunk. Past the cap the oldest unreferenced save files are written out and unloaded, nothing is lost. It needs **Auto Save**, with Auto Save off the cap has no effect.
- **Cache Target** *(AChunkWorld only)*: folder path for cache files, a full path that ends with `/`. Use a per-seed subfolder of the project's Saved directory. See [Cache Target](Save-and-Cache-System#cache-target).
- **Cache Arena Size** (default `128 MiB`): pool allocator arena for cache I/O buffers. See [Cache Arena Size](Save-and-Cache-System#cache-arena-size). *(In the Details Panel this lives under the `ChunkWorldMemory` category.)*
- **Save Target** *(AChunkWorldBase and above)*: folder path for save files. Same path discipline as Cache Target, never nest one inside the other. See [Save Target](Save-and-Cache-System#save-target).
- **Save Arena Size** (default `64 MiB`, `1 MiB` on ChunkWorldCore and ChunkWorldBase): pool allocator arena for in-memory save buffers. See [Save Arena Size](Save-and-Cache-System#save-arena-size). *(In the Details Panel this lives under `ChunkWorldMemory`.)*
- **Custom Data Arena Size** (default `32 MiB`, `1 MiB` on ChunkWorldBase): arena for per-block custom integer data. Custom data is heavily compressed, raise only on dense custom-data usage. See [Custom Data Arena Size](Save-and-Cache-System#custom-data-arena-size). *(Also under `ChunkWorldMemory` in the Details Panel.)*
- **Auto Save** *(AChunkWorldBase and above, default `true`)*: flushes modified chunks to disk on a background cadence. Off means modified chunks stay in RAM until explicit save. See [Auto Save](Save-and-Cache-System#auto-save).

![Workload2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/workload2.png)

<p><img width="262" alt="The Manual Save node" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/manual-save-node.png" /></p>

---

# Chunk World Debug

This category holds no properties of its own. It is where the debug functions sit in the Blueprint menu: `GetDebugStats`, `GetQueueStats`, `ReadDebugStats` and `TryGetBlockValueByBlockWorldPos`, all listed under [Blueprint Functions](#blueprint-functions) below. The [debug visualization toggles](#debug-visualization-toggles) themselves live in Chunk World Features.

<p><img width="896" alt="The four debug nodes: Get Debug Stats, Get Queue Stats, Read Debug Stats and Try Get Block Value By Block World Pos" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/debug-function-nodes.png" /></p>

---

# Blueprint Functions

Everything below is Blueprint-callable. Grouped by purpose.

## Lifecycle

### StartGen

Starts (or restarts) the generator. Reads `WorldGenDefType`, instantiates `WorldGenDef`, allocates worker threads and mesh components, opens cache/save files, and queues the first wave of chunks around every registered walker. Safe to call even if no walkers are registered yet, the world will begin generating the moment the first walker is added.

### StopGen

Stops the generator and returns when it has stopped. The call waits until the worker threads have completed their current tasks, pending saves have flushed and the mesh components have released their GPU resources, so on a large world it **blocks the game thread** for a noticeable moment. When it returns, `IsRunning()` is `false`, and it is safe to do something destructive like calling `DeleteSave()` or swapping `WorldGenDefType`.

### IsRunning

Returns `true` between `StartGen()` and `StopGen()`, `false` otherwise. Use it to guard calls that need a running generator, or to start a generator only when it is not running yet:

<p><img width="700" alt="A graph in a world generator Blueprint: Event BeginPlay asks Is Running, and a Branch calls Start Gen on False" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/start-if-stopped.png" /></p>

> Older projects may show **`IsRuning`** (one `n`) in their Blueprint graphs. That's a deprecated alias on `AChunkWorldShell` that still compiles but emits a deprecation warning. Replace it with `IsRunning` when you encounter it.

## Queries

### GetChunkThreadCount

Returns the total thread count, the sum of `MaxPriTasks`, `MaxSecTasks`, and `MaxFileTasks`. On AChunkWorldShell, which has no file pipeline, it is primary plus secondary only, and it returns `0` while the generator is not running. Useful for UI and for setting external thread counts (e.g. your own async tasks) such that you don't oversubscribe.

### GetOpenTaskCount

Returns the number of pending generation tasks. Watch this to know whether the generator is keeping up. A steady climb means you are over-budget on threads or over-wide on view range, a climb that drops back to near-zero after movement stops is healthy.

### GetChunkLayerCount

Returns the LOD count, the number of detail layers the world is configured for. Each layer is a coarser representation of the terrain, used progressively as distance increases. Layer 0 is the coarsest. The last index is `LastLayer`, the full-detail gameplay layer.

<p><img width="286" alt="The Get Chunk Layer Count node, which returns an integer" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/get-chunk-layer-count-node.png" /></p>

### GetChunkLayerData

Takes a layer index and returns the chunk data parameters for that layer (block size, chunk size, and other metrics). Use this for coordinate conversions when you care about a specific LOD, or for authoring UI that visualizes LOD boundaries.

## Walker Management

*(AChunkWorldShell and above)*

Four functions manage the registered walker list: `AddChunkWorldWalker`, `RemoveChunkWorldWalker`, `SetChunkWorldWalkers`, and `ChangeChunkReportLock`. The conceptual model and the per-walker view-range scaling live on [Multi-Actor Streaming](Multi-Actor-Streaming#registering-walkers). The [Chunk World Walker](Chunk-World-Walker) interface lists what each walker has to implement.

> *In the Blueprint menu `ChangeChunkReportLock` lives under the `ChunkWorldTeraform` category (grouped with terraforming operations in the source), even though conceptually it fits with walker management.*

## Coordinate Conversion

Voxel worlds have four coordinate spaces and you will convert between them constantly. Here is the quick map:

<p><img width="896" alt="A grid of blocks in two chunks with one block marked, and its four names: UE World Pos (1070, 320), Block World Pos (10, 3), Chunk Grid Pos (1, 0) and Block Chunk Pos (2, 3), with the function that leads from each to the next" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/coordinate-systems.png" /></p>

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

**Reading blocks** *(AChunkWorldCore and above)*:
- `GetBlockValueByBlockWorldPos` and `GetBlockValueByBlockWorldPosLevel`: blocking single-block reads, optionally at a specific LOD.
- `GetBlockValuesByBlockWorldPos` and `GetBlockValuesByBlockWorldPosLevel`: blocking batch reads.
- `GetMeshDataByBlockWorldPos`: same set of variants for mesh data.
- `ReportBlockCountsByChunkGridPos`, `ReportMeshCountsByChunkGridPos`: per-chunk summary maps `index -> count`. Both have a `...Level` variant for a specific LOD.
- `IsTransparentBlockAtWorldPos`: whether the block at an Unreal world position carries a material with Support Transparency, water for example. This is the question a player character asks to know whether its camera is under water. Call it only while the generator runs.
- `TryGetBlockValueByBlockWorldPos` *(AChunkWorld only)*: non-blocking read. Returns `DefaultMaterial` if the chunk lock is busy. *(In the Blueprint menu grouped under `ChunkWorldDebug` to discourage gameplay use.)*

**Writing blocks** *(AChunkWorldCore and above, the custom value functions AChunkWorldBase and above)*:
- `SetBlockValueByBlockWorldPos`, `SetMeshDataByBlockWorldPos`: single writes. Pass `EmptyMaterial` (`0x000FFFFF`, decimal `1048575`) or simply `-1` to clear a block to air. `refreshChunks` (default `true`) controls immediate re-mesh.
- `SetBlockValuesByBlockWorldPos`, `SetMeshDatasByBlockWorldPos`: synchronous batch variants. One mesh refresh per affected chunk.
- `SetBlockValuesByBlockWorldPosAsync`, `SetMeshDatasByBlockWorldPosAsync`: fire-and-forget batch variants on a worker thread.
- `SetBlockCustomValueByBlockWorldPos`, `SetBlockCustomValuesByBlockWorldPos`, `SetBlockCustomValuesByBlockWorldPosAsync`: write a custom integer slot, one block or a batch. Default values are auto-compressed, see [Custom Block Values](Custom-Block-Values).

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
- `GetQueueStats`: fills only the queue part of the same struct: open chunk tasks, worker counts, the collision and render queues, the file requests and the view-range factor. It does not walk every loaded chunk and cache file, so it is the one to call from anything that polls every second.
- `ReadDebugStats`: legacy version that fills a set of separate arrays instead of one struct. Prefer `GetDebugStats` for new code, kept for backward compatibility with pre-refactor Blueprint graphs.

## Style

- `GetAvailableStyles`: the graphic styles this generator's definition can run in, its [Style Packs](WorldGen-Config-Window#style-section) in their order and then every other Style Pack the project carries.
- `SetStyle`: chooses the style the next `StartGen()` runs with, in place of the definition's Active Style. The definition asset stays as it is. Returns `false` while the generator runs and for a style no Style Pack carries. Passing `None` goes back to the definition's Active Style.
- `GetActiveStyle`: the style the generator runs with, or before it starts, the one it will start with.

## Networking

*(AChunkWorldBase and above)*

- `BindNewClientGenerator`: called on the server when a new `APlayerController` joins. Returns an `AChunkWorldNetManager*` that brokers chunk data between this ChunkWorld and the client. Full handshake flow on [Networking and Multiplayer](Networking-and-Multiplayer).

## Template

- `ApplyStartupTemplateCentered`: applies `StartupStructureTemplate` at block-world position `(0, 0, 0)`. Returns `true` on success. Useful for re-applying the starter structure after a `DeleteSave()`, or for "reset the starter area" menu items. The property and workflow are documented on [Structure Templates, Startup template](Structure-Templates#startup-template-one-shot-at-world-start).

---

# OnChunk Events

The generator dispatches events at key points in the chunk lifecycle. There are two categories, and they have **very different threading rules**: mixing them up is the most common source of bugs in first-time use.

## OnChunkVisibilityChange

*(AChunkWorldBase and above, requires `ActivateChunkUpdateEvents = true`)*

Fires on the **game thread** when a chunk becomes visible or hidden. Arguments:

- `chunkBlockWorldPos`: the chunk's position in block-world coordinates.
- `detailLevel`: which LOD layer the chunk is at.
- `visible`: `true` for show, `false` for hide.

Because this runs on the game thread, it is safe to spawn actors, raise UMG widgets, call Blueprint nodes that touch UObjects, or perform physics queries. The cost: the game thread is the serialization point, so very expensive work here directly stalls your frame.

## OnChunkCreate / OnChunkUpdate / OnChunkDelete

*(AChunkWorldBase and above, require `ActivateChunkUpdateEvents = true`)*

Fire on **worker threads**, not the game thread. Arguments include the chunk position, detail level, and for create/update the array of `FInstanceMeshInfos` describing the chunk's mesh instances.

**You cannot spawn actors or touch physics here.** Use the events to compute state (decide what loot to spawn, flag a chunk as "known"), then marshal back to the game thread. The idiomatic Blueprint pattern is a `Delay(0.0)` node right after the event entry, it moves execution onto the game thread at the next tick.

<p><img width="896" alt="Event OnChunkCreate with its three outputs, followed by a Delay of 0.0. What comes after the Delay runs on the game thread" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/World-Generator/chunk-event-delay.png" /></p>

The engine keeps only one pending `Delay` per node. While it waits for the next tick, further chunk events do not start another one, so what follows the `Delay` runs once per tick and not once per chunk. If 25 chunks arrive between two ticks, the nodes behind the `Delay` run once for all of them. That is enough for work that only has to happen soon on the game thread. If you need every chunk there, [OnChunkVisibilityChange](#onchunkvisibilitychange) fires on the game thread for every chunk that is shown or hidden, without a `Delay`.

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

- **Many properties bind only at `StartGen()`.** If you change a thread count, arena size, or component count at runtime, call `StopGen()`, then `StartGen()` again.
- **Save/cache changes require the generator stopped.** `DeleteSave`, `DeleteCache`, and `RemapSaveIndices` can corrupt files if called on a running generator.
- **`OnChunk*` events are async by default.** If your Blueprint crashes or behaves weirdly inside one, the first thing to check is that you aren't doing game-thread work (actor spawn, physics query, UObject allocation) on a worker thread. Insert a `Delay(0.0)` to marshal back.
- **Dynamic view-range adaptation is automatic.** `TargetFrameTimeMin/Max` and `FrameViewRangeFactorMin/Max` form a closed-loop controller. A fixed [view distance multiplier](Chunk-World-Walker#get-view-distance-multiplier) per walker is fine, it is multiplied with the controller's factor. Don't add a frame-time loop of your own on top of it, you will fight the controller and get oscillation.
- **View range only grows after a saturated pass.** The range expands when the previous streaming pass found every chunk in range ready, whatever the frame time says. If it does not grow although frames are fast, look for the `SATURATION STALL` warning in the Output Log, it names the chunks that never got there. `ViewRangeTaskBrake` is no longer read.
- **Fastest re-entry to a previously-visited area:** enable `UseCache` and set `CacheTarget` to a per-seed folder. The second trip through an area will be disk-bound, not CPU-bound.
- **Watch `MaxRayTracingSegments`** if you ship with ray tracing on. Once the count reaches the cap, new chunks are left out of ray tracing and the Output Log says `[RT-CAP DENIED]`. What crashes is a Shader Binding Table that overflows because the cap was switched off or set too high for the GPU.

---

# Where to go next

- **The visual editor for the WorldGenDef**: [WorldGen Config Window](WorldGen-Config-Window), terrain, biomes, materials, meshes, LOD, and template rules in one place.
- **Per-LOD configuration**: [LOD and View Range](LOD-and-View-Range), per-layer geometry, sizing, and feature switches.
- **Per-template options**: [Shape Generation](Shape-Generation), Bevels, Crumple, Smooth, Hex.
- **Streaming around an actor**: [Chunk World Walker](Chunk-World-Walker), the interface any actor implements to drive chunk streaming around its position.
- **Reading and writing blocks at runtime**: [Terraforming](Terraforming), conceptual model and common recipes.
- **Performance monitoring**: [Debug Stats](Debug-Stats), field-by-field breakdown of the on-screen HUD.
- **Biome configuration**: [Biome Configurations](Biome-Configurations), every biome field, the 12-stage instruction system, templates.
