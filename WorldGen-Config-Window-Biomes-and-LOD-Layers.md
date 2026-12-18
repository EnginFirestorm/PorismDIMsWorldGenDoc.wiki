# WorldGen Config Window: Biomes and LOD Layers

This page continues [WorldGen Config Window](WorldGen-Config-Window) with the two areas of the window that carry the most fields, **Biomes** and **LOD Layers**. The window itself, the World, Resources and Style areas and the widgets every area shares are on the main page.

## Biomes Section

<p><img width="896" alt="The Biomes Overview of the Black Forest definition: the source line, the biome list and the four buttons Export Internal to DataTable, Import DT to Internal, Disconnect DataTable and + Add Biome marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/biomes-overview.png" /></p>

Selecting **Biomes** in the tree shows the **Biomes Overview** in the middle panel.

### Biomes Overview

- **Source indicator** at the top: *Internal* or *External DataTable*, plus a validation status for the DataTable (struct match, row count, etc.).
- **Full biome list**. Each row shows the biome name (or `Biome <N>` if it has no name), the instruction count summed across the 12 instruction stages, the template count from stage 12, and a `(Hidden)` badge when the biome's hidden flag is on.
- **Buttons** along the top:
  - `Export Internal to DataTable`: create a new DataTable asset from the internal list. Default name is `<WorldGenDefName>_BiomeDT`, default location is the WorldGenDef's package folder. Each biome row is named after its *Biome Name* if set, otherwise `Biome_<index>`.
  - `Import DT to Internal`: copy the linked DataTable's rows into the internal list and disconnect the DataTable. The current internal list is replaced.
  - `Disconnect DataTable`: stop using the external DataTable without copying rows into the internal list. Useful when you want to switch tables without merging.
  - `+ Add Biome`: append a new empty biome entry to whichever source is currently active.

See [Biome Configurations](Biome-Configurations) for every per-biome field and the 12-stage instruction system in detail.

### Biome Combined Panel

Selecting a specific biome row (e.g. `Biome 0`) switches the middle panel to the **Biome Combined Panel**. The top of the panel is a header editor with the biome's global settings:

<p><img width="896" alt="The Biome Combined Panel of the biome BroadleafForest: Domain, Shaping, Ocean, Deco Binding Filter and Chunk Volumes on top, the Instruction Stages below with the stage Universal - Material 2 opened" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/biome-panel.png" /></p>

