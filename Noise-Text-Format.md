# Noise Text Format

A noise graph exists in three interchangeable forms, and you can move between them from any noise field in the [WorldGen Config Window](WorldGen-Config-Window) without leaving Unreal.

| Form | What it is good for |
|---|---|
| **Noise Blueprint** | Building and iterating visually, see [Blueprint Noise Editor](Blueprint-Noise-Editor). The only form that can hold an asset reference, so a graph reading a [Height Map](Height-Maps) has to be one. |
| **FastNoise2 string** | Moving a graph to another field or another project in one paste. Compact, and completely unreadable. |
| **`.fnoise` text** | Reading, reviewing, and asking someone for a change. Plain text, so it fits in a Discord message or a diff. |

The `.fnoise` form is the one this page is about. It is what you paste into a chat window when you want a change made, because nothing at all can be read off the compact string.

---

## The same graph, twice

This is *Hillland*, a small terrain graph: a fractal added to a ground plane, then stretched flatter in Z.

```
fnoise 1
DomainAxisScale {
  Source = Add {
    LHS = FractalFBm {
      Source = Simplex {
        FeatureScale = 1
        SeedOffset = 0
        OutputMin = -1
        OutputMax = 1
      }
      Gain = Constant {
        Value = 0.7
      }
      WeightedStrength = Constant {
        Value = 1
      }
      Octaves = 5
      Lacunarity = 2.5
    }
    RHS = Gradient {
      XOffset = 0
      YOffset = 0
      ZOffset = -0.1
      WOffset = 0
      XMultiplier = 0
      YMultiplier = 0
      ZMultiplier = 4
      WMultiplier = 0
    }
  }
  XScaling = 0.2
  YScaling = 0.2
  ZScaling = 0.05
  WScaling = 1
}
```

<p><img width="896" alt="The same graph as Blueprint nodes in the GetNoiseRef function of a noise Blueprint: Simplex and two Constants feed Fractal FBm, Add joins it with a Gradient, Domain Axis Scale stretches the sum and goes to the Return Node" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Noise-Text-Format/hillland-graph.png" /></p>

As an encoded string the same graph is this:

```
JADNzEw+CM3MTD4QzcxMPRgAAIA/CRUJDQAF@BC@AIEAJBg@AIA/C@DQAACAvxgAAIA/BAIAADMzMz8ECg@BCAPwwCB@EC@DQAACAQBg@Dw@CL@CBPNzMy9Gw@CU
```

The `@` characters are not corruption. FastNoise2's own base64 dialect collapses a run of three or more `A`s into `@` plus a count character, which is why a plain base64 decoder rejects these strings.

A string this plugin writes spells out **every** member of every node, including ones still at their default. The format allows omitting them and the library's own writer does, but a node's metadata default and its C++ class default do not always agree, so an omitted member can hand the reader a different node. Our strings are therefore somewhat longer than NoiseTool's, and a NoiseTool string re-exported here comes back longer than it went in. Same graph, more bytes.

