# Instanced Static Mesh Support

The plugin places static meshes onto blocks: trees on grass, rocks on dirt, doors in stone walls, props on the floor of a built room. They are rendered through Unreal's Instanced Static Mesh system so a forest of a thousand trees costs the GPU about as much as a handful, with per-instance rotation, scale, and position offsets to break up the grid.

Mesh entries cover both ends of the spectrum: a tuft of grass that exists only for visual variety and a load-bearing wall block with its own collision and material profile use the same machinery. The settings on each entry decide where it lands on that spectrum.

## Decoration and structural use

Mesh entries are useful as cosmetic decoration: trees, grass, flowers, props, anything that needs to add visual variety to a biome. The randomization knobs (Random Position Offset, Random Rotation Step Size, Random Max Rotation Steps, Random Scale Offset) keep instances from looking like they sit on a grid even when they technically do.

The same entries are also useful as structural blocks. A mesh carries its own background material, and that material drives the block's collision through the per-material profile. *Fragment Stability* on the entry decides whether the mesh is load-bearing during world fragmentation: a wooden beam can be configured Stable so it anchors structures around it, while a mossy log placed on top is Passive and rides along with whatever it sits on. The four stability classes (Stable, Passive, Chain Same Type, Chain Any) are the same set used on materials.

Meshes are not limited to sitting on top of a block. The transform offset on each entry can place the mesh centered, raised above the surface, or sunk halfway into the ground for half-buried rubble, partially-revealed treasures, or props that should look embedded in their surroundings. Combined with the random position offset, you can scatter meshes at varying depths without authoring per-instance variants.

## Rotate to point

For round worlds, *Rotate To Point* makes instances rotate to face a world-space anchor point (typically the planet origin). That keeps trees standing perpendicular to the planet surface instead of pointing in world Z. The behaviour pairs with [Flat Worlds and Planets](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Flat-Worlds-and-Planets), where Planet Mode aligns the rest of the generator's notion of "up" the same way.

## Direct instancing

The default ISM component path is suitable for most meshes and includes the full set of engine features (per-instance custom data, Nanite, hierarchical LOD where the engine supports it). For dense, low-poly content where the per-component overhead is the main cost, *Use Direct Instancing* takes a lower-level path that renders instances without an ISM wrapper. It is cheaper for grass tufts and similar but does not participate in some engine rendering features. Toggle it on when profiling shows ISM overhead is the bottleneck, leave it off otherwise.

## Where decoration belongs instead

For purely surface-bound decoration that does not need collision and does not need to persist in the cache (grass blades, flowers, pebbles that regenerate every chunk refresh), the plugin has a separate Deco Meshes list. Those entries are placed directly on polygon surfaces, do not have collision bodies, and do not consume cache space. Use the World Meshes list described here for anything that should persist or interact, and the Deco Meshes list for purely cosmetic surface clutter. The detail page for both lives on [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).

![TODO: A side-by-side example showing a half-buried structural mesh (a partially exposed treasure chest) and a decorative mesh (a tuft of grass).]()

## Where to go next

- **The full property reference for World Mesh entries**: [World Generator Definition, World Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-meshes).
- **Place meshes through biome rules at generation time**: [Biome Configurations](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Biome-Configurations).
- **Place or remove meshes at runtime**: [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming).
- **How structural meshes participate in fragmenting the world**: [Fragmentation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Fragmentation).
- **Cosmetic-only surface decoration**: [World Generator Definition, Deco Meshes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#deco-meshes-and-bindings).
