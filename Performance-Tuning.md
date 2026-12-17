# Performance Tuning Guide

Why does our World Generator have so many tuning knobs? Because different projects need different things. A fast-paced game needs snappy pop-in near the player. A massive open world needs steady background streaming. Mobile needs to be stingy with threads. This guide helps you understand which knobs matter for your use case, and how to read the debug stats to know when to turn them.

## Quick Diagnosis

Before tuning, understand what's actually slow. Enable **Show Debug Data** in your ChunkWorld actor (see [Chunk World Features](World-Generator#chunk-world-features)) and check the on-screen numbers:

- **ChunkTasksOpen trending above 100?** The generator is falling behind. Either reduce view range, increase thread count, or check if you're moving too fast.
- **Threads pegged at Max Pri Tasks / Max Sec Tasks?** You're CPU-bound on chunk generation. More threads won't help, reduce detail, shrink view range, or optimize your WorldGenDef.
- **Ray-tracing segments near the cap?** New chunks skip RT geometry to prevent crashes. Reduce the count or raise **Max Ray Tracing Segments**.
- **MemoryCacheSize swelling?** Your view range is pulling in too much speculative data. Shrink **File Range** or reduce **Max Cache Mem Use**.

For the full debug stats breakdown, open the **Debug Stats** tool (see [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#debug-stats)) and read the detailed counters. The [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) page explains every field.

---

## Tuning by Use Case

### Fast Movement (Vehicles, Racing, Sprinting Players)

Your challenge: chunks must pop in instantly because the player covers vast distances in a single frame.

**Problem symptoms:**
- ChunkTasksOpen spikes to 500+ when accelerating
- Player sees gray chunks (missing meshes) for a second or two
- Primary threads maxed out

**Tuning strategy:**

1. **Increase primary worker threads.** More hands on high-priority chunks near the player.
   - Set **Max Pri Tasks** to the number of logical CPU cores minus 1 (e.g., 6 on a 8-core system).
   - Default is 2, this is safe but slow on modern hardware.

2. **Warm the cache early.** File-task threads can pre-generate tiles ahead of the player.
   - Set **Max File Tasks** to 2-4. Each worker pre-generates batches (cache files) before the player arrives.
   - Only works if **Use Cache** is enabled and you have a persistent **Cache Target** folder.
   - Test once: the first run will cache-miss and be slow, subsequent runs use cached tiles and are fast.

3. **Tighten the primary zone.** Chunks within **Primary Range** (chunks of the finest LOD around the player) get top priority.
   - Default is 2.0, reasonable for walking speed.
   - For vehicles, 3.0-4.0 gives the generator more prep time before the player arrives.
   - **Caveat:** larger primary zones = more chunks in the high-priority queue, which can backfire if threads aren't scaled up.

4. **Ease off secondary tasks when primary is overloaded.**
   - Set **ViewRangeTaskBrake** lower (e.g., 100 instead of 200). When too many tasks are pending, don't spawn new secondary work.
   - This prevents background LODs from starving the primary zone.

**Example config for a vehicle racing game:**
- **Max Pri Tasks:** 6
- **Max Sec Tasks:** 1
- **Max File Tasks:** 3
- **Primary Range:** 3.5
- **ViewRangeTaskBrake:** 150
- **Use Cache:** true
- **Max Cache Mem Use:** 2048 (if VRAM permits)

---

### Large Worlds / High View Range

Your challenge: you need to stream many chunks across a huge visible distance without overloading memory or the CPU.

**Problem symptoms:**
- ChunksLoaded exceeds 10,000 (visibility culling starts to lag)
- MeshPoints explodes (memory usage)
- Visibility tests flicker (game thread bottleneck)

**Tuning strategy:**

1. **Reduce detail on distant LODs.** Each LOD should generate at coarser resolution as distance increases.
   - In your [LOD layer stack](LOD-and-View-Range#per-layer-view-range), adjust **Sector Count** downward for outer layers. Fewer chunks = fewer visibility tests.
   - Increase **Block Size** for distant LODs (e.g., 1 block = 4× the size) to keep polygon budgets in check.

2. **Increase chunk size on the primary layer.**
   - In your WorldGenDef, raise **Chunk Block Size** (the number of blocks per chunk in XY).
   - Larger chunks = fewer draw calls and smaller chunk arrays, but they take longer to generate.
   - Sweet spot is usually 32-64 blocks per side depending on complexity.

3. **Use secondary threads aggressively for background LODs.**
   - Set **Max Sec Tasks** to 3-4 to quietly generate distant chunks in the background.
   - Primary threads stay focused on the player's immediate zone.

4. **Enable file-task pregeneration to smooth disk I/O.**
   - **Max File Tasks:** 2-3. Quietly pre-generates batch files that the player will eventually need.
   - Spreads the generation cost over time instead of a burst when the player arrives.

5. **Tune the dynamic view-range adaptation loop.**
   - **Target Frame Time Min / Max:** set these to your target frame budget (e.g., Min=0.01s for 100 FPS, Max=0.016s for 60 FPS).
   - When frame time stays below Min, view range expands (generator can handle more distance).
   - When frame time exceeds Max, view range shrinks (prioritize smoothness).
   - Keep Max ≈ 1.5 × Min to avoid oscillation.

6. **View-range expansion is saturation-gated.**
   - The range only grows when the previous streaming pass fully finished everything in range, so a deep task queue holds expansion back on its own.
   - **ViewRangeTaskBrake** has no effect, kept for API compatibility.

**Example config for a 50 km² open-world game:**
- **Max Pri Tasks:** 2-3
- **Max Sec Tasks:** 4
- **Max File Tasks:** 2
- **Target Frame Time Min:** 0.008 (125 FPS)
- **Target Frame Time Max:** 0.012 (83 FPS)
- **ViewRangeTaskBrake:** 300
- **Frame View Range Factor Min/Max:** 0.25 / 1.5
- **Max Chunks Per Step:** 1000 (let the planner queue many chunks per refresh pass)
- **Chunk Block Size:** 48 (trade generation time for fewer chunks)

---

### Weak Hardware / Mobile

Your challenge: minimize CPU and memory footprint, trade polish for responsiveness.

**Problem symptoms:**
- Worker threads frequently maxed out on older CPUs
- Stutter from GC or memory pressure
- Frame time spikes from collision setup or ISM component management

**Tuning strategy:**

1. **Keep thread counts low to avoid contention.**
   - **Max Pri Tasks:** 1. Let one dedicated worker handle primary chunks.
   - **Max Sec Tasks:** 1. One background worker for LODs.
   - More threads cause context-switch overhead on mobile/weak CPUs.

2. **Reduce per-chunk memory footprint.**
   - Lower **Chunk Block Size** (e.g., 16-24 instead of 32-64). Smaller chunks = less scratch allocation per generation.
   - Reduce **Max Instances Per ISM** from 2048 to 512-1024. Fewer instances per component = more components, but each generation round is lighter.
   - This trades draw calls for stability on frame time.

3. **Cap ISM pool growth.**
   - **ISM Pool Growth Per Miss:** set to 1 (default, safe). Each collision pool miss grows by 1, learning slowly to peak demand.
   - On a frame-time budget, slow is better than aggressive overshooting.

4. **Reduce frame deferral budgets.**
   - **Max Deferred ISM Updates Per Frame:** 32 (default). Lower it to 16 to spread instance updates across more frames.
   - **Max Deferred Chunk Destructions Per Frame:** 128. Spread chunk teardown over multiple frames.
   - **Max Deferred Collision Setups Per Frame:** 8. Spread Chaos AddGeometry over multiple ticks.
   - Lower values = less per-frame spike, but longer warm-up times.

5. **Disable features you don't need.**
   - **Max Ray Tracing Segments:** 0 (or very low). RT is expensive on mobile, skip it.
   - **Use Cache:** false on very constrained devices (saves cache I/O overhead, but trades disk speed for regen CPU).
   - **Activate Chunk Update Events:** false if you don't use them. Saves a small per-chunk dispatch cost.

6. **Set scratch allocator conservatively.**
   - **Virtual Thread Stack:** 32 MiB (default). Each worker thread reserves this much RAM up front. Lower on very tight RAM budgets (16-24 MiB).
   - Larger values = fewer reallocs under load, but higher upfront reservation.

**Example config for mobile / weak hardware:**
- **Max Pri Tasks:** 1
- **Max Sec Tasks:** 1
- **Max File Tasks:** 0 (skip cache pregeneration, focus on real-time generation)
- **Chunk Block Size:** 16-20
- **Max Instances Per ISM:** 512
- **ISM Pool Growth Per Miss:** 1
- **Max Deferred ISM Updates Per Frame:** 8
- **Max Deferred Chunk Destructions Per Frame:** 64
- **Max Deferred Collision Setups Per Frame:** 4
- **Max Ray Tracing Segments:** 0
- **Virtual Thread Stack:** 16
- **Use Cache:** false (unless you have persistent storage)
- **Target Frame Time Min/Max:** 0.016 / 0.033 (60 FPS with 5 ms dead band)

---

### Detail-Rich Worlds (Dense Meshes, Multi-Material)

Your challenge: manage ISM component and collision explosion without frame-time death.

**Problem symptoms:**
- Per-chunk material count is high (5-20 materials per chunk)
- ISM components proliferate (hundreds or thousands)
- Collision setup (Chaos AddGeometry) is a bottleneck
- Draw-call count is extreme

**Tuning strategy:**

1. **Consolidate materials in your mesh definitions.**
   - Use a shared material palette and instance parameters instead of unique materials per chunk.
   - Merge similar materials to reduce slot count per chunk.
   - See your WorldGenDef's **World Mesh Material Defs**: less is more.

2. **Set ISM limits thoughtfully.**
   - **Max Instances Per ISM:** lower from 2048 to 1024 or even 512. More ISM components, but each is lighter to update.
   - More components = more draw calls, but component updates (Add/Remove) per frame are faster.

3. **Budget collision setup carefully.**
   - **Max Deferred Collision Setups Per Frame:** 16-32. Spread Chaos body creation over many frames.
   - **ISM Pool Growth Per Miss:** 1 (conservative). Grow collision pools gradually, don't overshoot.

4. **Merge render proxies for parent chunks.**
   - **Max Merged Proxy GPU Inits Per Frame:** 8-16. Parent chunks can merge their children's geometry into one big proxy to reduce draw calls.
   - Falls back gracefully: children render individually while the merge is building.

5. **Monitor ray-tracing per-segment budget.**
   - Each material section counts as one RT segment. With multi-material chunks, segments add up fast.
   - **Max Ray Tracing Segments:** set to a safe value (16000-32000 depending on VRAM).
   - If you hit the cap, new chunks skip RT geometry, set a lower cap if you see this warning, or reduce RT-enabled LODs.

6. **Increase cache to avoid regeneration.**
   - **Max Cache Mem Use:** 2048-4096 MiB. With multi-material chunks, regeneration is expensive.
   - **Use Cache:** true. Disk cache amortizes multi-material work across re-entries.

**Example config for a dense city / cave / detailed forest:**
- **Max Instances Per ISM:** 512-1024
- **Max Deferred ISM Updates Per Frame:** 32
- **Max Deferred Chunk Destructions Per Frame:** 256
- **Max Deferred Collision Setups Per Frame:** 32
- **Max Merged Proxy GPU Inits Per Frame:** 16
- **Max Ray Tracing Segments:** 16000
- **Max Cache Mem Use:** 3072
- **Use Cache:** true
- **Cache Arena Size:** 256 MiB (larger arena for bursty cache I/O)
- **Virtual Thread Stack:** 64 MiB (more scratch space for multi-stage generation)
- **Chunk Block Size:** 32-48 (balance detail vs. generation time)

---

### Stability / Stack Overflow & Memory Leaks

Your challenge: prevent crashes from arena exhaustion, memory fragmentation, or hanging threads.

**Problem symptoms:**
- Rare crashes in chunk generation (stack trace mentions CGeneratorScratchAllocator)
- Memory usage creeps up and never shrinks
- Generator hangs or becomes unresponsive after hours

**Tuning strategy:**

1. **Increase per-thread scratch allocator.**
   - **Virtual Thread Stack:** raise from 32 to 64-128 MiB if you see allocator warnings or hard crashes during complex generation.
   - Larger = more elbow room for deep recursion, temporary buffers, and noisy custom WorldGenDef code.
   - Trade-off: higher up-front RAM reservation (e.g., 128 MiB × 8 threads = 1 GiB reserved at startup).

2. **Increase arena sizes for cache / save buffers.**
   - **Cache Arena Size:** 256-512 MiB (from default 128). Reduces allocation churn during bursty cache I/O.
   - **Save Arena Size:** 16-64 MiB (from default 1). Larger arena for terraformed data serialization.
   - **Custom Data Arena Size:** 4-16 MiB (from default 1) if using custom per-block data.

3. **Defer heavy frame operations carefully.**
   - **Max Deferred Chunk Destructions Per Frame:** cap at 256-512. Destroying many chunks at once can fragment memory.
   - **Max Deferred Collision Setups Per Frame:** 32. Spread AddGeometry calls so the Chaos allocator doesn't spike.

4. **Validate with stress tests.**
   - Run the generator for 2+ hours in a stress scenario (fast movement, lots of terraforming, frequent saves).
   - Watch Task Manager / Instruments for memory creep and thread deadlocks.
   - If memory grows monotonically, you may have a cache eviction issue, check **Max Cache Mem Use**.

5. **Enable chunk event validation (editor only).**
   - **Activate Chunk Update Events:** true during development. This triggers blueprint callbacks that can expose custom-code issues.
   - **Activate Chunk Edit Functions:** true if you mutate mesh arrays in events. Validates array consistency.
   - Both add overhead, so disable for shipping builds.

**Hardened config for long-running servers / stress tests:**
- **Virtual Thread Stack:** 96-128 MiB
- **Cache Arena Size:** 256 MiB
- **Save Arena Size:** 32 MiB
- **Custom Data Arena Size:** 8 MiB
- **Max Deferred Chunk Destructions Per Frame:** 256
- **Max Deferred Collision Setups Per Frame:** 32
- **Max Deferred ISM Updates Per Frame:** 32
- **Max Instances Per ISM:** 1024 (conservative)
- **ISM Pool Growth Per Miss:** 1 (no aggressive overshooting)
- **Use Cache:** true (amortizes regeneration cost)
- **Auto Save:** true (let the system manage save timing)

---

## Quick Reference: All Tuning Properties

| Property | Category | Default | Effect |
|----------|----------|---------|--------|
| **Max Pri Tasks** | ChunkWorldThreads | 2 | Workers handling primary (near-player) chunks. Increase for fast movement, decrease for weak CPU. |
| **Max Sec Tasks** | ChunkWorldThreads | 2 | Workers handling background LODs. Increase for large worlds, can be 1 on mobile. |
| **Max File Tasks** | ChunkWorldThreads | 8 | Workers pre-generating cache files ahead of the player. 0 to disable, 2-4 for active cache warming. |
| **Max Chunks Per Step** | ChunkWorldPer | 500 | Max chunks enqueued per `CheckChunkPoses()` planning pass. Higher values improve CPU utilization in the planning pass but can briefly produce a "donut of terrain" where outer chunks load before inner ones during fast movement. Lower it to enforce stricter inside-out ordering at the cost of some idle CPU headroom. |
| **Primary Range** | ChunkWorldThreads | 2.0 | Radius (in finest-LOD chunks) around walkers considered "primary". A value of 2.0 covers a 5x5x5 cube of chunks (counting the walker's own chunk). Everything outside is secondary. 3 to 4 for fast vehicles or teleports, smaller on mobile. |
| **Target Frame Time Min** | ChunkWorldPer | 0.01 | Lower FPS threshold (seconds). Below this, view range expands. Set to your target 100% FPS. |
| **Target Frame Time Max** | ChunkWorldPer | 0.015 | Upper FPS threshold (seconds). Above this, view range shrinks. Keep ~1.5× Min to avoid oscillation. |
| **Frame View Range Factor Min** | ChunkWorldPer | 0.25 | Minimum view-range multiplier. Won't collapse below this even under heavy load. |
| **Frame View Range Factor Max** | ChunkWorldPer | 1.5 | Maximum view-range multiplier. Won't expand above this even at good FPS. |
| **ViewRangeTaskBrake** | ChunkWorldPer | 200 | Has no effect, kept for API compatibility. View-range growth is gated on pass saturation: the range only expands when the previous pass finished everything in range. |
| **Chunk Out Of Range** | ChunkWorldPer | 20 | Refresh cycles a chunk must stay out of range before unloading. Effective unload delay is `ChunkOutOfRange * ChunkRefreshTime` (so 20 with a 0.25s refresh = 5 seconds in memory after the player leaves). Raising it smooths oscillation at chunk borders, lowering tightens memory at the cost of regeneration on re-entry. |
| **Max Instances Per ISM** | ChunkWorldFeatures | 2048 | Max instances per instancing bucket: shard size on the plugin's own backend, per-component split on the legacy UE path. Lower for detail-rich games (512-1024), higher for sparse worlds. |
| **Chunk Group Size** | WorldGenDef | 2, 2, 2 | Size of one render group in merge units (with a 2x2x2 merge, a (2,2,2) group spans 4x4x4 chunks). Smaller groups cull more precisely and keep re-cache tasks small, larger groups mean fewer scene primitives. See [Chunk Group Size](World-Generator#chunk-group-size). |
| **Static Cache Settle Ticks** | WorldGenDef | 30 | Ticks a group must stay unchanged before its draw commands are re-cached. While it churns it draws through the dynamic path. |
| **Static Cache Rebuilds Per Tick** | WorldGenDef | 1 | Cap on group re-caches per tick, each is a full proxy recreate, stacking several into one tick causes a hitch. |
| **Max Deferred ISM Updates Per Frame** | WorldGenDef | 32 | Spread ISM Add/Remove work over multiple frames. Balance between responsiveness and spike prevention. |
| **Max Deferred Chunk Destructions Per Frame** | WorldGenDef | 256 | Chunk teardown per frame. Lower = shorter spike, higher = faster cleanup. 64-256 is typical. |
| **Max Deferred Collision Setups Per Frame** | WorldGenDef | 16 | Chaos AddGeometry calls per frame. Lower for stable frame time (8-16), higher for faster load (32-64). |
| **Max Merged Proxy GPU Inits Per Frame** | WorldGenDef | 8 | Parent chunk render-proxy merges per frame. Higher for faster pop-in consolidation (8-32), lower to spread cost. |
| **ISM Pool Growth Per Miss** | WorldGenDef | 1 | Collision pool learning rate. 1 = gentle (safe), higher = faster convergence at risk of overshoot. |
| **Max Ray Tracing Segments** | ChunkWorldFeatures | 32000 | Limit RT geometry to prevent SBT overflow crashes. 0 to disable RT, 16000-32000 typical. |
| **Virtual Thread Stack** | ChunkWorldThreads | 32 | Per-worker-thread bump-arena size (MiB). Larger = fewer reallocs, higher up-front memory. 32-128 typical. |
| **Use Cache** | ChunkWorldCache | true | Enable disk cache of generated chunks. Dramatically faster re-entry, disable only for debugging. |
| **Max Cache Mem Use** | ChunkWorldCache | 1024 | Max cache data in RAM (MiB). When exceeded, LRU evicts oldest. Higher = fewer evictions, more RAM. |
| **Cache Arena Size** | ChunkWorldMemory | 128 | Allocator arena for cache I/O buffers (MiB). Larger = fewer allocs, higher memory. 128-512 typical. |
| **Max File Seed Requests Per Call** | ChunkWorldThreads | 1 | Batch keys per file-task seeding call. 0 = all proactive pregeneration off (reactive only), 1 = safe gradual pre-gen, higher = faster filling at starvation risk. |
| **Save Arena Size** | ChunkWorldMemory | 1 | Allocator arena for terraformed data (MiB). Larger for heavy terraforming (4-64 MiB). |
| **Custom Data Arena Size** | ChunkWorldMemory | 1 | Allocator arena for custom per-block data (MiB). Increase if using custom data (4-16 MiB). |
| **Component Count** | ChunkWorldThreads | 2 | Number of ChunkComponents. Usually 2 (primary + terraform). Rarely changed. |

---

## Where to go next

- **[Debug Stats](Debug-Stats)**: Deep dive into every counter and what it means for your tuning.
- **[World Generator](World-Generator)**: Full reference for all ChunkWorld properties.
- **[LOD and View Range](LOD-and-View-Range)**: Per-LOD configuration (sector count, render range, block size, feature switches).
- **[Chunk World Walker](Chunk-World-Walker)**: How to register movement sources that drive streaming.
- **[Biome Configurations](Biome-Configurations#performance-recommendations)**: Biome-side performance pitfalls (overlap zones, instruction count, noise complexity).
- **[Multi-Material and Seamless Material Blending](Multi-Material-and-Seamless-Material-Blending#performance-considerations)**: Per-pixel shader cost of multi-material rendering.
- **[Save and Cache System](Save-and-Cache-System)**: Cache file size and on-disk arena tuning.
- **[Frequently Asked Questions](Frequently-Asked-Questions)**: Common performance problems and quick fixes.