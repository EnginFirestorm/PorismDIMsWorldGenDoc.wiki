# Important to know!

Since the Noise System can be quite overwhelming as it is. It is recommended to use the regarding feature "[Gen Only Test](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#gen-only-test)" in the "[World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)". This will enable only showing the specific Noise, which can be quite helpful.

## Reminder
Be careful while testing Noise. Certain Noise can Crash Unreal, if they need too much RAM to be visible. Those specific Noises should only be used as such, where one is not able to see them. For example, as Material Noise.

## Difference of Biome and Domain in the Noise
The Biome is the in the end Generated World one is able to see. Cliffs, Mountains, Deserts are all Biomes.
The Domain is the area, where something will be generated. It is the opposite of the Biome. Everywhere the Domain is Empty, something will be generated.

## How to know if one is inside or outside a Noise?
To know this, one first needs to visit a wall of the made Noise. From the outside, it will mostly just look like a plane wall, or terrain, depending on the circumstances. But on the inside, there will mostly be two signs.
First, the wall will be invisible. It only has a material on one side, meaning it can only be seen from that side.
Secondly, there will probably be chunk fragments. Chunk fragments are mostly flying single materials, which may be created between chunks. From the outside, they can't be seen. But from the inside they can.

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