# Height Maps

A **Height Map** is an asset that holds a field of values on the block grid: baked once, then read instead of computed. It replaces the cost of evaluating a noise graph with the cost of a memory read, and it is how you get hand-drawn terrain, an imported landscape, or a continent shape you painted outside Unreal into the generator.

It also freezes the field. A map no longer changes when the graph that made it changes, which is exactly what you want for a landmass you have finished designing and exactly what you do not want for something you are still iterating on.

<p><img width="420" alt="What a bake leaves in the Content Browser: the Height Map asset HM_Island and beside it its source texture HM_Island_Source" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/height-map-pair.png" /></p>

**The stored value comes out unchanged.** A cell holding 1000 makes the field read 1000 wherever that cell lands, with no world scale, no height fitting, and no density formula in between. Shape it in the graph if you want something else: put a `Gradient` against it to turn a map into a mountain, `Add` it to a noise to displace one, `Multiply` to mask.

---

## Two ways to use one

| Form | What it is | When |
|---|---|---|
| **`HeightMap` node in a Blueprint** | One node alongside the rest of the graph, see [Blueprint Noise Editor](Blueprint-Noise-Editor#basic-generators-10) | The map takes work out of a graph that still does other things |
| **Lane on a noise field** | The map sits under the field and replaces or folds into the noise beside it | Nothing else is needed on that slot, a bubble mask, a drawn continent |

<p><img width="520" alt="The HeightMap node of the Blueprint Noise Editor with its map pin" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/height-map-node.png" /></p>

### The lane

Every noise field in the [WorldGen Config Window](WorldGen-Config-Window) has a second, hidden row. Open it from the field's own **▾** menu with **Add height map**.

| Control | What it does |
|---|---|
| **Height Map** | The map read on this slot. |
| *(combine mode)* | How the map folds into the noise beside it: **Add**, **Multiply**, **Min** or **Max**. |

<p><img width="644" alt="The field menu of a noise field with its last entry marked: Add height map" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/field-menu-add-height-map.png" /></p>

<p><img width="614" alt="A noise field with its height map lane open: below the noise row, the Height Map picker and the combine mode" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/height-map-lane.png" /></p>

**With nothing else on the slot the map drives it alone**, whatever the mode says. Multiply against nothing has no defensible neutral value, so none is invented.

### A graph with a height map is a Blueprint, and only a Blueprint

FastNoise2's encoded string has no member type that can hold an asset reference, so a `HeightMap` node in a string keeps its tiling and loses **which map** it reads. The noise field refuses such a string and points at *Create Noise Blueprint* instead.

[`.fnoise` text](Noise-Text-Format#heightmap-is-the-one-node-the-grammar-had-to-extend) does carry the asset path, so a graph can still be designed as text and handed over, and pasting one builds a Blueprint. If the map it names is not in the project, the Blueprint is still built and still saves, with the map pin empty. Starting a world from it is then refused, by name, in the log. Nothing is substituted: a world built around a missing map is a *different* world, not an obviously broken one.

---

## Where a bake is started

A map is made by baking a graph. There are three routes, and the only real difference between them is what they can work out for themselves.

| Route | How to get there | What it works out for itself |
|---|---|---|
| **[Height Map Bake tool](Editor-Modes#height-map-bake)** | The level editor's Mode selector, **ChunkWorld Tools**, then the tool buttons at the top of the panel | The region, marked on the chunk grid with `Ctrl + LMB` / `Ctrl + RMB`, plus *Base Block Size*, *Noise Scale* and the *Seed*, all read off the ChunkWorld in the level |
| **Bake this noise into a Height Map...** | Any noise field's **▾** menu (or right-click in the text box) under *This field* | Nothing. A prompt asks for the region in blocks and for those same three numbers before anything is sampled |
| **[Noise Preview](Noise-Preview#baking-from-the-preview)**, *Bake 2D...* / *Bake 3D...* | The preview window's own buttons | The region is the box you were already looking at, and the constants are the ones set in the window |

<p><img width="290" alt="The Mode selector of the level editor opened, with ChunkWorld Tools marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/mode-selector.png" /></p>

<p><img width="644" alt="The field menu of a noise field with the entry Bake this noise into a Height Map marked, in the group This Field" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/field-menu-bake.png" /></p>

Those numbers are what make a map land on the blocks it was taken from, so **with a ChunkWorld in the level, use the editor tool.** The field action exists because a graph usually exists before the world it is meant for does. A map baked against a different block size, noise scale, or seed is not broken, it simply describes a different world and will not line up with this one.

<p><img width="896" alt="The level viewport with the Height Map Bake tool up and a region marked on the chunk grid: the green box is what the bake will sample" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/bake-region-viewport.png" /></p>

Neither route samples the world. Both build their own copy of the graph out of the field, so what a bake stores is reproducible from that field alone.

### The region and the resolution

The region is in blocks. **Blocks Per Texel** is the second number: how many world blocks one cell covers, so 1 is a cell per block and 4 is a quarter of the cells on each axis. Every route shows the resulting cell count and payload size live as the region is edited.

The editor tool also takes the question from the other end: type a **Memory Budget (MB)**, press **Fit**, and it sets the finest *Blocks Per Texel* that stays under it. "This area at this detail" and "this area within this much memory" are the same sum read from opposite ends.

<p><img width="520" alt="The Bake section of the Height Map Bake tool: the cost lines, Blocks Per Texel, and Memory Budget (MB) with the Fit button marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/bake-tool-fit.png" /></p>

**Shape** picks a plane or a volume. *Storage* starts at 16 bit for both and stays where you set it when the shape changes, [Which element type](#which-element-type) says when 8 bit is the better pick.

### Seamless is a request, not a promise

*Seamless U/V* walks a torus through a 4D field so the last column continues into the first. But a graph with no native 4D path silently ignores the fourth coordinate, and FastNoise2 offers no way to ask whether it has one.

So the bake **measures** the finished tile and reports a seam ratio per axis: the average jump across the wrap edge divided by the average jump between ordinary neighbours. Near 1 means the axis really closed, and an axis above 3 is called out by name, in the tool's panel, in the dialog the field action puts up afterwards, and in the log either way. **A bake that reports no seam warning closed both axes.**

That report arrives on a *successful* bake: the asset exists, it looks finished, and it does not tile. When it happens, either tile only on the axis that closed, or set the other axis's *Outside U* / *Outside V* to **Mirror**, which is seamless by construction at the price of a visible symmetry axis. *Repeat* only makes the map repeat, whether the repeat is invisible was decided at bake time.

<p><img width="582" alt="A tile that did not close, laid out 2 x 2 as the two Outside modes continue it. With Repeat the tile stands beside itself and the jump at the edges shows as a seam through the middle. With Mirror every second tile is flipped, the edges match, and the price is the symmetry around the middle. The orange ticks mark where the tiles meet" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/repeat-and-mirror.jpg" /></p>

### Fixed Value Range decides whether two maps agree

Left off, the cook stores the range it happened to observe. That is the best use of 8 or 16 bits, and the reason the raw cells of two neighbouring maps mean two different things. Turned on, both maps store the *Range Min* and *Range Max* you gave and line up. **As soon as one area is covered by more than one map, this stops being a detail.**

The bake copies the choice onto the asset, where it stays editable. That is not decoration: a map re-cooks whenever its storage type or its texture changes, and one that had forgotten it was baked against a fixed range would quietly re-pack against its own extremes and stop lining up with its neighbours.

---

## The bake configurator

Whichever route starts a bake, the texture and asset settings are asked for on **one shared window** that opens between the source and the save dialog. It is identical everywhere and has one shared memory: what you set for the last bake is what the next one starts from, whichever route opened it.

<p><img width="620" alt="The bake configurator, the window Bake - the texture and the asset: the cost line on top, the group The texture - burned in for good, and the group The Height Map asset - re-cooked and read" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/bake-configurator.png" /></p>

The cost line at the top prices everything live, map bytes, texture bytes, peak while baking, and the codes remaining inside a pixel band, and it carries the refusal when a region cannot be baked as configured.

### The texture, burned in for good

| Control | What it does |
|---|---|
| **Write source texture** | On writes the pair described [below](#a-bake-writes-two-assets): the texture holding the field, and the map cooked from it. Off writes the **map alone**, and the generator reads exactly the same cells either way. What goes with the texture is the file something outside this plugin could open, and with it the route back through **Cook From Texture**. The map itself stays changeable, because every bake freezes its own source into it, see [Recooking without a texture](#recooking-without-a-texture). |
| **Texture format** | The `_Source` texture's pixel format, see [The texture's format](#the-textures-format). Greyed out while *Write source texture* is off. |
| **Fixed Value Range** / **Range Min** / **Range Max** | Off stores the range the bake observes, on stores the pair you give. Stays live without a texture, because it reaches the map's own packing. |
| **Pixel Range From** / **Pixel Range To** | Confines the pixels to a band of the texture's code range, see [The pixel range](#the-pixel-range). Normalised formats only, greyed for float. |
| **Seamless U/V** / **Close W Axis** | The sampling choices that change the sampled values themselves. *Close W Axis* exists only for a volume. |

### The Height Map asset, re-cooked and read

| Control | What it does |
|---|---|
| **Storage** | The map's cell width: 8 bit, 16 bit, or 32 bit float. |
| **Filter**, **Outside U/V/W**, **Outside Value** | The read settings, all changeable on the finished asset without a re-cook. |

---

## A bake writes two assets

The chain is always noise, texture, map. Both land in the folder you pick, named as a pair, `HM_Island` beside `HM_Island_Source`.

<p><img width="896" alt="A bake goes from the noise graph to the source texture to the Height Map asset, and the map is what the generator reads" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/bake-chain.png" /></p>

The **texture** holds the sampled field and is an ordinary texture asset: open it, use it in a material, edit it, replace it, hand it to something outside this plugin. The **map** holds what *cooking* that texture produced: the packed cells, their size, their storage type, and the range that decodes them. The map keeps no second copy of the pixels, so the texture is the one thing there is to edit and nothing can drift out of agreement with it.

The consequences are worth knowing before the first bake:

- **Changing the map's *Storage* or its value range re-cooks it** from the texture when you save the asset, or at once with **Cook From Texture**. No re-bake, no graph, no world. Until then *Settings Advice* reports the map as out of date, and a slot does not start a world on it. A map baked without a texture is brought up to date with **Recook From Noise**, from the [source frozen inside it](#recooking-without-a-texture).
- **Replacing *Source Texture* re-cooks it too**, which is how a field authored or retouched outside Unreal becomes terrain.
- **Renaming or moving either asset costs nothing.** The map holds a reference to its texture, not a location.
- **Editing the texture in place does NOT re-cook the map.** The map records which pixels it was cooked from, so it notices and says so in *Settings Advice*. It is a note, not a refusal: the cells it holds are the field as it was before that edit, and they sample perfectly. Press **Cook From Texture** to catch up.
- **A map separated from its texture still re-cooks**, from the bake source frozen inside it, and a build that carries the texture output can even build the texture back. Only a map from a bake older than that frozen source is stuck with the storage type and range it has. Starting a world is not refused in either case.
- **A packaged game never loads the texture.** The map reads its own cells. The exception is a map built *while the game runs*, see [Cooking while the game runs](#cooking-while-the-game-runs).

---

## Recooking without a texture

Every bake freezes its own source into the map it writes: the noise graph in its encoded form, and the recipe that goes with it, the region that was sampled, the world constants it was sampled against, the seamlessness that was asked for, and the texture arithmetic. That frozen copy is what keeps a map without a texture from being a dead end.

Two buttons sit under **Bake Source** on the asset.

**Recook From Noise** samples the frozen graph again and re-packs it under the map's *current* storage settings. It is the transformation the texture route offers, for maps that never had a texture. Pick a different *Storage*, or a different value range, press it, and the same field arrives packed the new way, with no world running and no graph opened. On a map that carries no frozen source it refuses loudly and changes nothing.

**Regenerate Texture** builds the `_Source` texture back from the same recipe, including one that was deleted, and re-couples the map to it. It needs the build that carries the texture output, and names it when it is missing rather than failing quietly. That is useful well beyond the textureless case, because a texture deleted by accident is no longer the loss it used to be.

*Dimensionality* is the one cook setting a recook will not follow. The frozen region describes the shape that was sampled, a plane or a volume, so turning a plane into a volume is a new bake rather than a re-pack, and the button says so instead of writing cells that do not match the stamp above them.

<p><img width="620" alt="Details panel of a Height Map baked without a texture: the Bake Source category with Recook From Noise and Regenerate Texture on top, Source Texture empty, Settings Advice at the bottom" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/details-bake-source.png" /></p>

### Two kinds of map carry no frozen source

- **Maps baked before this existed.** They say so in *Settings Advice* and behave the way maps always did: complete, perfectly samplable, and fixed at the storage type and range they hold. Bake them again to change either.
- **Bakes whose graph reads a height map itself.** For these the bake itself succeeds, but no source is frozen into the map, on purpose. The encoded form cannot carry a reference to another map, so a frozen copy would rebuild a *different* field, and a later recook would overwrite good cells with it. Carrying no source is a limitation. Carrying a wrong one would be data loss.

---

## The asset in the Details panel

A Height Map is cooked from a texture, so a few of its rows are inputs to that cook rather than descriptions of it.

| Row | What it does |
|---|---|
| **Source Texture** | The texture this map's cells are cooked from. Replace it and the map re-cooks. Any ordinary authored format is read: float pixels as the values themselves, integer pixels (gray or color, always the R channel, never a gamma curve) as 0..1 unless a bake stamped the real range onto the texture. So a heightmap painted outside and imported as 16-bit gray works directly, with *Value Factor* and *Value Offset* to rescale it. |
| **Cook From Texture** | The button that cooks it again. Needed after editing the texture in place. |
| **Recook From Noise** / **Regenerate Texture** | The two buttons under **Bake Source**, see [Recooking without a texture](#recooking-without-a-texture). The first re-packs the frozen field under the current cook settings, the second builds the `_Source` texture back. |
| **Baked Noise Encoded** / **Baked Recipe** | Read-only, the frozen source itself: the graph as an encoded string, and everything the bake read besides it. Both are what the two buttons above work from. |
| **Dimensionality** / **Element** | Plane or volume (*Shape* in the bake tool), and 8 / 16 / 32-bit cells (*Storage* in the bake tool). Both are **cook** settings: change either and the map re-packs itself from the same texture the next time it is saved. A plane is cooked from a Texture 2D and a volume from a Volume Texture. |
| **Fixed Value Range** / **Fixed Range Min** / **Fixed Range Max** | The range the raw cells are packed against, instead of the one the texture happens to cover. Also a cook setting, and the one that decides whether two neighbouring maps line up. |
| **Size**, **Stored Min / Max**, **Payload Hash**, **Cooked Inputs Hash**, **Cooked Texture Id** | Read-only results of the last cook. *Cooked Inputs Hash* records the cook **settings** the cells were packed for, *Cooked Texture Id* records the **pixels** they came from, which is why a moved or renamed texture changes neither. |
| **Settings Advice** | Says in words what is wrong, or that nothing is. Four things end up here: cells that no longer match the cook settings above them (the one that refuses to start a generator until the map is cooked again), a texture that now holds different pixels than the map was cooked from (a note, the map is simply one edit behind), a texture that is no longer in the project at all (also a note, and one that names **Regenerate Texture** when the map can build it back), and a map baked without a texture in the first place, which is a finished map and says so, pointing at **Recook From Noise** when it carries a frozen source and saying plainly that it does not when it predates one. |

<p><img width="620" alt="The whole Details panel of a Height Map asset" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/height-map-details.png" /></p>

Everything else on the asset, origin block, blocks per texel, tiling, filtering, *Value Factor*, *Value Offset* and *Invert*, is applied when the map is **read**, so changing it costs nothing and never re-cooks anything.

---

## Which element type

One pixel is usually one metre, so the numbers that matter are heights.

| Type | Resolution over ±1000 blocks | 2048² map | 256³ volume | Use for |
|---|---|---|---|---|
| **16 bit** | 0.03 blocks | 8 MB | 32 MB | **2D maps that carry height**, the default |
| **8 bit** | 7.8 blocks | 4 MB | 16 MB | **3D detail, tunnels, bubble masks** |
| 32 bit float | exact | 16 MB | 64 MB | Only when fidelity is the point |

16-bit over a known range is about **16× finer than a 16-bit float** would be at a magnitude of 1000, because a fixed range beats an exponent.

**This is not a choice you are stuck with.** *Storage* is an ordinary editable setting on the asset: change it and the map re-cooks, from its texture or from the [noise frozen into it](#recooking-without-a-texture), so 16 bit can become 8 bit, or the other way round, without going near the graph.

---

## The texture's format

*Storage* decides what the **map** holds. **Texture format** decides what the `_Source` **texture** holds, and the texture is the half of a bake that anything outside this plugin can read: another engine, an image tool, UE's own Landscape.

| Format | Bytes per cell | What it is for |
|---|---|---|
| **32 bit float (exact)** | 4 | The default: exact values, the only lossless choice. Unreal exports a float texture only as EXR (2D) or DDS (volume), which few tools ingest, and at 4 bytes a cell a 512³ volume is already a 512 MB texture. |
| **16 bit float** | 2 | Half the memory at about three decimal digits. The bake refuses loudly if the field exceeds ±65504 rather than writing infinities. |
| **16 bit gray (normalised)** | 2 | **The interchange format**, what UE's Landscape and most external tools import as a heightmap (16-bit grayscale PNG). |
| **8 bit gray (normalised)** | 1 | 256 steps, opens anywhere. |
| **8 bit color (normalised)** | 4 | For tools that refuse grayscale, the value is replicated into R, G and B. |

**Normalised means the pixels are codes, not values.** Code 0 stands for the field's minimum and the top code for its maximum, the *Fixed Value Range* if one was set. The bake stamps that range onto the texture itself as asset metadata and writes it into the map's *Bake Notes*, so a later re-cook decodes the same values forever and a human opening the file outside knows what 0 meant.

**A normalised bake reshapes the data itself, honestly.** The sampled values are pushed through the chosen format *before* the map is packed, so map and texture hold exactly the same numbers, quantisation included. The precision is paid once, at bake time, and never drifts silently afterwards.

**The values are the noise, not heights.** A cell is the graph's signed output at that block, and the generator builds rock where it reads ≤ 0 and air above. A 16-bit gray export of a 2D graph *authored as a heightfield* is therefore a heightmap any tool can use directly. A slice through 3D density terrain is not: its surface is the zero crossing of the summed field, and no per-cell rescale turns a density slice into surface heights.

### The pixel range

**Pixel Range From/To** confines the pixels to a band of a normalised format's code range. `0.25..0.75` on 16-bit gray puts every pixel between codes 16384 and 49151 and leaves the rest deliberately empty.

That is what an export needs when the importing side cannot be told where the data should sit. **UE's Landscape** puts its zero plane at the middle code (0x8000) and offers no way to shift it at import, and sculpting after import needs headroom the import would otherwise not have.

The recipe: bake 16-bit gray with a *Fixed Value Range* symmetric around your sea level and a pixel band symmetric around 0.5. The terrain then imports sitting on Landscape's own zero, with the space above and below the band free for sculpting. The values themselves do not change, the map still reads the same numbers, the stamped range simply widens so the occupied band decodes to exactly the values that were sampled. The band costs precision only in proportion to what was given away, half the range still keeps 15 of 16 bits.

<p><img width="896" alt="A 16 bit code range with the pixels confined to the band from 0.25 to 0.75, Landscape's zero plane in the middle and sculpting headroom on both sides" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Height-Maps/pixel-range.png" /></p>

A band on a float format is refused loudly, float pixels carry the values themselves so there is no code range to give a part of.

---

## Cooking while the game runs

A map built at runtime, through **Set Source Texture And Cook** in Blueprint or the same call in C++, has no cooked cells and is handed a texture instead. It works, and it is the one situation in which a packaged game reads a texture at all, but the texture has to be one whose pixels are *reachable* from a running game. There are exactly two kinds:

| The texture | Reachable because | What to set |
|---|---|---|
| One the game made itself, for example `UTexture2D::CreateTransient` | Its pixels are still in memory, in `PF_R32_FLOAT`, and nothing has released them | Create it in `PF_R32_FLOAT` |
| A shipped texture asset with **Availability = CPU** | The cooker keeps an unaltered copy of its pixels beside the asset for game code | *Availability* to **CPU** on the texture, then re-save |

An ordinary shipped texture is **not** a third kind. Its pixels go to the GPU and the copy that fed them is released as soon as it has been uploaded. Asking a map to cook from one at runtime is refused by name in the log, with the two rows above spelled out, and the map keeps whatever cells it had.

**Availability = CPU costs the texture its GPU side**, Unreal replaces it with a tiny placeholder, so turn it on for the textures a game genuinely re-cooks from and not for every map. Maps baked in the editor need none of this, their cells are already in the asset, which is the whole point of baking one.

---

## What it costs

Measured on the shipped build, per sample, against a 3-octave FBm on the same grid:

| Mode | ns/sample |
|---|---|
| 2D, Nearest | 1.7 |
| 2D, Linear | 2.9 |
| 3D, Nearest, 8 bit | 2.0 |
| 3D, Linear | 6.1 |
| *(reference)* FBm, 3 octaves | 7.4 to 13.3 |

A 2D map never samples the axis its plane leaves out, so it costs 4 taps under Linear rather than 8, and `Nearest` is one memory read. The gain is largest exactly where a graph is asked per cell, a *Noise Filter* on an instruction, which is the most expensive way to ask a graph anything.

**The texture is a second file on disk.** At the default 32-bit float it carries 4 bytes per cell whatever the map stores, 16 MB for the 2048² above and 64 MB for the 256³, and the normalised formats halve or quarter that. Both assets ship. If a map is finished and its field will never be re-cut, the texture can be moved out of the cooked content, and the map goes on working, still able to [re-cook from the noise frozen into it](#recooking-without-a-texture).

---

## Five things that surprise people

- **A bake writes two assets, and deleting one of them matters less than it used to.** Delete the texture and the map keeps working, still re-cooks from the [source frozen inside it](#recooking-without-a-texture), and can even build the texture back. Delete the map and the texture is still a perfectly good texture.
- **Editing the texture in place does not re-cook the map by itself.** The map remembers the pixels it was cooked from, so after a re-import or an edit *Settings Advice* says that it is out of date, but it keeps its old cells until you press **Cook From Texture**.
- **A baked map has the seed and the frequency baked into it.** Change the world seed afterwards and the noise around the map moves while the map does not.
- **Tiling is two separate things.** *Repeat* at sample time makes the map repeat. Whether the last column actually continues into the first was decided when it was baked.
- **Seamless cannot be promised, only measured.** See [Seamless is a request, not a promise](#seamless-is-a-request-not-a-promise) for how to read the seam ratio the bake reports.

---

## Where to go next

- **The editor tool that bakes with a world's own numbers**: [Editor Modes, Height Map Bake](Editor-Modes#height-map-bake).
- **The node that reads a map inside a graph**: [Blueprint Noise Editor](Blueprint-Noise-Editor#basic-generators-10).
- **Handing a graph that uses a map to someone else**: [Noise Text Format](Noise-Text-Format#heightmap-is-the-one-node-the-grammar-had-to-extend).
- **Looking at a field before you freeze it**: [Noise Preview](Noise-Preview).
- **Where a map plugs into a world**: [WorldGen Config Window](WorldGen-Config-Window#shaping) for the global slots, [Biome Configurations](Biome-Configurations) for the per-biome ones.
