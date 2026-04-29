# Raytracing

Ray tracing is supported and integrates with the chunk geometry without extra setup. Once you enable ray tracing in the project's render settings, the chunks participate in reflections, ray-traced shadows, and other ray-traced effects the same way any other static geometry does.

## Segment budget

Large worlds can produce a lot of ray-traced geometry, and the engine's Shader Binding Table (SBT) has a finite capacity. To keep things from crashing when the table fills up, the generator tracks how many ray-tracing segments are active across the loaded chunks and applies a configurable cap. Once the limit is reached, new chunks ship without ray-traced geometry instead of pushing the SBT past the safe size.

The cap is exposed as a property on the ChunkWorld actor and is documented in detail under [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning). The default works for most projects; raise it on high-VRAM platforms with very wide view ranges, lower it on memory-tight targets.

## Monitoring

If you suspect the cap is being hit, the segment count shows up in the on-screen debug HUD and in the [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) editor mode. Watch the value during normal play; if it sits steadily near the cap, either raise the limit, reduce LOD count on the ray-traced layers, or shrink the view range.

## Where to go next

- **The cap setting and other ray-tracing tuning knobs**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).
- **Live segment count display**: [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).
- **Per-LOD shadow and Lumen toggles**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
