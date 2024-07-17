As the title suggests, this is an integrated noise editor within the plugin that can seamlessly communicate with other blueprints. It is important to mention that this also applies to runtime in the final build.

With this editor, you can easily change the noise parameters and then start the generator. Due to this, you could also allow players to have some degree of control over the world creation.

![Noise](https://github.com/user-attachments/assets/96065f3c-c005-44be-aeaa-becefd128e68)

To briefly touch on the nodes, these correspond exactly to those of the original FastNoise Editor, plus some extras, and there are no deviations in their functionality.
https://github.com/Auburn/FastNoise2/wiki

![Nodes](https://github.com/user-attachments/assets/8862d46a-f645-47d8-aaf5-01f7c9964c1c)

Regarding the use of the editor within the plugin, as you can already see, Floats and Int64 are typically used as inputs and outputs in the nodes.

While Floats are actual numbers, Int64s are more like references and pointers rather than numbers in the traditional sense. To avoid complicating matters further, remember that only Noise Nodes should be connected via Int64 (as in the example).

Disregarding this rule would definitely cause the generator to crash!

![Error](https://github.com/user-attachments/assets/59a03589-18d6-4d68-8990-0099dda0f306)

To go into testing, this can be easily done with the help of [Gen Only Test](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#gen-only-test).

![Inputs](https://github.com/user-attachments/assets/89c177ef-c809-406f-8028-6a1ae377b272)

Here's an important note: All specified float numbers typically refer to 10,000 Unreal units, which equates to 100 blocks under normal circumstances, as long as you don't intentionally distort the scaling.
For example, here we have a Domain Noise with a radius of 3,000 blocks and the center point at X -2100, Y 2100, Z 0 below

![Domain](https://github.com/user-attachments/assets/0335e78c-c98d-4efd-939b-32bec73cc910)

As for the difference between Domain and other Noise. As it can be seen in the examples, Domains usually face inwards. Meaning, everything empty can be regarded as where the connected Biome will be generated.

Further examples for the editor can be found here.

![Beispiele](https://github.com/user-attachments/assets/95488619-bf57-4861-a301-ce621283c01d)

And now to some minor inconveniences, which one may encounter right now: (Those will be fixed in the upcoming patches.)

- Starting the generator without giving an input in the noise-editor of a used biome will result in a crash.
  Just make sure, to check if everything is tidied up and connected as it should be, especially the return node!

- Be aware of the colors of the nodes! Editing a bright green input in the field may result in a crash!
  Just remember, if you want to change a light green input, use a constant. Then connect the constant with the light green node, as in the examples!