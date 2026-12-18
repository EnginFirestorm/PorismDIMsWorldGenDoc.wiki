# Advanced Modifications

> This is the third part of [A Guide about Noise Modification](A-Guide-about-Noise-Modification). The first part introduces the noise types, the CamCube example and the basic generators, the second part covers the [simple modifications](A-Guide-about-Simple-Noise-Modification). The [note on node names](A-Guide-about-Noise-Modification#about) from the first part applies to the pictures here as well.

After the [simple modifications](A-Guide-about-Simple-Noise-Modification), we now go deeper into more advanced manipulations.

## Cellular Nodes
We start with the three Cellular Nodes. So far we used Cellular Value and its distance type. Now we continue with its other parameters and with the two other Cellular Nodes.

### Value Functions
As mentioned before in the chapter [Noise](A-Guide-about-Noise-Modification#worley-noise), Worley (Cellular) Noise uses one of the different value functions to alter the final output. While the Cellular Value Node doesn't expose a built-in setting to switch between different value functions (like F1, F2 - F1, etc.), you can approximate them using the Value Index input. You can combine multiple Value Index outputs using math nodes to replicate known cellular functions.

value = F1  
value = F2 - F1  
value = min(F1,F2,F3)  
value = 0.5 * (F1 + F2)

But first, what exactly is the Value Index? It selects the n-th nearest point: 0 is the default and the nearest, 1 is the second nearest and 2 the third. So if 0 stands for F1, 1 for F2 and 2 for F3, we can build our own value function out of several Nodes.

<p><img width="800" alt="ValueFunctions" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/value-functions.png" /></p>

### Jitter Modifier
With that we can use everything the normal Cellular Noise offers, and can look at a factor we will see more often from now on: the Jitter Modifier. Its default is 1, and it stands for the random offset applied to the point of a cell.

The [Worley Noise](A-Guide-about-Noise-Modification#worley-noise) example explained how a Voronoi diagram works. To create one, points must first be placed in a space. Afterward, those points grow with a set distance function and form the Voronoi output.
The Cellular Value Node does nearly the same, with one difference, which we can see in the FastNoise2 NoiseTool when the Jitter Modifier is set to 0.

<p>
<img align="top" width="300" alt="CellValue0Jitter" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/cell-value0-jitter.png" />
<img align="top" width="330" alt="Screenshot_0Jitter" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-jitter.png" />
</p>

As can clearly be seen, without a random offset a perfect grid is generated. So while the points of the plain Voronoi example were placed randomly, here they are first placed on a grid and afterward moved by a random offset, the Jitter Modifier. The default of 1 can be regarded as a maximum offset of 0.5 on every axis. Since every grid cell is only 1 unit wide, the point can then reach every location in its cell. Lowering the Modifier lowers the random offset, and raising it moves the points farther away.

<p>
<img align="top" width="300" alt="CellValue5Jitter" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/cell-value5-jitter.png" />
<img align="top" width="330" alt="Screenshot_5Jitter0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-5-jitter0.png" />
</p>

Naturally, it is recommended not to go above 1, since the grid unit is only 1. Higher values can generate artifacts, which show up as a weird combination of a visible grid and other structures.

### Cellular Distance
Moving on from the Cellular Value Node to the Cellular Distance Node. The major difference between the two: Cellular Value can be considered a Voronoi diagram, since it outputs the value of the nearest point, while Cellular Distance outputs the distance to the nearest point, which results in a grayscale texture. The Worley Noise value functions shown earlier are examples of that.

<p>
<img align="top" width="300" alt="CellDist0-1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/cell-dist0-1.png" />
<img align="top" width="330" alt="Screenshot_CellDist0-10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-cell-dist0-10.png" />
</p>

For everyone struggling to generate anything with that Node: outputs like the following won't generate anything without extra modifiers. As stated for [max and min](A-Guide-about-Simple-Noise-Modification#max--min), the brighter the texture, the more likely it is air. So if even the darkest gray of such a texture counts as air, no block is generated. That is why another subtract Node is required. In the example of the Plugin, a subtract Node with Float 1 was applied.

<p>
<img align="top" width="300" alt="CellDist0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/cell-dist0.png" />
<img align="top" width="330" alt="Screenshot_CellDist0Sub1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-cell-dist0-sub1.png" />
</p>

With that in mind, we have three other inputs: Distance Index 0, Distance Index 1 and Return Type. Distance Index 0 and Distance Index 1 each pick the distance to the n-th nearest point, where again a value of 0 means the nearest point and 1 the second nearest. Return Type can be set to output just Distance Index 0, or a simple combination of Distance Index 0 with Distance Index 1: addition, subtraction, multiplication or division.

### Cellular Lookup
And lastly, Cellular Lookup. Unlike the other Cellular Nodes, the Cellular Lookup Node doesn't directly generate noise. Instead, it creates an internal Voronoi diagram. How it works is quite simple. It again uses the Jitter Modifier to make a Voronoi diagram. Then it takes one sample of the input Noise for each cell region and fills the whole region with that sample.

> The **Lookup Frequency** pin that the pictures below show is gone from the current node. To get the same effect, scale the lookup graph itself by feeding it through a **DomainScale** node before it goes into Cellular Lookup. A DomainScale with the old frequency value gives the same result, and the old default was 0.1.

<p>
<img align="top" width="300" alt="SimplexLookUp0,1f" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/simplex-look-up0-1f.png" />
<img align="top" width="330" alt="Screenshot_SimplexLookUp0,1f0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-simplex-look-up0-1f0.png" />
</p>

Now to the Lookup Frequency. To best explain it, please look at the following images, which show it going from 0.12 to 0.18 in steps of 0.02.

<p>
<img align="top" width="150" alt="LookUp0,12f" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/look-up0-12f.png" />
<img align="top" width="150" alt="LookUp0,14" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/look-up0-14.png" />
<img align="top" width="150" alt="LookUp0,16" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/look-up0-16.png" />
<img align="top" width="150" alt="LookUp0,18" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/look-up0-18.png" />
</p>

As can be seen, the higher the frequency, the less smooth it becomes. At a frequency of 1, for example, it can already be considered random.

<p>
<img align="top" width="300" alt="SimplexLookUp1f" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/simplex-look-up1f.png" />
<img align="top" width="330" alt="Screenshot_SimplexLookUp1f0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-simplex-look-up1f0.png" />
</p>

## Fractal
In this section, we’ll look at three types of fractal modifiers: FBm, Ridged, and Ping Pong. While they share most of the same control parameters, they differ significantly in how they process the input noise. Because of that, I will first go into more detail about the shared features and factors, and afterward showcase the differences in more detail.

> Since the FastNoise2 v1.1.1 update Ping Pong is no longer a fractal type but a modifier node of its own, **Ping Pong** with the pin *Ping Pong Strength*. Feed its output into the *Source* of a Fractal FBm to get the look shown below.

### Shared Features
We begin with the main point of such a fractal. Fractals work by layering multiple iterations of the input noise, often referred to as octaves, each with changing frequency and amplitude. 

The four major factors they all share do mostly the same, no matter which node they sit in. These are the factors:

Gain: Controls the amplitude (intensity) of each successive octave. Higher gain means more influence from later octaves.

Weighted Strength: Applies a weighting effect to earlier octaves, influencing the overall balance of the final output. Often set to 0 for a more neutral blend.

Octaves: The number of noise layers applied. More octaves result in more detail, but also increase computational cost.

Lacunarity: Controls how much the frequency increases with each octave. A lacunarity of 2 doubles the frequency with each layer.

Parameters that are specific to one fractal type are explained in its own section. The fractals are showcased with a Perlin input and a Position Output (0,0,1) that is added afterward. If not said otherwise, the showcases use these parameters:

Gain: 0.75

Weighted Strength: 0

Octaves: 3

Lacunarity: 2

### FBm
The simplest of the three. It just applies the same noise multiple times. This can be used to create pretty smooth, natural landscapes for all purposes.

<p>
<img align="top" width="300" alt="FBmFastNoise" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/fbm-fast-noise.png" />
<img align="top" width="330" alt="Screenshot_DefaultFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-fbm0.png" />
</p>

### Ridged
Ridged fractals also layer noise like FBm, but with a key difference. The noise value is inverted and offset before being added, which creates sharper valleys, peaks and canyons. This can be used to create vein-like structures.

<p>
<img align="top" width="300" alt="RidgedFastNoise" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/ridged-fast-noise.png" />
<img align="top" width="330" alt="Screenshot_DefaultRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-ridged0.png" />
</p>

### Ping Pong
As the name suggests, Ping Pong applies a mirrored threshold effect that repeatedly reflects the noise values within a fixed range, creating wavy patterns. This produces a metallic, rippling look, like light reflecting off crumpled foil or water. The waves are set via the extra factor Ping Pong Strength, which is 2 by default.

<p>
<img align="top" width="300" alt="PingPongfastNoise" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/ping-pongfast-noise.png" />
<img align="top" width="330" alt="Screenshot_DefaultPingPong0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-ping-pong0.png" />
</p>

To show what each factor changes, the three fractals are showcased in the following order: FBm, Ridged, Ping Pong. As said before, a factor that is not stated keeps its value from the list above.

<p>
<img align="top" width="220" alt="Screenshot_DefaultFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-fbm0-2.png" />
<img align="top" width="220" alt="Screenshot_DefaultRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-ridged0-2.png" />
<img align="top" width="220" alt="Screenshot_DefaultPingPong0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-ping-pong0-2.png" />
</p>

### Gain
Gain: 0.5

<p>
<img align="top" width="220" alt="Screenshot_0,5GFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-gfbm0.png" />
<img align="top" width="220" alt="Screenshot_0,5GRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-gridged0.png" />
<img align="top" width="220" alt="Screenshot_0,5GPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-gpp0.png" />
</p>

Gain: 1.0

<p>
<img align="top" width="220" alt="Screenshot_1GFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-gfbm0.png" />
<img align="top" width="220" alt="Screenshot_1GRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-gridged0.png" />
<img align="top" width="220" alt="Screenshot_1GPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-gpp0.png" />
</p>

### Weighted Strength
Weighted Strength: 0.5

<p>
<img align="top" width="220" alt="Screenshot_0,5WSFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-wsfbm0.png" />
<img align="top" width="220" alt="Screenshot_0,5WSRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-wsridged0.png" />
<img align="top" width="220" alt="Screenshot_0,5WSPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-wspp0.png" />
</p>

Weighted Strength: 1.0

<p>
<img align="top" width="220" alt="Screenshot_1WSFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-wsfbm0.png" />
<img align="top" width="220" alt="Screenshot_1WSRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-wsridged0.png" />
<img align="top" width="220" alt="Screenshot_1WSPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-wspp0.png" />
</p>

### Octaves
Octaves: 5

<p>
<img align="top" width="220" alt="Screenshot_5OFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-5-ofbm0.png" />
<img align="top" width="220" alt="Screenshot_5ORidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-5-oridged0.png" />
<img align="top" width="220" alt="Screenshot_5OPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-5-opp0.png" />
</p>

Octaves: 8

<p>
<img align="top" width="220" alt="Screenshot_8OFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-8-ofbm0.png" />
<img align="top" width="220" alt="Screenshot_8ORidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-8-oridged0.png" />
<img align="top" width="220" alt="Screenshot_8OPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-8-opp0.png" />
</p>

### Lacunarity
Lacunarity: 1.0

<p>
<img align="top" width="220" alt="Screenshot_1LFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-lfbm0.png" />
<img align="top" width="220" alt="Screenshot_1LRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-lridged0.png" />
<img align="top" width="220" alt="Screenshot_1LPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-lpp0.png" />
</p>

Lacunarity: 3.0

<p>
<img align="top" width="220" alt="Screenshot_3LFBm0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-3-lfbm0.png" />
<img align="top" width="220" alt="Screenshot_3LRidged0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-3-lridged0.png" />
<img align="top" width="220" alt="Screenshot_3LPP0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-3-lpp0.png" />
</p>

### Ping Pong Strength (Only Ping Pong Fractal)
Ping Pong Strength from 1 to 3

<p>
<img align="top" width="220" alt="Screenshot_1PPStrength0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-ppstrength0.png" />
<img align="top" width="220" alt="Screenshot_DefaultPingPong0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-ping-pong0-2.png" />
<img align="top" width="220" alt="Screenshot_3PPStrength0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-3-ppstrength0.png" />
</p>

## Domain Warp
Domain warping is one of the final manipulation techniques in our toolkit. Typically, when sampling noise, we provide input coordinates (e.g., X, Y, Z). But what if we distort those coordinates before feeding them into the noise function? That’s exactly what domain warping does. One could think of it like adding a function around the coordinates f(x,y,z) to enhance the input. This technique can produce more dynamic, flowing, or swirled patterns, ideal for simulating turbulence, fluid motion, or natural terrain variation.

FastNoise2 supports multiple types of domain warping, and the palette carries them: **DomainWarpGradient**, **DomainWarpSimplex** and **DomainWarpSuperSimplex**, plus the two fractal wrappers **DomainWarpFractalProgressive** and **DomainWarpFractalIndependent**. This guide walks through Domain Warp Gradient, the others are wired the same way.

### Domain Warp Gradient
Domain Warp Gradient offsets the input coordinates using a directional gradient, typically derived from another noise or gradient function, to distort the original input. This can create effects like swirls, waves, or turbulence depending on how it’s configured. 

The key parameters are Warp Amplitude (default: 1.0) and Warp Frequency (default: 0.5).

<p><img width="660" alt="Screenshot_DefaultDomainWarp0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-domain-warp0.png" /></p>

Increasing the Warp Amplitude intensifies how far the input coordinates are displaced, making the distortion more pronounced. Raising the Warp Frequency, on the other hand, increases how rapidly the distortion changes across space, leading to tighter, more frequent warps.

Warp Amplitude 0.5 and 2

<p>
<img align="top" width="330" alt="Screenshot_DomainWarp0,5A0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-domain-warp0-5-a0.png" />
<img align="top" width="330" alt="Screenshot_DomainWarp2A0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-domain-warp2-a0.png" />
</p>

Frequency 0.25 and 1

<p>
<img align="top" width="330" alt="Screenshot_DomainWarp0,25F0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-domain-warp0-25-f0.png" />
<img align="top" width="330" alt="Screenshot_DomainWarp1F0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-domain-warp1-f0.png" />
</p>

## Further Modifications
In this final section, we’ll look at several miscellaneous nodes, useful tools and modifiers that don’t fit cleanly into earlier categories, but are helpful in many cases.

### Dimension
In the palette this is a pair of nodes, **AddDimension** and **RemoveDimension**, which either add or remove dimensions from a noise signal. For example, you can convert a 3D noise into 2D, or expand 2D noise into 4D. In FastNoise2, many nodes support a fourth dimension (W), often used for animation or time-based transitions. However, because our plugin doesn’t support runtime biome changes, we’ve disabled the W dimension for simplicity. Still, the Dimension node allows you to work with 1D, 2D, 3D, or even 4D noise, though the fourth dimension (W) currently cannot be modified.

### Generator Cache
While this node doesn’t modify the noise itself, it stores (or caches) the result of a noise graph at that point. Since complex graphs can be computationally expensive to evaluate repeatedly, using a Generator Cache can significantly improve performance, especially when reusing the same noise in multiple places.
Since the cache is created locally, it helps most when a certain Node is used multiple times in a single graph.

### Remap
This node is pretty useful for rescaling values from one range to another. Its only limitation is that it requires you to know (or estimate) the minimum and maximum of the input values. It helps whenever a value has to be brought into a range that suits its use better. For example, to get the exact opposite of an output, remap (0,1) to (1,0). That flips dark and bright values, or Blocks and Air.

### Terrace
The Terrace node transforms smooth noise into stepped layers, creating plateau-like structures. The Multiplier sets the step interval, and Smoothness sets how sharp those steps are. Perfect to make an ideal Golf Course!

To show this in more detail, the showcase starts with Multiplier: 3 and Smoothness: 1.

<p><img width="660" alt="Screenshot_DefaultTerrace0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-default-terrace0.png" /></p>

With Multiplier 1 and 5

<p>
<img align="top" width="330" alt="Screenshot_Terrace1M0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-terrace1-m0.png" />
<img align="top" width="330" alt="Screenshot_Terrace5M0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-terrace5-m0.png" />
</p>

And Smoothness 0 and 2

<p>
<img align="top" width="330" alt="Screenshot_Terrace0S0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-terrace0-s0.png" />
<img align="top" width="330" alt="Screenshot_Terrace2S0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-terrace2-s0.png" />
</p>

# After word
This roughly concludes the guide. Going into detail about the functions and modifications took more space than expected, so further examples are showcased on a page of their own, [A Guide about Biome Generation](A-Guide-about-Biome-Generation).

Plus, for more information about FastNoise2, feel free to visit the official [FastNoise2 Git](https://github.com/Auburn/FastNoise2) or even sponsor it. It has been a huge help in creating this plugin.

## Where to go next

- **The earlier parts of this guide**: [A Guide about Noise Modification](A-Guide-about-Noise-Modification) for the noise types and the basic generators, [A Guide about Simple Noise Modification](A-Guide-about-Simple-Noise-Modification) for scale, offset, rotation, max and min.
- **Build biomes from these noise patterns**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Author noise visually inside Unreal**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor).
- **Where the noise plugs into the generator**: [WorldGen Config Window, Shaping group](WorldGen-Config-Window#shaping) for global fields and [Biome Configurations](Biome-Configurations) for the per-biome fields.
- **Plugin's FastNoise2 integration overview**: [FastNoise2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/FastNoise2).
