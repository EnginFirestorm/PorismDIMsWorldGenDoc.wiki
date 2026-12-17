# Raytracing

Ray tracing is supported and integrates with the chunk geometry without extra setup. Once you enable ray tracing in the project's render settings, the chunks participate in reflections, ray-traced shadows, and other ray-traced effects the same way any other static geometry does.

## Segment budget

Large worlds can produce a lot of ray-traced geometry, and the engine's Shader Binding Table (SBT) has a finite capacity. To keep things from crashing when the table fills up, the generator tracks how many ray-tracing segments are active across the loaded chunks and applies a configurable cap. Once the limit is reached, new chunks ship without ray-traced geometry instead of pushing the SBT past the safe size.

The cap is [Max Ray Tracing Segments](World-Generator#max-ray-tracing-segments) on the ChunkWorld actor, with tuning guidance under [Performance Tuning](Performance-Tuning). The default works for most projects, raise it on high-VRAM platforms with very wide view ranges, lower it on memory-tight targets.

## Monitoring

If you suspect the cap is being hit, the segment count shows up in the on-screen debug HUD and in the [Debug Stats tool](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes#debug-stats). Hitting the cap is also logged: a warning tagged `RT-CAP` appears in the Output Log naming the chunk that was denied. Watch the value during normal play, if it sits steadily near the cap, either raise the limit, reduce LOD count on the ray-traced layers, or shrink the view range.

On UE 5.8, the plugin additionally keeps its chunk ray-tracing geometry resident when the engine's ray-tracing memory pool comes under pressure, so terrain keeps its ray-traced shadows in large scenes.

## Where to go next

- **The cap setting and other ray-tracing tuning knobs**: [Performance Tuning](Performance-Tuning).
- **Live segment count display**: [Debug Stats](Debug-Stats).
- **Per-LOD shadow and Lumen toggles**: [LOD and View Range, Shadows](LOD-and-View-Range#shadows).
