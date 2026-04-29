Terraforming is the runtime modification of the generated world: setting and clearing blocks, placing and removing meshes, reading back what is there, and a handful of larger operations like fragmentation and world transfer. Every function discussed here is a method on the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor (mostly on `AChunkWorldBase` and above), exposed to Blueprint.

A typical use case: mining resources.

1. Do a `Line Trace` from the camera / weapon each frame while the player holds the mine button.
2. On a hit against the ChunkWorld, convert the hit to a [Chunk World Hit](#chunk-world-hit) via [Get Chunk World Hit By Hit Result](#get-chunk-world-hit-by-hit-result).
3. Inspect [Material](#material) and [Block World Pos](#block-world-pos) on the hit.
4. Once the mine timer expires, call [Set Block Value By Block World Pos](#set-block-value-by-block-world-pos) to replace the block with air and spawn drops.

The rest of this page is a reference for the underlying data structures and functions.

---

# Chunk World Hit

A struct returned from [Get Chunk World Hit By Hit Result](#get-chunk-world-hit-by-hit-result). Everything you need to react to a collision against voxel geometry lives here.

![BreakChunkHit](https://github.com/user-attachments/assets/271a078b-aa9a-4259-8aa2-8ad35f950707)

## Material

The actual `UMaterialInterface` hit. When the chunk uses a [Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#busemultimaterial), this is the master multi-material asset (not the per-slot material).

## Mesh

If the hit was on an Instanced-Static-Mesh block rather than a voxel face, `Mesh` holds the `UStaticMesh`. **Either `Material` or `Mesh` is set, never both.** The other field is null.

## MaterialIndex

Index into the [World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) for the block you hit. This is the number you write to save data with [Set Block Value](#set-block-value-values). For multi-material chunks it represents the block's slot inside the multi-material (0–255).

## MeshIndex

Index into [World Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-meshes) for the hit mesh. `EmptyMesh` (0x000FFFFF) when no mesh is involved.

## Chunk

A wrapper around the internal chunk object. Most users only need the position fields below; the chunk reference itself is mainly internal.

## Detail Level

The LOD level of the hit chunk (0 = coarsest, higher = finer). Useful to detect whether the player is touching the active gameplay layer or an LOD layer around it.

## Block Chunk Index

Flat index of the hit block inside the chunk's block array. Convert to a 3D position with [Block Chunk Index To Block Chunk Pos](#block-chunk-pos-to-block-chunk-index).

## Block Chunk Pos

3D position of the hit block inside its chunk (e.g., 0–31 per axis for a 32³ chunk).

## Chunk Grid Pos

Grid position of the chunk within the cache and save system. Key you need for chunk-level queries (e.g., [Report Block Counts](#report-functions)).

## Block World Pos

**The most important field for terraforming.** 3D position in world-block coordinates. This is what you pass to [Set Block Value By Block World Pos](#set-block-value-by-block-world-pos) and friends.

## Chunk Was Ready To Use

False if the chunk was mid-edit or mid-rebuild when the hit landed. When false, the collision geometry may be stale relative to save data, the chunk might be showing an old mesh while newer edits are being applied. Plan for a 3–20 ms delay (solo play) before retrying if you need a guaranteed-consistent result.

## Check Success

False if the whole query failed, e.g., the generator was stopped, or a critical lock is held on the target chunk. When false, treat all other fields as invalid and retry later.

---

# Converting between coordinate systems

Voxel worlds have four coordinate systems that matter: UE world position (Unreal's standard world-space vector), block world position (a grid index per axis), chunk grid position (a coarser grid, one unit per chunk), and block chunk position (block index within a chunk). The following functions convert between them.

## Get Chunk World Hit By Hit Result

Converts a standard Unreal hit result into a [Chunk World Hit](#chunk-world-hit). Only works on hits from `Line Trace` / `Sweep` operations, standard collision hits don't carry all the face / UV info needed to identify the exact block. If `CheckSuccess` comes back false, the hit wasn't against ChunkWorld geometry (or the generator was unavailable).

`Use Location` is currently **a reserved parameter**: the signature takes it, but the implementation in `ChunkWorldTera.cpp` does not branch on its value (it dispatches purely on the chunk's internal collision layout). Pass `false` for now; once the flag is wired up, this page will document its effect. The function has historically been accurate for both beveled/crumpled geometry and optimized index buffers, so for most users this is a non-issue today.

![GetChunkWorldHit](https://github.com/user-attachments/assets/2eabde6d-a3cb-4169-b3e0-5ca45718a9fe)

## UE World Pos ↔ Block World Pos

`UEWorldPosToBlockWorldPos` / `BlockWorldPosToUEWorldPos`. Go between game-world position and voxel grid index. The reverse direction quantizes, so `UE → Block → UE` may shift slightly, useful to snap actors onto voxel centers.

![UEWorldPosConvert](https://github.com/user-attachments/assets/fd6ea4cf-fba6-4dff-96ff-85b24b8db16a)

## Block World Pos ↔ Block Chunk Pos

`BlockWorldPosToBlockChunkPos` / `BlockChunkPosToBlockWorldPos`. Convert between "which block in the world" and "which block inside its chunk". Both directions take a detail level so the plugin knows the chunk granularity.

![BlockChunkPosConvert](https://github.com/user-attachments/assets/0957cdf3-6445-4407-a7d8-4ee07e0fc979)

## Block World Pos ↔ Chunk Grid Pos

`BlockWorldPosToChunkGridPos` / `ChunkGridPosToBlockWorldPos`. Go between block-level and chunk-level addressing. Needed when you want to report on all blocks inside a chunk.

![BlockChunkGridPosConvert](https://github.com/user-attachments/assets/98a1d657-4369-49ed-b318-8b79a0eabeea)

## Block Chunk Pos ↔ Block Chunk Index

`BlockChunkPosToBlockChunkIndex` / `BlockChunkIndexToBlockChunkPos`. Go between a 3D in-chunk position and the flat array index used in save and cache data.

![BlockChunkIndexConvert](https://github.com/user-attachments/assets/75f0d920-43e3-41ef-becd-e0643e84a8cf)

## Material / Mesh ↔ Index

`MaterialToMaterialIndex` / `MaterialIndexToMaterial`, `MeshToMeshIndex` / `MeshIndexToMesh`. Convert between asset references and the integer indices that terraforming and save files work with.

**Reminder:** For this to work reliably, the material or mesh must be registered in [World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) / [World Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-meshes). Materials referenced only from biomes may get different indices between sessions. Uncheck [Only Transparent Usage](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#only-transparent-usage) to force all materials to have stable indices.

![MaterialMeshConvert](https://github.com/user-attachments/assets/0d367296-3e6c-4a0b-951c-3e400d09dc87)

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

![GetBlockValue](https://github.com/user-attachments/assets/9bdb8ab0-b50e-4ae9-8c2e-40a6abb347dc)

## Try Get Block Value By Block World Pos

A **non-blocking** variant of Get Block Value. If the cache is busy (e.g., an LRU cleanup is running), this returns the default material immediately instead of waiting. Safe to call every frame from a HUD for "block under cursor" displays. **Do not use for gameplay-critical reads**: use the blocking variant for those, because a transient miss would otherwise silently show default values.

## Set Block Value / Values

`SetBlockValueByBlockWorldPos(pos, materialIndex, refreshChunks=true)` overwrites a block. Pass `EmptyMaterial` (the integer constant `0x000FFFFF`: **not** `-1`) to clear a block to air. Raw negative values are not interpreted as air; they store as-is.

For batches:

- `SetBlockValuesByBlockWorldPos(posArr, matArr, refresh)`: synchronous. Blocks the calling thread until done.
- `SetBlockValuesByBlockWorldPosAsync(posArr, matArr, refresh)`: asynchronous. Returns immediately; the work is picked up by a worker thread.

**`refreshChunks`** controls whether affected chunks re-mesh immediately. When you're about to do many edits in a row, pass `false` for all but the last call to avoid redundant rebuilds. Chunk rebuilds happen off the game thread and typically finish within a few milliseconds each, but the game-thread dispatch cost is real.

![SetBlockValue](https://github.com/user-attachments/assets/9c07405d-ddb5-4494-a748-b4a800db9981)

---

# Mesh Data

The **Mesh Data** struct describes a mesh instance placed at a block. Fields:

- **MeshId**: index into [World Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-meshes). `EmptyMesh` (the integer constant `0x000FFFFF`, not `-1`) means no mesh.
- **OffPos / OffRot / OffScale**: 16-bit packed offsets from the block center.
- **Flag**: reserved integer for your own use.

![MeshData](https://github.com/user-attachments/assets/d3c3682c-fffd-4414-9059-1f527a301ae4)

## Get Mesh Data / Datas

`GetMeshDataByBlockWorldPos(pos)` at top LOD, `...ByBlockWorldPosLevel(pos, level)` at a specific LOD. Batch variants return arrays aligned with the input positions.

![GetMeshData](https://github.com/user-attachments/assets/a40d1654-6085-435f-b666-5bd8d45a4980)

## Set Mesh Data / Datas

Same sync / async distinction as blocks:

- `SetMeshDataByBlockWorldPos(pos, meshData, refresh)`: single.
- `SetMeshDatasByBlockWorldPos(posArr, dataArr, refresh)`: synchronous batch.
- `SetMeshDatasByBlockWorldPosAsync(posArr, dataArr, refresh)`: asynchronous batch.

![SetMeshData](https://github.com/user-attachments/assets/80995b5c-d1d9-4add-8d16-aac485c95fab)

---

# Block Custom Value

Custom per-block integer slots. Useful for HP, armor, state machines, or anything you'd normally store in a parallel map outside the generator. Values are written to the `CustomSave` arena (see `CustomDataArenaSize` on the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-cache) actor).

The defaults are declared in `Custom Feature Default Data` on the WorldGenDef's CDO. As long as a block still has the default value, it isn't written to disk, compression is automatic. Writing the default value back removes the block's custom slot from disk.

## Read Block Custom Value / Values

Custom data reads go through the **generic** `GetBlockValue...` family, with the resource type set to `ERessourceType::CustomData` and `customDataIndex` pointing at the slot you want.

```
GetBlockValueByBlockWorldPos(pos, ERessourceType::CustomData, customDataIndex)
```

Batch (`GetBlockValuesByBlockWorldPos`) and LOD-specific (`...Level`) variants work the same way. There is no standalone `GetBlockCustomValue...` function, the generic accessor handles it.

![GetCustomValue](https://github.com/user-attachments/assets/d7a72faa-536b-471b-bdde-37539adb2de7)

## Set Block Custom Value / Values

Writes use dedicated setter functions (unlike reads, there is no `SetBlockValue` overload for custom data):

- `SetBlockCustomValueByBlockWorldPos(pos, customNumberData, customNumberIndex)`: single write.
- `SetBlockCustomValuesByBlockWorldPos(posArr, dataArr, customNumberIndex)`: synchronous batch.
- `SetBlockCustomValuesByBlockWorldPosAsync(posArr, dataArr, customNumberIndex)`: asynchronous batch.

![SetCustomValue](https://github.com/user-attachments/assets/b84dfef4-b81e-450f-8eef-c8c81f8dd147)

Custom values don't trigger chunk rebuilds, they're data-only. If your custom value controls visible block state, call `SetBlockValue...` separately to update the mesh.

---

# Generate Pos Array

Four helper functions generate arrays of positions in common shapes. Useful for brushes, explosions, area effects.

## Corners

`GenerateBlockWorldPosArrByCorners(cornerA, cornerB)`: every position between the two corners (inclusive).

## Extrude

`GenerateBlockWorldPosArrByExtrudeAroundCenter(center, extrude)`: an axis-aligned cuboid centered on `center`, mirrored across each axis. `(0, 0, 0)` extrude → 1×1×1 (just the center). `(1, 1, 1)` → 3×3×3 = 27 positions. `(3, 1, 1)` → 7×3×3 = 63 positions.

## Octahedron

`GenerateBlockWorldPosArrOctahedron(center, cornerDistance)`: all positions inside an octahedron. `cornerDistance` is the distance from center to each tip.

## Sphere

`GenerateBlockWorldPosArrSphere(center, radius)`: all positions inside a sphere of given radius.

## Cylinder

`GenerateBlockWorldPosArrCylinder(center, radius, height)`: all positions inside a cylinder centred on `center`, extending `±height/2` along Z.

## Cone

`GenerateBlockWorldPosArrCone(base, radius, height)`: all positions inside a cone with its base at `base` (radius `radius`) tapering to a point at `base + (0, 0, height)`.

All six helpers live on the `UChunkWorldUtility` Blueprint library and are static, no `self` reference required.

![GenerateBlockWorldPos](https://github.com/user-attachments/assets/284c0715-7da0-42c4-868a-acabe6987590)

---

# Report Functions

`ReportBlockCountsByChunkGridPos(chunkGridPos)` returns a `TMap<int, int>` mapping material index → block count for a whole chunk. The `...Level` variant picks a specific LOD.

`ReportMeshCountsByChunkGridPos(...)` does the same for mesh indices.

Useful for telemetry, dynamic difficulty, or identifying chunks rich in a given resource.

---

# Empty / sentinel constants

When you want to write "air" or "no mesh" into a slot, use the named constants rather than pasting magic numbers. `UChunkWorldUtility` exposes three Blueprint-pure helpers that return them:

- **`GetEmptyMaterial()`** → `0x000FFFFF`: the value that means "no material / air" for block material slots.
- **`GetEmptyMesh()`** → `0x000FFFFF`: the equivalent for mesh slots.
- **`GetEmptyBiome()`** → `0x000007FF`: the sentinel for "no biome" in biome-index queries.

These are the same numeric values compiled into the plugin's `#define`s, but using the helpers keeps your Blueprints readable and survives any future numeric change.

![ReportFunction](https://github.com/user-attachments/assets/b24d99a7-26ac-4439-94a3-a770bf733219)

---

# Save repair and migration

When you rename or reorder materials / meshes / biomes between sessions, the indices in save data no longer match. Four helpers handle this:

- **`ReadSaveMaterialMapping(out materialPaths, out meshPaths, out biomeNames)`**: reads the mapping file stored alongside the save. Returns false for legacy saves without mapping.
- **`WriteSaveMaterialMapping()`**: writes the current WorldGenDef mapping to the save directory. Do this after a major reorganization so the next session has a reference.
- **`ValidateSaveMapping(out report)`**: compares stored mapping to current WorldGenDef. Returns false on mismatch; `report` lists the differences.
- **`RemapSaveIndices(MaterialRemap, MeshRemap, BiomeRemap)`**: applies a remap table (old index → new index) to existing save data. **Stop the generator first.**

Typical workflow: rename assets → call `ValidateSaveMapping` → build a remap map from the report → call `RemapSaveIndices` → `WriteSaveMaterialMapping` → start generator.

---

# Fragmentation

`CheckAndFragmentWorld` analyzes the world's connectivity via flood-fill and spawns **disconnected fragments** as their own `AChunkWorldCore` (or subclass) actors. Useful for games where you can cut pieces off a larger structure, asteroid mining, destructible ships, etc.

Parameters:

- **TargetBlockPos**: which fragment is "the main one" (stays put).
- **TargetWorldClass**: actor class used to spawn disconnected fragments.
- **MaxBlocksPerFragment**: fragments larger than this are left in place. Defaults differ by class: `AChunkWorldCore::CheckAndFragmentWorld` → `128`, `AChunkWorld::CheckAndFragmentWorld` → `100`. Pass the value explicitly if you want consistent behavior across subclasses.
- **bTransferBiomesAndSwitches**: whether to carry over biome/switch IDs into the spawned fragments. Defaults to `true` on both overloads.
- **bTransferCustomValues**: whether to carry over per-block custom integer data. Defaults to `true` on the Core overload but **`false`** on the `AChunkWorld` overload, the one field whose default actually differs.
- **MaxNonStableBlocks**: threshold for non-stable blocks to be dragged along. Same asymmetry as `MaxBlocksPerFragment`: Core `128`, `AChunkWorld` `100`.

Connectivity only uses the 6 cardinal directions, diagonals don't count as connected. Material-level `FragmentStability` on [World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) (Stable / Passive / ChainSameType / ChainAny) controls how each material behaves in the connectivity analysis.

The function returns a fragmentation result with the success flag, failure reason, fragment count, and the spawned fragment actors.

`CleanupEmptyChunks()` is a related utility: removes entirely empty chunks. If no chunks remain, it stops and deletes the actor automatically.

---

# Transfer

`TransferToWorld(targetWorld, sourceOriginInTarget, rotationAxis, bMirrorX/Y/Z, bRefreshChunks)` moves **all loaded chunks** of the source ChunkWorld into the target generator, anchored at the given origin and optionally rotated or mirrored. It is a whole-generator merge, not a region copy: if you only want a subset of the source world to land in the target, clear the unwanted blocks on the source side first (or extract the region as a [Structure Template](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#templates-as-assets) and place that). Common use cases: re-merging a [Fragmentation](#fragmentation) result back into the main world, moving a Shell-class scratch generator's contents into the live world after staging an edit, splitting and re-combining worlds along player-defined seams.

**Rotation Axis** is a vector of 90° steps per axis, −3…+3.

**`AChunkWorld` blocks TransferToWorld** to avoid conflicts with its generation pipeline. Use `AChunkWorldShell` (or base) as the source when you need transfer.

Before invoking transfer, call **`UWorldGenDef::IsCompatibleForTransfer(otherDef, outReport)`** on the source's `WorldGenDef` against the target's. It returns `true` when material, mesh, biome, and template index layouts match between the two definitions; otherwise it fills `outReport` with the first blocking mismatch. Running transfer against an incompatible definition will place blocks at mismatched indices, so this check is a good safety gate in release builds.

---

# Performance notes

- Every `Set...` call without `refreshChunks = false` can trigger a chunk rebuild. Bundle edits: pass `false` for all but the last, or use the batch variants.
- `Async` batch variants hand off to a worker thread immediately; game-thread cost is minimal. Use them whenever the result doesn't need to be visible in the next frame.
- `TryGetBlockValueByBlockWorldPos` is the only read function safe to call every frame from HUD / input handling. The blocking variants can stall for tens of milliseconds during cache LRU cleanup.
- Custom values don't trigger rebuilds. Splitting visible state (material) and hidden state (custom) between the two write paths can save a lot of redundant work.

---

# Where to go next

- **The actor that owns all these functions**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).
- **Streaming actors with similar position info**: [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker), interface for actors whose position drives chunk streaming.
- **Material, mesh, and biome indices used here**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).
- **In-editor sculpting (non-runtime)**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes), Brush and Template tools.
