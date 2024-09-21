This segment of the wiki focuses on the World Biomes DataTable (BiomeDualData), which serves as the primary component of our noise instruction data. It's utilized to determine the placement of biome-based surfaces and materials.

The cardinal rule for entries in this table: Less is more. It's crucial to note that additional inputs will adversely affect your generation performance. Hence, when devising instructions, always consider the necessity of each command. Can multiple commands be consolidated? Should these areas overlap?

In essence, you can gauge complexity quite effectively by inspecting the array entries and string lengths. So, if optimization becomes necessary, it's advisable to first examine any unusually large entries in the biomes.

Regarding noise instructions, they're stored as Base64 strings, similar to the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)". These can be crafted and modified using the "[FastNoise2-NoiseTool](https://github.com/Auburn/FastNoise2/releases/tag/v0.10.0-alpha)".

A alternative would be also now to use the [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) from the Plugin

We're also contemplating developing our version of the tool for C# and UE Blueprints towards the end of development. However, this step will have a low priority, as the current tool functions adequately.

To access the variables, you create entries for each biome and then assign domain definitions to them to specify where the biome can manifest in your world. Since this involves noise, you have ample flexibility in positioning.

The rules are straightforward: If multiple domains overlap, they merge in the surface based on their strength. The biome with the highest domain strength dictates the material used for the block.

![Biome](https://github.com/user-attachments/assets/9e84ce7e-d86d-4232-b6d6-c0aade57b3ea)

# Biome Checks

## Biome Hidden
Gives the possibility to temporarily hide biomes to get a better filtered view. You may not believe it at first, but when 3 biomes overlap it can be difficult to determine which biome is responsible for which effect.

## Domain
As previously mentioned, this is noise used to determine the presence of your biome for the current block in the world. The higher this value, the more pronounced your biome values, as the noise number serves as a factor for all other numbers if positive.

## Domain Over
As detailed in the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)", these are the "[World Biome Offset X Y Z](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-biome-offset-x-y-z)" variables, which allow you to shift the axis for this domain value. This feature enables you to create smoother transitions between biomes without significant performance loss. Importantly, evenly overlapping biomes make transitions more forgiving and reduce duplicate work.

### Performance
Strive to avoid excessive biome overlap, as it requires calculating multiple biomes.

Additionally, consider the number of biomes and the noise used for the domain, as this is executed for each biome, increasing the base load with each addition. If this becomes problematic in your project, various countermeasures are available, albeit with corresponding drawbacks. Please reach out if you encounter such a situation.

### External influences
Weaker biome domains result in stronger overlapping neighboring biomes. If there's no domain at a position, the generator will automatically select one based on the pure order.

In such cases, adjusting or expanding the domain is recommended.

### How to use
It's relatively straightforward: To define a specific zone, create something like the example below:

![DomainNoise](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/334edbe3-bde4-4044-bf76-2140bbe19226)

Typically, single-digit numbers in the coordinate system above, represent 10,000 UE units, or mostly 100 blocks. In this example, we've set a total width of 2,200 blocks on the Y-axis (The difference of -31 and -9), with 100 blocks per side as an overhang to create a smooth transition between biomes and cover the "[World Gen](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-gen)". The start and end points are at -900 and -3100 blocks, respectively. X and Z are set to 0, indicating infinity.

If you examine the multiplier, you'll see it's set to 1 and -1, influencing the biome's strength. Note that any changes here usually impact the required overlap.

Here's an example of a domain boundary with minimal overlap that has led to this overlap:

![Domain Over](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/26f17506-2f1c-48eb-99c3-6ac7c1c3d7bb)

To address both variants, here's an example with a bit more:

![StrongDomainOver](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/462e3ddd-2f40-4530-94d0-df851d09b509)

# Shaping

## Dual Switch
This is the counterpart to the domain. With this noise, you can determine the inner structure of the biome, introducing variation between the "[Gen A](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#gen-a--b)" and "[Gen B](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#gen-a--b)" forcing variables.

This enables you to efficiently introduce more diversity into the biome, such as flat land versus hills, or marsh grass versus meadow grass.

![Dual Switch](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/be90fb5a-010b-40d7-b49b-6f22055af0f5)

If you don't need a second generator for the biome, you can set the switch to a constant value of 1 with "AAAAAIA/". This indicates that "[Gen B](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#gen-a--b)" is no longer considered.

![Dual Switch NoB](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4c2507c0-233b-4a58-978d-23b675aab19f)

## Gen A / B
These are the surface generators, determining the biome's shape.

## Overlap
Use this variable to determine how much the two surface generators may blend at the boundaries. Larger values create smoother transitions. Note that numbers smaller than 0.1 can lead to weak points, and the "[World Gen](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-gen)" may become overly dominant.

![Dual Switch](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0a2a8ab2-ad65-45ad-8d1b-dcfd663817f5)
![Dual Switch SoftOverlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5b1176c2-667f-4064-bb97-6d4e17aa3a3b)

# Shape Painting

## Overwrite World Ocean
If enabled, the biome will overwrite the ocean created within the "[Shape Painting](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#shape-painting)" with the adjusted stats. Meaning every following field should be filled in.

