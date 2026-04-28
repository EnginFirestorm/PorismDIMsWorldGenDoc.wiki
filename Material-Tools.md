# Material Tools

A voxel world looks blocky out of the box, with hard seams wherever two materials meet. The plugin replaces that with a multi-material system that smoothly blends materials across the corners of each triangle, so grass fades into dirt, stone gives way to sand, and snow stipples onto rock without any visible boundary. The blending happens per pixel and reads packed per-vertex data the generator writes for free; you never touch the vertex data yourself.

Setting all of that up by hand would mean wiring slot blends, vertex factory data, and per-axis projections through dozens of material nodes. The Material Tools described on this page take care of two parts of that job:

1. The **Build Multi-Material** button in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) takes a Multi-Material group of Material Instances and generates the master material with all slots already wired up, ready to drop on the ChunkWorld.
2. Seven **custom Material Expression nodes** expose the underlying voxel data (per-vertex material weights, polygon normals, triplanar UVs, mesh-relative bounds) to your shaders, in case you want to author a custom master material instead.

You almost never need to wire these by hand: the Build Multi-Material button does the whole assembly for you. The expression nodes are just there as building blocks when you want a master material the automated build does not produce.

---

# Part 1, Build Multi-Material

## Where to find it

The button lives inside the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window): open the window, navigate to **Resources** in the left tree, expand **Multi-Material Groups**, and pick a group. The group's header in the right panel shows a **Build Multi-Material** button next to the group's name and slot count.

If the group is empty, fill it first by adding Material Instance entries through the same panel. Once the group has at least one material, the button is the next click.

## What it does

Pressing **Build Multi-Material** walks through the group and produces three kinds of assets:

