# Multi-Actor Streaming

The world generator does not stream chunks around a single fixed point. Instead, you register **walkers**: any actor that should cause chunks to stream in around its position. Players, vehicles, AI bosses, security cameras, even a stationary structure that needs the surrounding terrain kept in memory: each one drives the streaming window from its own position. The generator loads chunks within the union of every walker's range, and unloads chunks that drift out of range of all of them.

The mechanism behind this is the [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) interface. Implement it on an actor, register the actor with the generator, and the generator starts treating it as a streaming source.

## Registering walkers

Three Blueprint-callable functions on the ChunkWorld actor manage the walker list:

- **Add Chunk World Walker**: register a single walker. The next refresh cycle starts loading chunks around its reported position.
- **Remove Chunk World Walker**: unregister it. Chunks that were only kept loaded for this walker begin unloading on the next cycle.
- **Set Chunk World Walkers**: replace the entire list atomically. Useful when you switch between gameplay modes (singleplayer to multiplayer, replay mode to live) and need a clean swap without an intermediate empty state.

Walkers are objects, not actors specifically, so you can register player controllers, components, or any other UObject that implements the interface.

## Per-walker view range

Each walker can scale the world's configured view range independently through the *Get View Distance Multiplier* function on the interface. The function returns one multiplier per LOD layer, so you can stretch the close-range layer for a fast vehicle while keeping the distant layers conservative, or do the opposite for a slow-moving boss that only needs a tight bubble.

Common uses for the multiplier:

- A graphics settings slider in the player's options menu (Low, Medium, High, Ultra) maps to a per-walker multiplier.
- An adaptive quality system feeds the smoothed frame time into a multiplier so the view shrinks under load and grows when the GPU has headroom.
- Vehicles override the multiplier upward because they cover ground faster than the default streaming would handle.

The multiplier is read every refresh cycle, so changes take effect at the next streaming step.

## What the generator asks each walker

Each refresh cycle, the generator asks every registered walker for three things:

- **Get Tracing Location**: the walker's current position in world units. The generator picks the chunk grid position from this.
- **Get Tracing Vector**: the walker's view direction. Chunks in the looking direction get priority, so terrain ahead of the player is loaded before terrain behind.
- **Get View Distance Multiplier**: the per-LOD multiplier described above.

The generator also sends position information back to the walker through *Walker Position Info*. The walker receives a struct describing the chunk it currently sits in (chunk grid position, detail level, block index inside the chunk). Caching that lets you check "did I just cross into a new chunk?" or "is this walker on a fully loaded layer right now?" without doing the math yourself.

## Multiplayer behaviour

In multiplayer, server-side walkers are authoritative for save and cache decisions: a chunk that was loaded around an AI boss on the server gets persisted normally even if no human player has visited it. Client-side walkers (the player's own pawn on each client) only adjust the local streaming window for that client, they do not affect what gets saved on the server.

The recommended pattern is to register the player's pawn on both server and client, and to register AI characters or moving structures only on the server. The [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) page walks through the standard player setup, including the multiplayer gating.

For the wider networking picture (replicated terraform events, shared world definition, custom transports), see [Networking and Multiplayer](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer).

![TODO: Diagram showing two walkers (player and vehicle) with overlapping streaming circles, the union forming the loaded chunk set.]()

## Where to go next

- **Implement the interface**: [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) for the four functions you need to provide.
- **Configure how far each LOD layer streams**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **Tune adaptive view range under load**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).
- **The generator-side functions that own the walker list**: [World Generator, Walker Management](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#walker-management).
- **Multiplayer setup**: [Networking and Multiplayer](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer).
