The World Generator provides three complementary debug views, each with a slightly different set of fields:

1. **Text overlay** — rendered on top of the viewport when `ShowDebugData` is enabled (see [World Generator Features](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-features)). Shows a handful of the most important **aggregated, formatted** counters (`MeshPoints`, `PolyCount`, `PosInBlocks`, `Blocks/s`, ray-tracing segments, etc.). These are display-only strings, not struct fields.
2. **Debug Stats editor mode** — selected from the Mode dropdown in the top-left of the viewport (see [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes)). Displays the full `FChunkWorldDebugStats` struct in a dedicated panel and auto-switches target when you hover over different ChunkWorld actors.
3. **Blueprint API** — `GetDebugStats(out FChunkWorldDebugStats)` returns the structured data (per-layer `FChunkLayerStats` array, per-cache `FCacheManagerStats` array, thread counts, view-range factor). A legacy `ReadDebugStats(out …)` call returns the same data but as separate output arrays.

<img width="1179" height="740" alt="Debug" src="https://github.com/user-attachments/assets/170b54c5-162d-4981-9973-4b437ef03bde" />

The rest of this page covers both the HUD counters (what you read from the text overlay) and the struct fields (what Blueprint code receives). Many concepts map 1:1 between the two, but a few exist only in one or the other.

---

# Task and Thread Stats

## ChunkTasksOpen

The number of chunks currently queued for generation or mesh rebuild. In the HUD this is shown as a single aggregated counter; in the struct (`FChunkWorldDebugStats::ChunkTasksOpen`) it is a `TArray<int32>` with one entry per LOD layer, which gives you per-layer insight from Blueprint. Should stay well below 100 in normal play. Consistently over 100 means the generator is falling behind, typically because the player is moving too fast for the current view range / thread count.

## Threads

Three numbers side by side: `PrimaryActive / SecondaryActive / FileActive`.

### First number (Primary tasks)

Workers dedicated to the primary zone — chunks within [Primary Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads) of any walker. **Target**: 0–1 in normal play. A value equal to [Max Pri Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads) means your view range / movement combo is maxing out the high-priority pool. A well-warmed [cache](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) dramatically reduces this.

### Second number (Secondary tasks)

Workers handling chunks beyond the primary zone — distant LODs, new areas entering range. Less critical than primary, but a pegged value still indicates overload.

### Third number (File tasks)

Workers running the file pregeneration pipeline for cache warming. Not strictly required, but very useful for smooth gameplay on open maps. Active here just means the generator is quietly preparing tiles you'll need soon.

---

# HUD-only counters (text overlay)