- **Biome Name**: editable text. Used as the biome's identifying label and (when exporting) as the DataTable row name.
- **Hidden** (checkbox): takes the biome out of generation without deleting it, see [Biome Hidden](Biome-Configurations#biome-hidden).
- **Domain Noise** (noise picker): the noise field that decides where the biome lives in the world. The recommendation is to make domains larger than the largest chunk so neighboring chunks always agree on which biome a block belongs to.
- **Shaping**:
  - *Domain Overlap* slider: how much of the biome's domain bleeds into neighboring biomes' domains, used for blending. This is the property [Biome Configurations](Biome-Configurations#domain-over) calls *Domain Over*.
  - *DualSwitch Noise* (noise picker): a secondary noise whose sign picks between the two shape noises *GenA Noise* and *GenB Noise*, and with them which *Branch A* / *Branch B* instruction stages run. Both sides share the same domain but produce different surface results, so a single biome entry covers two visually-distinct sub-variants.
  - *Dual Switch Follows Biome Offsets* (checkbox): reads the Dual Switch at the position the [Biome Offsets](WorldGen-Config-Window#biome-offsets) moved the sample to, so the border between the two branches frays together with the biome's outline.
  - *GenA Noise* / *GenB Noise* (noise pickers): the two terrain shape noises the DualSwitch selects between. See [Gen A and Gen B](Biome-Configurations#gen-a-and-gen-b).
  - *Overlap* slider: the blend width between *GenA Noise* and *GenB Noise* across the DualSwitch boundary. See [Overlap](Biome-Configurations#overlap).
- **Ocean**: the *Overwrite World Ocean* checkbox. When on, this biome ignores the global ocean and exposes per-biome ocean fields (the *Generate Ocean* selection, height and material) so coastal or volcanic biomes can have their own water rules.
- **Deco Binding Filter**: a list of binding indices plus the **Activate Blacklist** checkbox. Lets a biome opt in or out of specific deco bindings without changing the global binding list.
- **Chunk Volumes**: rules that place volume actors, a ground fog for example, in the chunks this biome covers. See [Chunk Volumes](Biome-Configurations#chunk-volumes).
- **Remove Biome** button.

Below the header is a tree of 13 expandable stages under **Instruction Stages**. The first 12 are instruction stages, the 13th is templates. The window names each stage by group, kind and pass, for example **Universal - Material 1 (Current Chunk)** or **Branch B - Mesh 2 (Cross-Chunk)**, and the number in brackets at the end of a row is how many instructions the stage holds.

| Stage | Purpose                          | Pass                |
|------:|----------------------------------|---------------------|
|   0   | Universal, Material 1            | Own chunk only      |
|   1   | Universal, Material 2            | Cross-chunk scans   |
|   2   | Universal, Mesh 1                | Own chunk only      |
|   3   | Universal, Mesh 2                | Cross-chunk scans   |
|   4   | Branch A, Material 1             | Own chunk only      |
|   5   | Branch A, Material 2             | Cross-chunk scans   |
|   6   | Branch A, Mesh 1                 | Own chunk only      |
|   7   | Branch A, Mesh 2                 | Cross-chunk scans   |
|   8   | Branch B, Material 1             | Own chunk only      |
|   9   | Branch B, Material 2             | Cross-chunk scans   |
|  10   | Branch B, Mesh 1                 | Own chunk only      |
|  11   | Branch B, Mesh 2                 | Cross-chunk scans   |
|  12   | Templates                        | Cross-chunk         |

Refer to [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) for a conceptual walk-through.

Each expanded stage contains a tree of instructions (stages 0-11) or template entries (stage 12). Every row has:

<p><img width="448" alt="The Instruction Stages of the biome BroadleafForest with the stage Universal - Material 2 opened: the number on the right of a stage counts its entries, every entry carries its Up, Down and Remove buttons (marked on one row), and + Add Instruction ends the list" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/instruction-stages-tree.png" /></p>

- Up and Down buttons to reorder the entry within its stage.
- Remove to delete the entry.
- Clicking the row opens the **Instruction Detail Editor** (or **Template Detail Editor** for stage 12) in the right panel.

Because instructions within a stage run in order and a later match overwrites an earlier one, the up/down buttons are not cosmetic, they change the result. See [Stage evaluation order](Biome-Configurations#stage-evaluation-order). The visible tree makes it obvious when two instructions contradict each other, which is much harder to spot in the standard array UI.

### Instruction Detail Editor

The right panel shows these fields for any selected instruction:

- **Output**: the material or mesh the instruction writes, picked through an [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) with thumbnail and drag-and-drop.
- **Scan Type**: *Direct* tests the block itself, the TopLayer and BottomLayer types look for a surface first. See [Scan Type](Biome-Configurations#scan-type).
- **Range** and **Thickness**: how far a scan looks and how many hits in a row it needs. See [Thickness and Range](Biome-Configurations#thickness-and-range).
- **Direction Point**: the point the Around scan types scan toward or away from.
- **Noise Filter** (noise picker): the FastNoise2 string or Blueprint Noise Editor class that decides where the instruction fires inside the biome. It fires where the noise is zero or below. **Noise Filter Follows Biome Offsets** below it reads the noise at the position the [Biome Offsets](WorldGen-Config-Window#biome-offsets) moved the sample to.
- **Current Block Materials**: a list of material indices plus the **Activate Blacklist** checkbox. The instruction only fires on blocks whose material is on the list or, as a blacklist, is not on it.
- **Neighbor Scan Materials**: same pattern, but tested on the blocks a scan walks over.
- **Current Block Meshes** and **Neighbor Scan Meshes**: the mesh equivalents, shown in mesh stages.
- **Remove Instruction** button.

<p><img width="444" alt="The Instruction Detail Editor in the right panel: Output, Scan Type, Range and Thickness, Noise Filter, then the four filter lists Current Block Materials, Current Block Meshes, Neighbor Scan Materials and Neighbor Scan Meshes" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/instruction-detail-editor.png" /></p>

Every field is explained with its rules on [Biome Configurations](Biome-Configurations#instruction-detail-editor-the-right-panel).

### Template Detail Editor

When a template is selected in stage 12, the right panel shows:

- **Template**: the template asset picker with thumbnails and drag-and-drop.
- **Foundation Mat Override**: replaces the template's own foundation material for this biome.
- **Spawn Noise** (noise picker): the noise field that decides where the template tries to spawn within the biome. It spawns where the noise is negative.
- **Surface Indicator Mat Override**: replaces the material the template uses to find its surface.
- **Ground Filter Override**: a list of materials with **+ Add** and the checkbox **Activate Blacklist (Default: Blacklist)**, replacing the template's own ground rules.
- **Remove Template** button.

<p><img width="896" alt="A template entry of a biome selected in the Templates stage, and its detail editor in the right panel" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/template-detail-editor.png" /></p>

These overrides let a single template asset behave differently in different biomes without you having to duplicate the template itself. A biome's template entry has no transform of its own. Anchor, rotation and mirroring belong to the template entry in the [Templates list](WorldGen-Config-Window#the-nine-sub-categories).

Because templates are cross-chunk, editing them in the Config Window keeps you aware of the per-biome context: the overrides sit next to the noise so you never lose track of which biome you are tweaking.

## LOD Section

<p><img width="896" alt="The editor of LOD Layer 4, the finest layer of the Black Forest definition, with the groups Block Shape, Collision, Shadows, Features and Instanced Mesh" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/lod-layer.png" /></p>

Selecting **LOD Layers** in the tree shows the LOD layer list in the middle panel. Each layer represents one step in the LOD stack, from the close-range high-detail chunks the player stands on to the far-range coarse chunks that fill the horizon.

Selecting a layer opens its property editor in the right panel. The editor groups properties under bold headers similar to the World section, with one subtle difference: when the layer's source is an external DataTable, the editor adds a **Layer Name** field at the top that renames the DataTable row.

### Layer header

- The header shows `LOD Layer <index> (<row name>)` in DT mode, or just `LOD Layer <index>` in inline mode.
- A **Remove Layer** button next to the header deletes the layer.

### Block Shape

- **Chunk Type** (enum): the geometry template for blocks at this LOD layer. Picking a new type also auto-assigns a matching *Block Tools* class so the layer keeps a working block configuration.
- **Block Tools** (class picker): the Blueprint class that holds per-LOD feature toggles for the chosen chunk type. The detail editor inlines every property tagged with category *BlockDef* on the selected class, so you can edit the chosen block's defaults right inside the LOD layer without opening a separate Blueprint editor. Float, bool, int, and enum properties are all supported inline.
- **Block Definition (\<Class\>)**: the inlined CDO properties of the *Block Tools* class. The list of fields here changes depending on which class is picked, this is where Cubic-specific bevels and crumple knobs, Smooth-specific polygon density and refine passes, and similar live for the layer.

<p><img width="446" alt="The Block Shape group of a LOD layer: Chunk Type, Block Tools with the block definition's own fields inline, then Sector Count, Block Size Multi, Chunk Size Multi, Shape Upscale Mode and Full Rows At Water Line" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/lod-block-shape.png" /></p>

### Sizing

- **Sector Count** (X, Y, Z): the chunk-streaming radius for this LOD layer, in chunks per axis. Multiplied by the layer's block and chunk multipliers, this becomes the layer's view distance in world units.
- **Block Size Multi** (double, minimum 0.01): per-LOD multiplier on the base block size. Higher values produce coarser, larger blocks.
- **Chunk Size Multi** (X, Y, Z): per-axis multiplier on the chunk's block-count.
- **Shape Upscale Mode**: evaluates the shape noise on a coarser lattice and fills the gaps by voting. Off by default. See [Shape Upscale Mode](LOD-and-View-Range#shape-upscale-mode).
- **Prevent Empty Tiebreaker**: shown for an upscaled layer, see [Prevent Empty Tiebreaker](LOD-and-View-Range#prevent-empty-tiebreaker).
- **Full Rows At Water Line**: shown for an upscaled layer in a world with a flat ocean, see [Full Rows At Water Line](LOD-and-View-Range#full-rows-at-water-line).

In the window these rows follow the Block Definition inside the **Block Shape** group.

### Collision

- **Collision** (bool): the master switch. When off, no collision is generated for this layer. When on, the rest of the collision fields appear.
- **Collision Profile**: the Unreal collision profile name applied to chunks at this layer. Together with *Collision Enabled* it applies to every material that has no collision profile of its own.
- **Collision Enabled**: standard *No Collision* / *Query Only* / *Physics Only* / *Query And Physics* enum.
- **Collision Type**: the geometry algorithm. Every layer starts on *Automatic (by Chunk Type)*, which picks the fitting algorithm when generation starts. *Box* (greedy box merge) is fastest and ideal for cubic chunks, *Convex* covers beveled, crumpled and smooth chunks, with *Convex (One per Block)* and *Convex (Groups per Block)* as the variants that need fewer bodies. *HexBox* and *HexBox5* are specific to hexagonal geometry, *HexBox* is the cheaper variant but needs near-equilateral hexagons, *HexBox5* works on any aspect ratio at higher body count. See [Collisions](Collisions#algorithms).
- **Collision Size Offset** (float, -10 to +10, in Unreal units multiplied by the layer's Block Size Multi): grows or shrinks every collision body by this amount. Positive values extend hitboxes outward, negative values shrink them.

<p><img width="446" alt="The Collision group of a LOD layer with collision switched on and its dependent fields shown" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/lod-collision.png" /></p>

### Shadows

- **Shadows** (bool): chunk meshes at this layer cast shadows when on.
- **Affect Lumen** (bool): chunk meshes contribute to Lumen GI and Distance Field Lighting. Disable on far-LOD layers to reduce update cost, the toggle takes effect at the next world restart because chunks have to be reassigned to the right component pool.
- **Cache Partially Visible Groups** (bool): also cache draw commands for chunk groups that are only partly visible. Recommended on for coarse layers, off for the finest layer, see [the LOD reference](LOD-and-View-Range#shadows) for the trade-off.

<p><img width="446" alt="The Shadows group of a LOD layer: Shadows, Affect Lumen and Cache Partially Visible Groups" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/lod-shadows.png" /></p>

### Features

- **Transparency Support** (bool): generate the extra polygons for [Transparency Polygons](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Material-and-Seamless-Material-Blending#transparency-polygons) on this layer.
- **Render Chunk Border** (bool): debug aid that draws chunk edges so you can see boundaries while authoring.
- **Render Instanced Meshes** (bool): toggle whether World Mesh instances render at this layer at all. Off on a layer means no trees, props, or structural meshes show up there.
- **Use Multi Material** (bool): switches the layer to multi-material rendering through the master material defined by the matching Multi-Material group. It only takes effect on a layer whose Chunk Type is ChunkSmooth, on every other chunk type it is switched off when the generator starts.
- **Terrain World Position Offset** (bool): lets the terrain's materials move vertices on this layer, see [Terrain World Position Offset](LOD-and-View-Range#terrain-world-position-offset).
- **Debug Material** (asset picker): a single material that overrides everything on the layer when debug rendering is active. Useful for visualizing which layer a piece of terrain belongs to.

<p><img width="446" alt="The Features group of a LOD layer: Transparency Support, Render Chunk Border, Render Instanced Meshes, Use Multi Material, Terrain World Position Offset, Debug Material and Direction Cull" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/lod-features.png" /></p>

### Simple Material (mutually exclusive with Multi-Material)

When *Use Multi Material* is off, the panel exposes:

- **Use Simple Material** (bool): replaces complex materials with flat-color approximations driven by the *Simplified Color* on each material entry. Used together with the *Simplified Base Material* set in the World section. Mutually exclusive with multi-material rendering.

### Direction Culling

- **Direction Cull** (bool): the master switch. Triangles facing away from the registered walker are culled at chunk-build time. Affects the visual mesh only, collision and ray tracing are unaffected.
- **Direction Cull Tolerance** (float, -1 to 0): dot-product threshold between the triangle normal and the direction from the chunk to the walker. *0* keeps every triangle that faces the walker at all (up to 90 degrees away from that direction), *-1* keeps everything. Default *-0.5*.
- **Direction Regen Threshold** (float, -1 to 1): how far the walker has to rotate before chunks regenerate their culled mesh. *0.5* is roughly 60 degrees, *0* is 90 degrees, *-0.5* is 120 degrees.

### Instanced Mesh

- **Instanced Mesh Collision** (bool): enables collision on instanced meshes (trees, rocks) at this layer. Reveals the next two fields when on.
- **IM Collision Profile** (FName): collision profile for the instances.
- **IM Collision Enabled** (enum): collision-enabled mode for the instances.
- **Instanced Mesh Shadows** (bool): instanced meshes cast shadows.
- **Instanced Mesh Affect Lumen** (bool): instances contribute to Lumen. Same trade-off as the chunk-mesh equivalent above, takes effect at the next ISM rebuild.
- **Deco Mesh Shadows**, **Deco Mesh Ray Tracing**, **Deco Mesh Contact Shadow Only**, **Deco Mesh Affect Lumen**, **Instanced Mesh Distance Field**, **Deco Mesh Distance Field**, **IM Shadow Cache** and **IM Wind Disable Distance**: the lighting and wind switches of the layer's instanced and deco meshes. Each one is explained in the table under [Instanced Mesh Collision and Shadows](LOD-and-View-Range#instanced-mesh-collision-and-shadows).
- **Enable Deco Meshes** (bool): decoration meshes (grass, surface clutter) render on this layer. Typically only on the finest layer.

<p><img width="436" alt="The Instanced Mesh group of a LOD layer with its collision, shadow, Lumen and deco mesh switches" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/lod-instanced-mesh.png" /></p>

The right panel is scrollable, so the property list expands cleanly even on shorter monitors.

## Where to go next

- **The window itself, the World, Resources and Style areas and the shared widgets**: [WorldGen Config Window](WorldGen-Config-Window).
- **What every biome field does, the 12-stage instruction system and templates**: [Biome Configurations](Biome-Configurations).
- **What every LOD field does, sizing and the feature switches**: [LOD and View Range](LOD-and-View-Range).
- **Biome and LOD lists in a DataTable**: [DataTable Workflow](WorldGen-Config-Window#datatable-workflow).
