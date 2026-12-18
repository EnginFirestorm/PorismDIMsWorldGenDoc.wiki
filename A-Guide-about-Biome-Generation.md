# Important to Know!
The Noise System can be overwhelming at first. To simplify your workflow, it's recommended to use the "[Gen Only Test](Debug-Tools#gen-only-test)" feature on the [World Section, Shaping group](WorldGen-Config-Window#shaping) of the WorldGen Config Window. This setting allows you to display only the specific Noise being worked on, which is especially useful when testing or debugging. The [Noise Preview](Noise-Preview) window gives you the same isolated look in a tab next to the graph, without touching the world's settings.

<p><img width="436" alt="The Shaping group on the World page of the WorldGen Config Window with a noise string in the Gen Only Test field, the row marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/gen-only-test.png" /></p>

Most of the examples provided later will focus on specific steps taken to reach an output. If you're looking for a deeper understanding of Noise Modifications, refer to “[A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification)”.

## Reminder
Be cautious when testing certain types of Noise. Some, such as "[White Noise](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification#white-noise)" or highly detailed Noise, can cause Unreal Engine to crash due to excessive RAM usage. These types of Noise should only be used for internal checks or operations that do not require visual representation.

If an image cannot be read, please open it in another tab. Most images were downscaled for the wiki format.

