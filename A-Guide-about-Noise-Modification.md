# About
This guide starts with an overview of Noise and its different kinds, which will be important later on.
If you are only interested in the Unreal aspects, please skip to the chapter “CamCube”.

The guide comes in three parts. This page covers the noise types, the CamCube example and the basic generators. [A Guide about Simple Noise Modification](A-Guide-about-Simple-Noise-Modification) scales, moves, rotates and combines them, and [A Guide about Advanced Noise Modification](A-Guide-about-Advanced-Noise-Modification) goes on with cellular nodes, fractals and domain warp.

> **A note on node names.** This guide was written before the [FastNoise2 v1.1.1 update](FastNoise2#the-v111-update), and its screenshots still show the old ones. *Position Output* is now called **Gradient**, *OpenSimplex2* is **Simplex**, *OpenSimplex2S* is **SuperSimplex**, and the *Ping Pong* fractal is now a **PingPong** modifier feeding a plain **FractalFBm**. What the nodes do is unchanged, so everything below still holds. The current palette is on [Blueprint Noise Editor](Blueprint-Noise-Editor#the-node-palette).

# Noise
Noise is a phenomenon that science has recognized and studied since Albert Einstein’s work on Brownian Motion (discovered by Robert Brown in 1827). At that time it was mostly considered a nuisance. Still, it didn't take long to find a use for it: the White Noise Vector, or Random Vector.
This random vector can be considered the foundation of most random functions. Because it is only semi predictable, it was perfect for generating random values that have no connection to each other.
And this semi predictability is the major aspect of every Noise. If every piece of information and every factor is known, a Noise can be reproduced exactly. That is the semi state: as long as one doesn't know every detail of a Noise, it can be considered random.

## Important Noise Types
Here is a list of some important Noise types.

### Perlin
One of the major Noise types, used in many different World Generators. Its output is still considerably random, but it is smooth too, and that's why it was considered perfect for terrain generation. But it has a major flaw: the performance it needs in higher dimensions.

<p>
<img align="top" width="300" alt="Perlin0,01Scale" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/perlin0-01-scale.png" />
<img align="top" width="300" alt="Perlin0,5Scale" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/perlin0-5-scale.png" />
</p>

### Simplex
This Noise was created to counter the flaw of Perlin Noise. Its unique system of Coordinate Skewing makes it more efficient in higher dimensions, but it looks less organic.

<p>
<img align="top" width="300" alt="SImplex0,01Scale" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/simplex0-01-scale.png" />
<img align="top" width="300" alt="Simplex1Scale" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/simplex1-scale.png" />
</p>

### Value
A type of noise that produces a slightly blocky or pixelated look. It works by first creating a grid where each point holds a random value. For each pixel, the four surrounding grid points are used as corners. Their values are then blended using smooth interpolation, resulting in a continuous output called Value Noise.

<p>
<img align="top" width="300" alt="ValueNoise25GridSize" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/value-noise25-grid-size.png" />
<img align="top" width="300" alt="ValueNoise1GridSize" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/value-noise1-grid-size.png" />
</p>

### Worley Noise
Also called Cellular Noise, this is another unique kind of Noise. Because of its cell-like appearance and structure, it can greatly enhance the possibilities of world generation. But it needs more performance, so use it with care. It lets you switch between different distance functions and value functions.

Since it is more complex to use than the others, I will go deeper into its functions.

First, there are mainly three different distance types and four different value functions. Here is how Cellular Noise is applied.
Voronoi Diagram: Every distance function is best described by its Voronoi diagram. A Voronoi diagram shows how points grow that were placed in a given space, for example a 2D plane, and the distance function can be considered the growth function. Say one places 20 points on a 2D plane. Every cycle, each pixel (or voxel in a 3D space) checks, via the distance function, which point is nearest, and that point claims it. With a maximum distance added, the form each distance function grows in becomes visible.

<p>
<img align="top" width="200" alt="DistanceEuc" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/distance-euc.png" />
<img align="top" width="200" alt="DistanceMan" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/distance-man.png" />
<img align="top" width="200" alt="DistanceChe" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/distance-che.png" />
</p>

Now the different distance types:  
Euclidean Distance: Just the normal distance between two points  
Manhattan Distance: A diamond shaped distance  
Chebyshev Distance: Also called MaxAxis, a square shaped distance

Afterward, to complete the Noise, a value function is applied.
If F1 is the distance to the nearest point, F2 to the second nearest and F3 to the third, these are the most used value functions:

value = F1

value = F2 - F1

value = min(F1,F2,F3)

value = 0.5 * (F1 + F2)

Here are the 4 value functions with Euclidean Distance:

<p>
<img align="top" width="150" alt="Value1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/value1.png" />
<img align="top" width="150" alt="Value2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/value2.png" />
<img align="top" width="150" alt="value3" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/value3.png" />
<img align="top" width="150" alt="value4" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/value4.png" />
</p>

# CamCube
This example was specifically made to show and analyze different changes. The example itself may change over time.
The corresponding map has 8 different positioned cameras, four each for Surface and Fully generated pictures.

<p><img width="1000" alt="CamCubeCams" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/cam-cube-cams.png" /></p>

The pictures in this guide were taken with a small widget on that map. It snapped the listed cameras at once and regenerated the world after a change. That widget is not part of the plugin. To repeat a change yourself, open *CamCubeMap* (see [Example Maps](Example-Maps#camcubemap)), change the graph in *CamCubeBiome* and start the generator again.

Pictures from the “CamCube” example will be used quite often in this guide. I have separated the guide into 4 sections: Basic Generators, Simple Modification and Advanced Modification, while the Examples are described in more detail on a page of their own, [A Guide about Biome Generation](A-Guide-about-Biome-Generation). This guide uses the current Blueprint System. To access it, just copy or create a noise Blueprint and open its function GetNoiseRef. A quicker way to look at a single noise while you edit it is the [Noise Preview](Noise-Preview) window, which shows the graph as a 2D slice and as a small running world and follows every compile.

<p><img width="896" alt="The Blueprint editor on the noise Blueprint CamCubeBiome of the CamCube example: the function GetNoiseRef is open on the left, the Noise Preview is docked beside it with the 2D cut and the generated world" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/noise-blueprint-editor.png" /></p>

# Basic Generators
Before starting, let's take a quick look at some Basic Generators from FastNoise2.
First, what exactly is a basic generator? A basic generator can be defined as a simple foundation or an atomic part. For example: 

Constant: Just a Constant  
Checkerboard: Simple Pattern  
Sine Wave: Classic Function  
Distance To Point: Simple Distance Field  
Position Output: Raw Coordinate Data  
White Noise: Random Simple Noise

And since some of them will be important later on, we will go through each of them.

## Constant
This node outputs a constant value and is useful in many cases, such as controlling Jitter or blending values in a graph.

## Checkerboard
Generates a checkerboard pattern by alternating values in a grid. You can control the size of the pattern using the scale input. Below are examples with sizes ranging from 0.5 to 1.5.

<p>
<img align="top" width="220" alt="Screenshot_0,5Checkerboard0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-checkerboard0.png" />
<img align="top" width="220" alt="Screenshot_1Checkerboard0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-checkerboard0.png" />
<img align="top" width="220" alt="Screenshot_1,5Checkerboard0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-5-checkerboard0.png" />
</p>

## Sine Wave
Outputs a sine wave pattern. You can control its frequency and amplitude to create smooth wave-like structures. Below are examples with different size values from 0.5 to 1.5.

<p>
<img align="top" width="220" alt="Screenshot_0,5Sin0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-0-5-sin0.png" />
<img align="top" width="220" alt="Screenshot_1Sin0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-sin0.png" />
<img align="top" width="220" alt="Screenshot_1,5Sin0" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-1-5-sin0.png" />
</p>

## Distance To Point
A simple node which outputs the distance to a point, measured with a Distance Function of your choice. Most of them can be seen in the chapter about Worley Noise, and there are two extra ones:

Euclidean Squared: Just Euclidean but squared for better and easier usage.  
Hybrid: A combination of Euclidean and Manhattan.

Using those functions, we can create specific shapes, like a sphere or a cube, and move them via the inputs. The size of a shape is set by subtracting a constant. The shape starts to grow at a constant of 0.68, and each further unit (0.01) adds one unit to the radius. So 0.7 is equal to a radius of 3, not counting the center.

Below are visual examples using thresholds: 0.69 (radius 2), 0.7 (radius 3), 0.71 (radius 4), and 2 (radius ~133). Always test thresholds per distance function, as results may vary.

> **Known issue with Euclidean.** At the exact anchor point the Euclidean function returns an invalid value, which the generator then reads as solid. The result is a single block column of solid material running through your world at that position, usually hidden inside the terrain. It only affects Euclidean, the other distance functions are fine. Until this is fixed, either use **Euclidean Squared**, which needs no square root and gives you a falloff curve that is often the nicer one anyway, or move the anchor a fraction off the sampling grid, for example a point of (0.0004, 0, 0) instead of the origin. See [Known bugs and solutions](Known-bug-and-solutions) for the full write-up.

<p>
<img align="top" width="130" alt="0,69Constant" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/0-69-constant.png" />
<img align="top" width="150" alt="0,7Constant" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/0-7-constant.png" />
<img align="top" width="150" alt="0,71Constant" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/0-71-constant.png" />
<img align="top" width="165" alt="Screenshot_2Constant" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-2-constant.png" />
</p>

## Position Output

> Called **Gradient** since the FastNoise2 v1.1.1 update. Same node, same behaviour, new name.

Likely the most used node in this guide, because its output is infinite. We can use it to generate plane-like structures, ideal for all kinds of landscapes. To get one, we just need to limit one axis. For example, setting z to 1 limits the height and creates a plane at height 0 that stretches down to negative infinity. Setting it to -1 mirrors it. The plane can also be moved via the offset.

One detail about that offset is worth knowing, because it catches most people out. It is added to the coordinate *before* the multiplier is applied, not after. Written out, each axis contributes `(position + offset) * multiplier` and the axes are then summed into a single value. Two things follow from that order. The zero point of an axis sits at minus its offset no matter which multiplier you give it, and an offset on an axis whose multiplier is 0 does nothing at all. That second one is easy to trip over with the (0,0,1) plane we use most of the time, where any X or Y offset you type in is silently discarded.

<p>
<img align="top" width="330" alt="Screenshot_PositionX10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-x10.png" />
<img align="top" width="330" alt="Screenshot_PositionX-10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-x-10.png" />
</p>

<p>
<img align="top" width="330" alt="Screenshot_PositionY10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-y10.png" />
<img align="top" width="330" alt="Screenshot_PositionY-10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-y-10.png" />
</p>

<p>
<img align="top" width="330" alt="Screenshot_PositionZ10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-z10.png" />
<img align="top" width="330" alt="Screenshot_PositionZ-10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-z-10.png" />
</p>

It is also interesting that a combination of multiple axes rotates the output. Only then, while rotating, does the multiplier of each axis start to matter, and only in relation to the other axes. We wrote 1 into each axis, but we could just as well have written 100 into each without changing the output.

That last sentence needs a footnote, because it only holds while the Position Output is the whole graph. Terrain is decided by the sign of the summed value, and scaling everything by a positive number cannot flip a sign, so the plane really does stay where it was. The moment you add something to it, a fractal or a falloff or anything else, the sum keeps the actual values and the multiplier stops being a scale. From then on it is the weight of that axis against the rest of the graph. Raise it and the other terms flatten out against the plane, lower it and they take over. So if you ever change a multiplier on a finished graph and the whole world moves or disappears, this is why. No amount of offset will bring it back, because the offset only shifts the plane, while the multiplier decides how far everything else is allowed to pull away from it.

So when several axes are set, the multiplier decides how strong each axis is. The following four screenshots show (1,1,0), (1,1,1), (2,1,0) and (4,2,1).

<p>
<img align="top" width="165" alt="Screenshot_PositionX1Y10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-x1-y10.png" />
<img align="top" width="165" alt="Screenshot_PositionX1Y1Z10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-x1-y1-z10.png" />
<img align="top" width="165" alt="Screenshot_PositionX2Y10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-x2-y10.png" />
<img align="top" width="165" alt="Screenshot_PositionX4Y2Z10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-position-x4-y2-z10.png" />
</p>

Later on we will mostly use a Position Output of (0,0,1) for generation on a plane.

## From noise value to blocks

Two numbers are worth having in your head before you start tuning a graph against real terrain, because neither of them is visible in the node editor.

The first is the direction. Whatever your graph produces at a position is compared against zero, and **above zero means air while zero or below means solid**. Coming from other systems people often assume the opposite, and then every threshold they pick lands upside down.

The second is the scale of the coordinate going in. We sample on block coordinates, never on world units, and the value each axis receives is

```
position = blockIndex * 0.0001 * BlockSize * NoiseScale
```

where `BlockSize` is the block size of that LOD layer, which is why the same graph keeps its shape across the whole LOD stack instead of a coarse layer producing a different landscape. With the default block size of 100 and a Noise Scale of 1, that works out to 0.01 per block, so a value of 1.0 in noise space covers 100 blocks. Handy when you want a plane at a specific height: an offset of -0.15 on a (0,0,1) plane puts it 15 blocks up.

<p><img width="896" alt="A cut through a world built from a gradient with an offset of -0.15: the value rises by 0.01 per block, it is solid up to block 15 where the value reaches 0 and air above" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/noise-value-to-blocks.png" /></p>

## White Noise
A simple Noise that generates random output. It can be quite interesting as an alternative for the constant, or wherever pure randomness is needed.

Be warned. Since its output is purely random, it can't be scaled. Generating it on its own can be extremely performance heavy, because there is hardly anything to optimize.

<p><img width="660" alt="Screenshot_WhiteNoise" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-white-noise.png" /></p>

## Where to go next

- **Scale, move, rotate and combine these generators**: [A Guide about Simple Noise Modification](A-Guide-about-Simple-Noise-Modification), the second part of this guide.
- **Cellular nodes, fractals and domain warp**: [A Guide about Advanced Noise Modification](A-Guide-about-Advanced-Noise-Modification), the third part.
- **Author noise visually inside Unreal**: [Blueprint Noise Editor](Blueprint-Noise-Editor).
