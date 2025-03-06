The World Generator (ChunkWorld) serves as the plugin's central hub. It dictates rendering positions and assigns threads for various tasks. Being an actor instance, you can effortlessly operate multiple generators concurrently.

Additionally, it serves as the nexus for terraforming exchanges (more details on this later).

Now, let's explore the configuration options available for the generator, starting with the variables:

# World Gen Def

In this category you will find all variables related to the surface. Changes in this area will directly influence the gameplay.

## Seed
One of the foundational elements of the generated world. The same seed is used for the entire generator. If the settings of two computers are identical and the seed matches, the same world will be generated.

## World Gen Def Type
This references the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)" (WorldGenDef) class, which determines how the surface is generated, reacts to collisions, and how it should be rendered.

These settings are deliberately isolated so that you can easily overwrite them with this variable. However, be cautious when handling this, as incorrect editing could damage save files. Remember to switch off the generator before making changes.

## Mesh Component
The component used for rendering and physics. Typically, there's no need to change anything here. However, if you want to create an extension of the component, this is where you'd do it.

![Demo](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5a1da2ca-5b8a-4dae-8004-017f527c2a92)

# Chunk World Features

## Use Chunk Auto Refresh
If you want to work without automatic loading, deletion and tracking of the chunks, this would be the way to go.
Deactivation during operation is possible and is comparable to a kind of pause state for the functions mentioned.

## Use Chunk Noise Generator
If deactivated, all new cache chunks are initialized with air, the save data is not affected and you can continue working as usual using the terraform functions. 

## Show Debug Data 
Decide here whether the debug data links should be visible at the top

# Chunk World Per

Settings in this area solely affect performance.

## Chunk Refresh Time
Determines how often the generator checks for position changes of the observed "[Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker)". This specification is in frames. For example, a setting of 20 means the generator checks positions every 20 frames. Setting it to -1 means it checks every frame.

![CheckChunkPoses](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/de1d920f-95d8-4a0d-b7d1-46049222db53)

The frequency of checks depends on the generator's use case. For high-speed, short-range vision scenarios, checking every frame is advisable to avoid falling out of the map. However, for slower gameplay with a higher range of vision, less frequent checks are sufficient.

It is true that a different thread is used for this check, but you don't want to permanently stress a CPU core with the refrain of the world.

## Chunk Out Of Range
Determines how long a chunk may be out of range before it is deleted. This specification refers to the "[Chunk Refresh Time](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#chunk-refresh-time)" interval. For example, with a setting of 5, a chunk may be out of range for a maximum of 5 refresh cycles before it's deleted.

Why keep the chunks at all?
Creating a chunk costs the CPU 20 ms, for example, depending on its size and complexity. 1000 chunks can be created in one refresh cycle. If the player is now mainly running in circles, we would be wasting a huge amount of power if we didn't keep the chunks at least a little longer.

So why delete them at all?
Also, a good question, chunks need Memory, load the physics and the graphics card. If you only have one small map, you can theoretically manage without deleting. But if you can run several million blocks, things look a little different.

Also important, what happens when you teleport or move quickly? If you wait too long before deleting, it can take up a lot of Memory.

## Target Frame Time Min
Is part of an automatic visibility range balance system.
If the delta time is less than this value, the generator will automatically increase the visibility range.

## Target Frame Time Max
Is part of an automatic visibility range balance system.
If the delta time is greater than this value, the generator will automatically reduce the visibility range.

## Frame View Range Factor Min
Is part of an automatic visibility range balance system and represents the minimum visibility range for the generator.

## Frame View Range Factor Max
Is part of an automatic visibility range balance system and represents the maximum visibility range for the generator.

# Chunk World Threads

All variables in this category relate in some way to the generator's thread pool.

Before diving into the variables, let's clarify what a task is in this context. A task refers to the render request of a chunk, processed on a thread from the pool.

This request entails varying degrees of work, depending on the situation. For new chunks, generation is required, while old chunks can be retrieved from the hard disk or memory. Once the thread has all relevant data, it starts creating the mesh, and depending on collision relevance, creates the collision mesh using Unreal's physics engine.

![Workload](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/806a57e6-0894-4122-8d9a-e08512376d21)

## Max Pri Tasks
The maximum number of threads exclusively reserved for the primary zone of the play area. The primary zone, defined by "[Primary Range](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#primary-range)" around the "[Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker)", must be processed with the highest priority. These threads are usually used only under maximum load.

## Max Sec Tasks
These threads handle everything outside the primary zone (usually distant chunks). However, depending on workload, these threads may also assist in the primary zone.

## Max File Tasks
Unlike the other two types of tasks, this one doesn't involve rendering but focuses solely on generating. These tasks handle chunks that are not yet within the player's visible range, but may become relevant in the future.

Generating a new chunk typically consumes around 90% of the total processing time, with the remaining 10% dedicated to mesh preparation. The algorithm behind this process is designed to efficiently prepare numerous chunks without gaps and then store them in the cache until they are needed.

If you're utilizing a hard drive cache, it's highly recommended to use this function, as it offers greater efficiency and ensures smoother gameplay. It's best to allocate the number of CPU cores that you can consistently dedicate to the generator for optimal performance.

![Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9b2b4e46-ace7-4c27-8bee-5144adc08d81)

## Primary Range
Determines the extent of the primary zone, calculated using the view range of the detail zone in the "[World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table)". If, for example, the detail zone has a view range of 128 blocks and this setting is 2, the result would be 256 blocks, covering part of the second zone as well.

## File Range
Sets how far ahead the background tasks should generate chunks. Keep in mind that 1 file corresponds to 8x8x8 chunks. Setting it too high can cause significant workload.

## Virtual Thread Stack
Similar to the stack memory but only allocated when there's work, saving memory. Adjust this if the generator starts crashing due to changes like block counts per chunk (normally 32x32x32) or working with numerous biomes during generation.

# Chunk World Cache

Variables in this category pertain solely to the temporary or permanent storage of generated or processed chunks. Caching generator outputs is crucial for performance as it prevents redundant work.

![CacheUse](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/293e81c5-b44c-4e67-a22c-bb79cb539637)

## Use Cache
This controls whether the cache should be saved to the hard drive, which is generally recommended as it relieves the CPU strain, especially in larger maps, and persists across multiple gaming sessions.

You may consider disabling this setting only when working on biomes. (The generator uses a checksum in the cache files to ensure compatibility. However, changes in biomes or the seed will overwrite the cache.)

The data is already compressed in memory, so there's no need to worry about the hard drive. Even a SATA SSD is sufficient for this purpose.

Here's an example of cache utilization: In the same amount of time it takes for #1 to generate a chunk, more than 20 chunks can be loaded anew with #2 if cached data is available.

![Workload](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/07e3ed6e-c403-4645-9851-959511c5ecf2)

## Max Cache Mem Use
The maximum amount of memory (in MiB) the cache can use. Larger numbers reduce hard drive accesses.

## Cache Target
The absolute or relative directory where cache data is stored. Use separate folders for different maps/save files/seeds to avoid conflicts.

## Save Target
Similar to "[Cache Target](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#cache-target)", but for data caused by terraforming. If transferring a map with the same seed between computers, copying this folder alone is sufficient, as the cache only speeds up gameplay and can be regenerated on any computer.

## Auto Save and Manual Save
On default Auto Save is enabled in the generator, but if one wants to chose when the generator saves, it is possible to deactivate the automatic save function. One can find it in the Class Defaults of the "World Generator" in the "Chunk World Cache" Tab, or via a boolean Node of the Generator.

If disabled, the Generator wont save automatically anymore. Meaning the "Manual Save" Function is required to be used.

![ManualSave](https://github.com/user-attachments/assets/991199ad-c510-4bb1-9a9e-ed2e727bf431)

Please remember: Saving the generator clears garbage too. If no Manual Save is used for to long, the performance will drop.

# Chunk World Debug

Contains everything related to debugging.

## Debug Colors
Activates a special display mode where chunks are colored based on their detail level. Useful for checking collision ranges.

![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43bf8589-18e2-436f-af62-01b5b7767566)

# Chunk World Gen

This category contains functions necessary for operating the generator.

![Notes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/fe27e015-bc78-469a-ab1a-cc4e0c0d25ff)

## Is Running
Returns a Boolean indicating whether the generator is currently running. Can also be used for checks before turning it off. (The generator needs several frames for a clean stop).

## Add Chunk World Walker
Adds another actor with the "[Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker)" interface to track it for map rendering.

## Remove Chunk World Walker
Removes the specified actor from the list if it was previously added.

## Set Chunk World Walkers
If you know who should be observed, you can replace the entire array here.

## Start Gen
Executes the start sequence of the generator. Calling this function again will restart it, which may take a few frames as the generator needs to shut down first.

## Stop Gen
Gracefully shuts down the generator and frees up memory. Note that this will take multiple frames and is not a function for "EndGame". Plan ahead before stopping the game.

## Get Chunk Layer Count
Returns the number of defined chunk detail layers/LODs. This corresponds to the number of definitions in WorldGenDefType → WorldChunksDT.

Please note, this function works correctly only when the generator is running.

![GetChunkLayerCount](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/2abb7e13-aa97-4536-8429-5260b279d701)

# OnChunk Events

![OnChunkEvents](https://github.com/user-attachments/assets/f8383313-4293-423c-9a22-703394b31b47)

Gives the possibility to react to certain Chunk Events
Via the Detail Level and the Chunk Block World Pos one is able to accuratly tell, which Chunk was generated.

## OnChunkCreate

This event gives the oportunity to react to the creation of a Chunk
The New Mesh Instances can be used to interact with the Spawned Mesh or to spawn Actors depending on the Mesh.

Warning: This event is Async. It is recommended to use a delay function before any major changes.

## OnChunkDelete

This event gives the oportunity to react to the deletion of a Chunk

Warning: This event is Async. It is recommended to use a delay function before any major changes.

## OnChunkVisibilityChange

This event gives the oportunity to react to the Visibility Change of a Chunk.
Meaning it will too refere to its visibility as output. 

## OnChunkUpdate

This event gives the oportunity to react to the update of a Chunk
The New Mesh Instances can be used to interact with the Spawned Mesh or to spawn Actors depending on the Mesh.

Warning: This event is Async. It is recommended to use a delay function before any major changes.