# Fragmentation

When a terraform edit cuts through your world, mining out the ground under a rock or breaking the bridge between two pillars, the plugin can detect that a piece is no longer connected to the rest and spawn it as its own ChunkWorld actor. Floating islands, falling rocks, breakable structures, and asteroid mining all use the same machinery.

Fragmentation is a runtime check that you trigger explicitly after an edit. It is not automatic, because most edits do not need to fragment, and running the connectivity scan on every block change would cost more than it gives you. You decide when and where to look.

## When to use it

Typical moments where you call the fragmentation check:

- After mining a load-bearing block (does the structure above me still hold up?)
- After cutting a connection between two parts of a base
- After a destructive action like an explosion or a tool that erases a region
- After scripted events that detach part of the world (e.g. a boss tearing off a chunk)

You skip it when the edit is purely cosmetic (painting a wall, swapping a single material) or when the connectivity outcome does not matter for the player.

## How the check works

The check starts at a target block position and runs a flood fill outward, walking only the six cardinal directions (no diagonals count as connected). Material-level *Fragment Stability* and the analogous setting on mesh entries decide which blocks count as load-bearing and which ride along:

- **Stable**: structural backbone. A disconnected stable group becomes its own fragment.
- **Passive**: not load-bearing on its own. Sticks to neighboring stable content but does not anchor anything.
- **Chain Same Type**: like Passive, but also chains across same-material neighbors, so a long ribbon of one material moves as one piece.
- **Chain Any**: like Passive, but chains across any non-stable neighbor.

A *Prefer Fragment* tie-breaker on each material decides what to do when a passive block touches both a stable anchor and a fragment.

The check returns a result that lists every fragment it spawned, and the spawned pieces are regular ChunkWorld actors you can move, simulate, or destroy in your own gameplay code. Turning physics simulation on for a fragment works out of the box: the fragment's collision is welded in world space, so it falls, tumbles, and collides with the terrain it broke away from.

## Calling it from Blueprint

The Blueprint function is `Check And Fragment World` on the ChunkWorld actor. Its main parameters:

- **Target Block Pos**: the position around which to run the check. Usually the center of the edit you just made.
- **Target World Class**: the actor class used when the system spawns fragments. Pick a Blueprint subclass of the Core variant if your fragments need custom behavior (own physics, own destruction logic).
- **Max Blocks Per Fragment**: fragments larger than this stay attached to the source. Useful so a slightly damaged structure does not split off its entire wall as a single huge fragment.
- **Transfer Biomes And Switches**: when on, fragments carry their biome tags into the spawned actor. Leave on for terrain pieces, off if your fragments are meant to be neutral.
- **Transfer Custom Values**: same idea for [Custom Block Values](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Custom-Block-Values). On if HP, ownership, or similar should travel with the fragment.
- **Max Non Stable Blocks**: how many non-stable blocks are allowed to be dragged along before the system gives up and treats the fragment as too messy to split. A safety valve.

The full reference for the function and its parameters lives on the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) page.

## What you get back

The result tells you whether the check succeeded, how many fragments came out, and the actor handles for each spawned fragment. Common patterns from there:

- Apply gravity to each fragment so they fall realistically.
- Add a timer that destroys very small fragments after a few seconds (debris).
- Convert the largest fragment into a savable independent world.
- Trigger sound or particle effects per fragment.

![FragmentsOnTheGround](https://github.com/user-attachments/assets/5111e4e4-bc4b-426f-8879-fc816039fc39)

## Notes and gotchas

- The connectivity scan only walks loaded chunks. Make sure the area around the edit is in range of a [walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Actor-Streaming) before calling the check.
- *Fragment Stability* on mesh entries lets your placed meshes participate in the check too, so a wooden beam holding up a stone roof can be the only thing keeping the structure from collapsing.
- The fragment limit (*Max Blocks Per Fragment*) is a budget per fragment, not a global cap. Many small fragments can come out of one call.

## Where to go next

- **Trigger the check from your terraform code**: [Terraforming](Terraforming) for the Blueprint function and the rest of the runtime modification API.
- **Configure stability per material**: [Multi-Material, Fragment Stability and Prefer Fragment](Multi-Material-and-Seamless-Material-Blending#fragment-stability-and-prefer-fragment).
- **Configure stability per mesh**: [Instanced Static Mesh Support, Fragment Stability and Prefer Fragment](Instanced-Static-Mesh-Support#fragment-stability-and-prefer-fragment).
- **Carry gameplay state with fragments**: [Custom Block Values](Custom-Block-Values).
- **The actor that owns this function**: [World Generator](World-Generator).
- **Smooth-terrain caveat for connectivity scans**: [Shape Generation, Fragment stability note](Shape-Generation#fragment-stability-note).
