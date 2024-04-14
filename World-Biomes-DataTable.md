This part of the wiki is about the World Biomes DataTable (BiomeDualData) which is the main component of our noise instruction data and is used to place the biome-based surfaces and materials.

The most important rule for the entries in this table: the fewer the better. Please note that any extra input will have a negative impact on your generation performance. So when planning the instructions, you should always think about whether the command is necessary. Can several commands be combined? Do these areas have to overlap?

In general, you can actually guess the complexity quite well by checking the array entries and the length of the strings. So if you ever need to optimize, it's best to first look at any unusually large entries in the bioms.

Regarding the noise instructions, here as well as in the "World Generator Definition" these are stored as Base64 strings and can be created and edited with the "FastNoise2-NoiseTool".

We are also thinking about creating our own version of the tool for C# and the UE Blueprints at the end of the development, but this step will only have a very low priority, as the current tool actually works quite well.

To get to the variables, you always create entries for each biome and then assign a domain definition to them to define where the biom can come from in your world. Since this is also a noise, you have all options when it comes to positioning.

The rules are also very simple: If several domains overlap, they are combined in the surface depending on their strength. The biome with the highest domain strength then has the privilege of determining which material is used for the block.
![Bioms](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/a0eda162-0ccb-4f7f-a315-408bbb959b55)

# Domain
As already mentioned, a noise. This is specifically used to determine the presence of your biome for the current block in the world. 
The stronger this value, the stronger your biome values, as the noise number is used as a factor for all other numbers if it is positive.

## Offsets
As you may have already read in "World Generator Definition", there are the "World Biome Offset X Y Z" variables with which you can shift the axes for this domain value. This is very handy because you can create more natural transitions between the biomes without much loss of performance and the most important thing is that the biomes overlap evenly, which makes the transitions a bit more forgiving and reduces the amount of duplicate work.

## Performance
As already mentioned, you should try not to overlap biomes too much, as this means that several biomes have to be calculated.
However, you must not forget that too little overlap will cause problems with the "DomainOver".

What is also very important, however, is the number of biomes and the noise you use for the domain, as this is also executed each time for each biome. This means that the passive base load increases with each additional biome. (Should this lead to a major problem in your project, there are various ways to counteract this with corresponding disadvantages, please write to us if you start to find yourself in this situation).

## External influences
The weaker the domain of the biome, the stronger the overlapping neighboring biomes. If there is no domain at a position, the generator will automatically pick one depending on the pure order.

Should this happen, it would be best to move or enlarge the domain.

## How to use
Actually quite simple, if you want to define a certain zone, do something like in the picture below for example:
![DomainNoise](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/334edbe3-bde4-4044-bf76-2140bbe19226)
Usually, single-digit numbers in the coordinate system stand for 10000 UE units, i.e. 100 blocks. This means that in this case we have set a total width of 2200 blocks on the Y axis, using 100 blocks per side as overhang to create a smooth transition between the biomes and to cover the "World Gen".
The start and end points are at -900 and -3100 blocks.
X and Z are set to 0, which in this context means infinity.
If you check the multiplier you can see that it is set to 1 and -1, this is relevant for the strength of your biome. And has a direct influence on the effect of "DomainOver". Please note that a change here usually also affects the amount of overlap you need.

Here, for example, a domain boundary with very little overlap and "Domain Over", which has led to this overlap:
![Domain Over](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/26f17506-2f1c-48eb-99c3-6ac7c1c3d7bb)
To address both variants, here is an example with a little more "Domain Over":
![StrongDomainOver](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/462e3ddd-2f40-4530-94d0-df851d09b509)

# Dual Swich
The little brother of the domain. With this noise you can determine the inner structure of the biome. It is used to create variation between the forcing variables "Gen A" and "Gen B".

In this way, you can efficiently introduce more variation into the biome. e.g. sometimes flat land and sometimes hills,
sometimes marsh grass and sometimes meadow grass.
![Dual Swich](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/be90fb5a-010b-40d7-b49b-6f22055af0f5)

