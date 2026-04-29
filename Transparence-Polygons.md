# Transparence Polygons

Voxel rendering normally hides every face that sits behind another solid block. That is fine for opaque blocks: the renderer does not waste polygons on geometry the player cannot see. For glass, water, ice, leaves, or any other transparent material it falls apart, because you actually want to see through to the blocks behind, and the hidden faces are exactly the ones that should still render.

Transparence Polygons is the per-LOD switch that fixes this. With it active, the generator emits the extra polygons that would normally be culled when a transparent material is present:

- The back side of the transparent block itself, so light passing through hits a real surface instead of a missing face.
- The faces of opaque neighbours that point into the transparent block, so the view through the glass shows the actual surrounding terrain instead of empty space.

The result is that a window of glass blocks shows the room beyond, a body of water shows the rock floor underneath, and a leaf canopy shows the branches inside.

## Configuration

Two pieces are needed for transparency to work:

1. The materials that should behave as transparent are flagged in **World Material Defs** on the [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs). Each material has a *Support Transparency* setting; turn it on for materials whose neighbours should still render their facing polygons.
2. The LOD layers that should generate the extra polygons have **Transparency Support** turned on, in the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).

Both pieces are needed: without the material flag the generator does not know what to treat as transparent, and without the per-LOD switch the layer culls the extra polygons normally.

## Per-LOD activation

Transparency Support is a switch you turn on per LOD, not globally. The reason is simple: the extra polygons cost vertices and draw time, and on distant LODs the player rarely notices whether you can see "through" a far-off window. Keep transparency on for the close layers and turn it off on the distant ones to save geometry where it does not visually matter.

![TODO: Side-by-side screenshot of glass blocks with Transparency Support off (showing void behind) and on (showing the actual room).]()

## Where to go next

- **Turn on the per-LOD switch**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **Flag materials as transparent**: [World Generator Definition, World Material Defs](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-material-defs).
- **Author the master material that renders the transparent slots**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
