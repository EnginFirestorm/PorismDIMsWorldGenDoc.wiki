# Fully Multithreaded

The generator runs almost everything off the game thread. Chunk generation, mesh building, biome evaluation, cache reads and writes, and disk pre-generation all live on dedicated worker threads, so the game thread stays free for gameplay code, animation, and the rest of the engine's per-frame work.

## Three thread pools

The workers are split into three pools, each with its own size:

- **Primary pool**: handles chunks within a configurable range of any walker. These are the chunks the player is about to see, so they get the highest priority.
- **Secondary pool**: handles chunks beyond the primary zone. The outer view frontier. These matter less for immediate playability but still need to keep up so the far view fills in.
- **File pre-generation pool**: cache warming. These threads run ahead of the player and pre-write chunk files to disk so subsequent visits load from disk instead of from noise.

Each pool's size is independent. On strong hardware you can grow all three; on tighter targets you can shrink the secondary and file pools first while keeping primary responsive.

## Realistic limits

Up to 20 threads are supported in total. There is no hard cap, but going higher rarely helps for a single generator instance: at some point the synchronisation overhead and cache contention eat what extra threads would gain. If you have multiple generators in the same level, each one has its own pool sizes and they share the system thread budget naturally.

A rule of thumb is to leave at least one or two cores for the engine itself (game thread, render thread, audio, task graph) and split the rest between primary and secondary depending on whether your game stresses the close range (fast movement, small chunks) or the far range (wide view, distant LODs).

## Configuration

The thread-pool sizes and the related tuning knobs are documented on [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning), with use-case recipes for racing games, large worlds, and mobile targets. The live thread count appears in the on-screen debug HUD and on [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats), so you can see whether you are currently maxing out a pool.

## Where to go next

- **Set the pool sizes for your project**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).
- **Watch the pools at runtime**: [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).
- **The properties that control the pools**: [World Generator, Chunk World Threads](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads).
