The World Chunks DT (ChunkDataParams) is one of the most important components in terms of performance and visual presentation of the generator. 
It contains all the necessary basic information to determine the:
- Surface shape
- Functions to be used
- Chunk shape
- Basic range of vision.

Understanding the generator's structure and basic principle begins with the concept of layers. Each layer corresponds to a specific level of detail for the game surface. These detail levels are adjustable through the rows in the Data Table.

Consider these examples:

For fast-paced gameplay like airplanes or spaceships, this setting prioritizes high speeds and a wide viewing range. However, it compromises on quality and may lead to collisions in the x1 zone (limited to 3 chunks).

![Far3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/f3a44123-c6bb-420d-96de-ebf973e023de)
![Far3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/858a3d18-3798-4032-af13-2131567ea474)

If you have a bit more time (like for off-road vehicles or walking), you can go for more quality, but it's heavier on hardware, doubling memory consumption.

![Rich3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/2589b2f7-ab47-44a8-9005-9678f61704db)
![Rich3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/58b08121-20a8-4ae1-ba1c-36a31d8e7d32)

For a simpler approach, sacrificing long-range vision allows for more collision space. But remember, always maintain at least two layers. Otherwise, managing shadows and collisions becomes tricky. Also, once pixels start exceeding block sizes, precise calculations become unnecessary.

![Simple3DChunkDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/04c995e3-fa0f-4043-a1d4-3b5b6bb9eab5)
![Simple3DChunkView](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/3cbf6290-5a14-49aa-a143-a178a029705e)

While layers 5-6 are for gameplay, layers 1-4 only display distant structures and never involve collisions or shadows.

To go into more detail about the functions and the relationship between the individual layers, here is more about the variables:

# BlockShape

The template classes for determining how a block should be rendered.

## Chunk Type
is the class template to be used for render and collision calculations, depending on this class you can determine what your surface should look like.
At the moment, only the class "[CubicChunk/CubicBlock](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#cubicchunkcubicblock)" is provided.

However, it is already planned that further render models, such as "Marching Cubes", will be also offered.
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

# Chunk Shape

Now for the somewhat more complicated part, the sequence of lines and numbers is very important in these settings. Please take a look at the existing examples before you set or adjust anything here!
Please also note: changing the settings will destroy the cache and save data! It's best to decide as early as possible which system you want to work with.

## Block Size Multi

This variable can be used to determine the size of a block and thus automatically the level of detail of the chunk. A larger number will automatically lead to a higher expansion of the chunk without having to render more polygons, but this also means that e.g. Every second block is skipped and is therefore invisible in this level.
For this reason, collisions should also be used with caution, as they become very imprecise.
When checking the examples, you will also notice that the numbers of the individual levels fit together. This is important, otherwise you will have gaps in the surface, so please always stick to the following patterns:
- 4 → 2 → 1
- 6 → 3 → 1
- 8 → 2 → 1
- 8 → 4 → 1

It is also possible to create somewhat more abstract combinations with the help of "[Chunk Size Multi](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#chunk-size-multi)", but the only way to do this is to test it yourself.

## Chunk Size Multi

The other variable... this allows you to make adjustments to the number of blocks per chunk, for example: say that instead of 32 you want 48 (1.5) or 64 (2.0) blocks for this layer. Just make sure not to specify anything smaller than a factor of 1, otherwise the generator will miscalculate in the background. Otherwise, the same rules apply as for "[Block Size Multi](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#block-size-multi)" except that you don't change the level of detail.

It should also be clear that a child chunk should never be larger than a parent chunk, otherwise the entire system with the layers would not work.

But the best thing about the function is that you can use it to create uneven ratios, e.g. 24*24*256, so that certain calculations such as grass can be calculated more efficiently. But please always keep in mind that uniform sizes cause the lowest performance and memory consumption during the "GenerateNoiseData" step.

## Gen Template Detail level
This allows, for an earlier LOD Level usage in regard of the noise. Meaning, the detail level of the blocks will stay the same, even thought it looks bigger.

![DetailLevel-1](https://github.com/user-attachments/assets/c0cebb4a-bf71-4602-87eb-7b272cb4d013)

# Shape Collisions

The main functions that must be available in each "[Chunk Type](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#chunk-type)".

## Collision, Collision Profile Name, Collision Enabled

Self-explanatory, the collision support. Usually only something for the immediate player environment, I personally would only set the last two layers (5,6) here. On the one hand because of performance and on the other hand because the player should never leave the detail layer 6.

Layer 5 only serves as a backup to prevent objects from falling off the map.

# Shape Shadows

## Shadows

Generates additional data sets for ray tracing or just the default shadow support of the engine, does not require much more performance if the collision sensors are also active.

# Shape Features

## Transparency Support

When active, the transparency of certain materials/IDs (in the case of "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)") is considered for this detail level. This generates extra polygons to ensure that the rest of the surface does not appear transparent.

To function, it requires entries in "[Transparent Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#transparent-materials)" or "[Transparent Material Indexes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#transparent-material-indexes)".

![Transparency](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/a2eb5770-085a-40cd-98fa-c72e7aa84d87)
![Transparency2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/3f24d279-ab3f-44ba-9fa1-59d0ee809f17)

## Optimize Vertex Buffer

Good to save memory, but it cannot be used with every function as it deletes some of the normal of the polygons, it is best to just test it once.

## Optimize Index Buffer 

Should the index buffers be optimized in this Chunk? Attention, this will definitely make some effects unusable, as this function deletes polygons and merges vertexes. 
Requires "OptimizeVertexBuffer" to work.

## Render Chunk Border

In order to ensure that the different layers fit side by side, it is necessary to render some extra polygons on the chunk border. This reduces performance and can therefore be switched off if you want.

## Render Instanced Meshs

Will enable the viewing of Meshs in the current detail level.

## Multi Material

A bit hidden here, but a very important variable with respect to shader/material behavior. When set, the generator will switch to a different mode and use only one material for the chunks at the respective detail level. The material will then receive 1-4 additional informations about the neighboring blocks via UV maps, enabling you to mix almost infinitely more colors and effects with the associated material.
(Of course, there is already a small example material included in the package.)

An example is shown in the following image, but note that due to the low polygon count, the quality suffers a bit.
(The surface set used only employs 2 polygons per side.)

![MultiMaterialBlocks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/2a9d2db8-4f0c-4903-b9c4-5e7d36855a09)

In this material, only colors are assigned, but it is of course also possible to use textures. Please note, however, that you cannot use the texture coordinates. Always use the "WorldPosition" or the "LocalPosition" nodes of the material itself to determine the texture pixel position.

![MultiMaterial](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/28296530-d4e5-4bb0-b9d2-d20ee7ecf0c4)
![MultiMaterialIntern](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/a0f88d20-1a91-4ceb-82ce-689b28b4d8eb)

# Shape Debug

## Debug Material

There is an additional render mode in the generator itself that can be activated, with this you can check whether the chunks are loaded correctly. Each layer gets its own material to distinguish it from the others.

![Debug](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/dbfb9415-8138-48ec-b78a-2f794c6c0891)
![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/013e1578-b0dc-4e18-a3bf-d1bc6db960fd)

# Instanced Mesh Collision

## Instanced Mesh Collision, Instanced Mesh Collision Profile Name, Instanced Mesh Collision Enabled

Again Self-explanatory. It is recommended to only enable it within the last detail level but can be change if needed.

# Instanced Mesh Shape Shadows

## Instanced Mesh Shadows

If enabled, Mesh will have shadows. Recomended for the last two detail level.