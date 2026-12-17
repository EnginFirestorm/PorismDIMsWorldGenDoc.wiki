# Biome Configurations

Biomes describe the visible parts of your generated world: where cliffs end and forests begin, which materials show up under what noise conditions, where templates spawn, which decorations cover the surface. Each biome is its own self-contained recipe: a domain noise that says where the biome lives, optional dual-switch noise for interior variations, generator branches that build the surface, ocean overrides if the biome should behave differently from the global ocean, and a tree of instructions that paint materials, place meshes, and spawn templates.

This page covers every field you can set on a biome, every option in the right-hand detail editors of the [Biome Combined Panel](WorldGen-Config-Window#biome-combined-panel), and the performance trade-offs that come with each choice.

## Authoring biomes

The recommended way to author biomes is the **Biome Combined Panel** in the [WorldGen Config Window](WorldGen-Config-Window#3-biomes-section). Pick a biome row in the Biomes Overview, and the middle panel turns into a header editor on top with a 13-stage tree below. Selecting a stage entry opens its **Instruction Detail Editor** in the right panel. Selecting a template entry opens the **Template Detail Editor** in the same place.

The same biomes can also live in an external DataTable. The Config Window lets you swap between an internal array on the [WorldGenDef](WorldGen-Config-Window#1-world-section) and a linked DataTable with a single click, both modes use the same fields and the same editors. See [DataTable Workflow](WorldGen-Config-Window#datatable-workflow) for the migration buttons.

![GitBiomePic](https://github.com/user-attachments/assets/b89fad4b-cec6-4f8a-8760-ba4ce1e80f7b)

> The cardinal rule for biomes: **less is more**. Every extra biome and every extra instruction has to be evaluated for each candidate block, so performance scales with both the number of biomes and the complexity inside each one. When planning a new biome, ask: can I merge instructions? Do these domains really need to overlap? Is this really a new biome, or just a variant I can express through [Dual Switch](#dual-switch) inside an existing one?

A quick way to gauge complexity is to eyeball the array sizes and the length of the Base64 noise strings. If you need to optimize, start with the biomes that have the longest strings and the most instruction entries.

# Biome identity

Every biome starts with a small identity block. These fields do not influence generation math themselves, but they control whether the biome runs at all and how the editor displays it.

## Biome Name

The display name used across the editor UI: it is what you see inside the [Biome Combined Panel](WorldGen-Config-Window#biome-combined-panel) tree, in tooltips, and in log output when you debug overlap issues. It has no runtime effect on generation. Pick something short and descriptive ("High Tundra", "Chalk Cliffs", "Coral Shelf"). The Config Window also uses this string when [exporting biomes to a DataTable](WorldGen-Config-Window#biomes-overview), as the row name for each biome.

## Biome Hidden

A toggle that temporarily removes the biome from the generation pass. Indispensable when three or more biome domains overlap and you cannot tell which one is producing an artifact: hide biomes one by one until the problem is obvious, then bring them back.

Hidden biomes still occupy their row position. Their index is preserved, so toggling Hidden does not renumber the others.

# Where the biome lives: Domain noise

The Domain noise answers the fundamental question "does this biome exist at this point in the world?". Positive output means the biome is present, the magnitude represents its **strength**, which is used to resolve overlap between neighboring biomes.

If multiple biomes have positive domain output at the same position, the one with the highest strength wins the surface. This is the rule of the road, everything else about overlap is just controlled shaping around that rule.

## Domain noise field

The **Domain** is a [noise picker](WorldGen-Config-Window#noise-picker-dual-mode), so you can author it either as a FastNoise2 Base64 string or as a [Blueprint Noise Editor](Blueprint-Noise-Editor) class. Both paths describe a 3D (or, effectively, 2D if Z is unused) region in world space. The Config Window stores both fields side by side and only one is active at a time, see [Noise Picker](WorldGen-Config-Window#noise-picker-dual-mode) for how the picker behaves.

The domain must be **larger than the largest chunk**. Otherwise you will get flickering edges where chunks straddle the biome boundary, because neighboring chunks evaluate the noise at slightly different positions and disagree on which biome a block belongs to. Single-digit numbers in FastNoise2's coordinate preview typically represent around 10,000 Unreal units, which is roughly 100 blocks at the default voxel size. Plan the inside of your domain to be wider than your target biome size, plus a buffer for [Domain Over](#domain-over) on each edge.

![DomainNoise](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/334edbe3-bde4-4044-bf76-2140bbe19226)

In this example, the domain covers a band on the Y axis from -31 to -9 in preview coordinates, about 2,200 blocks wide, with 100 blocks of overhang per side as a soft transition buffer. X and Z are left at 0, effectively making the domain infinite on those axes. The multiplier is set to 1 (and -1 for the opposite side), which controls how fast the domain strength rises at the edges.

## Domain Over

`Domain Over` controls the **overlap tolerance** for this biome against its neighbors. The [Config Window](WorldGen-Config-Window#biome-combined-panel) labels this slider **Domain Overlap** in the Shaping group. It maps to the per-biome interpretation of the [World Biome Offset XYZ](#cross-biome-smoothing-world-biome-offset) values from the [WorldGenDef](WorldGen-Config-Window#1-world-section).

- `0` means sharp edges. Two biomes butt up against each other with no blending.
- Higher values produce smoother transitions, but weaker domains lose influence against stronger neighbors.

Evenly-overlapping biomes are more forgiving and reduce duplicate work compared to biomes whose domains only touch at thin seams.

A domain boundary with only minimal overlap, where two biomes meet almost at a hard line:

![Domain Over](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/26f17506-2f1c-48eb-99c3-6ac7c1c3d7bb)

The same setup with a larger Domain Over, producing a much more gradual transition:

![StrongDomainOver](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/462e3ddd-2f40-4530-94d0-df851d09b509)

### Performance

Excessive overlap is expensive: for every block inside the overlap zone, the generator has to fully evaluate every biome that claims it, pick the winner, and optionally blend. Aim for overlap zones that are small relative to the biome interior. See [Performance Tuning](Performance-Tuning) for how to measure overlap cost in the live profile.

Likewise, the **number of biomes** multiplies your base cost. Each biome's domain is evaluated per candidate block until one of them claims the block. If you have 20 biomes and a block is only claimed by the 20th, the other 19 domains still ran. Counter-measures exist if this becomes a pain point in your project, reach out on [Discord](https://discord.gg/GfNJUjvGM9) if you hit one.

One counter-measure is already built in and worth designing for. Before a biome's Gen A / Gen B shape noise runs at all, the generator probes that biome's domain once across the whole sampled region and skips the biome's terrain graphs entirely when nothing there comes out positive. A domain that is faintly positive over half the world defeats this and makes every region pay for that biome. A domain that is clearly positive in its area and clearly negative outside pays only where the biome actually exists. Note that this early-out only governs the shape noise, the per-block domain evaluation described above still happens.

### Coverage gaps

A weaker domain means stronger neighbors will dominate further into your biome. If no biome claims a position (all domains return ≤ 0), the generator falls back to picking one based on **row order**. So a gap in your domain coverage does not produce a hole, it just defaults to whichever biome appears first.

# Shaping the inside: Dual Switch and the two branches

Inside a biome, you almost always want some variation: flat meadow next to rolling hills, marsh next to dryer grassland, without splitting the biome into two rows. The **Dual Switch** gives you exactly that, a second noise layer that picks between two generators inside the same biome.

## Dual Switch

`Dual Switch` is a [noise picker](WorldGen-Config-Window#noise-picker-dual-mode) that decides, per block:

- `> 0` -> use **Gen A**
- `≤ 0` -> use **Gen B**

![Dual Switch](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/be90fb5a-010b-40d7-b49b-6f22055af0f5)

If you only ever want one generator for the biome, set Dual Switch to a constant `1` (the classic `AAAAAIA/` Base64 string). Gen B is then never evaluated and adds no cost.

![Dual Switch NoB](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4c2507c0-233b-4a58-978d-23b675aab19f)

## Gen A and Gen B

`Gen A` and `Gen B` are two more noise pickers that produce the actual height/mass field of the biome: hills, plateaus, valleys, dunes, whatever shape characterizes that side of the split. Gen A runs where Dual Switch is positive, Gen B where it is zero or negative. If you used the constant-`1` trick above, Gen B is ignored entirely.

## Overlap

`Overlap` controls how Gen A and Gen B blend across the Dual Switch boundary.

- `0` produces a hard cut. The terrain can suddenly jump from rolling hills to flat plains with a visible seam.
- Larger values smooth the transition.
- Values **smaller than 0.1** can create weak points where the global [World Gen](#cross-biome-shaping) becomes overly dominant and produces artifacts. Either use `0` or use something comfortably above `0.1`.

![Dual Switch Overlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0a2a8ab2-ad65-45ad-8d1b-dcfd663817f5)
![Dual Switch SoftOverlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5b1176c2-667f-4064-bb97-6d4e17aa3a3b)

# Cross-biome shaping

Three settings on the [WorldGenDef World Section](WorldGen-Config-Window#1-world-section) influence every biome at once, before per-biome generation kicks in. They live in the World section because they are global, but their effect shows up inside every biome.

## World Gen

A noise that shapes the **global** terrain on top of which biomes paint their materials and meshes. Use this for cross-biome features, continents, oceans, global cave systems, that would be expensive to duplicate in every biome domain.

Reducing or increasing the multiplier on the global World Gen visibly stretches or compresses every biome's terrain along the noise-defined axis, even if the biomes themselves do not change.

## Noise Scale

A 3-vector that multiplies the coordinates fed into every noise generator, per axis. Combined with the actor's own scale, it lets you stretch block density on one axis without rewriting noise commands. The concept was added originally to support hexagons (which do not fit into a square grid), but it is useful anywhere you want axis-asymmetric density.

## Noise Coordinate Offset

A global offset, in Unreal units, applied to every noise coordinate lookup. Shifts the entire generation result without moving the chunks themselves, which makes it useful for aligning a pre-authored noise graph to a specific in-world origin, "same world, different piece of it". Changing it is part of the cache identity, so the world regenerates cleanly. The value is converted to blocks internally, so with the default Base Block Size of 100 an entry of `(0, 0, 100)` shifts the terrain pattern upward by one block, and any value below one block size rounds away to no shift at all.

## Cross-biome smoothing: World Biome Offset

`World Biome Offset X / Y / Z` are three independent noise fields on the World Section. They apply per-axis offsets to the biome **domain** evaluations, which softens transitions between neighboring biomes without requiring heavy per-biome [Domain Over](#domain-over). Leaving an axis empty saves CPU time, the noise lookup is skipped on that axis and the generator is a little faster as a result.

A common setup is to leave the Z axis empty for flat worlds (biomes do not vary up and down) and only use offsets on X and Y for the natural-looking horizontal transitions.

When you reduce one axis (say, remove a layer of biome offset on Y):

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/86631b91-d344-4e1c-9de8-43b7f200ef75)
![WorldBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/bd2c7c23-92ff-4210-944a-bb27784d780e)

![WorldGeneratorDefinitionLessBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d587074-86ce-47a7-933e-87e9ec28e6ff)
![WorldBiomOffset2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d3129af2-848e-4030-b6f8-4ad72a06bb94)

# Per-biome ocean override

Each biome can override the [global ocean](WorldGen-Config-Window#ocean) defined on the World Section. This lets you do things like "the desert biome has no ocean" or "the frozen biome has a different ocean material and a lower water line". The override is gated by a single toggle on the biome header.

## Overwrite World Ocean

When **off**, the biome inherits the global ocean settings and the rest of the override fields are ignored. When **on**, the global ocean is replaced for this biome only, and the per-biome ocean fields below are used. Enable this fully (with all fields filled in) or leave it off, partial setups behave like "no ocean at all" because the defaults are zero.

The per-biome fields mirror the global ones in the [Ocean group](WorldGen-Config-Window#ocean) of the World Section:

- **Generate Ocean Flat**: a flat sea-level plane at *Starting Ocean Height*.
- **Generate Ocean Around Center**: water around an `Ocean Center` point at *Starting Ocean Height* radius. Useful in [Planet Mode](Flat-Worlds-and-Planets#what-planet-mode-actually-does), or for individual planetoid biomes inside an otherwise flat world.
- **Starting Ocean Height**: the height threshold (flat mode) or sphere radius (around-center mode) for this biome.
- **Respect Air Bubbles Ocean**: stop the flood-fill at sealed cavities so caves below the water line stay dry.
- **Maximum Ocean Cavity Expansion**: the maximum distance per axis the cavity check walks. Higher means more accurate, at higher generation cost.
- **Ocean Material Index**: an [Asset Index](WorldGen-Config-Window#asset-index-widget) into the materials list. Same namespace as block materials, including [Random Material Selectors](#resource-selectors).
- **Ocean Center**: the origin point for around-center mode.

# The 12-stage instruction system

Biome painting decides which material or mesh to place on any given block. The plugin organizes that decision across **12 instruction arrays**, each of which holds an ordered list of biome instructions. Why so many arrays? Because three independent axes (branch, type, pass) cross to give every instruction the right context to fire in.

The 12 stages come from crossing three axes:

- **Three biome passes**: Universal (applies regardless of Dual Switch), Branch A (only where Dual Switch > 0), Branch B (only where Dual Switch ≤ 0).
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

## Universal vs. Branch A and B

- **Universal** runs for every block inside the biome, regardless of which side of the [Dual Switch](#dual-switch) it sits on. This is the right home for foundational materials: stone, the base dirt color, the deep-rock layer.
- **Branch A** and **Branch B** only run on their respective side of the Dual Switch. This is where you put the stuff that should differ between the two sub-variants of the biome: marsh grass vs. meadow grass, sand vs. scree, and so on.


This split means you do not have to duplicate base materials across A and B. Put them in Universal and only specialize where it matters.

<img width="1278" alt="AandB" src="https://github.com/user-attachments/assets/3fffdf0d-02ae-493c-b413-3cccb79f6962" />

## Pass 1 vs. Pass 2

- **Pass 1** runs first, with only the current chunk's data available. Use it for anything that can be decided from the current block alone, or from a short scan that stays inside the chunk. Most instructions belong here.
- **Pass 2** runs after neighboring chunks are at least partially evaluated. Use it for scans that need to look across the chunk boundary, for example a surface detection that starts near the chunk edge and walks further than the remaining in-chunk range.

The more work you can put in Pass 1, the cheaper your generation is, because Pass 2 has strict dependency requirements on neighbor chunks.

## Stage evaluation order

Instructions inside a stage run in the order they appear, top to bottom. The first matching instruction wins, once a block has been claimed by an instruction, subsequent instructions in the same stage do not overwrite it. Plan ordering from most specific to most general. The Config Window exposes per-row Up and Down buttons in each stage so you can shuffle ordering visually, see [Biome Combined Panel](WorldGen-Config-Window#biome-combined-panel).

The three biome passes are evaluated in a fixed order within each stage: **Universal first, then Branch A, then Branch B**. Because the first instruction to claim a block keeps it, a Universal instruction that matches broadly will shadow a Branch instruction that would have matched the same block. Put the broad foundational rules in Universal and keep them specific enough that the Branch rules still get their turn.

![Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d5bdf43-3499-40e6-a2cf-7b8c1a667f6b)

# Instruction Detail Editor (the right panel)

Selecting an instruction in any of stages 0-11 opens the **Instruction Detail Editor** in the right-hand panel. The fields it shows depend on the stage type (material vs. mesh) and on the [Scan Type](#scan-type) you choose, but the layout is always the same: top half holds the output and scan settings, bottom half holds the filter arrays.

## Output

The first field is the asset to place when this instruction matches. It uses the [Asset Index Widget](WorldGen-Config-Window#asset-index-widget), so you get a thumbnail, a dropdown with previews, and drag-and-drop from the Content Browser.

- In **Material stages** (0, 1, 4, 5, 8, 9), the picker offers materials and writes to `OutputMaterialIndex`.
- In **Mesh stages** (2, 3, 6, 7, 10, 11), the picker offers meshes and writes to `OutputMeshIndex`.

Indices in this field can also point at a [Resource Selector](#resource-selectors) (`RandomMaterial`, `RandomMesh`, `RandomTemplate`), in which case the runtime picks one of the selector's candidates at the configured weights. The Asset Index Widget surfaces selectors in its dropdown alongside concrete assets, so the field handles both cases identically.

## Scan Type

Scans let an instruction "look around" before applying. The classic use case is surface detection: paint grass on soil only if there are at least N blocks of air directly above the soil. The Scan Type dropdown controls how the scan walks from the current block:

- **Normal**: no scan. The instruction applies directly, subject only to the [block filters](#block-filter-current-block) and [Noise Filter](#noise-filter-bubble-gen). Cheapest variant, use it whenever you do not need to check neighbors.
- **TopLayer**: walks upward along +Z looking for a transition. The classic choice for anything that sits on top of natural ground: grass, topsoil, snow caps.
- **TopLayerAround**: same idea as TopLayer, but "up" is defined as **away from** the [Direction Point](#direction-point) instead of +Z. This is what you use for planetary or round worlds where the local up-vector differs across the surface, see [Flat Worlds and Planets](Flat-Worlds-and-Planets#what-planet-mode-actually-does).
- **BottomLayer**: walks downward along -Z. Useful for cave-ceiling materials (think glowing crystals on the roof of a cave).
- **BottomLayerAround**: same as BottomLayer but "down" is **toward** the [Direction Point](#direction-point).

## Thickness and Range

These two fields appear side by side once you pick any Scan Type other than Normal. They control how far the scan walks and how much of the result confirms a match.

- **Thickness** (left field): the maximum number of blocks the scan walks in the search direction before it gives up. Larger values let the scan reach further from the current block, which lets the instruction paint blocks deeper below the surface. Set this to roughly the depth of the layer you want to paint. For a "grass on the top three blocks of soil" rule, Thickness around 2 is typical.
- **Range** (right field): once the scan finds a first match, this is how many consecutive scanned blocks must all match the [Scan Filter](#scan-filter-scanned-blocks) for the result to count. Default behavior ("any single match counts") is `0` or `1`. Raise it to reject thin false positives, for example a stray air block inside otherwise-solid rock.

Both fields share an integer range from 0 to 256.

![Normal](https://github.com/user-attachments/assets/1dfcc6b1-bf8a-490d-858f-0113e5afa19b)

With surface-aware instructions active (combined with [Planet Mode](Flat-Worlds-and-Planets#what-planet-mode-actually-does) for round worlds and [TopLayerAround](#scan-type) scans):

![All](https://github.com/user-attachments/assets/c737346f-e243-4fe5-9202-97b7bf3f410c)

## Direction Point

A 3D world-space coordinate that defines the reference for `*Around` scan variants. The scan direction is computed from the current block toward (`BottomLayerAround`) or away from (`TopLayerAround`) this point.

The field only appears when the Scan Type is `TopLayerAround` or `BottomLayerAround`. For non-`Around` types it stays hidden in the editor and is ignored at runtime.

## Block Filter (current block)

The Block Filter restricts the instruction to specific blocks before any scan runs. It uses the [Filter Array Editor](WorldGen-Config-Window#filter-array-editor), so you get an *Invert* checkbox plus a list of indices.

- In all stages, **Current Block Materials** is shown. Empty list means "no restriction by material". Populating this heavily improves performance: if your grass instruction only applies on soil, listing soil here prevents a scan from ever running on stone, air, or anything else.
- In **Mesh stages** (2, 3, 6, 7, 10, 11), an additional **Current Block Meshes** filter appears. Lets you say "only run on blocks that already host a flower mesh" or "skip blocks that are currently a mesh".

The *Invert* checkbox flips the list from a whitelist into a blacklist. "Apply only on soil" becomes "apply on anything that is not soil" with one click.

## Scan Filter (scanned blocks)

The Scan Filter restricts which neighbor blocks the scan considers. A scanned block counts toward [Range](#thickness-and-range) only if it passes these filters.

- **Neighbor Scan Materials**: whitelist (or blacklist, with *Invert*) of materials the scan accepts. For a grass topcoat you typically want "air" here, so the scan only counts blocks that are actually empty, not other soil blocks.
- **Neighbor Scan Meshes**: shown in mesh stages only. Same pattern, for mesh entries encountered during the scan.

## Noise Filter (Bubble Gen)

An optional noise mask that restricts where the instruction applies in space. The instruction only fires where the noise value is **zero or below**; positive samples are skipped. Useful for:

- Breaking up uniform coverage (patchy grass, streaks of a second material).
- Limiting expensive instructions to small regions.
- Creating variants that alternate with each other across the biome.

Leave the field empty to disable the noise filter. Like every noise field on a biome, this is a [Noise Picker](WorldGen-Config-Window#noise-picker-dual-mode), so you can use either a FastNoise2 string or a [Blueprint Noise Editor](Blueprint-Noise-Editor) class.

## Worked example: grass on soil

A "paint grass on the top of any soil column with at least three blocks of clear air above it" instruction lives in stage 0 (Universal, Material, Pass 1) and looks like this:

- **Output**: Grass material (or a [Random Material Selector](#resource-selectors) for grass variants).
- **Scan Type**: `TopLayer`.
- **Thickness**: `2` (paint up to three blocks below the surface).
- **Range**: `3` (require three consecutive air blocks).
- **Block Filter -> Current Block Materials**: `[Soil]` (the current block must be soil).
- **Scan Filter -> Neighbor Scan Materials**: `[Air]` (the scan only counts air blocks).
- **Noise Filter**: empty, or a sparse [Bubble Gen](#noise-filter-bubble-gen) for patchy coverage.

The instruction reads as: "If the current block is soil, and there are at least three blocks of air directly above it within two blocks of search distance, replace it with grass."

# Templates: the 13th stage

Stage 12 spawns [Structure Templates](Structure-Templates) into the biome. Templates are authored structures, trees, ruins, shrines, dungeons, campsites, that get stamped into the world on top of the biome surface. Each biome can request any number of templates with its own spawn conditions.

The template list lives at the bottom of the [Biome Combined Panel](WorldGen-Config-Window#biome-combined-panel) tree. Selecting a row opens the **Template Detail Editor** in the right panel.

## Template Detail Editor (the right panel)

The right panel for a stage 12 entry shows:

- **Template Asset picker**: an [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) for the World Templates list, with thumbnail and drag-and-drop. This is the template the biome wants to spawn.
- **Transform**: a [Transform Editor](WorldGen-Config-Window#transform-editor) with Location, Rotation, and Scale rows.
- **Spawn Noise**: a [Noise Picker](WorldGen-Config-Window#noise-picker-dual-mode) that controls where the template tries to spawn. The template is placed at points where the noise is **negative**; zero and above are skipped. This is the same "negative means yes" convention as the [Noise Filter](#noise-filter-bubble-gen) above, and the opposite of the shape noises, where positive means air. In practice, almost always pick a low-density White Noise, sparse and unpredictable placement reads better than dense placement that overlaps and tiles.
- **Per-biome overrides**: optional fields that let one template asset behave differently in different biomes without duplicating the asset.

The per-biome overrides cover four areas:

- **Foundation Material Index Override**: replaces the template's own foundation material for this biome. A foundation is the block(s) the template sits on (stone pedestal for a shrine, soil pad for a tree). Overriding it per biome lets the same "tree" template look right in grassland (soil foundation) and in a snow biome (packed snow foundation). `-1` means "use the template's own default", which is the common case.
- **Ground Filter Indices Override** + **Invert Ground Filter Override**: replaces the template's per-asset ground rules ("tree grows on grass or soil, not on stone or sand"). Empty list means keep the asset default. The Invert toggle flips the list into a blacklist.
- **Surface Indicator Material Index Override**: overrides the marker material the template uses for its visible surface during placement validation. Rare in use, most projects can leave this alone.
- **Use 2D Surface Noise Override**: a tri-state (`UseDefault`, `ForceOff`, `ForceOn`) for the template's 2D-surface-noise setting. Use it when a template is nearly right for this biome but has the wrong surface-noise behavior for the local terrain.

For the underlying template asset, its block data, mesh offsets, anchor, ground check modes, random rotation, mirror, and foundation depth, see [Structure Templates](Structure-Templates) and the [WorldGen Config Window Templates list](WorldGen-Config-Window#the-nine-sub-categories).

# Deco Binding filter

[Deco Meshes](Instanced-Static-Mesh-Support#deco-meshes-decoration-bound-to-surfaces) (grass clumps, wildflowers, small rocks, pebbles) are not authored inside the biome. They are defined globally on the WorldGenDef as [Deco Bindings](WorldGen-Config-Window#the-nine-sub-categories), each binding ties one or more material indices to a weighted list of deco meshes. The biome decides which of those bindings apply inside its own area.

The filter on the biome header is a [Filter Array Editor](WorldGen-Config-Window#filter-array-editor) listing deco binding indices, plus a *Blacklist*/*Whitelist* toggle:

- **Blacklist mode** (default): the listed bindings are **disabled** inside this biome. Everything else still spawns. Useful for "grass on soil" being fine in temperate biomes but wrong in deserts, list its index here in the desert biome to suppress it without disturbing other bindings.
- **Whitelist mode**: only the listed bindings spawn inside this biome. Useful when a biome has a very specific aesthetic and you want to be explicit about what is allowed.

# Resource Selectors

Three optional list types on the [Resources](WorldGen-Config-Window#2-resources-section) section of the WorldGenDef let biomes pick stochastically instead of pointing at a single asset:

- **Random Material Selector**: weighted picks across material indices. Useful for varied dirt, noisy stone, or stochastic grass without authoring an instruction per variant.
- **Random Mesh Selector**: same pattern, for meshes. Useful when a biome should drop one of several decorative meshes per spawn point.
- **Random Template Selector**: same pattern, for templates. Useful when one of several structural variants should spawn (different tree shapes, different shrine layouts).

Each selector holds a list of weighted entries. Where a biome instruction or template entry references a selector index (any value `>= RandomMaterial` / `RandomMesh` / `RandomTemplate`, all three constants are `0x00100000`), the runtime resolves the selector at the moment of placement.

The [Asset Index Widget](WorldGen-Config-Window#asset-index-widget) used in instructions exposes selectors in the same dropdown as concrete assets, so picking "the Stone Variants Selector" is no different from picking "Stone Material #5" from the user's perspective. When the widget is used **inside** a selector (to add a candidate to the selector's own list), the selector itself is excluded from the dropdown so you cannot create a self-reference loop.

# Surface-only biomes (special mode)

A biome with **no material output at all** (every one of the 12 instruction stages empty, and no ocean that actually runs) activates **surface-only mode**. In this mode the biome acts as a post-processor rather than a primary terrain generator.

This mode is useful for features that should **add** to existing terrain, cliffs, overhangs, odd-shaped protrusions, rare decorative flourishes, without replacing the base terrain underneath.

The behavior is:

- Only **additions** to the surface are made. Existing blocks are not replaced.
- The Domain noise output is reinterpreted: positive values mean more **air dominance** (carving into the surface), zero means "do nothing here".
- Because the biome has no materials of its own, it inherits the look of whatever biome was underneath.

Two rules apply:

- Overlapping two surface-only biomes produces a **double addition**: their contributions stack.
- Areas where you do not want **any** change should output `0` in the noise, not a small positive number.

Surface-only biomes must appear at the **end** of the biome list. If they are ordered earlier, the generator can get confused about which rows are primary and which are post-processors, producing weird holes or duplicated geometry.

![SurfaceChange](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c559f936-fce5-4293-a9c1-25abf2484178)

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

- **The visual editor for biomes**: [WorldGen Config Window, Biomes Section](WorldGen-Config-Window#3-biomes-section), thumbnail-driven authoring for all the fields on this page.
- **Build a biome step by step**: [A Guide about Biome Generation](A-Guide-about-Biome-Generation), worked examples (IslandPy, Desert Arena) that put the fields here to use.
- **Author the noise graphs that drive Domains, Dual Switch, Gen A/B, Bubble Gen, and Spawn Noise**: [Blueprint Noise Editor](Blueprint-Noise-Editor) and [A Guide about Noise Modification](A-Guide-about-Noise-Modification).
- **Configure templates the biome references**: [Structure Templates](Structure-Templates) and the [Templates list](WorldGen-Config-Window#the-nine-sub-categories) in the Resources section.
- **Round worlds and the around-center scan modes**: [Flat Worlds and Planets](Flat-Worlds-and-Planets).
- **Tune cost when biome count or instruction count gets heavy**: [Performance Tuning](Performance-Tuning) and [Debug Stats](Debug-Stats).
