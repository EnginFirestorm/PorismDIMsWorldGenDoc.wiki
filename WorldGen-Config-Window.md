# WorldGen Config Window

The **WorldGen Config Window** is a custom editor window that gives you a single, guided UI for configuring a WorldGenDef Blueprint. Instead of navigating thousands of nested properties in the standard Details Panel, or hand-editing DataTables row by row, you get a three-column layout with tree navigation, thumbnail-driven asset pickers, drag-and-drop support and a visual biome editor.

For most users, and especially for anyone new to the plugin, this window is the **recommended way** to set up a world generator.

At a high level, the window is built around four ideas:

1. **One class at a time.** You pick a WorldGenDef from the toolbar, and everything in the window targets that class until you pick another.
2. **Tree-driven navigation.** A left-hand tree splits the configuration into five clearly-scoped areas (World, Style, Resources, Biomes, LOD Layers).
3. **Visual resource picking.** Every asset index is surfaced as a thumbnail, in the list, in the dropdowns, and in the detail editors, so you never have to memorize which number or name an entry has.
4. **One Save for everything.** Your edits change the definition in memory right away, and Save writes them to disk in one step together with a short housekeeping pipeline (Blueprint compile, BlockTools authoring, Simplified Color sampling, DataTable sync). Only DataTable rows are edited in a working copy that Save writes back.

# Opening the Window

There are several ways to open the Config Window. They all end up at the same place.

## Menu Entry
Go to `Window → Porism Tools → WorldGen Configuration` in the main editor menu. This opens an empty window, pick a WorldGenDef class from the toolbar dropdown to start editing.

