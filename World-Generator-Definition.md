On this page, we'll delve deeper into the variable "[World Gen Def Type](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#world-gen-def-type)" (WorldGenDef) in the Chunk World section. This serves as an extensive information package containing all relevant data for generating your surface. Essentially, all the variables following influence the appearance of the generator result, with most altering or potentially disrupting your game data upon modification. Hence, it's crucial to proceed with caution and understand the repercussions, especially in the case of early access or preset maps.

![EveryOne](https://github.com/user-attachments/assets/4fedd879-5240-42ed-b488-c345a0e6da1c)

Now let's explore the variables:

# Biome Checks

![BiomeChecks](https://github.com/user-attachments/assets/634599e5-7b50-4803-87ff-9c133657933c)

## World Biomes DT (BiomeDualData)
Moving on to the second DataTable, this pertains solely to the generator, with all settings within affecting data generation. Changes here will inevitably alter block locations in the game. Fortunately, all changes are reversible since cache data is stored separately from save data. When modifying this DataTable, only the cache gets automatically overwritten. Resetting, everything will revert to the old results.

## World Biome Offset X Y Z
These settings allow you to apply axis-based offsets to your biomes. While they don't influence the surface itself, they can create more natural transitions between biomes. As seen in the examples, leaving them empty can save power, especially if no offset is needed for an axis where the biome extends infinitely.

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/86631b91-d344-4e1c-9de8-43b7f200ef75)
![WorldBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/bd2c7c23-92ff-4210-944a-bb27784d780e)

When removing a layer in the instructions:

![WorldGeneratorDefinitionLessBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d587074-86ce-47a7-933e-87e9ec28e6ff)
![WorldBiomOffset2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d3129af2-848e-4030-b6f8-4ad72a06bb94)

# Chunk Behavior

![ChunkBehaviour](https://github.com/user-attachments/assets/0ebd03a0-3743-4fdd-85eb-27a0cddf7179)

## World Chunks DT (ChunkDataParams)
This section expects you to create a DataTable to control behavior when reading the generator results. With two exceptions, most settings within this DataTable are safe to modify, as they don't influence the generation process itself. If you're seeking optical, physical, or performance-related settings, this is the place to be.

## Chunk Block Size
This is one of the most critical initial settings that ideally should not be edited once a decision is made. It concerns the number of blocks per chunk and indirectly affects everything else. Changing this setting will corrupt your save data. To summarize its effects:

### CPU Stack
Processing more or fewer blocks directly impacts memory requirements during generation. For example, switching from 323232 to 646464 increases the thread stack's memory requirement by 6–7 times. Failure to adjust this in the generator results in a stack overflow. Larger stack requirements also mean larger CPU cache requirements, increasing the likelihood of cache loss and slowing down the CPU.

### Block overheat
Then why make the chunk bigger at all? One reason for this would be, for example, the overhead when generating. While you have just set 32 blocks, we are working with 34 blocks in the background. Why is that? Unfortunately, it is not so easy to access the data of the neighboring chunks because it simply takes too long. But since we inevitably need the neighboring chunks while rendering, we decided after some thought to simply include these edge blocks in the calculation. Which means that smaller chunks produce more superfluous data.

### Visibility checks
Another problem with small chunks is the constant checks. Constant checks with smaller chunks waste CPU resources, particularly if there are many chunks on the map or a large field of view is used.

### Terraforming

Here's a revised version:

Let's delve into another topic: terraforming. What does it entail for the generator? Well, under certain circumstances, it involves a significant amount of work in a crucial area of the map. Keep in mind, we're dealing with high-quality chunks here, and collision detection is active. This translates to a substantial workload that needs to be completed in minimal time. Hence, it's logical to avoid using every single chunk as a basis. Instead, consider using smaller chunks, such as 24 or 16 blocks, and then switch to larger chunks, like 64 blocks, in the distance. This approach helps manage the workload more efficiently, ensuring smoother terraforming processes.

### Conclusion
Finding the optimal chunk size is subjective. In our case, 32x32x32 is optimal, balancing size and performance. However, it's best to test and decide based on your requirements.

## Base Block Size
This setting, fortunately, is less complicated than "[Chunk Block Size](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#chunk-block-size)". It determines the block size when reading "[FastNoise2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki#fastnoise2)", affecting the actual size in UE units on the map. 
Practically, if the noise says the mountain has a height of 20000 units, then it will remain 20000 units. It doesn't matter whether your blocks are 10, 50 or 100 units in scale, you will just get more or less blocks in the end.
Any change here will clear your cache and render your save unusable due to environmental inconsistencies.

Reducing by 100 units:

![WorldGeneratorDefinition2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c1dd3b19-57b3-4d57-86ae-c9a9ad6320a6)

Reducing by 25 units

![WorldGeneratorDefinitionBaseBlockSize](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/96b5a3f8-8d44-452b-9eda-06f0721add69)

## Axis Behavior X Y Z
This setting alters chunk loading behavior, allowing you to simulate 2.5D behavior. Here are the options:

### Infinity
A virtually infinite map (Integer and File system limit) that tracks the player is the standard behavior. Setting boundaries is necessary if limits are desired.

### ZeroOriantation
Axes set to this value do not follow the player, allowing for slightly larger maps with visible limits.

![WorldGeneratorDefinitionAxeZeroOrientation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/60e47c39-7f01-45f8-9c3a-cd3a9e4c026f)

### SingleChunk
When active, only a chunk of the largest stage is rendered, suitable for compact scenes in 2.5D games.

![WorldGeneratorDefinitionSingleChunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c0f88a98-7ab1-444f-b519-82e4b6a7af12)

# Shaping

![Shaping](https://github.com/user-attachments/assets/3cce408c-10fb-41cf-b707-e678bfdebeb2)

## Gen Only Test
This is a special input for testing noise scripts. Once a value is entered here, the generator will only generate exactly this noise pattern on the next start. This allows you to see what the generator would actually output at that moment.

## World Gen
Initially, this appears a bit complex. What you see here is a Base64 string. This string represents the result when using the "[FastNoise2-NoiseTool](https://github.com/Auburn/FastNoise2/releases/tag/v0.10.0-alpha)" tool. As for its significance, it describes a stage of the generator process where you can apply a global offset to the entire map. For instance, you can utilize this to incorporate cross-biome continents, seas, cave systems, or similar features without much performance loss. But it's best to see it in action:

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/ee2a1d7f-6077-4c8e-8d72-fd14a68d1d71)
![WorldGenNote](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c40fc111-edc1-4f53-ba82-ff6d8a0bad03)

Changing from 10 to 1

![WorldGeneratorDefinitionLessWorldGen](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5e00fc2e-72a9-4ef8-a205-b97b0bde2f7c)
![WorldGenNote2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9a63ac9b-df4a-4075-af92-0babf34c0ab7)

Changing from 1 to 5

![WorldGeneratorDefinitionLessWorldGen2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/af1755a3-3514-4be1-b467-50499a24b998)
![WorldGenNote3](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/422ea334-b0f9-4c0f-9574-47a050096da8)

## Noise Scale 
Gives the possibility to edit the input coordinates to the noise generator, in combination with the actor scale you can then edit the block density on an axis without having to change the noise command, trigger for the idea was the realization of the hexagon, because it does not fit into a square grid.
![XYFlat](https://github.com/user-attachments/assets/957a3a0f-aff2-47bc-b593-a79d1a4c686c)
![ZFlat](https://github.com/user-attachments/assets/696cd4cc-ce4f-4206-8ace-4ca83dff6c8f)

# Shape Painting

![Shapepainting](https://github.com/user-attachments/assets/088309d1-bb3b-426b-8bad-b05c622a7120)

Here you can adjust ocean related stats.

## Generate Ocean Flat
If enabled, the ocean will only be a flat surface, recommendable is the world isn’t round.
![WaterFlat](https://github.com/user-attachments/assets/9f9970e2-063f-4be3-a53a-ee752ec423e4)

## Generate Ocean Around Center
If enabled, the ocean will go around the center, recommended if the world is round.
![WaterBall](https://github.com/user-attachments/assets/cae25787-c6c3-4875-86d9-147f09512216)

## Starting Ocean Height
As the name suggest, this will change the Z-height or radius around the center of the world generator, of the ocean. 
If the ocean is flat, it is recomended to select a starting height which has a smooth transistions bewteen different chunk sizes, to avoid steps in the ocean. In the case of the Micro Builder example, 0 or -64 would work.

## Ocean Default Material
Here you can switch the material, which will be used by the ocean.

## Ocean Default Material Index
It is only relevant if you are using a "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)". In this case, it directly represents the type of block you expect and will be passed to the "Multi Material" and the "Cache" with the same number. (This is the only way to create a smooth transition of colors and effects between blocks)

# Painting

![Painting](https://github.com/user-attachments/assets/cbdbf495-1c45-42c9-9e5f-3f2065c56c67)

## Only Transparent Usage
If enabled, the "[World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs)" should only include transparent materials. (It is not necessary to define all materials of the generator)

If deactivated, you must define every material which you want to use with the biome list, or terraforming system. This is recomended to avoid conflicts with Index Convertion between Biomes. Meaning if the Materials are only defined in the Biome List, the Index might change depending on the Biome, resulting in problems while converting Material to Index or the other way around. 

# World Material Defs

![Material](https://github.com/user-attachments/assets/a539fcb6-d0d9-402b-9425-d8d8751ec114)

Here you can set up all useable materials. Depending on the previous setting, it will require all materials or only the transparent ones.

## Material
The to be used material.

## Material Index
Only relevant while using a "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)", in which case it will directly represent the type of block expected.

## Support Transparency
If enabled, the surrounding block surfaces will also be generated even while they are overlapped with this "Transparent Material".

## Collision Profile Name and Collision Enabled
To set the Collision Type to be used. With that it is possible to seperate between different states of matter

# World Meshes

![Mesh](https://github.com/user-attachments/assets/c815c257-0c7a-4d15-88d1-aad3ec608c87)

Here you can add suitable Meshs regarding your World Generator. Once added, the Mesh can be used in the "[Mesh Id](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#mesh-id)" section of the "[World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table)". Pleas do not forget, to enable Meshs in "[World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)" to be able to view them.

## Bevel Z Offset

If a slope below the mesh is detected, it will adjust itself by the Offset to avoide flying mesh. (Currently has no rotate around a point function)

## Mesh Id, Mesh, Mesh Type

Within those you are able to select the to be used Mesh and Mesh Type and can give it an Id for fast usage.

## Offset

Suitable for cases of distortion. Meaning, if the world is flat but rotated, but the Mesh not. Or if certain Mesh should float and others don't without changing the properties of a Mesh all the time.

## Random Position Offset

Will randomly move the mesh by the offset. This can be positiv or negativ.

## Random Rotation Step Size

This will determine the step size of the random rotation. Meaning if 90 is typed in. It will rotate by 0|90|180|270 degree randomly. If one wants complete random rotation, one can use a rotation of 1. This will include every integer up to 360. THis can be positiv or negativ.

## Random Max Rotation Steps

This will limit the Rotation Steps up to the set number. Meaning if the Rotation Step Size is 5 and the Max Rotation Steps is 10, the Rotation will be from -50 to 50 degree.
0 means no limit, or from -360 to 360.

## Random Scale Offset

Will randomly add to the scale of the mesh. 50 equals to 50% max size increase. Meaning the mesh can be found with a size  between 100% and 150%. To avoide a mesh having 0% size, this function does not decrease, but only increase the size.

## Rotate to Point, Point

If enabled, the Mesh will rotate around a specific Point, which can be specified in the Point section. It is recommended to enable "[CheckOnTopOfAround Point](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#checkontopofaround-point)" for those Mesh.

![Normal](https://github.com/user-attachments/assets/6c4dc064-eaf6-46b2-943c-b52789884dc8)
![Rotation](https://github.com/user-attachments/assets/8d47c27c-53c7-4e44-8e6c-570e8cf10393)

# Random Mesh Selector

![RandomMesh](https://github.com/user-attachments/assets/17b9e87f-4c47-4270-a664-8a4210dabd67)

This gives the possibility, to set a variaty of mesh and their own weight to be selected from.

## Mesh Entry

In this section, one can define which Mesh Id should be used, and the weight will raise the chance of it being selected.

For example. If one would have a Tree with Weight 1 and Grass with Weight 100. The Tree would have the chance of 1/101 to be selected. Meanwhile the Grass has the chance of 100/101.

With this methode one can make multiple different mixes of Mesh which can be used for different Grass, Flowers or overall Flora.