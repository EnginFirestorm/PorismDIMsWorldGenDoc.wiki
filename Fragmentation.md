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

The check starts at a target block position and runs a flood fill outward, walking only the six cardinal directions (no diagonals count as connected). A group of blocks that is no longer connected to the rest and stays under **Max Blocks Per Fragment** becomes a fragment.

<p><img width="896" alt="A slab that hung on a cliff by one block: after that block is removed the flood fill finds the slab cut off and under the size limit, and it moves into its own ChunkWorld actor" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Fragmentation/flood-fill.png" /></p>

Material-level *Fragment Stability* and the analogous setting on mesh entries decide which blocks count as load-bearing and which ride along:

- **Stable**: structural backbone. A disconnected stable group becomes its own fragment.
- **Passive**: not load-bearing on its own. Sticks to neighboring stable content but does not anchor anything.
- **Chain Same Type**: like Passive, but it also pulls along every neighbor of the same material that touches it, and their neighbors in turn, so a long ribbon of one material moves as one piece.
- **Chain Any**: like Passive, but it pulls along any non-stable neighbor in the same way.

A *Prefer Fragment* tie-breaker on each material decides what to do when a passive block touches both a stable anchor and a fragment.

<p><img width="896" alt="Four small cuts: a Passive block moves only when it touches the stable part, Chain Same Type pulls blocks of the same type along, Chain Any pulls every non-stable block along, and Prefer Fragment decides for a block between both sides" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Fragmentation/stability-types.png" /></p>

The check returns a result that lists every fragment it spawned, and the spawned pieces are regular ChunkWorld actors you can move, simulate, or destroy in your own gameplay code. Turning physics simulation on for a fragment works out of the box: the fragment's collision is welded in world space, so it falls, tumbles, and collides with the terrain it broke away from.

## Calling it from Blueprint

The Blueprint function is `Check And Fragment World` on the ChunkWorld actor. Its main parameters:

- **Target Block Pos**: the position around which to run the check. Usually the center of the edit you just made.
- **Target World Class**: the actor class used when the system spawns fragments. Any of the smaller [generator variants](Generator-Variants) works, and Chunk World Core is the lightest. Pick Chunk World Base if the fragments should keep their [custom block values](Custom-Block-Values), a Core fragment drops them. Make a Blueprint subclass if your fragments need custom behavior (own physics, own destruction logic). The full ChunkWorld class is rejected as a target.
- **Max Blocks Per Fragment**: fragments larger than this stay attached to the source. Useful so a slightly damaged structure does not split off its entire wall as a single huge fragment.
- **Transfer Biomes And Switches**: when on, fragments carry their biome tags into the spawned actor. Leave on for terrain pieces, off if your fragments are meant to be neutral.
- **Transfer Custom Values**: same idea for [Custom Block Values](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Custom-Block-Values). On if HP, ownership, or similar should travel with the fragment.
- **Max Non Stable Blocks**: how many non-stable blocks are allowed to be dragged along before the system gives up and treats the fragment as too messy to split. A safety valve. With `0` non-stable blocks are not dragged along at all, they stay where they are.

<p><img width="660" alt="The Check and Fragment World node with its six inputs, and its result broken into Success, Failure Reason, Fragment Count and Spawned Fragments" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Fragmentation/check-and-fragment-node.png" /></p>

The full reference for the function and its parameters lives on the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) page.

## What you get back

The result tells you whether the check succeeded, how many fragments came out, and the actor handles for each spawned fragment. Common patterns from there:

- Apply gravity to each fragment so they fall realistically.
- Add a timer that destroys very small fragments after a few seconds (debris).
- Convert the largest fragment into a savable independent world.
- Trigger sound or particle effects per fragment.

![FragmentsOnTheGround](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Fragmentation/fragments-on-the-ground.png)

## Notes and gotchas

- The connectivity scan only walks loaded chunks. Make sure the area around the edit is in range of a [walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Actor-Streaming) before calling the check.
- *Fragment Stability* on mesh entries lets your placed meshes participate in the check too, so a wooden beam holding up a stone roof can be the only thing keeping the structure from collapsing.
- The fragment limit (*Max Blocks Per Fragment*) is a budget per fragment, not a global cap. Many small fragments can come out of one call.
- A new fragment rests for a moment before it moves. Its root stays asleep until the collision of the fragment and of the world it came from is built, and after five seconds of world time it is let go in any case.

## Where to go next

- **Trigger the check from your terraform code**: [Terraforming](Terraforming) for the Blueprint function and the rest of the runtime modification API.
- **Configure stability per material**: [Multi-Material, Fragment Stability and Prefer Fragment](Multi-Material-and-Seamless-Material-Blending#fragment-stability-and-prefer-fragment).
- **Configure stability per mesh**: [Instanced Static Mesh Support, Fragment Stability and Prefer Fragment](Instanced-Static-Mesh-Support#fragment-stability-and-prefer-fragment).
- **Carry gameplay state with fragments**: [Custom Block Values](Custom-Block-Values).
- **The actor that owns this function**: [World Generator](World-Generator).
- **Smooth-terrain caveat for connectivity scans**: [Shape Generation, Fragment stability note](Shape-Generation#fragment-stability-note).
