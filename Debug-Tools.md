# Debug Tools

The generator carries a set of debug visualizations and live-stat readouts you toggle on the actor when you need them. Switched off they cost next to nothing, and they cover both quick "is the generator working?" checks and deeper "where is the time going?" tuning sessions.

## On-screen HUD

Turn on **Show Debug Data** on the ChunkWorld actor and the generator draws a compact HUD overlay at the top of the viewport: open chunk tasks, active threads, loaded chunks, the view range factor, the collision, render and instanced-mesh queues, vertex and polygon counts, your position and speed in blocks, cache activity, the biome and block under the camera, what the camera is looking at, and a one-line RAM report. Useful as a constant readout during development. The switch is on by default and the overlay is only drawn in development builds, so a shipping build shows nothing.

<p><img width="896" alt="The statistics overlay in an editor viewport over a finished world: eighteen coloured lines from CacheKey down to the RAM report" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Tools/hud-overlay.png" /></p>

The full per-field breakdown of what every number on the HUD means lives on [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).

## Debug colors

**Debug Colors** draws every LOD layer with that layer's [Debug Material](LOD-and-View-Range#debug-material) instead of its normal materials, a solid color per LOD in the example worlds. A layer without a Debug Material keeps its normal look. Useful for visualizing which LOD each chunk currently runs at, catching LOD bleed-through, or debugging meshing artifacts without the distraction of textures. The switch is read when the generator starts, so set it before the start, and switch it off and restart to render normally again.

<p><img width="896" alt="The same hillside without and with Debug Colors: with the switch on, every LOD layer is drawn in the one colour of its Debug Material" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Tools/debug-colors.jpg" /></p>

## Wireframe outlines

**Show Debug Chunk Lines** draws colored outlines around chunk-related boundaries. Each color means a different boundary type:

- The chunk outline has one fixed color per LOD layer. The color is computed from the layer's block size, so it is not the color of the layer's Debug Material.
- Batch outlines are cyan: groups of chunks scheduled together by the planner.
- File outlines are yellow: the cache and save file boundaries, important when you tune cache sizes or investigate terraforming that crosses file edges.

Useful for understanding where the work units actually sit in space.

<p><img width="896" alt="Show Debug Chunk Lines over the example map: chunk boxes in the color of their layer, red and green here, with the cyan batch outlines and the pale yellow file outlines between them" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Tools/chunk-lines.jpg" /></p>

## Collision overlay

**Show Debug Chunk Collision** renders the generated collision shapes on top of the visible mesh. Red is a box body (cheap), orange is a convex body (many more of them, they follow the surface). If you see orange where you expected red, you are generating heavier collision than necessary. The overlay only covers the chunks right around the camera, up to eight of them, and its lines fade out over 1600 units, so fly close to the ground you want to check. If you see nothing there, you have a collision gap.

<p><img width="896" alt="Show Debug Chunk Collision next to the camera: box bodies of a ChunkBasic layer in red, convex bodies of a ChunkSmooth layer in orange" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Tools/collision-overlay.jpg" /></p>

## Template debug

**Show Debug Template Center Blocks** draws a beacon at every template *decision* the generator makes, placed and rejected alike. That is the point of the display: when a template refuses to appear, the beacon tells you why. Critical when you author [Spawn Noise](Biome-Configurations#template-detail-editor-the-right-panel) and ground validation.

The colour is the verdict. The terms in the table (Max Foundation Depth, Height Ignore Threshold, ground filter, Validation Floor) are explained on [Structure Templates](Structure-Templates).

| Colour | Meaning |
|---|---|
| Cyan | placed |
| Hot pink | no terrain within Max Foundation Depth below the noise hit |
| Orange | buried, no surface indicator above within Height Ignore Threshold |
| Red | ground filter rejected the surface material |
| Violet | terrain reaches into the template past Height Ignore Threshold |
| Grey | a neighbour chunk rejected the candidate |
| Yellow | a footprint chunk was not ready (large templates, Validation Floor) |
| Brown | a footprint chunk was already too far along (large templates) |
| Blue | overlap conflict with another large reservation |

<p><img width="896" alt="Show Debug Template Center Blocks in an editor viewport right after generation: a cyan beacon on every placed template, with a thin line up from its anchor" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Debug-Tools/template-beacons.png" /></p>

Beacons are redrawn live every frame, so they follow you around:

- **Debug Template Center View Distance** (default `20000` cm): beacons inside this range are drawn in full every frame.
- **Debug Template Center Far Marker Min Blocks** (default `16`): beyond the view distance, only templates at least this many blocks big keep a distance-scaled far marker, so rare large structures stay visible on the horizon while common ones (trees) declutter. `0` gives every template a far marker.
- **Debug Template Center Lifetime**: has no effect on the display, kept for config compatibility.

## Per-LOD Debug Material

Each LOD layer has a [Debug Material](LOD-and-View-Range#debug-material) field that overrides every block material on that layer while [Debug Colors](#debug-colors) is on. Useful for visualizing which layer a piece of terrain is coming from during development: pick a bright magenta on the near layer, lime green on the mid layer, blue on the distant one, and the silhouette of where each LOD lives jumps out at a glance. Switch Debug Colors off again to return to normal materials.

## Gen Only Test

A debug field on the [World Section, Shaping group](WorldGen-Config-Window#shaping) that replaces all biome noise with a single noise graph. When set, the generator produces only that pattern, ignoring every biome's domain and instructions, useful for dialing in one piece of noise before wiring it into a biome. Pair it with the [Blueprint Noise Editor](Blueprint-Noise-Editor) to iterate on a graph quickly: edit the graph, regenerate, see the result without the biome system in the way.

Clear the field once the noise looks right and the regular biome pipeline runs again.

## The Debug Stats tool

For deeper analysis, the **Debug Stats** tool (Unreal's Mode dropdown, **ChunkWorld Tools**, then *Debug Stats* in the tool row) auto-targets whichever ChunkWorld your cursor hovers over and shows the full stats struct in a dedicated panel: per-LOD chunk and polygon counts, per-cache memory footprints, thread counts, open tasks and pending queues, the live adaptive view-range factor. Sweeping the mouse between two ChunkWorlds in the same scene lets you compare them side by side without selecting either.

The full stats reference is on [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).

## Reading stats from Blueprint

The same stats that drive the HUD and the Debug Stats tool are reachable from Blueprint via the *Get Debug Stats* function on the actor. Use this for in-game telemetry, custom dashboards, or automated regression checks during a build pipeline. For anything that polls every second, *Get Queue Stats* fills only the queue part of the same struct and skips the walk over every loaded chunk.

## Where to go next

- **Field-by-field stats reference**: [Debug Stats](Debug-Stats).
- **The toggles on the actor that turn each visualization on**: [World Generator, Chunk World Features](World-Generator#chunk-world-features).
- **Use stats to drive performance tuning**: [Performance Tuning](Performance-Tuning).
- **The tool itself**: [Editor Modes, Debug Stats](Editor-Modes#debug-stats).
- **Per-LOD Debug Material in context**: [LOD and View Range, Debug Material](LOD-and-View-Range#debug-material).
- **Gen Only Test as a noise authoring aid**: [WorldGen Config Window, Shaping group](WorldGen-Config-Window#shaping) and [Blueprint Noise Editor](Blueprint-Noise-Editor).
