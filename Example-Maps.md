# Example Maps

The plugin ships ten example maps, each with a pre-configured generator actor and a world definition of its own. They are the fastest way to see a feature at work, and the best place to copy a setup from. You find them in the Content Browser under `Plugins/PorismDIMsWorldGenerator Content/ExampleMapContent`, one folder per example.

Open a map, select the generator actor and press **TryStartGen** in the **Default** category of its Details panel, the same way [How to Use](How-to-Use) starts its first world. To look at how a map is built, open its world definition in the [WorldGen Config Window](WorldGen-Config-Window): the class picker in the toolbar lists the definition of every example.

Which map should you open first? That depends on what you are after:

| Map | Folder | Chunk Type | LOD layers | Open it for |
|---|---|---|---|---|
| *BlackForest* | BlackForest | ChunkSmooth | 5 | A complete world: six biomes, blended ground materials, deco meshes, Chunk Volumes, a lake level |
| *MicroBuilder* | MicroBuilderDemo | ChunkBasic | 5 | Classic blocks with caves, meshes and structure templates |
| *MicroBuilderSmoothMultiMaterial* | MicroBuilderDemo | ChunkSmooth | 5 | Multi-Material blending on smooth terrain |
| *SigmondMap* | Sigmond | ChunkBasic | 4 | A world that is one chunk high |
| *SmallPlanet* | SmallPlanet | ChunkSmooth | 3 | Planet Mode on a small round world |
| *LargePlanet* | LargePlanet | ChunkSmooth | 7 | Planet Mode at scale, with ten biomes |
| *IslandPyMap* | IslandPy | ChunkHexagonal | 2 | Hexagonal blocks and a bounded world |
| *DesertArenaMap* | DesertArena | ChunkSmooth | 2 | Biomes that cut into each other and add to each other |
| *DomainTestMap* | DomainExamples | ChunkBasic | 1 | One domain shape at a time |
| *CamCubeMap* | CamCube | ChunkBasic | 1 | A noise graph as bare terrain |

