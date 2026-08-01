# Instanced Static Mesh Support

The plugin places static meshes onto blocks: trees on grass, rocks on dirt, doors in stone walls, props on the floor of a built room. They are rendered through the plugin's own instancing backend, so a forest of a thousand trees costs the GPU about as much as a handful, with per-instance rotation, scale, and position offsets to break up the grid. Unreal's own Instanced Static Mesh components are available per entry as a fallback, see [Use Legacy UE Instancing](#use-legacy-ue-instancing).

Mesh entries cover both ends of the spectrum: a tuft of grass that exists only for visual variety and a load-bearing wall block with its own collision and material profile use the same machinery. The settings on each entry decide where it lands on that spectrum. For purely surface-bound decoration that should not have collision and does not need to persist, the plugin provides a separate [Deco Meshes](#deco-meshes-decoration-bound-to-surfaces) list described further down.

# Decoration and structural use

Mesh entries are useful as cosmetic decoration: trees, grass, flowers, props, anything that needs to add visual variety to a biome. The randomization knobs ([Random Position Offset](#random-position-offset), [Random Rotation Step Size](#random-rotation-step-size-and-random-max-rotation-steps), [Random Scale Offset](#random-scale-offset)) keep instances from looking like they sit on a grid even when they technically do.

The same entries are also useful as structural blocks. A mesh carries its own background material, and that material drives the block's collision through the per-material profile. [Fragment Stability](#fragment-stability-and-prefer-fragment) on the entry decides whether the mesh is load-bearing during world fragmentation: a wooden beam can be configured Stable so it anchors structures around it, while a mossy log placed on top is Passive and rides along with whatever it sits on.

Meshes are not limited to sitting on top of a block. The transform [Offset](#offset) on each entry can place the mesh centered, raised above the surface, or sunk halfway into the ground for half-buried rubble, partially-revealed treasures, or props that should look embedded in their surroundings. Combined with the random position offset, you can scatter meshes at varying depths without authoring per-instance variants.

# World Mesh entry properties

Each entry in the [Meshes list](WorldGen-Config-Window#the-nine-sub-categories) on the Resources section of the WorldGen Config Window covers one mesh that the generator can place on a block. The detail editor in the right-hand panel exposes the following fields.

## Mesh Index, Mesh, Mesh Type

- **Mesh Index** (auto-assigned, sometimes shown as "Mesh Id" in older screenshots): the index used to reference this mesh in [biome instructions](Biome-Configurations#instruction-detail-editor-the-right-panel), [terraforming calls](Terraforming), and template entries.
- **Mesh**: the `UStaticMesh` asset. Picked through the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) with thumbnails and drag-and-drop.
- **Mesh Type**: the ISM component class used on the legacy path only, default `UInstancedStaticMeshComponent`. The picker appears once [Use Legacy UE Instancing](#use-legacy-ue-instancing) is on, and only that path reads it. So if you need a custom ISM subclass (for example, foliage HISM with wind animation), turn the legacy switch on first, with it off the setting is ignored.

## Offset

A default transform (location, rotation, scale) applied to every instance, relative to the block's origin. Use this to shift the mesh onto the top of the block (raised), down to half-buried (lowered), or to apply a permanent rotation that all instances share.

## Bevel Z Offset

When the mesh sits on a slope, the plugin nudges it vertically by this offset to avoid floating meshes. Currently does not apply to around-a-point orientation (see [Rotate to Point](#rotate-to-point)).

## Random Position Offset

Maximum random plus or minus offset in block units. Breaks up grid patterns for grass and similar decoration.

## Random Rotation Step Size and Random Max Rotation Steps

`Random Rotation Step Size` is the granularity of the rotation: `90` rotates by one of {0, 90, 180, 270}. `1` allows any integer degree up to 360.

`Random Max Rotation Steps` caps the range. If Step Size is 5 and Max Steps is 10, final rotation is in [-50, 50] degrees. Use 0 for no cap (full rotation).

> Note the difference from [Structure Templates](Structure-Templates) random rotation: templates use a stepping mode (None / Step 90 / Step 180), where each axis picks among a few discrete options. Mesh entries here use a per-step granularity, which is the more flexible variant for individual meshes that should look randomly oriented.

## Random Scale Offset

Maximum scale increase, in percent. `50` means instances can be up to 50% larger than the base scale. The setting is scale increase only, never decrease, to avoid 0-size instances.

## Rotate to Point

When on, instances rotate to face the given world-space `Point`. Useful for planet surfaces (trees that stand perpendicular to the ground). The behavior pairs with [Planet Mode](Flat-Worlds-and-Planets#what-planet-mode-actually-does) and the [around-variant scan modes](Biome-Configurations#scan-type) in biome instructions.

![Normal](https://github.com/user-attachments/assets/6c4dc064-eaf6-46b2-943c-b52789884dc8)
![Rotation](https://github.com/user-attachments/assets/8d47c27c-53c7-4e44-8e6c-570e8cf10393)

## Material and Material Index

The background material used for the block that contains this mesh. So terraforming a mesh block still has a reasonable fallback material underneath. The Material Index references the standard [Materials list](Multi-Material-and-Seamless-Material-Blending#the-materials-list). You can use a [Random Material Selector](Biome-Configurations#resource-selectors) for stochastic backgrounds.

## Use Direct Instancing

The default instancing path (see [Use Legacy UE Instancing](#use-legacy-ue-instancing) below) is suitable for most meshes. For dense, low-poly content where even that overhead is the main cost, **Use Direct Instancing** takes a lower-level path that renders instances without any instancing component at all. It is cheaper for grass tufts and similar but does not participate in some engine rendering features.

Toggle it on when profiling shows instancing overhead is the bottleneck, leave it off otherwise. When on, mesh-instance collision can be customized further through the [World Mesh Material Defs](Multi-Material-and-Seamless-Material-Blending#mesh-side-material-defs) list, and the two component-backend settings below disappear, direct instancing bypasses them.

## Use Legacy UE Instancing

By default, mesh instances are rendered by the plugin's own instancing component. Why not simply use Unreal's Instanced Static Mesh components? Chunk streaming. Every time a chunk loads, unloads, or flips its LOD, an ISM component has to add and remove instances, and in a dense mesh world that churn is what eats the frame. The plugin's backend keeps its instances in place and turns those events into per-instance visibility toggles, which is what makes a forest survive fast movement.

The visual result matches the engine path, the backend swaps only the data layer underneath. Two practical notes:

- **Use Legacy UE Instancing** (default off, in the *Mesh Manager* group): puts this one entry on Unreal's ISM/HISM components. Turn it on if a specific mesh misbehaves on the plugin backend, or when you need a custom component class, because the **Mesh Type** picker above only appears, and only takes effect, while this switch is on.
- The choice is render-only, your generated world data stays valid either way. It applies when the generator starts.

The same switch exists on [Deco Mesh entries](#deco-meshes-decoration-bound-to-surfaces), without the Mesh Type picker, decos have no custom component class.

## Fragment Stability and Prefer Fragment

Same semantics as on [Material entries](Multi-Material-and-Seamless-Material-Blending#fragment-stability-and-prefer-fragment): four classes (Stable, Passive, Chain Same Type, Chain Any) that decide the mesh's role during [world fragmentation](Fragmentation), plus a Prefer Fragment tie-breaker. Meshes default to Passive: they are usually not load-bearing.

# Random Mesh Selector

A list of weighted mesh selectors lives on the [Mesh Selectors sub-category](WorldGen-Config-Window#the-nine-sub-categories) of Resources. Each selector picks one of several mesh entries based on per-entry weights. Biome instructions and terraforming calls reference selectors by index (any value `>= RandomMesh` = `0x00100000` in the output slot).

Example: a selector with Tree (weight 1) and Grass (weight 100) picks Tree 1 in 101 placements and Grass 100 in 101. A single selector can combine flowers, grass tufts, and rare shrubs under one output slot for a natural-looking meadow. The same idea also exists for [materials and templates](Biome-Configurations#resource-selectors).

# Deco Meshes (decoration bound to surfaces)

A separate `World Deco Meshes` list handles decorations that sit directly on polygon surfaces and exist purely for visual variety: grass blades, wildflowers, leaves, pebbles. Decos differ from World Meshes in three important ways:

- **No collision.** They are visual only.
- **Not stored in the cache.** They regenerate on every chunk refresh.
- **Bound to surface normals**, not to whole blocks.

The list lives on the [Deco Meshes sub-category](WorldGen-Config-Window#the-nine-sub-categories) of Resources. Each entry covers:

- **Static Mesh**: the asset.
- **Transform**: a default location, rotation, scale relative to the polygon surface.
- **Random rotation and random scale knobs**: same idea as on World Mesh entries, varied per instance.
- **Normal Mode**: a 9-way filter on the polygon's normal that decides which surface orientations the decoration is allowed to land on. The values come in three groups:
  - `Z Plus` / `Z Zero` / `Z Minus`: upward-facing, horizontal-sideways, downward-facing along the Z axis.
  - `X Plus` / `X Zero` / `X Minus`: same split along the X axis.
  - `Y Plus` / `Y Zero` / `Y Minus`: same split along the Y axis.

  `Zero` variants target near-vertical surfaces on that axis, `Plus` and `Minus` variants target faces actually pointing along the axis.
- **Normal Tolerance** (0 to 1): the allowed deviation from the preferred Normal Mode. `0` means exact match only, `1` means accept any angle.
- **Align to Polygon Normal**: when on, the decoration is tilted to match the surface normal (grass that follows slopes). When off, the decoration stays upright regardless of surface tilt (flowers that always point up).
- **Use Legacy UE Instancing**: renders this deco mesh through Unreal's `InstancedStaticMeshComponent`, same fallback idea as on [World Mesh entries](#use-legacy-ue-instancing), off by default.

## Deco Bindings

The `Deco Binding List` (also on Resources) ties material indices to weighted lists of deco meshes. Each binding says "whenever these materials are exposed at the surface, scatter these decos on top". Example: "on every grass material, place grass-blade-A (weight 3), flower-B (weight 1), mushroom-C (weight 0.1)".

Biomes can opt in or out of specific bindings through the [Deco Binding filter](Biome-Configurations#deco-binding-filter), so a desert biome can suppress the "grass on soil" binding without changing the global list.

## Where decoration belongs

Use the [World Meshes list](#world-mesh-entry-properties) for anything that should persist or interact (collision, fragmentation, terraforming). Use the Deco Meshes list for purely cosmetic surface clutter. The two are independent, you can have both filled in the same world without conflict.

# Per-LOD ISM activation

Mesh-instance rendering is gated per LOD layer. The [LOD detail editor](WorldGen-Config-Window#4-lod-section) has these toggles:

- **Render Instanced Meshes**: master switch. When off, no [World Mesh instances](#world-mesh-entry-properties) render on this layer at all. Useful when a distant layer should look like a clean silhouette without per-mesh detail.
- **Enable Deco Meshes**: same idea for [decoration meshes](#deco-meshes-decoration-bound-to-surfaces). Typically only on the finest layer, decoration on distant layers is too small to read.
- **Instanced Mesh Collision** (with conditional **IM Collision Profile** and **IM Collision Enabled**): mirrors the per-chunk Collision settings, but for ISM instances. When on, the next two fields appear and you can pick the profile and the enabled mode for the instances. Recommended only on the finest layer, smaller meshes can otherwise get expensive fast.
- **Instanced Mesh Shadows**: ISM instances cast shadows on this layer. Recommended on the two finest layers only, ISM shadows on coarser layers cost more than they contribute visually.
- **Instanced Mesh Affect Lumen**: ISM instances participate in Lumen GI and Distance Field Lighting. Same trade-off as the chunk-mesh equivalent on [Shadows](LOD-and-View-Range#shadows). Takes effect at the next ISM rebuild.

For tuning ISM count and pool sizes under load, see [Performance Tuning, Detail-Rich Worlds](Performance-Tuning#detail-rich-worlds-dense-meshes-multi-material).

# Where to go next

- **Edit the mesh list visually**: [WorldGen Config Window, Resources](WorldGen-Config-Window#2-resources-section).
- **Place meshes through biome rules at generation time**: [Biome Configurations](Biome-Configurations#instruction-detail-editor-the-right-panel).
- **Place or remove meshes at runtime**: [Terraforming](Terraforming).
- **Stochastic mesh picks**: [Random Mesh Selector](#random-mesh-selector) and the broader [Resource Selectors](Biome-Configurations#resource-selectors).
- **Per-mesh collision profile through the background material**: [Multi-Material, Mesh-side material defs](Multi-Material-and-Seamless-Material-Blending#mesh-side-material-defs).
- **How structural meshes participate in fragmenting the world**: [Fragmentation](Fragmentation).
- **Per-LOD ISM toggles in context**: [LOD and View Range](LOD-and-View-Range#per-lod-feature-switches).
- **Tune ISM count, pool sizes, and frame budgets**: [Performance Tuning](Performance-Tuning#detail-rich-worlds-dense-meshes-multi-material).
- **Round worlds and rotation to a planet origin**: [Flat Worlds and Planets](Flat-Worlds-and-Planets).
