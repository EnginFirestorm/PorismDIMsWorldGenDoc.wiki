# Collisions

The generator builds collision geometry per LOD layer alongside the rendered mesh. Several algorithms are available so you can pick the one that matches the chunk type and the kind of physics interactions your game needs.

## Algorithms

- **Box (greedy box merge)**: combines axis-aligned blocks into the smallest possible set of box bodies. Cheap, fast queries, ideal for [ChunkBasic](Shape-Generation#chunkbasic) and other cubic chunk types.
- **Convex**: convex tetrahedra. Works for beveled and crumpled [ChunkCubic](Shape-Generation#chunkcubic) and [ChunkSmooth](Shape-Generation#chunksmooth) chunks where the surface is no longer axis-aligned.
- **HexBox**: 3 rotated box primitives per hex column. Fastest variant for [ChunkHexagonal](Shape-Generation#chunkhexagonal) terrain, requires a roughly equilateral hex shape (about 10% X/Y scale ratio tolerance).
- **HexBox5**: 5 box primitives per hex column. Works with non-equilateral hex geometry at the cost of more collision bodies per chunk.

The choice is made per LOD layer, so you can have a different algorithm on the playing surface than on the distant layers. The full set of fields and their picker is in the [Collision group](#per-lod-collision-settings) below.

## What each algorithm reads

The two families do not look at the same geometry, and on smoothed terrain that difference is the whole story.

**Box**, **HexBox** and **HexBox5** read the voxel occupancy grid directly. They never look at the rendered mesh, so none of the [Smooth Block](Shape-Generation#chunksmooth) or [Cubic Block](Shape-Generation#chunkcubic) polish options reach them. Poly Density, [Refine Passes](Shape-Generation#refine-passes), Crumple and Bevels change what you see and leave collision as a blocky shell underneath.

**Convex** builds one tetrahedron per rendered triangle, taken from the finished vertex buffer after refinement and crumple have already moved the vertices. It therefore follows the visible surface exactly, triangle for triangle, and every polish option that moves a vertex is reflected in the collision. Soft Normals is the one exception on both paths, it only averages normals and never moves a vertex, so it stays purely on the render side.

That is why smoothed terrain wants Convex. The cost side is that Convex bodies are numerous, and the **Max Collision Shapes Per Body** split on the generator actor (default `512`), which cuts an oversized collision profile into several evenly sized bodies, applies to the plain **Box** path only. HexBox and HexBox5 ship pre-built shapes that skip the cooking step the split lives in, and a Convex layer keeps one body per material per chunk, both until the planned coplanar-merge rework lands.

![ConvexCollision](https://github.com/user-attachments/assets/86febfd4-637d-45a2-a6e2-af255c8af866)

## Per-LOD collision settings

The [LOD detail editor](WorldGen-Config-Window#4-lod-section) groups the per-layer collision properties under a master Collision toggle. When the master is off, the rest of the fields stay hidden and no collision is generated for the layer. When it is on, the editor reveals:

- **Collision Profile**: the Unreal collision profile name (for example `BlockAll`, `NoCollision`, or any custom profile from your project's `Project Settings -> Engine -> Collision`). Lets you choose per-layer what responds to what.
- **Collision Enabled**: the standard *No Collision* / *Query Only* / *Physics Only* / *Query And Physics* enum. Most voxel games want *Query And Physics* on the active gameplay layer.
- **Collision Type**: one of the [algorithms](#algorithms) listed above. Every layer starts on **Box** regardless of its [Chunk Type](Shape-Generation), so this is one you set yourself. [ChunkSmooth](Shape-Generation#chunksmooth) and beveled or crumpled [ChunkCubic](Shape-Generation#chunkcubic) both want **Convex**, hex layers want **HexBox** or **HexBox5**.
- **Collision Size Offset** (float, -10 to +10, scaled by block factor): grows or shrinks every collision body by this amount. Positive values extend hitboxes outward, negative values shrink them. Rarely needed, a small negative value can shrink bodies slightly to avoid surface penetration issues. On the **Convex** path this field works differently: it only controls how deep the tetrahedra extrude behind the surface, so it cannot pull the collision surface inward and a negative value makes the bodies deeper rather than smaller.

For most games, enable collision generation only on the two finest LOD layers: the one the player walks on and the next one out as a safety net so actors do not fall through during LOD transitions. See [LOD and View Range, Collision](LOD-and-View-Range#collision) for the per-layer recommendation in context.

## Per-material overrides

On top of the per-LOD setting, every material can override the global collision profile and the collision-enabled mode. That lets you keep specific blocks from colliding (water that the player can swim through), give certain materials a custom profile (toxic sludge that triggers damage volumes), or attach unique behavior to a single block type. The material-level settings win over the LOD-level settings when both are present.

Each material in the [Materials list](WorldGen-Config-Window#the-nine-sub-categories) of the WorldGen Config Window has two override fields:

- **Collision Profile Name** (default `BlockAll`): the Unreal profile to use for blocks of this material, overriding the [per-LOD Collision Profile](#per-lod-collision-settings).
- **Collision Enabled** (default `Query And Physics`): the same enum as the per-LOD setting, but applied per material.

Both fields are exposed by the [Materials detail editor](WorldGen-Config-Window#the-nine-sub-categories) in the right panel of the Resources section. Adding a fresh material entry initializes them to the defaults shown above, from then on, the per-material setting wins over the per-LOD setting wherever the two are different.

## Tracing for specific materials
A common pattern is wanting traces that only hit certain world materials. For example, a "block detection" trace that ignores everything except solid terrain, or a tool-specific trace that only registers on harvestable materials. The right way to set this up is with a Trace Channel.

Create a new trace channel under Project Settings → Engine → Collision → Trace Channels with default response Ignore. Then create a collision profile that Blocks that trace channel, and assign that profile to the materials you want to be hittable via the per-material override described above. From Blueprint or C++, use LineTraceByChannel (or its sphere/box variants) with your new trace channel. Only materials carrying the blocking profile will return hits while everything else in the world is silently ignored.

Object channels can look like a tempting alternative because the editor exposes them in the same Collision panel, but they behave differently. LineTraceForObjects filters hits by the component's ObjectType, not by the response table, so giving a material a profile that blocks a custom object channel will not make LineTraceForObjects find it unless the component's ObjectType is also changed, which the per-material override does not do. Stick with trace channels for trace-side filtering and you'll avoid the mismatch.

## Recommendations

For most games, enable collision generation only on the two finest LOD layers: the one the player walks on and the next one out as a safety net. Distant LODs do not need collision and the bodies cost both memory and per-frame query time.

Mesh instances placed by the generator can also carry collision through their material's collision profile, so a dropped mesh with a stone material picks up stone collision automatically.

## Where to go next

- **Per-LOD collision settings in the editor**: [LOD and View Range, Collision](LOD-and-View-Range#collision) and the [LOD section of the Config Window](WorldGen-Config-Window#4-lod-section).
- **Per-material overrides**: [Materials list](WorldGen-Config-Window#the-nine-sub-categories) in the Config Window's Resources section, or the [Multi-Material slot list](Multi-Material-and-Seamless-Material-Blending) for materials that participate in seamless blending.
- **Mesh placement and ISM collision**: [Instanced Static Mesh Support](Instanced-Static-Mesh-Support).
- **Per-template collision recommendations** (Box for cubic, Convex for beveled, HexBox/HexBox5 for hex): [Shape Generation](Shape-Generation).
- **Tuning collision body counts under load**: [Performance Tuning](Performance-Tuning#detail-rich-worlds-dense-meshes-multi-material).
