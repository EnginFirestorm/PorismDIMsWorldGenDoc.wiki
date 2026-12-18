Terraforming is the runtime modification of the generated world: setting and clearing blocks, placing and removing meshes, reading back what is there, and a handful of larger operations like fragmentation and world transfer. Every function discussed here is a method on the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor (mostly on `AChunkWorldBase` and above, the four classes are explained on [Generator Variants](Generator-Variants)), exposed to Blueprint.

A typical use case: mining resources.

1. Do a `Line Trace` from the camera / weapon each frame while the player holds the mine button.
2. On a hit against the ChunkWorld, convert the hit to a [Chunk World Hit](#chunk-world-hit) via [Get Chunk World Hit By Hit Result](#get-chunk-world-hit-by-hit-result).
3. Inspect [Material](#material) and [Block World Pos](#block-world-pos) on the hit.
4. Once the mine timer expires, call [Set Block Value By Block World Pos](#set-block-value--values) to replace the block with air and spawn drops.

<p><img width="896" alt="Steps 1 and 2 as a graph: Line Trace By Channel, a Branch on its Return Value, then Get Chunk World Hit By Hit Result on the Chunk World with the Out Hit of the trace" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/mining-trace.png" /></p>

<p><img width="896" alt="Steps 3 and 4 as a graph: the Chunk World Hit is broken into its fields, a Branch reads Check Success, and on True Get Empty Material runs and Set Block Value By Block World Pos writes its value to the Block World Pos of the hit" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/mining-set-block.png" /></p>

The rest of this page is a reference for the underlying data structures and functions.

---

# Chunk World Hit

A struct returned from [Get Chunk World Hit By Hit Result](#get-chunk-world-hit-by-hit-result). Everything you need to react to a collision against voxel geometry lives here.

<p><img width="330" alt="The Break Chunk World Hit node with its outputs: Material, Mesh, Material Index, Mesh Index, Chunk, Detail Level, Block Chunk Index, Block Chunk Pos, Chunk Grid Pos, Block World Pos, Chunk Was Ready To Use and Check Success" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/break-chunk-world-hit.png" /></p>

## Material

The material of the block you hit: the entry of the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) that its Material Index points at. That also holds on a layer with [Multi Material](Multi-Material-and-Seamless-Material-Blending#per-lod-activation), you get the block's own material and not the generated master material.

## Mesh

If the block carries a mesh, `Mesh` holds its `UStaticMesh`, otherwise it is null. `Material` is filled either way, a mesh block also has the material of the block it sits in.

## MaterialIndex

Index into the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) for the block you hit. This is the number you write to save data with [Set Block Value](#set-block-value--values). On multi-material layers it is the same index into the same list.

## MeshIndex

Index into the [Meshes list](Instanced-Static-Mesh-Support#world-mesh-entry-properties) for the hit mesh. `EmptyMesh` (0x000FFFFF) when no mesh is involved.

## Chunk

A wrapper around the internal chunk object. Most users only need the position fields below, the chunk reference itself is mainly internal.

## Detail Level

The detail level of the hit chunk (0 = coarsest, higher = finer). Useful to detect whether the player is touching the active gameplay layer or an LOD layer around it.

## Block Chunk Index

Flat index of the hit block inside the chunk's block array. Convert to a 3D position with [Block Chunk Pos ↔ Block Chunk Index](#block-chunk-pos--block-chunk-index).

## Block Chunk Pos

3D position of the hit block inside its chunk (e.g., 0-31 per axis for a 32³ chunk).

## Chunk Grid Pos

Grid position of the chunk within the cache and save system. Key you need for chunk-level queries (e.g., [Report Block Counts](#report-functions)).

## Block World Pos

**The most important field for terraforming.** 3D position in world-block coordinates. This is what you pass to [Set Block Value By Block World Pos](#set-block-value--values) and friends.

## Chunk Was Ready To Use

False if the chunk was mid-edit or mid-rebuild when the hit landed. When false, the collision geometry may be stale relative to save data, the chunk might be showing an old mesh while newer edits are being applied. Plan for a 3-20 ms delay (solo play) before retrying if you need a guaranteed-consistent result.

## Check Success

False if the whole query failed, e.g., the generator was stopped, or a critical lock is held on the target chunk. When false, treat all other fields as invalid and retry later.

---

# Converting between coordinate systems

Voxel worlds have four coordinate systems that matter: UE world position (Unreal's standard world-space vector), block world position (a grid index per axis), chunk grid position (a coarser grid, one unit per chunk), and block chunk position (block index within a chunk). The following functions convert between them.

<p><img width="896" alt="A grid of blocks in two chunks with one block marked, and its four names: UE World Pos (1070, 320), Block World Pos (10, 3), Chunk Grid Pos (1, 0) and Block Chunk Pos (2, 3), with the function that leads from each to the next" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/coordinate-systems.png" /></p>

## Get Chunk World Hit By Hit Result

Converts a standard Unreal hit result into a [Chunk World Hit](#chunk-world-hit). Only works on hits from `Line Trace` / `Sweep` operations, standard collision hits don't carry all the face / UV info needed to identify the exact block. If `CheckSuccess` comes back false, the hit wasn't against ChunkWorld geometry (or the generator was unavailable).

`Use Location` is **a reserved parameter**: it has no effect at the moment, so pass `false`. The function finds the right block without it, on beveled and crumpled geometry as well.

<p><img width="310" alt="The Get Chunk World Hit By Hit Result node: it takes a Hit and Use Location and returns a Chunk World Hit" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/get-chunk-world-hit-node.png" /></p>

## UE World Pos ↔ Block World Pos

`UEWorldPosToBlockWorldPos` / `BlockWorldPosToUEWorldPos`. Go between game-world position and voxel grid index. The way into the grid rounds down to the block that contains the position, and the way back returns the center of that block. So `UE → Block → UE` moves a position to the center of its block, useful to snap actors onto voxel centers.

<p><img width="652" alt="The nodes UE World Pos To Block World Pos and Block World Pos To UE World Pos" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/convert-world-pos-nodes.png" /></p>

## Block World Pos ↔ Block Chunk Pos

`BlockWorldPosToBlockChunkPos` / `BlockChunkPosToBlockWorldPos`. Convert between "which block in the world" and "which block inside its chunk". The first takes a detail level and the second the chunk itself, so the plugin knows the chunk granularity.

<p><img width="670" alt="The nodes Block World Pos To Block Chunk Pos, which takes a Detail Level, and Block Chunk Pos To Block World Pos, which takes the Chunk" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/convert-block-chunk-pos-nodes.png" /></p>

## Block World Pos ↔ Chunk Grid Pos

`BlockWorldPosToChunkGridPos` / `ChunkGridPosToBlockWorldPos`. Go between block-level and chunk-level addressing. Needed when you want to report on all blocks inside a chunk.

<p><img width="662" alt="The nodes Block World Pos To Chunk Grid Pos and Chunk Grid Pos To Block World Pos, both with a Detail Level" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/convert-chunk-grid-pos-nodes.png" /></p>

## Block Chunk Pos ↔ Block Chunk Index

`BlockChunkPosToBlockChunkIndex` / `BlockChunkIndexToBlockChunkPos`. Go between a 3D in-chunk position and the flat array index used in save and cache data.

<p><img width="687" alt="The nodes Block Chunk Pos To Block Chunk Index and Block Chunk Index To Block Chunk Pos, both with a Detail Level" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/convert-block-chunk-index-nodes.png" /></p>

## Material / Mesh ↔ Index

`MaterialToMaterialIndex` / `MaterialIndexToMaterial`, `MeshToMeshIndex` / `MeshIndexToMesh`. Convert between asset references and the integer indices that terraforming and save files work with.

**Reminder:** For this to work reliably, the material or mesh must be registered in the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) or the [Meshes list](Instanced-Static-Mesh-Support#world-mesh-entry-properties). The [Config Window](WorldGen-Config-Window#how-resource-lists-behave) registers assets automatically as you pick them, so the lists are usually complete already. Terraforming by index is where a missing entry would show. A [complete list](Multi-Material-and-Seamless-Material-Blending#every-material-belongs-in-the-list) is also what keeps every index stable across sessions.

<p><img width="663" alt="The four lookup nodes: Material To Material Index, Material Index To Material, Mesh To Mesh Index and Mesh Index To Mesh" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/material-mesh-index-nodes.png" /></p>

---

# Block Value

The "value" of a block is the kind of resource stored at a position. There are four resource types (`ERessourceType` enum):

- **MaterialIndex**: block material (the default for most calls).
- **BiomeSwitchIndex**: biome + switch information the block was generated from.
- **MeshIndex**: mesh occupying the block.
- **CustomData**: one of several custom per-block integer slots.

## Get Block Value / Values

`GetBlockValueByBlockWorldPos(pos, ressourceType, customDataIndex)` returns a single value at the **highest detail level**. `GetBlockValueByBlockWorldPosLevel(pos, detailLevel, ...)` does the same but at a specific LOD.

For batches, use `GetBlockValuesByBlockWorldPos(posArray, ...)`: the returned array aligns with the input array: element `i` corresponds to position `i`.

<p><img width="896" alt="The four read nodes: Get Block Value By Block World Pos, its Level variant with a Detail Level, and the two batch variants that take an array of positions. Every one carries a Ressource Type and a Custom Data Index" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/get-block-value-nodes.png" /></p>

## Try Get Block Value By Block World Pos

A **non-blocking** variant of Get Block Value. If the cache is busy (e.g., an LRU cleanup is running), this returns the default material immediately instead of waiting. Safe to call every frame from a HUD for "block under cursor" displays. **Do not use for gameplay-critical reads**: use the blocking variant for those, because a transient miss would otherwise silently show default values.

## Set Block Value / Values

`SetBlockValueByBlockWorldPos(pos, materialIndex, refreshChunks=true)` overwrites a block. Pass `EmptyMaterial` (the integer constant `0x000FFFFF`, decimal `1048575`) or `-1` to clear a block to air, the function turns `-1` into `EmptyMaterial` for you. Other negative values are stored as they are.

For batches:

- `SetBlockValuesByBlockWorldPos(posArr, matArr, refresh)`: synchronous. Blocks the calling thread until done.
- `SetBlockValuesByBlockWorldPosAsync(posArr, matArr, refresh)`: asynchronous. Returns immediately, the work is picked up by a worker thread.

**`refreshChunks`** controls whether affected chunks re-mesh immediately. When you're about to do many edits in a row, pass `false` for all but the last call to avoid redundant rebuilds. Mind that the last call only rebuilds the chunks it touches itself: a chunk that only the earlier calls changed keeps its old mesh, so let the last call reach every chunk you edited, or use the batch functions below. Chunk rebuilds happen off the game thread and typically finish within a few milliseconds each, but the game-thread dispatch cost is real.

<p><img width="896" alt="A patch of ground before and after two calls of SetBlockValuesByBlockWorldPos: one sets eight blocks to air and leaves a hole, the other sets four surface blocks to a brick material" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/set-blocks-before-and-after.jpg" /></p>

<p><img width="763" alt="The three write nodes: Set Block Value By Block World Pos, Set Block Values By Block World Pos and its Async variant, each with Refresh Chunks" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/set-block-value-nodes.png" /></p>

---

# Mesh Data

The **Mesh Data** struct describes a mesh instance placed at a block. Fields:

- **MeshId**: index into the [Meshes list](Instanced-Static-Mesh-Support#world-mesh-entry-properties). `EmptyMesh` (the integer constant `0x000FFFFF`) means no mesh, and `-1` is turned into it for you.
- **OffPos / OffRot / OffScale**: 16-bit packed offsets from the block center.
- **Flag**: reserved integer for your own use.

<p><img width="309" alt="The Make Mesh Data node with its inputs" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/make-mesh-data.png" /></p>

## Get Mesh Data / Datas

`GetMeshDataByBlockWorldPos(pos)` at top LOD, `...ByBlockWorldPosLevel(pos, level)` at a specific LOD. Batch variants return arrays aligned with the input positions.

<p><img width="794" alt="The four read nodes for mesh data: Get Mesh Data By Block World Pos, its Level variant, and the two batch variants Get Mesh Datas By Block World Pos and its Level variant" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/get-mesh-data-nodes.png" /></p>

## Set Mesh Data / Datas

Same sync / async distinction as blocks:

- `SetMeshDataByBlockWorldPos(pos, meshData, refresh)`: single.
- `SetMeshDatasByBlockWorldPos(posArr, dataArr, refresh)`: synchronous batch.
- `SetMeshDatasByBlockWorldPosAsync(posArr, dataArr, refresh)`: asynchronous batch.

<p><img width="759" alt="The three write nodes for mesh data: Set Mesh Data By Block World Pos, Set Mesh Datas By Block World Pos and its Async variant" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/set-mesh-data-nodes.png" /></p>

---

# Block Custom Value

Custom per-block integer slots. Useful for HP, armor, state machines, or anything you'd normally store in a parallel map outside the generator. Values are written to the `CustomSave` arena (see `CustomDataArenaSize` on the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) actor).

The defaults are declared in the **Custom Feature Defaults** array of the [Config Window](Custom-Block-Values#configuration). As long as a block still has the default value, it isn't written to disk, compression is automatic. Writing the default value back removes the block's custom slot from disk.

## Read Block Custom Value / Values

Custom data reads go through the **generic** `GetBlockValue...` family, with the resource type set to `ERessourceType::CustomData` and `customDataIndex` pointing at the slot you want.

```
GetBlockValueByBlockWorldPos(pos, ERessourceType::CustomData, customDataIndex)
```

Batch (`GetBlockValuesByBlockWorldPos`) and LOD-specific (`...Level`) variants work the same way. There is no standalone `GetBlockCustomValue...` function, the generic accessor handles it.

<p><img width="411" alt="Get Block Value By Block World Pos set up for a custom value: Ressource Type is Custom Data and Custom Data Index names the slot" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/read-custom-value-node.png" /></p>

## Set Block Custom Value / Values

Writes use dedicated setter functions (unlike reads, there is no `SetBlockValue` overload for custom data):

- `SetBlockCustomValueByBlockWorldPos(pos, customNumberData, customNumberIndex)`: single write.
- `SetBlockCustomValuesByBlockWorldPos(posArr, dataArr, customNumberIndex)`: synchronous batch.
- `SetBlockCustomValuesByBlockWorldPosAsync(posArr, dataArr, customNumberIndex)`: asynchronous batch.

<p><img width="896" alt="The three setter nodes for custom values: Set Block Custom Value By Block World Pos, Set Block Custom Values By Block World Pos and its Async variant" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/set-custom-value-nodes.png" /></p>

Custom values don't trigger chunk rebuilds, they're data-only. If your custom value controls visible block state, call `SetBlockValue...` separately to update the mesh.

---

# Generate Pos Array

Six helper functions generate arrays of positions in common shapes. Useful for brushes, explosions, area effects.

## Corners

`GenerateBlockWorldPosArrByCorners(cornerA, cornerB)`: every position between the two corners (inclusive).

## Extrude

`GenerateBlockWorldPosArrByExtrudeAroundCenter(center, extrude)`: an axis-aligned cuboid centered on `center`, mirrored across each axis. `(0, 0, 0)` extrude → 1×1×1 (just the center). `(1, 1, 1)` → 3×3×3 = 27 positions. `(3, 1, 1)` → 7×3×3 = 63 positions.

## Octahedron

`GenerateBlockWorldPosArrOctahedron(center, cornerDistance)`: all positions inside an octahedron. `cornerDistance` is the distance from center to each tip.

## Sphere

`GenerateBlockWorldPosArrSphere(center, radius)`: all positions inside a sphere of given radius.

## Cylinder

`GenerateBlockWorldPosArrCylinder(center, radius, height)`: all positions inside a cylinder centered on `center`, extending `±height/2` along Z.

## Cone

`GenerateBlockWorldPosArrCone(base, radius, height)`: all positions inside a cone with its base at `base` (radius `radius`) tapering to a point at `base + (0, 0, height)`.

All six helpers live on the `UChunkWorldUtility` Blueprint library and are static, no `self` reference required.

<p><img width="896" alt="The position arrays of the six helpers, each filled with marble above the same ground: a box by corners, a box by extrusion around its center, an octahedron, a sphere, a cylinder and a cone" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/position-helpers.jpg" /></p>

<p><img width="896" alt="The six position helpers of Chunk World Utility: By Corners, By Extrude Around Center, Sphere, Octahedron, Cylinder and Cone. Each returns an array of block world positions" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/position-helper-nodes.png" /></p>

---

# Report Functions

`ReportBlockCountsByChunkGridPos(chunkGridPos)` returns a `TMap<int, int>` mapping material index → block count for a whole chunk. The `...Level` variant picks a specific LOD.

`ReportMeshCountsByChunkGridPos(...)` does the same for mesh indices.

Useful for telemetry, dynamic difficulty, or identifying chunks rich in a given resource.

---

# Empty / sentinel constants

When you want to write "air" or "no mesh" into a slot, use the named constants rather than pasting magic numbers. `UChunkWorldUtility` exposes three Blueprint helpers that return them:

- **`GetEmptyMaterial()`** → `0x000FFFFF`: the value that means "no material / air" for block material slots.
- **`GetEmptyMesh()`** → `0x000FFFFF`: the equivalent for mesh slots.
- **`GetEmptyBiome()`** → `0x000007FF`: the sentinel for "no biome" in biome-index queries.

These are the same numeric values compiled into the plugin's `#define`s, but using the helpers keeps your Blueprints readable and survives any future numeric change.

<p><img width="896" alt="The four report nodes: Report Block Counts By Chunk Grid Pos and Report Mesh Counts By Chunk Grid Pos, each also as a Level variant with a Detail Level. All return a map" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/report-count-nodes.png" /></p>

---

# Save repair and migration

When you rename or reorder materials / meshes / biomes between sessions, the indices in save data no longer match. Four helpers handle this:

- **`ReadSaveMaterialMapping(out materialPaths, out meshPaths, out biomeNames)`**: reads the mapping file stored alongside the save. Returns false for legacy saves without mapping.
- **`WriteSaveMaterialMapping()`**: writes the current WorldGenDef mapping to the save directory. Do this after a major reorganization so the next session has a reference.
- **`ValidateSaveMapping(out report)`**: compares stored mapping to current WorldGenDef. Returns false on mismatch, `report` lists the differences.
- **`RemapSaveIndices(MaterialRemap, MeshRemap, BiomeRemap)`**: applies a remap table (old index → new index) to existing save data. **Stop the generator first.**

Typical workflow after the asset lists changed: call `ValidateSaveMapping`. If only names or paths changed, `WriteSaveMaterialMapping` is all it takes. If indices moved, build the three remap maps from old index to new index (the [repair workflow](Save-and-Cache-System#repair-workflow) shows how), call `RemapSaveIndices`, then `WriteSaveMaterialMapping`, and start the generator.

---

# Fragmentation

`CheckAndFragmentWorld` analyzes the world's connectivity via flood-fill and spawns **disconnected fragments** as their own `AChunkWorldCore` (or subclass) actors. Useful for games where you can cut pieces off a larger structure, asteroid mining, destructible ships, etc.

Parameters:

- **TargetBlockPos**: the block position where the check starts. If that block is filled, the flood-fill starts from it. If it is empty, which is the usual case right after you removed a block, each of its six neighbours is probed on its own.
- **TargetWorldClass**: actor class used to spawn disconnected fragments. It has to derive from `AChunkWorldCore`, and the full `AChunkWorld` is rejected as a target.
- **MaxBlocksPerFragment**: fragments larger than this are left in place. The Blueprint node defaults to `128`. Called from C++ on an `AChunkWorld` the default is `100`, so pass the value explicitly there.
- **bTransferBiomesAndSwitches**: whether to carry over biome/switch IDs into the spawned fragments. Defaults to `true` on both overloads.
- **bTransferCustomValues**: whether to carry over per-block custom integer data. The Blueprint node defaults to `true`, the C++ call on an `AChunkWorld` to **`false`**. The values only arrive when the fragment class derives from `AChunkWorldBase`, a plain Core fragment drops them.
- **MaxNonStableBlocks**: threshold for non-stable blocks to be dragged along. Exceeding it cancels the fragment creation. With `0` non-stable blocks are not dragged along at all, they stay in the source world. Same defaults as `MaxBlocksPerFragment`: `128` on the Blueprint node, `100` in C++ on an `AChunkWorld`.

Connectivity only uses the 6 cardinal directions, diagonals don't count as connected. Material-level [Fragment Stability](Multi-Material-and-Seamless-Material-Blending#fragment-stability-and-prefer-fragment) (Stable / Passive / ChainSameType / ChainAny) controls how each material behaves in the connectivity analysis.

The function returns a fragmentation result with the success flag, failure reason, fragment count, and the spawned fragment actors.

<p><img width="660" alt="The Check and Fragment World node with its six inputs, and its result broken into Success, Failure Reason, Fragment Count and Spawned Fragments" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Terraforming/check-and-fragment-node.png" /></p>

`CleanupEmptyChunks()` is a related utility: it removes entirely empty chunks. On the Core and Base variants it also runs on its own whenever blocks were cleared to air, which is what makes an emptied fragment disappear: if no chunks remain, the generator stops, deletes its save (Base) and destroys the actor. The streaming variants (Shell and the full ChunkWorld) never do this.

---

# Transfer

`TransferToWorld(targetWorld, sourceOriginInTarget, rotationAxis, bMirrorX/Y/Z, bRefreshChunks)` copies the saved blocks and meshes of **all loaded chunks** of the source ChunkWorld into the target generator, anchored at the given origin and optionally rotated or mirrored. The source stays as it is, so destroy it yourself when you no longer need it, and the target has to be running. It is a whole-generator merge, not a region copy: if you only want a subset of the source world to land in the target, clear the unwanted blocks on the source side first (or extract the region as a [Structure Template](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#templates-as-assets) and place that). Common use cases: re-merging a [Fragmentation](#fragmentation) result back into the main world, moving a Shell-class scratch generator's contents into the live world after staging an edit, splitting and re-combining worlds along player-defined seams.

**Rotation Axis** is a vector of 90° steps per axis, −3…+3.

**The full `AChunkWorld` cannot be the source of a transfer**, to avoid conflicts with its generation pipeline. Use a Core, Base or Shell world as the source. As the target every running world with a compatible definition works, the full `AChunkWorld` included, which is how a fragment gets back into the main world.

Before invoking transfer, call **`UWorldGenDef::IsCompatibleForTransfer(otherDef, outReport)`** on the source's `WorldGenDef` against the target's. It returns `true` when material, mesh, biome, and template index layouts match between the two definitions, otherwise it fills `outReport` with the first blocking mismatch. Running transfer against an incompatible definition will place blocks at mismatched indices, so this check is a good safety gate in release builds.

---

# Performance notes

- Every `Set...` call without `refreshChunks = false` can trigger a chunk rebuild. Bundle edits: pass `false` for all but the last, or use the batch variants.
- `Async` batch variants hand off to a worker thread immediately, game-thread cost is minimal. Use them whenever the result doesn't need to be visible in the next frame.
- `TryGetBlockValueByBlockWorldPos` is the only read function safe to call every frame from HUD / input handling. The blocking variants can stall for tens of milliseconds during cache LRU cleanup.
- Custom values don't trigger rebuilds. Splitting visible state (material) and hidden state (custom) between the two write paths can save a lot of redundant work.

---

# Where to go next

- **The actor that owns all these functions**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).
- **Streaming actors with similar position info**: [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker), interface for actors whose position drives chunk streaming.
- **Materials and meshes referenced by these indices**: [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) and [Instanced Static Mesh Support](Instanced-Static-Mesh-Support).
- **Biome configuration that drives initial generation**: [Biome Configurations](Biome-Configurations).
- **In-editor sculpting (non-runtime)**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes), Brush and Template tools.
