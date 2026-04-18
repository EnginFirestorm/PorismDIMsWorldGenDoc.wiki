The **WorldGen Config Window** is a custom Slate editor window that gives you a single, guided UI for configuring a [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) Blueprint. Instead of navigating thousands of nested properties in the standard Details Panel, or hand-editing DataTables row by row, you get a three-column layout with tree navigation, thumbnail-driven asset pickers, drag-and-drop support and a visual biome editor.

For most users — and especially for anyone new to the plugin — this window is the **recommended way** to set up a world generator. Advanced users retain full access to the underlying structs and DataTables; the Config Window is an addition, not a replacement.

At a high level, the window is built around four ideas:

1. **One class at a time.** You pick a WorldGenDef from the toolbar, and everything in the window targets that class until you pick another.
2. **Tree-driven navigation.** A left-hand tree splits the configuration into four clearly-scoped areas (World, Resources, Biomes, LOD), so you are never scrolling through an enormous flat property sheet.
3. **Visual resource picking.** Every asset index is surfaced as a thumbnail — in the list, in the dropdowns, and in the detail editors — so you never have to memorize which number is which material.
4. **Transactional Save.** Edits stay in a working copy until you press Save, which runs a short housekeeping pipeline (Blueprint compile, BlockTools authoring, SimplifiedColor sampling, DataTable sync) in one atomic step.

# Opening the Window

There are several ways to open the Config Window. They all end up at the same place.

## Menu Entry
Go to `Window → Porism Tools → WorldGen Configuration` in the main editor menu. This opens an empty window; pick a WorldGenDef class from the toolbar dropdown to start editing.

## Double-Click a WorldGenDef Blueprint
Double-clicking a WorldGenDef Blueprint in the Content Browser intercepts the standard Blueprint editor and opens the Config Window already targeted at that class. This is the fastest route once your WorldGenDef exists.

## Dockable Tab
The window is registered as a NomadTab named `WorldGenConfigWindow`. That means it can be docked into your editor layout, floated, or pulled out into its own OS window like any other editor tab.

## Programmatic
From C++ you can call `SWorldGenConfigWindow::OpenWindow()` or `SWorldGenConfigWindow::OpenWindowWithClass()` to open the window (optionally pre-bound to a specific class). This is useful for editor tooling or custom menu extensions.

# Overall Layout

The window is a three-column splitter with a toolbar on top. Column widths are saved between sessions, so once you tune the layout it stays tuned.

```
┌────────────────────────────────────────────────────────────────────┐
│  Toolbar: [WorldGenDef Class Picker] ..................... [Save] │
├────────────┬──────────────────────────┬────────────────────────────┤
│            │                          │                            │
│  Left:     │        Middle:           │         Right:             │
│            │                          │                            │
│ Navigation │  List / detail view of   │  Array or property editor  │
│   Tree     │  the selected category   │  for the sub-selection     │
│   (30%)    │          (35%)           │           (35%)            │
│            │                          │                            │
└────────────┴──────────────────────────┴────────────────────────────┘
```

You can drag the splitters to resize each column to your liking.

## Toolbar

### WorldGenDef Class Picker
A dropdown at the top of the window that lists every `UWorldGenDef` Blueprint class in the project. Pick one to start editing. The Config Window always works against **one class at a time** — switching classes writes pending changes only if you Save first.

If no class is selected, the rest of the window stays inert: the tree panels render placeholders and the Save button is disabled. Pick (or create) a WorldGenDef Blueprint to populate the UI.

### Save Button
Writes all pending edits back to the selected WorldGenDef. The Save step performs several pieces of housekeeping so your scene survives an editor restart:

