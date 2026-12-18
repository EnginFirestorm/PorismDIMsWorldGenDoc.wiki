# Biome Configurations

Biomes describe the visible parts of your generated world: where cliffs end and forests begin, which materials show up under what noise conditions, where templates spawn, which decorations cover the surface. Each biome is its own self-contained recipe: a domain noise that says where the biome lives, optional dual-switch noise for interior variations, generator branches that build the surface, ocean overrides if the biome should behave differently from the global ocean, and a tree of instructions that paint materials, place meshes, and spawn templates.

This page covers every field you can set on a biome, every option in the right-hand detail editors of the [Biome Combined Panel](WorldGen-Config-Window-Biomes-and-LOD-Layers#biome-combined-panel), and the performance trade-offs that come with each choice.

## Authoring biomes

The recommended way to author biomes is the **Biome Combined Panel** in the [WorldGen Config Window](WorldGen-Config-Window-Biomes-and-LOD-Layers#biomes-section). Pick a biome in the navigation on the left, and the middle panel shows its fields in groups (**Domain**, **Shaping**, **Ocean**, **Deco Binding Filter**, **Chunk Volumes**) with the **Instruction Stages** list of 13 entries below them. Selecting an instruction in a stage opens its **Instruction Detail Editor** in the right panel. Selecting a template entry opens the **Template Detail Editor** in the same place.

<p><img width="896" alt="The WorldGen Config Window on the biome BroadleafForest: 1 the navigation with the biomes, 2 the Biome Combined Panel with the biome's fields and its Instruction Stages, 3 the Instruction Detail Editor of the selected instruction" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/biome-panel-areas.png" /></p>

In the picture: the navigation with the biomes (1), the Biome Combined Panel (2) and the Instruction Detail Editor (3).

The same biomes can also live in an external DataTable. The Config Window lets you swap between an internal array on the [WorldGenDef](WorldGen-Config-Window#world-section) and a linked DataTable with a single click, both modes use the same fields and the same editors. See [DataTable Workflow](WorldGen-Config-Window#datatable-workflow) for the migration buttons.

> The cardinal rule for biomes: **less is more**. Every extra biome and every extra instruction has to be evaluated for each candidate block, so performance scales with both the number of biomes and the complexity inside each one. When planning a new biome, ask: can I merge instructions? Do these domains really need to overlap? Is this really a new biome, or just a variant I can express through [Dual Switch](#dual-switch) inside an existing one?

A quick way to gauge complexity is to eyeball the array sizes and the length of the Base64 noise strings. If you need to optimize, start with the biomes that have the longest strings and the most instruction entries.

# Biome identity

Every biome starts with a small identity block. These fields do not influence generation math themselves, but they control whether the biome runs at all and how the editor displays it.

## Biome Name

The display name used across the editor UI: it is what you see inside the [Biome Combined Panel](WorldGen-Config-Window-Biomes-and-LOD-Layers#biome-combined-panel) tree, in tooltips, and in log output when you debug overlap issues. It has no runtime effect on generation. Pick something short and descriptive ("High Tundra", "Chalk Cliffs", "Coral Shelf"). The Config Window also uses this string when [exporting biomes to a DataTable](WorldGen-Config-Window-Biomes-and-LOD-Layers#biomes-overview), as the row name for each biome.

## Biome Hidden

A toggle, labeled **Hidden** in the window, that temporarily removes the biome from the generation pass. Indispensable when three or more biome domains overlap and you cannot tell which one is producing an artifact: hide biomes one by one until the problem is obvious, then bring them back.

Hidden biomes still occupy their row position. Their index is preserved, so toggling Hidden does not renumber the others.

# Where the biome lives: Domain noise

The Domain noise answers the fundamental question "does this biome exist at this point in the world?". Positive output means the biome is present, the magnitude represents its **strength**, which is used to resolve overlap between neighboring biomes.

If multiple biomes have positive domain output at the same position, the one with the highest strength wins the surface. This is the rule of the road, everything else about overlap is just controlled shaping around that rule.

## Domain noise field

**Domain Noise** is a [noise picker](WorldGen-Config-Window#noise-picker-dual-mode), so you can author it either as a FastNoise2 Base64 string or as a [Blueprint Noise Editor](Blueprint-Noise-Editor) class. Both paths describe a 3D (or, effectively, 2D if Z is unused) region in world space. The Config Window stores both fields side by side and only one is active at a time, see [Noise Picker](WorldGen-Config-Window#noise-picker-dual-mode) for how the picker behaves.

The domain must be **larger than the largest chunk**. Otherwise you will get flickering edges where chunks straddle the biome boundary, because neighboring chunks evaluate the noise at slightly different positions and disagree on which biome a block belongs to. One unit in noise coordinates is 10,000 Unreal units divided by the [Noise Scale](#noise-scale), which is 100 blocks at the default block size. Plan the inside of your domain to be wider than your target biome size, plus a buffer for [Domain Over](#domain-over) on each edge.

<p><img width="896" alt="A domain noise as a graph of the Blueprint Noise Editor: two Gradient nodes that run along Y in opposite directions, each with its own offset, joined by Min and returned from GetNoiseRef" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/domain-noise-graph.png" /></p>

In this example, the domain covers a band on the Y axis from -31 to -9 in preview coordinates, about 2,200 blocks wide, with 100 blocks of overhang per side as a soft transition buffer. X and Z are left at 0, effectively making the domain infinite on those axes. The multiplier is set to 1 (and -1 for the opposite side), which controls how fast the domain strength rises at the edges.

## Domain Over

`Domain Over` controls the **overlap tolerance** for this biome against its neighbors. The [Config Window](WorldGen-Config-Window-Biomes-and-LOD-Layers#biome-combined-panel) labels this slider **Domain Overlap** in the Shaping group. The value is added to the biome's domain strength wherever two biomes compete for the same spot, so a higher value lets this biome win further into its neighbors. It is measured in the units of the domain noise itself.

- `0` means sharp edges. Two biomes butt up against each other with no blending.
- Higher values produce smoother transitions, but weaker domains lose influence against stronger neighbors.

Evenly-overlapping biomes are more forgiving and reduce duplicate work compared to biomes whose domains only touch at thin seams.

A domain boundary with only minimal overlap, where two biomes meet almost at a hard line:

![Domain Over](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/domain-over.png)

The same setup with a larger Domain Over, producing a much more gradual transition:

![StrongDomainOver](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/strong-domain-over.png)

### Performance

Excessive overlap is expensive: for every block inside the overlap zone, the generator has to fully evaluate every biome that claims it, pick the winner, and optionally blend. Aim for overlap zones that are small relative to the biome interior. See [Performance Tuning](Performance-Tuning) for how to measure overlap cost in the live profile.

Likewise, the **number of biomes** multiplies your base cost. Each biome's domain is evaluated per candidate block until one of them claims the block. If you have 20 biomes and a block is only claimed by the 20th, the other 19 domains still ran. Counter-measures exist if this becomes a pain point in your project, reach out on [Discord](https://discord.gg/GfNJUjvGM9) if you hit one.

One counter-measure is already built in and worth designing for. Before a biome's Gen A / Gen B shape noise runs at all, the generator probes that biome's domain once across the whole sampled region and skips the biome's terrain graphs entirely when nothing there comes out positive. A domain that is faintly positive over half the world defeats this and makes every region pay for that biome. A domain that is clearly positive in its area and clearly negative outside pays only where the biome actually exists. Note that this early-out only governs the shape noise, the per-block domain evaluation described above still happens.

### Coverage gaps

A weaker domain means stronger neighbors will dominate further into your biome. If no biome claims a position (all domains return ≤ 0), that position becomes **air**. So a gap in your domain coverage is a hole in the world: let the domains of neighboring biomes overlap.

# Shaping the inside: Dual Switch and the two branches

Inside a biome, you almost always want some variation: flat meadow next to rolling hills, marsh next to dryer grassland, without splitting the biome into two rows. The **Dual Switch** gives you exactly that, a second noise layer that picks between two generators inside the same biome.

## Dual Switch

`Dual Switch`, labeled **DualSwitch Noise** in the window, is a [noise picker](WorldGen-Config-Window#noise-picker-dual-mode) that decides, per block:

- `> 0` -> use **Gen A** and the Branch A stages
- `≤ 0` -> use **Gen B** and the Branch B stages

Leave the field empty and the whole biome is on the A side: it has a single shape that comes from **Gen A**, and the Universal and Branch A stages run. Branch B stages never run in such a biome.

The checkbox **Dual Switch Follows Biome Offsets** below it reads the Dual Switch at the position the [Biome Offsets](#cross-biome-smoothing-world-biome-offset) have moved, which is where the Domain is read. The border between Branch A and Branch B then frays and drifts together with the biome borders. It costs nothing extra and has no effect while every Biome Offset is empty.

![Dual Switch](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/dual-switch.png)

If you only ever want one generator for the biome, set Dual Switch to a constant `1` (the string `AAQ=`, which is what the field stores for a `Constant` node with Value 1). Gen B is then never evaluated and adds no cost.

![Dual Switch NoB](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/dual-switch-no-b.png)

## Gen A and Gen B

`Gen A` and `Gen B`, labeled **GenA Noise** and **GenB Noise**, are two more noise pickers that produce the actual height/mass field of the biome: hills, plateaus, valleys, dunes, whatever shape characterizes that side of the split. Gen A runs where Dual Switch is positive, Gen B where it is zero or negative. For both of them, and for World Gen, a value above zero means air and zero or below means solid ground. If you used the constant-`1` trick above, Gen B is ignored entirely.

## Overlap

`Overlap` controls how Gen A and Gen B blend across the Dual Switch boundary.

- `0` produces a hard cut. The terrain can suddenly jump from rolling hills to flat plains with a visible seam.
- Larger values smooth the transition.
- Values **smaller than 0.1** can create weak points where the global [World Gen](#cross-biome-shaping) becomes overly dominant and produces artifacts. Either use `0` or use something comfortably above `0.1`.

![Dual Switch Overlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/dual-switch-overlap.png)

![Dual Switch SoftOverlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/dual-switch-soft-overlap.png)

# Cross-biome shaping

A few settings on the [WorldGenDef World Section](WorldGen-Config-Window#world-section) influence every biome at once, before per-biome generation kicks in. They live in the World section because they are global, but their effect shows up inside every biome.

## World Gen

A noise that shapes the **global** terrain on top of which biomes paint their materials and meshes. Use this for cross-biome features, continents, oceans, global cave systems, that would be expensive to duplicate in every biome domain.

World Gen is added on top of every biome's own shape. Scaling its output inside the noise graph, with a Multiply node at the end for example, visibly stretches or compresses every biome's terrain along the noise-defined axis, even if the biomes themselves do not change.

## Noise Scale

A 3-vector that multiplies the coordinates fed into every noise generator, per axis. Combined with the actor's own scale, it lets you stretch block density on one axis without rewriting noise commands. The concept was added originally to support hexagons (which do not fit into a square grid), but it is useful anywhere you want axis-asymmetric density.

## Noise Coordinate Offset

A global offset, in Unreal units, applied to every noise coordinate lookup. Shifts the entire generation result without moving the chunks themselves, which makes it useful for aligning a pre-authored noise graph to a specific in-world origin, "same world, different piece of it". Changing it is part of the cache identity, so the world regenerates cleanly. The value is converted to blocks internally, so with the default Base Block Size of 100 an entry of `(0, 0, 100)` shifts the terrain pattern upward by one block, and any value below one block size rounds away to no shift at all.

## Cross-biome smoothing: World Biome Offset

`World Biome Offset X / Y / Z` are three independent noise fields on the World Section, in the group **Biome Offsets**, where the window labels them **Biome Offset X**, **Biome Offset Y** and **Biome Offset Z**. They move the position at which the biome **domains** are evaluated, one axis each, so the borders between biomes wobble instead of running straight. That softens transitions between neighboring biomes without requiring heavy per-biome [Domain Over](#domain-over). Leaving an axis empty saves CPU time, each filled axis costs a full extra noise pass.

Unlike every other noise field, what these three return is a **distance**: an output of 1.0 moves the biome sample by 100 m divided by the [Noise Scale](#noise-scale). Give each axis its own seed with a **Seed Offset** node in the [Blueprint Noise Editor](Blueprint-Noise-Editor). Three axes reading one and the same field slide the whole biome map sideways instead of warping it.

A common setup is to leave the Z axis empty for flat worlds (biomes do not vary up and down) and only use offsets on X and Y for the natural-looking horizontal transitions.

Two switches let other parts of a biome follow the moved position, so one offset field frays every outline: **Dual Switch Follows Biome Offsets** on the biome (see [Dual Switch](#dual-switch)) and **Noise Filter Follows Biome Offsets** on an instruction (see [Noise Filter](#noise-filter-bubble-gen)).

When you reduce one axis (say, remove a layer of biome offset on Y):

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/world-generator-definition.png)

<p><img width="896" alt="A biome offset noise with two layers as a graph of the Blueprint Noise Editor: a Simplex node goes into Add directly and a second time through Domain Scale with a scale of 0.1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/biome-offset-two-layers-graph.png" /></p>

![WorldGeneratorDefinitionLessBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/world-generator-definition-less-biom-offset.png)

<p><img width="700" alt="The same biome offset noise with one layer less: only the Simplex node that goes through Domain Scale is left" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/biome-offset-one-layer-graph.png" /></p>

# Per-biome ocean override

Each biome can override the [global ocean](WorldGen-Config-Window#ocean) defined on the World Section. This lets you do things like "the desert biome has no ocean" or "the frozen biome has a different ocean material and a lower water line". The override is gated by a single toggle on the biome header.

## Overwrite World Ocean

When **off**, the biome inherits the global ocean settings and the rest of the override fields stay hidden. When **on**, the global ocean is replaced for this biome only, and the per-biome ocean fields below are used.

The per-biome fields mirror the global ones in the [Ocean group](WorldGen-Config-Window#ocean) of the World Section:

- **Generate Ocean**: one choice with three settings. **None** means this biome has no ocean, whatever the world's is. **Flat** turns every air block below *Starting Height* into ocean. **Around Center** fills a sphere around the *Ocean Center*, for lakes and other local bodies of water, or for individual planetoid biomes inside an otherwise flat world. In Blueprint and in a DataTable the choice is still stored as the two properties `GenerateOceanFlat` and `GenerateOceanAroundCenter`.
- **Starting Height**: the height threshold (flat mode) or sphere radius (around-center mode) for this biome.
- **Ocean Material**: an [Asset Index](WorldGen-Config-Window#asset-index-widget) into the materials list. Same namespace as block materials, including [Random Material Selectors](#resource-selectors).
- **Ocean Center**: the origin point for around-center mode.
- **Respect Air Bubbles Ocean** and **Max Ocean Cavity Expansion**: planned, without effect so far. The window shows them greyed. The generator fills enclosed air pockets such as caves and tunnels below the water line whatever these two say.

# The 12-stage instruction system

Biome painting decides which material or mesh to place on any given block. The plugin organizes that decision across **12 instruction arrays**, each of which holds an ordered list of biome instructions. Why so many arrays? Because three independent axes (branch, type, pass) cross to give every instruction the right context to fire in.

The 12 stages come from crossing three axes:

- **Three branches**: Universal (applies regardless of Dual Switch), Branch A (only where Dual Switch > 0), Branch B (only where Dual Switch ≤ 0).
- **Two instruction types**: Material (sets the block material), Mesh (spawns a mesh on the block).
- **Two pass-levels**: Pass 1 (only current-chunk data available), Pass 2 (neighbor chunk data available, required for scans that cross chunk boundaries).

3 × 2 × 2 = 12. Plus stage 12 (the 13th overall) for [Templates](#templates-the-13th-stage).

| Stage | Branch | Type | Pass |
|------:|--------|------|------|
| 0 | Universal | Material | Pass 1 |
| 1 | Universal | Material | Pass 2 |
| 2 | Universal | Mesh | Pass 1 |
| 3 | Universal | Mesh | Pass 2 |
| 4 | Branch A | Material | Pass 1 |
| 5 | Branch A | Material | Pass 2 |
| 6 | Branch A | Mesh | Pass 1 |
| 7 | Branch A | Mesh | Pass 2 |
| 8 | Branch B | Material | Pass 1 |
| 9 | Branch B | Material | Pass 2 |
| 10 | Branch B | Mesh | Pass 1 |
| 11 | Branch B | Mesh | Pass 2 |
| 12 | Templates (cross-chunk) | | |

The **Instruction Stages** list in the window names each stage by these three axes and writes the pass out as what it can read: stage 0 is **Universal - Material 1 (Current Chunk)**, stage 1 is **Universal - Material 2 (Cross-Chunk)**, stage 7 is **Branch A - Mesh 2 (Cross-Chunk)**, and the last entry is **Templates (Cross-Chunk)**. The number in brackets at the end of a row is how many instructions the stage holds.

<p><img width="436" alt="The Instruction Stages of a biome with the stage Universal - Material 2 opened: its instructions with the buttons to move them up or down and to remove them, the other stages closed with their instruction count at the end of the row" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/instruction-stages.png" /></p>

## Universal vs. Branch A and B

- **Universal** runs for every block inside the biome, regardless of which side of the [Dual Switch](#dual-switch) it sits on. This is the right home for foundational materials: stone, the base dirt color, the deep-rock layer.
- **Branch A** and **Branch B** only run on their respective side of the Dual Switch. This is where you put the stuff that should differ between the two sub-variants of the biome: marsh grass vs. meadow grass, sand vs. scree, and so on.


This split means you do not have to duplicate base materials across A and B. Put them in Universal and only specialize where it matters.

## Pass 1 vs. Pass 2

- **Pass 1**, the stages the window marks **(Current Chunk)**, runs first, with only the current chunk's data available. Use it for anything that can be decided from the current block alone, or from a short scan that stays inside the chunk. A scan that reaches the chunk border here finds nothing.
- **Pass 2**, the stages marked **(Cross-Chunk)**, runs after neighboring chunks are at least partially evaluated. Use it for scans that need to look across the chunk boundary, for example a surface detection that starts near the chunk edge and walks further than the remaining in-chunk range.

<p><img width="896" alt="A surface at the top edge of a chunk: the scan of a Current Chunk stage stops at the chunk border, the scan of a Cross-Chunk stage reads the air in the chunk above" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/current-chunk-and-cross-chunk.png" /></p>

The more work you can put in Pass 1, the cheaper your generation is, because Pass 2 has strict dependency requirements on neighbor chunks. A surface rule is the usual exception: the ground does not care where a chunk ends, so a rule that has to find the surface everywhere belongs in a Cross-Chunk stage.

## Stage evaluation order

Instructions chain, and **the last match wins**. Nothing is claimed: every instruction tests the block as the instructions before it left it, and overwrites it when its own conditions hold. Plan the order from most general to most specific, the broad rule first and the exception after it. To let an earlier instruction keep its block, give the later one a [Block Filter](#block-filter-current-block) that the earlier output does not pass.

Inside one stage the order is not simply top to bottom. All instructions of Scan Type **Direct** run first, then the **TopLayer** ones, then the **BottomLayer** ones (the Around variants count as their TopLayer or BottomLayer type), and each of these three groups runs in list order. The Config Window exposes per-row Up and Down buttons in each stage so you can shuffle the order inside a group, see [Biome Combined Panel](WorldGen-Config-Window-Biomes-and-LOD-Layers#biome-combined-panel).

The generator works through all Material stages of the first pass, then those of the second pass, then the Mesh stages of the first pass and of the second. Within each of these four steps the three branches run in a fixed order: **Universal first, then Branch A, then Branch B**. Because a later match overwrites an earlier one, a Branch instruction replaces what a Universal instruction wrote on its side of the Dual Switch. Put the broad foundational rules in Universal and let the Branch rules specialize on top of them.

![Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/materials.png)

# Instruction Detail Editor (the right panel)

Selecting an instruction in any of stages 0-11 opens the **Instruction Detail Editor** in the right-hand panel. The fields it shows depend on the stage type (material vs. mesh) and on the [Scan Type](#scan-type) you choose, but the layout is always the same: top half holds the output and scan settings, bottom half holds the filter arrays.

<p>
<img align="top" width="420" alt="The Instruction Detail Editor of an instruction in a material stage: the output is a material" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/instruction-editor-material.png" />
<img align="top" width="420" alt="The Instruction Detail Editor of an instruction in a mesh stage: the output is a mesh selector, the filter lists are the same four" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/instruction-editor-mesh.png" />
</p>

## Output

The first field is the asset to place when this instruction matches. It uses the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget), so you get a thumbnail, a dropdown with previews, and drag-and-drop from the Content Browser.

- In **Material stages** (0, 1, 4, 5, 8, 9), the picker offers materials and writes to `OutputMaterialIndex`.
- In **Mesh stages** (2, 3, 6, 7, 10, 11), the picker offers meshes and writes to `OutputMeshIndex`.

Indices in this field can also point at a [Resource Selector](#resource-selectors) (`RandomMaterial`, `RandomMesh`, `RandomTemplate`), in which case the runtime picks one of the selector's candidates at the configured weights. The Asset Index Widget surfaces selectors in its dropdown alongside concrete assets, so the field handles both cases identically.

## Scan Type

Scans let an instruction "look around" before applying. The classic use case is surface detection: paint grass on soil only if there are at least N blocks of air directly above the soil. The Scan Type dropdown controls how the scan walks from the current block:

- **Normal**, shown as **Direct** in the dropdown: no scan. The instruction applies directly, subject only to the [block filters](#block-filter-current-block) and [Noise Filter](#noise-filter-bubble-gen). Cheapest variant, use it whenever you do not need to check neighbors. A Direct instruction never changes a block that is air or ocean.
- **TopLayer**, shown as **TopLayer (Scan Up)**: walks upward along +Z looking for a transition. The classic choice for anything that sits on top of natural ground: grass, topsoil, snow caps.
- **TopLayerAround**, shown as **TopLayer Around (Directional)**: same idea as TopLayer, but "up" is defined as **away from** the [Direction Point](#direction-point) instead of +Z. This is what you use for planetary or round worlds where the local up-vector differs across the surface, see [Flat Worlds and Planets](Flat-Worlds-and-Planets#what-planet-mode-actually-does).
- **BottomLayer**, shown as **BottomLayer (Scan Down)**: walks downward along -Z. Useful for cave-ceiling materials (think glowing crystals on the roof of a cave).
- **BottomLayerAround**, shown as **BottomLayer Around (Directional)**: same as BottomLayer but "down" is **toward** the [Direction Point](#direction-point).

<p><img width="896" alt="TopLayer scans up and BottomLayer scans down in a flat world, the Around types scan away from and toward the Direction Point of a round world" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/scan-directions.png" /></p>

## Thickness and Range

These two fields appear once you pick any Scan Type other than Direct. They control how far the scan looks and how much of what it finds confirms a match.

- **Range**: how far the scan looks. It checks up to Range + 1 blocks in the scan direction and stops at the first one that passes the [Scan Filter](#scan-filter-scanned-blocks). Only the current block is ever written, so on a surface rule this is also the paint depth: a TopLayer instruction scanning for air with Range `2` paints the top three blocks of the ground. Larger values cost more per block, keep it as small as the layer you want.
- **Thickness**: how many blocks in a row, counted from the first block the scan found, must all pass the Scan Filter for the match to count. `0` and `1` both mean the found block alone is enough. Raise it to reject thin false positives: Thickness `3` on an air scan ignores a gap of one or two air blocks under an overhang, or a stray air block inside otherwise-solid rock.

<p><img width="896" alt="Two cuts through the ground: Range 2 lets a TopLayer instruction paint the top three blocks, Thickness 3 rejects the ground under an overhang with only two air blocks" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/range-and-thickness.png" /></p>

Both fields share an integer range from 0 to 256.

Both count blocks of the [Base Block Size](LOD-and-View-Range#base-block-size). On a coarser LOD layer the generator divides them by the layer's block factor and drops the remainder. On a layer whose blocks are four times as large, a Range of `8` becomes 2 of those larger blocks, which is the same distance. A Range of `6` becomes 1 and loses a third of its reach, and a Range below `4` becomes `0`.

![Normal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/normal.png)

With surface-aware instructions active (combined with [Planet Mode](Flat-Worlds-and-Planets#what-planet-mode-actually-does) for round worlds and [TopLayerAround](#scan-type) scans):

![All](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/all.png)

## Direction Point

A 3D world-space coordinate that defines the reference for `*Around` scan variants. The scan direction is computed from the current block toward (`BottomLayerAround`) or away from (`TopLayerAround`) this point.

The field only appears when the Scan Type is `TopLayerAround` or `BottomLayerAround`. For non-`Around` types it stays hidden in the editor and is ignored at runtime.

## Block Filter (current block)

The Block Filter restricts the instruction to specific blocks before any scan runs. It uses the [Filter Array Editor](WorldGen-Config-Window#filter-array-editor), so you get an **Activate Blacklist** checkbox plus a list of indices.

- In all stages, **Current Block Materials** is shown. Populating this heavily improves performance: if your grass instruction only applies on soil, listing soil here prevents a scan from ever running on stone, air, or anything else.
- In **Mesh stages** (2, 3, 6, 7, 10, 11), an additional **Current Block Meshes** filter appears. Lets you say "only run on blocks that already host a flower mesh" or "skip blocks that are currently a mesh".

The **Activate Blacklist** checkbox decides how the list is read: unticked it means "only these", ticked it means "anything but these". "Apply only on soil" becomes "apply on anything that is not soil" with one click. The material filter of a new instruction starts ticked, so check the box rather than assuming.

An empty list is **not** "no filter". The generator fills an empty material list with air plus the biome's ocean material (when the biome has an ocean), and an empty mesh list with "no mesh". At the default, an empty Current Block Materials list therefore means "any solid block that is not ocean". On a Direct instruction an empty list is always read as a blacklist, so an empty mesh list there means "only blocks that already carry a mesh". On a layer instruction an empty mesh list, unticked as it starts, means "only blocks without a mesh".

## Scan Filter (scanned blocks)

The Scan Filter says what the scan is looking for. A scanned block ends the search, and counts toward [Thickness](#thickness-and-range), only if it passes these filters.

- **Neighbor Scan Materials**: whitelist (or blacklist, with **Activate Blacklist**) of materials the scan accepts. For a grass topcoat you want air here, so the scan only counts blocks that are actually empty, not other soil blocks. That is also what an empty list does: it is filled with air plus the biome's ocean material, so an empty list at its unticked default looks for the surface.
- **Neighbor Scan Meshes**: shown in mesh stages only. Same pattern, for mesh entries encountered during the scan. It is honored only in the **Mesh 1 (Current Chunk)** stages. The Cross-Chunk mesh stages test the material list alone, because a neighboring chunk's mesh stage may not have run yet.

## Noise Filter (Bubble Gen)

An optional noise mask that restricts where the instruction applies in space. The instruction only fires where the noise value is **zero or below**. Positive samples are skipped. Useful for:

- Breaking up uniform coverage (patchy grass, streaks of a second material).
- Limiting expensive instructions to small regions.
- Creating variants that alternate with each other across the biome.

Leave the field empty to disable the noise filter. Like every noise field on a biome, this is a [Noise Picker](WorldGen-Config-Window#noise-picker-dual-mode), so you can use either a FastNoise2 string or a [Blueprint Noise Editor](Blueprint-Noise-Editor) class.

The checkbox **Noise Filter Follows Biome Offsets** reads the filter at the position the [Biome Offsets](#cross-biome-smoothing-world-biome-offset) have moved, so patches fray and drift with the biome borders. Leave it off for a filter that marks an exact position, such as a water line, a tree line or a planet's radius, because that line would move with the offsets. Each instruction that follows evaluates the offset noises once more per block it is asked for.

## Worked example: grass on soil

A "paint grass on the top three blocks of any soil column with at least three blocks of clear air above it" instruction lives in stage 1 (**Universal - Material 2 (Cross-Chunk)**), so it also finds a surface that sits right at a chunk border, and looks like this:

- **Output**: Grass material (or a [Random Material Selector](#resource-selectors) for grass variants).
- **Scan Type**: `TopLayer`.
- **Range**: `2` (the scan reaches three blocks up, so the top three blocks of soil are painted).
- **Thickness**: `3` (require three air blocks in a row).
- **Block Filter -> Current Block Materials**: `[Soil]` with **Activate Blacklist** unticked (the current block must be soil).
- **Scan Filter -> Neighbor Scan Materials**: `[Air]`, or simply empty (the scan only counts air blocks).
- **Noise Filter**: empty, or a sparse [Bubble Gen](#noise-filter-bubble-gen) for patchy coverage.

The instruction reads as: "If the current block is soil, and within three blocks above it the air begins and stays air for at least three blocks, replace it with grass."

<p><img width="896" alt="The hill of the MicroBuilder example map without and with the material instructions of its biome: bare rock on the left, soil and grass painted on top of it on the right" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/material-instructions-off-and-on.jpg" /></p>

# Templates: the 13th stage

Stage 12 spawns [Structure Templates](Structure-Templates) into the biome. Templates are authored structures, trees, ruins, shrines, dungeons, campsites, that get stamped into the world on top of the biome surface. Each biome can request any number of templates with its own spawn conditions.

The template list lives at the bottom of the [Biome Combined Panel](WorldGen-Config-Window-Biomes-and-LOD-Layers#biome-combined-panel) tree. Selecting a row opens the **Template Detail Editor** in the right panel.

## Template Detail Editor (the right panel)

The right panel for a stage 12 entry shows:

<p><img width="896" alt="The Templates stage of a biome opened with two entries, one of them tagged LARGE, and the Template Detail Editor of the first entry in the right panel" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/template-detail-editor.png" /></p>

- **Template**: an [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) for the World Templates list, with thumbnail and drag-and-drop. This is the template the biome wants to spawn.
- **Spawn Noise**: a [Noise Picker](WorldGen-Config-Window#noise-picker-dual-mode) that controls where the template tries to spawn. The template is placed at points where the noise is **negative**. Zero and above are skipped. This is the same "negative means yes" convention as the [Noise Filter](#noise-filter-bubble-gen) above, and the opposite of the shape noises, where positive means air. In practice, almost always pick a low-density White Noise, sparse and unpredictable placement reads better than dense placement that overlaps and tiles.
- **Per-biome overrides**: optional fields that let one template asset behave differently in different biomes without duplicating the asset.

The per-biome overrides cover four areas. The first three have a row in the window, labelled **Foundation Mat Override**, **Ground Filter Override** and **Surface Indicator Mat Override**:

- **Foundation Material Index Override**: replaces the template's own foundation material for this biome. A foundation is the block(s) the template sits on (stone pedestal for a shrine, soil pad for a tree). Overriding it per biome lets the same "tree" template look right in grassland (soil foundation) and in a snow biome (packed snow foundation). `-1` means "use the template's own default", which is the common case.
- **Ground Filter Indices Override** + **Invert Ground Filter Override**: replaces the template's per-asset ground rules ("tree grows on grass or soil, not on stone or sand"). Empty list means keep the asset default. The window shows the toggle as **Activate Blacklist (Default: Blacklist)**: on, which is how an entry starts, the listed materials are rejected, off, only the listed materials are allowed.
- **Surface Indicator Material Index Override**: overrides the marker material the template uses for its visible surface during placement validation. Rare in use, most projects can leave this alone.
- **Use 2D Surface Noise Override**: a tri-state (`UseDefault`, `ForceOff`, `ForceOn`) for the template's 2D-surface-noise setting. It has no row in the window, set it in the Details Panel or in the biome DataTable. On, the Spawn Noise is sampled once per surface column instead of once per voxel, which is much cheaper for anything that sits on the ground.

For the underlying template asset, its block data, mesh offsets, anchor, ground check modes, random rotation, mirror, and foundation depth, see [Structure Templates](Structure-Templates) and the [WorldGen Config Window Templates list](WorldGen-Config-Window#the-nine-sub-categories).

# Deco Binding filter

[Deco Meshes](Instanced-Static-Mesh-Support#deco-meshes-decoration-bound-to-surfaces) (grass clumps, wildflowers, small rocks, pebbles) are not authored inside the biome. They are defined globally on the WorldGenDef as [Deco Bindings](WorldGen-Config-Window#the-nine-sub-categories), each binding ties one or more material indices to a weighted list of deco meshes. The biome decides which of those bindings apply inside its own area.

The group **Deco Binding Filter** on the biome is a [Filter Array Editor](WorldGen-Config-Window#filter-array-editor) listing deco bindings, plus the **Activate Blacklist** checkbox that every filter has:

- **Whitelist** (the default, checkbox unticked): only the listed bindings spawn inside this biome. Useful when a biome has a specific look and you want to be explicit about what is allowed.
- **Blacklist** (checkbox ticked): the listed bindings are **disabled** inside this biome. Everything else still spawns. Useful for "grass on soil" being fine in temperate biomes but wrong in deserts, list it here in the desert biome to suppress it without disturbing other bindings.

An empty list lets every binding apply, whichever way the checkbox stands. In Blueprint and in a DataTable the list is the property `Deco Binding Blacklist`, whatever the mode.

# Chunk Volumes

The group **Chunk Volumes** places actors over the biome's ground: a fog in a dark forest that stays out of the meadow beside it, a sound, a post process volume, an effect. Each rule places one actor per cell whose top surface this biome covers enough of. The generator only places the actors, at the cell's center on the covered ground, and shows or hides them. It never scales them and tells them nothing, so an actor's size and strength are whatever its class sets.

<p><img width="896" alt="The broadleaf forest of the Black Forest example map from above: the fog between its trees comes from Chunk Volume actors, one per cell the biome's rule accepts" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/chunk-volume-fog.jpg" /></p>

Chunk Volumes are presentation only. They change no generated block, and changing a rule regenerates nothing. An actor stays while its chunk exists and goes back into a pool when the chunk is unloaded. Several rules on one biome place their actors side by side.

Press **+ Add Chunk Volume** to add a rule. Each rule has these fields:

<p><img width="436" alt="The Chunk Volumes group of the biome BroadleafForest with two rules, each with Volume Class, Layer, Cell Size, Side, Min Share and Max Distance, and the + Add Chunk Volume button below" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/chunk-volumes.png" /></p>

| Field | What it does |
|---|---|
| **Volume Class** | The actor placed on each matching cell. Any actor class works. The plugin's content has an example, the Blueprint `BP_ChunkFogVolume`, a local fog sized for a 144 m cell. Its Fog component sets the look, so copy the Blueprint or make a child to change it. A dense fog and a light fog are two classes. |
| **Layer** | The [LOD layer](LOD-and-View-Range) whose chunks are the cells, by its index (0 is the coarsest layer). A coarser layer gives fewer, larger volumes, and the layer's view range is how far they reach. |
| **Cell Size** | The cell one volume stands on, in blocks of that layer (X, Y, Z). `0` on an axis means the chunk's whole extent, so `0, 0, 0` is one volume per chunk. A Z below the chunk's height gives the stories of a tall chunk (a cave floor, a terrace, a ledge) volumes of their own. A size that does not divide the chunk leaves its last cells narrower, and the window and the Output Log warn about it. |
| **Side** | **Branch A**, **Branch B** or **Both**: which side of the biome's [Dual Switch](#dual-switch) counts. A biome without a Dual Switch is Branch A. |
| **Min Share** | The share of the cell's top surface this biome and side must cover for a volume to stand on it, from 0 to 1. Default `0.25`. |
| **Max Distance** | Volumes further than this, in cm, from every player are hidden. `0` means no limit, the layer's own view range decides. |

Unreal draws at most 32 local fog volumes over one 128-pixel tile of the screen. Keep fog volumes on a coarse layer and give them a Max Distance, many small fog cells run into that limit.

# Resource Selectors

Three optional list types on the [Resources](WorldGen-Config-Window#resources-section) section of the WorldGenDef let biomes pick stochastically instead of pointing at a single asset:

- **Random Material Selector**: weighted picks across material indices. Useful for varied dirt, noisy stone, or stochastic grass without authoring an instruction per variant.
- **Random Mesh Selector**: same pattern, for meshes. Useful when a biome should drop one of several decorative meshes per spawn point.
- **Random Template Selector**: same pattern, for templates. Useful when one of several structural variants should spawn (different tree shapes, different shrine layouts).

Each selector holds a list of weighted entries. Where a biome instruction or template entry references a selector index (any value `>= RandomMaterial` / `RandomMesh` / `RandomTemplate`, all three constants are `0x00100000`), the runtime resolves the selector at the moment of placement.

The [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) used in instructions exposes selectors in the same dropdown as concrete assets, so picking "the Stone Variants Selector" is no different from picking "Stone Material #5" from the user's perspective. When the widget is used **inside** a selector (to add a candidate to the selector's own list), the selector itself is excluded from the dropdown so you cannot create a self-reference loop.

# Surface-only biomes (special mode)

A biome with **no material output at all** (every one of the 12 instruction stages empty) activates **surface-only mode**. In this mode the biome acts as a post-processor rather than a primary terrain generator.

This mode is useful for features that should **add** to existing terrain, cliffs, overhangs, odd-shaped protrusions, rare decorative flourishes, without replacing the base terrain underneath.

The behavior is:

- The biome's Gen A noise is **added** to the terrain shape that is already there. It does not replace it, and the ground keeps the look of the biome underneath.
- The Domain noise is the weight of that addition, between 0 and 1: zero and below means "do nothing here", 1 is full strength. The sign of Gen A decides the direction: positive values carve towards air, negative values build solid ground.
- Because the biome has no materials of its own, it inherits the look of whatever biome was underneath.

Two rules apply:

- Overlapping two surface-only biomes produces a **double addition**: their contributions stack.
- Areas where you do not want **any** change should output `0` in the noise, not a small positive number.

Surface-only biomes must appear at the **end** of the biome list. If they are ordered earlier, the generator can get confused about which rows are primary and which are post-processors, producing weird holes or duplicated geometry.

![SurfaceChange](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Biome-Configurations/surface-change.png)

# Performance recommendations

A few rules of thumb that hold up in nearly every project:

- **Fewer biomes beat more biomes.** Each biome's domain runs per candidate block. A 10-biome world is roughly half as expensive at the biome stage as a 20-biome world, even if the second 10 biomes are simple.
- **Express variants through Dual Switch, not new biomes.** Two grass-and-mud sub-zones inside one biome share the domain noise, two separate biomes each run their own.
- **Keep overlap zones small.** [Domain Over](#domain-over) is convenient for soft transitions, but inside an overlap zone every overlapping biome's domain runs. Aim for thin overlap on the boundaries, not generous overlap throughout.
- **Filter early.** [Block Filter](#block-filter-current-block) on a current-block material is cheap and prevents the more expensive scan from running. If your grass instruction only ever fires on soil, list soil in the filter.
- **Pass 2 only when you must.** Cross-chunk scans have neighbor-dependency costs. Move the work into Pass 1 if you can.
- **Long noise strings are expensive.** A complex FastNoise2 graph runs once per evaluation, and the [Domain](#domain-noise-field) and [Bubble Gen](#noise-filter-bubble-gen) noises run a lot. If profiling points at biome cost, the longest noise strings are the first place to look. The [Blueprint Noise Editor](Blueprint-Noise-Editor) is easier to inspect than a Base64 string.

For broader performance work, see [Performance Tuning](Performance-Tuning) and the [Debug Stats](Debug-Stats) page for the live counters that tell you where time is going.

# Where to go next

- **The visual editor for biomes**: [WorldGen Config Window, Biomes Section](WorldGen-Config-Window-Biomes-and-LOD-Layers#biomes-section), thumbnail-driven authoring for all the fields on this page.
- **Build a biome step by step**: [A Guide about Biome Generation](A-Guide-about-Biome-Generation), worked examples (IslandPy, Desert Arena) that put the fields here to use.
- **Author the noise graphs that drive Domains, Dual Switch, Gen A/B, Bubble Gen, and Spawn Noise**: [Blueprint Noise Editor](Blueprint-Noise-Editor) and [A Guide about Noise Modification](A-Guide-about-Noise-Modification).
- **Configure templates the biome references**: [Structure Templates](Structure-Templates) and the [Templates list](WorldGen-Config-Window#the-nine-sub-categories) in the Resources section.
- **Round worlds and the around-center scan modes**: [Flat Worlds and Planets](Flat-Worlds-and-Planets).
- **Tune cost when biome count or instruction count gets heavy**: [Performance Tuning](Performance-Tuning) and [Debug Stats](Debug-Stats).
