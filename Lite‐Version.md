Hi and welcome to the PorismDIMsWorldGenerator Wiki!

First of all, thank you for your interest in our product.

To briefly address this part of the documentation, as the title suggests, this section is about the Free Version of the generator and the differences it has compared to the Full Version.

To clarify one point in advance, the Free Version is a fully functional product, allowing you to create a game just as you would with the Full Version. We have simply removed some features that are primarily needed for larger games, while trying to ensure the development process remains mostly unaffected. This way, you can test the product at your leisure and decide to upgrade seamlessly just before release.

Another important point, the Free Version will only get better over time, not worse. Everything we have intended to provide will remain available.

Also important, whether you are using the Free Version or the Full Version, you are warmly welcome on our Discord. We appreciate all bug reports and suggestions and ideas for improvements. https://discord.gg/GfNJUjvGM9

# Now, to briefly address the current limitations:

## Network Replication
The Full Version includes integrated synchronization for terraforming and the associated save data. If you do not require terraforming, this makes no difference to you.
## Cache Drive Save
The Full Version can save already generated chunks on the hard drive and in memory, which significantly speeds up the chunk loading depending on hardware and generator settings by 5 to 20 times. The Free Version can only save in memory and loses the data after a restart. (This does not affect save files, of course.)
## Generator Cache
The Full Version has an additional cache to speed up complex tasks such as placing grass with advanced surface control.

## Other limitations
The following limitations are more related to the calibration of the generators and are visible in the UI in Unreal:

### Generator Related
"[Chunk World Per](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-per)": 
This is only for performance fine-tuning options.

"[Chunk World Threads](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-world-threads)": 
With these settings, you would normally configure the number of threads and the balancing. Three threads are pre-set, which is generally sufficient for any game without extremely fast movements.

"[Max Cache Mem Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#max-cache-mem-use)": 
This is limited to 512 MB, which is enough to cover a large part of the game area in most games, with challenges arising only in large open worlds.

"[On Chunk Events](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#onchunk-events)": Events, that give the opportunity to react to certain chunk Events.

### Biome Related
"[Use Soft Normals](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#use-soft-normals)": 
Makes mesh edges appear rounded.

"[Crumple Limit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#crumple-limit)", "[Crumple Seed](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#crumple-seed)", "[Bevels Limit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#bevels-limit)", "[Re Normal Limit](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#re-normal-limit)": 
These are only for calibration purposes, the actual functions remain available.

"[Noise Scale](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#noise-scale)":
Gives the possibility to edit the input coordinates to the noise generator, in combination with the actor scale you can then edit the block density on an axis without having to change the noise command.

"[Biome Hidden](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#biome-hidden)":
Gives the possibility to temporarily hide biomes to get a better filtered view.

"[CubicX2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools#cubicx2)": Only SoftNormal is supported in combination with the other features, in the Free-Version. It is not possible, to deactivate SoftNormal in the Free-Version. Also, it is not possible, like with Cubic, to fine-tune the calibrations.

"[Gen Template Detail level](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#gen-template-detail-level)": This allows, for an earlier LOD Level usage in regard of the noise. Meaning, the detail level of the blocks will stay the same, even thought it looks bigger.

### Block Related
"[Offset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#offset)", "[Bevel Z Offset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#bevel-z-offset)": Gives the possibility to rearrange a mesh model overall or if it is on a slope

"[Random Position Offset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#random-position-offset)", "[Random Max Rotation Steps](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#random-max-rotation-steps)", "[Random Scale Offset](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#random-scale-offset)": Gives the opportunity to add random modifications to spawned mesh.

"[Random Mesh Selector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#random-mesh-selector)" Will add a new array, to use mesh from. Will randomly select one of the mesh in the array, with a higher chance for mesh with more weight.

"[Block Custom Value](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#block-custom-value)": Gives the opportunity to have an array of custom Values for each Block Position. Makes it much easier to implement stats like HP, Armor or other numbers to switch between states.



# Important to know
Please feel free to also take a look at the [Home](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki) section as well, as it contains important information about the general product.