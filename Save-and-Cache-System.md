# Save and Cache System

The plugin keeps two separate kinds of disk-backed data: a **Cache** and a **Save**. They look similar at first, both write chunks to disk so the world doesn't have to be regenerated from scratch, but they exist for very different reasons, and treating them differently is what keeps your worlds fast *and* persistent.

This page explains the difference, walks through the settings, and shows the workflow for repairing saves after you rename or reorder assets.

## Why two systems?

The cache holds **noise output**: terrain, biomes, materials, meshes, everything the generator computes from the seed and the [WorldGenDef configuration](WorldGen-Config-Window). It is **deterministic**: with the same seed and the same definition, the cache contents could always be regenerated. The cache is therefore a pure speed-up, and **deleting it is always safe**: the generator will just rebuild what it needs the next time the player walks past.

The save holds **player edits**: every block you terraformed, every mesh you placed, every custom value you set on a block. None of that can be regenerated, because it's not in the definition, it's in the player's history. Deleting a save means losing player work.

So the cache is throwaway, the save is precious. The two systems use different folders, different file formats, and different lifecycles, so we never accidentally lose a save while clearing a cache.

---

# Cache System

The cache stores chunk data the generator has already computed, indexed by the seed and the chunk grid position. When the player walks back into an area, the generator reads the cache instead of running noise, that can be an order-of-magnitude speed-up.

## How it works

Cache data lives in two places: an in-memory layer for hot chunks, and an on-disk layer for everything else. When a chunk leaves the in-memory layer (because the LRU evicted it under memory pressure), it gets written to disk. When the chunk is needed again, the generator reads from disk and brings it back into memory. The two layers share the same on-disk format, so warming the cache once and replaying many sessions over it is the typical pattern.

A separate **file pre-generation** pipeline runs ahead of the player on its own thread pool, writing chunk files to disk before the player arrives. See **Max File Tasks** in [Performance Tuning](Performance-Tuning) for the related thread settings.

