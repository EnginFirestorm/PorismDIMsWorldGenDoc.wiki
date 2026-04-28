Two properties on each row of the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) control block rendering: **Chunk Type** (which geometry template) and **Block Tools** (a blueprint class that holds per-layer feature toggles for that template).

This page covers every Chunk Type variant, the features available on each, and the properties you can tweak on the associated Block Tools class.

> **Tip**: Most users configure these from the LOD section of the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window). The window auto-creates a Blueprint wrapper for `UChunkBlock` subclasses on Save, so per-layer tweaks survive editor restarts.

## At a glance

| Chunk Type | Visual style | Block Tools class | Configurable options | Typical use |
|---|---|---|---|---|
| `ChunkBasic` | Plain cube blocks | `UBasicBlock` | (none) | Minecraft-style blocks, max performance |
| `ChunkCubic` | Cube blocks with optional bevels / crumple | `UCubicBlock` | Bevels, Crumple, Soft Normals, ReNormal, Polygon Orientation | General-purpose voxel worlds |
| `ChunkHexagonal` | Hex prism blocks | `UHexagonalBlock` | (none) | Honeycomb-style terrain |
| `ChunkSmooth` | Smoothed / deformed surfaces | `USmoothBlock` | Polygon Density, Crumple, Soft Normals, Refine Passes | Organic / natural terrain, marching-cubes feel |

All four chunk types share the plugin's common cache and memory system, so you can mix them across LODs (e.g., Smooth in the near layer, Cubic in the mid layer, Basic in the distance) and swap them at runtime by restarting the generator. Switching strategies never costs you blocks, materials, or terraforming history because every approach reads from the same underlying voxel data.

---

# ChunkBasic

The simplest cubic variant, plain axis-aligned cube blocks with no optional features. Optimized for maximum performance: polygon reduction ratio is notably better than ChunkCubic because there's no bevel or crumple overhead to work around.

<img width="1100" height="600" alt="Screenshot_2Basic" src="https://github.com/user-attachments/assets/fb90cd3a-6a35-43e4-90a9-374340844d05" />

Use ChunkBasic when you want a pure Minecraft-style look and you're willing to forgo bevels / crumple for the best possible performance, typically on larger worlds, fast-paced games, or distant LOD layers.

The associated Block Tools class is `UBasicBlock`. It has **no configurable properties**: ChunkBasic uses a fixed geometry path.

### Collision recommendation

`CollisionType = Box` (greedy box merge) on the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#collision-type). ChunkBasic's axis-aligned geometry is exactly what greedy box merge is built for, and it yields the cheapest possible collision bodies.

---

# ChunkCubic

Classic cube-shaped voxel blocks with 6 axis-aligned faces and a menu of optional visual features: bevels (angled edges), crumple (randomized vertex offsets), soft normals (smoothed lighting across faces), re-normal (lighting correction after deformation), and a polygon-orientation flip. A safe default for most projects.

![CubicDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9ae65a4d-430a-40b8-919b-35df7ef4b572)
![CubicChunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/60da69da-48d8-4eea-a9bd-728f5cd614cb)

The associated Block Tools class is `UCubicBlock`.

## Crumple

When enabled, applies random per-vertex offsets to block corners, making the surface appear imperfect and irregular. Purely visual / collision; doesn't modify saved data, so it can be toggled without breaking saves.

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

Bevel magnitude as a percentage of block edge size. Default `0.33`. Negative values are allowed too for unusual looks:

![CubicChunkNBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0f72dc37-2b13-4b89-8751-d1b4aa74e185)

## Re Normal

Recalculates surface normals after Bevel / Crumple have moved the vertices. Without it, lighting on the modified surface can look flat or broken. Turn it off only if you *want* the raw-chaos look.

![CubicChunkReNormal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/03af1276-9785-4223-b941-8228fe302602)

Note: the vertex-buffer optimizer (on the LOD) subtly changes the visible effect of ReNormal, so if ReNormal isn't giving you the look you expect, try toggling optimization on / off for a comparison.

### Re Normal Limit

Blend factor between the old and the corrected normals. Default `0.5`. `1` = fully corrected; `0` = original normals; intermediate values mix.

## Use Soft Normals

Smooths normals across block boundaries, producing rounded, continuous shading. Uses fewer vertices (memory savings) at the cost of a more organic, less "blocky" look. Runs at a small extra generation cost.

![CubicChunkSoft](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4098e7bb-6908-4db5-92ba-939f24eaafe4)
![CubicChunkAll](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43dc81fd-47fb-4293-986b-a66478d608b3)

## Polygon Orientation

