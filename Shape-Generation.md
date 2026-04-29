# Shape Generation

The generator does not lock you into one block shape. You pick from four geometry templates depending on the look your game needs, and you can mix them across LOD layers so a stylised near-view sits comfortably alongside a cheaper distant view. The four templates share the cache and save system, so the choice of shape does not affect persistence: switching strategies never costs you blocks, materials, or terraforming history.

Each template comes with its own optional features, its own recommended [collision algorithm](Collisions#algorithms), and its own [Block Tools](LOD-and-View-Range#block-tools) class that holds the per-layer feature toggles. This page lists every option on every template, plus the practical notes for picking the right one.

## At a glance

| Chunk Type | Visual style | Block Tools partner | Configurable options | Typical use |
|---|---|---|---|---|
| **ChunkBasic** | Plain cube blocks | Basic Block | (none) | Minecraft-style blocks, max performance |
| **ChunkCubic** | Cube blocks with optional bevels and crumple | Cubic Block | Bevels, Crumple, Soft Normals, Re Normal, Polygon Orientation | General-purpose voxel worlds |
| **ChunkHexagonal** | Hex prism blocks | Hexagonal Block | (none) | Honeycomb-style terrain |
| **ChunkSmooth** | Smoothed and deformed surfaces | Smooth Block | Poly Density, Crumple, Soft Normals, Refine Passes | Organic and natural terrain |

All four chunk types share the plugin's common cache and memory system, so you can mix them across LODs (for example, Smooth in the near layer, Cubic in the mid layer, Basic in the distance) and swap them at runtime by restarting the generator. Switching strategies never costs you blocks, materials, or terraforming history because every approach reads from the same underlying voxel data.

![TODO: Side-by-side comparison of the four chunk types showing the same terrain rendered with each template.]()

You set the Chunk Type per layer in the [LOD section](WorldGen-Config-Window#4-lod-section) of the WorldGen Config Window. Picking a Chunk Type also auto-assigns a matching [Block Tools](LOD-and-View-Range#block-tools) class so the layer keeps a working block configuration. For details on how multiple templates coexist across the LOD stack, see [Multiple Shape Calculation Approaches](Multiple-Shape-Calculation-Approaches).

---

# ChunkBasic

The simplest cubic variant: plain axis-aligned cube blocks with no optional features. Optimized for maximum performance, the polygon reduction ratio is notably better than ChunkCubic because there is no bevel or crumple overhead to work around.

<img width="1100" height="600" alt="Screenshot_2Basic" src="https://github.com/user-attachments/assets/fb90cd3a-6a35-43e4-90a9-374340844d05" />

Use ChunkBasic when you want a pure Minecraft-style look and you are willing to forgo bevels and crumple for the best possible performance. Typically a strong fit for larger worlds, fast-paced games, or distant LOD layers where extra geometry is not visible anyway.

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Basic Block**, which has **no configurable properties**: ChunkBasic uses a fixed geometry path.

### Collision recommendation

Pair this with the **Box** [collision algorithm](Collisions#algorithms) (greedy box merge) on the [LOD detail editor](WorldGen-Config-Window#4-lod-section). ChunkBasic's axis-aligned geometry is exactly what greedy box merge is built for, and it produces the cheapest possible collision bodies.

---

# ChunkCubic

Classic cube-shaped voxel blocks with six axis-aligned faces and a menu of optional visual features: bevels (angled edges), crumple (randomized vertex offsets), soft normals (smoothed lighting across faces), re-normal (lighting correction after deformation), and a polygon-orientation flip. A safe default for most projects.

![CubicDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9ae65a4d-430a-40b8-919b-35df7ef4b572)
![CubicChunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/60da69da-48d8-4eea-a9bd-728f5cd614cb)

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Cubic Block**.

## Crumple

When enabled, applies random per-vertex offsets to block corners, making the surface appear imperfect and irregular. Purely visual and collision, does not modify saved data, so it can be toggled without breaking saves.

![CubicChunkCrumple](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/ee27adf7-305c-4a56-a82c-b89802a4930d)

### Crumple Limit

Maximum offset, as a percentage of the block size. Default `0.2`. Higher values produce more visible roughness.

### Crumple Seed

Deterministic seed for the offsets, in Unreal units. Default `1`. Change it when you want a different arrangement of randomness while keeping the same limit and block size.

## Bevels

Cuts outer corners of blocks toward the center and extends inner corners outward, producing chamfered edges. Gives the silhouette a less blocky feel, you can even walk up the angled slopes depending on character movement settings.

![CubicChunkBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/551a9722-cde6-40f9-b2a3-507d6234dcb5)

Bevels prevent vertex-buffer optimization (they add geometry the optimizer would otherwise remove), so enabling this has a small memory cost in exchange for the visual improvement.

### Bevels Limit

Bevel magnitude as a percentage of block edge size. Default `0.33`. Negative values are allowed for unusual looks:

![CubicChunkNBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0f72dc37-2b13-4b89-8751-d1b4aa74e185)

## Re Normal

Recalculates surface normals after Bevel or Crumple have moved the vertices. Without it, lighting on the modified surface can look flat or broken. Turn it off only if you **want** the raw-chaos look.

![CubicChunkReNormal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/03af1276-9785-4223-b941-8228fe302602)

Note: the vertex-buffer optimizer (on the LOD) subtly changes the visible effect of Re Normal, so if Re Normal is not giving you the look you expect, try toggling optimization on and off for a comparison.

### Re Normal Limit

Blend factor between the old and the corrected normals. Default `0.5`. `1` is fully corrected, `0` is the original normals, intermediate values mix.

## Use Soft Normals

Smooths normals across block boundaries, producing rounded, continuous shading. Uses fewer vertices (memory savings) at the cost of a more organic, less blocky look. Runs at a small extra generation cost.

![CubicChunkSoft](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4098e7bb-6908-4db5-92ba-939f24eaafe4)
![CubicChunkAll](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43dc81fd-47fb-4293-986b-a66478d608b3)

## Polygon Orientation

Flips the quad-diagonal selection for beveled faces. Mostly affects how shading interpolates across the angled surfaces, a subtle visual tweak. If beveled surfaces look wrong on the lighting side you care about, try toggling this.

## Limitations to keep in mind

- **Bevels disables vertex-buffer optimization.** A small memory cost, not a deal-breaker.
- **Extreme bevel or crumple values combined with soft normals can produce artifacts.** If you see shading pops, try lowering the limits or disabling one of the effects.

### Collision recommendation

Pair this with the **Convex** [collision algorithm](Collisions#algorithms) (convex tetrahedra) when bevels or crumple are active. Box collision works for plain cubes but loses accuracy once the surface is no longer axis-aligned.

---

# ChunkHexagonal

Hexagonal prism blocks: each block is a six-sided column. Creates a distinctive honeycomb terrain look. Useful for strategy-style games, magic or arcane aesthetics, or any project that wants a non-square grid.

<img width="1100" height="600" alt="Screenshot_2Hexagon" src="https://github.com/user-attachments/assets/8bc4825e-c5ae-4479-a114-31398cc4f8a5" />

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Hexagonal Block**, which has **no configurable properties**: hex blocks use a fixed geometry path. Hexagonal topology is already fairly complex (each block has more neighbors than a cube), so the plugin keeps configuration minimal here.

### Collision recommendation

Two specialized [collision algorithms](Collisions#algorithms) exist for hex chunks:

- **HexBox**: 3 rotated box primitives per hex column. Fastest, requires a roughly equilateral shape (about 10% X/Y scale ratio tolerance).
- **HexBox5**: 5 box primitives per hex column. Works with non-equilateral hex geometry at the cost of more collision bodies per chunk.

**Convex** also works as a fallback but is more expensive.

---

# ChunkSmooth

A smooth-surface variant that uses a grid of corner, face, and edge vertices to produce rounded, organic terrain (think marching cubes rather than discrete voxels). Well suited for natural landscapes, caves, and anything that should not look blocky up close.

<img width="1100" height="600" alt="Screenshot_2Smooth2xRefine2" src="https://github.com/user-attachments/assets/5e7d4b9b-5a76-43c9-90b4-a9205e286f35" />
<img width="1100" height="600" alt="Screenshot_2Smooth8xRefine8SmoothNormal" src="https://github.com/user-attachments/assets/3c42adec-b528-4bcf-b9b9-49d692f353fa" />

The associated [Block Tools](LOD-and-View-Range#block-tools) class is **Smooth Block**.

## Poly Density

Controls how many triangles each block face can emit:

- **Density 2x**: 2 triangles, corners only. Cheapest, blockiest.
- **Density 4x** (default): 4 triangles, corners plus face centers. Good balance.
- **Density 8x**: 8 triangles, corners plus faces plus edges. Highest detail, highest cost.

Increase this on the finest LOD where quality matters, decrease on distant LODs.

## Refine Passes

Number of vertex-grid refinement passes, 1 to 16 (default `4`). More passes produce smoother surfaces at the cost of more generation time. Each pass adjusts vertex positions based on neighboring material boundaries to soften the transitions.

## Crumple

Same concept as on [ChunkCubic](#crumple), random per-vertex offsets for irregular appearance. Visual-only, does not affect saved data.

### Crumple Limit

Offset magnitude as a percentage of block size, clamped 0.0 to 1.0. Default `0.2`.

### Crumple Seed

Deterministic seed. Default `1.0`.

## Use Soft Normals

Same concept as on [ChunkCubic](#use-soft-normals). Produces rounded lighting across faces, with a memory saving from fewer duplicated vertices. Default `false`.

## Fragment stability note

Because ChunkSmooth surfaces span multiple neighboring blocks in non-obvious ways (a single smooth surface might involve corners from eight blocks), material-level [Fragment Stability](Fragmentation#how-the-check-works) has a slightly different effect here. The flood-fill considers both block occupancy and the generated surface. If you are using fragmentation on smooth terrain, test the connectivity carefully.

### Collision recommendation

Pair this with the **Convex** [collision algorithm](Collisions#algorithms). Smoothed surfaces are not axis-aligned, so Box collision loses accuracy.

---

# How Chunk Type and Block Tools relate

Chunk Type selects the geometry template (per LOD layer). Block Tools is the class that holds the per-LOD feature toggles for that template. Block Tools must be a subclass of the partner class for the chosen Chunk Type:

- ChunkBasic to **Basic Block** (empty)
- ChunkCubic to **Cubic Block** (full feature set)
- ChunkHexagonal to **Hexagonal Block** (empty)
- ChunkSmooth to **Smooth Block** (Poly Density, Crumple, Soft Normals, Refine Passes)

You can subclass the base Block Tools classes in Blueprint or C++ if you want custom defaults or extra fields for your own code. When Block Tools is still a native C++ class at Save time, the [WorldGen Config Window](WorldGen-Config-Window#save-button) auto-creates a Blueprint wrapper named `BP_<NativeClassName>_LOD_<LayerIndex>` so per-layer property overrides are preserved between editor sessions.

# Where to go next

- **Per-LOD configuration**: [LOD and View Range](LOD-and-View-Range), where Chunk Type and Block Tools are set per layer.
- **Mixing templates across LODs**: [Multiple Shape Calculation Approaches](Multiple-Shape-Calculation-Approaches).
- **Authoring layers visually**: [WorldGen Config Window, LOD Section](WorldGen-Config-Window#4-lod-section).
- **Materials and shading on top of the geometry**: [Material Tools](Material-Tools), [Multi-Material and Seamless Material Blending](Multi-Material-and-Seamless-Material-Blending).
- **Per-template collision algorithms**: [Collisions](Collisions#algorithms).
- **Smooth terrain and fragmentation interactions**: [Fragmentation](Fragmentation).
