The World Chunks DataTable holds the list of **LOD layers** the generator uses. Each row describes **one detail level**: how large the chunks are on that level, what geometry and features they support, and how the layer behaves in relation to collisions, shadows, and materials.

Understanding the generator begins with the concept of layers. The lowest-detail layer (row 0) is the farthest from the player and serves as the structural base; the highest-detail layer (last row) is right around the player and represents the actual gameplay surface. Layers in between are used as intermediate LODs, similar to a mip chain.

> **Editing tip**: Instead of editing this DataTable directly, most users should use the **LOD** section of the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window). It provides thumbnails, validation, and drag-and-drop for materials and BlockTools classes. Editing the DT directly is fine but more error-prone.

## Example configurations

For fast-paced gameplay (airplanes, spaceships), wide view range matters more than quality and the high-detail layer can be thin:

![Far3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/f3a44123-c6bb-420d-96de-ebf973e023de)
![Far3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/858a3d18-3798-4032-af13-2131567ea474)

For slower-paced gameplay (walking, off-road), you can afford more detailed layers at the cost of memory:

![Rich3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/2589b2f7-ab47-44a8-9005-9678f61704db)
![Rich3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/58b08121-20a8-4ae1-ba1c-36a31d8e7d32)

A minimal two-layer setup sacrifices long-range view but keeps a wide high-detail area for collisions/shadows:

![Simple3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/04c995e3-fa0f-4043-a1d4-3b5b6bb9eab5)
![Simple3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/3cbf6290-5a14-49aa-a143-a178a029705e)

Always keep at least two layers. Otherwise shadows and collisions become tricky to manage. Once a block's rendered pixel size is smaller than the block itself, precise calculations stop paying off.

Layers near the middle of the list (typically 1–4) only display distant structures; they never get collisions or shadows in a typical setup. Only the last one or two layers need them.

---

# BlockShape

The geometric template for how blocks in this layer are rendered.

## Chunk Type

The class template used for render and collision calculations. Set this to the desired geometry style:

- `ChunkBasic`: Plain cube blocks, no optional features. Lowest cost; best polygon-optimization ratio. Minecraft-style look.
- `ChunkCubic`: Cube blocks with optional bevels, crumple, soft normals, and re-normal. Safe general-purpose default.
- `ChunkHexagonal`: Hexagonal prism blocks for honeycomb-style terrain.
- `ChunkSmooth`: Smoothed / deformed surfaces built from corner + face + edge vertex grids. Great for organic terrain.

See [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools) for a full comparison and per-type settings.

All Chunk Types share a common cache and memory system, so you can mix them across layers (e.g., Smooth near the player, Cubic in the mid-range, Basic for distant layers) and even swap between them by restarting the generator.

## Block Tools

A separate Blueprint class that configures the optional features of the chosen Chunk Type, bevels, crumple, soft normals, polygon density, and so on. Each Chunk Type has its own Block Tools class:

- **ChunkBasic** → Basic Block (no configurable options)
- **ChunkCubic** → Cubic Block (bevels, crumple, soft normals, re-normal, polygon orientation)
- **ChunkHexagonal** → Hexagonal Block (no configurable options)
- **ChunkSmooth** → Smooth Block (polygon density, crumple, soft normals, refine passes)

Settings exposed here differ by Chunk Type because not every feature applies to every geometry style. See [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools) for the full property-by-property reference.

> **Note**: If you leave this set to a native C++ class, the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) will auto-create a Blueprint wrapper on Save, so that per-instance property overrides survive editor restarts.

---

# View Distance

## Sector Count

Base chunk loading radius for this layer, measured in chunks. Can be set per axis (X, Y, Z), which lets you build 2.5D platformers with a shallow Z range.

The resulting visibility range in world units is:

```
Range = SectorCount × BlockSizeMulti × BaseBlockSize × ChunkSizeMulti × ChunkBlockSize
```

Example: `3 × 1 × 100 × 1 × 32 = 9,600 Unreal units`.

Note: a high-detail chunk can only appear once the lower-detail chunk covering the same area has been hidden, and that only happens when the high-detail chunks fully cover it. So if SectorCount is 3 for a fine layer, visible range will usually be 2–3 chunks depending on the player position (because the parent layer covers a larger volume, e.g., a 32-block fine chunk vs. 64-block parent means you need 2×2×2 fine chunks to replace one parent).

---