Flips the quad-diagonal selection for beveled faces. This mostly affects how shading interpolates across the angled surfaces, a subtle visual tweak. If beveled surfaces look wrong on the lighting side you care about, try toggling this.

## Limitations to keep in mind

- **Bevels disables vertex-buffer optimization.** A small memory cost, not a deal-breaker.
- **Extreme bevel or crumple values combined with soft normals can produce artifacts.** If you see shading pops, try lowering the limits or disabling one of the effects.

---

# ChunkHexagonal

Hexagonal prism blocks, each block is a 6-sided column. Creates a distinctive honeycomb terrain look. Useful for strategy-style games, magic / arcane aesthetics, or any project that wants a non-square grid.

<img width="1100" height="600" alt="Screenshot_2Hexagon" src="https://github.com/user-attachments/assets/8bc4825e-c5ae-4479-a114-31398cc4f8a5" />

The associated Block Tools class is `UHexagonalBlock`. It has **no configurable properties**: hex blocks use a fixed geometry path. Hexagonal topology is already fairly complex (each block has more neighbors than a cube), so the plugin keeps configuration minimal here.

### Collision recommendation

Two specialized collision types exist for hex chunks:

- **`HexBox`**: 3 rotated box primitives per hex column. Fastest; requires a roughly equilateral shape (≈10 % X/Y scale ratio tolerance).
- **`HexBox5`**: 5 box primitives per hex column. Works with non-equilateral hex geometry at the cost of more collision bodies per chunk.

`Convex` also works as a fallback but is more expensive.

---

# ChunkSmooth

A smooth-surface variant that uses a grid of corner + face + edge vertices to produce rounded, organic terrain, think marching cubes rather than discrete voxels. Well suited for natural landscapes, caves, and anything that should not look "blocky" up close.

<img width="1100" height="600" alt="Screenshot_2Smooth2xRefine2" src="https://github.com/user-attachments/assets/5e7d4b9b-5a76-43c9-90b4-a9205e286f35" />
<img width="1100" height="600" alt="Screenshot_2Smooth8xRefine8SmoothNormal" src="https://github.com/user-attachments/assets/3c42adec-b528-4bcf-b9b9-49d692f353fa" />

The associated Block Tools class is `USmoothBlock`.

## Poly Density

Controls how many triangles each block face can emit, via the `EPolyDensity` enum:

- **`Density2x`**: 2 triangles, corners only. Cheapest; blockiest.
- **`Density4x`** (default), 4 triangles, corners + face centers. Good balance.
- **`Density8x`**: 8 triangles, corners + faces + edges. Highest detail, highest cost.

Increase this on the finest LOD where quality matters; decrease on distant LODs.

## Refine Passes

Number of vertex-grid refinement passes, 1–16 (default `4`). More passes = smoother surfaces at the cost of more generation time. Each pass adjusts vertex positions based on neighboring material boundaries to soften the transitions.

## Crumple

Same concept as in ChunkCubic, random per-vertex offsets for irregular appearance. Visual-only; doesn't affect saved data.

### Crumple Limit

Offset magnitude as a percentage of block size, clamped `0.0`–`1.0`. Default `0.2`.

### Crumple Seed

Deterministic seed. Default `1.0`.

## Use Soft Normals

Same concept as in ChunkCubic. Produces rounded lighting across faces, with a memory saving from fewer duplicated vertices. Default `false`.

## Fragment stability note

Because ChunkSmooth surfaces span multiple neighboring blocks in non-obvious ways (a single smooth surface might involve corners from 8 blocks), material-level [FragmentStability](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) has a slightly different effect here, the flood-fill considers both block occupancy and the generated surface. If you're using fragmentation on smooth terrain, test carefully.

---

# How Chunk Type and Block Tools relate

- **Chunk Type** (the enum on [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#chunk-type)) selects the geometry template.
- **Block Tools** is the class that holds per-LOD feature toggles. It has to be a subclass of the partner class for the chosen Chunk Type:
  - `ChunkBasic` → `UBasicBlock` (empty)
  - `ChunkCubic` → `UCubicBlock` (full feature set)
  - `ChunkHexagonal` → `UHexagonalBlock` (empty)
  - `ChunkSmooth` → `USmoothBlock` (density, crumple, soft normals, refine passes)
- You can subclass the base Block Tools classes in Blueprint or C++ if you want custom defaults or extra fields for your own code.
- When Block Tools is still a native C++ class at Save time, the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) auto-creates a Blueprint wrapper so per-layer property overrides are preserved between editor sessions.

---

# Where to go next

- **The parent configuration**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table), uses these per LOD.
- **Base block size and global chunk options**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).
- **Recommended visual editor**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window), auto-creates Blueprint wrappers for the Block Tools classes on Save.