1. **Compiles the WorldGenDef Blueprint** so the class default object (CDO) changes are actually serialized.
2. **Creates BlockTools Blueprints** if the chunk type is still pointing at a native C++ class. A new Blueprint subclass is authored next to your WorldGenDef so your in-editor tweaks are preserved across engine versions and restarts.
3. **Auto-samples thumbnails** to populate `FMaterialDef::SimplifiedColor` whenever it is still at its default gray — no more hand-picking colors for low-LOD rendering.
4. **Syncs working-copy DataTables** back to their source assets (see [DataTable Workflow](#datatable-workflow)).
5. **Toast notification** — a 3-second banner confirms success (green) or reports failure (red).

The Save button is disabled until a WorldGenDef is loaded. Because every Save runs all five steps, it is cheap to save frequently — the window does not do anything destructive silently.

# Left Panel: Navigation Tree

The left column is a small, always-expanded tree with four root nodes. Selecting any of them drives what you see in the middle and right panels.

1. **World** — Global WorldGenDef settings.
2. **Resources** — Asset lists (materials, meshes, templates and so on). Expands into nine sub-categories.
3. **Biomes** — Biome list plus the 13-stage detail editor.
4. **LOD** — LOD layer list (`FChunkDataParams`).

The tree structure exists to prevent you from getting lost; each root narrows the focus so the rest of the window is only ever showing one conceptual area at a time. Clicking a root node resets the middle and right panels to that area's "overview" view.

# The Four Root Sections

## 1. World Section

Selecting **World** in the tree shows all `UWorldGenDef` root properties in the middle panel, grouped logically:

- **World Properties** — World Name, Description, Seed, World Type (enum), World Scale.
- **Biome Configuration** — Biomes DataTable reference, Biome Offset X/Y/Z noise pickers, and three buttons: *Export Internal to DataTable*, *Import DT to Internal*, *Disconnect DataTable*.
- **Block Type Configuration** — WorldBlockType (Basic / Cubic / Hexagonal / Smooth) and BlockTools (`UChunkBlock` subclass). See [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools) for background.
- **Mesh & Material Lists** — Quick access to WorldMaterialDefs, WorldMeshes, WorldTemplates, selectors, DecoMeshes and DecoBindings. Clicking any of these jumps you into the relevant Resources sub-category.
- **Chunk Configuration** — WorldChunksDT reference, the internal WorldChunks fallback array, and Import / Disconnect buttons.

The right panel in the World section is usually empty, or displays the details of whichever sub-property you just clicked.

### What makes the World section special
- **SimplifiedColor auto-detection** on Save so you don't have to hand-pick colors for distant-LOD material rendering. The window samples the material's thumbnail on Save whenever the field is still at its default gray, leaving any custom colors you set untouched.
- **DataTable import / export workflow** that lets you move arrays freely between internal (Blueprint-embedded) storage and external DataTable assets — see [DataTable Workflow](#datatable-workflow). The same buttons appear on both the Biomes and Chunks rows, so the mental model is identical for both.
- **Dual noise picker** for biome offsets: you can provide either a FastNoise2 Base64 string or a [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) Blueprint class, but not both. This is a strict either/or — the picker prevents both slots being populated so there is no ambiguity at runtime.

## 2. Resources Section

Expand the **Resources** root in the tree to reveal nine sub-categories. Each one manages a single array on the WorldGenDef.

1. **Materials** — `WorldMaterialDefs`.
2. **Multi-Material Groups** — groups of up to 256 materials used by the [Material Converter](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools#material-converter-window).
3. **Meshes** — `WorldMeshes`.
4. **Material Selectors** — weighted-random material picks; their indices start at the `RandomMaterial` constant.
5. **Mesh Selectors** — weighted-random mesh picks.
6. **Templates** — `WorldTemplates`, entries of type `FStructureTemplateDef`.
7. **Template Selectors**.
8. **Deco Meshes** — `WorldDecoMeshes`, lightweight decorations placed on surfaces.
9. **Deco Bindings** — mesh-to-surface associations driving deco placement.

### Middle and right panels

The **middle panel** lists every entry in the selected category. Each row shows a thumbnail and an identifying name so you can scan the list visually rather than by index.

The **right panel** opens a detail editor for the currently selected entry. Fields differ per type (a material asset picker for materials, a mesh picker with drop support for meshes, collision settings for deco meshes, and so on).

### Features exclusive to the Config Window

- **Thumbnail previews** for every asset — a large 64×64 preview next to the entry, plus 24×24 thumbnails inside every dropdown. This matters because every biome instruction references resources by **index**, and a thumbnail tells you instantly whether "index 7" is grass, stone, or a deco shrub.
- **Drag & drop** from the Content Browser. Dropping an asset on the list adds it as a new entry. Dropping on an existing entry snaps the asset to that row instead — useful when you want to swap a resource without disturbing indices.
- **Reference remapping on removal**. Remove a material from the list and every biome instruction that referenced it is updated automatically: references pointing at the removed index are set to `-1`, and references pointing at any higher index are decremented so they still point at the right asset. Without this, deleting a material from the middle of the list would silently shift every downstream index and break any biome that used them.
- **Multi-material group operations**. Remove from group, migrate to group, and merge operations all update asset indices for you, so you are never forced to re-save the whole world data after a reshuffle.
- **Unused resource detection**. Flip the *Select Unused* checkbox to highlight resources that no biome instruction, selector or template currently references — useful for cleanup before shipping.
- **Clone**. Duplicate any entry in one click. Handy for making a "dirt variant" of an existing material without starting from scratch.

## 3. Biomes Section

Selecting **Biomes** in the tree shows the **Biomes Overview** in the middle panel.

### Biomes Overview
- **Source indicator** at the top: *Internal* or *External DataTable*, plus a validation status for the DataTable (struct match, row count, etc.).
- **Full biome list**. Each row shows:
  - Biome name, or `Biome N` if it has no name.
  - Instruction count (summed across the 12 instruction stages).
  - Template count (stage 12).
  - A `(Hidden)` badge when `BiomeHidden == true`.
- **Buttons** along the top:
  - `Export Internal to DataTable` — Create a new DataTable asset from the internal list, then disconnect the internal array.
  - `Import DT to Internal` — Copy the DataTable rows into the internal array, then disconnect the DataTable.
  - `Disconnect DataTable` — Stop using the external DataTable without changing the internal list.
  - `+ Add Biome` — Append a new empty `FBiomeDualData` entry.

See [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) for the underlying row structure.

### Biome Combined Panel
Selecting a specific biome row (e.g. `Biome 0`) switches the middle panel to the **Biome Combined Panel**. The top of the panel is a header editor with the biome's global settings:

- **Biome Name** — editable FString.
- **Domain** — noise picker that determines where this biome is active in the world.
- **Shaping**:
  - Overlap slider.
  - Dual Switch noise picker that decides Branch A vs Branch B.
  - Overwrite World Ocean checkbox, which reveals additional ocean fields when enabled.
- **Deco Binding filter** — Blacklist / Whitelist toggle plus a list of binding indices.
- **Remove Biome** button.

Below the header is a tree of 13 expandable stages. The first 12 are instruction stages, the 13th is templates.

| Stage | Purpose                          | Pass                |
|------:|----------------------------------|---------------------|
|   0   | Universal – Material 1           | Own chunk only      |
|   1   | Universal – Material 2           | Cross-chunk scans   |
|   2   | Universal – Mesh 1               | Own chunk only      |
|   3   | Universal – Mesh 2               | Cross-chunk scans   |
|   4   | Branch A – Material 1            | Own chunk only      |
|   5   | Branch A – Material 2            | Cross-chunk scans   |
|   6   | Branch A – Mesh 1                | Own chunk only      |
|   7   | Branch A – Mesh 2                | Cross-chunk scans   |
|   8   | Branch B – Material 1            | Own chunk only      |
|   9   | Branch B – Material 2            | Cross-chunk scans   |
|  10   | Branch B – Mesh 1                | Own chunk only      |
|  11   | Branch B – Mesh 2                | Cross-chunk scans   |
|  12   | Templates                        | Cross-chunk         |

Refer to [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) for a conceptual walk-through of what each stage represents and why the split between Universal, Branch A and Branch B exists.

Each expanded stage contains a tree of instructions (stages 0-11) or template entries (stage 12). Every row has:

- `↑` and `↓` buttons to reorder the entry within its stage.
- `Remove` to delete the entry.
- Clicking the row opens the **Instruction Detail Editor** (or **Template Detail Editor** for stage 12) in the right panel.

Because instructions within a stage run in order, `↑` / `↓` is not cosmetic — it changes evaluation order. The visible tree makes it obvious when two instructions contradict each other, which is much harder to spot in the standard array UI.

### Instruction Detail Editor

The right panel shows these fields for any selected instruction:

- **Name** — optional label, useful for keeping long stages readable.
- **Block / Mesh index** — set via an **Asset Index Widget** (64×64 preview + dropdown with thumbnails + drag-and-drop).
- **Block Material Filter** — array of material indices plus an *Invert* flag. Add or remove entries individually.
- **Scan Material Filter** — same pattern, but this one scans adjacent chunks.
- **Block Mesh Filter** and **Scan Mesh Filter** — mesh equivalents.
- **Noise** — dual-mode picker (FastNoise2 Base64 FString OR [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) class, mutually exclusive).

### Template Detail Editor

When a template is selected in stage 12, the right panel shows:

- **Template Asset picker** with thumbnails and drag & drop.
- **Transform** — Location, Rotation and Scale, each with three spinboxes.
- **Spawn Noise** — dual-mode picker controlling where the template may spawn.
- **Per-biome overrides** for foundation material, ground filter, surface indicator and 2D surface noise. These fields let a single template asset behave differently in different biomes without you having to duplicate the template itself.

Because templates are cross-chunk, editing them in the Config Window keeps you aware of the per-biome context: the overrides sit next to the transform and noise so you never lose track of which biome you are tweaking.

## 4. LOD Section

Selecting **LOD** in the tree shows the LOD layer list — an array of `FChunkDataParams` — in the middle panel. Each layer represents one step in the LOD stack, from the close-range high-detail chunks the player stands on to the far-range coarse chunks that fill the horizon.

Each layer controls:

- **Chunk geometry type** (Cubic, Hexagonal, and so on).
- **BlockTools class** — the `UChunkBlock` subclass that decides how blocks are drawn.
- **SectorCount** — view distance in chunks per axis for this layer.
- **BlockSizeMulti** and **ChunkSizeMulti** — size scaling multipliers relative to the base layer.
- **Collision, shadow and ISM toggles** — turn expensive features off for distant layers.
- **Transparency, multi-material and debug material** options.
- **Direction culling** — which faces this layer may cull.

Buttons above the list:

- `+ Add (LOD)` — Append a new layer.
- `Remove Layer` — Delete the selected layer.

The right panel is a detailed per-layer property editor. For the full per-property documentation, see [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).

Because LOD layers are ordered, `SectorCount`, `BlockSizeMulti` and `ChunkSizeMulti` should generally rise as you move down the list. The Config Window does not enforce this for you — the LOD panel's job is to make the values easy to see and edit, not to guess your intent — but keeping the ordering sensible avoids weird gaps between close-range and far-range chunks at runtime.

# Reusable Widgets

Several widgets appear throughout the window. They behave identically wherever they show up, so once you learn them in one place you know them everywhere.

## Asset Index Widget
Used everywhere you pick a material, mesh, template or deco mesh by index.

- 64×64 live thumbnail of the currently selected asset.
- Dropdown list with 24×24 previews for each option so you can scan visually.
- Drag & drop from the Content Browser: if the asset is not yet in the list, it is added automatically and then selected; if it already exists, the widget snaps to that index.
- Buttons: *Browse to Asset* (sync the Content Browser) and *Open in editor*.
- When used inside a selector, the widget excludes the selector itself from the dropdown, preventing infinite recursion.

The widget's job is to turn "integer index into an array I can't see" into a visual, drag-and-drop operation. It is probably the single biggest usability win the Config Window provides.

## Noise Picker (Dual Mode)
Used for every noise field in the window — biome Domain, DualSwitch, BubbleGen, SpawnNoise, BiomeOffsets and so on. See [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) for the underlying noise concepts.

- Two mutually exclusive inputs: an FString (legacy FastNoise2 Base64) **or** a [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) class.
- Tooltips explain the conflict when both are set, and the widget flags which of the two is currently active.
- *Browse to BP* and *Open BP in editor* buttons for the Blueprint path.
- Copy / paste support for the FString form, so you can transplant a noise between fields quickly.

The dual-mode design lets you mix the two workflows within a single WorldGenDef: pasted Base64 strings for quick experiments, Blueprints for anything you want to iterate on visually.

## Filter Array Editor
Used for material and mesh filter arrays on instructions and for the deco binding filter on biomes.

- `Invert` checkbox — applies a NOT to the whole filter, so "not grass and not dirt" is one toggle away from "grass and dirt".
- Each entry is an index dropdown plus a `Remove` button.
- `+ Add` appends a new entry (default index `0`).

## Transform Editor
A compact three-row editor: Location, Rotation and Scale, each with X, Y and Z spinboxes. Used by the Template Detail Editor and anywhere else in the window that exposes an `FTransform`.

# DataTable Workflow

The window supports a smooth back-and-forth between **internal arrays** and **external DataTable assets** for both biomes and chunks.

- **Internal mode.** The arrays live inside the WorldGenDef Blueprint. This is the easiest place to start — no additional assets to juggle, and everything travels with the Blueprint.
- **External DT mode.** The arrays come from a DataTable asset. This is great for sharing biomes across multiple WorldGenDefs, or for teams where biomes and code are authored by different people.

Both modes are first-class: the window does not care which one you are on, and the same buttons are available in either mode. You can migrate between them at any time without losing data.

While you are editing, the window holds **working copies** (`GDTBiomesWorkingCopy` and `GDTChunksWorkingCopy`) in memory. Nothing is written until you press Save, which syncs the working copies back to the source assets. This means you can experiment freely: closing the window without saving is a clean discard.

### DT Validation
If you point the window at a DataTable whose row struct doesn't match (for example, a table that isn't `FBiomeDualData` for the biomes slot), the source indicator displays `INVALID DataTable` and the window refuses to import. This protects you from accidentally stomping an unrelated table.

### Which buttons do what

| Button                         | Effect                                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------------|
| `Export Internal to DataTable` | Author a new DataTable asset from the current internal array, then disconnect internal usage. |
| `Import DT to Internal`        | Copy the linked DataTable's rows into the internal array, then disconnect the DataTable.       |
| `Disconnect DataTable`         | Stop using the external DataTable without touching either side's contents.                    |

# Validation & Warnings

The window takes a light-touch approach to validation: it surfaces problems where you can see them, but it rarely refuses an edit outright.

- **Biomes Overview** shows per-biome instruction and template counts next to each row, so you can spot an empty biome at a glance.
- **Hidden biomes** display a `(Hidden)` badge.
- **Resource category headers** show how many entries each category holds.
- **Asset pickers** show `(none)` for empty or invalid indices instead of silently showing index `0`. This makes broken references visible rather than invisible.
- **Toasts** appear for 3 seconds after save, add and remove operations — green for success, red for failure.
- **DataTable validation** refuses imports from tables whose row struct does not match (`INVALID DataTable` label) so an accidental drag cannot corrupt your biomes.

When something goes wrong on Save — for example, a BlockTools Blueprint fails to compile — the toast reports it and the rest of the save still completes. Your in-memory working copy is not lost.

# Why Use the Config Window?

Yes — for most users, **the Config Window is the recommended entry point** to the plugin.

1. **Visual biome editor.** The 13-stage tree is much easier to reason about than nested arrays in the standard Details Panel.
2. **Thumbnail-driven asset selection.** You see what you are picking, rather than memorizing indices.
3. **Guided tree navigation.** Prevents you from getting lost among thousands of properties.
4. **Drag & drop.** Significantly faster than copy-pasting asset paths.
5. **All-in-one.** World settings, resources, biomes and LOD — one window, one Save button.
6. **Built-in validation.** Reference integrity, DataTable struct checking and asset existence are enforced for you.
7. **Auto-save features.** `SimplifiedColor` detection and BlockTools Blueprint authoring happen automatically on Save so your settings actually survive editor restarts.
8. **Reference remapping.** Deleting a resource updates every biome instruction that referenced it, so cleanup never silently breaks your world.

Advanced users still have full access to the underlying structs via the standard Details Panel and direct DataTable editing. The Config Window is **additive** — it does not hide or gate anything.

## Typical Workflow

A reasonable starting flow for a brand-new setup:

1. Create a WorldGenDef Blueprint (see [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)).
2. Open the Config Window (menu or double-click).
3. Populate the Resources section with at least a few materials and meshes — drag them in from the Content Browser.
4. Add biomes in the Biomes Overview.
5. Select a biome, expand the stages, and add instructions where needed.
6. For each instruction, configure the material / mesh index, any filters and a noise source.
7. Add LOD layers as needed (see [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)).
8. Save.

From here you can iterate — swap resources, tweak filters, reorder instructions, add templates — all without ever leaving the window.

## When the Config Window is Not Enough

The window covers the overwhelming majority of configuration cases, but a few tasks still live elsewhere:

- **Authoring the assets themselves** — materials, static meshes, template Blueprints, Blueprint Noise Editor classes. The window references these; it does not create them.
- **Version-controlling the WorldGenDef Blueprint** — handled as a normal UAsset in source control.
- **Runtime behaviour** not backed by the WorldGenDef data (player controllers, save/load plumbing, UI).

For those, fall back to the standard editors as usual. The Config Window's Save step cooperates with them: any change you make to the underlying structs from elsewhere is visible the next time you open the window.

# See Also

- [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) — property-by-property reference for the WorldGenDef itself.
- [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) — biome row structure (`FBiomeDualData`).
- [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) — LOD layer row structure (`FChunkDataParams`).
- [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) — the alternative to FastNoise2 Base64 strings used by the dual noise picker.
- [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) — including the Material Converter that works alongside multi-material groups.
- [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) — conceptual primer on the 13-stage pipeline.
- [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools) — background on the Block Type Configuration section.
