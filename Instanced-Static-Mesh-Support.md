# Instanced Static Mesh Support

The plugin places static meshes onto blocks: trees on grass, rocks on dirt, doors in stone walls, props on the floor of a built room. They are rendered through the plugin's own instancing backend, so a forest of a thousand trees costs the GPU about as much as a handful, with per-instance rotation, scale, and position offsets to break up the grid. Unreal's own Instanced Static Mesh components are available per entry as a fallback, see [Use Legacy UE Instancing](#use-legacy-ue-instancing).

<p><img width="896" alt="The Black Forest example map from above a sand pit: every tree, bush, stack of sandstone, dead trunk and patch of ivy is a mesh instance the generator placed on a block" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Instanced-Static-Mesh-Support/forest-of-meshes.jpg" /></p>

Mesh entries cover both ends of the spectrum: a tuft of grass that exists only for visual variety and a load-bearing wall block with its own collision and material profile use the same machinery. The settings on each entry decide where it lands on that spectrum. For purely surface-bound decoration that should not have collision and does not need to persist, the plugin provides a separate [Deco Meshes](#deco-meshes-decoration-bound-to-surfaces) list described further down.

# Decoration and structural use

Mesh entries are useful as cosmetic decoration: trees, grass, flowers, props, anything that needs to add visual variety to a biome. The randomization knobs ([Random Position Offset](#random-position-offset), [Random Rotation Step Size](#random-rotation-step-size-and-random-max-rotation-steps), [Random Scale Offset](#random-scale-offset)) keep instances from looking like they sit on a grid even when they technically do.

The same entries are also useful as structural blocks. A mesh carries its own background material for the block it sits in, and the entry can carry a [collision profile](#collision-profile-and-collision-enabled) of its own for its instances. [Fragment Stability](#fragment-stability-and-prefer-fragment) on the entry decides whether the mesh is load-bearing during world fragmentation: a wooden beam can be configured Stable so it anchors structures around it, while a mossy log placed on top is Passive and rides along with whatever it sits on.

Meshes are not limited to sitting on top of a block. The transform [Offset](#offset) on each entry can place the mesh centered, raised above the surface, or sunk halfway into the ground for half-buried rubble, partially-revealed treasures, or props that should look embedded in their surroundings. Combined with the random position offset, you can scatter meshes at varying depths without authoring per-instance variants.

# World Mesh entry properties

Each entry in the [Meshes list](WorldGen-Config-Window#the-nine-sub-categories) on the Resources section of the WorldGen Config Window covers one mesh that the generator can place on a block. The detail editor in the right-hand panel exposes the following fields.

<p><img width="896" alt="The Meshes list of the Black Forest definition and the detail editor of one mesh: Mesh Entry, Transform, Direction, Mesh Manager, Collision and Fragmentation" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Instanced-Static-Mesh-Support/mesh-entry.png" /></p>

## Mesh Index, Mesh, Mesh Type

- **Mesh Index** (auto-assigned, sometimes shown as "Mesh Id" in older screenshots): the index used to reference this mesh in [biome instructions](Biome-Configurations#instruction-detail-editor-the-right-panel), [terraforming calls](Terraforming), and template entries.
- **Mesh**: the `UStaticMesh` asset. Picked through the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) with thumbnails and drag-and-drop.
- **Mesh Type**: the ISM component class used on the legacy path only, default `UInstancedStaticMeshComponent`. The window labels the row **Mesh Component Type** and shows it once **Instancing** is set to **Engine Instancing** (see [Use Legacy UE Instancing](#use-legacy-ue-instancing)), and only that path reads it. So if you need a custom ISM subclass (for example, foliage HISM with wind animation), switch to Engine Instancing first, on the other two choices the setting is ignored.

The detail editor sorts the rows of an entry into the groups **Mesh Entry**, **Transform**, **Direction**, **Mesh Manager** and **Collision**.

## Offset

A default transform (location, rotation, scale) applied to every instance, relative to the block's origin. Use this to shift the mesh onto the top of the block (raised), down to half-buried (lowered), or to apply a permanent rotation that all instances share.

<!-- TODO: verify with author -->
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

## Water Surface Height

For plants that live in water. The value is the height over the mesh's own origin, in centimeters, that should come to lie on the water surface, the height of a floating plant's leaves over its foot for example. A mesh that stands in a water block is then scaled in height so that this point reaches the surface above it at any depth: taller in deeper water, lower in water that is shallower than this height, and flat when its foot is at or over the surface of the water block it stands in. Whatever stands above that height, flowers over floating leaves, stands out of the water. A mesh that does not stand in a water block keeps its size. `0` switches it off, and it does not apply in [Planet Mode](Flat-Worlds-and-Planets#what-planet-mode-actually-does).

## Rotate to Point

When on, instances rotate to face the given world-space point, the row **Direction Point** below the switch. Useful for planet surfaces (trees that stand perpendicular to the ground). The behavior pairs with [Planet Mode](Flat-Worlds-and-Planets#what-planet-mode-actually-does) and the [around-variant scan modes](Biome-Configurations#scan-type) in biome instructions.

![Normal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Instanced-Static-Mesh-Support/normal.png)

![Rotation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Instanced-Static-Mesh-Support/rotation.png)

## Material and Material Index

The background material used for the block that contains this mesh, picked as a material asset in the **Material** row. So terraforming a mesh block still has a reasonable fallback material underneath. Leave it empty and the block counts as air. The entry also shows a Material Index property in the standard Details Panel. That one is not read, set **Material** instead.

## Use Direct Instancing

In the window this switch and the next one are a single row: **Instancing** in the **Mesh Manager** group, with the three choices **Plugin Instancing** (the default), **Direct (in the chunk mesh)** and **Engine Instancing**.

The default instancing path, the plugin's own instancing, is suitable for most meshes. For dense, low-poly content where even that overhead is the main cost, **Direct (in the chunk mesh)** takes a lower-level path without any instancing component at all: every instance's triangles go straight into the chunk's own mesh. It is cheaper for grass tufts and similar small fillers of a few hundred vertices, but such a mesh is drawn as plain geometry, so it gets no Nanite and no per-instance data for its material. A material whose World Position Offset relies on per-instance data, wind sway for example, will not look right on this path, and the window warns you about that and about meshes with too many vertices.

Pick it when profiling shows instancing overhead is the bottleneck, leave the default otherwise. On this path, mesh-instance collision can be customized further through the [World Mesh Material Defs](Multi-Material-and-Seamless-Material-Blending#mesh-side-material-defs) list, and the component class row disappears, direct instancing bypasses it.

## Use Legacy UE Instancing

By default, mesh instances are rendered by the plugin's own instancing component. Why not simply use Unreal's Instanced Static Mesh components? Chunk streaming. Every time a chunk loads, unloads, or flips its LOD, an ISM component has to add and remove instances, and in a dense mesh world that churn is what eats the frame. The plugin's backend keeps its instances in place and turns those events into per-instance visibility toggles, which is what makes a forest survive fast movement.

The visual result matches the engine path, the backend swaps only the data layer underneath. Two practical notes:

- **Engine Instancing** (the third choice of the **Instancing** row in the *Mesh Manager* group, the property behind it is called Use Legacy UE Instancing): puts this one entry on Unreal's ISM/HISM components. Pick it if a specific mesh misbehaves on the plugin backend, or when you need a custom component class, because the **Mesh Component Type** picker above only appears, and only takes effect, on this choice.
- The choice is render-only, your generated world data stays valid either way. It applies when the generator starts.

The same switch exists on [Deco Mesh entries](#deco-meshes-decoration-bound-to-surfaces), without the Mesh Type picker, decos have no custom component class.

## Fragment Stability and Prefer Fragment

Same semantics as on [Material entries](Multi-Material-and-Seamless-Material-Blending#fragment-stability-and-prefer-fragment): four classes (Stable, Passive, Chain Same Type, Chain Any) that decide the mesh's role during [world fragmentation](Fragmentation), plus a Prefer Fragment tie-breaker. Meshes default to Passive: they are usually not load-bearing.

## Collision Profile and Collision Enabled

A per-mesh override for the collision of this entry's instances, in the **Collision** group. **Collision Profile** starts on `None`, which means the instances use the [IM Collision Profile](LOD-and-View-Range#instanced-mesh-collision-and-shadows) of their LOD layer. Set a profile and it wins for this mesh, together with the **Collision Enabled** mode next to it, which is only read while a profile is set. Whether instances collide at all stays a decision of the layer, through **Instanced Mesh Collision**.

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
- **Offset**: a default location, rotation, scale relative to the polygon surface.
- **Random Position Offset**: moves each deco at random by up to this much per axis. Unlike on World Mesh entries the unit is centimeters. On Cubic, Basic and Hexagonal chunks a deco stands at the centre of its face while the offset is 0, and any offset also spreads the decos over the whole face.
- **Spread Over Face** (default on): the switch behind that spreading. Off, a deco stays at the centre of the face and only the offset moves it, so a few centimeters keep equal decos on one face apart without letting them reach over its edges. Smooth chunks place decos by their own rule and ignore it.
- **Random rotation and random scale knobs**: same idea as on World Mesh entries, varied per instance.
- **Normal Mode**: a 9-way filter on the polygon's normal that decides which surface orientations the decoration is allowed to land on. The values come in three groups:
  - `Z Plus` / `Z Zero` / `Z Minus`: upward-facing, horizontal-sideways, downward-facing along the Z axis.
  - `X Plus` / `X Zero` / `X Minus`: same split along the X axis.
  - `Y Plus` / `Y Zero` / `Y Minus`: same split along the Y axis.

  `Zero` variants target near-vertical surfaces on that axis, `Plus` and `Minus` variants target faces actually pointing along the axis.
- **Normal Tolerance** (0 to 1, default `0.3`): the allowed deviation from the preferred Normal Mode. `0` means exact match only. The check looks at one component of the surface normal, so on the Plus and Minus modes `1` accepts every face that does not point the opposite way.
- **Align to Polygon Normal** (default on): when on, the decoration is tilted to match the surface normal (grass that follows slopes). When off, the decoration stays upright regardless of surface tilt (flowers that always point up).
- **Align Strength** (0 to 1, default `1`): how far the deco follows the normal while Align To Polygon Normal is on. `1` stands it along the normal, `0` leaves it upright, `0.5` tilts it half way, 22.5 degrees on a 45 degree slope, so a plant on steep ground neither leans out of the slope nor half floats beside it.
- **Water Surface Height** (centimeters, `0` is off): the same idea as on [World Mesh entries](#water-surface-height). A deco on the ground under water is scaled in height so that this point of the mesh reaches the surface above its foot, floating leaves on stems of any length.
- **Min Water Stretch** (default `0.25`) and **Max Water Stretch** (`0` is no limit): the lowest and the highest height scale a deco with a Water Surface Height is placed with. Outside them it is not placed. The default minimum keeps a plant from lying pressed flat in a film of water. Both together are a band of water depths, because a depth is the scale times the Water Surface Height.
- **Hold At Min Water Stretch** and **Hold At Max Water Stretch**: place a deco outside the band at that edge of it instead of leaving it out. A plant that stands in shallow water at its own size, or one that covers the deep bed at its largest.
- **Water Stretch Edge Noise** (centimeters of water depth, `0` is off): moves both edges of the band a little per spot, so the decos thin out over that depth instead of ending along one depth line.
- **Use Legacy UE Instancing**: renders this deco mesh through Unreal's `InstancedStaticMeshComponent`, same fallback idea as on [World Mesh entries](#use-legacy-ue-instancing), off by default.

<p><img width="896" alt="A cut through ground with a flat part, a steep slope, a cliff and an overhang: flat faces match Z Plus, vertical faces Z Zero, the underside Z Minus, and the steep slope matches none at a tolerance of 0.3" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Instanced-Static-Mesh-Support/deco-normal-mode.png" /></p>

## Deco Bindings

The `Deco Binding List` (also on Resources) ties material indices to weighted lists of deco meshes. Each binding says "whenever these materials are exposed at the surface, scatter these decos on top". Example: "on every grass material, place grass-blade-A (weight 30), flower-B (weight 10), mushroom-C (weight 1)". Weights are whole numbers.

A binding has a few more rows than its two lists (the materials it sits on and its mesh entries):

- **Name**: a label for the list.
- **Meshes Per Block**: how many decos a block face gets. On Smooth chunks the triangles of a face share the count. An entry that points at no mesh leaves its slot unplaced, which is how you thin a binding out.
- **Branch**: limits the binding to one side of the biome's [Dual Switch](Biome-Configurations#dual-switch). **Both Branches** is the default, **Branch A** is where the switch is above zero, which includes every block of a biome without a Dual Switch, and **Branch B** is the rest.
- **Material Above the Surface**: tests the block the decorated face looks into, the one above a top face. That is air for open ground and the ocean material for ground under water, which is how one ground material carries land plants on the shore and water plants on the lake bed. An empty list means any, and **Activate Blacklist** turns the list around like on every filter.

Bindings that sit on the same material and agree on these filters are merged: their mesh entries go into one pool, picked by weight, and the number of meshes per block is the highest **Meshes Per Block** among them, not the sum. A binding with a filter of its own is a pool of its own and places its own count in addition.

Biomes can opt in or out of specific bindings through the [Deco Binding filter](Biome-Configurations#deco-binding-filter), so a desert biome can suppress the "grass on soil" binding without changing the global list.

## Where decoration belongs

Use the [World Meshes list](#world-mesh-entry-properties) for anything that should persist or interact (collision, fragmentation, terraforming). Use the Deco Meshes list for purely cosmetic surface clutter. The two are independent, you can have both filled in the same world without conflict.

# Per-LOD ISM activation

Mesh-instance rendering is gated per LOD layer. The [LOD detail editor](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) has these toggles:

- **Render Instanced Meshes**: master switch. When off, no [World Mesh instances](#world-mesh-entry-properties) render on this layer at all. Useful when a distant layer should look like a clean silhouette without per-mesh detail.
- **Enable Deco Meshes**: same idea for [decoration meshes](#deco-meshes-decoration-bound-to-surfaces). Typically only on the finest layer, decoration on distant layers is too small to read.
- **Instanced Mesh Collision** (with conditional **IM Collision Profile** and **IM Collision Enabled**): mirrors the per-chunk Collision settings, but for ISM instances. When on, the next two fields appear and you can pick the profile and the enabled mode for the instances. Recommended only on the finest layer, smaller meshes can otherwise get expensive fast.
- **Instanced Mesh Shadows**: ISM instances cast shadows on this layer. Recommended on the two finest layers only, ISM shadows on coarser layers cost more than they contribute visually.
- **Instanced Mesh Affect Lumen**: ISM instances participate in Lumen GI and Distance Field Lighting. Same trade-off as the chunk-mesh equivalent on [Shadows](LOD-and-View-Range#shadows). Takes effect at the next ISM rebuild.
- **Deco Mesh Shadows**, **Deco Mesh Ray Tracing**, **Deco Mesh Contact Shadow Only**, **Deco Mesh Affect Lumen**, the two **Distance Field** switches, **IM Shadow Cache** and **IM Wind Disable Distance**: the lighting and wind switches for the thousands of deco instances a chunk carries. They are explained row by row on [LOD and View Range](LOD-and-View-Range#instanced-mesh-collision-and-shadows).

<p><img width="436" alt="The Instanced Mesh group of a LOD layer: collision with its profile, the shadow, ray tracing, Lumen and distance field switches of instanced and deco meshes, and Enable Deco Meshes" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Instanced-Static-Mesh-Support/lod-instanced-mesh.png" /></p>

On Smooth chunks one world-wide setting belongs here as well: [Deco Placement](WorldGen-Config-Window#deco-meshes) on the World page decides whether decos are redrawn around a terraform or keep their spot.

For tuning ISM count and pool sizes under load, see [Performance Tuning, Detail-Rich Worlds](Performance-Tuning#detail-rich-worlds-dense-meshes-multi-material).

# Where to go next

- **Edit the mesh list visually**: [WorldGen Config Window, Resources](WorldGen-Config-Window#resources-section).
- **Place meshes through biome rules at generation time**: [Biome Configurations](Biome-Configurations#instruction-detail-editor-the-right-panel).
- **Place or remove meshes at runtime**: [Terraforming](Terraforming).
- **Stochastic mesh picks**: [Random Mesh Selector](#random-mesh-selector) and the broader [Resource Selectors](Biome-Configurations#resource-selectors).
- **Per-mesh collision profile through the background material**: [Multi-Material, Mesh-side material defs](Multi-Material-and-Seamless-Material-Blending#mesh-side-material-defs).
- **How structural meshes participate in fragmenting the world**: [Fragmentation](Fragmentation).
- **Per-LOD ISM toggles in context**: [LOD and View Range](LOD-and-View-Range#per-lod-feature-switches).
- **Tune ISM count, pool sizes, and frame budgets**: [Performance Tuning](Performance-Tuning#detail-rich-worlds-dense-meshes-multi-material).
- **Round worlds and rotation to a planet origin**: [Flat Worlds and Planets](Flat-Worlds-and-Planets).
