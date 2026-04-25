This segment of the wiki focuses on the World Biomes DataTable (`FBiomeDualData`), which is the row type of the biomes table and the main place where you define the shape, identity, and appearance of the different regions in your world.

Every row here encodes a biome as a bundle of noise, generators, ocean parameters, a 12-stage material/mesh instruction system, structure templates, and a decoration filter. The order of rows matters: the generator iterates from top to bottom, and later rows are allowed to be "surface-only" post-processors that touch up what came before.

The cardinal rule for entries in this table: **Less is more.** Extra biomes and extra instructions are evaluated for each candidate block, so performance cost scales with both the number of rows and the complexity of the noise inside each row. When planning a biome, always ask: can I merge instructions? Do these domains really need to overlap? Is this really a new biome or just a variant I can express via `DualSwitch` inside an existing one?

A quick way to gauge complexity is to eyeball the array sizes and the length of the Base64 noise strings — if you need to optimize, start with the biomes that have the longest strings and the most instruction entries.

Noise instructions are stored either as Base64 strings compatible with the [FastNoise2-NoiseTool](https://github.com/Auburn/FastNoise2/releases/tag/v0.10.0-alpha), or as Blueprint assets using the [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) that ships with the plugin. The Blueprint variant is the newer, recommended workflow — it keeps the noise graph diffable, reviewable, and authorable from inside the editor. See also [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification).

The easiest way to actually author biomes is via the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window), which exposes a dedicated tree-based editor for biomes, instructions, and templates. Editing the DataTable directly works, but is more error-prone because it does not validate cross-references between materials, meshes, templates, and random selectors.

For a broader conceptual walkthrough of how biomes fit into the rest of the pipeline, see [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) and the [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).

![Biome](https://github.com/user-attachments/assets/9e84ce7e-d86d-4232-b6d6-c0aade57b3ea)

# Biome Identity & Visibility

Every row starts with a small identity block. These fields do not influence generation math themselves, but they control whether the row runs at all and how the editor displays it.

## Biome Name

`BiomeName` (`FString`) is the display name used across the editor UI — it is what you see inside the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) tree, in tooltips, and in log output when you debug overlap issues. It has no runtime effect on generation; pick something that is short but describes the biome well ("High Tundra", "Chalk Cliffs", "Coral Shelf").

## Biome Hidden

`BiomeHidden` (`bool`, default `false`) temporarily removes the biome from the generation pass when set to `true`. This is indispensable when three or more biome domains overlap and you cannot tell which one is producing an artifact — you can hide biomes one by one until the problem is obvious, then bring them back.

Hidden biomes still occupy their row position (their index is preserved), so enabling/disabling one will not renumber the others.

# Domain Noise (biome area definition)

The **Domain** noise answers the fundamental question "does this biome exist at this point in the world?". Positive output means the biome is present; the magnitude represents its *strength*, which is used to resolve overlap between neighboring biomes.

If multiple biomes have positive domain output at the same position, the one with the highest strength wins the surface. This is the rule of the road — everything else about overlap is just controlled shaping around that.

## Domain

`Domain` (`FString`) is a FastNoise2-encoded Base64 string describing a 3D (or, effectively, 2D if Z is unused) region in world space. The domain must be **larger than the largest chunk** — otherwise you will get flickering edges where chunks straddle the biome boundary, because neighboring chunks will evaluate the noise at slightly different positions and disagree on the biome.

Single-digit numbers in FastNoise2's coordinate preview typically represent around 10,000 UE units, or roughly 100 blocks (depending on your voxel size). Plan the inside of your domain to be wider than your target biome size plus a buffer for `DomainOver` (see below) on each edge.

![DomainNoise](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/334edbe3-bde4-4044-bf76-2140bbe19226)

In this example, the domain covers a band on the Y-axis from -31 to -9 in preview coordinates — about 2,200 blocks wide — with 100 blocks of overhang per side as a soft transition buffer. X and Z are left at 0, effectively making the domain infinite on those axes. The multiplier is set to 1 (and -1 for the opposite side), which controls how fast the domain strength rises at the edges.

