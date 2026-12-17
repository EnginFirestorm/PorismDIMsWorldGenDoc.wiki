# WorldGen Config Window

The **WorldGen Config Window** is a custom editor window that gives you a single, guided UI for configuring a WorldGenDef Blueprint. Instead of navigating thousands of nested properties in the standard Details Panel, or hand-editing DataTables row by row, you get a three-column layout with tree navigation, thumbnail-driven asset pickers, drag-and-drop support and a visual biome editor.

For most users, and especially for anyone new to the plugin, this window is the **recommended way** to set up a world generator.

At a high level, the window is built around four ideas:

1. **One class at a time.** You pick a WorldGenDef from the toolbar, and everything in the window targets that class until you pick another.
2. **Tree-driven navigation.** A left-hand tree splits the configuration into four clearly-scoped areas (World, Resources, Biomes, LOD).
3. **Visual resource picking.** Every asset index is surfaced as a thumbnail, in the list, in the dropdowns, and in the detail editors, so you never have to memorize which number or name an entry has.
4. **Transactional Save.** Edits stay in a working copy until you press Save, which runs a short housekeeping pipeline (Blueprint compile, BlockTools authoring, Simplified Color sampling, DataTable sync) in one atomic step.

# Opening the Window

There are several ways to open the Config Window. They all end up at the same place.

## Menu Entry
Go to `Window → Porism Tools → WorldGen Configuration` in the main editor menu. This opens an empty window, pick a WorldGenDef class from the toolbar dropdown to start editing.

