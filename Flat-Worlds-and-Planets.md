# Flat Worlds and Planets

By default, the world generator treats +Z as up and lays terrain out on a flat axis grid: each X, Y, Z axis behaves independently, gravity points down in world space, and oceans fill below a configurable height. That covers the standard case from a 2.5D platformer to a wide open-world flat map.

For round worlds, **Planet Mode** on the World Generator Definition switches the concept of "up" to a radial direction from the world origin. The terrain shape itself still comes from your noise graphs (building a sphere is up to you), Planet Mode just lets the related systems behave consistently with a radial concept of up.

## What Planet Mode actually does

Toggling Planet Mode changes a few generator-side checks:

- The around-center ocean mode becomes available, so the ocean fills around the world origin (a sphere of water) instead of below a flat height.
- Decoration meshes align to the surface normal of the planetoid rather than to world Z.
- Generator-side logic that asks "which way is up?" uses the radial direction.

It does not turn a flat-world noise graph into a sphere on its own, that part is yours.

## Per-axis behaviour

Independent of Planet Mode, each axis (X, Y, Z) can be configured with one of three behaviours:

- **Infinity**: the standard. The map follows the player infinitely up to the integer and file-system limits. Use this for any axis you want to be "endless".
- **Zero Orientation**: the axis is anchored at origin and does not follow the player. Useful for planar worlds, ring worlds, or fixed-height games. Going too far on this axis hits a visible edge.
- **Single Chunk**: only one chunk of the coarsest LOD is rendered on this axis. Useful for 2.5D scenes with a shallow depth.

Combining these axis behaviours covers the common flat and 2.5D layouts: a side-scrolling platformer might use Single Chunk on Z, a top-down isometric game might use Single Chunk on X (looking down a corridor), and a normal flat world keeps all three on Infinity.

For round worlds, Planet Mode plus the around-center ocean mode covers the most common planetoid setup once your noise graphs produce the planet shape.

![SigmondViewRange](https://github.com/user-attachments/assets/49c07f45-1291-4fd2-9035-42bda73fcd59)
![SmallPlanet](https://github.com/user-attachments/assets/bf7a8079-c154-4c54-90d9-c8357066a7df)

## Where to go next

- **The Planet Mode toggle in the visual editor**: [WorldGen Config Window, Planet Mode group](WorldGen-Config-Window#planet-mode).
- **The per-axis Axis Behavior controls**: [WorldGen Config Window, World Section General group](WorldGen-Config-Window#general) and [LOD and View Range, Axis Behavior](LOD-and-View-Range#axis-behavior).
- **Around-center ocean mode**: [WorldGen Config Window, Ocean group](WorldGen-Config-Window#ocean) and [Biome Configurations, Per-biome ocean override](Biome-Configurations#per-biome-ocean-override).
- **TopLayerAround and BottomLayerAround scan modes** that use the radial up direction: [Biome Configurations, Scan Type](Biome-Configurations#scan-type).
- **Rotate To Point on mesh instances** for planet-perpendicular trees and props: [Instanced Static Mesh Support, Rotate to Point](Instanced-Static-Mesh-Support#rotate-to-point).
- **Author noise graphs for planet shapes**: [A Guide about Noise Modification](A-Guide-about-Noise-Modification) and [A Guide about Biome Generation](A-Guide-about-Biome-Generation).
