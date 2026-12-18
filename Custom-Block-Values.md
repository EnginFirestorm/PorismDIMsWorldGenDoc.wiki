# Custom Block Values

Custom Block Values are small integer slots that you can attach to individual blocks in your world. Think of them as lightweight data containers for gameplay state, letting you track per-block properties without the overhead of full actor spawning.

## What They Are

Each block can hold a small array of integer values, one per slot you define. These aren't mesh colors or physics properties, they're purely data: hit points, damage state, faction ownership, age counters, or any gameplay integer you need to track per block. The system is designed to be memory-efficient and persist seamlessly with your save data.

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
3. Find **Custom Feature Defaults** and press **+ Add** once for every custom slot you need (for example three times for 3 slots per block).
4. Fill each slot with its default value (the value a fresh block starts with).

<p><img width="896" alt="The World page of the WorldGen Config Window with the Custom Feature Defaults row marked in the General section" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Custom-Block-Values/custom-feature-defaults.png" /></p>

The array length defines how many custom slots each block carries. When a block holds the default value for a slot, it is compressed out of the save file: a sensible default (for example, 100 for "HP") keeps save files small until the player actually modifies that slot. Explicitly writing the default back to a block clears the slot again.

> **Plan the slots before players have saves.** Every slot stores its values in a folder of its own inside the Save Target, named after the slot's position in the array. Adding a slot at the end is safe. Removing a slot or changing the order makes the slots after it read each other's data. Changing a slot's default changes every block that was never written, because those blocks hold no value on disk.

## API

Three functions let you set custom values. In Blueprint they are three nodes on the ChunkWorld actor, and **Custom Number Index** on each of them is the slot you write to:

<p><img width="640" alt="The three Blueprint nodes that write a custom value: one block, a batch that returns when it is done, and a batch that runs in the background" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Custom-Block-Values/set-custom-value-nodes.png" /></p>

### Single Block (Synchronous)
```
SetBlockCustomValueByBlockWorldPos(FIntVector blockWorldPos, int customNumberData, int customNumberIndex)
```
Set one value on one block. Slot index defaults to 0.

### Batch Synchronous
```
SetBlockCustomValuesByBlockWorldPos(TArray<FIntVector> arrBlockWorldPos, TArray<int> arrCustomNumberData, int customNumberIndex)
```
Set one slot on many blocks at once. The two arrays belong together entry by entry (same length, same order): one value per position. Execution blocks the calling thread until all writes commit.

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

If you need to query current values, use the read functions from [Terraforming](Terraforming): **Get Block Value By Block World Pos** with **Ressource Type** set to **CustomData** reads a single slot back, **Custom Data Index** picks the slot, and the batch variants cover larger regions.

<p><img width="640" alt="The Get Block Value By Block World Pos node with Ressource Type and Custom Data Index" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Custom-Block-Values/get-block-value-node.png" /></p>

## Availability

Custom Block Values are available on `AChunkWorldBase` and all classes derived from it. They are **not** available on `AChunkWorldCore` alone, you need at least the Base variant to use them. That includes [fragments](Fragmentation): a fragment spawned as plain Chunk World Core loses the custom values of its blocks.

A typical use is block hit points: slot 0 holds the HP of a block, every hit subtracts from it, and at zero the block is removed.

<p><img width="896" alt="Block hit points in custom slot 0: the graph reads the slot with Get Block Value By Block World Pos set to CustomData, subtracts 25, and a Branch either removes the block with Set Block Value By Block World Pos and Get Empty Material or writes the rest back with Set Block Custom Value By Block World Pos" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Custom-Block-Values/hp-graph.png" /></p>

## Where to go next

- **The compression and save-side details**: [Save and Cache System](Save-and-Cache-System).
- **The defaults that drive compression, edited visually**: [WorldGen Config Window, World Section General group](WorldGen-Config-Window#general).
- **Read and write blocks alongside their custom values**: [Terraforming](Terraforming).
- **The actor that hosts the API**: [World Generator](World-Generator).
- **Carry custom values through fragmentation**: [Fragmentation, Transfer Custom Values](Fragmentation#calling-it-from-blueprint).
