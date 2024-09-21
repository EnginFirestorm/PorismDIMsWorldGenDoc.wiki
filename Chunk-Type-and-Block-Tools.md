In this section, we will now take a closer look at the "[Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#block-tools)" variable, which you are able to find in the "[World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)" (ChunkDataParams).

This always refers to the neighboring variable "[Chunk Type](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#chunk-type)". In order to take a step further to fully understand the meaning and purpose: We always use "[Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#block-tools)" when we are dealing with individual settings which cannot simply be supported by every "[Chunk Type](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#chunk-type)". Such things happen in situations, where the setting/function is dependent on the polygon orientation or is simply too complicated to implement / can not work efficiently.

Since the functions work individually as mentioned, we will now also provide our own explanations and pictures below for all “[Chunk Type](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#chunk-type)” types to clarify those more deeply:

# ChunkCubic/CubicBlock
As probably one of the most popular render strategies, the "[ChunkCubic/CubicBlock](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#chunkcubiccubicblock)" class. With its iconic look also offers the most advantages in terms of performance while playing. Its little preparation time stems from the small number of polygons a block can hold. That's why it is also very efficient at rendering large areas and has a lot of potential for extra functions too.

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
The solution against sharp corners of your blocks. When activated, it will move the outer corners towards the center of the block and the inner corners further away. This allows you to create angled corners at which you even can walk over, depending on the character settings.

### Bevels Limit
As the same as with "[Crumple Limit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#crumple-limit)", the limits of "[Bevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#bevels)" can also be changed with percentages, with the only difference of negative values. Those can be applied too for a visual change or even a whole different concept.

![CubicChunkBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/551a9722-cde6-40f9-b2a3-507d6234dcb5)
![CubicChunkNBevels](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0f72dc37-2b13-4b89-8751-d1b4aa74e185)


## Re Normal
After the last two functions vertex manipulation, it is also important to have a solution to correct the normal alignment, which can be done via this function. But never forget to check if you really need it. Sometimes the unpredictable chaos can be a hidden gem.

### Re Normal Limit
This will offer you the possibility of using a mixture between the old- and corrected normal version.

![CubicChunkReNormal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/03af1276-9785-4223-b941-8228fe302602)


## Use Soft Normals
If you prefer a completely different style, this might also be a solution. With it, you can get rid of the sharp edges. You will even need fewer computer resources, as we now need less vertexes. Just remember to not use it with "[Re Normal](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#re-normal)" since those both aren't compatible. Which, to be honest, would also be unnecessary.

![CubicChunkSoft](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4098e7bb-6908-4db5-92ba-939f24eaafe4)
![CubicChunkAll](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43dc81fd-47fb-4293-986b-a66478d608b3)

# ChunkHexagonal
A little special, but certainly a very good foundation for many great games. Take in the scenery and decide for yourself.

![Unbenannt](https://github.com/user-attachments/assets/610b3cc4-555f-4bd3-aa3c-f3db021406e8)

# CubicX2
A more detailed version of Cubic. The same rules apply, as to Cubic, with the only difference of Bevel being mandatory.
Now following, with examples, of the different mixtures:

## BevelX2
![Bevel](https://github.com/user-attachments/assets/ced39d19-3ce3-4a9a-89aa-e5150ed63843)

## Bevel ReNormalX2
![Bevel ReNormal](https://github.com/user-attachments/assets/99f50258-363e-4140-86b2-b74e26c56d22)

## Bevel ReNormal CrumpleX2
![Bevel ReNormal Crumple](https://github.com/user-attachments/assets/d8f24780-75e4-4895-ab2c-d077e3461fc4)

## Bevel SoftNormalX2
![Bevel SoftNormal](https://github.com/user-attachments/assets/9159f85c-7ee7-4c67-88fc-8d01e07b1a3d)

## Bevel SoftNormal CrumpleX2
![Bevel SoftNormal Crumple](https://github.com/user-attachments/assets/d249daf8-5317-479e-816c-f7dbca3305ca)

## Bevel ReNormal SoftNormal CrumpleX2
![Bevel ReNormal SoftNormal Crumple](https://github.com/user-attachments/assets/580976ab-52e4-458d-bd19-c4b03ae41f19)
