### What do you mean by "Detail Level"?

"Detail Level" is a term used to describe one of the defined rendering layers in the generator (similar to LODs). A good example for visualization is the [Debug](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#debug) section in the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).

The "Detail Level" with the lowest quality is always titled as the area farthest from the actor, for example the player, and listed first in the table, which is referred to as "Detail Level 0".

"Detail Level 0" holds special significance for many generator processes because it serves as a fundamental unit from the generator's perspective. This is due to how chunks are visualized.

To load a chunk with a higher "Detail Level", the older chunk from the previous "Detail Level" must always be loaded first.

On the other hand, the "Detail Level" with the highest quality refers to the level surrounding the actor, which is the last entry in the list. This "Detail Level" represents the actual gameplay surface, and you should always try to manage the generator so that the actors have no chance of leaving this area.

### What about the materials, what should I pay attention to?

It depends on the direction you want your game to take. If you're aiming for something more realistic, using a "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)" along with "[Material Index](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#material-index)" would be your choice to emphasize smooth transitions.

If you're going for a more classic or planar look, you should avoid using the "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)" and instead work with "[World Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-materials)" and "[Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#material)" to maintain that charm.

In the case of Option A, you work with only one material per "Detail Level", which should support the transition between blocks. The final result depends entirely on your design choices.

Option B takes a slightly different approach. Here, each block type is assigned a different material. The advantage here is clearly performance, as there are fewer instructions in the material. The obvious disadvantage is the sharp edges between the polygons.

Regardless of which option you choose, it's important that when it comes to textures, you only work with the LocalPosition and WorldPosition in the materials. TexturePosition contains data that may not be useful for you and should therefore only be used in the "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)".

### How can I create commands for FastNoise? 
There is a tool from the creator for this, which you can download here on his site [Releases](https://github.com/Auburn/FastNoise2/releases).