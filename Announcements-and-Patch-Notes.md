# Announcements and Patch Notes

# 0.6.11
## Additions
### Block Basic
Since we saw that some people wanted a more efficient Minecraft only use case, we added a new ChunkType configuration. This Block Basic is trimmed to be most efficient with only cubic application. Since it can not use bevel or crumple, it has a better ration while performing optimizations too. Overall, we reached a mean of about 30%+ of polygon optimization. In the future, we hope to improve every of the currently existing ChunkType configurations.

### Example Content
To show a better first impression and give some guidance on how to use the Noise System, new example content was added. Those specific are:

CamCube (A test scenario made to easily showcase noise modifications)

DomainExample (A test scenario to showcase different domain types)

IslandPy (A map example of a flying island with a volcano)

DesertArena (A map example of a desert pressed in the ground with a flying island)

Further added example content is a widget, made to snap pictures from place camera actors. Will mostly be updated in the future with more features. And more SpawnNosie examples. Those are required to equally distribute material over the map. I found a more efficient version for equal distribution. Please remember to change the seed for different distribution.

### Experimental Brush
Our first try to implement a brush. It does not have much usage currently though. It can copy with right click, set with left click, change distance to hit with mouse wheel and spam with shift. Those key binding will mostly be changed in the future, but for now those are mostly the test bindings. The brush can be found in the “Selection Mode” while a map is active. Its settings are different shapes and sizes. If you like, you can try it out. For spamming, I would recommend using a size smaller than 6.

### Chunk Batch Size
A new modifier to change how many chunks will be loaded at once. Can improve the generation performance if handled correctly. Do not use too great of numbers, since those could lead to a freeze.

### Wiki Doc
Even though I already announced the “A Guide about Noise Modification” I would like to announce the other part “A Guide about Biome Generation” too. The other part was made to explain certain choices made while creating the two examples “IslandPy” and “DesertArena” as well as some overall information about Domains.

So if you are interested, you can check them out.

[A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification)

[A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation)

## Changes
### Folder Structure
Since the old folder structure lead to certain problems. On the one hand it was somewhat confusing, on the other hand, it showed a mostly unperforming example after starting. We made the choice to change the structure. Now there will be a more profound structure with a separation for old and deprecated content.

### Optimized Cache and World Tick
To further improve performance, we managed to hugely increase the performance of the cache and lessen the burden of the overall world each tick. If interested, most of those performance increases are shown in earlier posts from Engin.

### Changed Chunk Generation Process and Thread Usage
This change will especially help at the start of the world generation process, since it will from now on try to boost generation the more it finds to generate.

## Bugs and Problems
### Biome Fix
Before we implemented the biome feature, but somehow forgot to add it to the overall generation process. Now it should work as intended.

### Chunk Border
While testing, we recognized some complications with the current chunk border system while using specific biomes. Those lead to many holes in the map. We hope that those are fixed now.

### Chunk Size Multiplier
Before using the Chunk Size Multiplier lead to holes in the map. This happened because of an unintended exponential equation. An example of the size multiplier can be seen in the following screenshot.

### Not disappearing mesh
It seems like there was some runtime problem with the threads. From now on, the mesh should disappear after being removed.

### Msg Warning and Collision Crash
The reason we took so long to publish in the end. Seems this Bug was in the plugin since the beginning, but only happens while multiple chunks are changed. Furthermore, the chance for its happening was pretty small. Problem is, after adding the “Experimental Brush” it appeared quite often. From now on, we hope to have fixed it, since we can't trigger it anymore.
