# Multi-Actor Streaming

The world generator does not stream chunks around a single fixed point. Instead, you register **walkers**: any actor that should cause chunks to stream in around its position. Players, vehicles, AI bosses, security cameras, even a stationary structure that needs the surrounding terrain kept in memory: each one drives the streaming window from its own position. The generator loads chunks within the union of every walker's range, and unloads chunks that drift out of range of all of them.

<p><img width="896" alt="Top view of a chunk grid with three walkers, a player, a vehicle and an AI boss: every chunk in range of at least one of them is loaded" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Actor-Streaming/walker-union.png" /></p>

The mechanism behind this is the [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) interface. Implement it on an actor, register the actor with the generator, and the generator starts treating it as a streaming source.

<p><img width="896" alt="One generator with two walkers that stand 1100 metres apart, seen from high above: the terrain is loaded around each of them and nothing in between" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Actor-Streaming/two-walkers.jpg" /></p>

## Registering walkers

Four Blueprint-callable functions on the [ChunkWorld actor](World-Generator) manage the walker list:

- **Add Chunk World Walker**: register a single walker. The next refresh cycle starts loading chunks around its reported position.
- **Remove Chunk World Walker**: unregister a walker. Chunks that were only kept loaded for this walker begin unloading on the next cycle.
- **Set Chunk World Walkers**: replace the entire list atomically. Useful when you switch between gameplay modes (singleplayer to multiplayer, replay mode to live) and need a clean swap without an intermediate empty state.
- **Change Chunk Report Lock**: acquire (`true`) or release (`false`) the lock that every [chunk event](World-Generator#onchunk-events) takes while it fires. While you hold it no chunk event runs, so several queries in a row see one consistent state, for example when reading chunk states to produce a minimap that must not tear. Release it right away and from the same place you took it, because the threads that want to fire a chunk event wait for as long as you hold it.

<p><img width="608" alt="The four Blueprint nodes that manage the walker list: Add Chunk World Walker, Remove Chunk World Walker, Set Chunk World Walkers and Change Chunk Report Lock" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Actor-Streaming/walker-nodes.png" /></p>

Walkers are objects, not actors specifically, so you can register player controllers, components, or any other UObject that implements the interface.

<p><img width="896" alt="A character that registers itself as a walker: Event BeginPlay, Get Actor Of Class with Chunk World as the class, then Add Chunk World Walker with Self as the New World Loader" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Actor-Streaming/walker-example.png" /></p>

## Per-walker view range

Each walker can scale the world's configured view range independently through the *Get View Distance Multiplier* function on the interface. The function returns one multiplier per LOD layer, so you can stretch the close-range layer for a fast vehicle while keeping the distant layers conservative, or do the opposite for a slow-moving boss that only needs a tight bubble.

Common uses for the multiplier:

- A graphics settings slider in the player's options menu (Low, Medium, High, Ultra) maps to a per-walker multiplier.
- Vehicles override the multiplier upward because they cover ground faster than the default streaming would handle.

The multiplier is read every refresh cycle, so changes take effect at the next streaming step. It is multiplied with the generator's own [frame-time controller](World-Generator#chunk-world-per-performance), so leave reacting to the frame rate to that controller: a second frame-time loop on the multiplier would fight it.

## What the generator asks each walker

Each refresh cycle, the generator asks every registered walker for three things:

- **Get Tracing Location**: the walker's current position in world units. The generator picks the chunk grid position from this.
- **Get Tracing Vector**: the walker's view direction. The generator still asks for it but no longer uses it, the order in which chunks load is decided by distance alone.
- **Get View Distance Multiplier**: the per-LOD multiplier described above.

The generator also sends position information back to the walker through *Walker Position Info*. The walker receives a struct describing the chunk it currently sits in (chunk grid position, detail level, block index inside the chunk). Caching that lets you check "did I just cross into a new chunk?" or "is this walker on a fully loaded layer right now?" without doing the math yourself.

## Multiplayer behavior

In multiplayer, server-side walkers are authoritative for save and cache decisions: a chunk that was loaded around an AI boss on the server gets persisted normally even if no human player has visited it. Client-side walkers (the player's own pawn on each client) only adjust the local streaming window for that client, they do not affect what gets saved on the server.

The recommended pattern is to register the player's pawn on both server and client, and to register AI characters or moving structures only on the server. The [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) page walks through the standard player setup, including the multiplayer gating.

<p><img width="896" alt="The same world on the server, with the walkers of two players and an AI boss, and on the client of player 1, where only that player's pawn is a walker" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Actor-Streaming/server-client-walkers.png" /></p>

For the wider networking picture (replicated terraform events, shared world definition, custom transports), see [Networking and Multiplayer](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Networking-and-Multiplayer).

## Where to go next

- **Implement the interface**: [Chunk World Walker](Chunk-World-Walker) for the four functions you need to provide.
- **Configure how far each LOD layer streams**: [LOD and View Range, Per-layer view range](LOD-and-View-Range#per-layer-view-range).
- **Tune adaptive view range under load**: [Performance Tuning](Performance-Tuning).
- **The actor that owns the walker registration functions**: [World Generator](World-Generator).
- **Multiplayer setup**: [Networking and Multiplayer](Networking-and-Multiplayer).
