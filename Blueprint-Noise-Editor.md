# Blueprint Noise Editor

An integrated noise editor that lives inside Blueprint itself, and is fully available at runtime in the packaged build, not just in the editor.

With this, you can easily change the noise parameters and then start the generator. You can even allow players to have some degree of control over the world creation, because the same Blueprint graphs that build your noise drive generation in the shipping game.

![Noise](https://github.com/user-attachments/assets/96065f3c-c005-44be-aeaa-becefd128e68)

Under the hood, the editor is implemented as a Blueprint-scriptable class, `UFastNoiseEditor`, that wraps [FastNoise2](https://github.com/Auburn/FastNoise2/wiki). You subclass it in a Blueprint and override the `GetNoiseRef` event to return the final noise graph you want to use. The nodes available inside that Blueprint are Blueprint-Pure functions that mirror the FastNoise2 node palette, plus a handful of extras. Their behavior is identical to the FastNoise2 originals, if you already know that editor, there is nothing new to learn about what the nodes *do*.

![Nodes](https://github.com/user-attachments/assets/8862d46a-f645-47d8-aaf5-01f7c9964c1c)

---

## How the editor works

- Create a Blueprint class derived from `UFastNoiseEditor`.
- Inside that Blueprint, call the exposed Blueprint-Pure functions (listed below) to assemble a FastNoise node graph. Each function returns an `FNodeLink`.
- In the overridden `GetNoiseRef` event, return the `FNodeLink` that represents the **root** of your graph.
- Assign that Blueprint class to the appropriate `*BP` field on a biome, instruction, or template entry (see [How it integrates](#how-it-integrates) below).

A quick note on pin types before we go further: nodes use Floats and Int64s as their inputs and outputs.

Floats are actual numbers. **Int64s are more like references and pointers** rather than numbers in the traditional sense, they represent an `FNodeLink`, which is a **reference to a FastNoise node**. You can feed the same Int64 output into several downstream functions to form a DAG (directed acyclic graph), where one expensive generator is shared by multiple consumers. So: only ever wire Noise Nodes via Int64 inputs (as in the example).

Disregarding this rule (connecting a non-noise value into an Int64 input) would definitely cause the generator to crash!

![Error](https://github.com/user-attachments/assets/59a03589-18d6-4d68-8990-0099dda0f306)

To go into testing, this can be easily done with the help of [Gen Only Test](Debug-Tools#gen-only-test).

<img width="1000" alt="GenOnlyTest" src="https://github.com/user-attachments/assets/6516b164-b312-4176-80d3-1bc58499af83" />

Here's an important note: All specified float numbers typically refer to 10,000 Unreal units, which equates to 100 blocks under normal circumstances, as long as you don't intentionally distort the scaling.
For example, here we have a Domain Noise with a radius of 3,000 blocks and the center point at X -2100, Y 2100, Z 0 below.

![Domain](https://github.com/user-attachments/assets/0335e78c-c98d-4efd-939b-32bec73cc910)

As for the difference between Domain and other Noise. As it can be seen in the examples, Domains usually face inwards. Meaning, everything empty can be regarded as where the connected Biome will be generated.

Further examples for the editor can be found here.

<img width="1000" alt="FurtherExamples" src="https://github.com/user-attachments/assets/52a2d975-d7f3-45fc-9956-89d2b6b93b43" />

---

## The node palette

There are **97 Blueprint-Pure functions** exposed by `UFastNoiseEditor`, grouped into the seven categories below. Every one returns an `FNodeLink`. The inputs are a mix of `FNodeLink` (for chaining noise), `float` / `FVector` (for numeric parameters), and a few enums.

> **The palette grew and several nodes were renamed with the FastNoise2 v1.1.1 update.** *Position Output* is now **Gradient**, *OpenSimplex2* became **Simplex** and *OpenSimplex2S* became **SuperSimplex**, and *FractalPingPong* was split into a **PingPong** modifier feeding a plain **FractalFBm**. Existing content is carried across automatically, see [FastNoise2, the v1.1.1 update](FastNoise2#the-v111-update). The older guide pages still show the old names in their screenshots.

**Three flavours of the same node.** Many nodes take a member that can be either a constant or another graph. Where that is the case you get up to three functions with the same stem:

| Suffix | What the member takes | Example |
|---|---|---|
| *(none)* | Another node, always | `MaxSmooth(lhs, rhs, smoothness)` |
| **Float** | A plain constant | `MaxSmoothFloat(lhs, rhs, 0.5)` |
| **Ex** | Both, a node pin *and* a fallback value used when the pin is left empty | `MaxSmoothEx(lhs, rhs, rhsValue, smoothness, smoothnessValue)` |

Reach for the plain or **Float** variant while building. **Ex** is what a graph converted from [`.fnoise` text](Noise-Text-Format) or from an encoded string comes back as, because that is the only form that can represent either choice.

### Basic generators (10)

Entry-point nodes that do not take any noise input, they synthesize a field from coordinates alone. Use one of these at the start of every graph.

- **Gradient**: outputs the raw coordinate along a chosen axis, with a per-axis multiplier and offset. The workhorse for a ground plane. The offset is applied before the multiplier, so an offset on an axis whose multiplier is 0 has no effect, see [Position Output](A-Guide-about-Noise-Modification#position-output) in the guide (the node is called *Gradient* now, everything the section says about it still holds).
- **Constant**: a fixed value. Useful as a placeholder while you wire things up and as a safe fallback return.
- **Checkerboard**: alternating pattern, size controllable. Handy for debugging axis alignment.
- **SineWave**: periodic wave along an axis.
- **White**: pure white noise.
- **DistanceToPoint**: distance from the sampled position to a world-space anchor. Builds spheres, islands, falloffs. On the Euclidean function the anchor position itself currently produces a solid block column, see [Known bugs and solutions](Known-bug-and-solutions#solid-block-column-at-a-distance-to-point-anchor).
- **Spheres**, **Cylinders**: repeating shells and tubes on a grid, without the Voronoi cost of a cellular node.
- **BoxDomain**: per-axis Lo/Hi planes as one node, the cheap way to fence a region in. Replaces a chain of `Min` over several `Gradient` nodes.
- **HeightMap**: reads a baked [Height Map](Height-Maps) asset. The one node whose data comes from an asset rather than from its own parameters, and the reason a graph that uses it has to be a Blueprint rather than an encoded string.

### Coherent noise (12)

The classic named noise functions. All are smooth, gradient-friendly, and tileable at native frequency. Pick one based on the look you want:

- **Simplex**: the default choice for natural-looking terrain and the cheapest of the gradient noises in 3D.
- **SuperSimplex**: a smoother variant with lower directional bias.
- **Perlin**: classic Perlin noise.
- **Value**: value (interpolated lattice) noise. Cheaper, slightly blockier look.
- **CellularValue** / **CellularValueEx**: per-cell constant value (Voronoi).
- **CellularDistance** / **CellularDistanceEx**: Voronoi distance-to-cell field.
- **CellularLookup** / **CellularLookupEx**: returns the value of another noise sampled at the Voronoi cell center.
- **CellularValueSimple**, **CellularDistanceSimple**: the same cellular kernels locked to their cheapest configuration. Bit-identical to the full nodes at those defaults and measurably faster, so reach for these first in per-voxel slots like a *Noise Filter*.

Every one of these carries **Output Min** and **Output Max** pins. The defaults reproduce the range the node has always had, so leaving them alone changes nothing, but any range is now expressible without a `Remap` behind the node.

### Fractals (8)

Octave-accumulation wrappers. Feed a coherent noise node into a fractal node to build terrain-scale features out of small-scale noise.

- **FractalFBm** / **FractalFBmEx**: Fractal Brownian Motion. Classic "terrain" look.
- **FractalFBmNormalized**: the same, divided by its summed octave amplitude, so the output range stays put however many octaves you stack.
- **FractalRidged** / **FractalRidgedEx**: inverted-absolute fractal. Produces mountain ridges, canyons.
- **FractalBillow**: the puffy counterpart to Ridged, for clouds and rounded rock.
- **FractalHybridMulti**: Musgrave-style hybrid multifractal, where amplitude follows the previous octave, so flat areas stay flat and rough areas get rougher.
- **FractalErosion**: swiss-turbulence erosion via finite differences, source-generic. The one that makes a fractal look weathered rather than merely bumpy.

Ping-pong terrain is now built as **PingPong** (a modifier, see below) feeding a plain **FractalFBm**.

### Domain warping (8)

Perturb the input coordinate with a noise vector before sampling. Use to break up the too-regular look of pure coherent noise.

- **DomainWarpGradient** / **DomainWarpGradientEx**
- **DomainWarpSimplex** / **DomainWarpSimplexEx**
- **DomainWarpSuperSimplex** / **DomainWarpSuperSimplexEx**
- **DomainWarpFractalProgressive**, **DomainWarpFractalIndependent**: wrap a warp so it applies across octaves, progressively (each octave warps the already-warped coordinate) or independently.

### Blend operations (30)

Combine two noise sources, or a noise source and a scalar.

- **Add**, **AddFloat**, **Subtract**, **SubtractEx**, **SubtractFloat**
- **Multiply**, **MultiplyFloat**, **Divide**, **DivideEx**, **DivideFloat**
- **Modulus**, **ModulusEx**, **ModulusFloat**
- **Fade**, **FadeFloat** (smoothstep blend)
- **Min**, **MinFloat**, **MinSmooth**, **MinSmoothEx**, **MinSmoothFloat** (continuous soft-min)
- **Max**, **MaxFloat**, **MaxSmooth**, **MaxSmoothEx**, **MaxSmoothFloat** (continuous soft-max)
- **PowFloat**, **PowFloatEx**, **PowFloatFloat**, **PowInt**
- **Threshold**: hard cut to one of two values at a boundary, for masks that must not blend.

Use **MaxSmooth / MinSmooth** rather than hard Max / Min whenever you need gradients to stay continuous across the boundary (avoids hard creases in terrain).

### Modifiers (23)

Transforms that operate on a noise node. Chain several modifiers together to reshape, rescale, or dimension-swap a graph.

- **DomainScale**, **DomainAxisScale**, **DomainOffset** / **DomainOffsetEx**, **DomainRotate**, **DomainRotatePlane**: reshape the sample coordinate, uniformly, per axis, by translation, or by rotation.
- **AddDimension** / **AddDimensionEx**: lift a 2D noise into 3D by duplicating along an axis. **RemoveDimension**: collapse a 3D graph down to 2D.
- **SeedOffset**: shift the seed used by the sub-graph (quick way to get uncorrelated variations of the same setup).
- **GeneratorCache**: memoize a sub-graph so multiple downstream consumers do not each re-evaluate it. See [Caching with Generator Cache](#caching-with-generator-cache) below.
- **Remap**: map a value range `[fromMin, fromMax]` to `[toMin, toMax]`. **ScaleBias**: the cheaper multiply-then-add form of the same idea.
- **Clamp**: hold the output inside a min/max. **Abs**, **SignedSquareRoot**: sign-preserving magnitude reshaping.
- **Terrace**: quantize to discrete steps with controllable smoothness. Great for stepped terrain and plateaus.
- **Curve**: an 8-point response curve, for reshaping a field by hand when no formula fits.
- **BiasGain**: the classic bias/gain pair, to push a field toward its extremes or toward its middle.
- **Slope**: the local gradient magnitude of a field, which is what you filter on when something should only appear on flat ground or only on cliffs.
- **PingPong** / **PingPongEx**: triangle-wave folding. Feed a fractal with this to get the old *FractalPingPong* look.
- **ConvertRGBA8**: pack the field into an 8-bit RGBA representation.

### Bundles (6)

Bundles are **authoring shorthand**: each one builds a fixed sub-graph out of the primitives above, so you get a recurring pattern as one node instead of five. They are one-way, an export writes the primitives back out, which is intended. The same six exist in [`.fnoise` text](Noise-Text-Format#bundles).

- **TerrainBase**: a ground plane with a fractal displacing it, the opening of most terrain graphs.
- **SpawnMask**: the mask shape a template *Spawn Noise* or an instruction *Noise Filter* wants.
- **SphereDomain**: a spherical biome domain.
- **WarpAxisField**: an axis-aligned warp field for biome offsets.
- **AirClampScale**: clamps and rescales the air side of a field.
- **Normalize**: computes its source's output range analytically (by interval arithmetic over the whole sub-graph) and expands to a single `Remap` onto the range you asked for. The reliable way to get a known range out of something whose range you would otherwise have to guess.

---

## Input/output conventions

- **`FNodeLink`**: a reference-style struct wrapping an `FNode*`. Think of it as the "wire" between noise nodes. Feeding the same `FNodeLink` into several downstream functions creates a **DAG**: the upstream node is evaluated once and re-used.
- **`float`**: a numeric parameter (scale, frequency, amplitude, offset).
- **`FVector`**: a 3D parameter (offsets, scale axes, anchor points).
- **Enums** used by various nodes:
  - `FastNoiseDistanceFunction`: `Euclidean`, `EuclideanSquared`, `Manhattan`, `Hybrid`, `MaxAxis`.
  - `FastNoiseReturnType`: `Index0`, `Index0Add1`, `Sub1`, `Mul1`, `Div1`.
  - `FastNoiseDim`: `X`, `Y`, `Z`, `W` (used by `AddDimension` / `RemoveDimension` and axis-specific modifiers).

Int64 pins you see in the graph correspond internally to `FNodeLink` handles. Only ever wire Int64 outputs to Int64 inputs, never cast from an arbitrary integer.

---

## How it integrates

Every place in the plugin that accepts a noise field exposes a **`*BP` property** where you can assign your `UFastNoiseEditor` Blueprint subclass. The plugin instantiates that class at generation time and pulls the graph from `GetNoiseRef`.

The integration points:

- **Global fields on the [World Section](WorldGen-Config-Window#1-world-section):**
  - *World Biome Offset X/Y/Z BP*, per-axis biome offset fields for warping biome boundaries (see [Cross-biome smoothing](Biome-Configurations#cross-biome-smoothing-world-biome-offset)).
  - *World Gen BP*, the global cross-biome shaping noise on the [Shaping group](WorldGen-Config-Window#shaping).
  - *Gen Only Test BP*, the debug field that replaces all noise with this single graph for testing, see [Debug Tools, Gen Only Test](Debug-Tools#gen-only-test).
- **Per-biome fields** in the [Biome Combined Panel](Biome-Configurations#authoring-biomes):
  - *Domain BP*, biome-domain noise (the inward-facing "where does this biome live" field).
  - *Dual Switch BP*, secondary generator switch noise.
  - *Gen A BP*, *Gen B BP*, the two primary terrain-generation noises per biome.
- **Biome instructions**: each instruction has a *Bubble Gen BP* field used as a per-instruction noise override for material / mesh placement inside a biome.
- **Biome templates**: each template entry has a *Spawn Noise BP* field, the spawn-probability field for individual template entries within a biome.

### Runtime flow

When generation starts, for each of those `*BP` fields the plugin:

1. Instantiates the Blueprint class (for example `BubbleGenRun` from `BubbleGenBP`).
2. Calls `GetNoiseRef()` on it to obtain the `FNodeLink`.
3. Extracts the compiled FastNoise2 SmartNode from the link.
4. Evaluates the graph per voxel as needed during chunk generation (density, material, spawn probability, offset, etc.).

Because everything is a Blueprint class, these graphs are **live at runtime in packaged builds**: which is how you expose noise parameters to the player for procedurally re-generated worlds. Hook the BP's public variables to a UI, call `StartGenerator`, and the player's choices propagate.

---

## Caching with Generator Cache

If the same sub-graph is referenced by multiple downstream consumers, FastNoise2 will normally evaluate it once per consumer per sample. For expensive sub-graphs (fractals stacked on top of cellular noise, heavy domain warps, and so on) this can be a significant performance hit.

Wrap the shared output in a `GeneratorCache()` node and FastNoise2 will memoize the evaluation: one computation, shared across every reader. Good candidates:

- A "base terrain height" field that is sampled by both the density function and several biome checks.
- An expensive Voronoi lookup that feeds both the material selector and the spawn field.

Do not blanket-cache everything, caching cheap sub-graphs adds more overhead than it removes.

---

## Common pitfalls

And now to some minor inconveniences, which one may encounter right now. The first two are historical warnings preserved from earlier releases, the rest are general pitfalls of building noise graphs.

- **Empty graph.** Starting the generator without giving an input in the noise-editor of a used biome will result in a crash. Make sure everything is tidied up and connected as it should be, **especially the return node**. If you need a safe placeholder, return `Constant(0)` rather than leaving `GetNoiseRef` empty.

- **Bright-green (light-green) inputs.** Be aware of the colors of the nodes! Editing a bright-green input in the field may result in a crash. If you want to change a light-green input, use a constant. Then connect the constant with the light-green node, as in the examples.

- **Returning a null `FNodeLink`.** Any path through your BP that ends up returning an `FNodeLink` whose inner `FNode*` is null will segfault at evaluation time. Always return at least `Constant(0)` from `GetNoiseRef`.

- **Circular references.** FastNoise2 assumes a **directed acyclic graph**. Do not feed a node's output back into one of its own ancestors, you will get an infinite loop at evaluation time.

- **Blueprint garbage-collected during generation.** The plugin holds a strong reference to the runtime instance during a generation pass, but do not manually destroy your BP instance while generation is in flight, dangling pointers in the graph will crash.

- **Excessive graph complexity.** A graph with thousands of layered nodes evaluated per voxel can produce severe stalls, because every voxel re-walks the graph. Profile with [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) and cache hot sub-graphs with `GeneratorCache()` before expanding further.

- **Float precision at large coordinates.** At very large world offsets (beyond roughly 10,000 Unreal units in one axis) single-precision floats start dropping resolution and noise patterns can visibly degrade. Normalize upstream with `DomainScale()` so the graph effectively samples in the `[-1000, 1000]` range regardless of where in the world you are.

- **Null inputs to blend ops.** `Add`, `Multiply`, and the other blend nodes do not validate their inputs at Blueprint compile time, wiring a null `FNodeLink` into one will crash during evaluation. Always chain blend ops from an actual generator node.

A further, hands-on walk-through of shaping graphs for specific terrain effects lives in [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification).

---

## Where to go next

- **Hands-on noise authoring**: [A Guide about Noise Modification](A-Guide-about-Noise-Modification), concrete recipes for terrain effects.
- **Building biomes with these noises**: [A Guide about Biome Generation](A-Guide-about-Biome-Generation).
- **Where the noises plug in globally**: [WorldGen Config Window, Shaping group](WorldGen-Config-Window#shaping), with cross-biome World Gen and the Gen Only Test debug field.
- **Per-biome noise fields**: [Biome Configurations](Biome-Configurations), domain, dual switch, gen A and B, instruction noise (Bubble Gen), spawn noise.
