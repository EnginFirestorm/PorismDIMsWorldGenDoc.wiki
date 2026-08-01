# Multi-Material and Seamless Material Blending

The Multi-Material system lets you blend between up to 256 materials per group on individual triangles, creating seamless transitions instead of hard voxel blocks. Each triangle can smoothly blend between multiple materials across its surface, with per-vertex blend weights that interpolate smoothly across pixel space.

## How the blending works

Each vertex in a chunk stores 4 material IDs and 4 blend weights. During rendering, the shader looks up these IDs and weights, then evaluates each material function in parallel and blends the results based on the weights. The blend happens per-pixel across the triangle surface, so transitions are smooth and continuous rather than stepping between hard material boundaries.

A single triangle can use up to 12 different material slots (3 vertices times 4 IDs per vertex), but only the weights determine the final contribution. Empty slots or zero weights are simply ignored during blending.

# The materials list

The list of materials the world can use lives on the [Materials sub-category](WorldGen-Config-Window#the-nine-sub-categories) of the Resources section in the WorldGen Config Window. Every entry in the list represents one material slot the generator knows about. Biome instructions, terraforming calls, ocean configuration, and template foundations all reference materials by **index** into this list.

> **Index 0 is reserved.** The internal `WorldGridMaterial` lives there, the user-visible material list starts at index 1. The Config Window enforces this automatically when you drag a new material in.

Each entry holds the following fields, all of which the [Materials detail editor](WorldGen-Config-Window#the-nine-sub-categories) exposes in the right-hand panel:

## Material

The `UMaterialInterface` asset applied to blocks of this material. Picked through the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) with thumbnail and drag-and-drop from the Content Browser.

## Material Index

Auto-assigned (typically the row index, plus the [Multi-Material Group offset](#material-groups) when you have more than one group). Referenced everywhere: in biomes, in terraforming calls, in save data. Do not change it by hand. Use the [WorldGen Config Window](WorldGen-Config-Window) for safe reordering, the window automatically remaps every reference when you remove or move an entry, see [Reference remapping](WorldGen-Config-Window#features-exclusive-to-the-config-window).

## Support Transparency

When on, neighboring faces are still drawn behind this block. The setting only matters when [Transparency Support](Transparency-Polygons#per-lod-activation) is also enabled on the LOD layer. See [Transparency Polygons](Transparency-Polygons#configuration) for the full setup.

## Simplified Color

A fallback color used when a LOD has [Use Simple Material](LOD-and-View-Range#use-simple-material) enabled, or for distance-based simplification. The [WorldGen Config Window](WorldGen-Config-Window#save-button) auto-samples this from the material thumbnail on Save, the window reads the cached thumbnail (or renders one on the fly), averages the central pixels, and writes the result. Materials where you have set a custom Simplified Color are left alone.

The actual material used for simplified rendering is a separate field on the [World Section, Performance group](WorldGen-Config-Window#performance), called **Simplified Base Material**. It must expose a Vector parameter named `BaseColor`, the generator drives that parameter from each material's Simplified Color per block.

## Collision Profile Name and Collision Enabled

Per-material collision overrides on top of the [per-LOD collision settings](Collisions#per-lod-collision-settings). Default `BlockAll` and `Query And Physics`. Useful for water (no collision), toxic sludge (custom profile), or any block-type-specific behavior. The material-level setting wins over the LOD-level setting when both are present. See [Collisions, Per-material overrides](Collisions#per-material-overrides) for the full reference.

## Empty / Transparent Lock Axis X / Y / Z

Fine-grained controls for [ChunkSmooth](Shape-Generation#chunksmooth) chunks. Lock the vertex X, Y, or Z axis when the adjacent block is empty or transparent, preventing stray geometry shifts at material boundaries.

## Fragment Stability and Prefer Fragment

Controls the material's role during world fragmentation. The four stability classes (Stable, Passive, Chain Same Type, Chain Any) decide whether the material is load-bearing, drags along with neighbors, or chains across same-type or any-type neighbors. **Prefer Fragment** is the tie-breaker when a passive block touches both a stable anchor and a fragment. See [Fragmentation, How the check works](Fragmentation#how-the-check-works) for the full behavior.

# Material groups

A group is a collection of up to 256 material slots that share a single generated master material. If your world needs more materials, you can define multiple groups: Group 0 owns material indices 0 to 255, Group 1 owns 256 to 511, and so on.

Adding a new group automatically pads the [Materials list](#the-materials-list) to `groups * 256` so every slot is addressable. The Config Window does this for you: dragging a material onto a group's slot pads the list as needed and updates references.

The group list lives on the [Multi-Material Groups sub-category](WorldGen-Config-Window#the-nine-sub-categories) of the Resources section. Each group's row shows the format `[<index>] <name> (<blend mode>, <active count>/256)` so you can see at a glance which group is doing what and how full it is.

## Group settings

Each group exposes the following fields in its detail editor:

- **Group Name**: a display string used in the list and in the dropdown that targets the group from biomes and templates.
- **Blend Mode**: Opaque, Translucent, Masked, and the rest of the standard Unreal blend modes. Picks the master material's blend mode at generation time, the [Build Multi-Material](#building-the-master-material) button uses this when authoring the master.
- **Two Sided**: when on, the master material renders both faces. Useful for foliage and other thin geometry.
- **Shading Model**: Default Lit, Single Layer Water, Subsurface, and the rest of the standard Unreal shading models.
- **Generated Multi Material**: the final master material asset, populated by the [Build Multi-Material](#building-the-master-material) button. You point a [LOD layer at it](LOD-and-View-Range#use-multi-material) once it is built.

# Building the master material

Once a group has its materials assigned, the **Build Multi-Material** button on the group's header in the [Resources section](WorldGen-Config-Window#the-nine-sub-categories) takes care of the master material. Press the button, pick an output folder, and the system:

1. Scans the materials assigned to that group's slots.
2. Converts each one to a Material Function.
3. Generates a master material with the [Chunk Material Blend](Material-Tools#1-chunk-material-blend-256-slot-multi-material-selector) expression already wired in.
4. Binds the new Material Function instances back into the master's slots.
5. Applies the group's [Blend Mode, Two Sided, Shading Model](#group-settings) settings to the master material.

The result is a ready-to-use master material plus the function assets it depends on. The master is then assigned automatically to the group's [Generated Multi Material](#group-settings) field.

If you want finer control over which expression nodes appear in the master, or you want to understand the building blocks behind the automatic build, see [Material Tools](Material-Tools).

# Per-LOD activation

Multi-Material is a per-LOD switch. Each LOD layer has a [Use Multi Material](LOD-and-View-Range#use-multi-material) checkbox, turn it on for the layers where you want the seamless blending, leave it off on the layers where you want a simpler shader. A common setup keeps the seamless look on the close layers where the player notices it and falls back to single-material rendering on distant layers to save shader cost. The mutex companion of Use Multi Material is [Use Simple Material](LOD-and-View-Range#use-simple-material), which drives the fallback color rendering with the [Simplified Color](#simplified-color) per material.

# Mesh-side material defs

A separate material list lives next to the main one, **World Mesh Material Defs**, used by mesh entries that have [Use Direct Instancing](Instanced-Static-Mesh-Support#use-direct-instancing) enabled and want per-material collision behavior on the mesh instance. Fields are the same as the main [Materials list](#the-materials-list). Leave it empty if you are not using direct instancing with custom mesh-material collision profiles.

# Every material belongs in the list

The [Materials list](#the-materials-list) is authoritative: every material the generator uses resolves through it, and the index a save stores always points into this one list. That is what fixes the material indices globally, and it is what makes saves survive biome reordering.

You rarely maintain the list by hand. Whenever you pick or drop a material or mesh anywhere in the [WorldGen Config Window](WorldGen-Config-Window), a biome instruction's Output, a filter, a template override, the window registers the asset in the matching Resources list automatically. [Structure Templates](Structure-Templates) do the same for the materials they reference when the template is resolved, so a shared template asset works on a world that does not have all of its materials registered yet.

The place to stay deliberate is work outside the window: DataTables edited by hand and [terraforming by index](Terraforming) rely on the entries already being there. For long-lived projects, [pin the list early](Save-and-Cache-System#prevention) so every index is fixed before the first save exists.

# Performance considerations

Every slot connected to the master material is evaluated per pixel that the shader touches, even when its blend weight is zero on that pixel. The cost scales with the slot count and with how expensive each individual slot is, not with how many materials a particular triangle actually uses.

Start small (8 to 16 slots) with simple materials that share textures where they can. Profile with [Debug Stats](Debug-Stats) and the recipes on [Performance Tuning](Performance-Tuning), and grow the slot count once you have a feel for the cost on your target hardware.

![MultiMat](https://github.com/user-attachments/assets/62ff09ac-cb8f-4ef0-8f0f-120a7e3a0576)

![Screenshot_MultiMaterial](https://github.com/user-attachments/assets/bd8c814d-8144-4fb1-81f1-a11da87e9837)

> When you build the master material yourself instead of using the Build Multi-Material button, use only `WorldPosition` or `LocalPosition` nodes inside the master. Texture coordinates do not work the usual way, they carry packed block-index data instead. The fluid multi-material example covers the water case, which is one of the few that needs manual configuration.

# Deprecated arrays

A few legacy arrays still exist on the WorldGenDef for backwards compatibility, but they are deprecated and the [Config Window](WorldGen-Config-Window) does not surface them anymore:

- `WorldMaterials`
- `TransparentMaterials`
- `TransparentMaterialIndexs`

Their behavior has been folded into the [Materials list](#the-materials-list) plus the per-material [Support Transparency](#support-transparency) flag. Only matters when migrating very old assets.

# Where to go next

- **Define material groups visually and assign materials by index**: [WorldGen Config Window, Resources](WorldGen-Config-Window#2-resources-section), the recommended authoring path.
- **Enable Use Multi Material per LOD**: [LOD and View Range](LOD-and-View-Range#use-multi-material).
- **The Build Multi-Material button and the visual editor that hosts it**: [WorldGen Config Window](WorldGen-Config-Window#the-nine-sub-categories).
- **The expression nodes that make blending possible**: [Material Tools](Material-Tools).
- **Transparent material setup that pairs with this**: [Transparency Polygons](Transparency-Polygons).
- **Per-material collision overrides**: [Collisions, Per-material overrides](Collisions#per-material-overrides).
- **Per-material role during world fragmentation**: [Fragmentation, How the check works](Fragmentation#how-the-check-works).
- **Measure and tune the blending cost**: [Performance Tuning](Performance-Tuning) and [Debug Stats](Debug-Stats).
