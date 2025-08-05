# Important to know!

Since the Noise System can be quite overwhelming as it is. It is recommended to use the regarding feature "[Gen Only Test](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#gen-only-test)" in the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)". This will enable only showing the specific Noise, which can be quite helpful.

# Important to Know!
The Noise System can be overwhelming at first. To simplify your workflow, it's recommended to use the "[Gen Only Test](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#gen-only-test)" feature in the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)". This setting allows you to display only the specific Noise being worked on, which is especially useful when testing or debugging.

Most of the examples provided later will focus on specific steps taken to reach an output. If you're looking for a deeper understanding of Noise Modifications, refer to “[A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification)”.

## Reminder
Be cautious when testing certain types of Noise. Some, such as White Noise or highly detailed Noise, can cause Unreal Engine to crash due to excessive RAM usage. These types of Noise should only be used for internal checks or operations that do not require visual representation.

# Difference between Biome and Domain in the Noise System
A Biome represents the visible parts of the generated world—such as cliffs, mountains, or deserts.

A Domain, on the other hand, defines the area where the map is allowed to generate. Think of it like a boundary; it prevents biome generation beyond its range.

The key difference between Biome and Domain lies in their output behavior. As described in the “[Max & Min](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification#max--min)” section:

A low output results in a Block.
A high output results in Air.

A Biome is only visible when the output is low, whereas a Domain requires a high output to generate its Biome within its boundaries.

# How to Tell if You're Inside or Outside a Noise
To determine whether you're inside or outside a Noise, inspect one of its walls. From the outside, it usually appears as a flat wall or terrain, depending on the context. From the inside, there are typically two indicators:

One-sided material (if not changed otherwise), The wall, is invisible from the inside because the material is only applied to one face.
Chunk fragments, These are floating pieces of material that may appear between chunks. Those are normally created by the “[Render Chunk Border](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#render-chunk-border)” feature to ensure a connection between different LOD. They are visible from the inside, but not from the outside.

![HowToKnowIfInside](https://github.com/user-attachments/assets/e369a0ea-cb0a-4552-9812-58584fdfe332)

# Example Domain Shapes
## Infinity Square Prism
Needed: 4x Position output

![InfinitySquarePrism](https://github.com/user-attachments/assets/4ee75e5e-e415-4756-bc08-301c63f4f8be)

To generate a Domain in the form of a Square Prism stretching to infinity, one just needs to use 4 Position Output, and connect them via three Min functions.
Depending on the direction one wants it to stretch, this output will not be filled.
For example, if it should have infinity height, Z will not be used.

As for the other 4 Position Output. Each will be filled with one plane it needs to create.
The Offset resembles where the plane should be and the multiplier, of the same offset, should have the same symbol as the offset.
The values set here will be the new Default of the function. Meaning future scale multiplier will change the offset.

For this example, the size of the multiplier won't change anything,
since the multiplier affects the direction and rotation of the plane.

![InfinitySquarePrismNoise](https://github.com/user-attachments/assets/59e3e627-8454-4241-8a6e-83b2af0a1617)

## Infinity Square Cone
Needed: 4x Position output

![InfinitySquareConePeak](https://github.com/user-attachments/assets/23106d85-f4a8-4b7a-9d40-1473816649f2)
![InfinitySquareConeSide](https://github.com/user-attachments/assets/da160c16-5b36-478d-9535-985ba41d13f7)

The Infinity Square Cone, even though it sounds hard, is mostly the same as the "[Infinity Square Prism](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Creating-Blueprint-Noise#infinity-square-prism)".

The only difference is, that the multiplier in each position output now has a meaning, since each Z multiplier will be filled in the end too. To form the shape of a 45° Square Cone, one needs to apply the same size to Z as well as X and Y. But Z will stay positive in all multiplier.
Now, if one would change the Z Offset, one could directly affect the height of the Square Cone peak.

![InfinitySquareConeNoise](https://github.com/user-attachments/assets/ce4f1212-bfc7-48c1-b627-55d71198c3c3)