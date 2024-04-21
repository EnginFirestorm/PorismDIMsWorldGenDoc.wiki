In this section, we will now take a closer look at the "Block Tools" variable, which you are able to find in the "World Chunks Data Table" (ChunkDataParams).

This always refers to the neighboring variable "Chunk Type". In order to take a step further to fully understand the meaning and purpose: We always use "Block Tools" when we are dealing with individual settings which cannot simply be supported by every "Chunk Type". Such things happen in situations, where the setting/function is dependent on the polygon orientation or is simply too complicated to implement / can not work efficiently.

Since the functions work individually as mentioned, we will now also provide our own explanations and pictures below for all “Chunk Type” types to clarify those more deeply:

# CubicChunk/CubicBlock
As probably one of the most popular render strategies, the "CubicChunk" class. With its iconic look also offers the most advantages in terms of performance while playing. Its little preparation time stems from the small number of polygons a block can hold. That's why it is also very efficient at rendering large areas and has a lot of potential for extra functions too.

![CubicDef](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9ae65a4d-430a-40b8-919b-35df7ef4b572)
![CubicChunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/60da69da-48d8-4eea-a9bd-728f5cd614cb)

## Crumple
A good alternative if you want more than just blocks. This function adds random offsets to the individual vertices. This will allow you to make the surface uneven and not just visually. The offsets of course also has effect on collisions too.
### Crumple Limit
Gives you the possibility to determine the maximum width of the offset. The specification is always given as a percentage of the block size.
### Crumple Seed
A random deviation of the start points. Feel free to change them, if you don't like the current lineup or want to experiment with it.

![CubicChunkCrumple](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/ee27adf7-305c-4a56-a82c-b89802a4930d)

## Bevels
A good function if you don't like the corners of the blocks. When active, it moves the outer corners towards the center of the block and the inner corners further out. This allows you to create angled corners that you can even walk over, depending on the character settings.
### Bevels Limit
As with the "Crumple Limit", the limits can also be set here with percentages, except that negative values also make a visual difference and are also a good playing concept.

![CubicChunkBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/551a9722-cde6-40f9-b2a3-507d6234dcb5)
![CubicChunkNBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0f72dc37-2b13-4b89-8751-d1b4aa74e185)

## Re Normal
After the last two functions have obviously shifted the vertex, it is also important to have a way to correct the normal alignments again, which is then done using this function. But also check in each case whether you need it at all, because sometimes it could look better without correction than with it.
### Re Normal Limit
Offer you the possibility to use a mixture between the old normal and the corrected version.

![CubicChunkReNormal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/03af1276-9785-4223-b941-8228fe302602)

## Use Soft Normals
If you prefer a completely different style, this is also a solution. With this function, you can get rid of the sharp edges. You even save computer resources, as we now need fewer vertexes. Just note that this will no longer be compatible with the "Re Normal", which would also be superfluous, to be honest.

![CubicChunkSoft](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4098e7bb-6908-4db5-92ba-939f24eaafe4)
![CubicChunkAll](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43dc81fd-47fb-4293-986b-a66478d608b3)
