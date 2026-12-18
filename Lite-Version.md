# Lite Version

Welcome, and thank you for picking up the Lite version of the World Generator!

Lite is the same generator as the full product, cut down to what a single-player game actually needs. Same noise pipeline, same chunk streaming, same LOD system, same caching and saving, same editor tools for sculpting and for building worlds. What it leaves out is the machinery around multiplayer, physically simulated worlds, and the export paths that carry your terrain out of the plugin into other tools.

**This wiki documents the full product.** Everything on it applies to Lite as well, except the features listed below. If you are reading a page and wondering whether it applies to you, this is the page that answers it.

If you have any problems or questions, come find us on our Discord! We are happy to help, and we gladly pick up feature requests: https://discord.gg/GfNJUjvGM9

---

## Which version number is this?

A Lite build is cut from a Full release and **carries that release's version number**, so Lite 1.1.0 and Full 1.1.0 are the same source tree with the features below removed. That is what makes a support question answerable: one number identifies one build.

If you used the older hand-made Lite, note that it does not continue its numbering. It is not a continuation of that build, it is this release, cut.

---

## What Lite does not carry

| Not in Lite | Where the wiki describes it | What that means for you |
|---|---|---|
| **Multiplayer and networking** | [Networking and Multiplayer](Networking-and-Multiplayer) | The generator always runs standalone. No world is ever a client or a server, no client can be bound, and no chunk data is ever shared between machines. |
| **Fragmentation** | [Fragmentation](Fragmentation) | Terrain that breaks off when you mine out what held it up. Floating islands, falling rocks, and breakable structures all use this. |
| **Physically simulated worlds** | [Fragmentation, how the check works](Fragmentation#how-the-check-works) | A ChunkWorld that is itself a simulated body, with every chunk body and every instance body welded to one simulating root. This is what fragmentation feeds, so the two go together. |
| **Large (multi-chunk) templates** | [Structure Templates, Large templates](Structure-Templates#large-templates-multi-chunk) | Structures bigger than a single chunk. Ordinary templates, which are the great majority, work exactly as documented. |
| **Custom Block Values** | [Custom Block Values](Custom-Block-Values) | Writing per-block gameplay integers (HP, ownership, faction, age). The storage format is untouched, so a Lite build can still open and read a world a Full build wrote. |
| **Chunk update events and edit functions** | [World Generator, OnChunk Events](World-Generator#onchunk-events) | The five chunk lifecycle events never fire, and the two toggles that arm them ([Activate Chunk Update Events](World-Generator#activate-chunk-update-events), [Activate Chunk Edit Functions](World-Generator#activate-chunk-edit-functions)) are locked off. |
| **Deco meshes and bindings** | [Instanced Static Mesh Support, Deco Meshes](Instanced-Static-Mesh-Support#deco-meshes-decoration-bound-to-surfaces) | The dense per-surface scatter (grass blades, wildflowers, pebbles). The ordinary [World Meshes list](Instanced-Static-Mesh-Support#world-mesh-entry-properties) is fully available, so trees, props, and mesh building blocks all still work. |
| **Transfer between worlds** | [Terraforming, Transfer](Terraforming#transfer) | The Blueprint route for merging one generator's chunks into another. The [Templates tool](Editor-Modes#templates) still places templates, because it uses the same machinery from C++. |
| **Using Core / Base / Shell directly** | [Generator Variants](Generator-Variants) | The three smaller variants cannot be placed in a level and cannot be picked as a Blueprint parent class. Lite ships one generator, the full **ChunkWorld**, which is the one you would use in a single-player game anyway. |
| **Static Mesh Export** | [Editor Modes, Static Mesh Export](Editor-Modes#static-mesh-export) | Baking a marked region into `UStaticMesh` assets. The tool is not in the ChunkWorld Tools tool row. |
| **Height map TEXTURE output** | [Height Maps, The texture's format](Height-Maps#the-textures-format) | A bake writes the [Height Map](Height-Maps) asset alone, with byte-for-byte the same cells, instead of the map plus a `_Source` texture. Height maps themselves work in full: baking, reading, tiling, the lane on every noise field, the [Height Map Bake tool](Editor-Modes#height-map-bake), and [Recook From Noise](Height-Maps#recooking-without-a-texture), so a map's *Storage* type and value range stay changeable long after the bake. What is missing is the texture file, the half an external tool such as UE's Landscape would read, and with it **Regenerate Texture**, the button that builds that file back. |

---

## How a missing feature looks in the editor

**Settings are shown, not hidden.** A row that belongs to a feature Lite does not carry stays in the [WorldGen Config Window](WorldGen-Config-Window) with **(Needs Full Version)** appended to its label, and a tooltip that says the same thing in a sentence. The build reads its own built-in value and ignores anything typed over it.

That is deliberate. A setting you cannot see is a setting you cannot know exists, and the point of showing it is that you can tell at a glance what the version above offers.

Blueprint nodes belonging to a removed feature either disappear from the palette or stay and do nothing, depending on the feature. Where a node stays, it is because removing it would have broken something Lite does carry.

---

## What is exactly the same

Worth saying explicitly, because the list above is longer than the difference feels in practice:

- The complete [noise pipeline](FastNoise2): every node, every fractal, [Blueprint noise graphs](Blueprint-Noise-Editor), [`.fnoise` text](Noise-Text-Format), the [Noise Preview](Noise-Preview) window.
- [Biomes](Biome-Configurations), [LOD layers and view range](LOD-and-View-Range), [shape generation](Shape-Generation), [flat worlds and planets](Flat-Worlds-and-Planets).
- [Style Packs](WorldGen-Config-Window#style-section), [Chunk Volumes](Biome-Configurations#chunk-volumes) and the [WorldGen Render Settings](Performance-Tuning#worldgen-render-settings) window.
- [Terraforming](Terraforming) at runtime, single-block and batch.
- The [save and cache system](Save-and-Cache-System) in full, including the Poly Cache.
- [Multi-material blending](Multi-Material-and-Seamless-Material-Blending) and the [Material Tools](Material-Tools).
- [Structure templates](Structure-Templates) at the ordinary, single-chunk size, including procedural placement.
- [Height maps](Height-Maps), minus the texture half described above, including [recooking a map](Height-Maps#recooking-without-a-texture) into a different storage type or value range.
- The [ChunkWorld Tools editor mode](Editor-Modes): Brush, Templates, Height Map Bake, Debug Stats.
- [Instanced static meshes](Instanced-Static-Mesh-Support), [collisions](Collisions), [transparency](Multi-Material-and-Seamless-Material-Blending#transparency-polygons), [raytracing](Multi-Material-and-Seamless-Material-Blending#raytracing).
- [Multi-actor streaming](Multi-Actor-Streaming), [multithreading](Performance-Tuning#fully-multithreaded), [performance tuning](Performance-Tuning), [debug tools](Debug-Tools).
- The full C++ source, same as the Full version's, minus the removed features.

---

## If you buy the full version later

Install it and you are done. Nothing to uninstall first, no project to convert, nothing to re-link.

Both products are the same plugin under the same name, so every asset path, every Blueprint reference and every C++ include is identical between them. Unreal keeps the one of two installed versions with the higher internal version number and quietly ignores the other. The full version carries the higher one, even though both show the same version name, so it simply takes over the next time the editor starts. Your worlds, your WorldGenDefs, your baked height maps and your templates open exactly as they did, with the rows from the table above working instead of locked.

---

## Where to go next

- **Getting started**: [How to Use](How-to-Use), which applies to Lite unchanged.
- **Everything the window can configure**: [WorldGen Config Window](WorldGen-Config-Window).
- **What the full version adds**: the table above is the complete list, every row links to the page that describes the feature.
- **If something on this page does not match what you see**, Discord is fastest: https://discord.gg/GfNJUjvGM9
