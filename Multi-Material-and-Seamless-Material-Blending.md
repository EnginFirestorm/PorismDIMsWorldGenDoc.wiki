# Multi-Material and Seamless Material Blending

The Multi-Material system lets you blend between up to 256 materials per group on individual triangles, creating seamless transitions instead of hard voxel blocks. Each triangle can smoothly blend between multiple materials across its surface, with per-vertex blend weights that interpolate smoothly across pixel space.

## How the blending works

Each vertex in a chunk stores 4 material IDs and 4 blend weights. During rendering, the shader looks up these IDs and weights, then evaluates each material function in parallel and blends the results based on the weights. The blend happens per-pixel across the triangle surface, so transitions are smooth and continuous rather than stepping between hard material boundaries.

A single triangle can use up to 12 different material slots (3 vertices × 4 IDs per vertex), but only the weights determine the final contribution. Empty slots or zero weights are simply ignored during blending.

## Material groups

A group is a collection of up to 256 material slots that share a single generated master material. If your world needs more materials, you can define multiple groups: Group 0 owns slots 0-255, Group 1 owns 256-511, and so on.

Material groups are defined in your World Generator Definition. For each group, the system generates its own master material with all 256 slots ready to be filled. Most projects start with a single group unless you have specific performance or organizational reasons to split materials.

See [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) for how to define Multi-Material groups.

## Building the master material

Once a group has its materials assigned, the **Build Multi-Material** button in the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window) takes care of the master material. Find the group header in the Resources tree, press the button, pick an output folder, and the system:

1. Scans the materials assigned to that group's slots
2. Converts each one to a Material Function
3. Generates a master material with the **Chunk Material Blend** expression already wired in
4. Binds the new Material Function instances back into the master's slots

The result is a ready-to-use master material plus the function assets it depends on.

If you want finer control over which expression nodes appear in the master, or you want to understand the building blocks behind the automatic build, see [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).

## Per-LOD activation

Multi-Material is a per-LOD switch. Each LOD row in the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) has a *Use Multi Material* checkbox: turn it on for the layers where you want the seamless blending, leave it off on the layers where you want a simpler shader. A common setup keeps the seamless look on the close layers where the player notices it and falls back to single-material rendering on distant layers to save shader cost.

## Performance considerations

Every slot connected to the master material is evaluated per pixel that the shader touches, even when its blend weight is zero on that pixel. The cost scales with the slot count and with how expensive each individual slot is, not with how many materials a particular triangle actually uses.

Start small (8 to 16 slots) with simple materials that share textures where they can. Profile with [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) and the recipes on [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning), and grow the slot count once you have a feel for the cost on your target hardware.

## Where to go next

- **Define material groups and assign materials by index**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).
- **Enable Use Multi Material per LOD**: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).
- **The Build Multi-Material button and the visual editor that hosts it**: [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window).
- **The expression nodes that make blending possible**: [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools).
- **Measure and tune the blending cost**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).

