# Material Tools

The plugin ships material-editing tooling that goes beyond what the stock Unreal material editor provides. Specifically, there are two things you get on top of the usual workflow:

1. A dedicated **Material Converter Window** for turning Material Instances into Material Functions (and auto-generating the master material that binds them together for chunk-based multi-material rendering).
2. Seven **custom Material Expression nodes** — building blocks that surface voxel-specific data (per-vertex material weights, polygon normals, triplanar UVs, mesh-relative bounds) to your shaders.

You almost never need to wire these by hand — the Material Converter Window does the whole dance for you — but the pieces are exposed as normal material nodes so you can build custom networks when you need finer control.

---

# Part 1 — The Material Converter Window

## Opening the window

`Window → Porism Tools → Material Function Converter`

The same "Porism Tools" submenu also hosts the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window). Both entries are registered automatically when the editor module loads.

## What it does

Chunk-based voxel rendering needs a single master material that can choose between many sub-materials *per pixel*, driven by per-vertex material IDs and blend weights. Building that master material and the per-material function wrappers by hand is tedious and error-prone. The converter window automates it:

1. For each selected **Material Instance (MI)** in the Content Browser, it creates a matching **Material Function (MF)** with the same node network and a **Material Function Instance (MFI)** carrying the MI's parameter overrides.
2. It generates a **Master Material** with N slots, each exposed as a Material Function parameter (`MF_Slot_0` … `MF_Slot_{N-1}`, up to 256).
3. It wires the **Chunk Material Blend** expression into those slots and (optionally) the blend logic that follows it.
4. It binds the newly-created MFIs into the master's slots, so you can drop the master material onto your ChunkWorld and be done.

## Main operations

### Convert MI → MF/MFI (single or batch)

For each selected Material Instance the window will:

- Extract the parameter overrides from the MI.
- Create a new Material Function that mirrors the MI's network.
- Create a Material Function Instance with the copied parameters.
- Name the outputs based on the source: an MI called `MI_Grass` produces `MI_Grass_MF`.

### Generate Master Material

Creates a `UMaterial` with:

- N Material Function parameters (slots 0 through N-1, configurable from 1 to 256, default 8).
- A **Chunk Material Blend** expression connected to every slot.
- Optional blend logic for smooth per-corner transitions (see *Generate Blend Logic* below).

## UI elements

| Field | What it controls |
|-------|------------------|
| Selection panel | Shows how many Material Instances you currently have selected. **Select** refreshes from the current Content Browser selection; **Clear** empties the working list. |
| Output Path | Folder for the generated MFs and MFIs. Default: `/Game/Materials/Functions`. A folder picker is next to the field. |
| Master Material Output Path | Folder for the generated master material. |
| Master Material Name | File name for the master material. Default: `M_ChunkMaster`. |
| Number of Slots | Spinner, 1 to 256, default 8. Determines how many `MF_Slot_N` parameters the master material exposes. |
| Generate Blend Logic | Checkbox. When on, the generator inserts the standard cascading-lerp blend downstream of `ChunkMaterialBlend` so the master material is ready to render out of the box. Turn off if you want to hand-wire the blend section yourself. |
| **Convert Batch** | Runs the MI → MF/MFI conversion for every selected MI. |
| **Generate Master Material** | Creates (or overwrites) the master material and binds any compatible MFIs in the Output Path folder to its slots. |

## Backend API

If you need to script any of this, the underlying work is done by a Blueprint-callable function library whose key entry points are:

| Function | Purpose |
|----------|---------|
| `ConvertMaterialInstanceToFunction()` | One-shot MI → MF + MFI. |
| `GenerateMasterMaterial()` | Build the master material with N slots and (optionally) blend logic. |
| `BatchConvertMaterialInstances()` | Run `ConvertMaterialInstanceToFunction` across a set of MIs. |
| `BuildMultiMaterialForGroup()` | Full end-to-end pipeline — scan inputs, convert, generate master, bind. |
| `BindMaterialFunctionsToMaster()` | Wire existing Material Function Instances into a master's slot parameters. |

Use `BuildMultiMaterialForGroup()` when you want a one-line "take these MIs and give me a ready-to-use master material" call.

---

# Part 2 — Custom Material Expression nodes

All seven nodes appear in the normal material-editor palette under the plugin's category. Every node's inputs/outputs and when-to-use it are listed below.

---

## 1. Chunk Material Blend — 256-slot multi-material selector

The core of chunk multi-material rendering. Reads packed per-vertex data out of the chunk vertex factory's TexCoords and exposes it as ordinary material-editor pins so downstream logic can blend.

### Inputs

- `MaterialSlots[]` — up to **256** material-attribute inputs, one per available voxel material. Each slot is typically a Material Function that renders *that material* (its diffuse, roughness, normal, and so on).
- Internally: 7 packed TexCoords from the chunk vertex factory supply per-vertex material IDs, per-corner blend weights, and barycentric coordinates. You do not have to wire these — the vertex factory does.

### Outputs (27 total)

