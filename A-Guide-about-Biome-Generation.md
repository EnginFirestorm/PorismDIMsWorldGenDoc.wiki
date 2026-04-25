# Important to Know!
The Noise System can be overwhelming at first. To simplify your workflow, it's recommended to use the "[Gen Only Test](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#gen-only-test)" feature in the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)". This setting allows you to display only the specific Noise being worked on, which is especially useful when testing or debugging.

Most of the examples provided later will focus on specific steps taken to reach an output. If you're looking for a deeper understanding of Noise Modifications, refer to “[A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification)”.

## Reminder
Be cautious when testing certain types of Noise. Some, such as "[White Noise](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification#white-noise)" or highly detailed Noise, can cause Unreal Engine to crash due to excessive RAM usage. These types of Noise should only be used for internal checks or operations that do not require visual representation.

If a Image can not be read. Please open it in another Tab. The most images were downscaled for Wiki format.

## Difference between Biome and Domain in the Noise System
A Biome represents the visible parts of the generated world—such as cliffs, mountains, or deserts.

A Domain, on the other hand, defines the area where the map is allowed to generate. Think of it like a boundary; it prevents biome generation beyond its range.

The key difference between Biome and Domain lies in their output behavior. As described in the “[Max & Min](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification#max--min)” section:

A low output results in a Block.
A high output results in Air.

A Biome is only visible when the output is low, whereas a Domain requires a high output to generate its Biome within its boundaries.

## How to Tell if You're Inside or Outside a Noise
To determine whether you're inside or outside a Noise, inspect one of its walls. From the outside, it usually appears as a flat wall or terrain, depending on the context. From the inside, there are typically two indicators:

One-sided material (if not changed otherwise), The wall, is invisible from the inside because the material is only applied to one face.

Chunk fragments, These are floating pieces of material that may appear between chunks. Those are normally created by the “[Render Chunk Border](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#render-chunk-border)” feature to ensure a connection between different LOD. They are visible from the inside, but not from the outside.

![HowToKnowIfInside](https://github.com/user-attachments/assets/e369a0ea-cb0a-4552-9812-58584fdfe332)

# Example Domain Shapes
Now that we've covered the difference between a Domain and a Biome, let's explore some common, all-purpose Domain shapes that you can use in your World Generator.

## Square Prism
The first on the list is a prism in the form of a square. It can be created using four different Position Outputs to form the square's borders. Depending on the rotation, two of its sides will stretch to infinity. You can control which sides stretch by setting their corresponding values to 0 in all four Position Outputs.

<img width="800" height="450" alt="Screenshot_SquarePrismDomain" src="https://github.com/user-attachments/assets/e72227f8-3d44-4ce2-8911-ce517bf22727" />
<img width="800" height="450" alt="Screenshot_SquarePrismDomain2" src="https://github.com/user-attachments/assets/460355ff-5e97-4b35-9888-dd65f762c12a" />
<img width="800" height="400" alt="SquarePrismBP" src="https://github.com/user-attachments/assets/ce4557fd-725a-4be0-a93f-d5e5be300ffb" />

## Square Cone
The Square Cone is very similar to the Square Prism. It also uses four Position Outputs, but with the key difference of a second axis multiplier. This second axis must be set consistently across all four Position Outputs to maintain the correct form.

<img width="800" height="450" alt="Screenshot_SquareConeDomain" src="https://github.com/user-attachments/assets/e6c66a43-5b7b-47be-bc38-2102b35b1f92" />
<img width="800" height="450" alt="Screenshot_SquareConeDomain2" src="https://github.com/user-attachments/assets/2e354b55-1ddf-4c31-986f-516dd2eb8221" />
<img width="800" height="450" alt="SquareConeBP" src="https://github.com/user-attachments/assets/6bc1ae59-cec6-467f-9218-0fee8bdcf952" />

## Cube
To remove the infinite stretch on any axis and fully enclose the shape, you can transform the Square Prism into a Cube. This is done by adding two more Position Outputs, creating borders in the remaining directions.

<img width="800" height="450" alt="Screenshot_CubeDomain" src="https://github.com/user-attachments/assets/0a9d261c-bb54-4c27-b633-9f4039e9d043" />
<img width="800" height="450" alt="Screenshot_CubeDomain2" src="https://github.com/user-attachments/assets/4905d6dc-9f99-48a0-a4eb-074c6dbfa9f6" />
<img width="800" height="450" alt="CubeBP" src="https://github.com/user-attachments/assets/ae9ef9d8-5274-45e4-8327-bd55cc9b8c56" />

## Sphere
If you’re aiming to create a planet-like or asteroid-like shape, a Sphere is the perfect choice. The key is how you use the Distance to Point function. Normally, you might subtract a constant from Distance to Point. For a sphere, reverse the operation: subtract Distance to Point from a constant. This inversion flips the output and creates a rounded, closed domain ideal for spherical shapes.

<img width="800" height="450" alt="Screenshot_SphereDomain" src="https://github.com/user-attachments/assets/6ed9ce43-7236-410f-a148-c5d08f8bc165" />
<img width="800" height="400" alt="SphereBP" src="https://github.com/user-attachments/assets/729e48aa-9c12-43fb-85f9-24559d8a46f5" />

## Shell
As the name suggests, the Shell Domain allows you to create a hollow, shell-like structure. To do this:

Define an outer and inner shape.

Use a Max function for one and a Min for the other.

Subtract Max from Min to create the shell effect.

In the example, this technique is used to generate a spherical shell, but it can be applied to many other shapes as well.

<img width="800" height="450" alt="Screenshot_ShellDomain" src="https://github.com/user-attachments/assets/093b2b57-9399-4352-bc5b-2a084b46a65b" />
<img width="800" height="400" alt="ShellBP" src="https://github.com/user-attachments/assets/cbd1e992-86e2-4925-8201-1f95bbaa0031" />

# Example Biome
Now that we've covered the foundations of Noise Modification and Domain Usage, let's dive into creating a complete Biome.

## IslandPy
This first example generates a flying island. It uses two Biomes with multiple Domains. One Biome generates the surface. The other creates a volcano-shaped mountain.

To showcase all details, this example does not use LOD. For use in a runtime setting, it’s highly recommended to enable LOD and tweak the chunk size for optimal performance.

<img width="800" height="450" alt="Screenshot_IslandPy" src="https://github.com/user-attachments/assets/23a57ba0-f508-4f72-bef0-eda36731dfaf" />

### Surface
We begin with the surface and its Domain. The Surface Domain is a mix of a Square Prism and Square Cone, creating a hopper-like area where the Biome will be rendered. Adding a Position Output gives us the basic visible structure.

<img width="800" height="450" alt="Screenshot_SurfaceDomain" src="https://github.com/user-attachments/assets/08681a8d-39ca-45b6-aed6-3b1b822e2b58" />

Next, we add terrain features using the Terrace Node. This will be filled with Input: Perlin Noise, Multiplier: 5 and Smoothness: 1. This creates step-shaped hills, which are added to the Position Output.

<img width="800" height="450" alt="Screenshot_SurfaceTerrace" src="https://github.com/user-attachments/assets/264de02b-f45f-427e-92dd-f8025c9e24fe" />

To make the terrain more natural, we blend the terrace with a FBm. This again will be filled with the same Perlin, Value: 0.75, Weighted Strength: 0.5, Octaves: 3 and Lacunarity: 2. We combine the FBm and Terrace using a Min Node, and then add it to the Position Output.

<img width="800" height="450" alt="Screenshot_SurfaceFBmTerrace" src="https://github.com/user-attachments/assets/b4fa5b0d-64d4-49aa-95fd-a82aebb6da93" />

For the final enhancement of the surface, we introduce roughness using the Cellular Value Hybrid. This will be multiplied by 0.015 to keep the effect subtle and scaled by 5 for broader impact. To make it less predictable, we apply a Domain Warp with Amplitude: 1.5 and Frequency: 1.0.

<img width="800" height="450" alt="Screenshot_SurfaceFull" src="https://github.com/user-attachments/assets/3e0c70f1-82df-4cd0-a8a8-34ab87ac0ac7" />

With that, our surface biome is complete. Now we'll move on to the mountain, which will be created using a separate Biome and Domain to improve performance.

<img width="800" height="450" alt="SurfaceIslandPy" src="https://github.com/user-attachments/assets/4832c140-e04b-4963-a9fa-0ded38890804" />

### Volcano Mountain
We start by creating two spheres. A wider sphere for the base. A taller sphere for the peak. These are combined using a Smooth Min, with adjusted offsets for better positioning. The final shape is multiplied by 5 to give it more impact and elevation over the previous surface.

<img width="800" height="450" alt="Screenshot_SoloMountain" src="https://github.com/user-attachments/assets/c32d8cb0-857d-40de-9897-e6f7683f0fbf" />

Next, we carve out a hole at the top to resemble a volcano crater. To do that, we first create a Domain Sphere, scale and translate it to align with the crater's position, use a Max with the original mountain before the translation and apply a Min Float to the mountain for a smoother transition.

<img width="800" height="450" alt="Screenshot_SoloMountainHole" src="https://github.com/user-attachments/assets/923e70cc-24ad-45ee-9173-c82bad4a3c32" />

To match the surface style, apply the same enhancement layer (Cellular Hybrid + Domain Warp) to the mountain.

<img width="800" height="450" alt="Screenshot_MountainFull" src="https://github.com/user-attachments/assets/d8e51bd2-8f05-438e-a474-f7de5447227a" />

And with that, we now too have completed the mountain Biome.

<img width="800" height="450" alt="MountainIslandPy" src="https://github.com/user-attachments/assets/bb38bb21-fad6-41dd-bf88-51e4392f4651" />
<img width="800" height="450" alt="MountainHoleAndDetailsIslandPy" src="https://github.com/user-attachments/assets/e4772e9a-1104-4c05-8176-c68cddee9f4a" />
<img width="800" height="450" alt="MountainReturnIslandPy" src="https://github.com/user-attachments/assets/516edd0e-c10b-4dee-a995-30c24e343985" />

### Finalizing the Biome
Now that the Biome's structure is complete, we move on to materials and mesh. First we will apply the main material across the entire Biome. Afterward  the volcano will be split into two sections. Gray for the mountain body and Black for the top.

Additional materials and mesh are later applied using the `TopLayer` [ScanType](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#scan-type) (for layering — formerly called "CheckTopLayer Z-P" in the pre-12-array system) and White Noise (for a scattered/sprinkled effect)

<img width="800" height="450" alt="Screenshot_IslandPyView1" src="https://github.com/user-attachments/assets/7f6b87ab-f614-4eb2-a773-ebbd8469a090" />
<img width="800" height="450" alt="Screenshot_IslandPyView2" src="https://github.com/user-attachments/assets/a0476a42-086c-4873-88b1-b2ef0d9414db" />

## Desert Arena
This second example generates a desert arena with an extra flying island in the center. It uses multiple Biomes: two that are material based and two that are modification based. Together, these Biomes shape the desert, add a cut, enhance the height, and finally place the floating island.
As before, the example does not make use of LOD in order to show all details clearly. For runtime use, enabling LOD and adjusting the chunk size is recommended for better performance.

<img width="800" height="450" alt="Screenshot_DesertArenaFull" src="https://github.com/user-attachments/assets/ba56dbb6-6e5f-45a3-9da5-950d3074e47a" />

### Surface
The foundation begins with a prism-shaped Domain, which makes it possible to adjust the height dynamically along the borders. Once the Domain is set up, the surface is formed using a mixture of Ridged Simplex 2 and FBm Perlin. This combination produces a strange, egg-like landscape, which might not look appealing on its own but serves as a strong base for Domain Warp effects.

<img width="800" height="450" alt="Screenshot_DesertArenaSurfaceOnlyEggland" src="https://github.com/user-attachments/assets/3585043d-7f6c-4ebc-be92-c9daea7312b9" />

A Domain Warp is then applied to the terrain, producing flowing, flower petal–shaped waves that spread across the entire arena.

<img width="800" height="450" alt="Screenshot_DesertArenaSurfaceOnlyFlowerPetal" src="https://github.com/user-attachments/assets/a5bc2860-89e7-4080-8bbe-aea54b584edd" />

To make the dunes appear more natural and detailed, a Cellular Distance function is added as a final touch. This extra layer of detail makes the surface look more organic and adds depth to the desert floor.

<img width="800" height="450" alt="Screenshot_DesertArenaSurfaceOnly" src="https://github.com/user-attachments/assets/c3ca883a-e19c-48d0-ab14-2680fb2a9e05" />

<img width="800" height="450" alt="DesertArenaSurfaceOnlyBP1" src="https://github.com/user-attachments/assets/56bab1b3-850a-4c3d-8f10-787d6861ce80" />
<img width="800" height="450" alt="DesertArenaSurfaceOnlyBP2" src="https://github.com/user-attachments/assets/b8c92d10-8fa5-4671-9c21-04ebe67a0c16" />
<img width="800" height="450" alt="DesertArenaSurfaceOnlyBP3" src="https://github.com/user-attachments/assets/e47980c8-b792-434d-9a09-58ee9203a4d5" />

### Cut
To give the map a stronger sense of variation, a V-shaped cut with steps is introduced, carving out a river valley. To keep the cut from dominating the terrain too much, a Max Float is applied to filter for air, and a Multiply Float is used to strengthen only the intended areas.

<img width="800" height="450" alt="Screenshot_DesertArenaOnlySurfaceAndCutLineTopDown" src="https://github.com/user-attachments/assets/46dfdb72-52c5-4667-8fc0-3c69a72fbd0c" />

While the cut works functionally, its straight edges look artificial. To make it blend more naturally into the environment, the same Ridged Simplex 2 and Domain Warp used on the surface are applied here as well. This transforms the cut into something more organic and believable.

<img width="800" height="450" alt="Screenshot_DesertArenaSurfaceOnlyAndCutTopDown" src="https://github.com/user-attachments/assets/2c5a073b-fd54-42dc-9c45-e55b7c0827a4" />

<img width="800" height="450" alt="DesertArenaCutBP1" src="https://github.com/user-attachments/assets/0e3bb55a-6368-4e5d-98d6-fa28c2b7ce0d" />
<img width="800" height="450" alt="DesertArenaCutBP2" src="https://github.com/user-attachments/assets/2e9947d4-9489-4b36-95c1-db1f8c808dd8" />
<img width="800" height="450" alt="DesertArenaCutBP3" src="https://github.com/user-attachments/assets/93436a2d-ef1d-4038-817e-98f61d2a9e58" />

### Height Enhancement
The arena shape is reinforced with an additional height adjustment that spreads smoothly from the center to the borders. This is created by translating the height into a Biome, applying a Max Float of -1, and multiplying the result by itself. The squared multiplication generates rounded, smooth walls around the edges of the arena.

It is important to make these adjustments carefully. Since the function multiplies its own result, even small number changes will scale up exponentially and have a large impact on the overall shape.

<img width="800" height="450" alt="Screenshot_DesertArenaNoMatAndIsland" src="https://github.com/user-attachments/assets/a2898bc6-6c44-4f58-b2b5-831c95cefeac" />

<img width="800" height="450" alt="DesertArenaHeightBP1" src="https://github.com/user-attachments/assets/cde9d632-cf4d-41b4-a2cd-a91cbbae3fc1" />
<img width="800" height="450" alt="DesertArenaHeightBP2" src="https://github.com/user-attachments/assets/d790254e-8485-47e0-b4a1-35379e15b8bb" />

### Island
The final structure is a flying island that hovers above the arena. It begins with a scaled sphere, which is then combined with a noise-based terrain to cut away the top half. Together with the earlier cut, this produces two loosely circular islands suspended above the desert.

<img width="800" height="450" alt="Screenshot_DesertArenanNoMatRoundIsland" src="https://github.com/user-attachments/assets/2000071c-eb3f-439c-82bb-de6639a9973b" />

To move away from a perfectly circular look, a Cellular Value Scape is applied to the island. This adds irregular details and makes the shape feel more natural.

<img width="800" height="450" alt="Screenshot_DesertArenanNoMatTopDown" src="https://github.com/user-attachments/assets/a0e019c5-2109-4ae7-aae7-da3a21848d9e" />
<img width="800" height="450" alt="Screenshot_DesertArenaNoMat" src="https://github.com/user-attachments/assets/28b35f2b-ca08-42d1-b77c-86597632e4d9" />

<img width="800" height="450" alt="DesertArenaIslandBP1" src="https://github.com/user-attachments/assets/c71065f4-4f61-4c11-a6a1-d2a1a4147489" />
<img width="800" height="450" alt="DesertArenaIslandBP2" src="https://github.com/user-attachments/assets/8c24eb30-c6c8-43b1-8ade-55cdd4c54ff4" />
<img width="800" height="450" alt="DesertArenaIslandBP3" src="https://github.com/user-attachments/assets/00a39069-a554-4e3e-97d0-e89edb4eb839" />

### Finalizing the Biome
With the geometry finished, the desert arena is brought to life with materials and meshes. First, each layer receives suitable materials, which are then enhanced with mesh assignments on the upper layers. Finally, the materials are enriched with additional sources to create the intended desert style, blending the layers together into the final result.

<img width="800" height="450" alt="Screenshot_DesertArena" src="https://github.com/user-attachments/assets/d1b90d1f-9c6c-4592-aada-1e300796dd25" />
<img width="800" height="450" alt="Screenshot_DesertArena1" src="https://github.com/user-attachments/assets/0bf3532c-ec14-470f-ad0b-d893e2c9de5d" />

---

## Where to go next

- **The noise building blocks behind these biomes**: [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification).
- **The data structure that holds biomes**: [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table).
- **Authoring the noise visually in Blueprint**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor).
- **Editing biomes through the visual UI**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) — the recommended way to assemble biome instructions and templates.