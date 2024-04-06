The World Chunks DT (ChunkDataParams) is one of the most important components in terms of performance and visual presentation of the generator. 
It contains all the necessary basic information to determine the:
- surface shape
- functions to be used
- chunk shape

and basic range of vision.

To go into the structure and basic principle of the generator, it is first important to mention that we normally work with layers, each of which represents a different level of detail for the game surface.
These levels of detail can be set via the rows in the Data Table.

Here, some examples:
this one is for a fast game play (e.g. airplanes, spaceships), It supports high speeds and at the same time offers a good viewing range at the expense of quality and collisions in the x1 zone (only 3 chunks).

![Far3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/24fa7448-ba30-4c75-9cea-f1104427f4c3)
![Far3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/858a3d18-3798-4032-af13-2131567ea474)

Good if you have a little more time (off-road vehicles or walking)
offers much more quality, but is also demanding for hardware (double memory consumption).

![Rich3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d192968f-7e8c-499c-9afd-69e75858fd87)
![Rich3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/58b08121-20a8-4ae1-ba1c-36a31d8e7d32)

Or a somewhat simpler approach, here we give up the long range of vision, but can thus create even more space for collisions.
But please keep in mind that you should always have at least two layers, otherwise you would have no way of limiting shadows and collisions,
it is also the case that from a certain range the pixels start to become larger than the blocks, which makes such a precise calculation unnecessary.

![Simple3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0dfcad02-c96a-4ae6-b659-40c2b92e30f5)
![Simple3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/3cbf6290-5a14-49aa-a143-a178a029705e)

While you will play with layers 5-6, layers 1-4 are only used to display distant structures and never contain collisions and shadows.
To go into more detail about the functions and the relationship between the individual layers, here is more about the variables:

# BlockShape

The template classes for determining how a block should be rendered.

## Chunk Type
is the class template to be used for render and collision calculations, depending on this class you can determine what your surface should look like.
At the moment only the class "CubicChunk" is provided, which has the behavior of "greedy cubes".

However, it is already planned that further render models such as "marching cubes", an extended "greedy cubes" with more polygons and also models based on triangles and hexagons will be also offered.
Of course, you can also use the existing models to develop or edit an own one.
Just keep in mind that you will then be in a performance-critical area and small changes could cause the generator to crash.

Also, good to know, since we use a common cache and memory system, all templates are of course compatible with each other and can be replaced at will while restarting the generator. 

## Block Tools

For each chunk type template there is also a block tool template, this is an additional blueprint type with which you can determine which additional functions you want to use. Since each chunk type is a completely separate implementation, the possible settings within the blueprint can vary greatly, but more on this in a separate article.
Basically, most effects there can be used to greatly improve the lock and feel of the surface.

# View Distance

## Sector Count

Currently, the only setting of this category, this is used to configure the base visibility range in chunks for this layer.
To determine the actual visibility range of the layer, you only need to multiply the following variables with each other:

Sector Count (this value) * Block Size Multi (the size factor the block) * Base Block Size (the base size of a block in UE units, can be found in the World Generator Definition) * Chunk Size Multi (a factor for "Chunk Block Size") * Chunk Block Size (the number of blocks per chunk, this setting can be found in the World Generator Definition)
e.g. 3*1*100*1*32 = 9600 Units.

Also, important to mention, this setting can be adjusted per axe, so you can make e.g. 2.5 dimension platformers without much difficulty.

Furthermore, just note that in order to be able to display a chunk with more details, the chunk with fewer details must first be hidden in the same place, this is only possible if it is completely covered. 
So we may have set the range to 3 but will only see 2-3 depending on the player position. While our chunk now takes up 3200*3200*3200 units, the parent chunk already covers 6400*6400*6400 units in the example and therefore needs 2*2*2 children to be replaced.

# ChunkShape

Now for the somewhat more complicated part, the sequence of lines and numbers is very important in these settings. Please take a look at the existing examples before you set or adjust anything here!
Please also note: changing the settings will destroy the cache and save data! It's best to decide as early as possible which system you want to work with.

## Block Size Multi

This variable can be used to determine the size of a block and thus automatically the level of detail of the chunk. A larger number will automatically lead to a higher expansion of the chunk without having to render more polygons, but this also means that e.g. Every second block is skipped and is therefore "invisible" in this level.
For this reason, collisions should also be used with caution, as they become very imprecise.
When checking the examples, you will also notice that the numbers of the individual levels fit together. This is important, otherwise you will have gaps in the surface, so please always stick to the following patterns:
- 4 → 2 → 1
- 6 → 3 → 1
- 8 → 2 → 1
- 8 → 4 → 1

It is also possible to create somewhat more abstract combinations with the help of "Chunk Size Multi", but the only way to do this is to test it yourself.

## Chunk Size Multi

The other variable... this allows you to make adjustments to the number of blocks per chunk, for example: say that instead of 32 you want 48 (1.5) or 64 (2.0) blocks for this layer. Just make sure not to specify anything smaller than a factor of 1, otherwise the generator will miscalculate in the background. Otherwise, the same rules apply as for "Block Size" except that you don't change the level of detail.

It should also be clear that a child chunk should never be larger than a parent chunk, otherwise the entire system with the layers would not work.

But the best thing about the function is that you can use it to create uneven ratios, e.g. 24*24*256, so that certain calculations such as grass can be calculated more efficiently. But please always keep in mind that uniform sizes cause the lowest performance and memory consumption during the "GenerateNoiceData" step.

# Features

The main functions that must be available in each "Chunk Type".

## Collision, Collision Profile Name, Collision Enabled

Self-explanatory, the collision support. Usually only something for the immediate player environment, I personally would only set the last two layers (5,6) here. On the one hand because of performance and on the other hand because the player should never leave the detail layer 6.

Layer 5 only serves as a backup to prevent objects from falling off the map.

## Shadows

Generates additional data sets for ray tracing or just the default shadow support of the engine, does not require much more performance if the collision sensors are also active.

## Optimize Vertex Buffer

Good to save memory, but it cannot be used with every function as it deletes some of the normals of the polygons, it is best to just test it once.

## Render Chunk Border

In order to ensure that the different layers fit side by side, it is necessary to render some extra polygons on the chunk border. This reduces performance and can therefore be switched off if you want.

# Debug

## Debug Material

There is an additional render mode in the generator itself that can be activated, with this you can check whether the chunks are loaded correctly. Each layer gets its own material to distinguish it from the others.

![Debug](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/dbfb9415-8138-48ec-b78a-2f794c6c0891)
![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/013e1578-b0dc-4e18-a3bf-d1bc6db960fd)