## Generate Ocean Flat, Generate OceanAround Center, Starting Ocean Height, Ocean Material, Ocean Material Index
These use the same functionalities as the following in "[Shape Painting](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#shape-painting)".

## Ocean Center
With this you are able to move around the center of the overwritten ocean.

# Painting

## Gen UMaterials
This table determines which material is applied to the block under specific circumstances. The application order is crucial. Functions exist where the previous material is checked before deciding on the desired material, more on this shortly.

Note that this variable disregards the "[Dual Switch](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#dual-switch)" and serves as the basis for biome materials.

For variation between "[Gen A](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#gen-a--b)" and "[Gen B](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#gen-a--b)", use the respective material tables.

![UMaterials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/cfd056d1-4bf1-4397-82c0-01d7d1ce7ad7)

### Material
Self-explanatory: The material you wish to assign to the block. If you want to work with a "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)" and indexes, you should definitely leave this variable empty, as it will otherwise overwrite the "[Material Index](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#material-index)".

### Mesh Id
Meshes can be embedded in the surface in the same way as materials and are spawned in the appropriate place instead of a block and managed by the generator.
You can simply store the [Mesh Id](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#mesh-id) you have defined in the [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition) in this field as an alternative to the material.
Please note, material must remain empty in this case.

### Material Index
It is only relevant if you are using a "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)". In this case, it directly represents the type of block you expect and will be passed to the "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)" and the "Cache" with the same number.
(This is the only way to create a smooth transition of colors and effects between blocks)

### Gen Type
An enum allowing the use of additional functions. These enable somewhat more complex procedures for environment checking to determine your material. If a specific case requires a procedure, please contact us, and we'll implement it if feasible.

The game rules for these functions are only:
- Only the target block may be edited
- No postbar materials can be read out, only empty or mass (cross-chunk recursive accesses (function tries to get material from function tries to get material from function...)

Functions here may use variables like "Offset", "Test Range", "Level" and "Point" depending on the function.

Currently, implemented functions:

#### Normal
Simply a placeholder with no function, minimally impacting performance. It would apply the material everywhere unless "[Bubble Gen](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#bubble-gen)" and "[Only On This](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#only-on-this)" are configured.

#### CheckTopLayer Z-P
Useful for placing soil or grass, for instance: 
"[Offsets](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#offsets)" serves as the maximum intervention depth (e.g., 3 blocks deep for soil), while "Test Range" determines the required air line to Z-positive (e.g., 40 blocks of air upwards for grass). "Level" is irrelevant here.

#### CheckTopLayerAround Point
Works like "CheckTopLayer Z-P", with the difference that it is oriented to the variable "Point". Can be used to generate the surface of a single planet.

#### CheckOnTopOf Z-PN
Places the selected material on a block filtered by "Bubble Gen" and "Only On This" if it previously had an index less than 0 (e.g. air)
This is a practical function for setting spawnpoints for meshes or placing block blueprints in future versions.

#### CheckOnTopOfAround Point
Places the selected material on a block filtered by "Bubble Gen" and "Only On This" if it previously had an index less than 0 (e.g. air)
This version is not oriented to the Z axis but to a specific point in space, which is orbited by the function, is a practical function for setting spawnpoints for meshes or placing block blueprints in future versions.

Without:

![Normal](https://github.com/user-attachments/assets/1dfcc6b1-bf8a-490d-858f-0113e5afa19b)

With "[Rotate to Point, Point](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#rotate-to-point-point)" and Check:

![All](https://github.com/user-attachments/assets/c737346f-e243-4fe5-9202-97b7bf3f410c)

### Bubble Gen
Adds a simple noise, determining whether your material can be set. Useful for creating more variation and introducing alternative materials.

### Only On This
Lists materials that may be replaced by your current one. An empty array indicates no restriction.

A tip: Whenever possible, store target materials, especially if adding grass (which can only be placed on soil). This improves performance, as no further checks are needed if the last material didn't fit.

### Flip One This Arr
Changes the meaning of "[Only On This](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#only-on-this)" to ensure the block's material isn't overwritten if it's in the array.

![Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d5bdf43-3499-40e6-a2cf-7b8c1a667f6b)

## Gen A / BMaterials
Similar to "[Gen UMaterials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#gen-umaterials)", but specific to each side of the "[Dual Switch](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#dual-switch)".

![ABMaterials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/134731934/b1e245f2-59a9-4dd7-9787-88e0ba1bfabf)

# Surface only Changes
A function unrelated to variables but worth mentioning. You can use the biome list to give the generator additional commands for post-processing the surface.

This mode activates automatically if the biome contains no material. It offers the advantage of executing only additions. Thus, you can introduce features like cliffs into the map.

Key points to note:

- Overlapping two biomes of this type results in a double addition.
- Areas not to be processed should be described in the noise with 0.
- Positive values indicate more dominance by air.
- Biomes of this type must always be at the list's end to prevent confusion for the generator.

![SurfaceChange](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c559f936-fce5-4293-a9c1-25abf2484178)