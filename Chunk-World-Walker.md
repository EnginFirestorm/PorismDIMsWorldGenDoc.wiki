`ChunkWorldWalker` is a Blueprint interface you add to any actor that should **drive chunk streaming** — players, vehicles, AI bosses, oversized fixed structures, anything the world needs to be simulated around. When a walker is registered with the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#walker-management), the generator loads and maintains chunks near it at regular intervals and unloads chunks that drift out of range.

![Interface](https://github.com/user-attachments/assets/829b9cb5-b5ff-4d15-86f2-ac5b2b907a75)

## When to use the interface

Typical walkers are:

- **Player characters / player-controllers** — obviously need the world around them.
- **Vehicles** (cars, boats, spaceships) — especially at high speed, where "around the player" might lag behind because of how player-following works.
- **Large static installations** (bosses, floating islands, buildings) that must stay loaded while the player is elsewhere.
- **Cameras** and spectator actors in multiplayer.

You register walkers at runtime via [Add Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#walker-management) on the generator, and remove them with `Remove Chunk World Walker`. Or replace the whole list with `Set Chunk World Walkers`.

> **Multiplayer note**: Only server-side walkers affect save/cache generation. Client-side walkers adjust local streaming around the client. The [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) page shows the standard pattern for registering a player on both server and client.

---

# Interface Functions

Implement these on your actor's Blueprint (or C++ class) and wire them up as the generator needs. All four functions are declared `BlueprintNativeEvent` — C++ overrides must use the `_Implementation` suffix.

## Walker Position Info

`WalkerPositionInfo(FChunkWorldWalkerInfo chunkWorldWalkerInfo)` — **receiver, not a getter.** This is an event the generator calls on your walker each time it re-evaluates that walker's streaming window. Your implementation stores the struct (or reacts to it) — you never return anything from here.

The struct (`FChunkWorldWalkerInfo`) carries the walker's current position in voxel terms: `Chunk` (an `FChunkRef`), `DetailLevel`, `BlockChunkIndex`, `BlockChunkPos`, `ChunkGridPos`, and `BlockWorldPos`. It is the walker-specific subset of [Chunk World Hit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#chunk-world-hit) — same position/layer fields, but without material / mesh references (which only make sense for a concrete hit) and without `ChunkWasReadyToUse` / `CheckSuccess`.

Typical uses on the receiving side: cache the last received `DetailLevel` (so you can check whether the walker currently stands on a fully-loaded layer), keep a HUD-readable `BlockWorldPos`, or drive gameplay logic that depends on chunk boundaries (e.g. "did I just cross into a new chunk?").

![BreakWalkerInfo](https://github.com/user-attachments/assets/9f3eb95c-115b-4e0b-9201-6d39f9dc3cee)

## Get View Distance Multiplier

Returns an array of per-LOD multipliers for the walker's effective view distance. The array must have one entry per detail level (see [Get Chunk Layer Count](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#queries)) — any other length is ignored.

Use cases:

- A game settings slider (Low / Medium / High / Ultra render distance).
- Adaptive FPS — average frame time feeds a multiplier that shrinks the distance when the game stutters.
- Different multipliers per LOD (e.g., aggressively trim the finest LOD but keep distant LODs wide).

Don't subtract too aggressively. View range maps to a volume: a 50 % range reduction cuts load by roughly 87.5 %. And don't change it too fast — unloading and reloading chunks is its own cost.

![GetViewDistanceMultiplier](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4f12301f-57b3-4cb7-bd4b-393d19d528bb)

## Get Tracing Vector

The walker's view direction in world space. Chunks in the direction the walker is looking get priority — they'll be generated first and rebuilt more aggressively. In first-person games, use the camera's forward vector; in third-person, use the player's look-at; for AI, use the character's movement direction.

![GetTracingVector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5548b48e-30a6-451b-b504-e13982865e9f)

## Get Tracing Location

The walker's position in world units. The generator uses this to pick the chunk grid position and drive streaming. This is typically the actor's root component location, but you can offset it (e.g., return the camera location instead of the character's feet to keep chunks ahead of fast aircraft).

![GetTracingLocation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d52eac44-ebef-4bc2-abf9-8ba377ae79a2)

---

# Implementation Checklist

The minimum a walker must do:

1. Implement the `ChunkWorldWalker` interface on your actor class (Class Settings → Interfaces → Add).
2. Override `Get Tracing Location` to return the actor's current location.
3. Override `Get Tracing Vector` to return a forward direction.
4. On `BeginPlay` (or whenever the actor becomes eligible), call `Add Chunk World Walker` on the generator. On `EndPlay`, call `Remove Chunk World Walker`.

Optional, but recommended:

5. Override `Get View Distance Multiplier` with an array of per-LOD multipliers — even if all 1.0 — so settings sliders can affect this walker.
6. Use `Walker Position Info` to detect whether the walker stands in a fully loaded chunk before acting (e.g., don't let AI move across an unloaded section).

See [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) for a complete worked example with a player character.

---

# See also

- [World Generator — Walker Management](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#walker-management) — `Add / Remove / Set Chunk World Walkers` functions.
- [Terraforming — Chunk World Hit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#chunk-world-hit) — similar struct layout.
- [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) — step-by-step walker setup on a player.