# Chunk Shape

These settings **change how the data is stored on disk and in cache**. Changing them will invalidate existing cache and save data, decide early.

## Block Size Multi

Absolute size of a block at this LOD, in Unreal units (type `double`, default `100`). This is the *actual* block edge length on screen, LOD 0 with `BlockSizeMulti = 400` renders blocks four times the size of LOD 3 with `BlockSizeMulti = 100`. The field is independent of [Base Block Size](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#base-block-size), which governs how noise coordinates map to world space.

A larger value expands the chunk's spatial reach without increasing polygon count, but at the cost of collision accuracy, every 4th block becomes invisible at finer resolution if you jump by 4× between LODs.

For a coherent LOD chain, values must nest cleanly in a ratio sequence (child-to-parent ratios of 2× or 4× work best). Common patterns with [Base Block Size](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#base-block-size) of 100 in a 4-layer setup:

- 400 → 200 → 100 (ratios 4:2:1)
- 600 → 300 → 100 (ratios 6:3:1)
- 800 → 200 → 100 (ratios 8:2:1)
- 800 → 400 → 100 (ratios 8:4:1)

Mixing mismatched ratios causes visible gaps between layers. More abstract combinations are possible via [Chunk Size Multi](#chunk-size-multi), but they have to be tested by eye.

## Chunk Size Multi

Per-axis multiplier for the number of blocks in a chunk. Default is 1 (use the globally configured [Chunk Block Size](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#chunk-block-size), typically 32). Factor 1.5 → 48 blocks; 2.0 → 64 blocks.

Rules:

- Never less than 1 (miscalculates background).
- A child chunk should never be larger than its parent.
- Uneven ratios (24×24×256) can improve grass/surface generation performance, but uniform sizes have the lowest memory footprint during `GenerateNoiseData`.

## Gen Template Detail level

Allows the surface noise to be evaluated as if this layer were a coarser LOD, without changing block size. Useful when you want the *look* of a lower LOD while preserving per-block detail.

![DetailLevel-1](https://github.com/user-attachments/assets/c0cebb4a-bf71-4602-87eb-7b272cb4d013)

---

# Shape Collisions

The collision bodies used for this layer.

## Collision

Toggle for whether collision is generated at all. For reasons of performance and the fact that the player should never leave the last layer, enable this only on the one or two finest layers. Layer N−1 (second-to-finest) is often enabled as a safety net so actors don't fall through when the LOD transition runs just behind them.

## Collision Profile Name

The Unreal collision profile (e.g., `BlockAll`, `NoCollision`). Let's you choose per-layer what responds to what.

## Collision Enabled

The Unreal collision-enabled mode: *No Collision*, *Query Only*, *Physics Only*, or *Query And Physics*. Most voxel games want *Query And Physics* on the active gameplay layer.

## Collision Type

Algorithm used to build collision bodies:

- **Box**: Greedy box merge. Ideal for axis-aligned cubic geometry (Basic-style chunks).
- **Convex**: Convex tetrahedra. Needed for beveled/crumpled/hexagonal geometry.
- **HexBox**: 3 rotated box primitives per hex column. Fastest for equilateral hexagons (requires ~10% X/Y scale ratio).
- **HexBox5**: 5 box primitives per hex column. Works with non-equilateral hexagons; higher body count.

## Collision Size Offset

Size adjustment per collision body (scaled by block factor). Rarely needed; a small negative value can shrink bodies slightly to avoid surface penetration issues.

---

# Shape Shadows

## Shadows

Generates shadow-casting geometry. Used by ray tracing and standard shadow maps. If collisions are already enabled on this layer, the extra cost is minor, they share much of the build work.

## Affect Lumen

If true, this layer's geometry participates in Lumen / Distance Fields. Disable on distant layers where Lumen sampling doesn't help visually but does cost GPU cycles.

---

# Shape Features

## Transparency Support

Voxel rendering normally culls every face that sits behind another solid block. With Transparency Support active, the generator emits the extra polygons that would otherwise be hidden when a transparent material is present: the back side of the transparent block itself, and the faces of opaque neighbours that face into it. That way the view through glass, water, ice, or leaves shows the actual surrounding terrain instead of empty space. Requires the materials in question to be flagged transparent in [World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) on the WorldGenDef.

<img width="1500" height="800" alt="Transp" src="https://github.com/user-attachments/assets/a1df38ee-fc18-4b3b-869e-200762899ccc" />

## Render Chunk Border

Extra polygons at chunk borders so adjacent layers of different LOD fit together without cracks. Costs a bit of memory and draw time; can be disabled on layers where you know the LOD never changes during play.

## Render Instanced Meshs

Whether ISM instances are rendered on this layer. Usually enabled everywhere, when disabled, meshes from [World Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-meshes) won't appear on this LOD.

## Enable Deco Meshes

Render [Deco Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) (grass, flowers, other decorations) on polygon surfaces in this layer. Typically only on the finest layer.

> In the Details Panel this toggle is grouped under **Deco Meshes**, not under "Shape Features", if you're scrolling the editor panel, look for it in a section of its own.

## Use Multi Material

Switches this layer to multi-material mode. Uses **one material** per chunk, and the material receives extra info via UV channels about neighboring 
blocks. Enables smooth color and texture transitions across block boundaries.

<img width="1500" height="600" alt="MultiMat" src="https://github.com/user-attachments/assets/62ff09ac-cb8f-4ef0-8f0f-120a7e3a0576" />

<img width="1500" height="500" alt="Screenshot_MultiMaterial" src="https://github.com/user-attachments/assets/bd8c814d-8144-4fb1-81f1-a11da87e9837" />

Use only `WorldPosition` or `LocalPosition` nodes in the multi-material, texture coordinates won't work the usual way, as they carry packed block-index data instead.

The multi-material itself is built by the **Build Multi-Material** button in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window), which creates a master material wired to up to 256 slots via the **Chunk Material Blend** expression. See [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) for the underlying material expressions.

It is important to note, that water needs to be configurated manually. Please view the fluid multi-material example.

## Use Simple Material

Use solid-color materials (based on each material's *Simplified Color*) instead of per-vertex materials. Useful for very distant LODs where texture detail would be wasted.

## Direction Culling

If **Enable Direction Cull** is on, back-facing triangles are culled based on the current camera direction when the chunk is built. **Direction Cull Tolerance** is a dot-product threshold: 0.0 = only front-facing triangles (a 90° cone around the view direction), −1.0 = keep everything (culling effectively disabled). Default −0.5. **Direction Cull Regen Threshold** controls when a significant camera-direction change triggers a re-mesh (default 0.5).

Only useful on layers with lots of polygons that are often out of view (e.g., the inside of a planet). Adds mesh rebuild cost on camera motion.

---

# Shape Debug

## Debug Material

Overrides all materials on this layer with a single debug material. Handy for checking which layer a given piece of terrain is coming from during development.

![Debug](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/dbfb9415-8138-48ec-b78a-2f794c6c0891)
![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/013e1578-b0dc-4e18-a3bf-d1bc6db960fd)

---

# Instanced Mesh Collision

## Instanced Mesh Collision / Profile Name / Enabled

Mirror of the Shape Collisions section, but for ISM instances (the meshes spawned in blocks via [World Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-meshes)). Recommended to enable only on the finest layer. Smaller meshes can otherwise get very expensive very fast.

---

# Instanced Mesh Shape Shadows

## Instanced Mesh Shadows

Whether ISM instances cast shadows on this layer. Recommended on the two finest layers only, ISM shadows on coarser layers cost more than they contribute visually.

## Affect Lumen ISM

Whether ISM instances participate in Lumen / Distance Fields on this layer.

---

# Optimization notes

Polygon and memory counts multiply fast across layers. A few rules of thumb:

- **Collisions and shadows only on the finest two layers.** Everything else is visual.
- **Multi-material and deco meshes only on the finest layer(s)** unless you measure otherwise.
- **Raise ChunkSizeMulti on coarser layers** (e.g., 2.0, 3.0) to have fewer chunks for a given range. That trades per-chunk work for fewer chunks. Often a big win.
- **Watch for cache staleness.** Changing Chunk Block Size, Block Size Multi, or Chunk Size Multi invalidates the on-disk cache, the generator detects this via a checksum.
- **Monitor with [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).** `MeshPoints` and `PolyCount` per layer are the fastest tells for where memory or GPU time is going.

---

# Where to go next

- **The actor that consumes this table**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).
- **Where the table is referenced**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition), uses this table for the LOD list.
- **Per-geometry-type options**: [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools).
- **Visual editor for this table**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window), recommended.
- **Multi-material shader**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools), builds the master material for *Use Multi Material*.
