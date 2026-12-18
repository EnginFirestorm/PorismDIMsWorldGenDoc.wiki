# LOD and View Range Configuration

The generator stacks the world in multiple LOD layers: the layer the player walks on is the finest, with full detail and all the features (collision, shadows, mesh instances, multi-material). The layers above it get progressively coarser, smaller polygon budgets, fewer features, but a wider footprint, so they fill the horizon without dragging frame time down. You set how many layers exist, what each layer renders, and how far each one streams.

This page covers everything that defines a layer: the global voxel geometry on which all layers sit, the per-layer block shape and view range, the LOD stack pattern, and the per-layer feature switches. Rendering features that have their own home pages, [collisions](Collisions#per-lod-collision-settings), [multi-material rendering](Multi-Material-and-Seamless-Material-Blending#per-lod-activation), [transparency](Multi-Material-and-Seamless-Material-Blending#transparency-per-lod), [instanced meshes](Instanced-Static-Mesh-Support), and [performance trade-offs](Performance-Tuning#tuning-by-use-case), get a short anchor here and a deep link to their dedicated page.

# The voxel foundation: global block size and world extent

Two settings on the [World Section](WorldGen-Config-Window#world-section) define the global voxel grid that all LOD layers sit on top of. They are not per-layer, they are global to the WorldGenDef, but the per-layer settings multiply against them so they belong on this page.

## Base Block Size

The size of one block at LOD 0 (the finest layer), measured in Unreal units. It sets the resolution of the world and not its size: a hill that is 20,000 Unreal units wide stays 20,000 units wide whether your base block is 10, 25, 50, or 100, it is only built from more or fewer blocks. The default is 100, which is comfortable for character-scale gameplay, smaller values produce denser, more detailed terrain at higher generation cost.

![WorldGeneratorDefinition2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/world-generator-definition2.png)

![WorldGeneratorDefinitionBaseBlockSize](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/world-generator-definition-base-block-size.png)

> **Changing this invalidates cache and save data.** The world's material distribution depends on it. Pick a value at the start of the project and leave it alone afterwards.

## Chunk Block Size

How many blocks fit into a single chunk on each axis. Default 32 along each axis (a 32x32x32 chunk). Bigger chunks use more memory per chunk but result in fewer chunks overall, so fewer draw calls and fewer streaming decisions. Smaller chunks are cheaper to rebuild when a single block changes (terraforming), so they help on the gameplay layer where edits happen most often.

A few angles to weigh:

- **CPU stack**: each worker thread holds buffers that scale with the chunk's volume, the 27 neighbor block buffers, the vertex grids, and the worst-case vertex buffer. A jump from 32x32x32 to 64x64x64 therefore multiplies per-thread memory roughly seven to eight times. The generator checks the requirement at start and aborts with a popup when the stack is too small, see [Virtual Thread Stack](Performance-Tuning#stability--stack-overflow--memory-leaks) for the knob.
- **Visibility checks**: small chunks mean more chunks overall, which means more per-frame visibility and streaming checks. With wide [view ranges](#per-layer-view-range) and many biomes this adds up quickly.
- **Terraforming**: smaller chunks are cheaper to rebuild when a block changes, because the mesh update is local. This argues for **smaller** chunks on the finest (gameplay) LOD, 24x24x24 or 16x16x16, and larger chunks on distant LODs. Chunk Block Size is one value for all layers, so set it small and give the coarser layers a **Chunk Size Multi** above 1.

> **Changing this invalidates cache and save data.** Like Base Block Size, set it once and leave it alone.

## Shape Upscale Mode

How "exact" the noise calculation will work. 100% equals the full noise calculation for each block, while 12.5% equals every eight blocks.
Reducing the percentage will ease the calculation burden at the cost of sharp or detailed noise.

Four modes are available per layer, set in the **Block Shape** group of the layer:

- **Off (100%, full density)**: every block is sampled from noise. The original dense path, and what a new layer starts on.
- **Half (50%)**: samples full pillars along Z on half of the XY grid and fills the rest by a neighbor vote. Higher quality than Quarter (no aliasing along Z) at roughly twice its sampling cost.
- **Quarter (25%)**: samples two diagonal corners per 2x2x2 block cube and votes the remaining 75%.
- **Eighth (12.5%)**: samples one corner per 2x2x2 block cube and votes the rest. The lowest sampling cost, and the most visible smoothing.

Voting changes the generated result: the shape is quantized to two-block increments on the voted axes, most visible as consistent two-block steps on shallow slopes. The upscale modes need an even block count of at least 2 on every non-flat axis, keep that in mind when picking unusual [Chunk Block Size](#chunk-block-size) values.

## Full Rows At Water Line

Shown right below Shape Upscale Mode while upscaling is on, and it only acts in a world with a flat ocean. This many rows of water, counted from the water line down in this layer's blocks, are sampled at every block instead of voted, so the shore follows the terrain block for block there, exactly as with **Off**. The vote works on a two-block lattice, and at the water line a channel one block deep would otherwise show as a row of separate squares of water. The default is `1`, and `0` votes these rows too. Each row costs one row of samples per batch.

## Prevent Empty Tiebreaker

The vote that fills the unsampled blocks can end in a tie, for example 2 against 2 in a four-sample face vote. With this enabled, air is dropped from the tied set as long as at least one solid sample is in it, so the tiebreaker leans solid. That removes the small random air pockets upscaled terrain otherwise shows. If *every* tied sample is air, air still wins, no material is ever invented.

Every new layer has it on, and the window only shows the row for an upscaled layer that has it off, which is a layer from a definition made before the correction existed. Switch it on there unless you want to keep the look of a world generated without it.

It changes the generated shape, so switching it regenerates the cache.

As an Example:
100%
![SigmondFull](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/sigmond-full.png)

12.5%
![SigmondEight](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/sigmond-eight.png)

## Axis Behavior

Per-axis controls for how chunks are loaded. Each of X, Y, Z gets one of three values:

- **Infinity**: the standard. The map follows the player infinitely up to the integer and file-system limits. Use this for any axis you want to be "endless".
- **Zero Orientation**: the axis is anchored at origin and does not follow the player. Useful for planar worlds, ring worlds, or fixed-height games. Going too far on this axis hits a visible edge.
- **Single Chunk**: only one chunk of the coarsest LOD is rendered on this axis. Useful for 2.5D scenes with a shallow depth.

Combining these covers the common flat and 2.5D layouts. See [Flat Worlds and Planets](Flat-Worlds-and-Planets#per-axis-behavior) for worked examples (a top-down game with Single Chunk on Z, a side-scroller with Single Chunk on the axis the camera looks along, a normal open world with all three on Infinity).

# The LOD stack

You define the stack as a list of layers in the [LOD section](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) of the WorldGen Config Window (or as an external DataTable, the Config Window can swap between the two with a single click, see [DataTable Workflow](WorldGen-Config-Window#datatable-workflow)). The order matters: the first row is the coarsest layer (farthest from the player), the last row is the finest (the gameplay surface). Layers in between act as intermediate detail, similar to a mip chain.

Always keep at least two layers. With only one layer, shadows and collisions become tricky to manage, and once a block covers less than a pixel on screen, precise calculations stop making a visible difference.

A typical four-layer stack might look like ChunkSmooth on the near layer, ChunkCubic one step out, ChunkBasic for the middle layer, and ChunkBasic again with bigger blocks at the horizon. Each layer has its own block size, chunk size, geometry template, view-range distance, and feature flags, and you mix them however you need.

![LODColor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/lodcolor.png)

## Example layouts

Three stacks as a starting point, each with a view of the world it gives and with its coarsest layer in the [LOD detail editor](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section). They are examples to copy the numbers from, none of the shipped definitions carries them.

For fast-paced performant gameplay, a stack of three layers. Its coarsest layer covers 24 by 24 sectors at a **Block Size Multi** of 2:

![PerformantLOD](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/performant-lod.png)

<p><img width="896" alt="The coarsest layer of the performant example layout in the WorldGen Config Window, a stack of 3 LOD layers: Chunk Type ChunkBasic, Sector Count 24 by 24 by 1, Block Size Multi 2, no collision and no shadows, Direction Cull on" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/layout-performant.png" /></p>

For slower-paced far distance gameplay, a stack of six layers. Its coarsest layer covers 32 by 32 sectors at a **Block Size Multi** of 16 and draws with **Use Simple Material**:

![FarLOD](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/far-lod.png)

<p><img width="896" alt="The coarsest layer of the far example layout in the WorldGen Config Window, a stack of 6 LOD layers: Chunk Type ChunkBasic, Sector Count 32 by 32 by 1, Block Size Multi 16, no collision and no shadows, Direction Cull on, Use Simple Material on and no instanced meshes" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/layout-far.png" /></p>

And something more condensed, with more Detail at shorter distance. Three layers again, the coarsest with 32 by 32 sectors at a **Block Size Multi** of 2:

![DetailLOD](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/detail-lod.png)

<p><img width="896" alt="The coarsest layer of the detail example layout in the WorldGen Config Window, a stack of 3 LOD layers: Chunk Type ChunkBasic, Sector Count 32 by 32 by 1, Block Size Multi 2, no collision and no shadows, Direction Cull on" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/layout-detail.png" /></p>

Layers near the middle of the list (typically 1 to 4) only display distant structures. They never get [collisions](Collisions#per-lod-collision-settings) or shadows in a typical setup. Only the last one or two layers need them.

# Block Shape per LOD

The Block Shape group in the [LOD detail editor](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) decides what geometry each layer produces.

<p><img width="436" alt="The Block Shape group of the finest LOD layer of the Black Forest definition" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/lod-block-shape.png" /></p>

## Chunk Type

The geometry template used for render and collision calculations. Set this to the desired style for the layer:

- **ChunkBasic**: plain cube blocks, no optional features. Lowest cost, best polygon-optimization ratio. Minecraft-style look.
- **ChunkCubic**: cube blocks with optional bevels, crumple, soft normals, and re-normal. Safe general-purpose default.
- **ChunkHexagonal**: hexagonal prism blocks for honeycomb-style terrain.
- **ChunkSmooth**: smoothed and deformed surfaces built from corner, face, and edge vertex grids. Great for organic terrain.

All four templates share a common cache and memory system, so you can mix them across layers (for example, ChunkSmooth near the player, ChunkCubic in the mid-range, ChunkBasic for distant layers) and even swap between them by restarting the generator. See [Shape Generation](Shape-Generation) for the per-template details (Bevels, Crumple, Soft Normals, Poly Density, Refine Passes, and so on) and the visual side-by-side.

Picking a new Chunk Type in the LOD editor also auto-assigns a matching **Block Tools** class so the layer keeps a working block configuration.

## Block Tools

A separate Blueprint class that holds per-LOD feature toggles for the chosen Chunk Type. Each Chunk Type has its own Block Tools partner:

- ChunkBasic to **Basic Block** (no configurable options).
- ChunkCubic to **Cubic Block** (Bevels, Crumple, Soft Normals, Re Normal, Polygon Orientation).
- ChunkHexagonal to **Hexagonal Block** (no configurable options).
- ChunkSmooth to **Smooth Block** (Poly Density, Crumple, Soft Normals, Refine Passes, Min Thin Size).

The detail editor inlines every property tagged for the *Block Definition* on the selected class, so you can edit the chosen block's defaults right inside the LOD layer without opening a separate Blueprint editor. Float, bool, int, and enum properties are all supported inline. The full per-template reference and what each property actually does lives on [Shape Generation](Shape-Generation).

> If you leave Block Tools set to a native C++ class, the [WorldGen Config Window](WorldGen-Config-Window#save-button) auto-creates a Blueprint subclass on Save, named `BP_<NativeClassName>_LOD_<LayerIndex>` and stored next to the WorldGenDef. Per-instance property overrides go into that Blueprint, so they survive editor restarts. Without the Blueprint wrapper, CDO regeneration on engine reload would clear your tweaks.

# Per-layer view range

Each layer has its own **Sector Count**, set per axis (X, Y, Z), which decides how far the layer streams in chunks. The visible range in world units is:

```
Range = SectorCount × BlockSizeMulti × BaseBlockSize × ChunkSizeMulti × ChunkBlockSize
```

For example: `3 × 1 × 100 × 1 × 32 = 9,600 Unreal units`.

Note the catch: a high-detail chunk can only appear once the lower-detail chunk covering the same area has been hidden, and that only happens when the high-detail chunks fully cover it. So if Sector Count is 3 for a fine layer, visible range is usually 2 to 3 chunks depending on the player position, because the parent layer covers a larger volume (a 32-block fine chunk versus a 64-block parent means you need 2x2x2 fine chunks to replace one parent).

<p><img width="896" alt="Top view of a fine layer with Sector Count 3 over its coarser parent chunks: fine chunks are shown only where they cover a parent completely, so the layer reaches three chunks on one side and two on the other" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/fine-chunks-replace-parent.png" /></p>

Setting Sector Count per axis lets you build 2.5D platformers with a shallow Z range, see [Axis Behavior](#axis-behavior) for the related global-axis switches.

## Sizing

The Block Shape group's other sizing fields scale the layer's footprint without changing the LOD stack:

- **Block Size Multi** (double, minimum 0.01): per-LOD multiplier on the [Base Block Size](#base-block-size). A larger value expands the chunk's spatial reach without increasing polygon count, but at the cost of collision accuracy. Every fourth block becomes invisible at finer resolution if you jump by 4x between LODs.
- **Chunk Size Multi** (X, Y, Z): per-axis multiplier on the [Chunk Block Size](#chunk-block-size). Default 1 (use the global size). Factor 1.5 produces 48 blocks per chunk on the affected axis, 2.0 produces 64.

For a coherent LOD chain, the Block Size Multi values should nest cleanly in a ratio sequence. Child-to-parent ratios of 2x or 4x work best. Common patterns for three layers with a [Base Block Size](#base-block-size) of 100, written as block sizes in Unreal units from the coarsest layer to the finest:

- 400 to 200 to 100 (ratios 4:2:1)
- 600 to 300 to 100 (ratios 6:3:1)
- 800 to 200 to 100 (ratios 8:2:1)
- 800 to 400 to 100 (ratios 8:4:1)

Mixing mismatched ratios causes visible gaps between layers. More abstract combinations are possible via Chunk Size Multi, but they have to be tested by eye.

A few rules for Chunk Size Multi:

- Never less than 1 (the background calculation miscalculates).
- A child chunk should never be larger than its parent.
- Uneven ratios (24x24x256) can improve grass/surface generation performance, but uniform sizes have the lowest memory footprint during the noise evaluation step.

# Per-LOD feature switches

The other property groups on the [LOD detail editor](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) toggle individual features per layer. The defaults aim at "all features on the finest layer, fewer on the next layer, none on the distant layers".

## Collision

Collision generation is gated per layer. The master toggle is on the LOD detail editor, and turning it on reveals the per-layer collision profile, the Collision Enabled mode, the [collision algorithm](Collisions#algorithms) as **Collision Type** (**Automatic (by Chunk Type)** is what every layer starts on, or one of Box, Convex, Convex (One per Block), Convex (Groups per Block), HexBox and HexBox5 picked by hand), and a Collision Size Offset. For most games, enable collision generation only on the two finest LOD layers: the one the player walks on and the next one out as a safety net so actors do not fall through during LOD transitions. See [Collisions, Per-LOD collision settings](Collisions#per-lod-collision-settings) for what each field does.

<p><img width="436" alt="The Collision group of a LOD layer with collision switched on" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/lod-collision.png" /></p>

## Shadows

Three toggles control how the layer's terrain participates in lighting:

<p><img width="436" alt="The Shadows group of a LOD layer: Shadows, Affect Lumen and Cache Partially Visible Groups" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/lod-shadows.png" /></p>

- **Shadows**: chunk meshes at this layer cast shadows when on. If collisions are already enabled on the layer, the extra cost is minor, they share much of the build work.
- **Affect Lumen**: chunk meshes contribute to Lumen GI and Distance Field Lighting. Disable on far-LOD layers to save GPU cycles. The toggle takes effect at the next world restart because chunks have to be reassigned to the right component pool.
- **Cache Partially Visible Groups**: whether chunk groups that are only partly inside the view get their draw commands cached too. Fully visible groups are cached either way. On coarse, slow-changing layers the borders barely move and the extra caching is a win, turn it on there. The finest layer sits on the moving LOD boundary and would re-cache constantly, leave it off. Background on the group caching itself: [Chunk Group Size](World-Generator#chunk-group-size).

For tuning shadows and Lumen across the LOD stack, see [Performance Tuning](Performance-Tuning#detail-rich-worlds-dense-meshes-multi-material).

## Transparency Support

Generates the extra polygons for [Transparency Polygons](Multi-Material-and-Seamless-Material-Blending#transparency-polygons) on this layer. With it on, the back side of transparent blocks and the inward-facing sides of opaque neighbors get emitted, so a window of glass blocks shows the room beyond instead of empty space. Off on distant layers saves geometry where it does not visually matter. Pairs with the per-material [Support Transparency](Multi-Material-and-Seamless-Material-Blending#support-transparency) flag, both pieces are needed for transparency to work.

## Render Chunk Border

Draws extra polygons at chunk borders so adjacent layers of different LOD fit together without cracks. Costs a bit of memory and draw time. You can disable it on layers where you know the LOD never changes during play, but for general-purpose worlds it is best left on.

## Render Instanced Meshes

Toggles whether [World Mesh instances](Instanced-Static-Mesh-Support) render at this layer at all. Off on a layer means no trees, props, or structural meshes show up there. Useful when a distant layer should look like a clean silhouette without per-mesh detail.

## Enable Deco Meshes

Renders [decoration meshes](Instanced-Static-Mesh-Support#deco-meshes-decoration-bound-to-surfaces) (grass, surface clutter) on polygon surfaces in this layer. Typically only enabled on the finest layer, decoration on distant layers is too small to read.

> In the standard Details Panel this toggle is grouped under "Deco Meshes", not under "Shape Features". The [Config Window](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) shows it as the last row of the **Instanced Mesh** group.

## Use Multi Material

Only [ChunkSmooth](Shape-Generation#chunksmooth) layers render with it. On every other chunk type the generator ignores the switch.

Switches the layer to multi-material rendering through the master material on the matching [Multi-Material Group](Multi-Material-and-Seamless-Material-Blending#material-groups). One material per chunk, with extra UV channels carrying packed neighbor-block info. Smooth color and texture transitions across block boundaries are the headline feature. The full setup, including the [Build Multi-Material](Material-Tools#part-1-build-multi-material) button that authors the master material for you, lives on [Multi-Material and Seamless Material Blending](Multi-Material-and-Seamless-Material-Blending).

## Terrain World Position Offset

Decides whether this layer evaluates the World Position Offset of terrain materials, such as water lifting its surface or a [Multi-Material Group](Multi-Material-and-Seamless-Material-Blending#material-groups) that carries **World Position Offset**. On, which is the default, the terrain draws whose material moves its vertices go to components of their own that evaluate the offset, so only those pay its per-component cost (velocity every frame, shadows treated as moving). Off, the offset is never evaluated on this layer and those materials draw without it.

## Use Simple Material

A mutex with [Use Multi Material](#use-multi-material): when Multi Material is off, the LOD detail editor exposes Use Simple Material instead. Replaces complex per-vertex materials with flat-color approximations driven by the *Simplified Color* on each material entry, paired with the **Simplified Base Material** in the [World Section, Performance group](WorldGen-Config-Window#performance). Useful for very distant LODs where texture detail would be wasted. See [Performance Tuning](Performance-Tuning) for when the trade-off is worth it.

## Direction Culling

Three fields that cull triangles facing away from the registered walker at chunk-build time. Affects the visual mesh only, [collision](Collisions) and ray tracing are unaffected.

- **Direction Cull**: master switch.
- **Direction Cull Tolerance** (float, -1 to 0): dot-product threshold between the triangle normal and the walker direction. `0` keeps only the front-facing 90 degrees, `-1` keeps everything. Default `-0.5`.
- **Direction Regen Threshold** (float, -1 to 1): how far the walker has to rotate before chunks regenerate their culled mesh. `0.5` is roughly 60 degrees, `0` is 90 degrees, `-0.5` is 120 degrees.

Useful on layers with lots of polygons that are often out of view (for example, the inside of a planet). Adds mesh rebuild cost on camera motion. See [Performance Tuning](Performance-Tuning) for when to enable it.

## Debug Material

A single material that overrides everything on the layer while **Debug Colors** is on at the ChunkWorld actor. Handy for visualizing which layer a piece of terrain is coming from during development. See [Debug Tools](Debug-Tools) for the broader debug overlay set.

## Instanced Mesh Collision and Shadows

A mirror of the per-chunk Collision and Shadow toggles, but for ISM instances spawned on this layer. Collision is recommended on the finest layer only and shadows on the two finest, instance shadows on coarser layers cost more than they contribute visually. The fields and behavior are documented on [Instanced Static Mesh Support, Per-LOD activation](Instanced-Static-Mesh-Support).

The **Instanced Mesh** group of a layer holds more than these two. In short:

<p><img width="436" alt="The Instanced Mesh group of a LOD layer" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/LOD-and-View-Range/lod-instanced-mesh.png" /></p>

| Switch | What it decides on this layer |
|---|---|
| **Instanced Mesh Collision** | Whether the instanced meshes collide, with **IM Collision Profile** and **IM Collision Enabled** below it. |
| **Instanced Mesh Shadows** | Shadow casting of the world meshes (trees, rocks). |
| **Deco Mesh Shadows** | Shadow casting of the deco meshes (grass, herbs). Off by default, Instanced Mesh Shadows does not reach them. A chunk carries thousands of deco instances, so enable it on the finest layers only. |
| **Deco Mesh Ray Tracing** | Whether the shadow-casting deco meshes are in the ray tracing scene. On by default, greyed out without Deco Mesh Shadows. |
| **Deco Mesh Contact Shadow Only** | The deco meshes cast contact shadows only, which keeps thin swaying blades from shimmering. Off by default, greyed out without Deco Mesh Shadows. It needs the light's *Contact Shadow Length*, without it these meshes cast no shadow at all. |
| **IM Shadow Cache** | How the shadow maps of instanced and deco meshes are redrawn. **Auto** redraws whenever the wind moves them. **Rigid** does not, which is far cheaper, but the shadow no longer sways with the mesh. |
| **IM Wind Disable Distance** | Distance from the camera in cm beyond which the wind (World Position Offset) of instanced and deco meshes stops. `0` means never, `1` means no wind on this layer at all. |
| **Instanced Mesh Affect Lumen** | Lumen contribution of the instanced meshes, world meshes and deco meshes alike. |
| **Deco Mesh Affect Lumen** | Whether the deco meshes contribute to Lumen. On by default, greyed out without Instanced Mesh Affect Lumen. Off takes the deco out of the Lumen scene, a large render-thread saving while the player moves. The deco still receives Lumen lighting and casts its shadows. |
| **Instanced Mesh Distance Field** and **Deco Mesh Distance Field** | Whether the world meshes and the deco meshes are in the Distance Field scene. Both on by default, both greyed out without Instanced Mesh Affect Lumen. |

# Adaptive view range

On top of the configured per-layer ranges, the generator adapts the actual streamed range based on frame time. Two threshold settings on the ChunkWorld actor (*Target Frame Time Min* and *Max*, in the **Chunk World Per** category) say what frame budget you are aiming for, and two factor settings (*Frame View Range Factor Min* and *Max*) clamp how far the adaptation can shrink or grow the range. When the frame time is below the target, the range expands toward the max factor, when it goes above, the range shrinks toward the min factor. The result is a generator that automatically keeps the view as wide as the hardware can handle without you tweaking numbers.

For tuning these knobs and the related thread-pool sizes, see [Performance Tuning, Adaptive view-range tuning](Performance-Tuning#large-worlds--high-view-range).

# Per-walker overrides

In addition to the per-layer settings, each registered [walker](Chunk-World-Walker) can scale the view range up or down through its own multiplier. Useful for graphics settings sliders, vehicle-specific scaling, or per-character overrides. See [Multi-Actor Streaming](Multi-Actor-Streaming) for the walker-side hook.

# Performance recommendations

Polygon and memory counts multiply fast across layers. A few rules of thumb:

- **Collisions and shadows only on the finest two layers.** Everything else is visual.
- **Multi-material and deco meshes only on the finest layer or two.** Their cost is per chunk, spreading them across the stack rarely pays off visually.
- **Raise Chunk Size Multi on coarser layers** (for example, 2.0, 3.0) to have fewer chunks for a given range. Trades per-chunk work for fewer chunks. Often a big win.
- **Watch for cache staleness.** Changing [Chunk Block Size](#chunk-block-size), [Block Size Multi](#sizing), or [Chunk Size Multi](#sizing) invalidates the on-disk cache, the generator detects this via a checksum.
- **Monitor with [Debug Stats](Debug-Stats).** `MeshPoints` and `PolyCount` per layer are the fastest tells for where memory or GPU time is going.

# Where to go next

- **The visual editor for LOD layers**: [WorldGen Config Window, LOD Section](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section).
- **Per-template options (Bevels, Crumple, Smooth, Hex)**: [Shape Generation](Shape-Generation).
- **Mixing templates across LODs**: [Multiple Shape Calculation Approaches](Shape-Generation#multiple-shape-calculation-approaches).
- **Multi-material rendering on the close layers**: [Multi-Material and Seamless Material Blending](Multi-Material-and-Seamless-Material-Blending).
- **Transparent materials and the per-LOD switch**: [Transparency Polygons](Multi-Material-and-Seamless-Material-Blending#transparency-polygons).
- **Per-LOD collision algorithms and per-material overrides**: [Collisions](Collisions).
- **Mesh instances per LOD**: [Instanced Static Mesh Support](Instanced-Static-Mesh-Support).
- **Adaptive view-range tuning, thread counts, ISM limits**: [Performance Tuning](Performance-Tuning).
- **Live counters in the debug HUD**: [Debug Stats](Debug-Stats).
- **Per-walker view-range multipliers**: [Multi-Actor Streaming](Multi-Actor-Streaming).
