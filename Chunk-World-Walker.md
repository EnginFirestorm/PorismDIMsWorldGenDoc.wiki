`ChunkWorldWalker` is a Blueprint interface you add to any actor that should **drive chunk streaming**, players, vehicles, AI bosses, oversized fixed structures, anything the world needs to be simulated around. When a walker is registered with the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#walker-management), the generator loads and maintains chunks near it at regular intervals and unloads chunks that drift out of range.

![Interface](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Chunk-World-Walker/interface.png)

## When to use the interface

Typical walkers are:

- **Player characters / player-controllers**, obviously need the world around them.
- **Vehicles** (cars, boats, spaceships), especially at high speed, where the chunks ahead have to be loaded before the vehicle gets there.
- **Large static installations** (bosses, floating islands, buildings) that must stay loaded while the player is elsewhere.
- **Cameras** and spectator actors in multiplayer.

You register walkers at runtime via [Add Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#walker-management) on the generator, and remove them with `Remove Chunk World Walker`. Or replace the whole list with `Set Chunk World Walkers`.

> **Multiplayer note**: Only server-side walkers affect save/cache generation. Client-side walkers adjust local streaming around the client. The [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) page shows the standard pattern for registering a player on both server and client.

---

# Interface Functions

Implement these on your actor's Blueprint (or C++ class) and wire them up as the generator needs.

## Walker Position Info

**Walker Position Info** is a **receiver, not a getter.** This is an event the generator calls on your walker each time it re-evaluates that walker's streaming window. Your implementation stores the struct (or reacts to it), you never return anything from here.

The struct carries the walker's current position in voxel terms: the chunk reference, *Detail Level*, *Block Chunk Index*, *Block Chunk Pos*, *Chunk Grid Pos*, and *Block World Pos*. It is the walker-specific subset of [Chunk World Hit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#chunk-world-hit), same position/layer fields, but without material / mesh references (which only make sense for a concrete hit) and without the *ChunkWasReadyToUse* / *CheckSuccess* hit-only flags.

Typical uses on the receiving side: cache the last received Detail Level (the walker stands on fully loaded ground when it equals [Get Chunk Layer Count](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#queries) minus 1), keep a HUD-readable Block World Pos, or drive gameplay logic that depends on chunk boundaries (e.g. "did I just cross into a new chunk?").

![BreakWalkerInfo](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Chunk-World-Walker/break-walker-info.png)

## Get View Distance Multiplier

Returns an array of per-LOD multipliers for the walker's effective view distance. The array must have one entry per detail level (see [Get Chunk Layer Count](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#queries)), with any other length the generator uses 1.0 for every layer.

Use cases:

- A game settings slider (Low / Medium / High / Ultra render distance).
- Different multipliers per LOD (e.g., aggressively trim the finest LOD but keep distant LODs wide).

The multiplier is multiplied with the generator's own [frame-time controller](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-per-performance). Leave reacting to the frame rate to that controller: a frame-time loop of your own on the multiplier would fight it.

Don't subtract too aggressively. View range maps to a volume: a 50 % range reduction cuts load by roughly 87.5 %, or by 75 % in a world that is only one chunk thick on one axis. And don't change it too fast, unloading and reloading chunks is its own cost.

![GetViewDistanceMultiplier](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Chunk-World-Walker/get-view-distance-multiplier.png)

## Get Tracing Vector

The walker's view direction in world space. The generator still asks for it, but it no longer has any effect: the order in which chunks load is decided by distance alone. A walker does not have to implement it.

![GetTracingVector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Chunk-World-Walker/get-tracing-vector.png)

## Get Tracing Location

The walker's position in world units. The generator uses this to pick the chunk grid position and drive streaming. This is typically the actor's root component location, but you can offset it. For a fast aircraft, for example, return a point ahead of it (its position plus a stretch along its velocity), so the chunks it is flying towards load in time.

![GetTracingLocation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Chunk-World-Walker/get-tracing-location.png)

---

# Implementation Checklist

The minimum a walker must do:

1. Implement the `ChunkWorldWalker` interface on your actor class (Class Settings → Interfaces → Add).
2. Override `Get Tracing Location` to return the actor's current location.
3. On `BeginPlay` (or whenever the actor becomes eligible), call `Add Chunk World Walker` on the generator (**Get Actor Of Class** finds it). On `EndPlay`, call `Remove Chunk World Walker`.

Optional, but recommended:

4. Override `Get View Distance Multiplier` with an array of per-LOD multipliers, even if all 1.0, so settings sliders can affect this walker.
5. Use `Walker Position Info` to detect whether the walker stands on fully loaded ground before acting (e.g., don't let AI move across an unloaded section): the received Detail Level then equals the layer count minus 1.

See [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) for a complete worked example with a player character.

---

## Where to go next

- **Add / Remove / Set walkers from Blueprint**: [World Generator, Walker Management](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#walker-management).
- **Step-by-step player setup**: [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use), wiring the walker interface into a custom character.
- **Similar struct layout for raycast hits**: [Terraforming, Chunk World Hit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#chunk-world-hit).
