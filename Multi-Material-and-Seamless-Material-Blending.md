# Multi-Material and Seamless Material Blending

The Multi-Material system lets you blend between the up to 256 materials of a group, up to 12 of them on one triangle, creating seamless transitions instead of hard voxel blocks. It works on [ChunkSmooth](Shape-Generation#chunksmooth) layers. Each triangle can smoothly blend between multiple materials across its surface, with per-vertex blend weights that interpolate smoothly across pixel space.

<p><img width="896" alt="The same hillside of the multi-material example map from one camera. With Use Multi Material off every block shows one material and the borders between the ground materials are hard. With it on the materials fade into each other across the triangles" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/multi-material-off-and-on.jpg" /></p>

## How the blending works

Each vertex in a chunk stores 4 material IDs and 4 blend weights. During rendering, the shader looks up these IDs and weights, then evaluates each material function in parallel and blends the results based on the weights. The blend happens per-pixel across the triangle surface, so transitions are smooth and continuous rather than stepping between hard material boundaries.

A single triangle can use up to 12 different material slots (3 vertices times 4 IDs per vertex), but only the weights determine the final contribution. Empty slots or zero weights are simply ignored during blending.

# The materials list

The list of materials the world can use lives on the [Materials sub-category](WorldGen-Config-Window#the-nine-sub-categories) of the Resources section in the WorldGen Config Window. Every entry in the list represents one material slot the generator knows about. Biome instructions, terraforming calls, ocean configuration, and template foundations all reference materials by **index** into this list.

<p><img width="896" alt="The Materials list of the Black Forest definition, grouped by Multi-Material Group, and the detail editor of one material" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/materials-list.png" /></p>

> **Index 0 is reserved.** The internal `WorldGridMaterial` lives there, the user-visible material list starts at index 1. The Config Window enforces this automatically when you drag a new material in.

Each entry holds the following fields, all of which the [Materials detail editor](WorldGen-Config-Window#the-nine-sub-categories) exposes in the right-hand panel:

## Material

The `UMaterialInterface` asset applied to blocks of this material. Picked through the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) with thumbnail and drag-and-drop from the Content Browser.

## Material Index

Auto-assigned (typically the row index, plus the [Multi-Material Group offset](#material-groups) when you have more than one group). Referenced everywhere: in biomes, in terraforming calls, in save data. Do not change it by hand. Use the [WorldGen Config Window](WorldGen-Config-Window) for safe reordering, the window automatically remaps every reference when you remove or move an entry, see [Reference remapping](WorldGen-Config-Window#features-exclusive-to-the-config-window).

## Support Transparency

When on, neighboring faces are still drawn behind this block. The setting only matters when [Transparency Support](#transparency-per-lod) is also enabled on the LOD layer. See [Transparency Polygons](#configuration) for the full setup.

## Simplified Color

A fallback color used when a LOD has [Use Simple Material](LOD-and-View-Range#use-simple-material) enabled, or for distance-based simplification. The [WorldGen Config Window](WorldGen-Config-Window#save-button) auto-samples this from the material thumbnail on Save, the window reads the cached thumbnail (or renders one on the fly), averages the central pixels, and writes the result. Materials where you have set a custom Simplified Color are left alone.

The actual material used for simplified rendering is a separate field on the [World Section, Performance group](WorldGen-Config-Window#performance), called **Simplified Base Material**. It must expose a Vector parameter named `BaseColor`, the generator drives that parameter from each material's Simplified Color per block.

## Collision Profile Name and Collision Enabled

Per-material collision overrides on top of the [per-LOD collision settings](Collisions#per-lod-collision-settings). Default `None` and `Query And Physics`. While the profile is `None` the material follows its LOD layer, and Collision Enabled is only read once a profile is set. Useful for water (no collision), toxic sludge (custom profile), or any block-type-specific behavior. A material with a profile of its own wins over the LOD-level setting. See [Collisions, Per-material overrides](Collisions#per-material-overrides) for the full reference.

## Empty / Transparent Lock Axis X / Y / Z

Fine-grained controls for [ChunkSmooth](Shape-Generation#chunksmooth) chunks. Lock the vertex X, Y, or Z axis when the adjacent block is empty or transparent, preventing stray geometry shifts at material boundaries.

## Fragment Stability and Prefer Fragment

Controls the material's role during world fragmentation. The four stability classes (Stable, Passive, Chain Same Type, Chain Any) decide whether the material is load-bearing, drags along with neighbors, or chains across same-type or any-type neighbors. **Prefer Fragment** is the tie-breaker when a passive block touches both a stable anchor and a fragment. See [Fragmentation, How the check works](Fragmentation#how-the-check-works) for the full behavior.

# Material groups

A group is a collection of up to 256 material slots that share a single generated master material. If your world needs more materials, you can define multiple groups: Group 0 owns material indices 0 to 255, Group 1 owns 256 to 511, and so on.

Adding a new group automatically pads the [Materials list](#the-materials-list) to `groups * 256` so every slot is addressable. The Config Window does this for you: dragging a material onto a group's slot pads the list as needed and updates references.

The group list lives on the [Multi-Material Groups sub-category](WorldGen-Config-Window#the-nine-sub-categories) of the Resources section. Each group's row shows the format `[<index>] <name> (<blend mode>, <active count>/256)` so you can see at a glance which group is doing what and how full it is.

<p><img width="896" alt="The Multi-Material Groups list with two groups and the detail editor of group 0: Group Name, Blend Mode, Two Sided, Shading Model, Height Blend, World Position Offset, Texture Layout, Generated Material and the slot range" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/multi-material-groups.png" /></p>

## Group settings

Each group exposes the following fields in its detail editor:

- **Group Name**: a display string used in the list and in the dropdown that targets the group from biomes and templates.
- **Blend Mode**: Opaque, Translucent, Masked, and the rest of the standard Unreal blend modes. Picks the master material's blend mode at generation time, the [Build Multi-Material](#building-the-master-material) button uses this when authoring the master.
- **Two Sided**: when on, the master material renders both faces. Useful for foliage and other thin geometry.
- **Shading Model**: Default Lit, Single Layer Water, Subsurface, and the rest of the standard Unreal shading models. With Single Layer Water the build takes the water values from the lowest slot whose material has a Single Layer Water output of its own, and the master refracts as that material does. A group without such a material gets default values that you can edit in the generated master.
- **Height Blend** (default off): where materials meet, each one's height decides which shows. A pebble or a moss cushion rises over the earth beside it instead of fading into it. A material's height is its height map, on the plugin's ground master *M_GlobalWithNormal* that is the **HeightMap** texture with **ActivateHeightMapTXT** on.
- **Height Blend Strength** (default `0.5`): how much a material's height counts against its blend share. `0` blends by share only. Shown only while Height Blend is on.
- **Height Blend Depth** (default `0.2`): the width of the height transition. Small values let the higher material cut off sharply, larger ones are softer. Shown only while Height Blend is on.
- **World Position Offset** (default on): keeps the World Position Offset of the group's materials as soon as one of them uses it. Every vertex then moves by its own material's offset, so a group should hold materials that follow one rule, liquids that lift their surface off the ground beneath for example. Off drops the offsets. A group with Height Blend never carries it.
- **Texture Layout** (default **Separate**): how the generated master reads its materials' textures. See [Texture limits](#texture-limits) below for when to change it.
- **Generated Multi Material**: the final master material asset, populated by the [Build Multi-Material](#building-the-master-material) button. The window labels the row **Generated Material**. There is nothing to assign afterwards: a [LOD layer with Use Multi Material](LOD-and-View-Range#use-multi-material) draws every block with the Generated Material of the group its material belongs to.

Height Blend, its two values, World Position Offset and Texture Layout all take effect with the next build.

<p><img width="896" alt="The same ground of the multi-material example map with two builds of its master material. Without Height Blend the materials fade into each other evenly. With Height Blend (Strength 0.5, Depth 0.2) each material's height map decides where it shows, so the borders follow the structure of the textures" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/height-blend-off-and-on.jpg" /></p>

# Building the master material

Once a group has its materials assigned, the **Build Multi-Material** button at the end of the group's detail editor in the [Resources section](WorldGen-Config-Window#the-nine-sub-categories) takes care of the master material. Press the button, pick an output folder, and the system:

<p><img width="896" alt="The detail editor of a Multi-Material Group with the Build Multi-Material button marked, and Rebuild All Multi-Materials above the group list" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/build-multi-material-button.png" /></p>

1. Scans the materials assigned to that group's slots.
2. Converts each one to a Material Function.
3. Generates a master material with the [Chunk Material Blend](Material-Tools#1-chunk-material-blend-256-slot-multi-material-selector) expression already wired in.
4. Wires the new Material Functions into the master's slots.
5. Applies the group's [Blend Mode, Two Sided, Shading Model](#group-settings) settings to the master material.

The result is a ready-to-use master material plus the function assets it depends on. The master is then assigned automatically to the group's [Generated Multi Material](#group-settings) field.

<p><img width="896" alt="The output folder after a build of a group with three materials: one Material Function per material with _MF at the end of its name, and the master material M_ChunkMultiMaterial_G0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/build-output.png" /></p>

After the first build you do not have to pick the folder again: **Rebuild All Multi-Materials** on the group list rebuilds every group that already has a generated material into the folder where that asset lives.

A [Style Pack](WorldGen-Config-Window#style-section) can carry builds of its own. Its **Ground Multi-Material** button builds every group from the definition's block materials with the pack's materials in place, and the pack's copy of a group has its own Height Blend and Texture Layout.

If you want finer control over which expression nodes appear in the master, or you want to understand the building blocks behind the automatic build, see [Material Tools](Material-Tools).

# Per-LOD activation

Multi-Material is a per-LOD switch for [ChunkSmooth](Shape-Generation#chunksmooth) layers. On a layer of any other chunk type the generator ignores it. Each LOD layer has a [Use Multi Material](LOD-and-View-Range#use-multi-material) checkbox, turn it on for the layers where you want the seamless blending, leave it off on the layers where you want a simpler shader. A common setup keeps the seamless look on the close layers where the player notices it and falls back to single-material rendering on distant layers to save shader cost. The mutex companion of Use Multi Material is [Use Simple Material](LOD-and-View-Range#use-simple-material), which drives the fallback color rendering with the [Simplified Color](#simplified-color) per material.

A second per-LOD switch belongs to the group's World Position Offset: [Terrain World Position Offset](LOD-and-View-Range#terrain-world-position-offset) decides whether a layer evaluates that offset at all.

# Mesh-side material defs

A separate material list lives next to the main one, **World Mesh Material Defs**, used by mesh entries that have [Use Direct Instancing](Instanced-Static-Mesh-Support#use-direct-instancing) enabled and want per-material collision behavior on the mesh instance. Fields are the same as the main [Materials list](#the-materials-list). Leave it empty if you are not using direct instancing with custom mesh-material collision profiles.

# Every material belongs in the list

The [Materials list](#the-materials-list) is authoritative: every material the generator uses resolves through it, and the index a save stores always points into this one list. That is what fixes the material indices globally, and it is what makes saves survive biome reordering.

You rarely maintain the list by hand. Whenever you pick or drop a material or mesh anywhere in the [WorldGen Config Window](WorldGen-Config-Window), a biome instruction's Output, a filter, a template override, the window registers the asset in the matching Resources list automatically. [Structure Templates](Structure-Templates) do the same for the materials they reference when the template is resolved, so a shared template asset works on a world that does not have all of its materials registered yet.

The place to stay deliberate is work outside the window: DataTables edited by hand and [terraforming by index](Terraforming) rely on the entries already being there. For long-lived projects, [pin the list early](Save-and-Cache-System#prevention) so every index is fixed before the first save exists.

# Performance considerations

Every slot connected to the master material is evaluated per pixel that the shader touches, even when its blend weight is zero on that pixel. The cost scales with the slot count and with how expensive each individual slot is, not with how many materials a particular triangle actually uses.

Start small (8 to 16 slots) with simple materials that share textures where they can. Profile with [Debug Stats](Debug-Stats) and the recipes on [Performance Tuning](Performance-Tuning), and grow the slot count once you have a feel for the cost on your target hardware.

## Texture limits

Textures are a limit of their own, separate from the slot count. DirectX 12 binds at most 64 textures per shader, the chunk's own buffers included, so a group of about twenty materials with three textures each already falls back to the default material on Windows. Vulkan binds more and hides the problem. The group's **Texture Layout** is the way out:

- **Separate**: every material samples its own textures, as they are.
- **Packed (Colour + Height)**: the build writes one texture per material with the colour in RGB and the height in alpha. Two textures a material instead of three, with the height at 8 bits.
- **Texture Arrays**: the colour, normal and height textures of the group go into one texture array each. Three textures however many materials the group holds, at the price that an array streams as a whole, so every slice is held at the resolution the nearest one needs.

Packed and arrays take materials that sit on the plugin's ground master with a height map. A material the layout cannot take keeps its own textures, and the build report names it with the reason. The layout never changes a material of yours: what it makes lands in the build's output folder beside the generated master.

![MultiMat](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/multi-mat.png)

![Screenshot_MultiMaterial](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Multi-Material-and-Seamless-Material-Blending/screenshot-multi-material.png)

> When you build the master material yourself instead of using the Build Multi-Material button, use only `WorldPosition` or `LocalPosition` nodes inside the master. Texture coordinates do not work the usual way, they carry packed block-index data instead. The fluid multi-material example covers the water case, which is one of the few that needs manual configuration.

# Transparency Polygons

Voxel rendering normally hides every face that sits behind another solid block. That is fine for opaque blocks: the renderer does not waste polygons on geometry the player cannot see. For glass, water, ice, leaves, or any other transparent material it falls apart, because you actually want to see through to the blocks behind, and the hidden faces are exactly the ones that should still render.

Transparency Polygons is the per-LOD switch that fixes this. With it active, which is how every layer starts, the generator emits the extra polygons that would normally be culled when a transparent material is present:

- The back side of the transparent block itself, so light passing through hits a real surface instead of a missing face.
- The faces of opaque neighbors that point into the transparent block, so the view through the glass shows the actual surrounding terrain instead of empty space.

The result is that a window of glass blocks shows the room beyond, a body of water shows the rock floor underneath, and a leaf canopy shows the branches inside.

## Configuration

Two pieces are needed for transparency to work:

1. The materials that should behave as transparent get the **Support Transparency** flag in the [Materials list](#support-transparency) of the WorldGen Config Window. Turn it on for materials whose neighbors should still render their facing polygons.
2. The LOD layers that should generate the extra polygons have **Transparency Support** turned on in the [LOD detail editor](LOD-and-View-Range#transparency-support). A new layer has it on already.

Both pieces are needed: without the material flag the generator does not know what to treat as transparent, and without the per-LOD switch the layer culls the extra polygons normally.

<p>
<img align="top" width="420" alt="The detail editor of a material with the Support Transparency checkbox marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Transparency-Polygons/material-support-transparency.png" />
<img align="top" width="420" alt="The Features group of a LOD layer with the Transparency Support checkbox marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Transparency-Polygons/lod-transparency-support.png" />
</p>

## Transparency per LOD

Transparency Support is a switch per LOD, not a global one, and it starts on. The reason for having it per layer is simple: the extra polygons cost vertices and draw time, and on distant LODs the player rarely notices whether you can see through a far-off window. Keep transparency on for the close layers and turn it off on the distant ones to save geometry where it does not visually matter. The toggle lives in the [LOD detail editor's Features group](LOD-and-View-Range#per-lod-feature-switches) of the WorldGen Config Window.

<p><img width="896" alt="A pane of ice blocks in front of a marble wall. With Transparency Support the marble shows through the ice, without it the wall has a hole where the ice touches it" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Transparency-Polygons/transparency-support.jpg" /></p>

# Raytracing

Ray tracing is supported and integrates with the chunk geometry without extra setup. Once you enable ray tracing in the project's render settings, the chunks participate in reflections, ray-traced shadows, and other ray-traced effects the same way any other static geometry does. The [WorldGen Render Settings](Performance-Tuning#worldgen-render-settings) window has the two rows for it, **Hardware Ray Tracing** and **Ray Tracing Proxies**.

<p><img width="896" alt="The same view of the MicroBuilder example map lit and in the editor's Ray Tracing Debug view (Barycentrics): every coloured triangle is part of the ray tracing scene, the terrain as well as the trees and the grass" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Raytracing/ray-tracing-scene.jpg" /></p>

## What takes part

Ray tracing follows the shadows. A LOD layer puts its terrain into the ray tracing scene while its [Shadows](LOD-and-View-Range#shadows) switch is on, and a layer with Shadows off builds no ray tracing geometry for its chunks at all. That is the plain way to keep the far layers out of it.

Instanced meshes are in the ray tracing scene while they cast shadows. Deco meshes have a switch of their own per LOD layer on top of that, **Deco Mesh Ray Tracing**, because a chunk carries thousands of them. It is on by default. See [LOD and View Range](LOD-and-View-Range#instanced-mesh-collision-and-shadows).

## Segment budget

Large worlds can produce a lot of ray-traced geometry, and the engine's Shader Binding Table (SBT) has a finite capacity. To keep the table from overflowing, the generator keeps a running count of ray tracing segments and compares it with a cap before it adds more. The cap is [Max Ray Tracing Segments](World-Generator#max-ray-tracing-segments) on the ChunkWorld actor (default `32000`, `0` switches the cap off).

What the count holds is narrower than everything that is loaded:

- **Counted**: the terrain of a chunk that has no parent chunk, which in a LOD stack are the chunks of the coarsest layer. Such a chunk adds one segment per material section it renders, or a single segment when the layer uses [Direction Culling](LOD-and-View-Range#direction-culling).
- **Counted**: the meshes a chunk draws with [Use Direct Instancing](Instanced-Static-Mesh-Support#use-direct-instancing), one segment per mesh section.
- **Not counted**: the terrain of every finer layer. Those chunks hand their ray tracing geometry to their parent chunk, which carries all its children as one merged geometry, and that merged geometry does not pass the cap.

So the cap is not a dial that thins out ray tracing in the fine layers around the player. In a stack that casts shadows on its fine layers only, the terrain adds nothing to the count. To take geometry out of the ray tracing scene, switch **Shadows** off on a layer, or **Deco Mesh Ray Tracing** for its deco meshes.

## Monitoring

Hitting the cap is logged: a warning tagged `[RT-CAP DENIED]` appears in the Output Log. It says `terrain-RT` or `mesh-RT` for which of the two counted kinds it was, and gives the current segment count, the cap and the number of segments the denied section needed. That section casts no ray-traced shadow until the total drops or the cap rises. The warning is written about once every 30 frames at most, so one line can stand for many sections. If those warnings keep coming during normal play, either raise the limit, take the coarsest layer out of ray tracing by switching its **Shadows** off, or shrink the view range.

If ray-traced shadows are missing and the log shows no such line, the cap is not the reason, and raising it changes nothing.

On UE 5.8, the plugin additionally keeps its chunk ray-tracing geometry resident when the engine's ray-tracing memory pool comes under pressure, so terrain keeps its ray-traced shadows in large scenes.

# Deprecated arrays

A few legacy arrays still exist on the WorldGenDef for backwards compatibility, but they are deprecated and the [Config Window](WorldGen-Config-Window) does not surface them anymore:

- `WorldMaterials`
- `TransparentMaterials`
- `TransparentMaterialIndexs`

Their behavior has been folded into the [Materials list](#the-materials-list) plus the per-material [Support Transparency](#support-transparency) flag. Only matters when migrating very old assets.

# Where to go next

- **Define material groups visually and assign materials by index**: [WorldGen Config Window, Resources](WorldGen-Config-Window#resources-section), the recommended authoring path.
- **Enable Use Multi Material per LOD**: [LOD and View Range](LOD-and-View-Range#use-multi-material).
- **The Build Multi-Material button and the visual editor that hosts it**: [WorldGen Config Window](WorldGen-Config-Window#the-nine-sub-categories).
- **The expression nodes that make blending possible**: [Material Tools](Material-Tools).
- **The per-LOD switches for transparency and shadows**: [LOD and View Range, Transparency Support](LOD-and-View-Range#transparency-support) and [Shadows](LOD-and-View-Range#shadows).
- **The ray tracing cap on the actor and what the overlay leaves to the log**: [World Generator, Max Ray Tracing Segments](World-Generator#max-ray-tracing-segments) and [Debug Stats](Debug-Stats#ray-tracing-segments).
- **Per-material collision overrides**: [Collisions, Per-material overrides](Collisions#per-material-overrides).
- **Per-material role during world fragmentation**: [Fragmentation, How the check works](Fragmentation#how-the-check-works).
- **Measure and tune the blending cost**: [Performance Tuning](Performance-Tuning) and [Debug Stats](Debug-Stats).
