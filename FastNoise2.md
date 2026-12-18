# FastNoise2

The World Generator gets its noise from [FastNoise2](https://github.com/Auburn/FastNoise2), one of the fastest noise frameworks built for CPUs. FastNoise2 takes advantage of the SIMD instruction set on modern processors, which makes it efficient enough to run inside a real-time chunk generator without dominating frame time. We use a [modified fork](https://github.com/EnginFirestorm/FastNoise2) so the plugin can integrate it directly with our chunk generation pipeline, and so we can add nodes of our own.

If you find the framework useful, the upstream repository is worth a star.

## How the plugin uses FastNoise2

Every noise setting in the plugin accepts the same graph in three interchangeable forms:

- A **noise Blueprint**, built visually inside Unreal with the [Blueprint Noise Editor](Blueprint-Noise-Editor). This is the only form that can hold an asset reference, so a graph that reads a [Height Map](Height-Maps) has to be a Blueprint.
- A **FastNoise2 encoded string**, the compact form, also what the external [FastNoise2 NoiseTool](https://github.com/Auburn/FastNoise2/releases) produces.
- **`.fnoise` text**, the readable form. See [Noise Text Format](Noise-Text-Format) for the grammar and for the conversion menu that moves a graph between all three.

Whichever path you pick, the result feeds the same evaluator at generation time. Every noise slot in the plugin (biome domain, biome generators, world-level shaping noise, ocean offsets, biome instruction overrides, template spawn fields) takes either the string or a Blueprint, so you can mix and match: pasted strings for quick experiments, Blueprint graphs for anything you want to iterate on visually.

<p><img width="896" alt="Noise Blueprint, FastNoise2 string and .fnoise text as three forms of one graph, with the field menu entries that turn each form into another" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/FastNoise2/three-forms.png" /></p>

To see what a graph builds before you wire it into a world, open the [Noise Preview](Noise-Preview) window.

---

## The v1.1.1 update

The plugin moved from FastNoise2 v0.10 to **v1.1.1**. That is a library rewrite, not a patch: node names changed, several nodes behave differently, and the **encoded string format changed entirely**. A string written before the update cannot be read by the new library at all.

Everything you already built is carried across, and none of it is converted twice.

### What happens to your project

- **Noise Blueprints travel automatically.** They are rebuilt from what the compiled graph produces, so opening the project is enough. The renamed nodes below arrive under their new names.
- **Encoded strings are converted once**, not on every load. The editor checks your project on the first start after the update and offers to do it, naming how many assets are affected. **Back up your project or put it under source control before you say yes**, because the conversion rewrites those assets and saves them.
- **Declining is not the end of the road.** The offer stops appearing, and the same run stays one menu entry away under **Window, Porism Tools, Convert old noise content**. Until it is run, worlds built from that content will not generate correctly.
- **For a build machine** there is a commandlet: `-run=PorismNoiseMigration`, with `-DryRun` to report without changing anything and `-NoSave` to convert in memory only.
- **The conversion is self-healing.** Running it twice does not double up. A graph it cannot read back is left alone with the original untouched, and it says which asset and which node stopped it.

<p><img width="300" alt="The Window menu of the editor with Convert old noise content marked in the Porism Tools section" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/FastNoise2/menu-convert.png" /></p>

### Nodes that were renamed

| Before | Now |
|---|---|
| Position Output | **Gradient** |
| OpenSimplex2 | **Simplex** (its closest surviving relative) |
| OpenSimplex2S | **SuperSimplex** |
| FractalPingPong | **PingPong** feeding a plain **FractalFBm** (the upstream split, so a migrated graph shows two nodes where it had one) |
| Domain Warp Fractal Independant | **DomainWarpFractalIndependent** (spelling) |
| Warp Frequency *(on Domain Warp Gradient)* | Still **Warp Frequency** on the Blueprint node. The node behind it, and with it the [.fnoise text](Noise-Text-Format), takes **Feature Scale**, which is its reciprocal |

The older guide pages, [A Guide about Noise Modification](A-Guide-about-Noise-Modification) and [A Guide about Biome Generation](A-Guide-about-Biome-Generation), still show the old names in their screenshots. The names aside, a few nodes also behave differently now, see the list below. The guides carry a note where that matters.

<p><img width="896" alt="The nodes of the right column as the Blueprint Noise Editor shows them today: Gradient, Simplex, Super Simplex, Ping Pong, Fractal FBm and Domain Warp Fractal Independent" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/FastNoise2/renamed-nodes-today.png" /></p>

### Where the field itself changed

Some of these the conversion compensates for, some it cannot, and it tells you which in the Output Log when it converts an affected graph.

- **Simplex was reworked upstream**, so the same graph produces different values. There is no compensation for that, it is a different noise.
- **Checkerboard's polarity was inverted.** Compensated: the migrated node carries a swapped output range, so its cells stay where they were.
- **SineWave's peaks now reach exactly ±1** where they used to stop just short, so the wave is about 0.2% taller.
- **Fractals no longer normalise their own amplitude.** Compensated: a migrated fractal carries a `Multiply` that restores the old level.
- **A domain warp's fractal amplitude cannot be compensated the same way**, so `DomainWarpFractalProgressive` warps more strongly than it did.
- **Fade gained a range and an interpolation mode.** Worth a look at any blend that used it.
- **CellularDistance now remaps its output.** Compensated: migrated nodes carry the range that keeps them returning raw distances. A CellularDistance node you place fresh in a Blueprint returns raw distances as well, as long as its **Use Raw Distances** pin stays on, which is the default.

### Output ranges are now yours to set

Nine generator nodes gained **Output Min** and **Output Max** pins: Checkerboard, SineWave, White, Value, Perlin, Simplex, SuperSimplex, CellularValue and CellularDistance. The defaults reproduce the output the node had before the update, so nothing changes unless you touch them, but any range is now expressible directly instead of through a `Remap` behind the node.

---

## What our fork adds

Fifteen nodes on top of upstream FastNoise2, plus the `HeightMap` node. They are registered at the end of the wire-format list, so every encoded string written for the stock library keeps its meaning.

| Node | What it is for |
|---|---|
| **FractalBillow** | The puffy counterpart to Ridged, for clouds and rounded rock. |
| **FractalFBmNormalized** | FBm divided by its summed octave amplitude, so the output range stays put however many octaves you stack. |
| **FractalHybridMulti** | Musgrave-style hybrid multifractal: flat areas stay flat, rough areas get rougher. |
| **FractalErosion** | Swiss-turbulence erosion via finite differences, source-generic. Makes a fractal look weathered rather than merely bumpy. |
| **BiasGain** | The classic bias/gain pair, to push a field toward its extremes or toward its middle. |
| **Threshold** | Hard cut to one of two values at a boundary, for masks that must not blend. |
| **Clamp** | Hold the output inside a min/max. |
| **ScaleBias** | Multiply then add, the cheap form of a `Remap`. |
| **Curve** | An 8-point response curve, for reshaping a field by hand when no formula fits. |
| **Slope** | The local gradient magnitude of a field, which is what you filter on when something should only appear on flat ground or only on cliffs. |
| **Spheres**, **Cylinders** | Repeating shells and tubes on a grid, without the Voronoi cost of a cellular node. |
| **BoxDomain** | Per-axis Lo/Hi planes as one node, replacing a chain of `Min` over several `Gradient` nodes. |
| **CellularValueSimple**, **CellularDistanceSimple** | The full cellular kernels locked to their cheapest configuration. Bit-identical to the full nodes at those defaults and measured 1.5× faster over a 64³ volume, so reach for these first in per-voxel slots. |
| **HeightMap** | Reads a baked [Height Map](Height-Maps) asset instead of computing a field. |

<p><img width="896" alt="Cuts through nine of the nodes our fork adds: FractalBillow, FractalFBmNormalized, FractalHybridMulti, FractalErosion, Threshold, BiasGain, Slope, Spheres and BoxDomain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/FastNoise2/fork-nodes.jpg" /></p>

On top of the nodes, the `.fnoise` parser accepts six **bundles**, shorthand that expands into recurring multi-node patterns while it reads. See [Noise Text Format, Bundles](Noise-Text-Format#bundles).

---

## Where to go next

- **Hands-on noise authoring inside Unreal**: [Blueprint Noise Editor](Blueprint-Noise-Editor).
- **Moving a graph between text, string, and Blueprint**: [Noise Text Format](Noise-Text-Format).
- **Seeing what a graph builds**: [Noise Preview](Noise-Preview).
- **Baking a graph into a fixed field**: [Height Maps](Height-Maps).
- **Concrete noise recipes for terrain**: [A Guide about Noise Modification](A-Guide-about-Noise-Modification).
- **Building biomes on top of noise**: [A Guide about Biome Generation](A-Guide-about-Biome-Generation).
- **Where noise plugs into the generator**: [Biome Configurations, Domain noise](Biome-Configurations#where-the-biome-lives-domain-noise) and [WorldGen Config Window, Shaping group](WorldGen-Config-Window#shaping) for global noise.