The same `Porism Tools` submenu carries two more entries: **Noise Preview**, which opens the [Noise Preview](Noise-Preview) window, and **Convert old noise content**, the one-time conversion for noise written before the [FastNoise2 v1.1.1 update](FastNoise2#the-v111-update).

## Double-Click a WorldGenDef Blueprint
Double-clicking a WorldGenDef Blueprint in the Content Browser intercepts the standard Blueprint editor and opens the Config Window already targeted at that class. This is the fastest route once your WorldGenDef exists.

# Overall Layout

The window is a three-column splitter with a toolbar on top. Column widths are saved between sessions, so once you tune the layout it stays tuned.

<img width="1500" alt="WorldDefConfig" src="https://github.com/user-attachments/assets/50aa8fb3-e510-452e-85d2-f49a401fb77a" />

You can drag the splitters to resize each column to your liking.

## Toolbar

### WorldGenDef Class Picker
A dropdown at the top of the window that lists every WorldGenDef Blueprint class in the project. Pick one to start editing. The Config Window always works against **one class at a time**: switching classes writes pending changes only if you Save first.

If no class is selected, the rest of the window stays inert: the tree panels render placeholders and the Save button is disabled. Pick (or create) a WorldGenDef Blueprint to populate the UI.

### Save Button
Writes all pending edits back to the selected WorldGenDef. Save is a multi-step pipeline so the asset survives editor restarts cleanly:

1. **Auto-samples Simplified Colors** for every material whose *Simplified Color* is still at the default gray. The window reads the cached material thumbnail (or renders one on the fly), averages the central pixels, and writes the result. Materials where you already set a custom Simplified Color are left alone.
2. **Creates BlockTools Blueprints** for any LOD layer that still points its *Block Tools* at a native C++ class. The new Blueprint subclass is named `BP_<NativeClassName>_LOD_<LayerIndex>` and lives in the same package folder as the WorldGenDef. From then on, in-editor tweaks to that layer's block parameters are stored in a real Blueprint asset and survive engine upgrades.
3. **Syncs working-copy DataTables** back to their source assets when biomes or chunk layers come from external DataTables (see [DataTable Workflow](#datatable-workflow)).
4. **Marks every touched package dirty** (the WorldGenDef, the Biomes DataTable, the Chunks DataTable, and any auto-created BlockTools Blueprint packages) and saves them to disk in one go.
5. **Compiles all relevant Blueprints** after the save. Compiling after the save means the saved CDO values get serialized back into the Blueprint's defaults, which is what makes them survive a CDO regeneration on editor restart.
6. **Toast notification**: a 3-second banner confirms success (green) or reports failure (red).

The Save button is disabled until a WorldGenDef is loaded.

# Left Panel: Navigation Tree

The left column is a small, always-expanded tree with four root nodes. Selecting any of them drives what you see in the middle and right panels.

1. **World**: Global WorldGenDef settings.
2. **Resources**: Asset lists (materials, meshes, templates, and so on). Expands into nine sub-categories.
3. **Biomes**: Biome list plus the stage detail editor (12 instruction stages + 1 template stage, 13 total).
4. **LOD**: LOD layer list.

The tree structure exists to prevent you from getting lost, each root narrows the focus so the rest of the window is only ever showing one conceptual area at a time. Clicking a root node resets the middle and right panels to that area's "overview" view.

# The Four Root Sections

## 1. World Section

<img width="1505" alt="WorldGenDefWorld" src="https://github.com/user-attachments/assets/214f371d-e401-4b81-8365-4cac3cfa143d" />

Selecting **World** in the tree shows every global WorldGenDef property in the middle panel, grouped under bold section headers. The right panel stays empty here unless a sub-property has its own detail editor.

### General

The skeleton of the world: how chunks are sized, how the world extends per axis, how the cache is laid out, and which DataTables (if any) feed the biome and LOD lists.

- **Chunk Block Size** (X, Y, Z): how many blocks fit into a single chunk on each axis. Bigger chunks use more memory per chunk but result in fewer chunks overall, so fewer draw calls and fewer streaming decisions.
- **Base Block Size**: the size of one block in Unreal units (centimeters). Sets the visual scale of the world.
- **Axis Behavior** (X, Y, Z): an enum per axis controlling world extent. *Infinity* lets the world stretch as far as the integer and file-system limits allow, *SingleChunk* renders only one chunk on that axis (useful for thin 2.5D worlds), other entries cover the values in between.
- **Cache File Size**: chunks per axis per on-disk cache file. Even values, minimum 4, maximum 64. Changing this invalidates existing cache and save data, so set it once at the start of a project.
- **Custom Feature Defaults**: a dynamic integer array. Each entry is the default value for one custom block property slot (HP, ownership, faction, age, anything you write per block at runtime). The array length defines how many custom slots each block carries, changing it after the fact invalidates custom save data. See [Custom Block Values](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Custom-Block-Values) for the runtime side.
- **Chunks DataTable** (asset picker): an external DataTable defining the LOD layers. Optional, if empty, layers come from the WorldGenDef's internal *World Chunks* array.
- **Biomes DataTable** (asset picker): an external DataTable listing biomes. Optional, if empty, biomes come from the WorldGenDef's internal *World Biomes* array. Setting one here loads the rows into the window's working copy and clears the current biome selection.

Both DataTable pickers go through the [DataTable Workflow](#datatable-workflow) described further down.

### Shaping

The terrain-shaping noise that runs across every biome before per-biome generation kicks in.

- **World Gen** (noise picker): the main noise that shapes the global terrain. Either a FastNoise2 Base64 string or a [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) class. Defines the overall landscape on top of which biomes paint their materials and meshes.
- **Noise Scale** (X, Y, Z): per-axis multiplier on the noise input coordinates. Smaller values stretch features out and create larger landscapes, larger values pack features tighter.
- **Noise Coordinate Offset** (X, Y, Z, in Unreal units): a global offset added to every noise lookup. Shifts the entire generation result without moving the chunks themselves, which makes it useful for aligning a pre-authored noise graph to a specific in-world origin, "same world, different piece of it". Changing it is part of the cache identity, so the world regenerates cleanly. The value is in world units and gets converted to blocks internally, so with the default Base Block Size of 100 an entry of `(0, 0, 100)` moves the pattern up by one block, and anything smaller than one block size rounds away to no shift at all.
- **Gen Only Test** (noise picker): a debug field. While it is filled, generation uses *only* this noise and ignores every biome, which makes it the fastest way to look at one noise on its own before wiring it into a biome. It bypasses the *World Gen* pass above as well, so what you see is the graph alone and not what it will produce once it sits inside a biome. Neither biomes nor templates are compiled for such a run.
  **The run is sealed off from this world's cache**: it generates into a throwaway folder of its own under the project's `Saved/`, deleted again when generation stops, so the world's own cache is neither read nor written and there is nothing to clear afterwards. It is a look and not an edit: while it runs the generator ignores your save data, so you see the raw noise rather than your terraformed terrain, and terraforming, fragmenting and [Static Mesh Export](Editor-Modes#static-mesh-export) are refused with a message instead of being applied to a preview. Clear the slot again when you are done.
  For a preview that does not touch this field at all, use the [Noise Preview](Noise-Preview) window instead.

### Ocean

The Ocean header has two top-level toggles plus a set of dependent fields. The two toggles are mutually exclusive: turning one on automatically turns the other off.

- **Generate Ocean Flat**: fills every air block below the *Starting Ocean Height* with the ocean material.
- **Generate Ocean Around Center**: fills a sphere around the world origin with the ocean material. *Starting Ocean Height* is interpreted as the sphere radius in this mode. Pair with [Planet Mode](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Flat-Worlds-and-Planets) for planetoid worlds.

When either ocean mode is on, the panel reveals:

- **Starting Ocean Height** (in blocks): the height threshold (flat mode) or sphere radius (around-center mode).
- **Respect Air Bubbles Ocean**: when active, the ocean flood-fill stops at sealed air cavities so caves below the ocean surface stay dry. When inactive, ocean fills every empty block under the threshold.
- **Max Ocean Cavity Expansion** (X, Y, Z, only visible when *Respect Air Bubbles* is on): the maximum distance (in blocks per axis) the cavity check is allowed to walk from the surface inward. Higher values give more accurate cavity detection at higher generation cost.
- **Ocean Default Material** (Asset Index Widget): the material used for the ocean. Picks an entry from the *Materials* list with thumbnail preview and drag-and-drop. See [Asset Index Widget](#asset-index-widget) for the widget itself.

### Biome Offsets

Three independent noise pickers that shift biome boundaries on each axis. The same FastNoise2 string or Blueprint Noise Editor class workflow as everywhere else in the window.

- **Biome Offset X** (noise picker): per-X-axis shift of biome domains. Used to break up clean biome edges and create natural-looking transitions.
- **Biome Offset Y** (noise picker): same for the Y axis.
- **Biome Offset Z** (noise picker): same for the Z axis.

Leave a slot empty if the corresponding axis does not need biome variation, the noise lookup is skipped for empty fields and the generator is a little faster as a result.

### Planet Mode

A single toggle that flips the generator's notion of "up" from world Z to a radial direction from the world origin. See [Flat Worlds and Planets](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Flat-Worlds-and-Planets) for what this changes and what it does not change.

- **Planet Mode** (checkbox): off for the standard flat layout, on for planetoid worlds.

### Performance

- **Simplified Base Material** (asset picker): the master material used for simplified LOD rendering on layers with *Use Simple Material* enabled. The material must expose a Vector parameter named *BaseColor*. The generator drives that parameter from each material's *Simplified Color* per block. When a material is picked here, a 128x128 thumbnail preview appears below the field so you can see what you have selected.

## 2. Resources Section

Expand the **Resources** root in the tree to reveal nine sub-categories. Each one manages a single array on the WorldGenDef. Selecting a category shows the entry list in the middle panel, selecting an entry within that list opens the detail editor in the right panel.

### How resource lists behave

- **Display name format** in the list shows the index, the asset's name, and category-specific extras. Materials with multiple Multi-Material groups defined display as `[G<group>:<localIndex>] <name>`, otherwise as `[<index>] <name>`.
- **Drag from the Content Browser onto the list** adds a new entry (or updates an existing entry if you drop on top of one). The window resolves the asset type and creates a sensible default entry around it.
- **Index 0 is reserved for materials**. The internal *WorldGridMaterial* uses index 0. The user-visible material list starts at index 1.
- **Reference remapping** runs automatically when you remove or move an entry. Every biome instruction, selector, template, and deco binding that referenced the old index is rewritten so nothing silently breaks.
- **Copy List and Paste List** move a whole resource list through the clipboard as plain text: one line per entry, fields separated by `|`, the asset path first. That makes a list portable between two WorldGenDefs (copy in one window, paste in the other), diffable, and editable in any text editor or spreadsheet. Paste skips entries whose asset already sits in the list, and missing trailing fields simply keep their defaults, so shortened or hand-written lines paste fine.

### The nine sub-categories

1. **Materials**
<img width="1505" alt="WorldGenDeMaterial" src="https://github.com/user-attachments/assets/20931a88-3039-4bc0-b8f4-4269fbd13d16" />

   The list of materials the world can use. Each entry references a Material Interface, a *Material Index*, a *Support Transparency* flag, a *Collision Profile Name* (default *BlockAll*), and a *Collision Enabled* mode (default *Query And Physics*), plus the *Simplified Color* for low-LOD rendering and the *Fragment Stability* knobs. Adding a fresh entry creates a default *BlockAll* / *Query And Physics* material with no asset assigned. The detail editor on the right exposes every property of the selected entry.

2. **Multi-Material Groups**
<img width="1505" alt="WorldGenDefMulti" src="https://github.com/user-attachments/assets/d26bed33-3bb1-4d33-b6f4-1874fb51f57d" />

   Each group holds up to 256 material slots and produces one master material on demand. Group 0 owns material indices 0 to 255, Group 1 owns 256 to 511, and so on. The list display shows `[<index>] <name> (<blend mode>, <active count>/256)` so you can see the group's blend mode and how many slots are filled at a glance. Adding a new group automatically pads the *Materials* array to `groups * 256` so the slots are addressable, entries are added to the *Materials* list as you populate the group. A **Build Multi-Material** button on each group's header runs the master-material generation pipeline that wires the slots through the [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) expression nodes.

3. **Meshes**
<img width="1505" alt="WorldGenDefMesh" src="https://github.com/user-attachments/assets/0f08cca5-a585-40da-9004-9a18c12c75a2" />

   The list of mesh entries. Each entry covers one mesh that the generator can place on a block, with its own background material, transform offset, randomization knobs, *Use Direct Instancing* flag, and *Fragment Stability* settings. See [Instanced Static Mesh Support](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Instanced-Static-Mesh-Support) for what these entries cover.

4. **Material Selectors**
<img width="1505" alt="WorldGenDefMaterialSection" src="https://github.com/user-attachments/assets/e7cd52f0-480b-47a4-b10d-e2d45f1b0318" />

   Weighted-random material picks. Each selector holds a list of material entries with weights, the runtime picks one based on the weights. Selectors sit at indices that start at the *RandomMaterial* constant offset (0x00100000), so biome instructions can reference either a concrete material or a selector with the same field. The Asset Index Widget excludes the selector itself from its own dropdown to prevent self-reference loops.

5. **Mesh Selectors**
<img width="1505" alt="WorldGenDefMeshSection" src="https://github.com/user-attachments/assets/280f7aeb-a12e-4aea-8b83-b9231e86260e" />

   Same idea as Material Selectors, for meshes. Useful when a biome should drop one of several decorative meshes per spawn point.

6. **Templates**
<img width="1505" alt="WorldGenDefTemplates" src="https://github.com/user-attachments/assets/73ba1a20-0aea-4f6b-8cbd-f47a2fa708c3" />

   The World Templates list. Each entry references a [Structure Template](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Structure-Templates) asset plus its placement settings (anchor offset, ground check mode, grid spacing, foundation depth, random rotation steps, mirror axes, and so on). Biomes reference templates by their entry's *Template Id* string.

7. **Template Selectors**
<img width="1505" alt="WorldGenDefTemplateSection" src="https://github.com/user-attachments/assets/c75c0b33-8bc7-4f0e-aa87-fc71206db1ed" />

   Weighted-random picks across the *Templates* list. Used by biomes when one of several structural variants should spawn.

8. **Deco Meshes**
<img width="1505" alt="WorldGenDefDecoMesh" src="https://github.com/user-attachments/assets/481a3b85-8fae-41fe-a832-3aa826084fb9" />

   Lightweight decoration meshes (grass, flowers, pebbles) placed directly on polygon surfaces. Each entry holds a Static Mesh, a transform, randomization knobs, and a *Normal Mode* with tolerance that filters which surface orientations the decoration is allowed to land on. Deco meshes have no collision and are not stored in the cache, they regenerate on every chunk refresh.

9. **Deco Bindings**
<img width="1505" alt="WorldGenDefDecoBinding" src="https://github.com/user-attachments/assets/3850cce4-d141-423e-ba62-aa33b0341113" />

   Bindings between materials and the deco meshes that should appear on them. Each binding lists material indices and a weighted list of deco mesh entries, for example, "on every grass material, place 70% grass blades, 25% flowers, 5% mushrooms".

### Middle and right panels

The **middle panel** lists every entry in the selected category. Each row shows a thumbnail and an identifying name so you can scan the list visually rather than by index.

The **right panel** opens a detail editor for the currently selected entry. Fields differ per type (a material asset picker for materials, a mesh picker with drop support for meshes, collision settings for deco meshes, and so on).

### Features exclusive to the Config Window

- **Thumbnail previews** for every asset, a large 64x64 preview next to the entry, plus 24x24 thumbnails inside every dropdown. This matters because every biome instruction references resources by **index**, and a thumbnail tells you instantly whether "index 7" is grass, stone, or a deco shrub.
- **Drag and drop** from the Content Browser. Dropping an asset on the list adds it as a new entry. Dropping on an existing entry snaps the asset to that row instead, useful when you want to swap a resource without disturbing indices.
- **Reference remapping on removal**. Remove a material from the list and every biome instruction that referenced it is updated automatically: references pointing at the removed index are set to *None*, and references pointing at any higher index are decremented so they still point at the right asset. Without this, deleting a material from the middle of the list would silently shift every downstream index and break any biome that used them.
- **Multi-material group operations**. Remove from group, migrate to group, and merge operations all update asset indices for you, so you are never forced to re-save the whole world data after a reshuffle.
- **Unused resource detection**. Flip the *Select Unused* checkbox to highlight resources that no biome instruction, selector, or template currently references, useful for cleanup before shipping.
- **Clone**. Duplicate any entry in one click. Handy for making a "dirt variant" of an existing material without starting from scratch.

## 3. Biomes Section

<img width="1505" alt="WorldGenDefBiome" src="https://github.com/user-attachments/assets/5bfa49d9-a59d-4413-bc79-ec260305d776" />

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

- **Biome Name**: editable text. Used as the biome's identifying label and (when exporting) as the DataTable row name.
- **Domain** (noise picker): the noise field that decides where the biome lives in the world. The recommendation is to make domains larger than the largest chunk so neighboring chunks always agree on which biome a block belongs to.
- **Shaping**:
  - *Domain Overlap* slider: how much of the biome's domain bleeds into neighboring biomes' domains, used for blending. This is the property [Biome Configurations](Biome-Configurations#domain-over) calls *Domain Over*.
  - *DualSwitch Noise* (noise picker): a secondary noise whose sign picks between the two shape noises *GenA Noise* and *GenB Noise*, and with them which *Branch A* / *Branch B* instruction stages run. Both sides share the same domain but produce different surface results, so a single biome entry covers two visually-distinct sub-variants.
  - *GenA Noise* / *GenB Noise* (noise pickers): the two terrain shape noises the DualSwitch selects between. See [Gen A and Gen B](Biome-Configurations#gen-a-and-gen-b).
  - *Overlap* slider: the blend width between *GenA Noise* and *GenB Noise* across the DualSwitch boundary. See [Overlap](Biome-Configurations#overlap).
  - *Overwrite World Ocean* checkbox: when on, this biome ignores the global ocean and exposes per-biome ocean fields (height, material, around-center toggle) so coastal or volcanic biomes can have their own water rules.
- **Deco Binding filter**: a *Blacklist*/*Whitelist* toggle plus a list of binding indices. Lets a biome opt in or out of specific deco bindings without changing the global binding list.
- **Remove Biome** button.

Below the header is a tree of 13 expandable stages. The first 12 are instruction stages, the 13th is templates.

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

- Up and Down buttons to reorder the entry within its stage.
- Remove to delete the entry.
- Clicking the row opens the **Instruction Detail Editor** (or **Template Detail Editor** for stage 12) in the right panel.

Because instructions within a stage run in order, the up/down buttons are not cosmetic, they change evaluation order. The visible tree makes it obvious when two instructions contradict each other, which is much harder to spot in the standard array UI.

### Instruction Detail Editor

The right panel shows these fields for any selected instruction:

- **Name**: optional label, useful for keeping long stages readable.
- **Block / Mesh index**: the target asset, picked through an [Asset Index Widget](#asset-index-widget) with thumbnail and drag-and-drop.
- **Block Material Filter**: a list of material indices plus an *Invert* flag. The instruction only fires on blocks whose material matches (or, when inverted, fails to match) the listed indices.
- **Scan Material Filter**: same pattern, but evaluated on neighboring blocks during cross-chunk passes.
- **Block Mesh Filter** and **Scan Mesh Filter**: mesh equivalents.
- **Noise** (noise picker): the FastNoise2 string or Blueprint Noise Editor class that decides where the instruction fires inside the biome.

### Template Detail Editor

When a template is selected in stage 12, the right panel shows:

- **Template Asset picker** with thumbnails and drag-and-drop.
- **Transform**: Location, Rotation, and Scale rows, each with X, Y, and Z spinboxes.
- **Spawn Noise** (noise picker): the noise field that decides where the template tries to spawn within the biome.
- **Per-biome overrides** for foundation material, ground filter, surface indicator, and 2D surface noise. These fields let a single template asset behave differently in different biomes without you having to duplicate the template itself.

Because templates are cross-chunk, editing them in the Config Window keeps you aware of the per-biome context: the overrides sit next to the transform and noise so you never lose track of which biome you are tweaking.

## 4. LOD Section

<img width="1505" alt="WorldGenDefLod" src="https://github.com/user-attachments/assets/9eb81d9e-d759-4369-96c2-9b415a9299c0" />

Selecting **LOD** in the tree shows the LOD layer list in the middle panel. Each layer represents one step in the LOD stack, from the close-range high-detail chunks the player stands on to the far-range coarse chunks that fill the horizon.

Selecting a layer opens its property editor in the right panel. The editor groups properties under bold headers similar to the World section, with one subtle difference: when the layer's source is an external DataTable, the editor adds a **Layer Name** field at the top that renames the DataTable row.

### Layer header

- The header shows `LOD Layer <index> (<row name>)` in DT mode, or just `LOD Layer <index>` in inline mode.
- A **Remove Layer** button next to the header deletes the layer.

### Block Shape

- **Chunk Type** (enum): the geometry template for blocks at this LOD layer. Picking a new type also auto-assigns a matching *Block Tools* class so the layer keeps a working block configuration.
- **Block Tools** (class picker): the Blueprint class that holds per-LOD feature toggles for the chosen chunk type. The detail editor inlines every property tagged with category *BlockDef* on the selected class, so you can edit the chosen block's defaults right inside the LOD layer without opening a separate Blueprint editor. Float, bool, int, and enum properties are all supported inline.
- **Block Definition (\<Class\>)**: the inlined CDO properties of the *Block Tools* class. The list of fields here changes depending on which class is picked, this is where Cubic-specific bevels and crumple knobs, Smooth-specific polygon density and refine passes, and similar live for the layer.

### Sizing

- **Sector Count** (X, Y, Z): the chunk-streaming radius for this LOD layer, in chunks per axis. Multiplied by the layer's block and chunk multipliers, this becomes the layer's view distance in world units.
- **Block Size Multi** (double, minimum 0.01): per-LOD multiplier on the base block size. Higher values produce coarser, larger blocks.
- **Chunk Size Multi** (X, Y, Z): per-axis multiplier on the chunk's block-count.
- **Noise Sample Detail Level** (int, -1 disables): when set, the layer's surface noise is evaluated as if it were running at the given coarser LOD index. Useful when you want the look of a lower LOD without also changing the block size.

### Collision

- **Collision** (bool): the master switch. When off, no collision is generated for this layer. When on, the rest of the collision fields appear.
- **Collision Profile**: the Unreal collision profile name applied to chunks at this layer.
- **Collision Enabled**: standard *No Collision* / *Query Only* / *Physics Only* / *Query And Physics* enum.
- **Collision Type**: the geometry algorithm. *Box* (greedy box merge) is fastest and ideal for cubic chunks, *Convex* covers beveled and crumpled chunks, *HexBox* and *HexBox5* are specific to hexagonal geometry, *HexBox* is the cheaper variant but needs near-equilateral hexagons, *HexBox5* works on any aspect ratio at higher body count.
- **Collision Size Offset** (float, -10 to +10, scaled by block factor): grows or shrinks every collision body by this amount. Positive values extend hitboxes outward, negative values shrink them.

### Shadows

- **Shadows** (bool): chunk meshes at this layer cast shadows when on.
- **Affect Lumen** (bool): chunk meshes contribute to Lumen GI and Distance Field Lighting. Disable on far-LOD layers to reduce update cost, the toggle takes effect at the next world restart because chunks have to be reassigned to the right component pool.
- **Cache Partially Visible Groups** (bool): also cache draw commands for chunk groups that are only partly visible. Recommended on for coarse layers, off for the finest layer, see [the LOD reference](LOD-and-View-Range#shadows) for the trade-off.

### Features

- **Transparency Support** (bool): generate the extra polygons for [Transparency Polygons](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Transparency-Polygons) on this layer.
- **Render Chunk Border** (bool): debug aid that draws chunk edges so you can see boundaries while authoring.
- **Render Instanced Meshes** (bool): toggle whether World Mesh instances render at this layer at all. Off on a layer means no trees, props, or structural meshes show up there.
- **Use Multi Material** (bool): switches the layer to multi-material rendering through the master material defined by the matching Multi-Material group.
- **Debug Material** (asset picker): a single material that overrides everything on the layer when debug rendering is active. Useful for visualizing which layer a piece of terrain belongs to.

### Simple Material (mutually exclusive with Multi-Material)

When *Use Multi Material* is off, the panel exposes:

- **Use Simple Material** (bool): replaces complex materials with flat-color approximations driven by the *Simplified Color* on each material entry. Used together with the *Simplified Base Material* set in the World section. Mutually exclusive with multi-material rendering.

### Direction Culling

- **Direction Cull** (bool): the master switch. Triangles facing away from the registered walker are culled at chunk-build time. Affects the visual mesh only, collision and ray tracing are unaffected.
- **Direction Cull Tolerance** (float, -1 to 0): dot-product threshold between the triangle normal and the walker direction. *0* keeps only the front-facing 90 degrees, *-1* keeps everything. Default *-0.5*.
- **Direction Regen Threshold** (float, -1 to 1): how far the walker has to rotate before chunks regenerate their culled mesh. *0.5* is roughly 60 degrees, *0* is 90 degrees, *-0.5* is 120 degrees.

### Instanced Mesh

- **Instanced Mesh Collision** (bool): enables collision on instanced meshes (trees, rocks) at this layer. Reveals the next two fields when on.
- **IM Collision Profile** (FName): collision profile for the instances.
- **IM Collision Enabled** (enum): collision-enabled mode for the instances.
- **Instanced Mesh Shadows** (bool): instanced meshes cast shadows.
- **Instanced Mesh Affect Lumen** (bool): instances contribute to Lumen. Same trade-off as the chunk-mesh equivalent above, takes effect at the next ISM rebuild.
- **Enable Deco Meshes** (bool): decoration meshes (grass, surface clutter) render on this layer. Typically only on the finest layer.

The right panel is scrollable, so the property list expands cleanly even on shorter monitors.

# Reusable Widgets

Several widgets appear throughout the window. They behave identically wherever they show up, so once you learn them in one place you know them everywhere.

## Asset Index Widget

Used everywhere you pick a material, mesh, template, or deco mesh by index.

- 64x64 live thumbnail of the currently selected asset.
- Dropdown list with 24x24 previews for each option so you can scan visually.
- Drag and drop from the Content Browser: if the asset is not yet in the list, it is added automatically and then selected, if it already exists, the widget snaps to that index.
- Browse to Asset (sync the Content Browser) and Open in editor buttons.
- When used inside a selector, the widget excludes the selector itself from the dropdown, preventing infinite recursion.

The widget's job is to turn "integer index into an array I can't see" into a visual, drag-and-drop operation. It is probably the single biggest usability win the Config Window provides.

## Noise Picker (Dual Mode)

Used for every noise field in the window, biome Domain, Dual Switch, instruction noise, Spawn Noise, biome offsets, and so on. See [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) for the underlying noise concepts.

- Two side-by-side inputs: a FastNoise2 string and a [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) class picker. Both fields are visible at all times.
- The two are **mutually exclusive**. Whichever you fill greys the other out with a tooltip explaining that you clear the active one first to switch over.
- Browse to BP and Open BP in editor buttons next to the class picker.
- The string field supports normal copy/paste, so transplanting a noise between fields is a select-and-paste operation.

### The field menu

Every noise field carries a **▾** button at the end of its row, and the text box answers a right-click with the same menu. The button is the only way in for the Blueprint half, which handles its own mouse input.

The full list of actions, what each one does, and the formats involved are on [Noise Text Format](Noise-Text-Format#the-field-menu). In short:

| Group | Entries |
|---|---|
| Getting a noise out | **Copy as .fnoise text** (readable, the one to paste into a chat), **Copy as FastNoise2 string** (compact) |
| Putting a noise in | **Paste noise (either format)**, **Create Noise Blueprint from clipboard...**, **Turn the string into a Noise Blueprint...**, **Overwrite this Blueprint from clipboard** |
| Looking at it | **Preview this noise**, which opens the [Noise Preview](Noise-Preview) window on this field |
| This field | **Add height map**, and **Bake this noise into a Height Map...** |

Nothing is stored before it is checked. Whatever you paste is parsed and then handed to FastNoise itself, the same call the generator makes when it builds a world. If the library will not accept the graph you get an error and nothing is written.

### The height map lane

Every noise field has a second, hidden row: a [Height Map](Height-Maps) that either combines with the noise beside it or replaces it entirely. Open it from the field menu with **Add height map**.

- **Height Map**: the map read on this slot. What is in a cell comes out unchanged, a cell holding 1000 makes the slot read 1000 there, with no scaling of any kind.
- **(combine mode)**: how the map folds into the noise beside it, **Add**, **Multiply**, **Min** or **Max**. Ignored when the map is the only thing on the slot, then it drives the slot alone whatever the mode says.

**Bake this noise into a Height Map...** is on *every* noise field, whether or not that field has a lane, and it is also in the text box's right-click menu. It is greyed out while the field is empty. With a ChunkWorld in the level, prefer the [Height Map Bake tool](Editor-Modes#height-map-bake), which reads *Base Block Size*, *Noise Scale* and the *Seed* off the generator instead of asking you for them.

## Filter Array Editor

Used for the material and mesh filter arrays on biome instructions and for the deco binding filter on biomes.

- *Invert* checkbox: applies a NOT to the whole filter, so "not grass and not dirt" is one toggle away from "grass and dirt".
- Each entry is an index dropdown plus a Remove button.
- *+ Add* appends a new entry (default index 0).

## Transform Editor

A compact three-row editor: Location, Rotation, and Scale, each with X, Y, and Z spinboxes. Used by the Template Detail Editor and anywhere else in the window that exposes a Transform field.

# DataTable Workflow

The window supports a smooth back-and-forth between **internal arrays** and **external DataTable assets** for both biomes and chunk layers.

- **Internal mode.** The arrays live inside the WorldGenDef Blueprint. This is the easiest place to start, no additional assets to juggle, and everything travels with the Blueprint.
- **External DT mode.** The arrays come from a DataTable asset. This is great for sharing biomes across multiple WorldGenDefs, or for teams where biomes and code are authored by different people.

Both modes are first-class: the window does not care which one you are on, and the same buttons are available in either mode. You can migrate between them at any time without losing data.

While you are editing in DT mode, the window holds **working copies** of the rows in memory. Nothing is written until you press Save, which syncs the working copies back to the source DataTable. This means you can experiment freely: closing the window without saving is a clean discard.

### DT validation

If you point the window at a DataTable whose row struct doesn't match the expected biome row type for the biomes slot (or chunk row type for the chunks slot), the import bails out with a notification telling you which struct it expected. This protects you from accidentally stomping an unrelated table.

### Which buttons do what

| Button                         | Effect                                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------------|
| `Export Internal to DataTable` | Author a new DataTable asset from the current internal array. Default name is `<WorldGenDefName>_BiomeDT`/`<WorldGenDefName>_ChunksDT`, default location is the WorldGenDef's package folder. |
| `Import DT to Internal`        | Copy the linked DataTable's rows into the internal array, then disconnect the DataTable. The current internal list is replaced. |
| `Disconnect DataTable`         | Stop using the external DataTable without copying rows into the internal list.                |

# Validation and Warnings

The window takes a light-touch approach to validation: it surfaces problems where you can see them, but it rarely refuses an edit outright.

- **Biomes Overview** shows per-biome instruction and template counts next to each row, so you can spot an empty biome at a glance.
- **Hidden biomes** display a `(Hidden)` badge.
- **Resource category headers** show how many entries each category holds.
- **Asset pickers** show *(none)* for empty or invalid indices instead of silently showing index 0. This makes broken references visible rather than invisible.
- **Toasts** appear for 3 seconds after Save, Add, and Remove operations, green for success, red for failure.
- **DataTable validation** refuses imports from tables whose row struct does not match (the toast tells you which struct it expected).
- **Controls nothing reads are greyed out** rather than left live and silently ignored. That covers the instanced-mesh group, layer and material collision, the simplified-material lane, the smooth-only locks, the scroll offset under surface snap, auto-generate without a running world, and the constant axis of a 2D bake region. Each of these matches a place in the generator that provably does not read the value, so a greyed control means "this build will not look at this", not "not implemented yet".

When something goes wrong on Save, for example, a BlockTools Blueprint fails to compile, the toast reports it and the rest of the save still completes. Your in-memory working copy is not lost.

# Why Use the Config Window?

For most users, the Config Window is the recommended entry point to the plugin.

1. **Visual biome editor.** The stage tree (12 instruction stages + templates) is much easier to reason about than nested arrays in the standard Details Panel.
2. **Thumbnail-driven asset selection.** You see what you are picking, rather than memorizing indices.
3. **Guided tree navigation.** Prevents you from getting lost among thousands of properties.
4. **Drag and drop.** Significantly faster than copy-pasting asset paths.
5. **All-in-one.** World settings, resources, biomes, and LOD, one window, one Save button.
6. **Built-in validation.** Reference integrity, DataTable struct checking, and asset existence are enforced for you.
7. **Auto-save features.** Simplified Color sampling and BlockTools Blueprint authoring happen automatically on Save so your settings actually survive editor restarts.
8. **Reference remapping.** Deleting a resource updates every biome instruction that referenced it, so cleanup never silently breaks your world.

Advanced users still have full access to the underlying structs via the standard Details Panel and direct DataTable editing. The Config Window is **additive**: it does not hide or gate anything.

## Typical Workflow

A reasonable starting flow for a brand-new setup:

1. Create a WorldGenDef Blueprint (Content Browser: Right-click, Blueprint Class, pick the `UWorldGenDef` parent class).
2. Open the Config Window (menu or double-click).
3. Populate the Resources section with at least a few materials and meshes, drag them in from the Content Browser.
4. Add biomes in the Biomes Overview.
5. Select a biome, expand the stages, and add instructions where needed.
6. For each instruction, configure the material or mesh index, any filters, and a noise source.
7. Add LOD layers as needed (see [LOD and View Range](LOD-and-View-Range) for the per-layer fields and the stack pattern).
8. Save.

From here you can iterate, swap resources, tweak filters, reorder instructions, add templates, all without ever leaving the window.

## When the Config Window is Not Enough

The window covers the overwhelming majority of configuration cases, but a few tasks still live elsewhere:

- **Authoring the assets themselves**: materials, static meshes, template Blueprints, Blueprint Noise Editor classes. The window references these, it does not create them.
- **Version-controlling the WorldGenDef Blueprint**: handled as a normal asset in source control.
- **Runtime behavior** not backed by the WorldGenDef data (player controllers, save/load plumbing, UI).

For those, fall back to the standard editors as usual. The Config Window's Save step cooperates with them: any change you make to the underlying structs from elsewhere is visible the next time you open the window.

# Where to go next

- **Per-biome field reference, the 12-stage instruction system, and templates**: [Biome Configurations](Biome-Configurations).
- **Per-LOD field reference, sizing, feature switches**: [LOD and View Range](LOD-and-View-Range).
- **Per-template options for the four chunk types** (Bevels, Crumple, Soft Normals, Poly Density, Refine Passes): [Shape Generation](Shape-Generation).
- **Authoring noise visually**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor), the alternative to FastNoise2 strings used by the dual noise picker.
- **Moving a graph between text, string, and Blueprint**: [Noise Text Format](Noise-Text-Format), which is what every entry in the field menu does.
- **Seeing what a noise field builds**: [Noise Preview](Noise-Preview).
- **Baking a noise into a fixed field**: [Height Maps](Height-Maps), the asset behind the height map lane.
- **Multi-material setup**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) for the underlying expression nodes, plus the *Build Multi-Material* button on each Multi-Material group within this window.
- **Biome pipeline concepts**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation), primer on the 12-stage instruction system and the template stage.
