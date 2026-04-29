# FastNoise2

The world generator gets its noise from [FastNoise2](https://github.com/Auburn/FastNoise2), one of the fastest noise frameworks built for CPUs. FastNoise2 takes advantage of the SIMD instruction set on modern processors, which makes it efficient enough to run inside a real-time chunk generator without dominating frame time. We use a [lightly modified fork](https://github.com/EnginFirestorm/FastNoise2) so the plugin can integrate it directly with our chunk generation pipeline.

If you find the framework useful, the upstream repository is worth a star.

## How the plugin uses FastNoise2

You author a noise graph either as a FastNoise2 Base64 string (using the external [FastNoise2 NoiseTool](https://github.com/Auburn/FastNoise2/releases)) or visually inside Unreal with the [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor). Whichever path you pick, the result feeds the same evaluator at generation time.

Most slots that accept noise in the plugin (biome domain, biome generators, world-level shaping noise, ocean offsets, biome instruction overrides, template spawn fields) take either form, so you mix and match: pasted Base64 strings for quick experiments, Blueprint graphs for anything you want to iterate on visually.

## Where to go next

- **Hands-on noise authoring inside Unreal**: [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor).
- **Concrete noise recipes for terrain**: [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification).
- **Building biomes on top of noise**: [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation).
- **Where noise plugs into the generator**: [Biome Configurations, Domain noise](Biome-Configurations#where-the-biome-lives-domain-noise) and [WorldGen Config Window, Shaping group](WorldGen-Config-Window#shaping) for global noise.
