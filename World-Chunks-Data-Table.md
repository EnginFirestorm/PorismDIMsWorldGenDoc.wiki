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

To go into more detail about the functions and the relationship between the individual layers, here is more about the variables:

# Blockshape

The template classes for determining how a block should be rendered

## Chunk Type
is the class template to be used for render and collision calculations, depending on this class you can determine what your surface should look like.
At the moment only the class "CubeingChunk" is provided, which has the behavior of "greedy cubes"

However, it is already planned that further render models such as "marching cubes", an extended "greedy cubes" with more poligons and also models based on triangles and sesecks will be also offered.
Of course, you can also use the existing models to develop or edit a own one.
Just keep in mind that you will then be in a performance-critical area and small changes could cause the generator to crash.

## Block Tools

For each chunk type template there is also a block tools template, this is an additional blueprint type with which you can determine which additional functions you want to use. Since each chunk type is a completely separate implementation, the possible settings within the blueprint can vary greatly, but more on this in a separate article.
Basically, most effects there can be used to greatly improve the lock and feel of the surface.