The pipeline prioritizes what the player is about to need: when a chunk becomes visible with content, its finer-detail child batches jump the queue ahead of the generic frontier expansion, so templates and details are ready before those chunks have to render. [Max File Seed Requests Per Call](World-Generator#chunk-world-threads) caps how many of these proactive requests run at once, and `0` turns proactive pregeneration off entirely.

## Cache settings

These all live on the [World Generator](World-Generator) actor.

### Use Cache

The master switch. Default **on**. With it off, every chunk is regenerated on demand, useful only when you are debugging the generation pipeline and want to be certain noise actually runs. In all other cases, leave it on.

### Max Cache Mem Use

How much cache data is allowed to live in RAM at any time, in MiB. Default **1024**. When the in-memory cache grows past this, the oldest unreferenced entries are evicted to disk. Raise this on memory-rich platforms, lower it on memory-starved targets.

### Cache Target

The folder where on-disk cache files live. A few patterns work well:

- **Per-seed subfolders.** Make Cache Target something like `Saved/ChunkCache/Seed_123456/`. This way, deleting a seed's folder wipes only that world's cache.
- **Project-relative paths.** On shipping builds, put this under `FPaths::ProjectSavedDir()`: never inside the cook, where it would be read-only.

If you leave Cache Target empty, the generator uses its default location.

### Cache Arena Size

The pool-allocator arena that backs cache I/O buffers. Default **128 MiB**. Larger arenas mean fewer global allocations during bursty cache I/O. Most projects never need to touch this.

> *In the Details Panel this lives under the **Chunk World Memory** category, alongside Save Arena Size and Custom Data Arena Size.*

### Save Arena Size

The pool-allocator arena that backs the in-memory save buffers (the structures that hold pending save data before it is written to disk). Default **1 MiB**. Pool allocators are faster than ad-hoc allocations for the bursty allocation patterns of save I/O. Raise it if you terraform huge volumes in a single frame and see save-related stalls or allocator failures, the default is enough for typical per-block edits.

### Chunk Cache File Size

The grid size of each on-disk cache file, in chunks per axis. Default **8**, minimum 4, maximum 64. A 3D generator stores `FileSize^3` chunks per file (so the default 8 = 512 chunks per file). 2D generators store `FileSize^2`. The file pre-generation pipeline batches `FileSize / 2` chunks per axis at a time.

Set this through the [World Section, General group](WorldGen-Config-Window#general) of the WorldGen Config Window. Leaving it at the default is nearly always correct. Raise it only if you have unusually small chunks and too many disk files, lower it if you have unusually large chunks and file I/O latency matters.

> **Changing this invalidates existing cache and save data.** Set it once at the start of the project and leave it alone afterwards.

---

# Save System

The save stores player edits, every block you terraformed, every mesh you placed, every custom value attached to a block. Saves are persistent across sessions and portable between machines: copy the save folder to another computer and the same world reappears (provided the same plugin version and WorldGenDef are in use).

Behind the scenes, saves use the same disk format as the cache, but they live in a separate folder, and eviction treats them more carefully than the caches. **Max Save Mem Use** (default `1024` MiB) caps how much RAM loaded save data may hold, custom values and cached polygon blobs included. When the cap is reached, the oldest unreferenced save files are written to disk and unloaded, nothing is lost, re-reading them later is a plain file load. The cap only acts when **Auto Save** is on: without it the cleanup pass skips the save managers by design, so nothing is ever unloaded behind your back while manual saving is your responsibility. Saves also carry an extra file, the asset mapping, that records which material indices and mesh indices map to which assets. The mapping is what lets the save survive when you rename or reorder assets in the project.

## Save settings

### Save Target

The folder where save files live. Treat this exactly like Cache Target: under `FPaths::ProjectSavedDir()`, per-slot subfolders if your game has save slots, and **never** nested inside Cache Target, otherwise wiping the cache would also nuke the saves.

### Auto Save

Default **on**. Modified chunks are flushed to disk on a background cadence so memory can be reclaimed as chunks leave range.

Turn it off only if you want to buffer all changes until the player explicitly saves. The trade-off: with Auto Save off, modified chunks stay in RAM forever until you either save manually or unload the world. Watch your memory use.

### Custom Data Arena Size

Default **1 MiB**. The arena for the per-block custom integer data you attach via the terraforming API (block age, damage state, faction ownership, that kind of thing). The default is small because custom data is heavily compressed: blocks at their default value consume no arena space at all.

Raise this only if your game uses custom data densely.

---

# Poly Cache

Generating a chunk has two expensive halves: evaluating the noise (which the [cache](#cache-system) skips on revisits) and turning the block data into polygons. The Poly Cache covers the second half. It memoizes each chunk's finished polygon output (terrain mesh sections, collision data, and the deterministic mesh-instance transforms) alongside the save data, so revisiting a chunk skips the polygon rebuild entirely and the chunk goes straight from disk to screen.

The **Poly Cache Enabled** toggle on the [World Generator](World-Generator#chunk-world-cache) actor is on by default. The trade is a few KB per chunk of extra disk and RAM in exchange for a major CPU reduction whenever the player revisits terrain. You can toggle it at runtime, when off, the generator simply recomputes polygons on every visit and neither reads nor writes the stored data.

Why is there no cleanup button for it? The stored polygons invalidate themselves automatically whenever they could no longer match the world: when the world configuration changes, and when the chunk or one of its 27 neighbors is edited. You never have to clear it by hand.

---

# Cache and save management from Blueprint

A handful of Blueprint-callable functions on the [World Generator](World-Generator) actor cover the common cache and save operations.

## Cache management

- **`Delete Cache`**: Deletes every file inside the Cache Target folder. Saves are untouched. The generator must be stopped before calling this, otherwise cache files may be in use. Useful for forcing full regeneration during debugging or after a noise modification that invalidates existing cache.
- **`Open Cache Folder`**: Opens the Cache Target in the host OS's file browser. Editor convenience for manual inspection.

## Save management

- **`Manual Save`**: Flush all pending edits to disk immediately. **Blocks the game thread** until the write completes, acceptable at the end of a scene, before a quit, or after large terraforming operations, but do not call this every frame.
- **`Delete Save`**: Erase all save files. Player edits are lost. The in-memory RAM cache remains, so if the generator is currently running, terraformed changes still exist in memory and will be rewritten on next save. For a clean wipe, stop the generator first.
- **`Open Save Folder`**: Opens the Save Target in the file browser.
- **`Discover Saved Chunks`**: Scan the Save Target folder and queue every saved chunk for loading. Useful at game start when the player is reentering a world they previously saved.
- **`Delete Folder`**: Static helper to delete an arbitrary folder path. Use this for custom save/slot management where you have folders not covered by Cache Target or Save Target.

For multiplayer, the server is authoritative for saves. Clients receive their authority's view through the [Networking](Networking-and-Multiplayer) layer, not from their own local saves.

---

# Custom block values

Each block can carry a small array of custom integer values, block HP, damage state, ownership, anything you want associated with the block beyond its material and mesh.

Three Blueprint-callable setters cover the common patterns:

- **`Set Block Custom Value By Block World Pos`**: set one value on one block.
- **`Set Block Custom Values By Block World Pos`**: set the whole array on one block.
- **`Set Block Custom Values By Block World Pos Async`**: same, but fire-and-forget.

Custom values are saved with the rest of the block data, but with a twist: blocks that still hold the **default value** (configured in the [Custom Feature Defaults array](Custom-Block-Values#configuration) on the [World Section, General group](WorldGen-Config-Window#general)) are compressed out of the save entirely. Choose sensible defaults, for example, `100` for "block HP", and your save files stay small until the player actually starts modifying.

Custom values survive LOD swaps and persist across sessions exactly like terraformed blocks.

![TODO: Custom block values shown in a debug HUD next to a block, illustrating how a "block HP" custom value drives a damage indicator.]()

---

# Save Repair after asset renames

This is the part where save files can go wrong. Saves don't store asset paths, they store **indices** into the material list, mesh list, and biome list. So if you rename a material asset, or reorder the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list), the indices in your save files no longer point at the right things.

The mapping file (a JSON next to the save data) is what makes recovery possible. It records the asset paths that each index pointed at when the save was written. If you change the project's asset layout afterward, the plugin gives you Blueprint-callable repair functions to validate and remap the indices, but it does not auto-repair. The choice of how to translate old indices to new ones is project-specific (replacing a material with a different one, merging two materials into one, dropping orphans), so you wire the repair into your own save-load flow and decide the policy yourself.

## Repair workflow

A typical repair after, say, renaming a material:

1. Stop the generator. Save repair cannot run while the generator is active.
2. Call **`Validate Save Mapping`**. This compares the mapping file against the current WorldGenDef. The result tells you which indices are still valid, which are stale, and which assets are missing.
3. If everything still resolves: call **`Write Save Mapping`** to update the mapping file with the current asset layout, and you're done.
4. If indices need to move (you reordered the material list, for example): call **`Remap Save Indices`**: this rewrites every block's index in the save files according to the new layout.
5. If assets are outright missing: the validation report tells you which ones. Either restore the assets, or accept that those blocks will be set to a placeholder material on next load.

The two helper functions **`Read Save Material Mapping`** and **`Write Save Material Mapping`** let you inspect or update the mapping file directly from Blueprint without going through the full validation cycle. Useful when you know exactly what you want to change and don't need a diff.

## Prevention

The cleanest way to avoid repair work is to **pin the asset list early**. Add every material you plan to use to the [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) before you start saving, the list is [authoritative](Multi-Material-and-Seamless-Material-Blending#every-material-belongs-in-the-list) anyway. Then every material has a stable index from the start, and renames do not shift the layout.

For meshes, the equivalent is the [Meshes list](Instanced-Static-Mesh-Support#world-mesh-entry-properties) on the Resources section, same idea, same protection.

---

# Common patterns

## Per-seed cache folders

If your game has multiple seeds (different difficulty modes, daily seeds, multiplayer worlds), give each seed its own Cache Target subfolder. This keeps the worlds independent, and you can cleanup-script-delete an obsolete seed's cache without touching the others.

## Manual save on checkpoint

For games with explicit checkpoints (save points, level transitions), turn *Auto Save* off and call **`Manual Save`** when the checkpoint triggers. You get a single, atomic snapshot, useful for cloud sync or save-game-validation systems.

## Save slots

To support multiple save files: use a different Save Target folder per slot, set the path before calling **`Start Gen`**. Switching slots means stopping the generator, changing the Save Target, and starting again.

## Read-only cache distribution

Ship a pre-warmed cache folder with your build. On first startup, the player has terrain ready instantly. Mark the folder read-only and the generator will treat it as a source-of-truth, new chunks never overwrite the bundled data.

---

## Where to go next

- **The actor that owns these settings**: [World Generator](World-Generator), every cache and save property lives here.
- **The asset list these saves depend on**: [Multi-Material, Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list) and why [every material belongs in it](Multi-Material-and-Seamless-Material-Blending#every-material-belongs-in-the-list).
- **Block edits that the save records**: [Terraforming](Terraforming), the read/write API.
- **Custom per-block integer data and its compression**: [Custom Block Values](Custom-Block-Values).
- **Multiplayer save authority**: [Networking and Multiplayer](Networking-and-Multiplayer), server-side saves, client-side replication.
- **Cache memory and thread tuning**: [Performance Tuning](Performance-Tuning).
- **Cache file size in the visual editor**: [WorldGen Config Window, World Section General group](WorldGen-Config-Window#general).
- **Common save-related questions**: [Frequently Asked Questions](Frequently-Asked-Questions).
