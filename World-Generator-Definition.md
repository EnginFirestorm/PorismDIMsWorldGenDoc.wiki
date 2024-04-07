On this page, we will take a closer look at the variable "World Gen Def Type" (WorldGenDef) in the "Chunk World" checkout.
This is an extended information package that contains all the relevant information for generating your surface.
Basically, you can say that all the following variables influence the appearance of the generator result, and most of them change or even destroy your game data when you change them.
Accordingly, it is important that you act with caution here and that you are aware of the consequences in the case of an early access or preset map.

![WorldGeneratorDefinitionParams](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/db9974e7-0ea6-4171-85a1-f12d3b75a729)

Now let's get to the variables:

# World Chunk DT (ChunkDataParams)
Here you are expected to create a DataTable with which you can control the behavior when reading the generator results.
Most of the settings, with 2 exceptions, within this DataTable are not dangerous to change, as they have no influence on the generation process itself. If you are looking for optical, physical or performance related settings you are in the right place.

# World Biomes DT (BiomeDualData)
Moving on to the second DataTable, this is only about the generator itself, all settings within this DataTable only relate to the generation of the data. Changes in these settings will inevitably change the locations of the blocks in the game.
As a matter of fact, all changes are reversible. This is because cache data is stored separately from save data. When changing this DataTable, only the cache is automatically overwritten.
If you reset everything, you will get the old results again.

# World Gen
This is a bit complicated to start with, firstly, what you see here is a Base64 string.
This string is the result you get when using the "FastNoise2-NoiseTool" tool.
About the meaning of the string, it describes a stage of the generator process where you can apply a global offset to the entire map.
As an example, you can use this to add cross biome continents, seas, cave systems or similar without much loss of performance. But it's best to see for yourself:

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/ee2a1d7f-6077-4c8e-8d72-fd14a68d1d71)
![WorldGenNote](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c40fc111-edc1-4f53-ba82-ff6d8a0bad03)

Change from 10 to 1

![WorldGeneratorDefinitionLessWorldGen](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5e00fc2e-72a9-4ef8-a205-b97b0bde2f7c)
![WorldGenNote2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9a63ac9b-df4a-4075-af92-0babf34c0ab7)

Change from 1 to 5

![WorldGeneratorDefinitionLessWorldGen2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/af1755a3-3514-4be1-b467-50499a24b998)
![WorldGenNote3](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/422ea334-b0f9-4c0f-9574-47a050096da8)

# World Biome Offset X Y Z
With these settings, you can apply axis-based offsets to your biomes. Although these have no influence on the surface itself, they can create much more natural transitions between the biomes. As you can already see in the examples, it is also possible to leave them empty to save power. For example, you don't need an offset for an axe if the biome goes infinity far.

![WorldGeneratorDefinition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/86631b91-d344-4e1c-9de8-43b7f200ef75)
![WorldBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/bd2c7c23-92ff-4210-944a-bb27784d780e)

When we remove a layer inside the instructions

![WorldGeneratorDefinitionLessBiomOffset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d587074-86ce-47a7-933e-87e9e
![WorldBiomOffset2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d3129af2-848e-4030-b6f8-4ad72a06bb94)
c28e6ff)

# Chunk Block Size
This is one of the most important initial settings that you should ideally not edit once you have made your decision. It is about the number of blocks per chunk, and therefore also indirectly about everything else.
This is a critical setting since it will damage your save data by changing it.
To briefly address all the effects:

## CPU Stack
Having to process more or fewer blocks obviously has a direct impact on the memory required when generating. This is how it is, for example If you change from 32*32*32 to 64*64*64, you have to expect 6–7 times the memory requirement in the thread stack.
If you forget to do this in the generator, then → stack overflow.
Larger stack requirements also mean larger CPU cache requirements, chunks that are too large are more likely to lead to a cache loss in the CPU.
This then slows down the entire CPU, as you use the RAM more frequently. This is many times slower than the cache.

## Block overheat
Then why make the chunk bigger at all? One reason for this would be, for example, the overhead when generating. While you have just set 32 blocks, we are working with 34 blocks in the background. Why is that? Unfortunately, it is not so easy to access the data of the neighboring chunks because it simply takes too long. But since we inevitably need the neighboring chunks when rendering, we decided after some thought to simply include these edge blocks in the calculation. Which means that smaller chunks produce more superfluous data.

## Visibility checks
Another problem with small chunks is the constant checks. If there are too many chunks on the map, your game wastes a lot of CPU resources. If you plan to work with a very large field of view, problems could arise with "only" 32 blocks.

## Terraforming
Another topic, now what does it mean for the generator when you terraform? Under certain circumstances, a lot of work in a very critical area of the map. Remember, we have the highest quality chunks here and also collision active. This means a lot of work to be done in as little time as possible. So of course it makes sense not to take any chunks as a basis, perhaps 24 or 16 blocks and then 64 in the distance?

## Conclusion
Hard to say when is good for you, in our case 32*32*32 is an optimal solution, not too small and not too big, but it's best to test and decide for yourself.

# Base Block Size
Fortunately, not quite as complicated as "Chunk Block Size". With this setting you can determine the size of your blocks when FastNoise2 is read out and thus also the actual size in UE units in the map.
Practically, if the noise says the berk is 20000 units high, then it remains 20000 units high. it doesn't matter whether your blocks are 10, 50 or 100 units high, you will just get more or less blocks.
Oh, and also as a warning, a change here would definitely clear your cache. The save would also be unusable from a logical point of view, as the environment no longer matches it, but is still intact in terms of theory.
By 100 units

![WorldGeneratorDefinition2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c1dd3b19-57b3-4d57-86ae-c9a9ad6320a6)

By 25 units

![WorldGeneratorDefinitionBaseBlockSize](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/96b5a3f8-8d44-452b-9eda-06f0721add69)

# Axis Behavior X Y Z
This setting is interesting because you can use it to change the loading behavior of the chunks. With this, it is then possible to simulate a 2.5 D behavior.
## Infinity
A practically infinite map (integer and file system limits) that tracks the player, actually always the standard. You will have to make some kind of border if you want there to be a limit
## ZeroOriantation
Axes that are set to this value do not follow the player, which means that slightly larger maps with visible limits can be set.

![WorldGeneratorDefinitionAxeZeroOrientation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/60e47c39-7f01-45f8-9c3a-cd3a9e4c026f)

##SingleChunk
If active, only a chunk of the largest stage is rendered on this axis, which allows for much more compact scenes that are primarily intended for a 2.5 D games.

![WorldGeneratorDefinitionSingleChunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c0f88a98-7ab1-444f-b519-82e4b6a7af12)

# World Materials
Necessary if you want to determine the pure sequence of your materials. If active, you must enter all materials here that you have used in the "World Biomes DT" and in the debug materials. Please note that if a material is missing, this could lead to errors in the editor.
The order is very important here, as you use it to determine which block in your cache and save data belongs to which material. Unintentional changes can cause inconsistencies between the chunks, which the generator cannot fix.
If empty, all materials are re-read at every start, which is ok as long as you do not change the generator. In any case, this is a bad idea if you plan to terraform.