> Strings written before the [FastNoise2 v1.1.1 update](FastNoise2#the-v111-update) are a different format and cannot be read at all. They are converted once by the migration, not on every load.

---

## The field menu

Everything happens on the noise field itself. Right-click the text box, or use the **▾** button at the end of the row. A noise field has two halves, a text box for the string and a picker for a noise Blueprint. On the Blueprint half the button is the only way in, because the picker handles its own mouse input.

<p><img width="436" alt="The noise fields of the Shaping group, the menu button at the end of the World Gen row marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Noise-Text-Format/noise-field.png" /></p>

<p><img width="644" alt="The field menu opened: Copy as FastNoise2 string and Copy as .fnoise text, then Paste noise, Create Noise Blueprint from clipboard and Overwrite this Blueprint from clipboard, then Turn the string into a Noise Blueprint, Bake this noise into a Height Map, Preview this noise and Clear, and Add height map" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Noise-Text-Format/field-menu.png" /></p>

### Getting a noise out

- **Copy as .fnoise text**: the readable form.
- **Copy as FastNoise2 string**: the compact form, for pasting into another field or another project.

Both work whether the field holds a string or points at a Blueprint.

### Putting a noise in

- **Paste noise (either format)**: reads the clipboard, recognises which form it is, and stores the compact one. You can also paste or type `.fnoise` text straight into the box, it is converted when you commit it. Whitespace is insignificant, so a whole graph fits on one line if you want it to.
- **Create Noise Blueprint from clipboard...**: same input, but written to a new Blueprint asset, and the field is pointed at it. A save dialog asks where to put the asset, it suggests `/Game` and the name `BP_NewNoise`.
- **Turn the string into a Noise Blueprint...**: takes what is already in the field and does the same.
- **Overwrite this Blueprint from clipboard**: replaces the graph inside the Blueprint the field points at. The asset keeps its identity, so every other field using it follows along. The package is left dirty, save it as you would any other asset edit.

### Seeing what it builds

- **Preview this noise** opens the [Noise Preview](Noise-Preview) window on this field.

**Nothing is stored before it is checked.** Whatever you paste is parsed, and the result is then handed to FastNoise itself, the same call the generator makes when it builds a world. If the library will not accept the graph you get an error and nothing is written: no half-filled field, no half-rebuilt asset.

To keep a `.fnoise` file on disk, copy the text form and save it yourself. The format is plain text and deliberately has no special file handling.

---

## Grammar

```
document := "fnoise" version binding* node
binding  := "$" name "=" node
node     := NodeName [ "{" member* "}" ] | "$" name
member   := MemberName "=" value
value    := number | ValueName | node | "$" name
```

- **Header.** Every document starts with `fnoise 1`. A different version number is rejected rather than guessed at.
- **Whitespace** is insignificant. The two-space indentation in written output exists only for reading.
- **Comments** run from `#` to end of line. They are lost on the next export.
- **Names are case-insensitive** on input. Output uses the canonical spelling: the FastNoise2 name with spaces removed, so *Weighted Strength* becomes `WeightedStrength`.

### Nodes and members

A node with no members is written bare, `Source = White`. Otherwise its members go in braces. Members come in three kinds, and the kind decides what may appear on the right of the `=`:

| Kind | Accepts | Example |
|---|---|---|
| **Source** (required input) | a node or a `$reference` | `Source = Perlin` |
| **Hybrid** (input *or* constant) | a node, or a number | `Gain = 0.5` or `Gain = Perlin` |
| **Value** (number or named choice) | a number, or a value name | `Octaves = 5`, `DistanceFunction = EuclideanSquared` |

A hybrid set to a number is the cheap case, no second noise is evaluated. Wiring a node into it instead lets the value vary across the world.

**Omitting a member is legal**, it keeps its default. The writer still emits every member explicitly, so an exported file doubles as a list of every knob the node has.

> **Do not omit `FeatureScale`.** The library defaults it to **100**, so a bare `Simplex` in a `.fnoise` file samples the world at a hundredth of its coordinates and comes out almost flat. The Blueprint node functions default the same pin to **1**, which is what the generator expects. The two routes disagree unless the file says which one it means, so write the value.

**A source left unset is an error**, not a default. A node cannot run without its input, and the exporter refuses such a graph rather than writing something that will not load.

### Per-axis members

Members that exist once per axis carry the axis as a prefix: `XScaling`, `YOffset`, `ZPoint`, `WMultiplier`. The generator samples in three dimensions, so `W` members exist in the format but have no effect on world generation.

### Shared sub-graphs

Feed one sub-graph into several places and it is **defined** once: one node, one set of parameters, fewer bytes. Each consumer still evaluates it, though. If you want the evaluation itself shared, wrap the sub-graph in `GeneratorCache`, see [Caching with Generator Cache](Blueprint-Noise-Editor#caching-with-generator-cache).

Name it with a binding and reference it by `$name`:

```
fnoise 1
$simplex1 = Simplex {
  FeatureScale = 1
}
Add {
  LHS = DomainOffset {
    Source = $simplex1
    XOffset = SeedOffset {
      Source = $simplex1
      SeedOffset = 7
    }
    YOffset = 12.5
    ZOffset = 0
    WOffset = 0
  }
  RHS = 1
}
```

A binding must be defined before it is used, which is also why a graph cannot describe a loop. The writer creates a binding for every node reached from more than one parent and names it after the node type.

### Numbers

Ordinary decimals, and exponent notation (`1e-5`) is accepted. Whole-number members reject a fractional literal rather than truncating it. Written output uses the shortest decimal that reads back as exactly the same 32-bit float, so `0.6` stays `0.6` and never becomes `0.600000024`. The rare value with no decimal spelling, an infinity or a NaN, is written as `bits(0x7F800000)`, which you can also type by hand.

---

## Bundles

Six multi-node patterns recur often enough that the parser accepts them as single pseudo-nodes. A bundle is **input shorthand only**: it expands into its primitive sub-graph the moment the text is parsed, so the encoded string, the Blueprint import, and every consumer see ordinary nodes. An export writes the primitives back out, which is deliberate, the export shows the real graph and its real cost.

Parameters you do not write take the defaults below, and a bundle with all defaults may be written bare, like any node.

| Bundle | Parameters (defaults) | Expands to |
|---|---|---|
| `SpawnMask` | `SeedOffset` (21), `Density` (0.97), `OutputMin`/`OutputMax` (∓1) | `Add(SeedOffset(White), Density)`, the sparse template-spawn mask |
| `SphereDomain` | `Radius` (900), `XCenter`/`YCenter`/`ZCenter` (0) | `Subtract(Radius, DistanceToPoint)`, a decisive spherical biome domain |
| `WarpAxisField` | `FeatureScale` (1), `SeedOffset` (1101), `Amplitude` (0.3) | `Multiply(Simplex, Amplitude)`, one axis of a biome-offset warp |
| `AirClampScale` | `Source` (required), `Floor` (0), `Scale` (50) | `Multiply(Max(Source, Floor), Scale)` |
| `TerrainBase` | `Fractal` (required), `Amplitude` (1), `XScaling`/`YScaling`/`ZScaling` (1), `GroundOffset` (0) | `Add(DomainAxisScale(Multiply(Fractal, Amplitude)), Gradient Z plane)` |
| `Normalize` | `Source` (required), `ToMin`/`ToMax` (∓1) | `Remap(Source, computed range → ToMin/ToMax)` |

`Normalize` deserves its own sentence. The source's output range is computed **analytically from its node parameters, once, while the text is parsed**, so the runtime cost is exactly the one `Remap` it expands to. The bounds are safe but not always tight, a five-octave fractal rarely reaches its theoretical amplitude sum. A graph containing a node with no range rule (a domain warp, a lookup, a `HeightMap`, any distance field) is refused loudly with the node named, never guessed at.

The same six exist as Blueprint functions under the *FastNoiseBundles* category.

<p><img width="896" alt="The six bundles SpawnMask, SphereDomain, WarpAxisField, AirClampScale, TerrainBase and Normalize, each with the chain of nodes it expands to" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Noise-Text-Format/bundles-expand.png" /></p>

---

## The node palette

The palette is FastNoise2's, plus [what our fork adds](FastNoise2#what-our-fork-adds). It is the same set the [Blueprint node functions](Blueprint-Noise-Editor#the-node-palette) expose, so anything you can build in one form you can build in the other.

Member names are deliberately not listed anywhere: they come from FastNoise2 at runtime, and an out-of-date table would be worse than none. **Export any Blueprint that uses a node and the written text names every member it has.** Misspell one and the parser lists the near matches.

### `HeightMap` is the one node the grammar had to extend

Its carrier asset is an object reference, and FastNoise2 members are float, int, or enum, with no member type that can hold one. The text form therefore writes one extra member that comes from outside the node data:

```
HeightMap {
    Interpolation = Linear
    UTiling = Repeat
    VTiling = Repeat
    WTiling = ClampEdge
    BorderValue = 0
    HeightMapAsset = "/Game/HeightMaps/HM_Island"
}
```

<p><img width="411" alt="The HeightMap node in a noise Blueprint with a Height Map asset picked on its Map pin, the reference the text form writes as HeightMapAsset" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Noise-Text-Format/height-map-node.png" /></p>

`HeightMapAsset` is quoted because a path carries slashes and dots the token grammar would otherwise take apart. It is written even when empty, so a graph exported with no map assigned reads back as one with no map assigned.

**The encoded string cannot carry it.** A `HeightMap` graph encoded to base64 keeps its tiling and its filtering and loses which map it reads, so the noise fields refuse such a string outright and point at *Create Noise Blueprint* instead. That is why a graph using this node is stored as a Blueprint and nothing else. Pasting a `.fnoise` that names a map the project does not have still produces a Blueprint, it saves, it just will not start a world until the pin is filled.

---

## What the format does not carry

A `.fnoise` file describes the **shape** of a noise field, not how the world samples it. These live on the ChunkWorld actor and the WorldGen definition, deliberately outside the graph:

- **Seed**: an actor property passed at sample time. The same graph with a different seed is a different world, not a different file. Use the `SeedOffset` node when you need two fields in one graph to be uncorrelated.
- **Frequency and scale**: the generator samples on block indices, pre-multiplied by `0.0001 × BlockSize × NoiseScale` before the graph sees them, where `BlockSize` belongs to the LOD layer being built. [Noise Scale](WorldGen-Config-Window#shaping) on the WorldGen definition therefore sets the overall feature size. Inside the graph, use `DomainScale` for relative adjustments.
- **Which slot the graph fills**: Domain, Dual Switch, Gen A / Gen B, World Gen, Noise Filter, or Spawn Noise. Each slot reads the same output differently, see [Biome Configurations](Biome-Configurations).

---

## Diagnostics

Every failure names the line and, where it can, what you probably meant:

```
line 4: unknown node 'Simplexx' — did you mean Simplex, SuperSimplex?
line 7: node 'FractalFBm' has no member 'Octave' — did you mean octaves?
line 9: 'LHS' of 'Add' needs a node, not a number
line 3: '$base' is used before it is defined
```

A name that the FastNoise2 v1 update retired gets its own message rather than a spelling suggestion, because the file is not misspelled, it is old:

```
line 2: 'OpenSimplex2' was removed by the FastNoise2 update; it is now Simplex.
This file was written before the update — re-export it from the noise asset
instead of editing it by hand.
```

The names that produce it are `PositionOutput`, `OpenSimplex2`, `OpenSimplex2S`, `DomainWarpFractalIndependant`, `FractalPingPong` and `FractalPingPongEx`.

**Nothing is ever silently repaired.** A file that does not parse produces no Blueprint, and a Blueprint that cannot be converted shows the diagnostics instead of an empty string.

---

## Round-trip guarantees

- **Blueprint, text, Blueprint** reproduces the graph exactly. The importer runs the Blueprint it just generated and compares the graph it builds against the input, node by node and value by value. A mismatch fails the import.
- **String, text, string** is byte-identical for a string this plugin wrote. A string from NoiseTool, which omits members left at their default, comes back with every member spelled out.
- **Not preserved**: comments, whitespace, member order, and binding names, all normalised on export. Blueprint node positions are regenerated from graph depth, so an imported Blueprint is laid out tidily but not the way a human would have arranged it.
- **Sharing is not preserved, and does not need to be.** Write the same sub-graph out twice and the import merges it into one shared node, because two identical pure noise nodes compute the same values. Binding it with `$` is still the better way to write it: it says the sharing out loud, and the graph is one node smaller.

---

## Where to go next

- **Building the graph visually**: [Blueprint Noise Editor](Blueprint-Noise-Editor), the node palette and how a Blueprint graph is assembled.
- **Watching what a graph builds while you edit it**: [Noise Preview](Noise-Preview).
- **The library behind the palette**: [FastNoise2](FastNoise2), including what changed in the v1.1.1 update.
- **Freezing a graph into a fixed field**: [Height Maps](Height-Maps).
- **Where each slot reads the output differently**: [Biome Configurations](Biome-Configurations) and [WorldGen Config Window](WorldGen-Config-Window).