## Domain BP

`DomainBP` (`TSubclassOf<UFastNoiseEditor>`) is the Blueprint-based alternative to the FString. It is **mutually exclusive** with `Domain` — you pick one authoring path or the other. The Blueprint variant is generally easier to maintain: it can be reopened, versioned in Perforce/Git as an asset, and shared between biomes.

## Domain Run

`DomainRun` (`TObjectPtr`) is a runtime-only instance created automatically from either `Domain` or `DomainBP` during world initialization. You do not need to populate it — it is how the generator caches the compiled noise graph for fast evaluation.

## Domain Over

`DomainOver` (`float`, default `0`) controls the *overlap tolerance* for this biome against its neighbors. It maps to the per-biome interpretation of the [World Biome Offset X Y Z](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-biome-offset-x-y-z) values from the [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).

- `0` means sharp edges — two biomes butt up against each other with no blending.
- Higher values produce smoother transitions, but weaker domains lose influence against stronger neighbors.

Evenly-overlapping biomes are more forgiving and reduce duplicate work compared to biomes whose domains only touch at thin seams.

### Performance

Excessive overlap is expensive — for every block inside the overlap zone, the generator has to fully evaluate every biome that claims it, pick the winner, and optionally blend. Aim for overlap zones that are small relative to the biome interior.

Likewise, the **number of biomes** multiplies your base cost: each biome's domain is evaluated per candidate block until one of them claims the block. If you have 20 biomes and a block is only claimed by the 20th, the other 19 domains still ran. There are countermeasures available if this becomes a pain point in your project — reach out if you hit one.

### External influences

A weaker domain means stronger neighbors will dominate further into your biome. If no biome claims a position (all domains return ≤ 0), the generator falls back to picking one based on **row order** — so a gap in your domain coverage does not produce a hole, it just defaults to whichever biome appears first.

### How to use

Here is a domain boundary with only minimal overlap, where two biomes meet almost at a hard line:

![Domain Over](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/26f17506-2f1c-48eb-99c3-6ac7c1c3d7bb)

And the same setup with a larger `DomainOver`, producing a much more gradual transition:

![StrongDomainOver](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/462e3ddd-2f40-4530-94d0-df851d09b509)

# Shaping (Dual Switch, Gen A, Gen B, Overlap)

Inside a biome, you almost always want some variation — flat meadow next to rolling hills, marsh next to dryer grassland — without having to split the biome into two rows. The **Dual Switch** gives you exactly that: a second noise layer that picks between two generators inside the biome.

## Dual Switch

`DualSwitch` (`FString`) is a FastNoise2 Base64 string that decides, per block:

- `> 0` → use **GenA**
- `≤ 0` → use **GenB**

![Dual Switch](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/be90fb5a-010b-40d7-b49b-6f22055af0f5)

**Tip**: If you only ever want one generator for the biome, set `DualSwitch` to a constant `1` (the classic `AAAAAIA/` string). `GenB` is then never evaluated and adds no cost.

![Dual Switch NoB](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4c2507c0-233b-4a58-978d-23b675aab19f)

## Dual Switch BP

`DualSwitchBP` is the Blueprint-authored alternative. Like `DomainBP`, it is mutually exclusive with the FString form.

## Dual Switch Run

`DualSwitchRun` is the auto-instantiated runtime version.

## Gen A / Gen A BP / Gen A Run

`GenA` / `GenABP` / `GenARun` define the first surface generator, used where `DualSwitch > 0`. This is a FastNoise2 noise that produces the actual height/mass field of the biome — hills, plateaus, valleys, dunes, whatever shape characterizes this side of the split.

## Gen B / Gen B BP / Gen B Run

`GenB` / `GenBBP` / `GenBRun` define the second surface generator, used where `DualSwitch ≤ 0`. Same role as `GenA` but for the opposite branch. If you used the constant-`1` trick above, this whole field is ignored.

