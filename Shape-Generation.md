# Shape Generation

The generator does not lock you into one block shape. You pick from four geometry templates depending on the look your game needs, and you can mix them across LOD layers so a stylized near-view sits comfortably alongside a cheaper distant view. The four templates share the cache and save system, so the choice of shape does not affect persistence: you never lose blocks, materials, or terraforming history when switching strategies.

Each template comes with its own optional features, its own recommended [collision algorithm](Collisions#algorithms), and its own [Block Tools](LOD-and-View-Range#block-tools) class that holds the per-layer feature toggles. This page lists every option on every template, plus the practical notes for picking the right one.

## At a glance

| Chunk Type | Visual style | Block Tools partner | Configurable options | Typical use |
|---|---|---|---|---|
| **ChunkBasic** | Plain cube blocks | Basic Block | (none) | Minecraft-style blocks, max performance |
| **ChunkCubic** | Cube blocks with optional bevels and crumple | Cubic Block | Bevels, Crumple, Soft Normals, Re Normal, Polygon Orientation | General-purpose voxel worlds |
| **ChunkHexagonal** | Hex prism blocks | Hexagonal Block | (none) | Honeycomb-style terrain |
| **ChunkSmooth** | Smoothed and deformed surfaces | Smooth Block | Poly Density, Crumple, Soft Normals, Refine Passes, Min Thin Size | Organic and natural terrain |

All four chunk types share the plugin's common cache and memory system, so you can mix them across LODs (for example, ChunkSmooth in the near layer, ChunkCubic in the mid layer, ChunkBasic in the distance) and swap them at runtime by restarting the generator. You never lose blocks, materials, or terraforming history when switching strategies, because every approach reads from the same underlying voxel data.

<p><img width="896" alt="The same hillside of the MicroBuilder example map in the four chunk types: ChunkBasic, ChunkCubic, ChunkHexagonal and ChunkSmooth" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/chunk-types.jpg" /></p>

You set the Chunk Type per layer in the [LOD section](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) of the WorldGen Config Window. Picking a Chunk Type also auto-assigns a matching [Block Tools](LOD-and-View-Range#block-tools) class so the layer keeps a working block configuration. For details on how multiple templates coexist across the LOD stack, see [Multiple Shape Calculation Approaches](#multiple-shape-calculation-approaches).

<p><img width="896" alt="LOD Layer 0 of the Black Forest definition in the WorldGen Config Window, with Chunk Type and Block Tools marked in the Block Shape section" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/lod-chunk-type.png" /></p>

---

# ChunkBasic

The simplest cubic variant: plain axis-aligned cube blocks with no optional features. Optimized for maximum performance, the polygon reduction ratio is notably better than ChunkCubic because there is no bevel or crumple overhead to work around.

<p><img width="1100" alt="Screenshot_2Basic" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/screenshot-2-basic.png" /></p>

Use ChunkBasic when you want a pure Minecraft-style look and you are willing to forgo bevels and crumple for the best possible performance. Typically a strong fit for larger worlds, fast-paced games, or distant LOD layers where extra geometry is not visible anyway.

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Basic Block**, which has **no configurable properties**: ChunkBasic uses a fixed geometry path.

### Collision recommendation

Pair this with the **Box** [collision algorithm](Collisions#algorithms) (greedy box merge) on the [LOD detail editor](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section). ChunkBasic's axis-aligned geometry is exactly what greedy box merge is built for, and it produces the cheapest possible collision bodies. A layer left on **Automatic (by Chunk Type)**, which is how every layer starts, already gets Box here.

---

# ChunkCubic

Classic cube-shaped voxel blocks with six axis-aligned faces and a menu of optional visual features: bevels (angled edges), crumple (randomized vertex offsets), soft normals (smoothed lighting across faces), re-normal (lighting correction after deformation), and a polygon-orientation flip. A safe default for most projects.

![CubicDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-def.png)

![CubicChunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-chunk.png)

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Cubic Block**.

## Crumple

When enabled, applies random per-vertex offsets to block corners, making the surface appear imperfect and irregular. Purely visual and collision, does not modify saved data, so it can be toggled without breaking saves.

![CubicChunkCrumple](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-chunk-crumple.png)

### Crumple Limit

Maximum offset, as a fraction of the block size. Default `0.2`, a fifth of a block. Higher values produce more visible roughness.

### Crumple Seed

Deterministic seed for the offsets. Default `1`. Change it when you want a different arrangement of randomness while keeping the same limit and block size.

## Bevels

Cuts outer corners of blocks toward the center and extends inner corners outward, producing chamfered edges. Gives the silhouette a less blocky feel, you can even walk up the angled slopes depending on character movement settings.

![CubicChunkBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-chunk-bevels.png)

Bevels add geometry, so enabling this has a small memory cost in exchange for the visual improvement. The vertex-buffer optimization itself is switched off by [Crumple](#crumple), not by Bevels.

### Bevels Limit

Bevel magnitude as a fraction of the block edge size. Default `0.33`, a third of an edge. Negative values are allowed for unusual looks:

![CubicChunkNBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-chunk-nbevels.png)

## Re Normal

Recalculates surface normals after Bevel or Crumple have moved the vertices. Without it, lighting on the modified surface can look flat or broken. Turn it off only if you **want** the raw-chaos look.

![CubicChunkReNormal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-chunk-re-normal.png)

Note: the vertex-buffer optimizer (on the LOD) subtly changes the visible effect of Re Normal, so if Re Normal is not giving you the look you expect, try switching Crumple on and off for a comparison, the optimizer only runs while Crumple is off.

### Re Normal Limit

Blend factor between the old and the corrected normals. Default `0.5`. `1` is fully corrected, `0` is the original normals, intermediate values mix.

## Use Soft Normals

Smooths normals across block boundaries, producing rounded, continuous shading. Uses fewer vertices (memory savings) at the cost of a more organic, less blocky look. Runs at a small extra generation cost.

![CubicChunkSoft](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-chunk-soft.png)

![CubicChunkAll](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/cubic-chunk-all.png)

## Polygon Orientation

Flips the quad-diagonal selection for beveled faces. Mostly affects how shading interpolates across the angled surfaces, a subtle visual tweak. If beveled surfaces look wrong on the lighting side you care about, try toggling this.

## Limitations to keep in mind

- **Crumple disables vertex-buffer optimization.** A small memory cost, not a deal-breaker.
- **Extreme bevel or crumple values combined with soft normals can produce artifacts.** If you see shading pops, try lowering the limits or disabling one of the effects.

### Collision recommendation

Pair this with one of the **Convex** [collision algorithms](Collisions#algorithms) when bevels or crumple are active. Box collision works for plain cubes but loses accuracy once the surface is no longer axis-aligned. **Automatic (by Chunk Type)** follows the same rule on its own: it takes Box while the blocks stay cubes and **Convex (One per Block)** once Bevels or Crumple reshape them.

---

# ChunkHexagonal

Hexagonal prism blocks: each block is a six-sided column. Creates a distinctive honeycomb terrain look. Useful for strategy-style games, magic or arcane aesthetics, or any project that wants a non-square grid.

<p><img width="1100" alt="Screenshot_2Hexagon" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/screenshot-2-hexagon.png" /></p>

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Hexagonal Block**, which has **no configurable properties**: hex blocks use a fixed geometry path. Hexagonal topology is already fairly complex (each block has more neighbors than a cube), so the plugin keeps configuration minimal here.

### Collision recommendation

Two specialized [collision algorithms](Collisions#algorithms) exist for hex chunks:

- **HexBox**: 3 rotated box primitives per hex column. Fastest, requires a roughly equilateral shape (the X and Y scale of the ChunkWorld actor may differ from that shape by about 10%).
- **HexBox5**: 5 box primitives per hex column. Works with non-equilateral hex geometry at the cost of more collision bodies per chunk.

**Convex** also works as a fallback but is more expensive. **Automatic (by Chunk Type)** takes HexBox5 on a hex layer, because it works without the ratio requirement. Pick HexBox yourself when your hex shape is close to equilateral.

---

# ChunkSmooth

A smooth-surface variant that uses a grid of corner, face, and edge vertices to produce rounded, organic terrain (think marching cubes rather than discrete voxels). Well suited for natural landscapes, caves, and anything that should not look blocky up close.

<p><img width="1100" alt="Screenshot_2Smooth2xRefine2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/screenshot-2-smooth2x-refine2.png" /></p>

<p><img width="1100" alt="Screenshot_2Smooth8xRefine8SmoothNormal" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/screenshot-2-smooth8x-refine8-smooth-normal.png" /></p>

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Smooth Block**.

## Poly Density

Controls how many triangles each block face can emit:

- **Density 2x**: 2 triangles, corners only. Cheapest, blockiest.
- **Density 4x** (default): 4 triangles, corners plus face centers. Good balance.
- **Density 8x**: 8 triangles, corners plus faces plus edges. Highest detail, highest cost.

Increase this on the finest LOD where quality matters, decrease on distant LODs.

<p><img width="896" alt="The same ChunkSmooth hillside at Density 2x, 4x and 8x: with more triangles per block face the creases soften and the borders between materials get finer" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/poly-density.jpg" /></p>

## Refine Passes

Number of vertex-grid refinement passes, 1 to 16 (default `4`). More passes produce smoother surfaces at the cost of more generation time. Each pass adjusts vertex positions based on neighboring material boundaries to soften the transitions, and each pass reaches roughly one block further into the neighboring chunks, which is what makes a high count both smoother and more expensive.

That reach is also where the upper limit comes from. Every non-flat axis of the layer needs `BlockCount >= RefinePasses + 4`, so the usable maximum is `min(BlockCount) - 4`. It is the *smallest* axis that decides, which matters if you shrink one axis for a slab-shaped layer. With the default 32 blocks per axis the rule allows 28 and the property ceiling of 16 binds first, but a layer at 16 blocks per axis caps out at 12 passes. Going over the limit is refused at generator start with a message naming the layer and the axis.

Odd and even counts do different things, and that is deliberate. Odd passes pull the grid corners toward the surface, even passes pull the face centers after them. An odd count therefore ends on a corner pass and leaves the face centers standing slightly proud, which gives a more faceted, crystalline surface. An even count ends on a face pass and gives you the rounder one. Both are useful looks, so pick the parity that matches the style you want rather than treating odd values as a mistake.

<p><img width="896" alt="The same ChunkSmooth hillside with 1, 2, 3, 4 and 16 Refine Passes: odd counts leave it faceted, even counts round it, 16 passes turn it into a soft slope" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/refine-passes.jpg" /></p>

## Crumple

Same concept as on [ChunkCubic](#crumple), random per-vertex offsets for irregular appearance. Visual-only, does not affect saved data.

### Crumple Limit

Offset magnitude as a fraction of the block size, clamped 0.0 to 1.0. Default `0.2`.

### Crumple Seed

Deterministic seed. Default `1.0`.

## Use Soft Normals

Same concept as on [ChunkCubic](#use-soft-normals). Produces rounded lighting across faces, with a memory saving from fewer duplicated vertices. Default `false`.

## Min Thin Size

The thickness, as a share of a block, that a body only one block thin keeps when it is smoothed: a single block, a column, a plate, a wall. Smoothing draws such a body in from all sides, and without a limit a single block shrinks to a point and a broken-off piece is left with almost no collision. `0` lets the smoothing shrink thin bodies freely, `1` keeps them a full block thick. Thicker bodies and the terrain itself are not affected. Range 0.0 to 1.0, default `0.1`.

## Steps on shallow slopes

On very gentle grades the terrain can climb in visible steps instead of a clean ramp. Two different things cause that and they have different answers, so it is worth checking which one you are looking at.

**Steps that are consistently two blocks high** come from [Shape Upscale Mode](LOD-and-View-Range#shape-upscale-mode). The upscale modes sample the noise on a sub-lattice with a stride of two and fill the gaps by voting, which is exactly what makes them cheap, and the trade-off you accept for that speed is a shape quantized to two-block increments on the voted axes. It shows most with **Eighth**, which samples one corner of every 2x2x2 cube. **Half** samples every block along Z, and on a plain ramp **Quarter** still climbs in single blocks. Set the mode to **Off** on that layer when you want single-block precision and can spend the extra sampling time.

**Steps that are one block high** are what [Refine Passes](#refine-passes) is there for. Each pass pulls the surface vertices toward their neighbors and reaches about one block further out than the one before, so with enough passes the relaxation spans a whole plateau and the steps flatten into a proper ramp. Sizing it is straightforward: at a 3 degree grade with 1 metre blocks the surface climbs one block roughly every 19 metres, a count in the low teens rounds those steps into a soft wave, and the maximum of 16 comes close to a ramp. The count is also limited by the chunk: every axis that is not flat needs at least Refine Passes plus 4 blocks, so the maximum of 16 takes 20 blocks. Only a chunk smaller than that gains passes from growing.

Smaller blocks are the other option, and the one to pick when you want finer detail in the terrain itself rather than a smoother surface over the detail you already have. It multiplies chunk count, cache size and generation time, so try the passes first.

Either way the smoothing happens in the mesh stage, so Refine Passes is where you tune this rather than in the noise graph.

<p><img width="896" alt="The profile of a ChunkSmooth ramp with a 3 degree grade, cut off by a wall and seen from the side. With Shape Upscale Mode Eighth it climbs in a two-block step, with Off in one-block steps every 19 blocks, and with 12 and 16 Refine Passes the steps are rounded into a soft wave" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Shape-Generation/steps-on-a-shallow-slope.jpg" /></p>

## Fragment stability note

Because ChunkSmooth surfaces span multiple neighboring blocks in non-obvious ways (a single smooth surface might involve corners from eight blocks), material-level [Fragment Stability](Fragmentation#how-the-check-works) has a slightly different effect here. The flood-fill considers both block occupancy and the generated surface. If you are using fragmentation on smooth terrain, test the connectivity carefully.

### Collision recommendation

Pair this with one of the **Convex** [collision algorithms](Collisions#algorithms). Smoothed surfaces are not axis-aligned, so Box collision loses accuracy. **Automatic (by Chunk Type)** takes **Convex (Groups per Block)** on a smooth layer, which follows the same surface as plain Convex with fewer bodies.

---

# How Chunk Type and Block Tools relate

Chunk Type selects the geometry template (per LOD layer). Block Tools is the class that holds the per-LOD feature toggles for that template. Block Tools must be a subclass of the partner class for the chosen Chunk Type:

- ChunkBasic to **Basic Block** (empty)
- ChunkCubic to **Cubic Block** (full feature set)
- ChunkHexagonal to **Hexagonal Block** (empty)
- ChunkSmooth to **Smooth Block** (Poly Density, Crumple, Soft Normals, Refine Passes, Min Thin Size)

You can subclass the base Block Tools classes in Blueprint or C++ if you want custom defaults or extra fields for your own code. When Block Tools is still a native C++ class at Save time, the [WorldGen Config Window](WorldGen-Config-Window#save-button) auto-creates a Blueprint wrapper named `BP_<NativeClassName>_LOD_<LayerIndex>` so per-layer property overrides are preserved between editor sessions.

# Multiple Shape Calculation Approaches

The four shape templates the generator ships with all read from the same underlying voxel data: blocks, materials, mesh placements, and terraforming history are stored in one common format, and each template just renders them differently. That means swapping the template a layer uses, or even mixing several templates across different LOD layers, never touches the data itself.

## What you can change without losing data

- **Per-LOD chunk type**: each layer in the [LOD stack](LOD-and-View-Range#the-lod-stack) can pick a different template. ChunkSmooth on the close layer, ChunkCubic in the middle, ChunkBasic on the distance is a typical mix, and you can change those choices at any point without affecting the saved blocks.
- **Whole-world template change**: stopping the generator, switching the chunk type on every layer, and starting again gives you a completely different look from the same world data. Only the cached polygons are rebuilt because the geometry changed, the generated world data in the cache and the save (terraformed blocks, mesh placements, custom values) carry over untouched.
- **Shape as part of a style**: a [Style Pack](WorldGen-Config-Window#style-section) can carry the block shape of every LOD layer in its *Level Shapes*, so one world definition can run blocky in one style and smooth in another.
- **Iterating on the look**: you can experiment with a build over a long-running save without committing to one template. The data layer is decoupled from the rendering layer.

<p><img width="896" alt="The same world data of the MicroBuilder example map rendered as ChunkSmooth, ChunkCubic and ChunkBasic" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multiple-Shape-Calculation-Approaches/shape-mix.jpg" /></p>

The cache and save system handle the bookkeeping for you: the [Poly Cache](Save-and-Cache-System#poly-cache) drops the polygons it stored when the rendering changes, the save keeps the player's edits, and the next run rebuilds the polygons with the new template choice.

# Where to go next

- **Per-LOD configuration**: [LOD and View Range](LOD-and-View-Range), where Chunk Type and Block Tools are set per layer.
- **The cache and save layer that keeps your data when the shape changes**: [Save and Cache System](Save-and-Cache-System).
- **Authoring layers visually**: [WorldGen Config Window, LOD Section](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section).
- **Materials and shading on top of the geometry**: [Material Tools](Material-Tools), [Multi-Material and Seamless Material Blending](Multi-Material-and-Seamless-Material-Blending).
- **Per-template collision algorithms**: [Collisions](Collisions#algorithms).
- **Smooth terrain and fragmentation interactions**: [Fragmentation](Fragmentation).
