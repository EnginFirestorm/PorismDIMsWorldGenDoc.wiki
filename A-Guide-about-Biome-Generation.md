# Important to Know!
The Noise System can be overwhelming at first. To simplify your workflow, it's recommended to use the "[Gen Only Test](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#gen-only-test)" feature in the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)". This setting allows you to display only the specific Noise being worked on, which is especially useful when testing or debugging.

Most of the examples provided later will focus on specific steps taken to reach an output. If you're looking for a deeper understanding of Noise Modifications, refer to “[A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification)”.

## Reminder
Be cautious when testing certain types of Noise. Some, such as "[White Noise](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification#white-noise)" or highly detailed Noise, can cause Unreal Engine to crash due to excessive RAM usage. These types of Noise should only be used for internal checks or operations that do not require visual representation.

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
Now that we've covered the difference between a Domain and a Biome, let's explore some common, all-purpose Domain shapes that you can use in your World Generator.

## Square Prism
The first on the list is a prism in the form of a square. It can be created using four different Position Outputs to form the square's borders. Depending on the rotation, two of its sides will stretch to infinity. You can control which sides stretch by setting their corresponding values to 0 in all four Position Outputs.

<img width="1100" height="619" alt="Screenshot_SquarePrismDomain" src="https://github.com/user-attachments/assets/e72227f8-3d44-4ce2-8911-ce517bf22727" />
<img width="1100" height="619" alt="Screenshot_SquarePrismDomain2" src="https://github.com/user-attachments/assets/460355ff-5e97-4b35-9888-dd65f762c12a" />
<img width="2580" height="1310" alt="SquarePrismBP" src="https://github.com/user-attachments/assets/ce4557fd-725a-4be0-a93f-d5e5be300ffb" />

## Square Cone
The Square Cone is very similar to the Square Prism. It also uses four Position Outputs, but with the key difference of a second axis multiplier. This second axis must be set consistently across all four Position Outputs to maintain the correct form.

<img width="1100" height="619" alt="Screenshot_SquareConeDomain" src="https://github.com/user-attachments/assets/e6c66a43-5b7b-47be-bc38-2102b35b1f92" />
<img width="1100" height="619" alt="Screenshot_SquareConeDomain2" src="https://github.com/user-attachments/assets/2e354b55-1ddf-4c31-986f-516dd2eb8221" />
<img width="2778" height="1547" alt="SquareConeBP" src="https://github.com/user-attachments/assets/6bc1ae59-cec6-467f-9218-0fee8bdcf952" />

## Cube
To remove the infinite stretch on any axis and fully enclose the shape, you can transform the Square Prism into a Cube. This is done by adding two more Position Outputs, creating borders in the remaining directions.

<img width="1100" height="619" alt="Screenshot_CubeDomain" src="https://github.com/user-attachments/assets/0a9d261c-bb54-4c27-b633-9f4039e9d043" />
<img width="1100" height="619" alt="Screenshot_CubeDomain2" src="https://github.com/user-attachments/assets/4905d6dc-9f99-48a0-a4eb-074c6dbfa9f6" />
<img width="2891" height="1563" alt="CubeBP" src="https://github.com/user-attachments/assets/ae9ef9d8-5274-45e4-8327-bd55cc9b8c56" />

## Sphere
If you’re aiming to create a planet-like or asteroid-like shape, a Sphere is the perfect choice. The key is how you use the Distance to Point function. Normally, you might subtract a constant from Distance to Point. For a sphere, reverse the operation: subtract Distance to Point from a constant. This inversion flips the output and creates a rounded, closed domain ideal for spherical shapes.

<img width="1100" height="619" alt="Screenshot_SphereDomain" src="https://github.com/user-attachments/assets/6ed9ce43-7236-410f-a148-c5d08f8bc165" />
<img width="2562" height="1273" alt="SphereBP" src="https://github.com/user-attachments/assets/729e48aa-9c12-43fb-85f9-24559d8a46f5" />

## Shell
As the name suggests, the Shell Domain allows you to create a hollow, shell-like structure. To do this:

Define an outer and inner shape.

Use a Max function for one and a Min for the other.

Subtract Max from Min to create the shell effect.

In the example, this technique is used to generate a spherical shell, but it can be applied to many other shapes as well.

<img width="1100" height="619" alt="Screenshot_ShellDomain" src="https://github.com/user-attachments/assets/093b2b57-9399-4352-bc5b-2a084b46a65b" />
<img width="2750" height="1414" alt="ShellBP" src="https://github.com/user-attachments/assets/cbd1e992-86e2-4925-8201-1f95bbaa0031" />