## Overlap

`Overlap` (`float`, default `0`) controls how `GenA` and `GenB` blend across the `DualSwitch` boundary.

- `0` produces a hard cut — the terrain can suddenly jump from rolling hills to flat plains with a visible seam.
- Larger values smooth the transition.
- Values **smaller than 0.1** can create weak points where the world-level generator (see [World Gen](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-gen)) becomes overly dominant and produces artifacts. Either use `0` or use something comfortably above `0.1`.

![Dual Switch Overlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0a2a8ab2-ad65-45ad-8d1b-dcfd663817f5)
![Dual Switch SoftOverlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5b1176c2-667f-4064-bb97-6d4e17aa3a3b)

# Ocean Configuration

Each biome can override the global ocean configuration defined in the [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition). This lets you do things like "the desert biome has no ocean" or "the frozen biome has a different ocean material and a lower water line".

## Overwrite World Ocean

`OverwriteWorldOcean` (`bool`, default `false`). When `false`, the biome inherits the global ocean settings and every other field in this section is ignored. When `true`, the fields below are used instead. If you enable this, you should fill in **all** the ocean fields below — leaving them at defaults is equivalent to "no ocean at all".

## Generate Ocean Flat

`GenerateOceanFlat` (`bool`, default `false`) produces a flat sea-level plane at height `StartingOceanHeight`. Recommended for non-round worlds — this is the sensible default for open-ended terrain.

## Generate Ocean Around Center

`GenerateOceanAroundCenter` (`bool`, default `false`) wraps the ocean around a center point at `OceanCenter`, using `StartingOceanHeight` as a radius. This is the planetary mode — combine it with a world-gen that bends gravity to `OceanCenter` for a proper round sea.

You typically enable one of `GenerateOceanFlat` or `GenerateOceanAroundCenter`, not both.

## Starting Ocean Height

`StartingOceanHeight` (`int`, default `0`). In flat mode: the Z height at which water begins. In around-center mode: the radius from `OceanCenter` at which water begins.

## Respect Air Bubbles Ocean

`RespectAirBubblesOcean` (`bool`, default `false`). When `true`, the generator will not flood-fill cavities that are disconnected from the open surface. Cave interiors stay dry. Without this flag, any below-sea-level cavity is treated as ocean, which looks strange if you have extensive cave systems.

This check relies on a flood-fill from the surface, bounded by `MaximumOceanCavityExpansion` below.

## Maximum Ocean Cavity Expansion

`MaximumOceanCavityExpansion` (`FIntVector`, default `0`) is the maximum distance (per axis) the connectivity check will walk from the surface. Larger values give a more accurate result but cost more at chunk generation time. The default of `0` effectively disables the cavity flood — combine it with `RespectAirBubblesOcean` only if you have tuned the actual axis values.

## Ocean Material Index