The LOD layers of every map are listed from the coarsest to the finest, the order the [LOD stack](LOD-and-View-Range#the-lod-stack) uses.

## BlackForest

<p><img width="896" alt="The Black Forest example map on a hillside: heather and wild flowers in front, a path between sandstone rocks and dead trunks, tall pines on the slope and the wooded plain in the haze behind" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/black-forest.jpg" /></p>

The richest of the examples: a forest world with trees, plants, rocks, lakes and ground fog. If you want to see how the pieces of a finished world fit together, this is the definition to read.

- **Definition**: *BlackForestWorldDef*. Five LOD layers, all ChunkSmooth with **Use Multi Material**, at a **Block Size Multi** of 16, 8, 4, 2 and 1.
- **World shape**: endless on X and Y, a single chunk on Z, with a flat ocean at a **Starting Ocean Height** of 48 that fills the lakes.
- **Biomes**: Shore, ValleyMeadows, BroadleafForest, MixedMountainForest, Highlands and RidgeHeaths. Three of them place [Chunk Volumes](Biome-Configurations#chunk-volumes).
- **Resources**: two [Multi-Material groups](Multi-Material-and-Seamless-Material-Blending#material-groups), 165 world meshes and 193 deco meshes.
- **Terrain**: the **World Gen** noise is a noise Blueprint, so the whole relief can be opened in the [Blueprint Noise Editor](Blueprint-Noise-Editor).

Shadows are on for the three finest layers and collision for the finest one only. [LOD and View Range](LOD-and-View-Range#per-lod-feature-switches) has the reasoning behind switching features off layer by layer.

## MicroBuilder

<p><img width="896" alt="The MicroBuilder example map: a hillside of cubic blocks with grass and trees, and a stone building placed by a structure template on the left" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/micro-builder.jpg" /></p>

A block world with hills and caves, and the map to experiment on. Most of the world pictures in this wiki were taken here.

- **Definition**: *MicroBuilderWorldDef*. Five LOD layers, all ChunkBasic, at a **Block Size Multi** of 16, 8, 4, 2 and 1, with a **Sector Count** of 8 on every axis.
- **World shape**: endless on all three axes, up and down included.
- **Biomes**: Hillland and Cave.
- **Resources**: 14 world meshes, 3 deco meshes and 10 [structure templates](Structure-Templates), with three template selectors that pick between them.

The four chunk type pictures on [Shape Generation](Shape-Generation) are this map with the **Chunk Type** of its layers changed. The same world comes back cubic, hexagonal or smooth, see [Multiple Shape Calculation Approaches](Shape-Generation#multiple-shape-calculation-approaches).

## MicroBuilderSmoothMultiMaterial

<p><img width="896" alt="The MicroBuilderSmoothMultiMaterial example map: hills as smooth terrain whose ground materials fade into each other, with grass, a few trees and the sea behind" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/micro-builder-smooth.jpg" /></p>

The second map of the *MicroBuilderDemo* folder shows the same kind of hills as smooth terrain, with the ground materials fading into each other instead of ending at block borders.

- **Definition**: *MicroBuilderWorldDefMultiMaterial*. Five LOD layers, all ChunkSmooth, every one with **Use Multi Material** on.
- **World shape**: endless on all three axes, with a flat ocean at a **Starting Ocean Height** of -64.
- **Biomes**: Hillland only.
- **Resources**: four Multi-Material groups, 5 world meshes and 9 structure templates.

Open it next to [Multi-Material and Seamless Material Blending](Multi-Material-and-Seamless-Material-Blending) when you set up your first group. The groups, the master material that was built for them and the per-LOD switch are all in place here.

## SigmondMap

<p><img width="896" alt="The Sigmond example map from above: sand, snow and grass biomes side by side, ring-shaped structures on the sand and water between the land" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/sigmond.jpg" /></p>

A wide world that is exactly one chunk high. The chunk is 16 by 16 blocks on the ground and 256 blocks tall, and the Z axis is set to **Single Chunk**, so the generator only ever spreads out sideways.

- **Definition**: *SigmondWorldDef*. Four LOD layers, all ChunkBasic. The coarsest one covers 32 by 32 sectors at a **Block Size Multi** of 2.
- **World shape**: endless on X and Y, a single chunk on Z, with a flat ocean at a **Starting Ocean Height** of 0.
- **Biomes**: Grass, Sand and Snow.
- **Resources**: 14 world meshes, 3 deco meshes and 10 structure templates.

This is the layout to start from for a top-down or 2.5D game. [Axis Behavior](LOD-and-View-Range#axis-behavior) explains the setting, and [Flat Worlds and Planets](Flat-Worlds-and-Planets#per-axis-behavior) shows what it does to the view range.

## SmallPlanet

![SmallPlanet](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Flat-Worlds-and-Planets/small-planet.png)

A small round world. **Planet Mode** is on and all three axes are set to **Zero Orientation**, which anchors the world at the origin instead of letting it follow the player.

- **Definition**: *SmallPlanetNodeDef*. Three LOD layers, all ChunkSmooth with **Use Multi Material**.
- **World shape**: a planet around the world origin, its surface about 210 blocks out.
- **Biomes**: Desert, Hillland, Mountain and Swamp.
- **Resources**: three Multi-Material groups, 11 world meshes and 3 deco meshes.

[Flat Worlds and Planets](Flat-Worlds-and-Planets) uses this map for its pictures, including what the two ocean modes do to a planet.

## LargePlanet

<p><img width="896" alt="A part of the LargePlanet example map from high above, shown unlit: the curved surface of the planet with a sand-coloured biome and a green one" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/large-planet.jpg" /></p>

The same idea at a far larger scale. The player starts about 10,000 blocks away from the centre of the planet.

- **Definition**: *WorldDefPlanetNode*. Seven LOD layers, all ChunkSmooth with **Use Multi Material**, from a **Block Size Multi** of 32 down to 1.
- **World shape**: **Planet Mode** with all three axes endless.
- **Biomes**: ten of them, Desert, Hillland, Mountain, Swamp, Cave, OnlyBuilding, LastStanding, Core, Connection and Cut.
- **Resources**: two Multi-Material groups, 11 world meshes and 3 deco meshes.

Give this map a few minutes after the first **TryStartGen**. Seven layers have a lot of ground to cover before the view is complete, and later starts read most of it from the cache.

## IslandPyMap

<p><img width="896" alt="The IslandPy example map seen from one corner: a green island of hexagonal blocks with a dark volcano on it" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/island-py.jpg" /></p>

An island with a volcano, built from hexagonal blocks. The world is bounded: all three axes are set to **Zero Orientation**, so it stays anchored at the origin and ends at a visible edge.

- **Definition**: *IslandPyWorldDef*. Two LOD layers, both ChunkHexagonal, with a **Sector Count** of 16 and of 4.
- **Biomes**: Surface and Volcano, each with a domain noise and a biome noise of its own in the folder *BiomeAndDomain*.
- **Resources**: 5 world meshes, 3 deco meshes and 9 structure templates.
- **Cameras**: the level carries eight camera actors, at the four corners, above the island and at three hand-picked spots.

[A Guide about Biome Generation](A-Guide-about-Biome-Generation#islandpy) walks through how this island is put together.

## DesertArenaMap

<p><img width="896" alt="The DesertArena example map: sand-coloured rock spires around an arena, and a green island floating above it" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/desert-arena.jpg" /></p>

A desert arena with an island floating above it. The interesting part is how its four biomes work on each other, and their names say what each one is there for.

- **Definition**: *DesertArenaWorldDef*. Two LOD layers, both ChunkSmooth with **Use Multi Material**.
- **World shape**: bounded, all three axes on **Zero Orientation**, with a flat ocean at a **Starting Ocean Height** of -144.
- **Biomes**: Desert, Cut, HeightEnhance and FlyingIsland.
- **Resources**: five Multi-Material groups, 7 world meshes and 9 structure templates.

Read it together with [Biome Configurations](Biome-Configurations) to see how a **Domain Noise** decides where each biome applies.

## DomainTestMap

<p><img width="896" alt="The DomainTestMap example: a single square prism, the shape of the domain noise SquarePrism, standing in an otherwise empty world" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/domain-test.jpg" /></p>

The smallest definition of all, made to look at one shape at a time. It has no biomes and a single material. What you see is the noise in the **Gen Only Test** field of the [World page](WorldGen-Config-Window#shaping), and nothing else.

- **Definition**: *DomainTestWorldDef*. One LOD layer, ChunkBasic, with a **Sector Count** of 12.
- **World shape**: bounded, all three axes on **Zero Orientation**.
- **Shapes**: the folder *Domain* holds five noise Blueprints to put into the field: CubeDomain, Shell, Sphere, SquareCone and SquarePrism. The map ships with SquarePrism.

Use it to check a domain before it goes into a biome. Swap the Blueprint, start the generator again and you see the exact volume the domain covers.

## CamCubeMap

<p><img width="896" alt="The CamCube example map: a cube of terrain in one glowing green material against a black background, its surface cut into rounded terraces" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Example-Maps/cam-cube.jpg" /></p>

A cube of terrain in front of a black background, made to show and compare what a change to a noise graph does. It is the map behind the pictures of [A Guide about Noise Modification](A-Guide-about-Noise-Modification#camcube).

- **Definition**: *CamCubeWorldDef*. One LOD layer, ChunkBasic, with a **Sector Count** of 8 and chunks of 32 blocks.
- **World shape**: bounded, all three axes on **Zero Orientation**.
- **Biomes**: a single one, Test. The folder holds the noise Blueprints *CamCubeBiome* and *CamCubeDomain* for it.
- **Cameras**: eight camera actors, four for the surface and four for the fully generated cube.

Change the graph in *CamCubeBiome*, start the generator again and compare the views. The [Noise Preview](Noise-Preview) does the same for a single graph without a map.

## The DefaultGen folder

*DefaultGen* is the one folder without a map. It holds three generator Blueprints, *PrimaryWorldGenerator*, *SecondaryWorldGenerator* and *MicroWorldGenerator*, and a world definition for each of them. The start sequence that [How to Use](How-to-Use#starting-the-generator-in-a-game) walks through is the Begin Play of *PrimaryWorldGenerator*.

## Where to go next

- **Start your first world on one of these maps**: [How to Use](How-to-Use).
- **Read a definition field by field**: [WorldGen Config Window](WorldGen-Config-Window).
- **The render settings the example maps are developed with**: [Performance Tuning, WorldGen Render Settings](Performance-Tuning#worldgen-render-settings).
- **Chunk types and what each one is good at**: [Shape Generation](Shape-Generation).
- **Planet Mode and the per-axis behavior**: [Flat Worlds and Planets](Flat-Worlds-and-Planets).
- **If nothing fits**, Discord is the fastest way to get help: https://discord.gg/GfNJUjvGM9
