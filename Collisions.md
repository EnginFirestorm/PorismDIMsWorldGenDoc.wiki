# Collisions

The generator builds collision geometry per LOD layer alongside the rendered mesh. Several algorithms are available so you can pick the one that matches the chunk type and the kind of physics interactions your game needs.

## Algorithms

- **Automatic (by Chunk Type)**: what every layer starts on. When generation starts it picks the algorithm that fits the layer's [Chunk Type](Shape-Generation). [ChunkBasic](Shape-Generation#chunkbasic) gets Box. [ChunkCubic](Shape-Generation#chunkcubic) gets Box while its blocks stay cubes and Convex (One per Block) once Bevels or Crumple reshape them. [ChunkHexagonal](Shape-Generation#chunkhexagonal) gets HexBox5 and [ChunkSmooth](Shape-Generation#chunksmooth) gets Convex (Groups per Block).
- **Box (greedy box merge)**: combines axis-aligned blocks into the smallest possible set of box bodies. Cheap, fast queries, ideal for [ChunkBasic](Shape-Generation#chunkbasic) and other cubic chunk types. The picker lists it as **Box (Greedy Merge)**.
- **Convex**: convex tetrahedra. Works for beveled and crumpled [ChunkCubic](Shape-Generation#chunkcubic) and [ChunkSmooth](Shape-Generation#chunksmooth) chunks where the surface is no longer axis-aligned. The picker lists it as **Convex (Tetrahedron)**.
- **Convex (One per Block)**: puts all triangles of a block into one convex body where the block's surface bends only outward, and keeps the tetrahedra everywhere else. The same surface as Convex with fewer bodies.
- **Convex (Groups per Block)**: groups the triangles of a block into as few outward-bending patches as its surface allows, one body per patch. Fewer bodies than Convex on every surface, and still the same surface.
- **HexBox**: 3 rotated box primitives per hex column. Fastest variant for [ChunkHexagonal](Shape-Generation#chunkhexagonal) terrain, requires a roughly equilateral hex shape (about 10% X/Y scale ratio tolerance). The picker lists it as **HexBox (3 Boxes, Equilateral)**.
- **HexBox5**: 5 box primitives per hex column. Works with non-equilateral hex geometry at the cost of more collision bodies per chunk. The picker lists it as **HexBox (5 Boxes, Universal)**.

The choice is made per LOD layer, so you can have a different algorithm on the playing surface than on the distant layers. The full set of fields and their picker is in the [Collision group](#per-lod-collision-settings) below.

<p><img width="896" alt="The collision bodies of four layers drawn by Show Debug Chunk Collision: Box on ChunkBasic, Convex on ChunkCubic, HexBox and HexBox5 on ChunkHexagonal" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/collision-per-type.jpg" /></p>

## What each algorithm reads

The two families do not look at the same geometry, and on smoothed terrain that difference is the whole story.

**Box**, **HexBox** and **HexBox5** read the voxel occupancy grid directly. They never look at the rendered mesh, so none of the [Smooth Block](Shape-Generation#chunksmooth) or [Cubic Block](Shape-Generation#chunkcubic) polish options reach them. Poly Density, [Refine Passes](Shape-Generation#refine-passes), Crumple and Bevels change what you see and leave collision as a blocky shell underneath.

**Convex** builds one tetrahedron per rendered triangle, taken from the finished vertex buffer after refinement and crumple have already moved the vertices. It therefore follows the visible surface exactly, triangle for triangle, and every polish option that moves a vertex is reflected in the collision. **Convex (One per Block)** and **Convex (Groups per Block)** read the same triangles and only pack them into fewer bodies, so no body stands out of the surface and none leaves a gap. Soft Normals is the one exception on both paths, it only averages normals and never moves a vertex, so it stays purely on the render side.

That is why smoothed terrain wants one of the Convex types, and why **Automatic** picks one for ChunkSmooth and for beveled or crumpled ChunkCubic. The cost side is that Convex bodies are numerous, and the **Max Collision Shapes Per Body** split on the generator actor (default `512`), which cuts an oversized collision profile into several evenly sized bodies, applies to the plain **Box** path only. HexBox and HexBox5 ship pre-built shapes that skip the cooking step the split lives in, and a Convex layer keeps one body per material per chunk, both until the planned coplanar-merge rework lands.

<p><img width="896" alt="The same ChunkSmooth ground with Box collision, whose bodies stay on the block grid, and with Convex collision, whose bodies follow the smoothed surface" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/smooth-box-and-convex.jpg" /></p>

![ConvexCollision](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/convex-collision.png)

## Per-LOD collision settings

The [LOD detail editor](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) groups the per-layer collision properties under a master Collision toggle. When the master is off, the rest of the fields stay hidden and no collision is generated for the layer. When it is on, the editor reveals:

<p>
<img align="top" width="420" alt="The Collision group of a LOD layer with the master switch off: no other field is shown" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/lod-collision-off.png" />
<img align="top" width="420" alt="The Collision group with the master switch on: Collision Profile, Collision Enabled, Collision Type and Collision Size Offset appear" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/lod-collision-on.png" />
</p>

- **Collision Profile**: the Unreal collision profile name (for example `BlockAll`, `NoCollision`, or any custom profile from your project's `Project Settings -> Engine -> Collision`). Lets you choose per-layer what responds to what.
- **Collision Enabled**: the standard *No Collision* / *Query Only* / *Physics Only* / *Query And Physics* enum. Most voxel games want *Query And Physics* on the active gameplay layer.
- **Collision Type**: one of the [algorithms](#algorithms) listed above. Every layer starts on **Automatic (by Chunk Type)**, which settles on a fitting algorithm for the layer's [Chunk Type](Shape-Generation) when generation starts, so you only touch this field to override that choice. A typical override is **HexBox** on a hex layer whose columns are roughly equilateral, because Automatic always takes the universal **HexBox5** there.
- **Collision Size Offset** (float, -10 to +10, in Unreal units multiplied by the layer's **Block Size Multi**): grows or shrinks every collision body by this amount. Positive values extend hitboxes outward, negative values shrink them. Rarely needed, a small negative value can shrink bodies slightly to avoid surface penetration issues. On the **Convex** path this field works differently: it only controls how deep the tetrahedra extrude behind the surface, so it cannot pull the collision surface inward and a negative value makes the bodies deeper rather than smaller.

For most games, enable collision generation only on the two finest LOD layers: the one the player walks on and the next one out as a safety net so actors do not fall through during LOD transitions. See [LOD and View Range, Collision](LOD-and-View-Range#collision) for the per-layer recommendation in context.

## Per-material overrides

On top of the per-LOD setting, every material can override the global collision profile and the collision-enabled mode. That lets you keep specific blocks from colliding (water that the player can swim through), give certain materials a custom profile (toxic sludge that triggers damage volumes), or attach unique behavior to a single block type. A material that carries a profile of its own wins over the LOD-level settings for its blocks.

Each material in the [Materials list](WorldGen-Config-Window#the-nine-sub-categories) of the WorldGen Config Window has two override fields:

- **Collision Profile Name** (default `None`): the Unreal profile to use for blocks of this material, overriding the [per-LOD Collision Profile](#per-lod-collision-settings). While it is `None` the material has no collision setting of its own, and the layer's Collision Profile and Collision Enabled apply to its blocks.
- **Collision Enabled** (default `Query And Physics`): the same enum as the per-LOD setting, but applied per material. It is only read while a Collision Profile Name is set on the material.

Both fields are exposed by the [Materials detail editor](WorldGen-Config-Window#the-nine-sub-categories) in the right panel of the Resources section. A fresh material entry starts on these defaults, so it follows its LOD layer until you give it a profile of its own.

<p><img width="444" alt="The detail editor of a material with its two collision fields marked: Collision Profile and Collision Enabled" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/material-collision-override.png" /></p>

## Tracing for specific materials
A common pattern is wanting traces that only hit certain world materials. For example, a "block detection" trace that ignores everything except solid terrain, or a tool-specific trace that only registers on harvestable materials. The right way to set this up is with a Trace Channel.

Create a new trace channel under Project Settings → Engine → Collision → Trace Channels with default response Ignore. Then create a collision profile that Blocks that trace channel, and assign that profile to the materials you want to be hittable via the per-material override described above. From Blueprint or C++, use LineTraceByChannel (or its sphere/box variants) with your new trace channel. Only materials carrying the blocking profile will return hits while everything else in the world is silently ignored.

<p><img width="896" alt="The Collision page of the Project Settings with a trace channel named BlockDetection in the Trace Channels list, its Default Response set to Ignore, and the New Trace Channel button that adds one" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/trace-channel-settings.png" /></p>

<p>
<img align="top" width="420" alt="The New Profile window of the collision settings with the name BlockDetect and the row of the trace channel BlockDetection set to Block" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/new-profile.png" />
<img align="top" width="411" alt="The Line Trace By Channel node with BlockDetection picked as its Trace Channel" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Collisions/line-trace-channel.png" />
</p>

Object channels can look like a tempting alternative because the editor exposes them in the same Collision panel, but they behave differently. LineTraceForObjects filters hits by the component's ObjectType, not by the response table, so giving a material a profile that blocks a custom object channel will not make LineTraceForObjects find it unless the component's ObjectType is also changed, which the per-material override does not do. Stick with trace channels for trace-side filtering and you'll avoid the mismatch.

## Recommendations

For most games, enable collision generation only on the two finest LOD layers: the one the player walks on and the next one out as a safety net. Distant LODs do not need collision and the bodies cost both memory and per-frame query time.

Mesh instances placed by the generator have a collision switch of their own. **Instanced Mesh Collision** in the [Instanced Mesh group](LOD-and-View-Range#instanced-mesh-collision-and-shadows) of each LOD layer turns it on, with **IM Collision Profile** and **IM Collision Enabled** below it.

## Where to go next

- **Per-LOD collision settings in the editor**: [LOD and View Range, Collision](LOD-and-View-Range#collision) and the [LOD section of the Config Window](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section).
- **Per-material overrides**: [Materials list](WorldGen-Config-Window#the-nine-sub-categories) in the Config Window's Resources section, or the [Multi-Material slot list](Multi-Material-and-Seamless-Material-Blending) for materials that participate in seamless blending.
- **Mesh placement and ISM collision**: [Instanced Static Mesh Support](Instanced-Static-Mesh-Support).
- **Per-chunk-type collision recommendations** (Box for cubic, Convex for beveled and smooth, HexBox/HexBox5 for hex): [Shape Generation](Shape-Generation).
- **Tuning collision body counts under load**: [Performance Tuning](Performance-Tuning#detail-rich-worlds-dense-meshes-multi-material).
