A slightly smaller page (for now).

It's about the data that is displayed when UE's "Show Stats" function is activated.
Please feel free to write to us if you notice while using it that you would like to receive more information.


![Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5850bbb6-1426-4e24-928c-5cc21aff5897)


To get to the values:

# Blocks/s 
This always means the distance traveled in “Base Block Size”.
This means that we e.g. with a display of 100/s and the "Base Block Size" setting of 100units, travel 10,000units/s.

# Pos in Blocks
The same as block/s. The information refers to your editor camera or the first registered actor in the generator.

# MemorySavesize
The memory consumption of your save files. Here it only comes to a consumption if you teraform something.

# MemoryCachesize
In contrast to "MemorySavesize", there is always a consumption when generating. This info always displays 2 numbers, e.g. 256+16 MiB, which means that we have 256 MB of chunk data that has been prepared and can be used for the game map. 
It is slightly different with the 16MiB, these have been partially prepared by the generator in order to be able to carry out more complicated chunk overlapping functions, e.g. grass exposure test.
This number should always be kept as low as possible, as it indicates wasted potential. Causes for an increased value are usually, too fast movements, a too small "File Range" (this setting is part of the WorldGenreator Actor and determines how far chunks are pre-calculated outside the visual range).
or a very complex function, e.g. checking for air over a distance of more than 2 chunks.

# ActivCache
Shows read and write statistics for the data actively loaded in the working memory.
As with memory usage, there are 2 numbers here. 
Without going into further detail, it should be clear that it is a good sign if more is read than written in gameplay. If this is not the case, you can also consider deactivating saving to the hard disk.
Just note that this will not make any difference in this state, but you will be able to see it in UnrealInsights.

# PoliCount
The number of loaded polygons, please note, since some chunks are covered, the graphics card will never have to render more than 80-95% of them.
### native
The inizially calculated amount of poligone
### optimized
The final number of polygons, please note that it is not always possible to simply optimize polygons out. First of all, the "Chunk Type" used requires a function for this (is currently not available), next problem, removing the polygons makes your teraforming inaccurate.
But if you have the function active, you will see the difference here.
### collision
The poligons that are also used for the collisions.

# MeshPoints
Basically has the same meaning as "PoliCount" only with the difference that we are now talking about vertex, i.e. memory consumption.
Optimizing this is a little easier, as there is already a default function developt for this.

# Chunksloaded
Self-explanatory, it is recommended not to load too many chunks, as these determine the duration of the visual range test.
For numbers over 10,000, we would recommend perhaps increasing the number of blocks per chunk and lowering the “sector count”.

At the latest when the stats start to flicker you should definitely try to do something about it, as the check now takes longer than the game thread.

# Threads
Probably the most important information here, as it shows the generator activity.
### First number
Shows the activity for the primary area of ​​the map "Primary Range" (Is a setting in the Actor with which you can determine the priority range for generator work)
It's best if this number is between 0-1, which means your game doesn't even need a thread to load the collisions and graphics (the cache can have a big positive impact here)
If this value reaches your set thread limit, it means that you are moving too quickly and should reduce the viewing range
### Second number
This is about threads that take care of all other chunks that are not so important, otherwise the same applies here as for the primary zone.
### Third number
This is about the "File Range" work orders. Not game-changing per se, but useful to know, since activity here means that chunks are prepared in the cache in case they are needed soon.

# Chunk Tasks open
Shows how many chunks need to be generated/loaded at the moment.
Should never exceed 100, otherwise this means that the generator is overloaded, i.e. you are moving too fast.
