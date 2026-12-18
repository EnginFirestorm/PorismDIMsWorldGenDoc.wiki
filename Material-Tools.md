# Material Tools

A voxel world looks blocky out of the box, with hard seams wherever two materials meet. The plugin replaces that with a multi-material system that smoothly blends materials across the corners of each triangle, so grass fades into dirt, stone gives way to sand, and snow stipples onto rock without any visible boundary. The blending happens per pixel and reads packed per-vertex data the generator already writes during meshing, you never touch the vertex data yourself.

<p><img width="896" alt="A slope of the multi-material example map, once with one material per block and hard seams between them, once drawn through the generated master material that blends them per pixel" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Material-Tools/hard-seams-and-blended.jpg" /></p>

Setting all of that up by hand would mean wiring slot blends, vertex factory data, and per-axis projections through dozens of material nodes. The Material Tools described on this page take care of two parts of that job:

1. The **Build Multi-Material** button in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) takes a Multi-Material group of materials or Material Instances and generates the master material with all slots already wired up. The build stores it in the group, and every layer with Use Multi Material draws with it, so there is nothing left to assign.
2. Eight **custom Material Expression nodes** expose the underlying voxel data (per-vertex material weights, polygon normals, triplanar UVs, mesh-relative bounds) to your shaders, in case you want to author a custom master material instead.

You almost never need to wire these by hand: the Build Multi-Material button does the whole assembly for you. The expression nodes are just there as building blocks when you want a master material the automated build does not produce.

---

# Part 1, Build Multi-Material

## Where to find it

The button lives inside the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window): open the window, navigate to **Resources** in the left tree, expand **Multi-Material Groups**, and pick a group. The group's detail editor in the right panel ends with the **Build Multi-Material** button, right below the **Generated Material** field and the line that shows the group's slot range.

<p><img width="896" alt="The detail editor of a Multi-Material Group with the Build Multi-Material button marked, and Rebuild All Multi-Materials above the group list" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Material-Tools/build-multi-material-button.png" /></p>

If the group is empty, fill it first by adding materials or Material Instances through the same panel. Once the group has at least one material, the button is the next click.

The Multi-Material Groups list has a second button for later: **Rebuild All Multi-Materials** rebuilds every group that already has a Generated Material, into the folder where that asset lives. **Each target folder is cleared before it is regenerated: every asset in it and in its subfolders is deleted**, after a confirmation. That holds for the per-group button as well, so give the generated materials a folder of their own and keep nothing else in it. Groups without a Generated Material are skipped, those need the per-group button once, because it asks for a folder.

## What it does

Pressing **Build Multi-Material** walks through the group and produces these assets:

