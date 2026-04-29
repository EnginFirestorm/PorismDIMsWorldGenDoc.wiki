# Transparence Polygons

Voxel rendering normally hides every face that sits behind another solid block. That is fine for opaque blocks: the renderer does not waste polygons on geometry the player cannot see. For glass, water, ice, leaves, or any other transparent material it falls apart, because you actually want to see through to the blocks behind, and the hidden faces are exactly the ones that should still render.

Transparence Polygons is the per-LOD switch that fixes this. With it active, the generator emits the extra polygons that would normally be culled when a transparent material is present:

- The back side of the transparent block itself, so light passing through hits a real surface instead of a missing face.
- The faces of opaque neighbours that point into the transparent block, so the view through the glass shows the actual surrounding terrain instead of empty space.

The result is that a window of glass blocks shows the room beyond, a body of water shows the rock floor underneath, and a leaf canopy shows the branches inside.

## Configuration

Two pieces are needed for transparency to work:

1. The materials that should behave as transparent get the **Support Transparency** flag in the [Materials list](Multi-Material-and-Seamless-Material-Blending#support-transparency) of the WorldGen Config Window. Turn it on for materials whose neighbours should still render their facing polygons.
2. The LOD layers that should generate the extra polygons have **Transparency Support** turned on in the [LOD detail editor](LOD-and-View-Range#transparency-support).

Both pieces are needed: without the material flag the generator does not know what to treat as transparent, and without the per-LOD switch the layer culls the extra polygons normally.

## Per-LOD activation

Transparency Support is a switch you turn on per LOD, not globally. The reason is simple: the extra polygons cost vertices and draw time, and on distant LODs the player rarely notices whether you can see through a far-off window. Keep transparency on for the close layers and turn it off on the distant ones to save geometry where it does not visually matter. The toggle lives in the [LOD detail editor's Features group](LOD-and-View-Range#per-lod-feature-switches) of the WorldGen Config Window.

![TODO: Side-by-side screenshot of glass blocks with Transparency Support off (showing void behind) and on (showing the actual room).]()

## Where to go next

- **Turn on the per-LOD switch**: [LOD and View Range, Transparency Support](LOD-and-View-Range#transparency-support).
- **Flag materials as transparent**: [Multi-Material, Support Transparency](Multi-Material-and-Seamless-Material-Blending#support-transparency).
- **Author the master material that renders the transparent slots**: [Material Tools](Material-Tools).
- **Where transparent materials live in the visual editor**: [WorldGen Config Window, Materials list](WorldGen-Config-Window#the-nine-sub-categories).
