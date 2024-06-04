A slightly smaller page (for now).

It's about the data that is displayed when UE's "Show Stats" function is activated.
Please feel free to write to us if you are missing some important information, which you would like us to implement.


![Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/18a34c98-2ea2-49a7-a3d6-8337522419b9)


To get to the values:

# ChunkTasksOpen
Shows how many chunks need to be generated/loaded at the moment.
Should never exceed 100, otherwise this means that the generator is overloaded, i.e. you are moving too fast.

# Threads
Probably the most important information here, as it shows the generator activity.
### First number
Shows the activity for the primary area of ​​the map, "[Primary Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#primary-range)" (Is a setting in the Actor with which you can determine the priority range for generator work).
It's best if this number stays between 0-1, which means your game doesn't even need a thread to load the collisions and graphics (The cache can have a big positive impact here).
If this value reaches your set thread limit, this mostly means that you are moving too quickly and should reduce the viewing range.
### Second number
Resembles the number of threads which take care of all less important chunk. Otherwise, the same can be applied here as for the primary zone.
### Third number
Lastly, this is about the "[File Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#file-range)" work orders. Not game-changing per se, but useful to know, since activity here means that chunks are prepared in the cache in case they are needed soon.

# ChunksLoaded
Self-explanatory, it is recommended not to load too many chunks, as these determine the duration of the visual range test.
For numbers over 10,000, we would recommend to perhaps increasing the number of blocks per chunk and lowering the “[Sector Count](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#sector-count)”.

At the latest, when the stats start to flicker. In such a scenario, you should definitely try to do something about it, as the check now takes longer than the game thread.

# MeshPoints
Basically has the same meaning as "[PolyCount](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats#polycount)" only with the difference that we are now talking about vertex, i.e. memory consumption.
Optimizing this is a little easier, since there is already a default function to develop for this.

# PolyCount
The number of loaded polygons. It is important to know, since some chunks are covered, the graphics card will never have to render more than 80-95% of them.
### native
The initially calculated amount of polygons.
### optimized
The final number of polygons. Please remember that it is not always possible to simply optimize polygons. Foremost, the "[Chunk Type](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#chunk-type) used, requires a function to do so (is currently not available). Next problem is, that removing the polygons will make your terraforming inaccurate.
But if you have the function active, you will see the difference here.
### collision
The polygons that are also used for the collisions.

# ActiveCache
These shows read and write statistics for the data actively loaded in the working memory.
As with memory usage, there are two numbers here. 
Without going into too much detail, it should be clear that it is a good sign if more is read than written in gameplay. If this is not the case, you can also consider deactivating saving to the hard disk.
Just note that this won't make any difference in the current state, but you will be able to see it in UnrealInsights.

# MemoryCacheSize
In contrast to "[MemorySaveSize](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats#memorysavesize)", there is always a consumption when generating. As an addition, this info will always display two numbers, e.g. 256+16 MiB, which means that we would have 256 MB of chunk data right now, that has already been prepared and could be used for the game map. 
It is slightly different with the 16MiB, these have been partially prepared by the generator to carry out more complicated chunk overlapping functions, e.g. grass exposure test.

This number should always be kept as low as possible, as it indicates wasted potential. Causes for an increased value are usually too fast movements, a too small "[File Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#file-range)" (this setting is part of the WorldGenreator Actor and determines how far chunks are pre-calculated outside the visual range)
or a very complex function, such as checking for air over a distance of more than 2 chunks.

# MemorySaveSize
The memory consumption of your save files. This will mostly only change while terraforming.

# PosInBlocks
The same as block/s. The information refers to your editor camera or the first registered actor in the generator.

# Blocks/s 
This always means the distance traveled in “[Base Block Size](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#base-block-size)”.
For example, if we were travelling 100/s and the "[Base Block Size](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#base-block-size)" setting represents 100units, we would travel 10,000units/s.