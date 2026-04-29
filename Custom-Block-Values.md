# Custom Block Values

Custom Block Values are small integer slots that you can attach to individual blocks in your world. Think of them as lightweight data containers for gameplay state, letting you track per-block properties without the overhead of full actor spawning.

## What They Are

Each block can hold a small array of integer values (up to as many slots as you define). These aren't mesh colors or physics properties; they're purely data: hit points, damage state, faction ownership, age counters, or any gameplay integer you need to track per block. The system is designed to be memory-efficient and persist seamlessly with your save data.

## Common Use Cases

- **Block HP**: Track damage and destruction
- **Faction/Ownership**: Mark blocks claimed by teams or factions
- **Damage State**: Visual hints about durability (pristine, cracked, heavily damaged)
- **Block Age**: Time-in-world for decay or aging mechanics
- **Custom Flags**: Any gameplay state that fits in an integer

## Configuration

Define how many custom value slots each block has on your World Generator Definition asset:

1. Open your World Generator Definition
2. In the "Cache Layout" category, find `CustomFeatureDefaultData`
3. Set the array size to match your needs (e.g., 3 slots per block)
4. Fill each slot with its default value (the value a fresh block starts with)

When a block holds its default value, it's omitted from the save file: compression keeps saves lean. Explicitly write a default back to clear a slot.

For full details on the World Generator Definition, see [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).

## API

Three functions let you set custom values:

### Single Block (Synchronous)
```
SetBlockCustomValueByBlockWorldPos(FIntVector blockWorldPos, int customNumberData, int customNumberIndex)
```
Set one value on one block. Slot index defaults to 0.

### Batch Synchronous
```
SetBlockCustomValuesByBlockWorldPos(TArray<FIntVector> arrBlockWorldPos, TArray<int> arrCustomNumberData, int customNumberIndex)
```
Set one value across multiple blocks. Arrays must be parallel; execution blocks the calling thread until all writes commit.

### Batch Asynchronous (Fire-and-Forget)
```
SetBlockCustomValuesByBlockWorldPosAsync(TArray<FIntVector> arrBlockWorldPos, TArray<int> arrCustomNumberData, int customNumberIndex)
```
Like the sync variant, but runs on a worker thread. Writes may be applied a few frames later. Ideal for large random-access edits without frame hitches.

## Persistence

Custom values are fully persistent. They survive:
- Level saves and loads
- LOD swaps (moving between chunk detail levels)
- Session transitions
- Network replication (in multiplayer)

If you need to query current values, use the chunk iteration tools from the [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker) to access the underlying block data.

## Availability

Custom Block Values are available on `AChunkWorldBase` and all classes derived from it. They are **not** available on `AChunkWorldCore` alone, you need at least the Base variant to use them.

![TODO: Visual example showing a typical HP-tracking setup with a damage indicator driven by a custom value.]()

## Where to go next

- **The compression and save-side details**: [Save and Cache System](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Save-and-Cache-System).
- **The default values that drive the compression**: [World Generator Definition, Custom Feature Default Data](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#custom-feature-default-data).
- **Read and write blocks alongside their custom values**: [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming).
- **The actor that hosts the API**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).