1. For each Material Instance in the group, a matching **Material Function** that mirrors the instance's node network and a **Material Function Instance** carrying the parameter overrides.
2. A **master material** with one Material Function slot per group entry (up to the group's 256-slot limit), with the **Chunk Material Blend** expression already wired into the slots.
3. The newly-created Material Function Instances are bound back into the master's slots, so the master is ready to render the moment it is generated.

The master material is then assigned automatically to the *Generated Multi Material* field on the [Multi-Material Groups](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#multi-material-groups) entry, and you point a LOD layer at it via [Use Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) on the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).

When the button asks for an output folder it is asking where the generated assets should land in the Content Browser. After that, the build is one click away from a usable master material.

## Backend API

If you need to script the same workflow from Blueprint or C++ (for example, in a build pipeline), the underlying work is exposed by a Blueprint-callable function library:

| Function | Purpose |
|----------|---------|
| `BuildMultiMaterialForGroup` | Full end-to-end pipeline for one group: convert inputs, generate master, bind. This is what the button itself calls. |
| `ConvertMaterialInstanceToFunction` | One-shot Material Instance to Material Function and Material Function Instance. |
| `BatchConvertMaterialInstances` | Run the conversion across a list of Material Instances. |
| `GenerateMasterMaterial` | Build a master material with N slots and the Chunk Material Blend expression. |
| `BindMaterialFunctionsToMaster` | Wire existing Material Function Instances into a master's slot parameters. |

For a one-line "take this group and give me a ready-to-use master material" call, use `BuildMultiMaterialForGroup`. The other entry points exist for cases where you want to do part of the work and skip the rest.

---

# Part 2, Custom Material Expression nodes

All seven nodes appear in the normal material-editor palette under the plugin's category. Every node's inputs/outputs and when-to-use it are listed below.

---

## 1. Chunk Material Blend, 256-slot multi-material selector

The core of the multi-material rendering. Reads packed per-vertex data out of the chunk vertex factory's TexCoords and exposes it as ordinary material-editor pins so downstream logic can blend.

### Inputs

- `MaterialSlots[]`: up to **256** material-attribute inputs, one per material slot in the group. Each slot is typically a Material Function that renders *that material* (its diffuse, roughness, normal, and so on).
- Internally: 7 packed TexCoords from the chunk vertex factory supply per-vertex material IDs, per-corner blend weights, and barycentric coordinates. You do not have to wire these, the vertex factory does.

### Outputs (27 total)

| Index | Output |
|-------|--------|
| 0, 3 | Four material attributes for the four corners of **Vertex 0**. |
| 4, 7 | Four material attributes for the four corners of **Vertex 1**. |
| 8, 11 | Four material attributes for the four corners of **Vertex 2**. |
| 12, 15 | Blend weights for Vertex 0 (W0, W1, W2, W3). |
| 16, 19 | Blend weights for Vertex 1. |
| 20, 23 | Blend weights for Vertex 2. |
| 24, 26 | Barycentric weights for V0, V1, V2, interpolated 0, 1 across the triangle. |

That is: three vertices x four material picks per vertex = twelve material-attribute streams, plus the weights that say how to combine them.

### When to use

Multi-material voxel terrain where each triangle can pull from up to 12 corner picks (4 per vertex), drawn from the group's slot pool, blended smoothly across the triangle.

### Performance note

ALL connected material functions are evaluated for EVERY pixel, this is standard shader-compiler behaviour, not a bug of the node. What matters for frame time is the **total unique-texture count and ALU cost** of the connected functions, not the slot count per se.

- Cheap slots (shared atlas textures, simple UV math) scale fine to 256 slots.
- Expensive slots (per-slot procedural noise, bespoke HLSL) can hit shader-compile timeouts or tank frame times long before 256.

Start with 8, 16 slots, profile, and grow from there.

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

Feeding **Chunk Material Blend** output into a standard cascading `Lerp` chain. The alphas are pre-normalised so your lerp chain does not need divisions.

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

- Normalising UVs to a 0, 1 range relative to the mesh's own size (useful for tri-planar and world-aligned patterns that should stay consistent regardless of mesh scale).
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

Both are computed from the same `ddx` / `ddy` derivatives; pick whichever pin matches the space your downstream nodes expect.

### Properties

| Property | Effect |
|----------|--------|
| `Camera Facing` | Flips the normal to always point toward the camera. Useful for double-sided geometry where you want the lit side facing out. |
| `High Precision` | Reserved property. It currently only annotates the node caption with `[HQ]`; the shader compile path still uses the default derivative form. Treat this as a no-op until the high-precision branch ships. |

### When to use

- **Triplanar mapping**: feed this into any of the **Triplanar Mapping** nodes below.
- **Flat-shaded / faceted looks**: bypass per-vertex normal smoothing for a stylised voxel look.
- **Cube-face axis detection**: combine with a `dot` against world axes to pick which face of a cube you are on and branch material logic accordingly.

---

## 5. Triplanar Mapping Blend, smooth blend

The standard high-quality triplanar setup: three axis UVs plus smoothly-interpolated blend weights.

### Inputs

| Input | Required? | Meaning |
|-------|-----------|---------|
| `Normal` | yes | Surface normal, typically from `PolygonNormalWS`. |
| `WorldPosition` | yes | World-space position, typically the built-in `AbsoluteWorldPosition`. |
| `Sharpness` | no (default 1.0) | Exponent applied to the absolute normal before normalisation. |

### Outputs

| Output | Meaning |
|--------|---------|
| `UV_X` | YZ UV (used when the X axis dominates). |
| `UV_Y` | XZ UV (used when the Y axis dominates). |
| `UV_Z` | XY UV (used when the Z axis dominates). |
| `Weights` | RGB weights, sum normalised to 1. |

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
- Performance-critical voxel rendering where you cannot afford three texture samples.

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

- Custom blending logic on top of raw triplanar data, for example, smoothstep the binary weights yourself, or feed each axis through its own colour grading before selecting.
- Per-axis effects such as grass on top, dirt on sides, rock on the bottom: sample three different textures with `UV_X/Y/Z`, colour-grade each, then combine with any logic you like using the binary weights as a selector or as the input to a custom smoothing function.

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

And finally, the practical takeaway: **all of this machinery is auto-generated for you by the Build Multi-Material button** described in Part 1. You rarely build the master material from scratch: you fill the group, press the button, and drop the result onto the ChunkWorld. Building a master by hand is only needed when you want customisations the automated build does not produce (for example, a non-standard blend section or extra post-blend effects).

---

## Where to go next

- **Hooking the master material into your world**: [World Generator Definition, Multi-Material Groups](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#multi-material-groups), where the generated master material gets registered.
- **Per-LOD multi-material setup**: [World Chunks Data Table, multi-material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table), turning multi-material on per LOD layer.
- **The visual editor that hosts the Build Multi-Material button**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).
- **Editor sculpting and material picking**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes), the brush mode reads from the same material list.
