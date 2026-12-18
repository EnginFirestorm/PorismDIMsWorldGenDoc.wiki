# Simple Modification

> This is the second part of [A Guide about Noise Modification](A-Guide-about-Noise-Modification). The first part introduces the noise types, the CamCube example and the basic generators, the third part goes on with [advanced modifications](A-Guide-about-Advanced-Noise-Modification). The [note on node names](A-Guide-about-Noise-Modification#about) from the first part applies to the pictures here as well.

The [Noise Types](A-Guide-about-Noise-Modification#important-noise-types) from the first part, Perlin, Simplex, Value and Cellular (here with Euclidean Squared), can each be generated and shown with a single node. 

<p>
<img align="top" width="165" alt="Screenshot_NoiseX1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-noise-x1.png" />
<img align="top" width="165" alt="Screenshot_SimplexX1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-simplex-x1.png" />
<img align="top" width="165" alt="Screenshot_CellNoise" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-cell-noise.png" />
<img align="top" width="165" alt="Screenshot_ValueNoise" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-value-noise.png" />
</p>

## Domain Axis Scale
Perlin is somewhat hard to see here, while the others mostly are visible. The reason can be a wrong scaling or translation. If we add another node, the Domain Axis Scale, we can adjust the scaling and show the Noise, for example, 2 or 10 times smaller.

<p>
<img align="top" width="330" alt="Screenshot_NoiseX2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-noise-x2.png" />
<img align="top" width="330" alt="Screenshot_NoiseX10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-noise-x10.png" />
</p>

It is important to know that the scaling works the other way round than one might expect. A bigger factor makes the Noise look smaller, and a smaller factor makes it look bigger.

With the Perlin scaled, slight differences between Perlin and Simplex become visible. Both share the same idea, but Perlin looks more organic, while Simplex is much more efficient in higher dimensions. As a downside, Simplex lacks the small irregularities. It often results in more regular, rounded patterns, almost like capsule-shaped gradients. Still, it's a reasonable trade-off for the more efficient evaluation. For now we will keep working with the Perlin and modify each of its axes.

<p>
<img align="top" width="220" alt="Screenshot_X10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-x10.png" />
<img align="top" width="220" alt="Screenshot_Y10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-y10.png" />
<img align="top" width="220" alt="Screenshot_Z10" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-z10.png" />
</p>

## Noise on a plane
To showcase some other simple modifications, we first combine the Noise with a [Position Output](A-Guide-about-Noise-Modification#position-output) (0,0,1). This output, which we will call the Plane from now on, separates space into two halves. Two axes stretch to infinity, while the last axis, in this case Z, only stretches downwards.

<p><img width="660" alt="Screenshot_HorizontalPlane" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-horizontal-plane.png" /></p>

Now we can combine the Noise and Plane via an add node and generate a new output. The process behind it is pretty simple. Every smallest unit of the Noise is applied to the matching smallest unit of the space. So if a Noise function returns, for example, a scalar or a vector (1, 0, 1) at position (100, 100, 0), and we use that value to modify the position or height of the geometry, the output shifts or deforms accordingly. Here are Perlin, Simplex and CellularValue MaxAxis:

<p>
<img align="top" width="220" alt="Screenshot_Perlin" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin.png" />
<img align="top" width="220" alt="Screenshot_Simplex" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-simplex.png" />
<img align="top" width="220" alt="Screenshot_MaxAxis" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-max-axis.png" />
</p>

Interestingly, we now only have the modified plane, without any useless Noise traces. The reason is that Noise itself is only a modifier. If we add it to something that exists, like a plane, the output only shows that plane in its modified form. We can use that to showcase some other modifications.

## Domain Offset
That's why we continue with the offset, or translation. Just like the scale before, a translation can be applied on each axis. It is important where the translation is applied. Applied after the add node, it moves everything together. Applied before it, for example as a Z translation between the Noise and the add node, it moves only the Noise against the plane and so changes the whole output.

<p>
<img align="top" width="220" alt="Screenshot_PerlinXT" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-xt.png" />
<img align="top" width="220" alt="Screenshot_PerlinYT" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-yt.png" />
<img align="top" width="220" alt="Screenshot_PerlinZT" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-zt.png" />
</p>

## Domain Rotate
The same goes for rotation. Yaw, Pitch and Roll (or Horizontal, Vertical and Roll) are our main factors. We apply them again only to the Noise, before the add node. As expected, Yaw still shows the plane we modified earlier, while Pitch and Roll generate a completely different plane. The reason is that the Noise is rotated around one axis, so the part of the Noise that was visible before changes with the rotation.

<p>
<img align="top" width="220" alt="Screenshot_PerlinYaw" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-yaw.png" />
<img align="top" width="220" alt="Screenshot_PerlinPitch" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-pitch.png" />
<img align="top" width="220" alt="Screenshot_PerlinRoll" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-roll.png" />
</p>

## Max & Min
After scale, translation and rotation, the next operations are max and min. Before going into more detail about what they do, here they are applied to the horizontal plane and the modified plane, max on the left and min on the right.

<p>
<img align="top" width="330" alt="Screenshot_PerlinMax" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-max.png" />
<img align="top" width="330" alt="Screenshot_PerlinMin" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-min.png" />
</p>

The interesting thing about those two is that at first glance they seem switched. Normally, max prefers the higher value and min the lower, and even though it does not look like it, that is exactly what happens. They seem switched because of the value that max and min compare. One could think of it as the x, y and z value of each unit. But especially in higher dimensions, a lot of performance would be wasted on extra max and min statements for each axis. So the value that counts is more like visibility, meaning whether the unit is a block or empty.

This can especially be seen in the FastNoise2 NoiseTool.

<p>
<img align="top" width="200" alt="FastNoise2max" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/fast-noise2max.png" />
<img align="top" width="200" alt="Horizontal" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/horizontal.png" />
<img align="top" width="200" alt="FastNoise2min" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/fast-noise2min.png" />
</p>

The horizontal plane can be considered a separation of Black (0) and White (1) with a border in between, while max and min each show more grayscale levels of their own. Now look back at the 3D max and min from before. Max chooses the highest number, and everything above the horizontal plane has a value high enough to count as air, so it only makes sense that max cuts off everything above the plane. The same reasoning holds for min.

## Resonance
And as a last simple modification, resonance between two Noises. So far we experimented with only one Noise and a horizontal plane. What if we now use two modified horizontal planes and add them together?

<p>
<img align="top" width="330" alt="Screenshot_Perlin" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin.png" />
<img align="top" width="330" alt="Screenshot_MaxAxis" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-max-axis.png" />
</p>

Take these two, a modified Perlin plane and a MaxAxis Cellular plane. Adding them adds their values at every point and creates an interference, which may be constructive or destructive. That leads to these statements:

In places where Perlin is low and Cellular is high, the result is medium or high.
In places where both are low, the result is low.
In places where they cancel or form ridges with drops, you get sudden cliffs or tunnels.

<p><img width="660" alt="Screenshot_PerlinAndMaxAxis" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-and-max-axis.png" /></p>

In some cases this works in our favor, in others it does not. Where it does not, another solution might work: using max and min on those two modified planes. That may create a pattern that suits the current project.

<p>
<img align="top" width="330" alt="Screenshot_PerlinMaxAxisMax" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-max-axis-max.png" />
<img align="top" width="330" alt="Screenshot_PerlinMaxAxisMin" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-max-axis-min.png" />
</p>

Finally, after changing the scale of one of them, we get our first pretty interesting noise: a modern looking city in the mountains.

<p><img width="660" alt="Screenshot_PerlinMaxAxisMinScale" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Noise-Modification/screenshot-perlin-max-axis-min-scale.png" /></p>

To wrap up the simple modifications: even with only these, it is possible to create fascinating terrain. The one thing to watch, just as when making a game, is the order of tasks and functions. As shown before, a translation, a scale or a rotation each give a different result depending on whether they sit before or after an add node. With that in mind, this part of the guide is concluded.

## Where to go next

- **Cellular nodes, fractals and domain warp**: [A Guide about Advanced Noise Modification](A-Guide-about-Advanced-Noise-Modification), the third part of this guide.
- **Back to the noise types and the basic generators**: [A Guide about Noise Modification](A-Guide-about-Noise-Modification), the first part.
- **See what a graph builds while you change it**: [Noise Preview](Noise-Preview).
