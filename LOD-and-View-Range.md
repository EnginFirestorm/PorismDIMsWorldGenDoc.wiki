# LOD and View Range Configuration

The generator stacks the world in multiple LOD layers: the layer the player walks on is the finest, with full detail and all the features (collision, shadows, mesh instances, multi-material). The layers above it get progressively coarser, smaller polygon budgets, fewer features, but a wider footprint, so they fill the horizon without dragging frame time down. You set how many layers exist, what each layer renders, and how far each one streams.

## The layer stack

You define the stack as a list of layers in the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) (or as an inline array in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) under the LOD section). The order matters: the first row is the coarsest layer (farthest from the player), the last row is the finest (the gameplay surface). Layers in between act as intermediate detail, similar to a mip chain.

A typical four-layer stack might look like Smooth chunks on the near layer, Cubic chunks one step out, Basic chunks for the middle layer, and Basic again with bigger blocks at the horizon. Each layer has its own block size, chunk size, geometry template, view-range distance, and feature flags, and you mix them however you need.

## Per-layer view range

Each layer has its own *Sector Count*, which sets how far it streams in chunks. Multiplying that by the layer's block and chunk sizes gives you the view distance in world units. Because each layer can have a different sector count, you can keep the close layer tight (high detail close to the player) and let the distant layer reach far (low detail filling the horizon).

The full math and examples are on the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) page.

## Adaptive view range

On top of the configured per-layer ranges, the generator adapts the actual streamed range based on frame time. Two threshold settings (*Target Frame Time Min* and *Max*) say what frame budget you are aiming for, and two factor settings (*Frame View Range Factor Min* and *Max*) clamp how far the adaptation can shrink or grow the range. When the frame time is below the target, the range expands toward the max factor; when it goes above, the range shrinks toward the min factor. The result is a generator that automatically keeps the view as wide as the hardware can handle without you tweaking numbers.

For tuning these knobs and the related thread-pool sizes, see [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).

## Per-walker overrides

In addition to the per-layer settings, each registered walker can scale the view range up or down through its own multiplier. Useful for graphics settings sliders, vehicle-specific scaling, or per-character overrides. See [Multi-Actor Streaming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Actor-Streaming) for the walker side.

## Where to go next

- **Per-layer settings (sector count, chunk type, features)**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **Adaptive view-range tuning**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).
- **Per-walker overrides**: [Multi-Actor Streaming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Actor-Streaming).
- **Edit the layer stack visually**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).
- **Live view-range factor in the debug HUD**: [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats).
