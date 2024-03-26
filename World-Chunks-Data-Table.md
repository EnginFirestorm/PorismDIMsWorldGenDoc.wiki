The World Chunks DT is one of the most important components in terms of performance and visual presentation of the generator. 
It contains all the necessary basic information to determine the:
- surface shape
- functions to be used
- chunk shape
and basic range of vision.

To go into the structure and basic principle of the generator, it is first important to mention that we normally work with layers, each of which represents a different level of detail for the game surface.
These levels of detail can be set via the rows in the Data Table.

Here, for example, we have a Data Table with 6 layers:

![ChunkDataParams](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/e6ec64ad-ae2e-489a-87ee-70cb6292d665)

While you will play with layers 5-6, layers 1-4 are only used to display distant structures and never contain collisions and shadows.
To go into more detail about the functions and the relationship between the individual layers, here is more about the variables:

# Blockshape

The template classes for determining how a block should be rendered

## Chunk Type
is the class template to be used for render and collision calculations, depending on this class you can determine what your surface should look like.
At the moment only the class "CubeingChunk" is provided, which has the behavior of "greedy cubes"

However, it is already planned that further render models such as "marching cubes", an extended "greedy cubes" with more poligons and also models based on triangles and sesecks will be also offered.
Of course, you can also use the existing models to develop or edit a own one.
Just keep in mind that you will then be in a performance-critical area and small changes could cause the generator to crash.

Also good to know, since we use a common cache and memory system, all templats are of course compatible with each other and can be replaced at will while restarting the genrator. 

## Block Tools

For each chunk type template there is also a block tools template, this is an additional blueprint type with which you can determine which additional functions you want to use. Since each chunk type is a completely separate implementation, the possible settings within the blueprint can vary greatly, but more on this in a separate article.
Basically, most effects there can be used to greatly improve the lock and feel of the surface.

# View Distance

## Sector Count

Currently the only setting of this category, this is used to configure the base visibility range in chunks for this layer.
To determine the actual visibility range of the layer, you only need to multiply the following variables with each other:

Sector Count (this value) * Block Size (the size of the block in UE units) * Chunk Size Multi (a factor for "Chunk Block Size") * Chunk Block Size (the number of blocks per chunk, this setting can be found in the World Generator Definition)
e.g. 3*100*1*32 = 9600 Units

Also important to mention, this setting can be adjusted per axe, so you can make e.g. 2.5 dimension platformers without much difficulty.

Also just note that in order to be able to display a chunk with more details, the chunk with less details must first be hidden in the same place, this is only possible if it is completely covered. 
So we may have set the range to 3 but will only see 2-3 depending on the player position. While our chunk now takes up 3200*3200*3200 units, the parent chunk already covers 6400*6400*6400 units in the example and therefore needs 2*2*2 children to be replaced.

# Chunkshape

Now for the somewhat more complicated part, the sequence of lines and numbers is very important in these settings. Please take a look at the existing examples before you set or adjust anything here!
Please also note: changing the settings will destroy the cache and save data! It's best to decide as early as possible which system you want to work with.

## Block Size

This variable can be used to determine the size of a block and thus automatically the level of detail of the chunk. A larger number will automatically lead to a higher expansion of the chunk without having to render more polygons, but this also means that e.g. Every second block is skipped and is therefore "invisible" in this level.
For this reason, collisions should also be used with caution, as they become very imprecise.
When checking the examples you will also notice that the numbers of the individual levels fit together. This is important, otherwise you will have gaps in the surface, so please always stick to the following patterns:
- 400->200->100
- 600->300->100
- 800->200->100
- 800->400->100

It is also possible to create somewhat more abstract combinations with the help of "Chunk Size Multi", but the only way to do this is to test it yourself.

## Chunk Size Multi

The other variable... this allows you to make adjustments to the number of blocks per chunk, for example: say that instead of 32 you want 48 (1.5) or 64 (2.0) blocks for this layer. Just make sure not to specify anything smaller than a factor of 1, otherwise the generator will miscalculate in the background. Otherwise, the same rules apply as for "Block Size" except that you don't change the level of detail.

It should also be clear that a child chunk should never be larger than a parent chunk, otherwise the entire system with the layers would not work.

# Features

The main functions that must be available in each "Chunk Type"

## Collision, Collision Profile Name, Collision Enabled

Self-explanatory, the collision support. Usually only something for the immediate player environment, I personally would only set the last two layers (5,6) here. On the one hand because of performance and on the other hand because the player should never leave the detail layer 6.

layer 5 only serves as a backup to prevent objects from falling off the map.

## Ray Tracing

Generates additional data sets for ray tracing, does not require much more perfromance if the collision sensors are also active.

## Optimize Vertex Buffer

Good to save memory but it cannot be used with every function as it deletes some of the normals of the polygons, it is best to just test it once.

## Render Chunk Border

In order to ensure that the different layers fit side by side, it is necessary to render some extra polygons on the chunk border. This reduces performance and can therefore be switched off.

# Debung

## Debung Material

There is an additional render mode in the generator itself that can be activated, with this you can check whether the chunks are loaded correctly. Each layer gets its own material to distinguish it from the others.