> **A note on node names.** This guide predates the [FastNoise2 v1.1.1 update](FastNoise2#the-v111-update), so its screenshots show the old ones. *Position Output* is now **Gradient**, *OpenSimplex2* is **Simplex**, and *OpenSimplex2S* is **SuperSimplex**. The nodes behave the same, only the names moved. The current palette is on [Blueprint Noise Editor](Blueprint-Noise-Editor#the-node-palette).

## Difference between Biome and Domain in the Noise System
A Biome represents the visible parts of the generated world, such as cliffs, mountains, or deserts.

A Domain, on the other hand, defines the area where its Biome is allowed to generate. Think of it like a boundary, it prevents biome generation beyond its range.

The key difference between Biome and Domain lies in their output behavior. As described in the “[Max & Min](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Simple-Noise-Modification#max--min)” section:

A low output, zero or below, results in a Block.
A high output, above zero, results in Air.

A Biome is only visible when the output is low, whereas a Domain requires a high output to generate its Biome within its boundaries.

<p><img width="582" alt="One noise graph read in the two ways. As the noise of a biome it builds blocks where its value is zero or below (red) and leaves air above zero (blue). As a Domain the same graph lets its biome generate where the value is above zero (white) and keeps it out everywhere else (black)" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/biome-and-domain.jpg" /></p>

## How to Tell if You're Inside or Outside a Noise
To determine whether you're inside or outside a Noise, inspect one of its walls. From the outside, it usually appears as a flat wall or terrain, depending on the context. From the inside, there are typically two indicators:

One-sided material (unless you changed it): the wall is invisible from the inside, because the material is only applied to one face.

Chunk fragments: these are floating pieces of material that may appear between chunks. They are normally created by the “[Render Chunk Border](LOD-and-View-Range#render-chunk-border)” feature to ensure a connection between different LODs. They are visible from the inside, but not from the outside.

![HowToKnowIfInside](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/how-to-know-if-inside.png)

# Example Domain Shapes
Now that we've covered the difference between a Domain and a Biome, let's explore some common, all-purpose Domain shapes that you can use in your World Generator.

## Square Prism
The first on the list is a prism in the form of a square. It can be created using four different Position Outputs to form the square's borders. Depending on the rotation, two of its sides will stretch to infinity. You can control which sides stretch by setting their corresponding values to 0 in all four Position Outputs.

<p><img width="800" alt="Screenshot_SquarePrismDomain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-square-prism-domain.png" /></p>

<p><img width="800" alt="Screenshot_SquarePrismDomain2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-square-prism-domain2.png" /></p>

<p><img width="800" alt="SquarePrismBP" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/square-prism-bp.png" /></p>

## Square Cone
The Square Cone is very similar to the Square Prism. It also uses four Position Outputs, but with the key difference of a second axis multiplier. This second axis must be set consistently across all four Position Outputs to maintain the correct form.

<p><img width="800" alt="Screenshot_SquareConeDomain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-square-cone-domain.png" /></p>

<p><img width="800" alt="Screenshot_SquareConeDomain2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-square-cone-domain2.png" /></p>

<p><img width="800" alt="SquareConeBP" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/square-cone-bp.png" /></p>

## Cube
To remove the infinite stretch on any axis and fully enclose the shape, you can transform the Square Prism into a Cube. This is done by adding two more Position Outputs, creating borders in the remaining directions.

<p><img width="800" alt="Screenshot_CubeDomain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-cube-domain.png" /></p>

<p><img width="800" alt="Screenshot_CubeDomain2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-cube-domain2.png" /></p>

<p><img width="800" alt="CubeBP" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/cube-bp.png" /></p>

## Sphere
If you’re aiming to create a planet-like or asteroid-like shape, a Sphere is the perfect choice. The key is how you use the Distance to Point function. Normally, you might subtract a constant from Distance to Point. For a sphere, reverse the operation: subtract Distance to Point from a constant. This inversion flips the output and creates a rounded, closed domain ideal for spherical shapes.

<p><img width="800" alt="Screenshot_SphereDomain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-sphere-domain.png" /></p>

<p><img width="800" alt="SphereBP" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/sphere-bp.png" /></p>

## Shell
As the name suggests, the Shell Domain allows you to create a hollow, shell-like structure. To do this:

Define an outer and inner shape.

Use a Max function for one and a Min for the other.

Subtract Max from Min to create the shell effect.

In the example, this technique is used to generate a spherical shell, but it can be applied to many other shapes as well.

<p><img width="800" alt="Screenshot_ShellDomain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-shell-domain.png" /></p>

<p><img width="800" alt="ShellBP" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/shell-bp.png" /></p>

# Example Biome
Now that we've covered the foundations of Noise Modification and Domain Usage, let's dive into creating a complete Biome.

## IslandPy
This first example generates a flying island. It uses two Biomes with multiple Domains. One Biome generates the surface. The other creates a volcano-shaped mountain.

To showcase all details, this example does not use LOD. For use in a runtime setting, it’s highly recommended to enable LOD and tweak the chunk size for optimal performance.

<p><img width="800" alt="Screenshot_IslandPy" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-island-py.png" /></p>

### Surface
We begin with the surface and its Domain. The Surface Domain is a mix of a Square Prism and Square Cone, creating a hopper-like area where the Biome will be rendered. Adding a Position Output gives us the basic visible structure.

<p><img width="800" alt="Screenshot_SurfaceDomain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-surface-domain.png" /></p>

Next, we add terrain features using the Terrace Node. This will be filled with Input: Perlin Noise, Multiplier: 5 and Smoothness: 1. This creates step-shaped hills, which are added to the Position Output.

<p><img width="800" alt="Screenshot_SurfaceTerrace" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-surface-terrace.png" /></p>

To make the terrain more natural, we blend the terrace with a FBm. This again will be filled with the same Perlin, Gain: 0.75, Weighted Strength: 0.5, Octaves: 3 and Lacunarity: 2. We combine the FBm and Terrace using a Min Node, and then add it to the Position Output.

<p><img width="800" alt="Screenshot_SurfaceFBmTerrace" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-surface-fbm-terrace.png" /></p>

For the final enhancement of the surface, we introduce roughness using a Cellular Value with the Hybrid distance function. This will be multiplied by 0.015 to keep the effect subtle and scaled by 5 for broader impact. To make it less predictable, we apply a Domain Warp with Amplitude: 1.5 and Frequency: 1.0.

<p><img width="800" alt="Screenshot_SurfaceFull" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-surface-full.png" /></p>

With that, our surface biome is complete. Now we'll move on to the mountain, which will be created using a separate Biome and Domain to improve performance.

<p><img width="800" alt="SurfaceIslandPy" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/surface-island-py.png" /></p>

### Volcano Mountain
We start by creating two spheres. A wider sphere for the base. A taller sphere for the peak. These are combined using a Smooth Min, with adjusted offsets for better positioning. The final shape is multiplied by 5 to give it more impact and elevation over the previous surface.

<p><img width="800" alt="Screenshot_SoloMountain" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-solo-mountain.png" /></p>

Next, we carve out a hole at the top to resemble a volcano crater. To do that, we first create a Domain Sphere, scale and translate it to align with the crater's position, use a Max with the original mountain before the translation and apply a Min Float to the mountain for a smoother transition.

<p><img width="800" alt="Screenshot_SoloMountainHole" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-solo-mountain-hole.png" /></p>

To match the surface style, apply the same enhancement layer (Cellular Value Hybrid + Domain Warp) to the mountain.

<p><img width="800" alt="Screenshot_MountainFull" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-mountain-full.png" /></p>

And with that, the mountain Biome is complete too.

<p><img width="800" alt="MountainIslandPy" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/mountain-island-py.png" /></p>

<p><img width="800" alt="MountainHoleAndDetailsIslandPy" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/mountain-hole-and-details-island-py.png" /></p>

<p><img width="800" alt="MountainReturnIslandPy" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/mountain-return-island-py.png" /></p>

### Finalizing the Biome
Now that the Biome's structure is complete, we move on to materials and mesh. First we will apply the main material across the entire Biome. Afterward  the volcano is split into two sections, gray for the mountain body and black for the top.

Additional materials and mesh are later applied using the `TopLayer` [Scan Type](Biome-Configurations#scan-type) (for layering) and White Noise (for a scattered/sprinkled effect)

<p><img width="896" alt="The biome Surface of the IslandPy example in the WorldGen Config Window: the stage Universal - Material 2 opened, and its first instruction in the detail editor with Scan Type TopLayer and a Scan Range of 2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/islandpy-toplayer-instruction.png" /></p>

<p><img width="800" alt="Screenshot_IslandPyView1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-island-py-view1.png" /></p>

<p><img width="800" alt="Screenshot_IslandPyView2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-island-py-view2.png" /></p>

## Desert Arena
This second example generates a desert arena with an extra flying island in the center. It uses multiple Biomes: two that are material based and two that are modification based. Together, these Biomes shape the desert, add a cut, enhance the height, and finally place the floating island.
As before, the example does not make use of LOD in order to show all details clearly. For runtime use, enabling LOD and adjusting the chunk size is recommended for better performance.

<p><img width="800" alt="Screenshot_DesertArenaFull" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-full.png" /></p>

### Surface
The foundation begins with a prism-shaped Domain, which makes it possible to adjust the height dynamically along the borders. Once the Domain is set up, the surface is formed using a mixture of a Ridged fractal on OpenSimplex2 and an FBm on Perlin. This combination produces a strange, egg-like landscape, which might not look appealing on its own but serves as a strong base for Domain Warp effects.

<p><img width="800" alt="Screenshot_DesertArenaSurfaceOnlyEggland" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-surface-only-eggland.png" /></p>

A Domain Warp is then applied to the terrain, producing flowing, flower petal-shaped waves that spread across the entire arena.

<p><img width="800" alt="Screenshot_DesertArenaSurfaceOnlyFlowerPetal" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-surface-only-flower-petal.png" /></p>

To make the dunes appear more natural and detailed, a Cellular Distance function is added as a final touch. This extra layer of detail makes the surface look more organic and adds depth to the desert floor.

<p><img width="800" alt="Screenshot_DesertArenaSurfaceOnly" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-surface-only.png" /></p>

<p><img width="800" alt="DesertArenaSurfaceOnlyBP1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-surface-only-bp1.png" /></p>

<p><img width="800" alt="DesertArenaSurfaceOnlyBP2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-surface-only-bp2.png" /></p>

<p><img width="800" alt="DesertArenaSurfaceOnlyBP3" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-surface-only-bp3.png" /></p>

### Cut
To give the map a stronger sense of variation, a V-shaped cut with steps is introduced, carving out a river valley. To keep the cut from dominating the terrain too much, a Max Float is applied to filter for air, and a Multiply Float is used to strengthen only the intended areas.

<p><img width="800" alt="Screenshot_DesertArenaOnlySurfaceAndCutLineTopDown" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-only-surface-and-cut-line-top-down.png" /></p>

While the cut works functionally, its straight edges look artificial. To make it blend more naturally into the environment, the same Ridged OpenSimplex2 and Domain Warp used on the surface are applied here as well. This transforms the cut into something more organic and believable.

<p><img width="800" alt="Screenshot_DesertArenaSurfaceOnlyAndCutTopDown" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-surface-only-and-cut-top-down.png" /></p>

<p><img width="800" alt="DesertArenaCutBP1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-cut-bp1.png" /></p>

<p><img width="800" alt="DesertArenaCutBP2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-cut-bp2.png" /></p>

<p><img width="800" alt="DesertArenaCutBP3" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-cut-bp3.png" /></p>

### Height Enhancement
The arena shape is reinforced with an additional height adjustment that spreads smoothly from the center to the borders. This is created by translating the height into a Biome, applying a Max Float of -1, and multiplying the result by itself. The squared multiplication generates rounded, smooth walls around the edges of the arena.

It is important to make these adjustments carefully. Since the function multiplies its own result, even small changes of a number are squared and have a large impact on the overall shape.

<p><img width="800" alt="Screenshot_DesertArenaNoMatAndIsland" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-no-mat-and-island.png" /></p>

<p><img width="800" alt="DesertArenaHeightBP1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-height-bp1.png" /></p>

<p><img width="800" alt="DesertArenaHeightBP2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-height-bp2.png" /></p>

### Island
The final structure is a flying island that hovers above the arena. It begins with a scaled sphere, which is then combined with a noise-based terrain to cut away the top half. Together with the earlier cut, this produces two loosely circular islands suspended above the desert.

<p><img width="800" alt="Screenshot_DesertArenanNoMatRoundIsland" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arenan-no-mat-round-island.png" /></p>

To move away from a perfectly circular look, a Cellular Value with the Hybrid distance function is applied to the island. This adds irregular details and makes the shape feel more natural.

<p><img width="800" alt="Screenshot_DesertArenanNoMatTopDown" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arenan-no-mat-top-down.png" /></p>

<p><img width="800" alt="Screenshot_DesertArenaNoMat" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena-no-mat.png" /></p>

<p><img width="800" alt="DesertArenaIslandBP1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-island-bp1.png" /></p>

<p><img width="800" alt="DesertArenaIslandBP2" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-island-bp2.png" /></p>

<p><img width="800" alt="DesertArenaIslandBP3" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-island-bp3.png" /></p>

### Finalizing the Biome
With the geometry finished, the desert arena is brought to life with materials and meshes. First, each layer receives suitable materials, which are then enhanced with mesh assignments on the upper layers. Finally, the materials are enriched with additional sources to create the intended desert style, blending the layers together into the final result.

<p><img width="896" alt="The biome Desert of the Desert Arena example in the WorldGen Config Window: the stage Universal - Mesh 2 opened, and its mesh instruction in the detail editor with Scan Type BottomLayer and a spawn noise as its Noise Filter, which scatters the meshes" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/desert-arena-mesh-instruction.png" /></p>

<p><img width="800" alt="Screenshot_DesertArena" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena.png" /></p>

<p><img width="800" alt="Screenshot_DesertArena1" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/A-Guide-about-Biome-Generation/screenshot-desert-arena1.png" /></p>

---

## Where to go next

- **The noise building blocks behind these biomes**: [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification).
- **The full biome reference, every field, every flag**: [Biome Configurations](Biome-Configurations).
- **Authoring the noise visually in Blueprint**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor).
- **Editing biomes through the visual UI**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window), the recommended way to assemble biome instructions and templates.