`OceanMaterialIndex` (`int`, default `DefaultMaterial`) is the material to use for the ocean body inside this biome. Indices are the same namespace as block materials — see the [World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs) for a list, or use a [Random Material Selector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#random-material-selectors) index if you want stochastic variation.

## Ocean Center

`OceanCenter` (`FVector`, default `(0,0,0)`) is the origin point for around-center ocean mode. Ignored in flat mode.

# Instructions (the new 12-array system)

This is the **big change** since the old wiki. Biome painting — deciding which material or mesh to place on any given block — used to be a three-table setup (`Gen UMaterials`, `Gen AMaterials`, `Gen BMaterials`) with a built-in scan function. That system is **superseded** by a much more expressive and granular instruction system across **12 arrays**.

The 12 arrays come from crossing three axes:

- **Three biome passes**: Universal (applies regardless of DualSwitch), Branch A (only where DualSwitch > 0), Branch B (only where DualSwitch ≤ 0).
- **Two instruction types**: Material (sets the block material), Mesh (spawns a mesh instead of a block).
- **Two pass-levels**: Pass 1 (only current-chunk data available), Pass 2 (neighbor chunk data available, required for scans that cross chunk boundaries).

3 × 2 × 2 = 12.

| Array | Branch | Type | Pass |
|-------|--------|------|------|
| `GenU_Mat1` | Universal | Material | Pass 1 |
| `GenU_Mat2` | Universal | Material | Pass 2 |
| `GenU_Mesh1` | Universal | Mesh | Pass 1 |
| `GenU_Mesh2` | Universal | Mesh | Pass 2 |
| `GenA_Mat1` | Branch A | Material | Pass 1 |
| `GenA_Mat2` | Branch A | Material | Pass 2 |
| `GenA_Mesh1` | Branch A | Mesh | Pass 1 |
| `GenA_Mesh2` | Branch A | Mesh | Pass 2 |
| `GenB_Mat1` | Branch B | Material | Pass 1 |
| `GenB_Mat2` | Branch B | Material | Pass 2 |
| `GenB_Mesh1` | Branch B | Mesh | Pass 1 |
| `GenB_Mesh2` | Branch B | Mesh | Pass 2 |

## Branches: Universal vs. Branch A / B

- **Universal** (`GenU_*`) runs for every block inside the biome, regardless of which side of the DualSwitch it sits on. This is the right home for foundational materials — stone, the base dirt color, the deep-rock layer.
- **Branch A / Branch B** (`GenA_*`, `GenB_*`) only run on their respective side of the DualSwitch. This is where you put the stuff that should differ between the two "sub-biomes": marsh grass vs. meadow grass, sand vs. scree, and so on.

This split means you do not have to duplicate base materials across A and B — put them in Universal and only specialize where it matters.

## Pass 1 vs. Pass 2

- **Pass 1** runs first, with only the current chunk's data available. Use it for anything that can be decided from the current block alone, or from a short scan that stays inside the chunk. Most instructions belong here.
- **Pass 2** runs after neighboring chunks are at least partially evaluated. Use it for scans that need to look across the chunk boundary — for example, a surface detection that starts near the chunk edge and walks further than the remaining in-chunk range.

The more work you can put in Pass 1, the cheaper your generation is, because Pass 2 has strict dependency requirements on neighbor chunks.

![UMaterials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/cfd056d1-4bf1-4397-82c0-01d7d1ce7ad7)

![ABMaterials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/b1e245f2-59a9-4dd7-9787-88e0ba1bfabf)

## FBiomeInstruction — the unit of biome painting

Each entry in any of the 12 arrays is an `FBiomeInstruction`. An instruction describes:

1. **Output** — what to set (a material or a mesh).
2. **Scan** — where to look for surface transitions before applying.
3. **Block filters** — what the current block must (or must not) be.
4. **Scan filters** — what the *scanned* blocks must (or must not) be.
5. **Noise filter** — an optional FastNoise2 mask restricting where this instruction applies.

Instructions are evaluated in array order within each of the 12 arrays. The first matching instruction wins — once a block has been claimed by an instruction, subsequent instructions in the same array do not overwrite it. Plan ordering from most specific to most general.

### Output Configuration

#### Output Material Index

`OutputMaterialIndex` (`int`) — the material to assign when the instruction matches. Values refer to the [World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs).

Values **greater than or equal to** `RandomMaterial` (`0x00100000`) are interpreted as indices into a [Random Material Selector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#random-material-selectors) — the generator will pick one of the selector's candidates at the specified weights. This is the clean way to get variegated dirt, noisy stone, or stochastic grass variation without authoring an instruction per variant.

Only populate this field inside Material-type arrays (`*_Mat1`, `*_Mat2`). In Mesh-type arrays it is ignored.

#### Output Mesh Index

`OutputMeshIndex` (`int`) — the same idea for meshes. Values greater than or equal to `RandomMesh` route through a random-mesh selector.

Only populate this in Mesh-type arrays.

### Scan Configuration

The scan lets an instruction "look around" before applying. The typical use case is surface detection: "apply grass only if there are at least N blocks of air directly above me".

#### Scan Type

`ScanType` (`ESurfaceGenType`) controls how the scan walks from the current block:

- **Normal** — No scan. The instruction applies directly, subject to the block filters and noise filter. This is the cheapest variant; use it whenever you do not need to check neighbors.
- **TopLayer** — Walk upward along +Z looking for a solid/air transition. The classic choice for anything that sits on top of natural ground: grass, topsoil, snow caps. `ScanRange` is how far up to walk; `ScanThickness` is how many consecutive air blocks (or matching filter blocks) are required before the match is considered valid.
- **TopLayerAround** — Same idea as TopLayer, but "up" is defined as *away from* `DirectionPoint` rather than +Z. This is what you use for planetary / round worlds where the local up-vector differs across the surface.
- **BottomLayer** — Walk downward along -Z looking for a solid/air transition. Useful for cave-ceiling materials (think glowing crystals on the roof of a cave).
- **BottomLayerAround** — Same as BottomLayer but "down" is *toward* `DirectionPoint`.

Practical example for grass on soil:

- `ScanType = TopLayer`
- `ScanRange = 40` (look up to 40 blocks upward)
- `ScanThickness = 3` (require at least 3 consecutive air blocks)
- `BlockMaterialIndices = [SoilIndex]` (current block must be soil)
- `OutputMaterialIndex = GrassIndex`

That instruction reads: "if the current block is soil, and there are at least 3 blocks of air directly above it within 40 blocks, replace it with grass."

![Normal](https://github.com/user-attachments/assets/1dfcc6b1-bf8a-490d-858f-0113e5afa19b)

With surface-aware instructions active (combined with [Rotate to Point](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#rotate-to-point-point) for planet-style worlds):

![All](https://github.com/user-attachments/assets/c737346f-e243-4fe5-9202-97b7bf3f410c)

#### Scan Range

`ScanRange` (`int`, default `0`) — maximum number of blocks to walk during the scan. `0` means no scan regardless of `ScanType`; set this to a positive value whenever you use a non-`Normal` scan type.

Larger values cost more per block but catch transitions further away. Keep this as small as realistically possible — for a grass topcoat, `40` is generous; for cave-ceiling detection, `8` is usually enough.

#### Scan Thickness

`ScanThickness` (`int`, default `0`) — minimum number of **consecutive** scanned blocks that must match the scan filter for the match to count. Use this to reject thin "false positives" like a single air block inside solid rock.

If `ScanThickness` is `0` or `1`, any single matching block counts.

#### Direction Point

`DirectionPoint` (`FVector`, default `(0,0,0)`) — reference point for the `*Around` scan variants. The scan direction vector is computed from the current block toward (for `BottomLayerAround`) or away from (for `TopLayerAround`) this point.

Ignored for the non-`Around` scan types.

### Block Filters (current block)

These filter the **current** block — the one the instruction might write to — before any scan runs.

#### Block Material Indices

`BlockMaterialIndices` (`TArray<int32>`) — the current block must have one of these material indices. Empty array means "no restriction by material". Populating this heavily improves performance: if your grass instruction only applies on soil, listing soil here prevents a scan from ever running on stone, air, or anything else.

#### Invert Block Materials

`InvertBlockMaterials` (`bool`, default `false`) — when `true`, `BlockMaterialIndices` becomes a **blacklist** (current block must NOT be any of these). When `false`, it is a whitelist.

#### Block Mesh Indices / Invert Block Meshes

`BlockMeshIndices` / `InvertBlockMeshes` — same pattern but for meshes. Lets you say "replace the flower mesh with a different flower mesh under condition X", or "do not apply to any block that is currently a mesh".

### Scan Filters (blocks encountered during scan)

These filter the blocks the scan *walks through*. A scan block counts toward `ScanThickness` only if it passes these filters.

#### Scan Material Indices / Invert Scan Materials

`ScanMaterialIndices` / `InvertScanMaterials` — whitelist/blacklist for scanned block materials. For a grass topcoat you typically want "air" here (so the scan only counts blocks that are actually empty, not other soil blocks).

#### Scan Mesh Indices / Invert Scan Meshes

`ScanMeshIndices` / `InvertScanMeshes` — same for meshes encountered during the scan.

### Noise Filter (spatial restriction)

#### Bubble Gen

`BubbleGen` / `BubbleGenBP` / `BubbleGenRun` — an optional FastNoise2 string, Blueprint, or runtime instance that restricts *where* the instruction applies in space. The instruction only fires where the noise value is `> 0`. Useful for:

- Breaking up uniform coverage (patchy grass, streaks of a second material).
- Limiting expensive instructions to small regions.
- Creating variants that alternate with each other across the biome.

Leave all three fields empty to disable the noise filter.

## Relationship to the old system

The old `Gen UMaterials` / `Gen AMaterials` / `Gen BMaterials` tables with built-in `Gen Type` enums (`Normal`, `CheckTopLayer Z-P`, `CheckTopLayerAround Point`, `CheckOnTopOf Z-PN`, `CheckOnTopOfAround Point`) are **replaced** by this 12-array instruction system. The behavior they expressed is still available, just through the more granular `ScanType` enum combined with block and scan filters — and now it also works for meshes, supports random selectors, and has an explicit two-pass split for cross-chunk work.

If you are migrating an older DataTable, the mapping is roughly:

- `Gen UMaterials` → `GenU_Mat1` (or Mat2 if you need cross-chunk scans).
- `Gen AMaterials` → `GenA_Mat1`.
- `Gen BMaterials` → `GenB_Mat1`.
- Old `Gen Type = Normal` → new `ScanType = Normal`.
- Old `Gen Type = CheckTopLayer Z-P` → new `ScanType = TopLayer` with appropriate `ScanRange` / `ScanThickness`.
- Old `Gen Type = CheckTopLayerAround Point` → new `ScanType = TopLayerAround` with `DirectionPoint`.
- Old `Only On This` + `Flip Only This Arr` → new `BlockMaterialIndices` + `InvertBlockMaterials`.
- Old `Bubble Gen` → new `BubbleGen` (unchanged).

The conversion is not fully automatic; in particular, the new system requires you to decide Pass 1 vs. Pass 2, and to pick Material vs. Mesh arrays explicitly.

![Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d5bdf43-3499-40e6-a2cf-7b8c1a667f6b)

# Templates (13th stage: procedural structure placement)

Templates are authored structures — trees, ruins, shrines, dungeons, campsites — that get stamped into the world on top of the biome surface. Each biome can request any number of templates with its own spawn conditions.

## Biome Templates

`BiomeTemplates` (`TArray<FBiomeTemplateEntry>`) is the list of templates this biome wants to spawn. Each entry is an `FBiomeTemplateEntry`.

### Template Index

`TemplateIndex` (`int32`) — index into the world-level [WorldTemplates](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-templates) array. The template itself (its blocks, foundation, ground rules, etc.) is defined globally; this index simply picks one of them to spawn here.

### Spawn Noise

`SpawnNoise` / `SpawnNoiseBP` / `SpawnNoiseRun` — 3D noise that controls where the template tries to spawn. The template is placed at points where the noise is `> 0`. In practice you almost always want a low-density White Noise here — that gives you sparse, unpredictable placement without clustering.

Dense noise will produce overlapping spawn attempts and most of them will either reject each other or produce visual tiling; sparse noise is much better.

### Foundation Material Index Override

`FoundationMaterialIndexOverride` (`int32`, default `-1`) — lets this biome override the template's own foundation material. A foundation is the block(s) the template sits on (stone pedestal for a shrine, soil pad for a tree) — by overriding it per biome, you can have the same "tree" template look right in grassland (soil foundation) and in a snow biome (packed snow foundation).

`-1` (the default) means "use the template's own default" — the common case.

### Ground Filter Indices Override

`GroundFilterIndicesOverride` (`TArray<int32>`) — overrides the template's own ground-material filter. Templates normally specify which materials they are allowed to sit on ("tree grows on grass or soil, not on stone or sand"). When non-empty, this array replaces that per-biome. An empty array keeps the template default.

### Invert Ground Filter Override

`InvertGroundFilterOverride` (`bool`, default `false`) — if `true`, the per-biome override is treated as a blacklist (spawn anywhere EXCEPT these materials). If `false`, it is a whitelist.

### Surface Indicator Material Index Override

`SurfaceIndicatorMaterialIndexOverride` (`int32`) — override the material the template uses as a visible surface marker. Rare in use; most projects can leave this alone.

### Use 2D Surface Noise Override

`Use2DSurfaceNoiseOverride` (`EBoolOverride`) — a tri-state override for the template's 2D-surface-noise setting. Values are:

- `UseDefault` — do not override; use whatever the template itself declared.
- `ForceOff` — treat the 2D-surface-noise setting as disabled for this biome.
- `ForceOn` — treat it as enabled for this biome.

This is the canonical "override a bool with an inheritable default" pattern — use it when a template is nearly right for this biome but has the wrong surface-noise behavior for the local terrain.

# Deco Binding Filter

Decoration meshes — grass clumps, wildflowers, small rocks, pebbles — are not authored inside this biome table. They are defined globally via DecoMaterialBindings on the [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition): each binding associates a set of meshes with a set of materials, saying "whenever these materials are exposed at the surface, scatter these meshes on top".

This per-biome filter decides which of those bindings are active inside the current biome.

## Deco Binding Blacklist

`DecoBindingBlacklist` (`TArray<int32>`) — indices of deco bindings to filter. By default (with `bInvertDecoBindingFilter = false`) this is a blacklist: the listed bindings are **disabled** inside this biome, everything else still spawns.

A common use case: your "grass on soil" binding is fine for temperate biomes but wrong for desert biomes. Listing that binding's index here in the desert biome suppresses it while leaving other deco bindings (small rocks, cactus flowers, whatever) untouched.

## bInvert Deco Binding Filter

`bInvertDecoBindingFilter` (`bool`, default `false`) — when `true`, flips the filter into a whitelist: ONLY the listed bindings are allowed to spawn inside this biome. Useful when a biome has a very specific aesthetic and you want to be explicit about what is allowed instead of enumerating everything to exclude.

# Surface-Only Biomes

A special mode, preserved from the old system: a biome with **no material output at all** (all 12 instruction arrays empty, and no ocean that actually runs) activates **surface-only mode**. In this mode the biome acts as a post-processor rather than a primary terrain generator.

This mode is useful for features that should *add* to existing terrain — cliffs, overhangs, odd-shaped protrusions, rare decorative flourishes — without replacing the base terrain underneath.

## Behavior

- Only **additions** to the surface are made; existing blocks are not replaced.
- The domain noise output is reinterpreted: positive values mean more **air dominance** (carving into the surface), zero means "do nothing here".
- Because the biome has no materials of its own, it inherits the look of whatever biome was underneath.

## Rules

- Overlapping two surface-only biomes produces a **double addition** — their contributions stack.
- Areas where you do not want *any* change should output `0` in the noise, not a small positive number.
- Surface-only biomes must appear at the **end** of the biome list. If they are ordered earlier, the generator can get confused about which rows are primary and which are post-processors, producing weird holes or duplicated geometry.

![SurfaceChange](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c559f936-fce5-4293-a9c1-25abf2484178)

# Where to go next

- **Global configuration**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) — materials, meshes, random selectors, templates, deco bindings, ocean defaults.
- **Authoring noise visually**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) — the recommended noise workflow.
- **The visual biome editor**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) — for authoring biomes, instructions, and templates without touching the raw DataTable.
- **Conceptual walkthrough**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) — how biomes fit together.
- **Patterns for the noise fields**: [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification) — what to feed into Domain, Dual Switch, Gen A, Gen B, Spawn Noise, and Bubble Gen.
