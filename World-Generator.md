The World Generator (ChunkWorld) is the central unit of the plugin. It manages instance based where rendering is required, which resulting tasks need to be processed and to which threads they are assigned. 

Correspondingly, it is of course also the point of contact `[when it comes // for tasks linked]` to terraforming (but more on this in another article)

`[To go into all // Starting with]` the configuration options of the generator. Here are the variables:

# World Gen Def

`[In this category you will find all // The main hub of]` variables related to the surface. Changes in this area will directly influence the gameplay.

## Seed
`[Change this variable and everything will change, the entire generator uses the same seed and only this one. If the settings on 2 computers match the seed, you will get the same surface. // One of the founding pillars of the generated world. The same seed will be used for the whole generator, meaning if the settings of two computers are equal, and the seed matches too, the same world will be generated.]`

## World Gen Def Type
`[It is a reference to the "World Generator Definition" (WorldGenDef) class, in which you can determine how the surface is generated, reacts to collisions and is rendered. // This reference to the "World Generator Definition" (WorldGenDef) class can determine how the surface is generated, react to collisions and lastly is already rendered.]`

These settings are deliberately isolated so that you can easily overwrite them with this variable. Please do not forget that the generator should be switched off when setting. Also important, if you handle this incorrectly, you could damage the save files.

## Mesh Component
The component that is used for rendering and physics. Normally there is nothing to change here, but if you want to create an extension of the component, this is the way to install it.

# Chunk World Per

Settings in this area only affect performance.

## Chunk Refresh Time
Determines how often the generator checks for position changes of the observed "Chunk World Walker". (ChunkWorldWalker is an interface that you can install in your game character, for example, so that the generator follows it, but more on that in a separate article)

This specification is in frames, so the number 20 would determine that the generator only checks the positions every 20 frames.
If you set -1, it will always check every frame. 

How often you want to check depends entirely on the use case of the generator. If you are working with a short range of vision at very high speeds, a check per frame would be advisable to avoid falling out of the map. If you are only traveling rather slowly in the game and have a higher range of vision up to the edge of the map, less frequent checks are also completely sufficient.

It is true that a different thread is used for this check, but you don't want to permanently stress a CPU core with the refrain of the world.

## Chunk Out Of Range
With this variable, you can decide how long a chunk may be out of range before it is deleted. This specification refers to the "Chunk Refresh Time" interval, which means that, for example, with a setting of 5, a chunk may be out of range for a maximum of 5 refresh cycles before it is deleted from the surface.

Why keep the chunks at all?
Creating a chunk costs the CPU 20 ms, for example, depending on its size and complexity. 1000 chunks can be created in one refresh cycle. If the player is now mainly running in circles, we would be wasting a huge amount of power if we didn't keep the chunks at least a little longer.

So why delete them at all?
Also, a good question, chunks need Memory, load the physics and the graphics card. If you only have one small map, you can theoretically manage without deleting. But if you can run several million blocks, things look a little different.

Also important, what happens when you teleport or move quickly? If you wait too long before deleting, it can take up a lot of Memory.

# Chunk World Threads

All variables listed in this category always refer in some way to the thread pool of the generator.

## Max Pri Tasks
Before we go into the variables, we should probably first clarify what a task is in this context. In this case, a task is the render request of a chunk. This is always processed on a thread from the pool.

This request then entails more or less work, depending on the situation. 
For new chunks, it is first necessary to generate them, while old chunks can be retrieved from the hard disk or the memory.
Once the thread has received all the relevant data from one of the two sources, it starts to create the mesh. Depending on whether the chunk is relevant to collision, the collision mesh is then created with the help of Unreal's physics engine.