If you do not need a second generator for the biome, it is also possible to set the swich with "AAAAAIA/" to the constant 1, which means that "gene B" is no longer taken into consideration.
![Dual Swich NoB](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/4c2507c0-233b-4a58-978d-23b675aab19f)

# Gen UMaterials
This is a definition table in which you can determine in which situations which material is to be applied to the block. It is important to note that the order of application is crucial. The reason for this is that there are functions with which you first check the previous material before deciding whether the desired material is to be applied, but more on this in a moment.

It should be noted that this variable ignores the "Dual Swich" and should serve as the basis for the biomaterials.

For a variation between "Gen A" and "Gen B", the respective material tables should be used.
![UMaterials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/21b0329c-e5fa-4341-b979-962d968e2650)

## Material
Selfexplaning that you want to assign material to the block.

## Gen Type
An enume that allows you to use additional functions. With these you can then also use somewhat more complicated procedures to check the environment to determine your material.
Please note, if you are missing a procedure for a special case, please contact us and we will implement it if possible.
The game rules for these functions are only:
- Only the target block may be edited
- No postbar materials can be read out, only empty or mass (cross-chunk recusive accesses (function trys to get material from function trys to get material from function...))

Functions from here could use the following variables:
"Offset", "Test Range", "Level" but whether these are really used depends on the function.
To the currently implemented functions:

### Normal
Simply the placeholder for no function, has the least impact on performance and would place the material everywhere if you don't configure "Bubble Gen" and "Only One This".

### CheckToplayer Z-P
You can use this for placing soil or grass, for example.
When using this function, "Offset" serves as your maximum depth of intervention, e.g. 3 blocks deep soil and
"Test Range" as the required air line to Z positive to convert the block e.g. 40 blocks of air upwards for grass.
"Level" is not revant here.

## Bubble Gen
You can use this to add a simple noise that determines whether your material can be set. This is very practical for creating a little more variation and introducing alternative materials.

## Only One This
In this array you can note all materials that may be replaced by your current one, if you leave the array empty there is no restriction here.

A little tip, if possible always try to store target materials, especially if you add grass (can only be placed on soil), this saves performance, because then no further checks are made if the last material did not fit.

## Flip One This Arr
Changes the meaning of "Only One This" to the material of the block must not be overwritten if it is in the array.
![Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/1d5bdf43-3499-40e6-a2cf-7b8c1a667f6b)

# Gen A / B
The actual surface generators, with these you can determine the shape of the biome.

# Gen A / BMaterials
The function is the same as "Gen UMaterials", except that these only refer to their own side of the "Dual Swich".
![ABMaterials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/8fa6cbae-f2d5-4b1e-ba2f-b6b6d1bd3778)

# Overlap
You can use this variable to determine how much the two surface generators may blur together at the boundaries. The larger the number, the smoother the transition. Please note that numbers smaller than 0.1 lead to weak points and the "World Gen" could become too strong.
![Dual Swich](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/0a2a8ab2-ad65-45ad-8d1b-dcfd663817f5)
![Dual Swich SoftOverlap](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5b1176c2-667f-4064-bb97-6d4e17aa3a3b)



# Surface only Changes
A non-variable-related but very interesting function. You can also use the biom list to give the generator additional commands for post-processing the surface. 
This mode can be activated automatically if the biom does not contain a single material.
The advantages are that in this mode only additions are executed without taking the "Domain Over" into account, so you can generate a cliff into the map, as in the example below.
The only important things to note are the following:
- An overlap of 2 bioms of this type leads to a double addition.
- Places that should not be processed are to be described in the noise with 0.
- Positive values mean more air dominats.
- Biomes of this type must always be at the end of the list, otherwise they will confuse the generator.
![SurfaceChange](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c559f936-fce5-4293-a9c1-25abf2484178)