The same `Porism Tools` submenu carries three more entries: **Noise Preview**, which opens the [Noise Preview](Noise-Preview) window, **Convert old noise content**, the one-time conversion for noise written before the [FastNoise2 v1.1.1 update](FastNoise2#the-v111-update), and **WorldGen Render Settings**, which opens the project-wide [render settings window](Performance-Tuning#worldgen-render-settings).

<p><img width="315" alt="The Window menu of the editor with its Porism Tools section marked: WorldGen Configuration, Convert old noise content, Noise Preview and WorldGen Render Settings" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/menu-porism-tools.png" /></p>

## Double-Click a WorldGenDef Blueprint
Double-clicking a WorldGenDef Blueprint in the Content Browser intercepts the standard Blueprint editor and opens the Config Window already targeted at that class. This is the fastest route once your WorldGenDef exists.

# Overall Layout

The window is a three-column splitter with a toolbar on top. Column widths are saved between sessions, so once you tune the layout it stays tuned.

<p><img width="896" alt="The WorldGen Config Window on the Materials list of the Black Forest definition, its four areas numbered: toolbar, navigation tree, middle panel with the list, right panel with the detail editor" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/window-overview.png" /></p>

The numbers in the picture mark the toolbar (1), the navigation tree (2), the middle panel (3) and the right panel (4).

You can drag the splitters to resize each column to your liking.

## Toolbar

### WorldGenDef Class Picker
A dropdown at the top of the window that lists every WorldGenDef Blueprint class in the project. Pick one to start editing. The Config Window always works against **one class at a time**: switching classes neither saves nor discards. The edits of the previous class stay in memory, unsaved, so save before you switch.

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

### Render Settings Button
Sits left of Save and opens the [WorldGen Render Settings](Performance-Tuning#worldgen-render-settings) window. Those settings belong to the project and not to the WorldGenDef you are editing, which is why they live in a window of their own.

# Left Panel: Navigation Tree

The left column is a small, always-expanded tree with five root nodes. Selecting any of them drives what you see in the middle and right panels.

1. **World**: Global WorldGenDef settings.
2. **Style**: The active graphic style and the Style Packs of this definition. Every listed pack is a child entry that opens the pack's editor.
3. **Resources**: Asset lists (materials, meshes, templates, and so on). Expands into nine sub-categories.
4. **Biomes**: Biome list plus the stage detail editor (12 instruction stages + 1 template stage, 13 total). The node reads **Biomes (Internal)** or **Biomes (DataTable: name of the table)** depending on where the list comes from, and every biome is a child entry.
5. **LOD Layers**: LOD layer list, one child entry per layer. The node reads **LOD Layers (Internal)** while the layers live inside the WorldGenDef.

The tree structure exists to prevent you from getting lost, each root narrows the focus so the rest of the window is only ever showing one conceptual area at a time. Clicking a root node resets the middle and right panels to that area's "overview" view.

# The Five Root Sections

## World Section

<p><img width="896" alt="The World page of the Black Forest definition with its groups General, Shaping, Ocean, Biome Offsets, Planet Mode, Deco Meshes and Performance" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/world-page.png" /></p>

Selecting **World** in the tree shows every global WorldGenDef property in the middle panel, grouped under bold section headers. The right panel stays empty here unless a sub-property has its own detail editor.

### General

The skeleton of the world: how chunks are sized, how the world extends per axis, how the cache is laid out, and which DataTables (if any) feed the biome and LOD lists.

<p><img width="436" alt="The General group of the World page: Chunk Block Size, Base Block Size, Axis Behavior, Cache File Size, Custom Feature Defaults and the two DataTable pickers" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/world-general.png" /></p>

- **Chunk Block Size** (X, Y, Z): how many blocks fit into a single chunk on each axis. Bigger chunks use more memory per chunk but result in fewer chunks overall, so fewer draw calls and fewer streaming decisions.
- **Base Block Size**: the size of one block in Unreal units (centimeters). Sets the visual scale of the world.
- **Axis Behavior** (X, Y, Z): an enum per axis controlling world extent. *Infinity* lets the world stretch as far as the integer and file-system limits allow, *ZeroOrientation* anchors the axis at the world origin so it does not follow the player, and *SingleChunk* renders only one chunk on that axis (useful for thin 2.5D worlds). See [Flat Worlds and Planets](Flat-Worlds-and-Planets#per-axis-behavior).
- **Cache File Size**: chunks per axis per on-disk cache file. Even values, minimum 4, maximum 64. Changing this invalidates existing cache and save data, so set it once at the start of a project.
- **Custom Feature Defaults**: a dynamic integer array. Each entry is the default value for one custom block property slot (HP, ownership, faction, age, anything you write per block at runtime). The array length defines how many custom slots each block carries, changing it after the fact invalidates custom save data. See [Custom Block Values](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Custom-Block-Values) for the runtime side.
- **Chunks DataTable** (asset picker): an external DataTable defining the LOD layers. Optional, if empty, layers come from the WorldGenDef's internal *World Chunks* array.
- **Biomes DataTable** (asset picker): an external DataTable listing biomes. Optional, if empty, biomes come from the WorldGenDef's internal *World Biomes* array. Setting one here loads the rows into the window's working copy and clears the current biome selection.

Both DataTable pickers go through the [DataTable Workflow](#datatable-workflow) described further down.

### Shaping

The terrain-shaping noise that runs across every biome before per-biome generation kicks in.

<p><img width="436" alt="The Shaping group of the World page with a noise string in the Gen Only Test field, the row marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/world-shaping.png" /></p>

- **World Gen** (noise picker): the main noise that shapes the global terrain. Either a FastNoise2 Base64 string or a [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) class. Defines the overall landscape on top of which biomes paint their materials and meshes.
- **Noise Scale** (X, Y, Z): per-axis multiplier on the noise input coordinates. Smaller values stretch features out and create larger landscapes, larger values pack features tighter.
- **Noise Coordinate Offset** (X, Y, Z, in Unreal units): a global offset added to every noise lookup. Shifts the entire generation result without moving the chunks themselves, which makes it useful for aligning a pre-authored noise graph to a specific in-world origin, "same world, different piece of it". Changing it is part of the cache identity, so the world regenerates cleanly. The value is in world units and gets converted to blocks internally, so with the default Base Block Size of 100 an entry of `(0, 0, 100)` moves the pattern up by one block, and anything smaller than one block size rounds away to no shift at all.
- **Gen Only Test** (noise picker): a debug field. While it is filled, generation uses *only* this noise and ignores every biome, which makes it the fastest way to look at one noise on its own before wiring it into a biome. It bypasses the *World Gen* pass above as well, so what you see is the graph alone and not what it will produce once it sits inside a biome. Neither biomes nor templates are compiled for such a run.
  **The run is sealed off from this world's cache**: it generates into a throwaway folder of its own under the project's `Saved/`, deleted again when generation stops, so the world's own cache is neither read nor written and there is nothing to clear afterwards. It is a look and not an edit: while it runs the generator ignores your save data, so you see the raw noise rather than your terraformed terrain, and terraforming, fragmenting and [Static Mesh Export](Editor-Modes#static-mesh-export) are refused with a message instead of being applied to a preview. Clear the slot again when you are done.
  For a preview that does not touch this field at all, use the [Noise Preview](Noise-Preview) window instead.

### Ocean

The Ocean group starts with one selection and reveals its dependent fields once an ocean mode is picked.

<p><img width="436" alt="The Ocean group with Generate Ocean set to Flat: Starting Ocean Height, Respect Air Bubbles Ocean and Ocean Default Material appear below it" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/world-ocean-flat.png" /></p>

<p><img width="436" alt="The Ocean group with Generate Ocean set to None: the group holds that one row only" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/world-ocean-none.png" /></p>

- **Generate Ocean**: one choice out of three. *None* gives the world no ocean of its own. *Flat* fills every air block below the *Starting Ocean Height* with the ocean material. *Around Center* fills every air block within that radius of the world origin with the ocean material, a sphere of water for planetoid worlds. Pair it with [Planet Mode](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Flat-Worlds-and-Planets) there.

When an ocean mode is picked, the panel reveals:

- **Starting Ocean Height** (in blocks): the height threshold (flat mode) or sphere radius (around-center mode). Pick a multiple of every layer's [Block Size Multi](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section) (with layers at 1, 2 and 4 that is a multiple of 4), otherwise the shoreline steps.
- **Respect Air Bubbles Ocean**: planned and not built yet. The row is greyed out and has no effect, the ocean fills enclosed air cavities whatever it says.
- **Max Ocean Cavity Expansion** (X, Y, Z, only visible when a definition carries *Respect Air Bubbles Ocean*): planned as well, greyed out and without effect.
- **Ocean Default Material** (Asset Index Widget): the material used for the ocean. Picks an entry from the *Materials* list with thumbnail preview and drag-and-drop. See [Asset Index Widget](#asset-index-widget) for the widget itself.

### Biome Offsets

Three independent noise pickers that shift where biome boundaries are evaluated, one per axis, so the borders between biomes wobble instead of running straight. The same FastNoise2 string or Blueprint Noise Editor class workflow as everywhere else in the window.

<p><img width="436" alt="The Biome Offsets group: one noise field each for Biome Offset X, Y and Z" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/world-biome-offsets.png" /></p>

- **Biome Offset X** (noise picker): per-X-axis shift of biome domains. Used to break up clean biome edges and create natural-looking transitions.
- **Biome Offset Y** (noise picker): same for the Y axis.
- **Biome Offset Z** (noise picker): same for the Z axis.

Unlike every other noise field, what these three return is a distance: an output of `1.0` moves the biome sample by 100 m divided by the *Noise Scale*. Give each axis a seed of its own, because three axes on one identical field slide the whole biome map sideways instead of warping it.

Leave a slot empty if the corresponding axis does not need biome variation. Each filled axis is a full extra noise pass, and the lookup is skipped for empty fields. A biome's Dual Switch and an instruction's Noise Filter can be read at the same moved position, see [Cross-biome smoothing](Biome-Configurations#cross-biome-smoothing-world-biome-offset).

### Planet Mode

A single toggle that flips the notion of "up" for deco meshes from world Z to a radial direction from the world origin. See [Flat Worlds and Planets](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Flat-Worlds-and-Planets) for what this changes and what it does not change.

<p><img width="436" alt="The last three groups of the World page on a planet definition: Planet Mode checked, Deco Placement set to Surface, Simplified Base Material greyed out" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/world-planet-deco-performance.png" /></p>

- **Planet Mode** (checkbox): off for the standard flat layout, on for planetoid worlds. The window marks it as an experimental feature.

### Deco Meshes

- **Deco Placement**: only matters on [ChunkSmooth](Shape-Generation#chunksmooth) layers and decides where a deco mesh's random choice comes from, meaning which mesh, where on the face, its rotation and its scale. *Surface* (default) draws it from the face's smoothed triangles, so terraforming nearby draws the decos there anew. *Block* draws it from the block and the face's direction, so a deco keeps its mesh, spot, rotation and scale while its face exists and moves with the surface. Cubic, Basic and Hexagonal chunks always draw from the block.

### Performance

- **Simplified Base Material** (asset picker): the master material used for simplified LOD rendering on layers with *Use Simple Material* enabled. The material must expose a Vector parameter named *BaseColor*. The generator drives that parameter from each material's *Simplified Color* per block. When a material is picked here, a 128x128 thumbnail preview appears below the field so you can see what you have selected. The field is greyed out until at least one LOD layer has *Use Simple Material* on, because nothing reads it before that.

## Resources Section

Expand the **Resources** root in the tree to reveal nine sub-categories. Each one manages a single array on the WorldGenDef. Selecting a category shows the entry list in the middle panel, selecting an entry within that list opens the detail editor in the right panel.

### How resource lists behave

- **Display name format** in the list shows the index, the asset's name, and category-specific extras. Materials with multiple Multi-Material groups defined display as `[G<group>:<localIndex>] <name>`, otherwise as `[<index>] <name>`.
- **Drag from the Content Browser onto the list** adds a new entry (or updates an existing entry if you drop on top of one). The window resolves the asset type and creates a sensible default entry around it.
- **Index 0 is reserved for materials**. The internal *WorldGridMaterial* uses index 0. The user-visible material list starts at index 1.
- **Reference remapping** runs automatically when you remove or move an entry. Every biome instruction, selector, template, and deco binding that referenced the old index is rewritten so nothing silently breaks.
- **Copy List and Paste List** move a whole resource list through the clipboard as plain text: one line per entry, fields separated by `|`, the asset path first. That makes a list portable between two WorldGenDefs (copy in one window, paste in the other), diffable, and editable in any text editor or spreadsheet. Paste skips entries whose asset already sits in the list, and missing trailing fields simply keep their defaults, so shortened or hand-written lines paste fine.

### The nine sub-categories

1. **Materials**

<p><img width="896" alt="Resources, Materials: the list of the Black Forest definition in the middle, the detail editor of the selected material on the right" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-materials.png" /></p>

   The list of materials the world can use. Each entry references a Material Interface, a read-only *Material Index* (its position in the list, which the generator fills in), a *Support Transparency* flag, a *Collision Profile Name* (default *None*, which lets the LOD layer's collision settings apply to its blocks), and a *Collision Enabled* mode (default *Query And Physics*, read only while a profile is set), plus the *Simplified Color* for low-LOD rendering and the *Fragment Stability* knobs. Adding a fresh entry creates such a default material with no asset assigned. See [Collisions, Per-material overrides](Collisions#per-material-overrides). The detail editor on the right exposes every property of the selected entry.

2. **Multi-Material Groups**

<p><img width="896" alt="Resources, Multi-Material Groups: the group list and the detail editor of group 0 with its Build Multi-Material button" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-multi-material-groups.png" /></p>

   Each group holds up to 256 material slots and produces one master material on demand. Group 0 owns material indices 0 to 255, Group 1 owns 256 to 511, and so on. The list display shows `[<index>] <name> (<blend mode>, <active count>/256)` so you can see the group's blend mode and how many slots are filled at a glance. Adding a new group immediately extends the *Materials* list to `groups * 256` entries, empty at first, so the slots are addressable. Populating the group means putting materials into those slots. A **Build Multi-Material** button on each group's header runs the master-material generation pipeline that wires the slots through the [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) expression nodes. Each group also carries *Height Blend* with *Height Blend Strength* and *Height Blend Depth*, a *World Position Offset* switch and a *Texture Layout* choice (*Separate*, *Packed* or *Texture Arrays*). All of them take effect with the next build, see [Multi-Material and Seamless Material Blending](Multi-Material-and-Seamless-Material-Blending).

3. **Meshes**

<p><img width="896" alt="Resources, Meshes: the mesh list and the detail editor of one mesh with the groups Mesh Entry, Transform, Direction, Mesh Manager and Collision" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-meshes.png" /></p>

   The list of mesh entries. Each entry covers one mesh that the generator can place on a block, with its own background material (the *Material* field: the material of the block that carries the mesh, which stays behind when the mesh is terraformed away), transform offset, randomization knobs, an *Instancing* choice (*Plugin Instancing*, *Direct (in the chunk mesh)* or *Engine Instancing*), a *Water Surface Height* for plants that float on water, and *Fragment Stability* settings. See [Instanced Static Mesh Support](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Instanced-Static-Mesh-Support) for what these entries cover.

4. **Material Selectors**

<p><img width="896" alt="Resources, Material Selectors: the selector list and the detail editor of one selector" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-material-selectors.png" /></p>

   Weighted-random material picks. Each selector holds a list of material entries with weights, the runtime picks one based on the weights. Selectors sit at indices that start at the *RandomMaterial* constant offset (0x00100000), so biome instructions can reference either a concrete material or a selector with the same field. The Asset Index Widget excludes the selector itself from its own dropdown to prevent self-reference loops.

5. **Mesh Selectors**

<p><img width="896" alt="Resources, Mesh Selectors: the selector list and the detail editor of one selector" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-mesh-selectors.png" /></p>

   Same idea as Material Selectors, for meshes. Useful when a biome should drop one of several decorative meshes per spawn point.

6. **Templates**

<p><img width="896" alt="Resources, Templates: the template list of the Micro Builder definition and the detail editor of one template with the groups Template, Placement, Random Transform, Ground Validation, Surface Detection and Ground Filter" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-templates.png" /></p>

   The World Templates list. Each entry references a [Structure Template](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Structure-Templates) asset plus its placement settings (anchor offset, ground check mode, grid spacing, foundation depth, random rotation steps, mirror axes, and so on). Biomes reference templates by their entry's *Template Id* string.

7. **Template Selectors**

<p><img width="896" alt="Resources, Template Selectors: the selector list and the detail editor of one selector" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-template-selectors.png" /></p>

   Weighted-random picks across the *Templates* list. Used by biomes when one of several structural variants should spawn.

8. **Deco Meshes**

<p><img width="896" alt="Resources, Deco Meshes: the deco mesh list and the detail editor of one deco mesh" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-deco-meshes.png" /></p>

   Lightweight decoration meshes (grass, flowers, pebbles) placed directly on polygon surfaces. Each entry holds a Static Mesh, a transform, randomization knobs, and a *Normal Mode* with tolerance that filters which surface orientations the decoration is allowed to land on. Further fields cover how a deco sits on its face (*Random Position Offset*, *Spread Over Face*, *Align To Polygon Normal* with *Align Strength*) and how it behaves under water (*Water Surface Height*, *Min Water Stretch* and *Max Water Stretch* with their hold switches, *Water Stretch Edge Noise*). The details are on [Instanced Static Mesh Support](Instanced-Static-Mesh-Support#deco-meshes-decoration-bound-to-surfaces). Deco meshes have no collision and are not stored in the cache, they regenerate on every chunk refresh.

9. **Deco Bindings**

<p><img width="896" alt="Resources, Deco Bindings: the binding list and the detail editor of one binding" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/resources-deco-bindings.png" /></p>

   Bindings between materials and the deco meshes that should appear on them. Each binding lists material indices and a weighted list of deco mesh entries, for example, "on every grass material, place 70% grass blades, 25% flowers, 5% mushrooms". A binding also sets how many decos a block face gets, can be limited to one side of the biome's Dual Switch with *Branch*, and can test the block the decorated face looks into with *Material Above the Surface*. That last filter is how one ground material carries land plants on the shore and water plants on the lake bed.

### Middle and right panels

The **middle panel** lists every entry in the selected category. Each row shows a thumbnail and an identifying name so you can scan the list visually rather than by index.

The **right panel** opens a detail editor for the currently selected entry. Fields differ per type (a material asset picker for materials, a mesh picker with drop support for meshes, transform and normal settings for deco meshes, and so on).

### Features exclusive to the Config Window

- **Thumbnail previews** for every asset, a large 64x64 preview next to the entry, plus 24x24 thumbnails inside every dropdown. This matters because every biome instruction references resources by **index**, and a thumbnail tells you instantly whether "index 7" is grass, stone, or a deco shrub.
- **Drag and drop** from the Content Browser. Dropping an asset on the list adds it as a new entry. Dropping on an existing entry snaps the asset to that row instead, useful when you want to swap a resource without disturbing indices.
- **Reference remapping on removal**. Remove a material from the list and every biome instruction that referenced it is updated automatically: references pointing at the removed index are set to *None*, and references pointing at any higher index are decremented so they still point at the right asset. Without this, deleting a material from the middle of the list would silently shift every downstream index and break any biome that used them.
- **Multi-material group operations**. Moving a material into another group with **Move to Group** and folding checked entries into one with **Merge Into Selected** both update asset indices for you, so you are never forced to re-save the whole world data after a reshuffle.
- **Unused resource detection**. Press **Select Unused** to check every resource that no biome instruction, selector, or template currently references, useful for cleanup before shipping.
- **Clone**. Duplicate any entry in one click. Handy for making a "dirt variant" of an existing material without starting from scratch.

## Biomes Section

Selecting **Biomes** in the tree shows the **Biomes Overview**, the list of every biome with the buttons that move the list between the definition and a DataTable. A biome opens in the **Biome Combined Panel**, and its instructions and templates get their own detail editors in the right panel. All of it is on [WorldGen Config Window: Biomes and LOD Layers](WorldGen-Config-Window-Biomes-and-LOD-Layers#biomes-section).

## LOD Section

Selecting **LOD Layers** in the tree shows the layer list, and a layer opens its property editor in the right panel, with the groups Block Shape, Sizing, Collision, Shadows, Features, Simple Material, Direction Culling and Instanced Mesh. The groups are on [WorldGen Config Window: Biomes and LOD Layers](WorldGen-Config-Window-Biomes-and-LOD-Layers#lod-section).

## Style Section

**Style** sits second in the tree, right below World. A style swaps the look of a world without touching its shape: the same terrain, biomes and saves, drawn with a different set of meshes and materials and, if the style wants it, a different block shape. Each style is a **Style Pack** asset, and the Style page decides which one the generator runs with.

<p><img width="896" alt="One hillside of the Black Forest example map drawn in nine styles, from Realistic over low-poly and retro looks to voxel and hexagon blocks. The terrain is the same in every view, and a label under each says whether the style's content comes with the plugin: Classic3D is included, the other eight are not" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/style-packs.jpg" /></p>

<p><img width="448" alt="The Style page of a definition without a style: Active Style not set, the status line of the style pack, the Add Style Pack picker and New Style From Current with its Create button" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/style-page.png" /></p>

- **Active Style**: the style the generator starts with, picked from the styles of every pack in *Style Packs* (in their order) followed by every other Style Pack in the project. *(not set)* keeps the definition's own meshes, materials and block shape. A running generator takes a new style when it starts again. Switching keeps the world's caches, only the cached polygons are rebuilt.
- **Style Pack**: a read-only line that names the pack the Active Style found and what it holds (meshes, materials, level shapes, multi-material groups). It also tells you when that pack is not listed in *Style Packs*, because a packaged game only carries a pack that something references.
- **Style Packs**: the definition's own packs, one row each. **Edit** opens the pack's page, **Remove** takes it off the list and leaves the asset alone, **Add Style Pack** puts an existing pack on the list.
- **New Style From Current**: type a name and press **Create**. The window turns the definition's current setup into a Style Pack (every mesh and material it uses, every actor class its [Chunk Volumes](Biome-Configurations#chunk-volumes) place, the block shape of each LOD layer and its Multi-Material groups), saves it as `PDWGStyle_<name>` in a `Styles` folder next to the definition, lists it and makes it the Active Style. Applied as it is, such a pack changes nothing, which makes it the starting point for a style of your own and the way back to today's look.

### Style Pack page

Every pack on the list is a child entry of **Style** in the tree. Selecting it opens the pack's editor:

- **Style Name**: the name the Active Style list and the **Set Style** Blueprint node use.
- **Level Shapes**: the block shape the style gives the LOD layers. A shape sets *Chunk Type*, *Block Tools*, *Use Multi Material* and *Collision Type*, and each of the four can stay on *(the level's own)*. With no shape the layers keep their own, with one shape every layer takes it, with more there is one per layer, coarsest first like the LOD Layers list.
- **Volume Classes**: one row per actor class the definition's Chunk Volume rules place. Pick the class this style places there instead, a fog in the style's own colour for example. An empty field keeps the definition's class.
- **Replacements**: the table that does the actual swapping. Each row shows one of the definition's own assets on the left (thumbnail, name, and how many positions of the definition hold it) and what the style puts there on the right. Pick an asset, drop one from the Content Browser, or clear the field to keep the definition's own. The table has a *Meshes* and a *Materials* part and a filter box on top.
- **Fill From Folder**: fills the table in one go. Give it a content folder and a name ending such as `MidPoly`, and every mesh and material of the definition gets the asset in that folder that carries the same name with that ending. The result lists what was matched by a shortened name, so check that each of those is really the same asset.
- **Ground Multi-Material** with its **Build** button: builds the Multi-Material of every group from the definition's block materials with the pack's materials in place, and stores it in the pack.
- **Save Style Pack**: saves the pack asset.

A pack is keyed by the **names** of the definition's assets and never by references, so a pack that ships in a separate product only names that product's own assets. Whatever a pack leaves empty keeps the definition's own.

Opening a Style Pack asset from the Content Browser brings up the same editor in a window of its own, **WorldGen Style Pack**, with a **Definition** picker on top that chooses whose assets the table shows on the left.

At runtime the generator actor offers the matching Blueprint nodes: **Get Available Styles** lists the styles, **Set Style** picks one for the next start in place of the definition's Active Style, and **Get Active Style** tells you which one is running. **Set Style** is refused while the generator runs.

# Reusable Widgets

Several widgets appear throughout the window. They behave identically wherever they show up, so once you learn them in one place you know them everywhere.

## Asset Index Widget

Used everywhere you pick a material, mesh, template, or deco mesh by index.

- 64x64 live thumbnail of the currently selected asset.
- Dropdown list with 24x24 previews for each option so you can scan visually.
- Drag and drop from the Content Browser: if the asset is not yet in the list, it is added automatically and then selected, if it already exists, the widget snaps to that index.
- Browse to Asset (sync the Content Browser) and Open in editor buttons.
- When used inside a selector, the widget excludes the selector itself from the dropdown, preventing infinite recursion.

<p><img width="604" alt="The Asset Index Widget on the Ocean Default Material row with its dropdown open: 1 the thumbnail of the selected asset, 2 the dropdown with a small thumbnail per entry, 3 browse to the asset, 4 open the asset" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/asset-index-widget.png" /></p>

In the picture: the thumbnail of the selected asset (1), the dropdown (2), browse to the asset (3) and open the asset (4).

The widget's job is to turn "integer index into an array I can't see" into a visual, drag-and-drop operation. It is probably the single biggest usability win the Config Window provides.

## Noise Picker (Dual Mode)

Used for every noise field in the window, biome Domain, Dual Switch, instruction noise, Spawn Noise, biome offsets, and so on. See [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) for the underlying noise concepts.

- Two side-by-side inputs: a FastNoise2 string and a [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) class picker. Both fields are visible at all times.
- The two are **mutually exclusive**. Whichever you fill greys the other out with a tooltip explaining that you clear the active one first to switch over.
- Browse to BP and Open BP in editor buttons next to the class picker.
- The string field supports normal copy/paste, so transplanting a noise between fields is a select-and-paste operation.

<p><img width="446" alt="A noise field in the Shaping group, its parts numbered: 1 the FastNoise2 string, 2 the noise Blueprint picker, 3 the field menu, 4 browse to the Blueprint, 5 open the Blueprint" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/noise-picker.png" /></p>

In the picture: the FastNoise2 string (1), the noise Blueprint picker (2), the field menu (3), browse to the Blueprint (4) and open the Blueprint (5).

### The field menu

Every noise field carries a **▾** button at the end of its row, and the text box answers a right-click with the same menu. The button is the only way in for the Blueprint half, which handles its own mouse input.

<p><img width="644" alt="The field menu of the World Gen noise field, opened from the button at the end of its row: the groups Copy This Noise, From The Clipboard and This Field, and Add height map at the bottom" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/WorldGen-Config-Window/noise-field-menu.png" /></p>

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

- **Activate Blacklist** checkbox: turns the list from "only these" into "all but these", so "not grass and not dirt" is one toggle away from "grass and dirt".
- Each entry is an index dropdown plus a Remove button.
- *+ Add* appends a new entry (default index 0).

## Transform Editor

A compact three-row editor: Location, Rotation, and Scale, each with X, Y, and Z spinboxes. Used wherever the window exposes a Transform field, the **Offset** of a mesh entry or a deco mesh entry for example.

# DataTable Workflow

The window supports a smooth back-and-forth between **internal arrays** and **external DataTable assets** for both biomes and chunk layers.

- **Internal mode.** The arrays live inside the WorldGenDef Blueprint. This is the easiest place to start, no additional assets to juggle, and everything travels with the Blueprint.
- **External DT mode.** The arrays come from a DataTable asset. This is great for sharing biomes across multiple WorldGenDefs, or for teams where biomes and code are authored by different people.

Both modes are first-class: the window does not care which one you are on, and the same buttons are available in either mode. You can migrate between them at any time. **Import DT to Internal** replaces the internal list with the table's rows, and no migration ever changes the DataTable asset itself.

While you are editing in DT mode, the window holds **working copies** of the rows in memory. Nothing is written until you press Save, which syncs the working copies back to the source DataTable. This means you can experiment freely: closing the window without saving is a clean discard.

### DT validation

If you point the window at a DataTable whose row struct doesn't match the expected biome row type for the biomes slot (or chunk row type for the chunks slot), the import bails out with a notification telling you which struct it expected. This protects you from accidentally stomping an unrelated table.

### Which buttons do what

| Button                         | Effect                                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------------|
| `Export Internal to DataTable` | Biome list only. Author a new DataTable asset from the current internal array. Default name is `<WorldGenDefName>_BiomeDT`, default location is the WorldGenDef's package folder. |
| `Import DT to Internal`        | Copy the linked DataTable's rows into the internal array, then disconnect the DataTable. The current internal list is replaced. On the LOD layer list the button reads `Import from DT`. |
| `Disconnect DataTable`         | Stop using the external DataTable without copying rows into the internal list. On the LOD layer list the button reads `Disconnect DT`. |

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
5. **All-in-one.** World settings, styles, resources, biomes, and LOD, one window, one Save button.
6. **Built-in validation.** Reference integrity, DataTable struct checking, and asset existence are enforced for you.
7. **Auto-save features.** Simplified Color sampling and BlockTools Blueprint authoring happen automatically on Save so your settings actually survive editor restarts.
8. **Reference remapping.** Deleting a resource updates every biome instruction that referenced it, so cleanup never silently breaks your world.

Advanced users still have full access to the underlying structs via the standard Details Panel and direct DataTable editing. The Config Window is **additive**: it does not hide or gate anything.

## Typical Workflow

A reasonable starting flow for a brand-new setup:

1. Create a WorldGenDef Blueprint (Content Browser: Right-click, Blueprint Class, pick the **World Gen Def** parent class) and put it into the **World Gen Def Type** field of your generator actor. That field is how a world gets its definition.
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

- **The Biomes and LOD Layers areas group by group**: [WorldGen Config Window: Biomes and LOD Layers](WorldGen-Config-Window-Biomes-and-LOD-Layers).
- **The render settings of the project**: [Performance Tuning, WorldGen Render Settings](Performance-Tuning#worldgen-render-settings).
- **Per-biome field reference, the 12-stage instruction system, and templates**: [Biome Configurations](Biome-Configurations).
- **Chunk Volumes per biome**: [Biome Configurations, Chunk Volumes](Biome-Configurations#chunk-volumes).
- **Per-LOD field reference, sizing, feature switches**: [LOD and View Range](LOD-and-View-Range).
- **Per-template options for the four chunk types** (Bevels, Crumple, Soft Normals, Poly Density, Refine Passes): [Shape Generation](Shape-Generation).
- **Authoring noise visually**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor), the alternative to FastNoise2 strings used by the dual noise picker.
- **Moving a graph between text, string, and Blueprint**: [Noise Text Format](Noise-Text-Format), which is what every entry in the field menu does.
- **Seeing what a noise field builds**: [Noise Preview](Noise-Preview).
- **Baking a noise into a fixed field**: [Height Maps](Height-Maps), the asset behind the height map lane.
- **Multi-material setup**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) for the underlying expression nodes, plus the *Build Multi-Material* button on each Multi-Material group within this window.
- **Biome pipeline concepts**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation), primer on the 12-stage instruction system and the template stage.
