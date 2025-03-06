The "[Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker)" Interface is an extension for your essential player-relevant actors. It gives you the ability to register an actor in the World Generator (ChunkWorld) so that the generator begins to track it. The effect of tracking is that the generator generates and maintains missing chunks around the actor at regular intervals.

![Interface](https://github.com/user-attachments/assets/829b9cb5-b5ff-4d15-86f2-ac5b2b907a75)

Typical use cases for the interface include all actors that rely on a permanent simulation of their environment and must not degenerate, such as players and perhaps buildings, boss enemies, or vehicles. It may be necessary to consider an oversized actor separately to ensure that collisions remain loaded even if the player moves away.

Now, let's delve into the functions of the interface:

# Walker Position Info

This will give the chance to obtain Info regarding the Position of the current Chunk World Walker.

Such Infos are the "[Chunk](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#chunk)" itself, "[Detail Level](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#detail-level)", "[Block Chunk Index](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#block-chunk-index)", "[Block Chunk Pos](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#block-chunk-pos)", "[Chunk Grid Pos](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#chunk-grid-pos)" and "[Block World Pos](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming#block-world-pos)".
It can be used to for example check if the current Chunk the Walker is at is ready, via the Detail Level.

![BreakWalkerInfo](https://github.com/user-attachments/assets/9f3eb95c-115b-4e0b-9201-6d39f9dc3cee)

# Get View Distance Multiplier

A practical way to dynamically influence the viewing distance. The source for this function could be a setting in the options or an average calculation based on FPS.

In the case of average calculation, be mindful that the indication should not change too quickly, as unloading and reloading chunks also require performance.

Also, you don't need to subtract too much from the viewing distance, since we're working with volumes here. 50% less viewing distance corresponds to 87.5% less burden on the computer.

You will need an array with a setting for each detail level/LOD, otherwise, the indication will be ignored.

![GetViewDistanceMultiplier](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4f12301f-57b3-4cb7-bd4b-393d19d528bb)

# Get Tracing Vector

This is needed for the sight direction of the actors. Chunks in the field of view can then be processed with higher priority.

![GetTracingVector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5548b48e-30a6-451b-b504-e13982865e9f)

# Get Tracing Location

Used to specify the UE World Position of the actors. The World Generator will then use these to determine the required chunks.

![GetTracingLocation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d52eac44-ebef-4bc2-abf9-8ba377ae79a2)
