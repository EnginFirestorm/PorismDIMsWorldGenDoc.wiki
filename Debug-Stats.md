# Debug Stats

Debug data is available in three places, each with a slightly different set of fields:

1. **Text overlay**: rendered on top of the viewport when *Show Debug Data* is enabled (see [World Generator Features](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-features)). Shows a handful of the most important aggregated, formatted counters (MeshPoints, PolyCount, PosInBlocks, Block/s, the queue lines, etc.). These are display-only strings.
2. **Debug Stats tool**: the Mode dropdown in the top-left of the viewport, **ChunkWorld Tools**, then the *Debug Stats* button in the tool row (see [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#debug-stats)). Displays the full debug stats struct in a dedicated panel and auto-switches target when you hover over different ChunkWorld actors.
3. **Blueprint API**: `GetDebugStats` returns the structured data (per-layer stats array, per-cache stats array, thread counts, queues, view-range factor). `GetQueueStats` fills only the queue part of the same struct, which is far cheaper when you poll. A legacy `ReadDebugStats` call returns the same data but as separate output arrays.

<p><img width="896" alt="The text overlay of Show Debug Data in an editor viewport, over a finished world" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Stats/text-overlay.png" /></p>

<p><img width="420" alt="The Debug Stats tool of the ChunkWorld Tools mode while a world generates: Cache Statistics and Thread Statistics open, with open chunk tasks per layer and a filled render queue" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Stats/debug-stats-tool.png" /></p>

<p><img width="1179" alt="Debug" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Stats/debug.png" /></p>

The rest of this page covers both the HUD counters (what you read from the text overlay) and the struct fields (what Blueprint code receives). Many concepts map 1:1 between the two, but a few exist only in one or the other.

---

# Task and Thread Stats

<p><img width="896" alt="The overlay while a world generates, with the task and thread lines marked: FileThreads, the three queue lines, Threads and ChunkTasksOpen" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Stats/hud-task-lines.png" /></p>

## ChunkTasksOpen

The number of chunks currently queued for generation or mesh rebuild. In the HUD this is shown as a single aggregated counter, in the Blueprint struct it is a per-LOD-layer array, which gives you per-layer insight from Blueprint. Should stay well below 100 in normal play. Consistently over 100 means the generator is falling behind, typically because the player is moving too fast for the current view range / thread count.

## Threads

Three numbers. The overlay shows the primary and secondary workers together as `Threads: P+S` and the file workers on a line of their own, `FileThreads: F`. The Debug Stats tool lists the three below each other as **Primary**, **Secondary** and **File**.

### First number (Primary tasks)

Workers dedicated to the primary zone, chunks within [Primary Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads) of any walker. **Target**: 0-1 once the area around the player is loaded. While a world loads or the player moves fast the number climbs. A value that stays equal to [Max Pri Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads) means your view range / movement combo is maxing out the high-priority pool. A well-warmed [cache](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) dramatically reduces this.

### Second number (Secondary tasks)

Workers handling chunks beyond the primary zone, distant LODs, new areas entering range. Less critical than primary, but a pegged value still indicates overload.

### Third number (File tasks)

Workers running the file pregeneration pipeline for cache warming. Not strictly required, but very useful for smooth gameplay on open maps. Active here just means the generator is quietly preparing tiles you'll need soon.

## CollisionQueue, RenderQueue and ISM-Queue

Three hand-over queues between the worker threads and the engine: chunks waiting for their collision setup on the game thread, chunks waiting for their render setup on the render thread, and instanced-mesh buckets with a pending update. Short spikes are normal. A line turns **red** once its queue has been non-empty for three frames in a row, which points at a real bottleneck. The per-frame budgets on the [World Generator](World-Generator#max-deferred-ism-updates-per-frame) actor are the knobs behind them.

The struct carries the collision and render queues as `CollisionQueuePending` and `RenderQueuePending`, each with an `...Updates` twin that counts how many of the waiting chunks are terraform updates. Those have priority and should be gone by the next frame.

## FileReq

`FileReq: reactive N | visPri N | visSec N` counts the pending requests of the file pipeline: reactive ones a chunk task asked for directly, and the visibility-driven pregeneration requests of the primary and the secondary range. In the struct they are `FileRequestsReactive`, `FileRequestsVisualPri` and `FileRequestsVisualSec`.

---

# HUD-only counters (text overlay)

These counters appear only in the text overlay. They are aggregated, pre-formatted strings, the struct does not expose them directly. Use the per-layer fields under [Per-LOD Breakdown](#per-lod-breakdown-debug-stats-tool) if you need the underlying numbers from Blueprint.

<p><img width="896" alt="The overlay with the counters that exist only there marked: Block/s, PosInBlocks, PolyCount and MeshPoints, and further down ChunksLoaded" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Stats/hud-counters.png" /></p>

## ChunksLoaded

Total loaded chunks across all LOD layers. As a rule of thumb, above ~10 000 the visibility test starts to dominate the game thread. If the stats line starts to flicker, you're past the sweet spot, raise the [Chunk Block Size](LOD-and-View-Range#chunk-block-size) or reduce [Sector Count](LOD-and-View-Range#per-layer-view-range) on the coarser layers.

## MeshPoints

Total vertices across all loaded chunks, shown as three numbers like [PolyCount](#polycount) below: before optimization, after it, and for collision. Proxy for memory usage. Optimization is usually easier here than for polygons because a lot of vertices are geometric redundancies that can be deduplicated.

## PolyCount

Triangle count across all loaded chunks. Broken down into sub-fields:

### native

Polygon count as generated, before any optimization. The overlay spells this one `nativ`.

### optimized

Polygon count after the vertex/index buffer optimization passes. Not every [Chunk Type](Shape-Generation) supports full optimization (bevels, for instance, prevent it). Also note that optimizing too aggressively makes terraforming imprecise because some polygons get removed.

### collision

Triangle count of the collision geometry. Should be much lower than render geometry, collisions only run on the finest layer(s), and ideally as box / convex primitives rather than trimesh.

## Ray-tracing segments

The ray-tracing segment count the generator keeps has no line in the overlay and no field in the struct. What it holds and what it leaves out is under [Raytracing, Segment budget](Multi-Material-and-Seamless-Material-Blending#segment-budget). The generator compares it against [Max Ray Tracing Segments](World-Generator#max-ray-tracing-segments) on its own, and once the cap is reached new sections get no RT geometry, so the Shader Binding Table cannot overflow. The price is a visual inconsistency, the skipped sections are missing from ray-traced effects, and that is hard to debug after the fact. What tells you is the Output Log: every denied section writes a warning tagged `[RT-CAP DENIED]` with the current count, the cap and the number of segments it needed. If you see that warning, either raise the cap (if you have the VRAM) or switch **Shadows** off on the coarsest LOD layer, which takes it out of ray tracing.

## PosInBlocks

Current position of the **editor camera** (or the first registered walker if the game is running) in block coordinates. Same units as `Block World Pos` from [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#block-world-pos).

## Blocks/s

Labelled `Block/s` in the overlay. Current speed of the editor camera / first walker, measured in [Base Block Size](LOD-and-View-Range#base-block-size) units per second. Example: if you travel 100 blocks/s with a base block size of 100 units, you move 10 000 Unreal units per second. High numbers indicate the generator is being asked to stream fast, a common cause of other stats running hot.

---

# Cache Stats

The plugin ships multiple cache managers: **DriveCache**, **MeshCache**, **DriveSave**, **MeshSave**, and one or more **CustomSave** managers (one per custom-data slot, if you use custom per-block data). Each reports its own stats, either aggregated in the text overlay, or as individual entries in the struct's cache stats array.

## ActiveCache

Read vs. write counters for the memory-resident portion of caches. In normal gameplay, reads should outnumber writes, that means the player is revisiting areas and the cache is doing its job. If writes dominate, you might be generating new tiles too fast or the [Max Cache Mem Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) is too low and the LRU is evicting useful data prematurely.

## RAM

One magenta line that starts with `RAM:` and lists every memory consumer of the generator in MiB: `DriveCache` and `MeshCache` for generated data, `DriveSave`, `MeshSave` and one `CustomSave[n]` per custom data slot for terraformed and user-modified data, `SharedPool` for the pool the chunks share, and `VStack` for the scratch arenas of the worker threads that are active right now.

The save entries grow with active terraforming and with every rendered chunk, because the [Poly Cache](Save-and-Cache-System#poly-cache) blobs live there too. They shrink when Auto Save writes old files out, which is what [Max Save Mem Use](World-Generator#chunk-world-cache) triggers, or on [ManualSave](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#cache-and-save-management). The cache entries are capped by [Max Cache Mem Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache).

---

# The block under the camera

The last lines of the overlay describe one spot instead of the whole world. They are there for authoring: you fly somewhere and read off what the generator made of it.

- **Biome**: the name and index of the biome the block at the camera position belongs to, and its side of the [Dual Switch](Biome-Configurations#dual-switch), `Branch A` or `Branch B / single`. A biome whose Dual Switch field is empty reads `Branch A`, because an empty field acts like a constant above zero.
- **BlockData**: the material index, biome index and switch bit of that block, plus its raw stored value.
- **CacheKey**: the cache file key and the block's index inside its chunk. Useful when you report a bug.
- **Look**: what the camera is looking at: the distance in metres, the name of the mesh or the terrain, and the block coordinates of the hit. It also finds meshes without collision, plants for example.
- **Camera**: the camera position in blocks with yaw and pitch.

The first three need the cache and only appear on the **ChunkWorld** class, the full [generator variant](Generator-Variants). When the block is not in memory at that moment the overlay says `BlockData: unavailable` in red.

---

# Per-LOD Breakdown (Debug Stats tool)

The Debug Stats tool adds a second tier of detail not available in the text overlay: **per-LOD-layer** stats. For each layer you see:

- `LoadedChunks` / `ActiveChunks`: counts in memory vs. actually rendered.
- `LoadedPolygons` / `ActivePolygons`: triangle counts.
- `LoadedVertices` / `ActiveVertices`: vertex counts.
- `LoadedMeshInstances` / `ActiveMeshInstances`: ISM instance counts.
- Subcategories for **with shadows**: same counts but limited to chunks that cast shadows.
- Subcategories for **with collision**: same counts but limited to collidable chunks.
- `MaterialCounts`: a map of material index → block count (aggregated). Useful for telemetry or to find materials that are never used.
- `CollisionProfileVariations`: list of collision profile / enabled combinations on this layer, with the chunk count using each.

<p><img width="420" alt="Per-Layer Statistics in the Debug Stats tool: for a layer its loaded and active chunks, vertices and mesh instances, the same for shadows and collision, the materials with their chunk counts and the collision profiles" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Stats/panel-per-layer.png" /></p>

Per cache, you see:

- **Cache Name**: cache identifier (DriveCache, MeshCache, DriveSave, MeshSave, or one of the CustomSave slots).
- **Read Count** / **Write Count**.
- **RAM Size** (in bytes), block-data-only RAM, used for the cleanup threshold comparison against [Max Cache Mem Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache).
- **Total Memory Size** (in bytes), full OS footprint, including arena overhead.
- **Cache File Count**: number of cache files currently resident in RAM.
- **Arena Count**: pool-allocator arenas in use.

The MiB values in the text overlay are these same numbers divided by 1048576 for readability.

<p><img width="420" alt="Cache Statistics and Thread Statistics in the Debug Stats tool: reads, writes, memory, files and arenas per cache, then thread counts, open chunk tasks per layer, pending queues and the view range factor" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Stats/panel-cache-threads.png" /></p>

---

# Top-level struct fields

The remaining fields on the debug stats struct sit at the top level rather than nested inside a layer or cache entry:

- **Thread Counts**: three integers in order: `[Pri, Sec, File]`. Same numbers as the `Threads` and `FileThreads` lines in the HUD but delivered as an array for Blueprint code.
- **Chunk Tasks Open**: the open chunk tasks per LOD layer.
- **Collision Queue Pending**, **Render Queue Pending** and their **Updates** twins, plus the three **File Requests** counters: see [CollisionQueue, RenderQueue and ISM-Queue](#collisionqueue-renderqueue-and-ism-queue) and [FileReq](#filereq) above.
- **View Range Factor**: the dynamic view-range multiplier currently in effect. Driven automatically by the *Target Frame Time* / *Frame View Range Factor* settings on the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-per-performance) actor. The overlay shows it as `ViewRangeFactor`. In steady play with no frame-budget issues it sits near 1.0. Persistent values below 1.0 mean the adaptation is shrinking the view range to hit the target frame rate, consider increasing thread counts, lowering LOD sector counts, or improving your cache hit rate.

---

# Reading the stats, quick guide

Scan the overlay in this order for troubleshooting:

1. **`Threads` → first number** stuck at **Max Pri Tasks**? The primary workers cannot keep up. Check movement speed, cache availability, and Max Pri Tasks.
2. **`ChunkTasksOpen`** persistently high? Queue is growing. Either thread count is too low, or there's a structural issue with chunk size / view range.
3. **`PolyCount.native`** climbing without bound? Too many chunks with too much detail. Lower SectorCount on distant layers, or switch on **Use Simple Material** or direction culling on those layers, both are [LOD layer settings](LOD-and-View-Range).
4. **A queue line in red** (`CollisionQueue`, `RenderQueue`, `ISM-Queue`)? The game thread or render thread cannot keep up with what the workers hand over. Look at the per-frame budgets on the World Generator actor.
5. **`DriveSave` / `MeshSave` on the `RAM` line** large? Terraforming data and cached polygons building up in RAM. Check that Auto Save is on, or trigger `ManualSave`.

For deeper analysis, open **Unreal Insights** and filter for plugin threads, the stats panel is a quick glance, but Insights gives you per-frame timings.

---

## Where to go next

- **The actor and its debug toggles**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator), owns the debug flags and returns the stats struct.
- **Per-LOD settings behind the layer breakdown**: [LOD and View Range](LOD-and-View-Range).
- **The viewport hover tool**: [Editor Modes, Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#debug-stats).