1. For each material in the group, a **Material Function** named after it with `_MF` at the end. It mirrors the material's node network, and the parameter overrides of a Material Instance are baked into it.
2. A **master material** named `M_ChunkMultiMaterial_G` plus the index of the group, with one Material Function slot per group entry (up to the group's 256-slot limit) and the **Chunk Material Blend** expression already wired into the slots.
3. The new functions are bound into the master's slots, so the master is ready to render the moment it is generated.

The master material is then assigned automatically to the *Generated Multi Material* field on the [Multi-Material Group](Multi-Material-and-Seamless-Material-Blending#material-groups) entry, and you point a LOD layer at it via [Use Multi Material](LOD-and-View-Range#use-multi-material) on the [LOD detail editor](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section).

When the button asks for an output folder it is asking where the generated assets should land in the Content Browser. After that, the build is one click away from a usable master material.

<p><img width="896" alt="The output folder after a build of a group with three materials: one Material Function per material with _MF at the end of its name, and the master material M_ChunkMultiMaterial_G0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Material-Tools/build-output.png" /></p>

## Group settings the build reads

Five rows of the group decide what kind of master material comes out, next to the Blend Mode, Two Sided and Shading Model the build reads as well. All of them take effect with the next build, so press **Build Multi-Material** again after changing one.

- **Height Blend**: where materials meet, each one's height decides which shows. A pebble or a moss cushion rises over the earth beside it instead of fading into it. A material's height is its height map, on the plugin's ground master *M_GlobalWithNormal* that is the **HeightMap** texture with **ActivateHeightMapTXT** on.
- **Height Blend Strength**: how much a material's height counts against its blend share. `0` blends by share only. Shown only with Height Blend on.
- **Height Blend Depth**: the width of the height transition. Small values let the higher material cut off sharply, larger ones are softer. Shown only with Height Blend on.
- **World Position Offset**: on, the group keeps its materials' World Position Offset as soon as one of them uses it, and every vertex moves by its own material's offset. Off, the offsets are dropped. A group never carries it together with Height Blend. Whether a LOD layer evaluates the offset at all is that layer's [Terrain World Position Offset](LOD-and-View-Range#terrain-world-position-offset).
- **Texture Layout**: how the generated material reads its materials' textures. *Separate* samples each material's own textures as they are. *Packed (Colour + Height)* packs a material's colour and height into one texture, one texture fewer per material, for groups that reach DirectX 12's limit of 64 textures per shader. *Texture Arrays* puts each texture role of the whole group into one array, three textures however many materials, at the price that an array streams as a whole. Packed and arrays take materials of the plugin's ground master with a height map. The build makes their textures in its output folder and leaves your own materials untouched.

The build carries every material attribute of a slot into the blend, Anisotropy and Tangent included.

## Backend API

If you need to script the same workflow from Blueprint or C++ (for example, in a build pipeline), the underlying work is exposed by a Blueprint-callable function library:

| Function | Purpose |
|----------|---------|
| `BuildMultiMaterialForGroup` | Full end-to-end pipeline for one group: convert inputs, generate master, bind. |
| `BuildMultiMaterialForGroupWithHeight` | The same pipeline with height blending. |
| `ConvertMaterialInstanceToFunction` | One-shot Material Instance to Material Function and Material Function Instance. |
| `BatchConvertMaterialInstances` | Run the conversion across a list of Material Instances. |
| `GenerateMasterMaterial` | Build a master material with the Chunk Material Blend expression and its full 256-slot switch network already wired. |
| `BindMaterialFunctionsToMaster` | Wire existing Material Function Instances into a master's slot parameters. |

For a one-line "take this group and give me a ready-to-use master material" call, use `BuildMultiMaterialForGroup`. The button in the window runs the same pipeline with the group's own settings from above. The other entry points exist for cases where you want to do part of the work and skip the rest.

---

# Part 2, Custom Material Expression nodes

All eight nodes appear in the normal material-editor palette under the plugin's category. Every node's inputs/outputs and when-to-use it are listed below.

---

## 1. Chunk Material Blend, 256-slot multi-material selector

The core of the multi-material rendering. Reads packed per-vertex data out of the chunk vertex factory's TexCoords and exposes it as ordinary material-editor pins so downstream logic can blend.

### Inputs

- `MaterialSlots[]`: up to **256** material-attribute inputs, one per material slot in the group. Each slot is typically a Material Function that renders *that material* (its diffuse, roughness, normal, and so on).
- Internally: 7 packed TexCoords from the chunk vertex factory supply per-vertex material IDs, per-corner blend weights, and barycentric coordinates. You do not have to wire these, the vertex factory does.

<p><img width="337" alt="The upper part of the Chunk Material Blend node in the Material Editor: the first of its 256 Material Slot inputs on the left, its outputs on the right" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Material-Tools/chunk-material-blend-node.png" /></p>

### Outputs (27 total)

| Index | Output |
|-------|--------|
| 0 to 3 | The four materials that meet at **Vertex 0**. |
| 4 to 7 | The four materials that meet at **Vertex 1**. |
| 8 to 11 | The four materials that meet at **Vertex 2**. |
| 12 to 15 | Blend weights for Vertex 0 (W0, W1, W2, W3). |
| 16 to 19 | Blend weights for Vertex 1. |
| 20 to 23 | Blend weights for Vertex 2. |
| 24 to 26 | Barycentric weights for V0, V1, V2, interpolated from 0 to 1 across the triangle. |

That is: three vertices x four material picks per vertex = twelve material-attribute streams, plus the weights that say how to combine them.

### When to use

Multi-material voxel terrain where each triangle can pull from up to 12 corner picks (4 per vertex), drawn from the group's slot pool, blended smoothly across the triangle.

### Performance note

ALL connected material functions are evaluated for EVERY pixel, this is standard shader-compiler behavior, not a bug of the node. What matters for frame time is the **total unique-texture count and ALU cost** of the connected functions, not the slot count per se.

- Cheap slots (shared atlas textures, simple UV math) scale fine to 256 slots.
- Expensive slots (per-slot procedural noise, bespoke HLSL) can hit shader-compile timeouts or tank frame times long before 256.

Start with 8 to 16 slots, profile, and grow from there.

---

## 2. Chunk Blend Alphas, cascading-lerp alpha converter

Converts the four per-corner weights that **Chunk Material Blend** outputs into three cascading lerp alphas, ready to feed a chain of `Lerp` nodes for final color blending.

### Inputs (15)

- Vertex 0 weights: W0, W1, W2, W3.
- Vertex 1 weights: W0, W1, W2, W3.
- Vertex 2 weights: W0, W1, W2, W3.
- Barycentric weights: V0, V1, V2.

### Outputs (12)

Per vertex: three lerp alphas.

- `Alpha1 = W1 / (W0 + W1)`
- `Alpha2 = W2 / (W0 + W1 + W2)`
- `Alpha3 = W3 / (W0 + W1 + W2 + W3)`

Plus the three barycentric values passed through for use downstream.

### When to use

Feeding **Chunk Material Blend** output into a standard cascading `Lerp` chain. The alphas are pre-normalized so your lerp chain does not need divisions.

### Pattern

Per vertex:

```
Lerp(M0, M1, Alpha1) -> Lerp(result, M2, Alpha2) -> Lerp(result, M3, Alpha3)
```

Repeat for V0, V1, V2, then blend the three results across the triangle with the barycentric outputs.

---

## 3. Mesh Relative Position

Exposes the bounds of the mesh being rendered. Works with Static Meshes, Instanced Static Meshes (ISM), and Hierarchical ISM (HISM), for ISM/HISM the bounds are **per-instance**.

### Inputs

None.

### Outputs

| Output | Meaning |
|--------|---------|
| `BoundsSize` | Local-space extents (width, height, depth). |
| `BoundsMin` | Local-space minimum corner. |
| `BoundsMax` | Local-space maximum corner. |

### When to use

- Normalizing UVs to a 0 to 1 range relative to the mesh's own size (useful for tri-planar and world-aligned patterns that should stay consistent regardless of mesh scale).
- Object-size-adaptive procedurals, a small rock and a huge boulder can share the same shader and still look correct if you divide by `BoundsSize`.

---

## 4. Polygon Normal WS

Computes the polygon's own flat-face normal using screen-space derivatives (`ddx` / `ddy`) rather than the interpolated vertex normal. Perfect for triplanar mapping and faceted looks.

### Inputs

None.

### Outputs

| Output | Meaning |
|--------|---------|
| `World` | Polygon normal in world space. Use for world-space triplanar mapping. |
| `Local` | Polygon normal in object / local space. Useful for rotated or scaled meshes and physics-aligned texturing. |

Both are computed from the same `ddx` / `ddy` derivatives, pick whichever pin matches the space your downstream nodes expect.

### Properties

| Property | Effect |
|----------|--------|
| `Camera Facing` | Flips the normal to always point toward the camera. Useful for double-sided geometry where you want the lit side facing out. |
| `High Precision` | Reserved property. It changes nothing yet, the shader compile path uses the default derivative form. Treat this as a no-op until the high-precision branch ships. |

### When to use

- **Triplanar mapping**: feed this into any of the **Triplanar Mapping** nodes below.
- **Flat-shaded / faceted looks**: bypass per-vertex normal smoothing for a stylized voxel look.
- **Cube-face axis detection**: combine with a `dot` against world axes to pick which face of a cube you are on and branch material logic accordingly.

---

## 5. Triplanar Mapping Blend, smooth blend

The standard high-quality triplanar setup: three axis UVs plus smoothly-interpolated blend weights.

### Inputs

| Input | Required? | Meaning |
|-------|-----------|---------|
| `Normal` | yes | Surface normal, typically from `PolygonNormalWS`. |
| `WorldPosition` | yes | World-space position, typically the built-in `AbsoluteWorldPosition`. |
| `Sharpness` | no (default 1.0) | Exponent applied to the absolute normal before normalization. |

### Outputs

| Output | Meaning |
|--------|---------|
| `UV_X` | YZ UV (used when the X axis dominates). |
| `UV_Y` | XZ UV (used when the Y axis dominates). |
| `UV_Z` | XY UV (used when the Z axis dominates). |
| `Weights` | RGB weights, sum normalized to 1. |

### Blend math

```
absN = abs(Normal)
weights = pow(absN, Sharpness)
weights /= dot(weights, 1)
```

Higher `Sharpness` -> harder transitions between axes. Typical values:

- `1.0` -> soft, even blend (default).
- `4.0` -> clearly dominant axis with a short feathered edge.
- `16.0+` -> very hard edges, close to binary.

<p><img width="896" alt="The Weights output on a sphere for Sharpness 1, 4 and 16, computed from the blend math above: red is the share of the X projection, green of Y, blue of Z. At 1 the three fade into each other over the whole sphere, at 4 each axis owns its side with a soft seam, at 16 the seams are almost hard lines" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Material-Tools/triplanar-sharpness.jpg" /></p>

### When to use

High-quality voxel terrain where you want continuous texture transitions between faces, no visible seams on curved parts of the mesh, gradual handoff between top and side textures.

---

## 6. Triplanar Mapping Hard, single-axis selection

Cheaper triplanar: picks the single dominant axis and returns one UV set.

### Inputs

- `Normal`
- `WorldPosition`

### Output

A single UV for the dominant axis only.

### When to use

- A clean faceted look where you **want** hard seams between adjacent faces.
- Performance-critical voxel rendering where you don't have room for three texture samples.

---

## 7. Triplanar Mapping Hard Multi, three UVs + binary weights

A hybrid between the two: you get per-axis UVs **and** per-axis weights, but the weights are binary (1 on the dominant axis, 0 elsewhere).

### Inputs

- `Normal`
- `WorldPosition`

### Outputs

| Output | Meaning |
|--------|---------|
| `UV_X` | YZ UV. |
| `UV_Y` | XZ UV. |
| `UV_Z` | XY UV. |
| `Weights` | Binary RGB weights (one is 1, the others are 0). |

### When to use

- Custom blending logic on top of raw triplanar data, for example, smoothstep the binary weights yourself, or feed each axis through its own color grading before selecting.
- Per-axis effects such as grass on top, dirt on sides, rock on the bottom: sample three different textures with `UV_X/Y/Z`, color-grade each, then combine with any logic you like using the binary weights as a selector or as the input to a custom smoothing function.

---

## 8. Chunk Height Blend Alphas, height-aware blend

The node behind a group's **Height Blend**. The plain network blends each vertex's four materials by weight and the three vertices by their barycentrics. This node folds both into one share per material and lets each material's height bias it, so where materials meet the higher one shows.

### Inputs (27)

- The twelve weights from **Chunk Material Blend** (four per vertex, three vertices).
- The three barycentric weights.
- Twelve heights, one per material, in the range 0 to 1. A height that is not connected counts as 0.

### Outputs (11)

Eleven running alphas for one `Lerp` chain across the twelve materials: start with the first material, then lerp in each further one with its alpha. The chain ends at the height-weighted average of the twelve.

### Properties

The node carries the group's **Height Blend Strength** and **Height Blend Depth**.

### When to use

In a hand-built master material that should blend by height the way a group with Height Blend does. In a generated master the build places the node for you.

---

# How these fit together

This is the end-to-end path from voxel geometry on the CPU to a shaded pixel on the GPU:

1. The chunk mesher writes per-vertex material IDs and blend weights into packed TexCoords on each triangle.
2. **Chunk Material Blend** reads those TexCoords and picks up to four material slots (from the 256 available in the group) for each of the triangle's three vertices. It outputs twelve material-attribute streams, twelve weights, and three barycentric values.
3. **Chunk Blend Alphas** converts the weight groups into cascading lerp alphas (Alpha1, Alpha2, Alpha3 per vertex).
4. A cascading chain of `Lerp` nodes blends the four materials of each vertex using those alphas, producing three intermediate material-attribute streams (one per vertex).
5. The three barycentric outputs then interpolate those three streams across the triangle, smooth transitions between vertices.
6. On the sampling side, **Polygon Normal WS** provides the per-polygon normal that drives any of the triplanar variants (**Triplanar Mapping Blend**, **Hard**, or **Hard Multi**) so individual material functions in each slot can pull UVs without a seam regardless of the face's orientation.
7. The final blended material attributes are wired into the master material's output.

Visually:

```
                 TexCoords (mesher)
                        |
                 ChunkMaterialBlend
                 /       |       \
          Weights  Materials  Barycentrics
                 \       |       /
                 ChunkBlendAlphas
                        |
               Cascading Lerp chain
                        |
              Barycentric interpolation
                        |
                  Master Material out
```

Meanwhile inside each slot:

```
PolygonNormalWS  +  AbsoluteWorldPosition
                  |
   TriplanarMappingBlend / Hard / HardMulti
                  |
     Texture samples (one per axis)
                  |
      Blended albedo / roughness / normal
```

And finally, the practical takeaway: **all of this machinery is auto-generated for you by the Build Multi-Material button** described in Part 1. You rarely build the master material from scratch: you fill the group and press the button. Building a master by hand is only needed when you want customizations the automated build does not produce (for example, a non-standard blend section or extra post-blend effects).

---

## Where to go next

- **Hooking the master material into your world**: [Multi-Material, Material Groups](Multi-Material-and-Seamless-Material-Blending#material-groups), where the generated master material gets registered.
- **Per-LOD multi-material setup**: [LOD and View Range, Use Multi Material](LOD-and-View-Range#use-multi-material), turning multi-material on per LOD layer.
- **The visual editor that hosts the Build Multi-Material button**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).
- **Editor sculpting and material picking**: [Editor Modes, Brush](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#brush), which reads from the same material list.