| Index | Output |
|-------|--------|
| 0 – 3 | Four material attributes for the four corners of **Vertex 0**. |
| 4 – 7 | Four material attributes for the four corners of **Vertex 1**. |
| 8 – 11 | Four material attributes for the four corners of **Vertex 2**. |
| 12 – 15 | Blend weights for Vertex 0 (W0, W1, W2, W3). |
| 16 – 19 | Blend weights for Vertex 1. |
| 20 – 23 | Blend weights for Vertex 2. |
| 24 – 26 | Barycentric weights for V0, V1, V2, interpolated 0–1 across the triangle. |

That is: three vertices × four material picks per vertex = twelve material-attribute streams, plus the weights that say how to combine them.

### When to use

Multi-material voxel terrain where a single voxel can pull from a palette of up to 256 materials, with up to four selected materials per corner, blended smoothly across each triangle.

### Performance note

ALL connected material functions are evaluated for EVERY pixel — this is standard shader-compiler behaviour, not a bug of the node. What matters for frame time is the **total unique-texture count and ALU cost** of the connected functions, not the slot count per se.

- Cheap slots (shared atlas textures, simple UV math) scale fine to 256 slots.
- Expensive slots (per-slot procedural noise, bespoke HLSL) can hit shader-compile timeouts or tank frame times long before 256.

Start with 8–16 slots, profile, and grow from there.

---

## 2. Chunk Blend Alphas — cascading-lerp alpha converter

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

Exposes the bounds of the mesh being rendered. Works with Static Meshes, Instanced Static Meshes (ISM), and Hierarchical ISM (HISM) — for ISM/HISM the bounds are **per-instance**.

### Inputs

None.

### Outputs

| Output | Meaning |
|--------|---------|
| `BoundsSize` | Local-space extents (width, height, depth). |
| `BoundsMin` | Local-space minimum corner. |
| `BoundsMax` | Local-space maximum corner. |

### When to use

- Normalising UVs to a 0–1 range relative to the mesh's own size (useful for tri-planar and world-aligned patterns that should stay consistent regardless of mesh scale).
- Object-size-adaptive procedurals — a small rock and a huge boulder can share the same shader and still look correct if you divide by `BoundsSize`.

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

- **Triplanar mapping** — feed this into any of the **Triplanar Mapping** nodes below.
- **Flat-shaded / faceted looks** — bypass per-vertex normal smoothing for a stylised voxel look.
- **Cube-face axis detection** — combine with a `dot` against world axes to pick which face of a cube you are on and branch material logic accordingly.

---

## 5. Triplanar Mapping Blend — smooth blend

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

Higher `Sharpness` → harder transitions between axes. Typical values:

- `1.0` → soft, even blend (default).
- `4.0` → clearly dominant axis with a short feathered edge.
- `16.0+` → very hard edges, close to binary.

### When to use

High-quality voxel terrain where you want continuous texture transitions between faces — no visible seams on curved parts of the mesh, gradual handoff between top and side textures.

---

## 6. Triplanar Mapping Hard — single-axis selection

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

## 7. Triplanar Mapping Hard Multi — three UVs + binary weights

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

- Custom blending logic on top of raw triplanar data — for example, smoothstep the binary weights yourself, or feed each axis through its own colour grading before selecting.
- Per-axis effects such as grass on top, dirt on sides, rock on the bottom: sample three different textures with `UV_X/Y/Z`, colour-grade each, then combine with any logic you like using the binary weights as a selector or as the input to a custom smoothing function.

---

# How these fit together

This is the end-to-end path from voxel geometry on the CPU to a shaded pixel on the GPU:

1. The chunk mesher writes per-vertex material IDs and blend weights into packed TexCoords on each triangle.
2. **Chunk Material Blend** reads those TexCoords and picks up to four material slots (from the 256 available) for each of the triangle's three vertices. It outputs twelve material-attribute streams, twelve weights, and three barycentric values.
3. **Chunk Blend Alphas** converts the weight groups into cascading lerp alphas (Alpha1, Alpha2, Alpha3 per vertex).
4. A cascading chain of `Lerp` nodes blends the four materials of each vertex using those alphas, producing three intermediate material-attribute streams (one per vertex).
5. The three barycentric outputs then interpolate those three streams across the triangle — smooth transitions between vertices.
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

And finally, the practical takeaway: **all of this machinery is auto-generated for you by the Material Converter Window** described in Part 1. You rarely build the master material from scratch — you convert your MIs, press *Generate Master Material*, and drop the result onto the ChunkWorld. Building a master by hand is only needed when you want customisations that the generator does not expose (for example, a non-standard blend section or extra post-blend effects).

---

## Where to go next

- **Hooking the master material into your world**: [World Generator Definition — Multi-Material Groups](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#multi-material-groups) — where the generated master material gets registered.
- **Per-LOD multi-material setup**: [World Chunks Data Table — multi-material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) — turning multi-material on per LOD layer.
- **Visual editor for the whole pipeline**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).
- **Editor sculpting and material picking**: [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes) — the brush mode reads from the same material list.