These counters appear only in the text overlay. They are aggregated, pre-formatted strings — the struct does not expose them directly. Use the per-layer fields under [Per-LOD Breakdown](#per-lod-breakdown-debug-stats-editor-mode) if you need the underlying numbers from Blueprint.

## ChunksLoaded

Total loaded chunks across all LOD layers. As a rule of thumb, above ~10 000 the visibility test starts to dominate the game thread. If the stats line starts to flicker, you're past the sweet spot — raise the [block count per chunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#chunk-block-size) or reduce [Sector Count](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#sector-count) on the coarser layers.

## MeshPoints

Total vertices across all loaded chunks. Proxy for memory usage. Optimization is usually easier here than for polygons because a lot of vertices are geometric redundancies that can be deduplicated.

## PolyCount

Triangle count across all loaded chunks. Broken down into sub-fields:

### native

Polygon count as generated, before any optimization.

### optimized

Polygon count after the vertex/index buffer optimization passes. Not every [Chunk Type](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools) supports full optimization (bevels, for instance, prevent it). Also note that optimizing too aggressively makes terraforming imprecise because some polygons get removed.

### collision

Triangle count of the collision geometry. Should be much lower than render geometry — collisions only run on the finest layer(s), and ideally as box / convex primitives rather than trimesh.

## Ray-tracing segments

Total ray-tracing segment count across all chunks, compared against [Max Ray Tracing Segments](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator). If total approaches the cap, new chunks will skip RT geometry to prevent the Shader Binding Table from overflowing — a visual inconsistency that's hard to debug after the fact. If you see that warning, either raise the cap (if you have the VRAM) or reduce RT-enabled LOD layers.

## PosInBlocks

Current position of the **editor camera** (or the first registered walker if the game is running) in block coordinates. Same units as `Block World Pos` from [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#block-world-pos).

## Blocks/s

Current speed of the editor camera / first walker, measured in [Base Block Size](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#base-block-size) units per second. Example: if you travel 100 blocks/s with a base block size of 100 units, you move 10 000 Unreal units per second. High numbers indicate the generator is being asked to stream fast — a common cause of other stats running hot.

---

# Cache Stats

The plugin ships multiple cache managers: `DriveCache`, `MeshCache`, `DriveSave`, `MeshSave`, and one or more `CustomSave` managers (one per custom-data slot, if you use custom per-block data). Each reports its own stats — either aggregated in the text overlay, or as individual `FCacheManagerStats` entries in the struct's `CacheStats` array.

## ActiveCache

Read vs. write counters for the memory-resident portion of caches. In normal gameplay, reads should outnumber writes — that means the player is revisiting areas and the cache is paying off. If writes dominate, you might be generating new tiles too fast or the [Max Cache Mem Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) is too low and the LRU is evicting useful data prematurely.

## MemoryCacheSize

Displayed as `A+B MiB` — e.g., `256+16 MiB`. `A` is the primary cache data (generated chunks ready to become mesh); `B` is preparatory data for more complex cross-chunk operations (grass exposure tests, multi-chunk template validation, etc.).

Low `B` is a good sign. Large `B` suggests the generator is doing speculative work far ahead of the player — usually because [File Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) is too small (generator can't look far enough ahead to start early) or because the player is moving too fast.

## MemorySaveSize

Memory used for terraformed / user-modified data. Grows with active terraforming. Shrinks on [ManualSave](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#cache-management) / auto-save (the data moves to disk).

---

# Per-LOD Breakdown (Debug Stats Editor Mode)

The Debug Stats editor mode adds a second tier of detail not available in the text overlay — **per-LOD-layer** stats from `FChunkLayerStats`. For each layer you see:

- `LoadedChunks` / `ActiveChunks` — counts in memory vs. actually rendered.
- `LoadedPolygons` / `ActivePolygons` — triangle counts.
- `LoadedVertices` / `ActiveVertices` — vertex counts.
- `LoadedMeshInstances` / `ActiveMeshInstances` — ISM instance counts.
- Subcategories for **with shadows** — same counts but limited to chunks that cast shadows.
- Subcategories for **with collision** — same counts but limited to collidable chunks.
- `MaterialCounts` — a map of material index → block count (aggregated). Useful for telemetry or to find sink materials that aren't used.
- `CollisionProfileVariations` — list of collision profile / enabled combinations on this layer, with the chunk count using each.

Per-cache (`FCacheManagerStats`) you see:

- `CacheName` — cache identifier (`DriveCache`, `MeshCache`, `DriveSave`, `MeshSave`, or one of the `CustomSave` slots).
- `ReadCount` / `WriteCount` (`int32`).
- `RAMSize` (`int64`, **bytes**) — block-data-only RAM, used for the cleanup threshold comparison against [Max Cache Mem Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache).
- `TotalMemorySize` (`int64`, **bytes**) — full OS footprint, including arena overhead.
- `CacheFileCount` (`int32`) — number of cache files currently resident in RAM.
- `ArenaCount` (`int32`) — pool-allocator arenas in use.

The MiB values in the text overlay are these same numbers divided by 1048576 for readability.

---

# Top-level struct fields

The remaining fields on `FChunkWorldDebugStats` sit at the top level rather than nested inside a layer or cache entry:

- **`ThreadCounts`** (`TArray<int32>`) — three integers in order: `[TaskCount, TaskSecCount, TaskFileCount]`. Same numbers as the `Threads` triplet in the HUD but delivered as an array for Blueprint code.
- **`ViewRangeFactor`** (`float`) — the dynamic view-range multiplier currently in effect. Driven automatically by the `TargetFrameTime` / `FrameViewRangeFactor` settings on the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-per) actor. In steady play with no frame-budget issues it sits near 1.0. Persistent values below 1.0 mean the adaptation is shrinking the view range to hit the target frame rate — consider increasing thread counts, lowering LOD sector counts, or improving your cache hit rate.

---

# Reading the stats — quick guide

Scan the overlay in this order for troubleshooting:

1. **`Threads` → first number** not ~0? You're overloading the primary pool. Check movement speed, cache availability, and pri thread count.
2. **`ChunkTasksOpen`** persistently high? Queue is growing. Either thread count is too low, or there's a structural issue with chunk size / view range.
3. **`PolyCount.native`** climbing without bound? Too many chunks with too much detail. Lower SectorCount on distant layers, or use `bUseSimpleMaterial` / direction culling.
4. **`MemorySaveSize`** large? Terraforming data building up in RAM. Trigger `ManualSave`.
5. **`MemoryCacheSize`**'s `B` value large? Too much speculative work ahead of the player. Usually solved by raising File Range a bit or slowing movement.

For deeper analysis, open **Unreal Insights** and filter for plugin threads — the stats panel is a quick glance, but Insights gives you per-frame timings.

---

# See also

- [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) — the actor owning the debug toggles and returning the stats struct.
- [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) — per-LOD settings that show up in the per-layer breakdown.
- [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes) — the ChunkWorld Debug Stats editor mode.
