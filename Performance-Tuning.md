# Performance Tuning Guide

Why does our World Generator have so many tuning knobs? Because different projects need different things. A fast-paced game needs snappy pop-in near the player. A massive open world needs steady background streaming. Mobile needs to be stingy with threads. This guide helps you understand which knobs matter for your use case, and how to read the debug stats to know when to turn them.

## Quick Diagnosis

Before tuning, understand what's actually slow. Enable **Show Debug Data** in your ChunkWorld actor (see [Chunk World Features](World-Generator#chunk-world-features)) and check the on-screen numbers:

- **ChunkTasksOpen trending above 100?** The generator is falling behind. Either reduce view range, increase thread count, or check if you're moving too fast.
- **Threads pegged at Max Pri Tasks / Max Sec Tasks?** The cap is what holds the generator back. If the CPU still has free cores, raise the cap. If the CPU is already busy, more threads won't help: reduce detail, shrink view range, or optimize your WorldGenDef.
- **`[RT-CAP DENIED]` warnings in the Output Log?** The ray-tracing segment cap is reached and new chunks skip RT geometry to prevent crashes. Raise **Max Ray Tracing Segments** if the GPU has room, or take the coarsest layer out of ray tracing by switching its **Shadows** off.
- **Cache entries on the `RAM` line swelling?** Your view range is pulling in a lot of data. Reduce **Max Cache Mem Use**, or the view range itself.
- **The generator is fine and the frame is still slow?** Then the time goes into rendering. The [WorldGen Render Settings](#worldgen-render-settings) window holds the engine settings with measured savings for a streaming world, try its **Recommended** tier.

<p><img width="896" alt="The overlay of Show Debug Data while a world generates, with the lines of the quick diagnosis marked: Threads, ChunkTasksOpen and the RAM line" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Performance-Tuning/hud-quick-diagnosis.png" /></p>

For the full debug stats breakdown, open the **Debug Stats** tool (see [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#debug-stats)) and read the detailed counters. The [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) page explains every field.

<p>
<img align="top" width="420" alt="The Chunk World Threads category in the Details panel of a ChunkWorld actor, at its defaults" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Performance-Tuning/details-threads.png" />
<img align="top" width="420" alt="The Performance category in the Details panel of a ChunkWorld actor, at its defaults" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Performance-Tuning/details-performance.png" />
</p>

<p><img width="420" alt="The Debug Stats tool while a world generates, with its cache and thread counters open" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Performance-Tuning/debug-stats-tool.png" /></p>

---

## Fully Multithreaded

The generator runs almost everything off the game thread. Chunk generation, mesh building, biome evaluation, cache reads and writes, and disk pre-generation all live on dedicated worker threads, so the game thread stays free for gameplay code, animation, and the rest of the engine's per-frame work.

### Three thread pools

The workers are split into three pools, each with its own size:

- **Primary pool**: handles chunks within a configurable range of any walker. These are the chunks the player is about to see, so they get the highest priority.
- **Secondary pool**: handles chunks beyond the primary zone. The outer view frontier. These matter less for immediate playability but still need to keep up so the far view fills in.
- **File pre-generation pool**: cache warming. These threads run ahead of the player and pre-write chunk files to disk so subsequent visits load from disk instead of from noise.

Each pool's size is independent. On strong hardware you can grow all three, on tighter targets you can shrink the secondary and file pools first while keeping primary responsive. Under the hood a generator runs one set of worker threads, as many as the three values add up to (12 with the defaults of a ChunkWorld), and each value caps how many of them work on that kind of task at the same time.

<p><img width="896" alt="A walker from above with the primary circle and the secondary area around it, beside the three pools: primary, secondary and file pre-generation with their thread settings" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Fully-Multithreaded/three-pools.png" /></p>

### Realistic limits

There is no hard cap on the thread count, but more threads stop helping a single generator instance sooner than you might expect: at some point the synchronisation overhead and cache contention eat what extra threads would gain. If you have multiple generators in the same level, each one has its own pool sizes and they share the system thread budget naturally.

A rule of thumb is to leave at least one or two cores for the engine itself (game thread, render thread, audio, task graph) and split the rest between primary and secondary depending on whether your game stresses the close range (fast movement, small chunks) or the far range (wide view, distant LODs).

### Configuration

The thread-pool sizes and the related tuning knobs follow under [Tuning by Use Case](#tuning-by-use-case), with recipes for racing games, large worlds, and mobile targets. The live thread count appears in the on-screen debug HUD and on [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats), so you can see whether you are currently maxing out a pool.

## Tuning by Use Case

### Fast Movement (Vehicles, Racing, Sprinting Players)

Your challenge: chunks must pop in instantly because the player covers vast distances in a single frame.

**Problem symptoms:**
- ChunkTasksOpen spikes to 500+ when accelerating
- Player sees gray chunks (missing meshes) for a second or two
- Primary threads maxed out

**Tuning strategy:**

1. **Increase primary worker threads.** More hands on high-priority chunks near the player.
   - Raise **Max Pri Tasks**: 2 to 3 on a 6-core CPU, 4 to 6 on a 16-core. The workers for secondary and file tasks come on top of that, so leave room for them and for the engine.
   - Default is 2, this is safe but slow on modern hardware.

2. **Warm the cache early.** File-task threads can pre-generate tiles ahead of the player.
   - **Max File Tasks** sets how many workers do this at once. The default is 8, and `0` switches pre-generation off. Each worker pre-generates batches (cache files) before the player arrives.
   - Only works if **Use Cache** is enabled and you have a persistent **Cache Target** folder.
   - Test once: the first run will cache-miss and be slow, subsequent runs use cached tiles and are fast.

3. **Widen the primary zone.** Chunks within **Primary Range** of a walker get top priority. The value multiplies the view distance of the finest LOD layer.
   - Default is 2.0, twice the reach of the finest layer, reasonable for walking speed.
   - For vehicles, 3.0-4.0 gives the generator more prep time before the player arrives.
   - **Caveat:** larger primary zones = more chunks in the high-priority queue, which can backfire if threads aren't scaled up.

<p><img width="896" alt="The primary circle around a walker for Primary Range 2 and for 3.5, drawn over the view ranges of three LOD layers" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Performance-Tuning/primary-range.png" /></p>

4. **Ease off secondary tasks when primary is overloaded.**
   - Lower **Max Sec Tasks** (1 in the example below), so fewer workers pick up background LODs.
   - This prevents background LODs from starving the primary zone.

**Example config for a vehicle racing game:**
- **Max Pri Tasks:** 6
- **Max Sec Tasks:** 1
- **Primary Range:** 3.5
- **Use Cache:** true
- **Max Cache Mem Use:** 2048 (if RAM permits)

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

2. **Increase the chunk size.**
   - In your WorldGenDef, raise [Chunk Block Size](LOD-and-View-Range#chunk-block-size) (the number of blocks per chunk on each axis, 32 by default). It applies to every layer, and changing it invalidates the cache and existing saves, so settle it early.
   - Larger chunks = fewer draw calls and smaller chunk arrays, but they take longer to generate.
   - Sweet spot is usually 32-64 blocks per side depending on complexity.

3. **Use secondary threads aggressively for background LODs.**
   - Set **Max Sec Tasks** to 3-4 to quietly generate distant chunks in the background.
   - Primary threads stay focused on the player's immediate zone.

4. **Let file-task pregeneration smooth disk I/O.**
   - **Max File Tasks** (default 8) quietly pre-generates batch files that the player will eventually need. It only runs with **Use Cache** on.
   - Spreads the generation cost over time instead of a burst when the player arrives.

5. **Tune the dynamic view-range adaptation loop.**
   - **Target Frame Time Min / Max:** set these to your target frame budget (e.g., Min=0.01s for 100 FPS, Max=0.016s for 60 FPS).
   - When frame time stays below Min, view range expands (generator can handle more distance).
   - When frame time exceeds Max, view range shrinks (prioritize smoothness).
   - Keep a clear gap between Min and Max to avoid oscillation, the defaults are a factor of 2 apart.

6. **View-range expansion is saturation-gated.**
   - The range only grows when the previous streaming pass fully finished everything in range, so a deep task queue holds expansion back on its own.
   - **ViewRangeTaskBrake** has no effect, kept for API compatibility.

<p><img width="896" alt="The frame time axis with its three thresholds: below Target Frame Time Min the view range factor grows, between Min and Max it holds, above Max it shrinks, and frames at or above Unplayable Frame Time are left out. The factor moves between 0.5 and 1.5" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Performance-Tuning/view-range-loop.png" /></p>

<p><img width="896" alt="The same view at a view range factor of 0.5, 1.0 and 1.5: a higher factor brings more distant hills in and carries the fine layers further out" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Performance-Tuning/view-range-factor.jpg" /></p>

**Example config for a 50 km² open-world game:**
- **Max Pri Tasks:** 2-3
- **Max Sec Tasks:** 4
- **Target Frame Time Min:** 0.008 (125 FPS)
- **Target Frame Time Max:** 0.012 (83 FPS)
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
   - Reduce **Max Instances Per ISM** from 1024 to 512. Fewer instances per component = more components, but each generation round is lighter.
   - This trades draw calls for stability on frame time.

3. **Cap ISM pool growth.**
   - **ISM Pool Growth Per Miss:** set to 1 (default, safe). Each collision pool miss grows by 1, learning slowly to peak demand.
   - On a frame-time budget, slow is better than aggressive overshooting.

4. **Reduce frame deferral budgets.**
   - **Max Deferred ISM Updates Per Frame:** 32 (default). Lower it to 8 to spread instance updates across more frames.
   - **Max Deferred Chunk Destructions Per Frame:** 64 (default 256). Spread chunk teardown over multiple frames.
   - **Max Deferred Collision Setups Per Frame:** 4 (default 16). Spread Chaos AddGeometry over multiple ticks.
   - Lower values = less per-frame spike, but longer warm-up times.

5. **Disable features you don't need.**
   - **Ray tracing:** leave it off in the project. RT is expensive on mobile, skip it. **Max Ray Tracing Segments** is not the switch for that, `0` only takes the cap away.
   - **Use Cache:** false on very constrained devices (saves cache I/O overhead, but trades disk speed for regen CPU).
   - **Activate Chunk Update Events:** false if you don't use them. Saves a small per-chunk dispatch cost.

6. **Set scratch allocator conservatively.**
   - **Virtual Thread Stack:** 32 MiB (default). Each worker thread reserves this much RAM up front. Lower on very tight RAM budgets (16-24 MiB).
   - If the value is too small for your chunk settings, the generator refuses to start and names the size it needs.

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
- Ray tracing off in the project's render settings
- **Virtual Thread Stack:** 16 MiB
- **Use Cache:** false (unless you have persistent storage)
- **Target Frame Time Min/Max:** 0.016 / 0.033 (the view range holds between 60 and 30 FPS)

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
   - **Max Instances Per ISM:** lower from 1024 to 512. More ISM components, but each is lighter to update.
   - More components = more draw calls, but component updates (Add/Remove) per frame are faster.

3. **Budget collision setup carefully.**
   - **Max Deferred Collision Setups Per Frame:** 16-32. Spread Chaos body creation over many frames.
   - **ISM Pool Growth Per Miss:** 1 (conservative). Grow collision pools gradually, don't overshoot.

4. **Merge render proxies for parent chunks.**
   - **Max Merged Proxy GPU Inits Per Frame:** 8-16. Parent chunks can merge their children's geometry into one big proxy to reduce draw calls.
   - Falls back gracefully: children render individually while the merge is building.

5. **Monitor ray-tracing per-segment budget.**
   - Each material section of a counted chunk is one RT segment. With multi-material chunks, segments add up fast. What the budget counts and what it leaves out is under [Raytracing, Segment budget](Multi-Material-and-Seamless-Material-Blending#segment-budget).
   - **Max Ray Tracing Segments:** set to a safe value (16000-32000 depending on VRAM).
   - If you hit the cap, new sections skip RT geometry and the Output Log says `[RT-CAP DENIED]`. Raise the cap if the GPU has room, or take the coarsest layer out of ray tracing by switching its **Shadows** off.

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
   - **Virtual Thread Stack:** raise from 32 to 64-128 MiB if the generator refuses to start with a message that names the size it needs, or if you see hard crashes during complex generation.
   - Larger = more elbow room for deep recursion, temporary buffers, and noisy custom WorldGenDef code.
   - Trade-off: higher up-front RAM reservation (e.g., 128 MiB × 8 threads = 1 GiB reserved at startup).

2. **Increase arena sizes for cache / save buffers.**
   - **Cache Arena Size:** 256-512 MiB (from default 128). Reduces allocation churn during bursty cache I/O.
   - **Save Arena Size:** ChunkWorld and ChunkWorldShell start at 64 MiB. On ChunkWorldCore and ChunkWorldBase the default is 1 MiB, raise it to 16-64 MiB there. Larger arena for terraformed data serialization.
   - **Custom Data Arena Size:** ChunkWorld and ChunkWorldShell start at 32 MiB. On ChunkWorldBase the default is 1 MiB, raise it to 4-16 MiB there if using custom per-block data.

3. **Defer heavy frame operations carefully.**
   - **Max Deferred Chunk Destructions Per Frame:** cap at 256-512. Destroying many chunks at once can fragment memory.
   - **Max Deferred Collision Setups Per Frame:** 32. Spread AddGeometry calls so the Chaos allocator doesn't spike.

4. **Validate with stress tests.**
   - Run the generator for 2+ hours in a stress scenario (fast movement, lots of terraforming, frequent saves).
   - Watch Task Manager / Instruments for memory creep and thread deadlocks.
   - If memory grows monotonically, you may have a cache eviction issue, check **Max Cache Mem Use**.

5. **Keep chunk events off unless you use them.**
   - **Activate Chunk Update Events** makes the generator call your Blueprint chunk events (create, update, delete, visibility change).
   - **Activate Chunk Edit Functions** additionally lets the edit events replace a chunk's mesh instance list. It only works together with the update events.
   - Every one of these calls takes a lock and runs your Blueprint for each chunk, so leave both off when nothing uses them.

**Hardened config for long-running servers / stress tests:**
- **Virtual Thread Stack:** 96-128 MiB
- **Cache Arena Size:** 256 MiB
- **Save Arena Size:** 64 MiB (the ChunkWorld default, at least 32 MiB on ChunkWorldCore and ChunkWorldBase)
- **Custom Data Arena Size:** 32 MiB (the ChunkWorld default, at least 8 MiB on ChunkWorldBase)
- **Max Deferred Chunk Destructions Per Frame:** 256
- **Max Deferred Collision Setups Per Frame:** 32
- **Max Deferred ISM Updates Per Frame:** 32
- **Max Instances Per ISM:** 1024 (conservative)
- **ISM Pool Growth Per Miss:** 1 (no aggressive overshooting)
- **Use Cache:** true (amortizes regeneration cost)
- **Auto Save:** true (let the system manage save timing)

---

## WorldGen Render Settings

The **WorldGen Render Settings** window is a companion of the [Config Window](WorldGen-Config-Window). It holds the render settings of the **project**, not of a world or a map, so every world and every example map in the project runs with them. There are three ways in: `Window → Porism Tools → WorldGen Render Settings`, the **Render Settings** button in the Config Window's toolbar, and **Open Render Settings** in the Details panel of every Chunk World actor.

The rows are the engine settings whose effect on a streaming world of this plugin was measured: virtual shadow maps, Nanite, Lumen and texture streaming. The window shows the value the engine runs with right now next to each row and writes your choice into the project's `Config/DefaultEngine.ini`, one line per setting with the rest of the file untouched. The running editor follows where the engine allows it.

### The Porism setup

At the top of the window, above its two lists (**Performance** and **Look**), stands the **Porism setup**: the state the plugin's example maps are developed and measured with. The line names every row that differs from it, and **Set everything to Porism** puts the project on it. It lists the changes and asks first, and several settings need an editor restart, which compiles shaders. A new blank project plus this one click gives the same rendering setup as the plugin's own project.

<p><img width="896" alt="The WorldGen Render Settings window: the Porism setup line on top, then the Performance list with a button per tier in every row and the current value beside it" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/render-settings-performance.png" /></p>

### Performance list

Every row of the **Performance** list comes in four tiers:

- **Unreal** writes no line, so the engine's own value for your engine version, platform and quality level applies.
- **Quality**, **Recommended** and **Performance** write that tier's value. **Recommended** holds the measured savings that change the picture little.

Each tier button shows the number it sets, a number in brackets is the engine's own value, and **Current** is the value the engine runs with right now. Hovering a tier shows what it changes in the picture and in the frame, and the exact line it writes. A click on a tier writes at once, which is what the rows are for: try a single setting and watch the frame. **Set every row to** writes one tier into every row, and it lists the changes and asks first. The headline of the panel names the tier the project is on and every row that differs from it, and a row marked **restart needed** is one the engine only reads at start-up.

| Row | What it controls |
|---|---|
| **Contrast Adaptive Shading** | Variable rate shading driven by the picture's contrast. Off in every tier but Unreal. |
| **DBuffer Decals** | The extra decal buffers every material reads. Off in the Performance tier only, and every DBuffer decal stops drawing with it. Needs a restart. |
| **Texture Streaming Pool** | The memory budget for streamed textures in MB. A dense meadow can want far more than the engine's default before textures turn into coarse blots. |
| **Nanite Triangle Size** | How many pixels a Nanite triangle edge may cover before a finer level is picked. Larger is faster, with coarser silhouettes up close. |
| **Sun Shadow Resolution Bias** | Resolution of the sun's virtual shadow map. Each step of +1 halves it. |
| **Shadow Sway Reach** | How far from the camera the shadows of swaying plants sway with them. Beyond that the plant still moves and its shadow stands still. |
| **Coarse Shadow Detail** | Which instances are drawn into the coarse shadow pages. Higher values stop streaming chunks from redrawing those pages all the time. |
| **Sun Shadow Ray Length** | How far the rays that soften the sun's shadows travel. The tiers shorten them so no light leaks into the inner corners of blocky shapes. |
| **Shadow Refresh After Streaming** | Redraws a shadow page once Nanite has streamed in the detail of what casts the shadow. |
| **Nanite Raster Capacity** | Size of the list Nanite rasterises from. Too small and the shadows of wind-moved plants flicker on and off. |
| **Render Resolution** | Whether a frame is rendered natively or at the engine's display-based share and upscaled by TSR. |
| **TSR History Resolution** | Resolution of the anti-aliasing history in percent of the screen. |
| **Lumen Screen Probe Spacing** and **Lumen Radiance Cache Resolution** | Lumen's probe density. Coarser in the Performance tier only, with darker indirect light. |
| **Parallel GPUScene Upload** | Spreads the upload of changed instances over the worker threads. The picture is unchanged. |

### Look list

The **Look** list is the project's picture. Every row has two buttons: **Unreal** writes no line, **Porism** writes the value the plugin's example maps are made with. The rows cover Static Lighting, Lumen Global Illumination, Lumen Reflections, Virtual Shadow Maps, Shadow Normal Bias, Hardware Ray Tracing, Ray Tracing Proxies, Substrate Materials, Auto Exposure, Extended Luminance Range, Exposure Compensation and Local Exposure. **Set every row to** never changes them, **Set every Look row to** puts only this list on Porism. Several of these rows take effect after a restart.

<p><img width="896" alt="The Look list of the WorldGen Render Settings window: every row with the two buttons Unreal and Porism and the current value" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/render-settings-look.png" /></p>

Project settings belong to the project and not to the plugin. In your own project the example maps render with your project's values until you choose **Porism** here.

### From the console

The console command `porism.RenderSettings` lists every row with its tier and value. With an argument it writes at once and without a confirmation: `porism.RenderSettings Recommended` writes a tier into every Performance row, `porism.RenderSettings Porism` writes the Porism setup into both lists, and `porism.RenderSettings Performance r.DBuffer` writes a single row.

What you will not find in this window are the shadow, Lumen and wind settings of instanced and deco meshes. Those belong to a world and travel with it, so they are [LOD layer settings](LOD-and-View-Range#instanced-mesh-collision-and-shadows).

## Quick Reference: All Tuning Properties

**Category** is the heading a property sits under in the Details panel of the Chunk World actor. Mind the two similar names: **Chunk World Per** holds the dynamic view range, **Performance** holds the frame budgets and the instancing settings.

| Property | Category | Default | Effect |
|----------|----------|---------|--------|
| **Max Pri Tasks** | Chunk World Threads | 2 | Workers handling primary (near-player) chunks. Increase for fast movement, decrease for weak CPU. |
| **Max Sec Tasks** | Chunk World Threads | 2 | Workers handling background LODs. Increase for large worlds, can be 1 on mobile. |
| **Max File Tasks** | Chunk World Threads | 8 | Workers pre-generating cache files ahead of the player. 0 to disable. Needs Use Cache. |
| **Max Chunks Per Step** | Chunk World Per | 500 | Max chunks enqueued per planning pass. Higher values improve CPU utilization in the planning pass but can briefly produce a "donut of terrain" where outer chunks load before inner ones during fast movement. Lower it to enforce stricter inside-out ordering at the cost of some idle CPU headroom. |
| **Primary Range** | Chunk World Threads | 2.0 | How far around walkers chunks count as "primary", as a multiple of the view distance of the finest LOD layer (the diagonal of its Sector Count box). At 1.0 the zone reaches as far as that layer, the default doubles it. Everything outside is secondary. 3 to 4 for fast vehicles or teleports, smaller on mobile. |
| **Target Frame Time Min** | Chunk World Per | 0.0166667 | Lower frame-time threshold (seconds), 60 FPS by default. Below this, view range expands. Set it to the frame time of the frame rate you want to hold. |
| **Target Frame Time Max** | Chunk World Per | 0.0333333 | Upper frame-time threshold (seconds), 30 FPS by default. Above this, view range shrinks. Keep a clear gap to Min to avoid oscillation. |
| **Unplayable Frame Time** | Chunk World Per | 0.1 | Frames at or above this (seconds) are ignored by the shrinking side of the loop: a hitch, or the editor idling in the background. |
| **Frame View Range Factor Min** | Chunk World Per | 0.5 | Minimum view-range multiplier. Won't collapse below this even under heavy load. |
| **Frame View Range Factor Max** | Chunk World Per | 1.5 | Maximum view-range multiplier. Won't expand above this even at good FPS. |
| **ViewRangeTaskBrake** | Chunk World Per | 200 | Has no effect and is not shown in the Details panel, only Blueprint can still reach it. View-range growth is gated on pass saturation: the range only expands when the previous pass finished everything in range. |
| **Chunk Out Of Range** | Chunk World Per | 20 | How long a chunk must stay out of every walker's range before unloading, in units of 100 ms of wall-clock time, so 20 keeps it about 2 seconds in memory after the player leaves and 100 about 10. Independent of the frame rate. Raising it smooths oscillation at chunk borders, lowering tightens memory at the cost of regeneration on re-entry. |
| **Max Instances Per ISM** | Performance | 1024 | Max instances per instancing bucket: shard size on the plugin's own backend, per-component split on the legacy UE path. Smaller buckets mean less re-processing when new instances arrive, larger ones mean fewer buckets. 0 removes the limit. |
| **Instancing Trim Min Slack** / **Instancing Trim Min Slack Percent** | Performance | 256 / 75 | When a full instancing shard is compacted and trimmed: once it carries at least this many unused slots and at least this share of its capacity is unused. |
| **Instancing Trim Slots Per Frame** | Performance | 0 | Cap on the slots shard trims re-add per frame. 0 = unlimited. |
| **Instancing Spare Shards** | Performance | 64 | Fresh shards kept in stock, so a full shard is replaced instead of grown. Growing redraws the cached shadows of all its instances. |
| **Instancing Group Radius** | Performance | 8 | How far apart, in chunks, the instances of one mesh may lie and still share a group. Clumps far apart fill shards of their own. |
| **Chunk Group Size** | World Gen Def | 1, 1, 1 | Size of one render group in merge units (with a 2x2x2 merge, a (2,2,2) group spans 4x4x4 chunks). Smaller groups cull more precisely and keep re-cache tasks small, larger groups mean fewer scene primitives. See [Chunk Group Size](World-Generator#chunk-group-size). |
| **Static Cache Settle Ticks** | Performance | 30 | Ticks a group must stay unchanged before its draw commands are re-cached. While it churns it draws through the dynamic path. |
| **Static Cache Rebuilds Per Tick** | Performance | 1 | Cap on group re-caches per tick, each is a full proxy recreate, stacking several into one tick causes a hitch. |
| **Max Deferred ISM Updates Per Frame** | Performance | 32 | Spread ISM Add/Remove work over multiple frames. Balance between responsiveness and spike prevention. |
| **Max Deferred Chunk Destructions Per Frame** | Performance | 256 | Chunk teardown per frame. Lower = shorter spike, higher = faster cleanup. 64-256 is typical. |
| **Max Deferred Collision Setups Per Frame** | Performance | 16 | Chunk collision setups per frame. Lower for stable frame time (8-16), higher for faster load (32-256). |
| **Max Deferred Collision Bodies Per Frame** | Performance | 0 | Per-frame cap on the collision bodies set up, next to the chunk cap above. 0 = off. |
| **Max Collision Shapes Per Body** | Performance | 512 | Upper bound on box shapes per physics body, a larger profile is split evenly. Box collision only. |
| **Max Merged Proxy GPU Inits Per Frame** | Performance | 8 | Parent chunk render-proxy merges per frame. Higher for faster pop-in consolidation (8-32), lower to spread cost. |
| **Game Thread Work Budget Ms** | Performance | 4 | Milliseconds per frame the game thread may spend on chunk work that can wait: collision setups, LOD collision switches, destructions. 0 = the count budgets alone. |
| **Render Thread Work Budget Ms** | Performance | 2 | Milliseconds per frame the render thread may spend building merged proxies. 0 = the count budget alone. |
| **ISM Pool Growth Per Miss** | Performance | 1 | Collision pool learning rate. 1 = gentle (safe), higher = faster convergence at risk of overshoot, 0 = no learning. |
| **Max Ray Tracing Segments** | Chunk World Features | 32000 | Limit RT geometry to prevent SBT overflow crashes. 0 switches the limit off, 16000-32000 typical. |
| **Virtual Thread Stack** | Chunk World Threads | 32 | Scratch memory each worker thread reserves up front (MiB). Too small for your chunk settings and the generator refuses to start and names the size it needs. 32-128 typical. |
| **Use Cache** | Chunk World Cache | true | Enable disk cache of generated chunks. Dramatically faster re-entry, disable only for debugging. |
| **Max Cache Mem Use** | Chunk World Cache | 1024 | Max cache data in RAM (MiB). When exceeded, LRU evicts oldest. Higher = fewer evictions, more RAM. |
| **Max Save Mem Use** | Chunk World Cache | 1024 | Max save data in RAM (MiB), cached polygons included. When exceeded, the oldest unreferenced save files are written out and unloaded. Needs Auto Save. |
| **Cache Arena Size** | Chunk World Memory | 128 | Allocator arena for cache I/O buffers (MiB). Larger = fewer allocs, higher memory. 128-512 typical. |
| **Max File Seed Requests Per Call** | Chunk World Threads | 1 | Batch keys per file-task seeding call. 0 = all proactive pregeneration off (reactive only), 1 = safe gradual pre-gen, higher = faster filling at starvation risk. |
| **Save Arena Size** | Chunk World Memory | 64 | Allocator arena for terraformed data (MiB). 1 on ChunkWorldCore and ChunkWorldBase, raise it there for heavy terraforming (4-64 MiB). |
| **Custom Data Arena Size** | Chunk World Memory | 32 | Allocator arena for custom per-block data (MiB). 1 on ChunkWorldBase, raise it there if using custom data (4-16 MiB). |
| **Component Count** | World Gen Def | 2 | Number of base chunk components, at least 2. Rarely changed. See [Component Count](World-Generator#component-count). |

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
