# About
This guide will start with an overall overview about Noise and different kinds of Noise, which will be important later on.
For everyone only interested in the Unreal Aspects. Please skip to Chapter “CamCube”

> **A note on node names.** This guide was written before the [FastNoise2 v1.1.1 update](FastNoise2#the-v111-update), and its screenshots still show the old ones. *Position Output* is now called **Gradient**, *OpenSimplex2* is **Simplex**, *OpenSimplex2S* is **SuperSimplex**, and the *Ping Pong* fractal is now a **PingPong** modifier feeding a plain **FractalFBm**. What the nodes do is unchanged, so everything below still holds. The current palette is on [Blueprint Noise Editor](Blueprint-Noise-Editor#the-node-palette).

# Noise
A phenomenon officially scientifically recognized and studied after Albert Einstein’s Brownian Motion (Discovered by Robert Brown 1827). Even though at that time, it was mostly considered a nuisance. It didn't take long to find a usage via the White Noise Vector, or Random Vector.
This random vector now can be considered the foundation of most random function. Because of its semi predictability, it was perfect for generation of random values with no connection or whatsoever.
And this semi predictability is the major aspect of every Noise. Considering every important information and factor is known, an exact replica of a Noise can be replicated. And this perfectly describes the semi state. As long as one doesn't know every detail of a Noise, it can be considered random.

## Important Noise Types
Following a list of some important Noise.

### Perlin
One of the major Noise which found its usage in many different World Generators. Even though it still has a considerably random output, it has a smooth property too. And that's why it was considered perfect for terrain generation. But it has a major flaw. It's needed performance while in higher dimensions.

<img width="300" alt="Perlin0,01Scale" src="https://github.com/user-attachments/assets/b41a5431-910f-4df2-9853-45ec2f357843" />
<img width="300" alt="Perlin0,5Scale" src="https://github.com/user-attachments/assets/93e107c0-8dcd-404d-b924-863fa57f5ba8" />

### Simplex
This Noise was created to counter the flaw of Perlin Noise. Its unique System while Coordinate Skewing provides a more efficient version in higher dimensions. Even though at cost of less organic appearance.

<img width="300" alt="SImplex0,01Scale" src="https://github.com/user-attachments/assets/fea54e99-21dc-42aa-a4fc-9554b6cdfcee" />
<img width="300" alt="Simplex1Scale" src="https://github.com/user-attachments/assets/bedd3fd1-9fbd-4be0-9dc2-6de656bed08d" />

### Value
A type of noise that produces a slightly blocky or pixelated look. It works by first creating a grid where each point holds a random value. For each pixel, the four surrounding grid points are used as corners. Their values are then blended using smooth interpolation, resulting in a continuous output called Value Noise.

<img width="300" alt="ValueNoise25GridSize" src="https://github.com/user-attachments/assets/e3ba3551-2216-494c-8eec-4c7158f4fc1b" />
<img width="300" alt="ValueNoise1GridSize" src="https://github.com/user-attachments/assets/02f65a9e-d97c-49d7-8f74-8a8c6ee4f95e" />

### Worley Noise
Or called Cellular Noise is another unique exemplar of different Noise. Because of its cell looking appearance and structure, it can greatly enhance the possibilities of world generation. But because of its larger performance consumption, it should be used accordingly. While using it, it is possible to switch between different distance functions and value functions.

Since its usage is more complex than the others, I will delve deeper in its functions.

First, there are mostly three different distance types and four different values. Following now, the application of Cellular Noise.
Voronoi Diagram: Each and every distance function can be better described in the corresponding Voronoi diagram. But first, a Voronoi diagram showcases the growth of different points placed in a specified space. For example, a 2D plane. And a distance function can be considered a growth function. If, for example, one places 20 points on a 2D plane. Every cycle, all pixels (or voxels in a 3D Space) will check, via a distance function, which point is the nearest. And if the nearest point is found, the unit will be claimed by it. Adding a max distance requirement, will show their respective form for better context.

<img width="200" alt="DistanceEuc" src="https://github.com/user-attachments/assets/ab2ef4fe-d431-46f3-8504-fb5783f4577c" />
<img width="200" alt="DistanceMan" src="https://github.com/user-attachments/assets/68b73859-c8d0-4815-a7d3-113e9fd482b6" />
<img width="200" alt="DistanceChe" src="https://github.com/user-attachments/assets/b989ac7f-3556-4502-885d-455b8baf6ba2" />

Now the different distance types:
Euclidean Distance: Just the normal distance between two points
Manhattan Distance: A diamond shaped distance
Chebyshev Distance: Or called MaxAxis, a square shaped distance

Afterward, to complete the Noise, a value function will be applied.
If one considers F1 as the nearest distance, and F2 as the second nearest, those most used would be the value functions:

value = F1

value = F2 - F1

value = min(F1,F2,F3)

value = 0.5 * (F1 + F2)

Here the 4 different values with Euclidean Distance:

<img width="150" alt="Value1" src="https://github.com/user-attachments/assets/f3595eeb-053a-4f44-869f-21b9fe878bcd" />
<img width="150" alt="Value2" src="https://github.com/user-attachments/assets/1b6727af-e12a-4e0a-b3ce-434e430cdcf0" />
<img width="150" alt="value3" src="https://github.com/user-attachments/assets/f7d3e495-810b-459b-8491-cbe87617f338" />
<img width="150" alt="value4" src="https://github.com/user-attachments/assets/7cd03bfe-7057-4dd4-8d3d-aad826c7459a" />

# CamCube
This example was specifically made to show and analyze different changes. The example itself may change over time.
The corresponding map has 8 different positioned cameras, four each for Surface and Fully generated pictures.

<img width="1000" alt="CamCubeCams" src="https://github.com/user-attachments/assets/4e6d3887-5440-4b7f-bd6f-71fd4f11fe22" />

Which all can be used via the made widget.
The widget has two different buttons. A “Make Pictures” button and a “Regenerate World” button. If the “Make Pictures” button is pressed, the listed number of cams will snap a picture of the scene. To lower the snapped pictures, one can write a filter in the “Search for String in Camera” area. The last area “Save with Extra” will change the Name of the saved image. The image can be found in the corresponding project folder.

<img width="1000" alt="CamCubeWidget" src="https://github.com/user-attachments/assets/3700dfad-5eaf-4ebb-a535-13269765a538" />

For the following guide, pictures from the “CamCube” example will be used quite often. Furthermore, I will separate the guide in 4 Sections. Basic Generators, Simple Modification and Advanced Modification as for Examples will be described in more detail in another Tab. This guide will use the current Blueprint System. To access it, just copy or create a Biome Blueprint and click on the regarding function.

# Basic Generators
Before starting, let's take a quick look at some Basic Generators from FastNoise2.
First, what exactly is a basic generator? Basic generator can be defined as a simple foundation or an atomic part. For example: 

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

<img width="220" alt="Screenshot_0,5Checkerboard0" src="https://github.com/user-attachments/assets/24b79d9a-fbeb-4676-bbfd-400d9c89a17a" />
<img width="220" alt="Screenshot_1Checkerboard0" src="https://github.com/user-attachments/assets/9338f247-42f1-4fca-8f73-78a6765a1124" />
<img width="220" alt="Screenshot_1,5Checkerboard0" src="https://github.com/user-attachments/assets/52a30870-5bda-49f1-9ee9-43070718dec9" />

## Sine Wave
Outputs a sine wave pattern. You can control its frequency and amplitude to create smooth wave-like structures. Below are examples with different size values from 0.5 to 1.5.

<img width="220" alt="Screenshot_0,5Sin0" src="https://github.com/user-attachments/assets/f7bcd527-d6e4-4cd3-8025-eced962d27b9" />
<img width="220" alt="Screenshot_1Sin0" src="https://github.com/user-attachments/assets/145cfb66-cc9d-4755-acaf-5133932ec62e" />
<img width="220" alt="Screenshot_1,5Sin0" src="https://github.com/user-attachments/assets/a77ecf5c-3210-428b-a5dd-61db8aa1b180" />

## Distance To Point
A simple node which outputs a specific Distance Function. Those can be mostly seen in the chapter about Worley Noise, with two extra. The two extra functions are:

Euclidean Squared: Just Euclidean but squared for better and easier usage.
Hybrid: A combination of Euclidean and Manhattan.

Using those functions, we can create specific shapes, like a sphere, cube or other and move them via the inputs. Its size can be set by subtracting a constant. The minimum requirement to make its size bigger is 0.68 each further unit (0.01) will be equal to another radius unit. Meaning 0.7 is equal to a radius of 3 excluding the center.

Below are visual examples using thresholds: 0.69 (radius 2), 0.7 (radius 3), 0.71 (radius 4), and 2 (radius ~133). Always test thresholds per distance function, as results may vary.

> **Known issue with Euclidean.** At the exact anchor point the Euclidean function returns an invalid value, which the generator then reads as solid. The result is a single block column of solid material running through your world at that position, usually hidden inside the terrain. It only affects Euclidean, the other distance functions are fine. Until this is fixed, either use **Euclidean Squared**, which needs no square root and gives you a falloff curve that is often the nicer one anyway, or move the anchor a fraction off the sampling grid, for example a point of (0.0004, 0, 0) instead of the origin. See [Known bugs and solutions](Known-bug-and-solutions) for the full write-up.

<img width="130" alt="0,69Constant" src="https://github.com/user-attachments/assets/9f34827c-eea2-4741-b77f-c003e9b4a06d" />
<img width="150" alt="0,7Constant" src="https://github.com/user-attachments/assets/1330f1ad-d393-4b2b-aad0-89c279ecde2b" />
<img width="150" alt="0,71Constant" src="https://github.com/user-attachments/assets/cb8c0bba-1b02-4254-bdcd-26ce9591ce1e" />
<img width="165" alt="Screenshot_2Constant" src="https://github.com/user-attachments/assets/bad2d288-9076-46e1-a859-869272beaf5b" />

## Position Output

> Called **Gradient** since the FastNoise2 v1.1.1 update. Same node, same behaviour, new name.
Likely the most used in this guide because of its infinite output. We can use it to generate plane like structures, ideal for all kind of landscapes and such. To generate such, we just need to limit the regarding axis. For example, setting z to 1, will limit height and create a plane at height 0 stretching to negative infinity. Setting it to -1 will mirror it. This too can be moved via the offset.

One detail about that offset is worth knowing, because it catches most people out. It is added to the coordinate *before* the multiplier is applied, not after. Written out, each axis contributes `(position + offset) * multiplier` and the axes are then summed into a single value. Two things follow from that order. The zero point of an axis sits at minus its offset no matter which multiplier you give it, and an offset on an axis whose multiplier is 0 does nothing at all. That second one is easy to trip over with the (0,0,1) plane we use most of the time, where any X or Y offset you type in is silently discarded.

<img width="330" alt="Screenshot_PositionX10" src="https://github.com/user-attachments/assets/a76da9e3-cb85-4685-8ee7-e0a95ba1962a" />
<img width="330" alt="Screenshot_PositionX-10" src="https://github.com/user-attachments/assets/c79ffe3d-b7ea-4f90-b8af-164bcf7706b3" />

<img width="330" alt="Screenshot_PositionY10" src="https://github.com/user-attachments/assets/8615cfad-dbc3-45c6-bdad-0a94037a8be2" />
<img width="330" alt="Screenshot_PositionY-10" src="https://github.com/user-attachments/assets/7a84e982-676a-4795-b580-e7e050bb1182" />

<img width="330" alt="Screenshot_PositionZ10" src="https://github.com/user-attachments/assets/f97981c0-0d30-4f71-a3df-a8a9afa94713" />
<img width="330" alt="Screenshot_PositionZ-10" src="https://github.com/user-attachments/assets/5599770d-9710-4fdc-bd2f-b82b0bb0d8d8" />

Interesting too is, that with a combination of multiple axis, the output can be rotated. And only then, while rotating it, the absolute multiplier of every axis becomes important. Even though we wrote 1 into each axis, we could too have written 100 without changing the output.

That last sentence needs a footnote, because it only holds while the Position Output is the whole graph. Terrain is decided by the sign of the summed value, and scaling everything by a positive number cannot flip a sign, so the plane really does stay where it was. The moment you add something to it, a fractal or a falloff or anything else, the sum keeps the actual values and the multiplier stops being a scale. From then on it is the weight of that axis against the rest of the graph. Raise it and the other terms flatten out against the plane, lower it and they take over. So if you ever change a multiplier on a finished graph and the whole world moves or disappears, this is why, and no amount of offset will bring it back, because the offset only shifts the plane while the multiplier decides how far everything else is allowed to pull away from it.

Now, while changing multiple axis, it determines the strength of an axis. Following four Screenshots resembling (1,1,0);(1,1,1);(2,1,0);(4,2,1)

<img width="165" alt="Screenshot_PositionX1Y10" src="https://github.com/user-attachments/assets/7ba64a68-fe01-4692-9e8a-55998bfbc68b" />
<img width="165" alt="Screenshot_PositionX1Y1Z10" src="https://github.com/user-attachments/assets/de8bcd4c-6650-4030-b3cf-e4d12df8d4a8" />
<img width="165" alt="Screenshot_PositionX2Y10" src="https://github.com/user-attachments/assets/c98667e1-7746-4d74-891c-56a7854dbd2b" />
<img width="165" alt="Screenshot_PositionX4Y2Z10" src="https://github.com/user-attachments/assets/2946b29a-8438-4658-8730-51181885da61" />

Later on we will mostly use a Position Output of (0,0,1) for generation on a plane.

## From noise value to blocks

Two numbers are worth having in your head before you start tuning a graph against real terrain, because neither of them is visible in the node editor.

The first is the direction. Whatever your graph produces at a position is compared against zero, and **above zero means air while zero or below means solid**. Coming from other systems people often assume the opposite, and then every threshold they pick lands upside down.

The second is the scale of the coordinate going in. We sample on block coordinates, never on world units, and the value each axis receives is

```
position = blockIndex * 0.0001 * BlockSize * NoiseScale
```

where `BlockSize` is the block size of that LOD layer, which is why the same graph keeps its shape across the whole LOD stack instead of a coarse layer producing a different landscape. With the default block size of 100 and a Noise Scale of 1, that works out to 0.01 per block, so a value of 1.0 in noise space covers 100 blocks. Handy when you want a plane at a specific height: an offset of -0.15 on a (0,0,1) plane puts it 15 blocks up.

## White Noise
A simple Noise generating random output. Can be quite interesting to use as an alternative for the constant or other use cases requiring pure random.

Be warned. Since its output is purely random it can't be scaled, so solely generating it without context can be extremely performance heavy because optimization is not really possible.

<img width="660" alt="Screenshot_WhiteNoise" src="https://github.com/user-attachments/assets/17ddda24-cada-43f9-b7a5-c7d4f078a02c" />

# Simple Modification

As shown through the previous three Noise Types. Perlin, Simplex, Value and Cellular Euclidean Squared. All of those can be generated and shown via a simple singular node. 

<img width="165" alt="Screenshot_NoiseX1" src="https://github.com/user-attachments/assets/71066c18-592a-47e5-bfc8-992d79a64709" />
<img width="165" alt="Screenshot_SimplexX1" src="https://github.com/user-attachments/assets/5010ea59-4ded-48d6-addc-2504a36856df" />
<img width="165" alt="Screenshot_CellNoise" src="https://github.com/user-attachments/assets/7a9d2d7a-f2e7-4213-a6d3-da83e34bfcd9" />
<img width="165" alt="Screenshot_ValueNoise" src="https://github.com/user-attachments/assets/2b2dfdcd-c61e-4161-a2f9-918441003002" />

## Domain Axis Scale
Even though Perlin, somewhat, isn't clearly visible. The others mostly are. The reason for that can be wrong scaling or translation. If we for example add another node, it is possible to adjust the regarding scaling to for example a 2 or 10x smaller demonstration of the Noise.

<img width="330" alt="Screenshot_NoiseX2" src="https://github.com/user-attachments/assets/22573b2a-5378-4831-97c1-00a7a75d57dd" />
<img width="330" alt="Screenshot_NoiseX10" src="https://github.com/user-attachments/assets/73b7e6f5-d8de-46f2-a5f5-0710c787a3c1" />

Important to know is, that scaling can be considered somewhat switched. Making the factor bigger, will make the visualization of the Noise smaller. Following the same, with making the factor smaller, will increase the size of the visualization.

With a now scaled Perlin, slight differences can be seen between Perlin and Simplex. Even though both share the same idea, Perlin looks more organic. While Simplex is much more efficient in regard to higher dimension usage. As downside, it's missing impurities. Simplex Noise often results in more regular, rounded patterns, almost like capsule-shaped gradients. Still, it's a reasonable trade-off for the more efficient evaluation. But for now we will further work with the Perlin and modify each of the axis.

<img width="220" alt="Screenshot_X10" src="https://github.com/user-attachments/assets/f499f0d7-a8d1-44aa-8013-2528d9366ca7" />
<img width="220" alt="Screenshot_Y10" src="https://github.com/user-attachments/assets/1e8829c3-16cb-421c-9394-f68862d60879" />
<img width="220" alt="Screenshot_Z10" src="https://github.com/user-attachments/assets/bdd30c81-71d6-48a8-a326-a251c8809ed3" />

## Noise on a plane
To further showcase some other simple modifications, we first combine the Noise with a Position Output (0,0,1). This Output (Will be called Plane from now on.) has the property to be considered a separation of space. Two axis stretch to infinity, while the last axis, in this case Z, only stretches downwards.

<img width="660" alt="Screenshot_HorizontalPlane" src="https://github.com/user-attachments/assets/1c251a8a-1f27-4e84-99f8-391a196a3ac6" />

Now we can combine the Noise and Plane via an add node and generate a new output. The process behind is pretty simple. Every smallest Unit of the Noise will be applied to every smallest unit of the corresponding space. So if a Noise function for example returns a scalar or a vector (1, 0, 1) at position (100, 100, 0), and we use that value to modify the position or height of geometry, the resulting output might shift or deform geometry accordingly. Following Perlin, Simplex and CellularValue MaxAxis:

<img width="220" alt="Screenshot_Perlin" src="https://github.com/user-attachments/assets/30de209f-b24a-4591-b724-abfe76587bcb" />
<img width="220" alt="Screenshot_Simplex" src="https://github.com/user-attachments/assets/0984b861-7b3f-414c-b3b5-5348f7565b69" />
<img width="220" alt="Screenshot_MaxAxis" src="https://github.com/user-attachments/assets/c80f89e3-766d-4264-b050-de6e0a3ef58c" />

Interesting is, that we now only have the modified plane without any useless Noise traces. The reason is, Noise itself is only a modifier. But if we add something existing, like a plane. The output favorably only shows the modified existing plane. We can use that to showcase some other modifications.

## Domain Offset
That's why we will now follow with the offset or translation. Just like the scale previously, we can too apply a translation in each axis. It is important to know where this translation will be applied. If applied after the add node. Everything will move. But if applied before, for example a Z translation between Noise and add, we are able to change the whole output.

<img width="220" alt="Screenshot_PerlinXT" src="https://github.com/user-attachments/assets/876cbcde-31dd-4911-8a93-c66633084537" />
<img width="220" alt="Screenshot_PerlinYT" src="https://github.com/user-attachments/assets/72857fac-7c67-4f11-b6ee-36616bd399c5" />
<img width="220" alt="Screenshot_PerlinZT" src="https://github.com/user-attachments/assets/68bed77d-9b30-4fbe-86fc-0837a937d015" />

## Domain Rotate
The same goes for rotation. Yaw, Pitch, Roll or Horizontal, Vertical, Roll are our main factors. If we apply those again only at the Noise before the add node, as expected, while Yaw represents the earlier modified plane. Pitch and Roll generate a completely different plane. Reason for that is, while the Noise gets rotated around a specific axis. Those before visible Noise parameters now have changed too because of the rotation.

<img width="220" alt="Screenshot_PerlinYaw" src="https://github.com/user-attachments/assets/6e6f32cf-ec15-43c9-bbd4-07c77f63f493" />
<img width="220" alt="Screenshot_PerlinPitch" src="https://github.com/user-attachments/assets/3cf4a0a1-d17b-47ea-9b53-5a3a9e619b42" />
<img width="220" alt="Screenshot_PerlinRoll" src="https://github.com/user-attachments/assets/885041f6-9086-4945-9c05-e21277ae43e8" />

## Max & Min
After understanding scale, translation and rotation. The next operations are max and min. Before going into more detail about their function. First max on the left, and min on the right of the horizontal plane and the modified plane.

<img width="330" alt="Screenshot_PerlinMax" src="https://github.com/user-attachments/assets/ebf650df-f869-4434-8063-dbd2c4468131" />
<img width="330" alt="Screenshot_PerlinMin" src="https://github.com/user-attachments/assets/f70f3093-bec0-4a68-9438-acdcaaf8578c" />

The interesting thing about those two is, that at first glance they seem switched. Normally, max prefers the higher value and min the lower. Even though it does not seem like it, that's exactly what is happening. The reason why it does still seem switched is because of the specified value being considered in the max or min. One could think about this number as the x, y and z value of each unit. But especially in higher dimensions, much performance is wasted with extra max and min statements for each axis. So the important value is more like visibility. Meaning, if the unit is a block or empty.

This can especially be seen in the FastNoise2 application.

<img width="200" alt="FastNoise2max" src="https://github.com/user-attachments/assets/4d1bcb9f-08d9-41e0-83fb-01d1dbdb8cb8" />
<img width="200" alt="Horizontal" src="https://github.com/user-attachments/assets/d8295243-5ac8-4112-bba2-8f8e83511114" />
<img width="200" alt="FastNoise2min" src="https://github.com/user-attachments/assets/71d05ffa-e67a-4a45-9d36-cf4b9c66a249" />

While the horizontal plane can be considered a separation of Black (0) and White (1) with a border in between. Each max and min have more of their representative grayscale levels. Looking back at the previous 3D max and min. Considering, max chooses the highest number and everything above the horizontal plane has a value high enough to be considered air, it only makes sense to cut off everything above the plane. Following the same for min.

## Resonance
And as a last simple modification. Resonance between two Noise. Previously, we experimented with only one Noise and a horizontal plane. What if we now use two modified horizontal planes and add them together?

<img width="330" alt="Screenshot_Perlin" src="https://github.com/user-attachments/assets/30de209f-b24a-4591-b724-abfe76587bcb" />
<img width="330" alt="Screenshot_MaxAxis" src="https://github.com/user-attachments/assets/c80f89e3-766d-4264-b050-de6e0a3ef58c" />

Figuring those two. A modified Perlin plane and a MaxAxis Cellular plane. Adding them together will add their point value together to create an interference. This interference may be constructive or destructive. Creating following statements:

In places where Perlin is low and Cellular is high, the result is medium or high.
In places where both are low, the result is low.
In places where they cancel or form ridges with drops, you get sudden cliffs or tunnels.

<img width="660" alt="Screenshot_PerlinAndMaxAxis" src="https://github.com/user-attachments/assets/e3dd7ff0-9edc-4589-af74-8cf3fed8ac18" />

Now in some cases this might work to our favor and others not. For the second case, another solution might work, using max and min for those two modified planes. Using such a method may create a pattern like approach suitable for the current project.

<img width="330" alt="Screenshot_PerlinMaxAxisMax" src="https://github.com/user-attachments/assets/6732646b-f69d-4961-8898-a1a0d05c1d6b" />
<img width="330" alt="Screenshot_PerlinMaxAxisMin" src="https://github.com/user-attachments/assets/a7e1e87e-d6f8-4e98-8eb9-b08f95ac79a6" />

Now finally, after changing the scale of one of these, we can create our first pretty interesting noise. A modern looking city in the mountains.

<img width="660" alt="Screenshot_PerlinMaxAxisMinScale" src="https://github.com/user-attachments/assets/26099875-a332-4114-865f-80f87d0e54e0" />

To finalize this first chapter. Even with only simple modification, it is possible to create fascinating terrain. The only important thing to look out for is, as while making a game, the order of task and functions. As told before, we can create three different scenarios only adding a translation, scale or rotation to or before an add node. With that in mind. Chapter 1 is concluded.

# Advanced Modifications
After completing simple modifications, we will now further delve deeper into more advanced manipulations.

## Cellular Nodes
Starting with the three Cellular Nodes. Before, we used Cellular Value and the corresponding distance type. Now we will continue with the different parameters and the two other Cellular Nodes.

### Value Functions
As mentioned before in the chapter Noise, Worley (Cellular) Noise uses one of the different value functions to alter the final output. While the Cellular Value Node doesn't expose a built-in setting to switch between different value functions (like F1, F2 - F1, etc.), you can approximate them using the Value Index input. You can combine multiple Value Index outputs using math nodes to replicate known cellular functions.

value = F1
value = F2 - F1
value = min(F1,F2,F3)
value = 0.5 * (F1 + F2)

But first, what exactly is the Value Index? It represents the n nearest value. 0 being the default or nearest. 1 being the second nearest and 2 the third. So if we consider 0 being equal to F1 and logically 1 equal F2 and 2 equal F3, we can build our own value function using the different Nodes.

<img width="800" alt="ValueFunctions" src="https://github.com/user-attachments/assets/f22d2cbe-166e-4650-a1c6-138c46b21f71" />

### Jitter Modifier
With that, we are now able to use all normal functionality of the normal Cellular Noise and can go into more detail with a Factor we will from now on see more often. The Jitter Modifier. Its default is set to 1 and its function represents the random offset applied to a point in a certain cell.

The Worley Noise example previously went into more detail about the functionality of the Voronoi diagram. To create one, first points most be placed into a certain space. Afterward, those Points grow with a set distance function and form the Voronoi output.
The Cellular Value Node does nearly the same with one sole difference, which we can see in the FastNoise2 Tool while setting a Jitter Modifier of 0.

<img width="300" alt="CellValue0Jitter" src="https://github.com/user-attachments/assets/3688f5e2-2a1a-4c62-bf36-a35db242fafc" />
<img width="330" alt="Screenshot_0Jitter" src="https://github.com/user-attachments/assets/3a2e6acd-d968-499b-a8ec-3868e845306d" />

As can clearly be seen. While having no random offset, a perfect Grid will be generated. Meaning, while in the only Voronoi example, Points were placed randomly, those same points are now first placed in a grid and afterward moved via a random offset or Jitter Modifier. The default 1 in this case can be regarded as a maximum offset of 0.5 in every axis. While every grid cell is only 1 unit, the point can move to every possible location in the grid cell. Lowering the Modifier will lower the random offset. Likewise, making it higher will move the points farther away.

<img width="300" alt="CellValue5Jitter" src="https://github.com/user-attachments/assets/d9ec461a-59a4-42fa-8534-6d8972dc1705" />
<img width="330" alt="Screenshot_5Jitter0" src="https://github.com/user-attachments/assets/8f91165d-ca40-4bcd-965e-5e7568fe6d6a" />

Naturally, it is recommended to stay below everything higher than 1, since the grid unit is only 1. The reason for that are the possibilities of generating artifacts, which can be seen in the weird combination of a visible grid and other structures.

### Cellular Distance
Moving on from Cellular Value to Cellular Distance Node. The major difference from both is. Cellular Value can be considered a Voronoi diagram, since it outputs the value of the nearest point. While, Cellular Distance outputs the distance to the nearest point, which in the end results in a grayscale texture. Such can be seen in the previous Worley Noise Value functions.

<img width="300" alt="CellDist0-1" src="https://github.com/user-attachments/assets/b5e7c8e0-e449-453a-bf44-2a78b303b3f9" />
<img width="330" alt="Screenshot_CellDist0-10" src="https://github.com/user-attachments/assets/4556e036-101a-4098-a176-96de8722ca56" />

As for everyone struggling to generate anything with that Node. Outputs like following won't generate anything without extra modifiers. As stated at min and max. The brighter the texture, the more likely it will be air. So if even the darkest gray in such a texture can be considered air, no block will be generated. Because of that, another subtract Node will be required. In the example of the Plugin, a subtract Node with Float 1 was applied.

<img width="300" alt="CellDist0" src="https://github.com/user-attachments/assets/236aef32-be2e-430b-86fa-7d917fb955b0" />
<img width="330" alt="Screenshot_CellDist0Sub1" src="https://github.com/user-attachments/assets/590617ee-5c74-4001-beff-4626b922409e" />

With that in mind, we have three other inputs. Distance Index 0, Distance Index 1 and Return Type. Distance Index 0 and 1 are two inputs regarding the distance to the n nearest point. Again, 0 being the nearest point distance and 1 the second nearest. Return Type on the other hand can be set to just output Distance Index 0 or a simple modification of Distance Index 0 with Distance Index 1. Such can be addition, subtraction, multiplication and division.

### Cellular Lookup
And lastly, Cellular Lookup. Unlike the other Cellular Nodes, the Cellular Lookup Node doesn't directly generate noise. Instead, it creates an internal Voronoi diagram. How it works is quite simple. It again uses the Jitter Modifier to make a Voronoi diagram and afterward takes a sample of each cell region from the input Noise, and converts the whole region with that sample.

<img width="300" alt="SimplexLookUp0,1f" src="https://github.com/user-attachments/assets/d6456022-6499-4b53-82c9-3e3f314c63b6" />
<img width="330" alt="Screenshot_SimplexLookUp0,1f0" src="https://github.com/user-attachments/assets/a626f0d5-0b99-4633-94f2-239d6d51e987" />

Now to the frequency modifier. To best explain this, please look at the following images demonstrating it going from 0.12 to 0.18 in steps of 0.02.

<img width="150" alt="LookUp0,12f" src="https://github.com/user-attachments/assets/82a4c966-ec77-4ff5-9569-ec6ae7050a91" />
<img width="150" alt="LookUp0,14" src="https://github.com/user-attachments/assets/d4b59aba-59e6-4638-a62a-1cd1b4df5cf9" />
<img width="150" alt="LookUp0,16" src="https://github.com/user-attachments/assets/ed034bda-95e1-4fe5-a9d3-3ab669d814cd" />
<img width="150" alt="LookUp0,18" src="https://github.com/user-attachments/assets/0c9ec3e6-dd77-4321-9e21-6aa48c9c42c1" />

As can be seen, the higher the frequency, the less smooth it becomes. While for example, at a frequency of 1 it already can be considered random.

<img width="300" alt="SimplexLookUp1f" src="https://github.com/user-attachments/assets/f433d017-21c9-43de-8b69-64325d70e6b3" />
<img width="330" alt="Screenshot_SimplexLookUp1f0" src="https://github.com/user-attachments/assets/5573139a-3c1e-4d33-97f9-28fcfd1009ef" />

## Fractal
In this section, we’ll look at three types of fractal modifiers: FBm, Ridged, and Ping Pong. While they share most of the same control parameters, they differ significantly in how they process the input noise. Because of that, I will first go into more detail about the shared features and factors, and afterward showcase the differences in more detail.

### Shared Features
Beginning with the main point of such a fractal. Fractals work by layering multiple iterations (We will call those echos later on) of the input noise, often referred to as octaves, each with changing frequency and amplitude. 

The major four factors each of them shares, do mostly the same, independent in whatever node they are located. Following those said factors:

Gain: Controls the amplitude (intensity) of each successive octave. Higher gain means more influence from later octaves.

Weight Strength: Applies a weighting effect to earlier octaves, influencing the overall balance of the final output. Often set to 0 for a more neutral blend.

Octaves: The number of noise layers applied. More octaves result in more detail, but also increase computational cost.

Lacunarity: Controls how much the frequency increases with each octave. A lacunarity of 2 doubles the frequency with each layer.

Any additional parameters specific to a certain fractal type will be explained in their respective sections. Furthermore, said fractals will be showcased with a Perlin input and a later added Position Output (0,0,1). If not said otherwise, the default parameters will be:

Gain: 0.75

Weight Strength: 0

Octaves: 3

Lacunarity: 2

### FBm
The most simple of the three. Its purpose is to just apply the same noise multiple times. This can be used to create pretty smooth natural landscape for all purposes.

<img width="300" alt="FBmFastNoise" src="https://github.com/user-attachments/assets/91085d9d-1928-4c5a-b86a-8cc7e1ff62ef" />
<img width="330" alt="Screenshot_DefaultFBm0" src="https://github.com/user-attachments/assets/e11ba311-da2c-4393-b4e7-5e1d319697e0" />

### Ridged
Ridged fractals also layer noise like FBm, but with a key difference. The noise value is inverted and offset before being added, which in results creates more sharp valley, peaks and canyons. This can to be used to create vein like structures.

<img width="300" alt="RidgedFastNoise" src="https://github.com/user-attachments/assets/f39f9f0f-202c-4cd4-8958-16d184256826" />
<img width="330" alt="Screenshot_DefaultRidged0" src="https://github.com/user-attachments/assets/e583dc51-b6e9-42eb-928e-7bbd2fc04a1c" />

### Ping Pong
As the name suggest, Ping Pong applies a mirrored threshold effect that repeatedly reflects the noise values between a fixed range, creating wavy patterns. This produces a metallic, rippling look, like light reflecting off crumpled foil or water. These created waves can be set via the extra factor Ping Pong Strength, as default 2.

<img width="300" alt="PingPongfastNoise" src="https://github.com/user-attachments/assets/b29dbe49-ea04-4730-82e9-6d192111e6b3" />
<img width="330" alt="Screenshot_DefaultPingPong0" src="https://github.com/user-attachments/assets/808cb67d-5ffe-4b10-abf9-e6109fae6ac9" />

To further show the difference between the modifications of each factor. The three fractals will be showcased in the following order: FBm, Ridged, Ping Pong. As said before. If a factor is not stated, the default will be considered.

<img width="220" alt="Screenshot_DefaultFBm0" src="https://github.com/user-attachments/assets/c4870b5f-2696-4cd9-9152-529075a52e14" />
<img width="220" alt="Screenshot_DefaultRidged0" src="https://github.com/user-attachments/assets/7c8efc38-e1df-4369-bda0-1674361f04ec" />
<img width="220" alt="Screenshot_DefaultPingPong0" src="https://github.com/user-attachments/assets/bf6927fb-86d4-45d9-a680-edd78c28e0b7" />

### Gain
Gain: 0.5

<img width="220" alt="Screenshot_0,5GFBm0" src="https://github.com/user-attachments/assets/f4e347df-fef9-45be-954c-d0421edf6e35" />
<img width="220" alt="Screenshot_0,5GRidged0" src="https://github.com/user-attachments/assets/dd7d69a6-68bc-4d9a-a1ec-22ca15fb0164" />
<img width="220" alt="Screenshot_0,5GPP0" src="https://github.com/user-attachments/assets/51a6e339-b851-41c0-9f99-ce2c57f983d1" />

Gain: 1.0

<img width="220" alt="Screenshot_1GFBm0" src="https://github.com/user-attachments/assets/1f2b7712-21bd-46d5-9887-87b0e913d9aa" />
<img width="220" alt="Screenshot_1GRidged0" src="https://github.com/user-attachments/assets/872e7fda-8601-4b7b-8e0b-6ca53459a875" />
<img width="220" alt="Screenshot_1GPP0" src="https://github.com/user-attachments/assets/4ed2c865-46b5-4c84-99f8-c5b4250642c7" />

### Weighted Strength
Weighted Strength: 0.5

<img width="220" alt="Screenshot_0,5WSFBm0" src="https://github.com/user-attachments/assets/e3d35432-f8a4-4583-9150-685715c8fac0" />
<img width="220" alt="Screenshot_0,5WSRidged0" src="https://github.com/user-attachments/assets/be9ce055-61b4-40f4-9612-a2ca9c87e9a6" />
<img width="220" alt="Screenshot_0,5WSPP0" src="https://github.com/user-attachments/assets/d9ea8fe0-84fa-463c-928a-559ce52b83d5" />

Weighted Strength: 1.0

<img width="220" alt="Screenshot_1WSFBm0" src="https://github.com/user-attachments/assets/1e766720-4587-449c-9734-9df6ba6e02bb" />
<img width="220" alt="Screenshot_1WSRidged0" src="https://github.com/user-attachments/assets/e22f34d4-55b5-4039-bf0b-c5cef100fffe" />
<img width="220" alt="Screenshot_1WSPP0" src="https://github.com/user-attachments/assets/04d487fd-2f9a-476b-8ed8-cf7a5ab35d19" />

### Octaves
Octaves: 5

<img width="220" alt="Screenshot_5OFBm0" src="https://github.com/user-attachments/assets/2a8e926e-e8ab-49bd-b7c1-ab0a5afc901c" />
<img width="220" alt="Screenshot_5ORidged0" src="https://github.com/user-attachments/assets/e8824efc-84aa-4aee-9412-4c3decfa7b76" />
<img width="220" alt="Screenshot_5OPP0" src="https://github.com/user-attachments/assets/aaa68552-1edd-490b-87b6-b58ee1dffe8b" />

Octaves: 8

<img width="220" alt="Screenshot_8OFBm0" src="https://github.com/user-attachments/assets/21879036-0404-4110-9808-324920f425b4" />
<img width="220" alt="Screenshot_8ORidged0" src="https://github.com/user-attachments/assets/81807f70-fe56-4056-8cfb-1f29fda7cf56" />
<img width="220" alt="Screenshot_8OPP0" src="https://github.com/user-attachments/assets/5bc0cf4e-3536-4087-873e-c657f529bf2e" />

### Lacunarity
Lacunarity: 1.0

<img width="220" alt="Screenshot_1LFBm0" src="https://github.com/user-attachments/assets/beafad0b-5bba-4738-ab1c-e1f1c027ee45" />
<img width="220" alt="Screenshot_1LRidged0" src="https://github.com/user-attachments/assets/ad293f91-903e-4bf0-bc07-c469f3123b0f" />
<img width="220" alt="Screenshot_1LPP0" src="https://github.com/user-attachments/assets/94fbd3bb-72b9-4389-ad52-90e32dac8fb4" />

Lacunarity: 3.0

<img width="220" alt="Screenshot_3LFBm0" src="https://github.com/user-attachments/assets/31eb4093-4fde-4846-afe7-197b02023789" />
<img width="220" alt="Screenshot_3LRidged0" src="https://github.com/user-attachments/assets/2d0a9262-0479-4bbc-9a75-d1436cd6c854" />
<img width="220" alt="Screenshot_3LPP0" src="https://github.com/user-attachments/assets/ba1ca3f2-6d17-4410-a96d-fc217136c2c6" />

### Ping Pong Strength (Only Ping Pong Fractal)
Ping Pong Strength from 1 to 3

<img width="220" alt="Screenshot_1PPStrength0" src="https://github.com/user-attachments/assets/ae2fbbb4-e611-4d16-8859-c18320ce436a" />
<img width="220" alt="Screenshot_DefaultPingPong0" src="https://github.com/user-attachments/assets/bf6927fb-86d4-45d9-a680-edd78c28e0b7" />
<img width="220" alt="Screenshot_3PPStrength0" src="https://github.com/user-attachments/assets/27c28582-6cee-4f6f-be36-bc76686daef7" />

## Domain Warp
Domain warping is one of the final, manipulation techniques in our toolkit. Typically, when sampling noise, we provide input coordinates (e.g., X, Y, Z). But what if we distort those coordinates before feeding them into the noise function? That’s exactly what domain warping does. One could think of it like adding a function around the coordinates f(x,y,z) to enhance the input. This technique can produce more dynamic, flowing, or swirled patterns, ideal for simulating turbulence, fluid motion, or natural terrain variation.

FastNoise2 typically supports multiple types of domain warping, but due to current limitations, only the Domain Warp Gradient node is available or stable in our workflow.

### Domain Warp Gradient
Domain Warp Gradient offsets the input coordinates using a directional gradient, typically derived from another noise or gradient function, to distort the original input. This can create effects like swirls, waves, or turbulence depending on how it’s configured. 

The key parameters are Warp Amplitude (default: 1.0) and Warp Frequency (default: 0.5).

<img width="660" alt="Screenshot_DefaultDomainWarp0" src="https://github.com/user-attachments/assets/30f350c2-9fee-4405-869c-301395e58d2f" />

Increasing the Warp Amplitude intensifies how far the input coordinates are displaced, making the distortion more pronounced. Raising the Warp Frequency, on the other hand, increases how rapidly the distortion changes across space, leading to tighter, more frequent warps.

Warp Amplitude 0.5 and 2

<img width="330" alt="Screenshot_DomainWarp0,5A0" src="https://github.com/user-attachments/assets/21519cb7-d76f-4227-a859-65becda5a4c9" />
<img width="330" alt="Screenshot_DomainWarp2A0" src="https://github.com/user-attachments/assets/e1af048d-82cf-4174-a941-7cac8e3a9bdf" />

Frequency 0.25 and 1

<img width="330" alt="Screenshot_DomainWarp0,25F0" src="https://github.com/user-attachments/assets/023cf806-7f97-4c1e-ae88-f673d60637aa" />
<img width="330" alt="Screenshot_DomainWarp1F0" src="https://github.com/user-attachments/assets/e0a8951a-2ac8-44a2-ab36-31b8a0edb38d" />

## Further Modifications
In this final section, we’ll look at several miscellaneous nodes, useful tools and modifiers that don’t fit cleanly into earlier categories, but are helpful in many cases.

### Dimension
This node allows you to either add or remove dimensions from a noise signal. For example, you can convert a 3D noise into 2D, or expand 2D noise into 4D. In FastNoise2, many nodes support a fourth dimension (W), often used for animation or time-based transitions. However, because our plugin doesn’t support runtime biome changes, we’ve disabled the W dimension for simplicity. Still, the Dimension node allows you to work with 1D, 2D, 3D, or even 4D noise, though the fourth dimension (W) currently cannot be modified.

### Generator Cache
While this node doesn’t modify the noise itself, it stores (or caches) the result of a noise graph at that point. Since complex graphs can be computationally expensive to evaluate repeatedly, using a Generator Cache can significantly improve performance, especially when reusing the same noise in multiple places.
Since the Cache is locally created, its most optimal usage, is if a certain Node is used multiple times in a singular graph.

### Remap
This node is pretty useful for rescaling values from one range to another. Its only limitation is that it requires you to know (or estimate) the minimum and maximum of the input values. Especially if a value needs to be changed into a more optimal usage case. For example, if one wants the exact same opposite of a current output. It can be reached with the remap function and an input of, for example: (0,1) to (1,0). This will in the end flip dark and bright values, or Blocks and Air.

### Terrace
The Terrace node transforms smooth noise into stepped layers, creating plateau-like structures. With the factor multiplier, one can set the step interval to be taken, and with Smoothness, the sharpness of those same steps. Perfect to make an ideal Golf Course!

To show this in more detail. The default will be a Multiplier: 3 and Smoothness: 1

<img width="660" alt="Screenshot_DefaultTerrace0" src="https://github.com/user-attachments/assets/a423fcb4-18bb-4da9-beb7-78c0621f4749" />

With Multiplier 1 and 5

<img width="330" alt="Screenshot_Terrace1M0" src="https://github.com/user-attachments/assets/fa4dc798-4169-42a7-bd92-d57106c45815" />
<img width="330" alt="Screenshot_Terrace5M0" src="https://github.com/user-attachments/assets/2eb5fee3-62b4-43ea-8b8d-ead049c143ae" />

And Smoothness 0 and 2

<img width="330" alt="Screenshot_Terrace0S0" src="https://github.com/user-attachments/assets/ed97ebc9-8e1f-452a-92b7-59f864c3957d" />
<img width="330" alt="Screenshot_Terrace2S0" src="https://github.com/user-attachments/assets/951010d1-2333-4b46-8b79-a0bb68e4a0c3" />

# After word
This roughly concludes this overall guide. Since going into more detail about many of the functions and modifications took more space than approximated, further examples will be showcased in their own Tab for an easier separation and usage.

Plus, for more information about FastNoise2, feel free to visit the official [FastNoise2 Git](https://github.com/Auburn/FastNoise2) or even sponsoring it. It has been a huge help in creating this plugin.

## Where to go next

- **Build biomes from these noise patterns**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Author noise visually inside Unreal**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor).
- **Where the noise plugs into the generator**: [WorldGen Config Window, Shaping group](WorldGen-Config-Window#shaping) for global fields and [Biome Configurations](Biome-Configurations) for the per-biome fields.
- **Plugin's FastNoise2 integration overview**: [FastNoise2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/FastNoise2).
