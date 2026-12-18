# Flat Worlds and Planets

By default, the World Generator treats +Z as up and lays terrain out on a flat axis grid: each X, Y, Z axis behaves independently, gravity points down in world space, and oceans fill below a configurable height. That covers the standard case from a 2.5D platformer to a wide open-world flat map.

For round worlds, **Planet Mode** on the WorldGenDef switches the concept of "up" to a radial direction from the world origin. The terrain shape itself still comes from your noise graphs (building a sphere is up to you), Planet Mode just lets the decoration on top of it behave consistently with a radial concept of up. The window marks the toggle as an experimental feature.

<p><img width="436" alt="The World page of the Small Planet definition: all three axes of Axis Behavior on Zero Orientation and Planet Mode checked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Flat-Worlds-and-Planets/planet-world-page.png" /></p>

## What Planet Mode actually does

Toggling Planet Mode changes how [deco meshes](Instanced-Static-Mesh-Support) read the ground they stand on:

- The normal check of a deco mesh measures against the radial direction instead of world Z, so "faces up" means "faces away from the world origin" everywhere on the planetoid.
- Deco meshes that align to the polygon normal are rotated in that radial frame rather than against world Z.
- Deco meshes do not stretch up to a water surface in Planet Mode, because that reads a flat water level.

<p><img width="896" alt="Without Planet Mode up is world +Z at every point of the ground, with Planet Mode up points away from the world origin all around a round world" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Flat-Worlds-and-Planets/up-direction.png" /></p>

It does not turn a flat-world noise graph into a sphere on its own, that part is yours. Two neighbors of Planet Mode are settings of their own and work with or without the toggle: the around-center ocean (**Generate Ocean** set to **Around Center**, a sphere of water around the Ocean Center, by default the world origin, instead of a flat sea level) and the [TopLayerAround and BottomLayerAround scan types](Biome-Configurations#scan-type), which scan toward and away from a Direction Point.

<p><img width="896" alt="The SmallPlanet example with a Starting Ocean Height of 208 in both ocean modes, shown unlit. Around Center fills the basins all around the planet up to 208 blocks from the world origin. Flat fills everything below a level of 208 blocks, so only the top of the planet stands out of a flat sea" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Flat-Worlds-and-Planets/ocean-around-center-and-flat.jpg" /></p>

## Per-axis behavior

Independent of Planet Mode, each axis (X, Y, Z) can be configured with one of three behaviors:

- **Infinity**: the standard. The map follows the player infinitely up to the integer and file-system limits. Use this for any axis you want to be "endless".
- **Zero Orientation**: the axis is anchored at origin and does not follow the player. Useful for planar worlds, ring worlds, or fixed-height games. Going too far on this axis hits a visible edge.
- **Single Chunk**: only one chunk of the coarsest LOD is rendered on this axis. Useful for 2.5D scenes with a shallow depth.

<p><img width="896" alt="One axis as a row of chunks for each Axis Behavior: Infinity loads the chunks around the walker, Zero Orientation the chunks around the world origin, Single Chunk one chunk of the coarsest LOD layer" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Flat-Worlds-and-Planets/axis-behavior.png" /></p>

Combining these axis behaviors covers the common flat and 2.5D layouts: a side-scrolling platformer puts Single Chunk on the axis the camera looks along, a top-down game with a shallow world puts it on Z, and a normal open world keeps all three on Infinity.

For round worlds, Planet Mode plus the around-center ocean mode and the Around scan types cover the most common planetoid setup once your noise graphs produce the planet shape.

![SigmondViewRange](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Flat-Worlds-and-Planets/sigmond-view-range.png)

![SmallPlanet](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Flat-Worlds-and-Planets/small-planet.png)

## Where to go next

- **The Planet Mode toggle in the visual editor**: [WorldGen Config Window, Planet Mode group](WorldGen-Config-Window#planet-mode).
- **The per-axis Axis Behavior controls**: [WorldGen Config Window, World Section General group](WorldGen-Config-Window#general) and [LOD and View Range, Axis Behavior](LOD-and-View-Range#axis-behavior).
- **Around-center ocean mode**: [WorldGen Config Window, Ocean group](WorldGen-Config-Window#ocean) and [Biome Configurations, Per-biome ocean override](Biome-Configurations#per-biome-ocean-override).
- **TopLayerAround and BottomLayerAround scan modes** that use the radial up direction: [Biome Configurations, Scan Type](Biome-Configurations#scan-type).
- **Rotate To Point on mesh instances** for planet-perpendicular trees and props: [Instanced Static Mesh Support, Rotate to Point](Instanced-Static-Mesh-Support#rotate-to-point).
- **Author noise graphs for planet shapes**: [A Guide about Noise Modification](A-Guide-about-Noise-Modification) and [A Guide about Biome Generation](A-Guide-about-Biome-Generation).
