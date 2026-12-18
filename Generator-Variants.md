# Generator Variants

The ChunkWorld actor exists in four levels of capability, each one adding a feature set on top of the previous. In the editor they are the classes **Chunk World Core**, **Chunk World Base**, **Chunk World Shell** and **Chunk World**. You pick the smallest one that covers what your game actually needs and skip the runtime overhead of the rest. The four levels are also useful as parent classes when you extend the generator with your own Blueprint or C++ subclass: pick the level that matches what you want to build on, and the rest of the machinery is already in place.

<p><img width="896" alt="The four generator levels as stacks: Core, then Base, Shell and ChunkWorld, each adding its features on top of the levels below" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Generator-Variants/four-levels.png" /></p>

## The four levels

### Core

Core gives you chunks, the worker thread pool, and mesh component handling, but no terrain of its own: the blocks come from you. You can place blocks and meshes via the runtime API, fragmentation works, and the basic terraforming surface is fully functional. A **Startup Structure Template** set on the actor is stamped in around the actor's origin as soon as the generator starts, on every one of the four variants. There is no save system, no streaming, and no procedural generation pipeline.

Pick this level when:

- You have a small fixed-size world that loads on demand and does not need to persist.
- You want a sandbox generator for prototypes or in-editor previews.
- You build your own persistence layer and want the lightest possible base to extend.

### Base

Base adds save and load on top of Core, plus per-block custom data, chunk-lifecycle events, and the network manager that handles replicated edits. The save layer makes terraformed worlds persist between sessions, and the events let you react when chunks come and go.

Pick this level when:

- You have a small world that needs save/load.
- You build a multiplayer game where edits replicate.
- You hook gameplay to chunk lifecycle (spawn loot when a chunk is created, mark visited areas).

### Shell

Shell adds streaming on top of Base. Walkers register with the generator, the generator loads and unloads chunks around them, and the LOD system kicks in. There is still no procedural generation: chunks are populated through terraforming or by transfer from another generator, not from a noise graph.

Pick this level when:

- You stage edits in a scratch world and merge them back into the live world later.
- You build a fragment receiver: fragments spawned by [Fragmentation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Fragmentation) can use Shell as their actor class because they get their data via transfer, not generation.
- You want streaming and walker-based view range without the procedural pipeline.

### ChunkWorld (full)

The top variant adds the procedural generation pipeline, the disk cache, and the file pre-generation thread pool. This is the variant you reach for when you want a world built from a noise graph.

Pick this level when:

- Your world is generated from noise (anything from a flat sandbox to a full open world).
- You want the cache to warm ahead of the player so re-entry is fast.

For most games, this is the variant you actually place in the level.

## Knowing which variant exposes a property

Properties documented across the wiki are tagged with the level they belong to. A property tagged *(Shell and above)* is available on Shell and on the full ChunkWorld variant, but not on Core or Base. The tags exist so you can read the wiki front to back and immediately see whether a knob is reachable on the variant you picked.

If you build your own subclass, pick the parent class that already includes everything you need. Going one level higher than necessary is fine, you just carry features you do not use, going one level lower means you have to add the missing systems yourself.

## Where to go next

- **The full property list per variant**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).
- **Streaming and walkers (Shell and above)**: [Multi-Actor Streaming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Actor-Streaming).
- **Save (Base and above) and disk cache (full ChunkWorld only)**: [Save and Cache System](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System).
- **Networking (Base and above)**: [Networking and Multiplayer](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer).
- **Procedural pipeline (full ChunkWorld only)**: [WorldGen Config Window](WorldGen-Config-Window) for the visual editor and [Biome Configurations](Biome-Configurations) for biome authoring.
