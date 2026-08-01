# Custom Block Values

Custom Block Values are small integer slots that you can attach to individual blocks in your world. Think of them as lightweight data containers for gameplay state, letting you track per-block properties without the overhead of full actor spawning.

## What They Are

Each block can hold a small array of integer values (up to as many slots as you define). These aren't mesh colors or physics properties, they're purely data: hit points, damage state, faction ownership, age counters, or any gameplay integer you need to track per block. The system is designed to be memory-efficient and persist seamlessly with your save data.

## Common Use Cases

- **Block HP**: Track damage and destruction
- **Faction/Ownership**: Mark blocks claimed by teams or factions
- **Damage State**: Visual hints about durability (pristine, cracked, heavily damaged)
- **Block Age**: Time-in-world for decay or aging mechanics
- **Custom Flags**: Any gameplay state that fits in an integer

## Configuration

Custom Block Values are configured through the **Custom Feature Defaults** array on the [World Section, General group](WorldGen-Config-Window#general) of the WorldGen Config Window.

1. Open the [WorldGen Config Window](WorldGen-Config-Window) and select your WorldGenDef.
2. Pick **World** in the left tree, scroll to **General**.
3. Find **Custom Feature Defaults**, an integer array.
4. Set the array length to the number of custom slots you need (for example, 3 slots per block).
5. Fill each slot with its default value (the value a fresh block starts with).

The array length defines how many custom slots each block carries. When a block holds the default value for a slot, it is compressed out of the save file: a sensible default (for example, 100 for "HP") keeps save files small until the player actually modifies that slot. Explicitly writing the default back to a block clears the slot again.

> **Changing the array length invalidates existing custom save data.** Set the slot count once at the start of the project and leave it alone. Adding or removing slots later forces a full re-save of every block in the world.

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
Set one value across multiple blocks. Arrays must be parallel, execution blocks the calling thread until all writes commit.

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

If you need to query current values, use the read functions from [Terraforming](Terraforming): **Get Block Value By Block World Pos** with the value type set to **CustomData** reads a single slot back, and the batch variants cover larger regions.

## Availability

Custom Block Values are available on `AChunkWorldBase` and all classes derived from it. They are **not** available on `AChunkWorldCore` alone, you need at least the Base variant to use them.

![TODO: Visual example showing a typical HP-tracking setup with a damage indicator driven by a custom value.]()

## Where to go next

- **The compression and save-side details**: [Save and Cache System](Save-and-Cache-System).
- **The defaults that drive compression, edited visually**: [WorldGen Config Window, World Section General group](WorldGen-Config-Window#general).
- **Read and write blocks alongside their custom values**: [Terraforming](Terraforming).
- **The actor that hosts the API**: [World Generator](World-Generator).
- **Carry custom values through fragmentation**: [Fragmentation, Transfer Custom Values](Fragmentation#calling-it-from-blueprint).
