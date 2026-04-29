# Debug Tools

The generator carries a set of debug visualisations and live-stat readouts you toggle on the actor when you need them. They are switches, so they cost nothing in shipping builds, and they cover both quick "is the generator working?" checks and deeper "where is the time going?" tuning sessions.

## On-screen HUD

Turn on **Show Debug Data** on the ChunkWorld actor and the generator draws a compact HUD overlay at the top of the viewport: frame time, current view range, pending tasks, memory stats, chunk counts per LOD, and ray-tracing segment count. Useful as a constant readout during development. Off by default in shipping builds.

The full per-field breakdown of what every number on the HUD means lives on [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).

## Debug colours

**Debug Colors** replaces normal material rendering with a solid colour per LOD. Useful for visualising which LOD each chunk currently runs at, catching LOD bleed-through, or debugging meshing artefacts without the distraction of textures. Toggle it back off and the world renders normally again.

## Wireframe outlines

**Show Debug Chunk Lines** draws coloured outlines around chunk-related boundaries. Each colour means a different boundary type:

- The chunk outline uses the LOD colour, matching what Debug Colors shows, so you can correlate visualisations.
- Batch outlines are cyan: groups of chunks scheduled together by the planner.
- File outlines are yellow: the cache and save file boundaries, important when you tune cache sizes or investigate terraforming that crosses file edges.

Useful for understanding where the work units actually sit in space.

## Collision overlay

**Show Debug Chunk Collision** renders the generated collision shapes on top of the visible mesh. Green is a simple box body (cheap), magenta is a triangle-mesh body (expensive). If you see magenta where you expected green, you are generating heavier collision than necessary, if you see nothing, you have a collision gap.

## Template debug

**Show Debug Template Center Blocks** draws lines wherever a template was placed during generation. Critical when you author template placement noise and need to confirm where the generator decided to spawn your templates before they actually finish spawning.

**Debug Template Center Lifetime** (default 300 seconds) controls how long each line persists. Lower it if you are traversing the world quickly and do not want stale lines cluttering the view, raise it during static authoring work where you want the lines to stay visible while you inspect.

## Per-LOD Debug Material

Each LOD layer has a [Debug Material](LOD-and-View-Range#debug-material) field that overrides every block material on that layer when debug rendering is active. Useful for visualising which layer a piece of terrain is coming from during development: pick a bright magenta on the near layer, lime green on the mid layer, blue on the distant one, and the silhouette of where each LOD lives jumps out at a glance. Toggle the layer field off to return to normal materials.

## Gen Only Test

A debug field on the [World Section, Shaping group](WorldGen-Config-Window#shaping) that replaces all biome noise with a single noise graph. When set, the generator produces only that pattern, ignoring every biome's domain and instructions, useful for dialling in one piece of noise before wiring it into a biome. Pair it with the [Blueprint Noise Editor](Blueprint-Noise-Editor) to iterate on a graph quickly: edit the graph, regenerate, see the result without the biome system in the way.

Clear the field once the noise looks right and the regular biome pipeline runs again.

## The Debug Stats editor mode

For deeper analysis, the **ChunkWorld Debug Stats** editor mode (selected from Unreal's Mode dropdown) auto-targets whichever ChunkWorld your cursor hovers over and shows the full stats struct in a dedicated panel: per-LOD chunk and polygon counts, per-cache memory footprints, thread-pool fill levels, the live adaptive view-range factor. Sweeping the mouse between two ChunkWorlds in the same scene lets you compare them side by side without selecting either.

The full stats reference is on [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).

## Reading stats from Blueprint

The same stats that drive the HUD and the editor mode are reachable from Blueprint via the *Get Debug Stats* function on the actor. Use this for in-game telemetry, custom dashboards, or automated regression checks during a build pipeline.

## Where to go next

- **Field-by-field stats reference**: [Debug Stats](Debug-Stats).
- **The toggles on the actor that turn each visualisation on**: [World Generator, Chunk World Features](World-Generator#chunk-world-features).
- **Use stats to drive performance tuning**: [Performance Tuning](Performance-Tuning).
- **The editor mode itself**: [Editor Modes, ChunkWorld Debug Stats](Editor-Modes#chunkworld-debug-stats).
- **Per-LOD Debug Material in context**: [LOD and View Range, Debug Material](LOD-and-View-Range#debug-material).
- **Gen Only Test as a noise authoring aid**: [WorldGen Config Window, Shaping group](WorldGen-Config-Window#shaping) and [Blueprint Noise Editor](Blueprint-Noise-Editor).
