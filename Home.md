Welcome to the PorismDIMsWorldGenDoc Wiki!

This documentation aims to familiarize you with the functions and features of this World Generator, providing you with a better understanding of the product, enabling you to create wonderful worlds on your own in the future.

![mix](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/69f88336-1ef8-49f2-ad6f-3f67ec7058e4)

## First of all
If you have any problems or questions, please visit us on our Discord! We are happy to help https://discord.gg/GfNJUjvGM9

Now, let's address some fundamental topics:

## Beta Warning
This product is currently in beta, so when purchasing and using it, please consider the following points:

### Bugs Leading to Editor Crashes or Data Loss
While it's possible to encounter these even in later releases, it's essential to acknowledge the increased risk due to ongoing development. If you notice anything, please report it directly on Discord.

### Missing Features
Typically, only existing features and functions are documented here. However, some descriptions may hint at additional diversity, as seen in the actual product. Additional expansions are usually planned in such cases.

### Product Pricing
There will be several price adjustments leading up to the release, gradually increasing the purchase price along with the number of features.

### Functionality Changes
Please note that each plugin update may bring both advantages and risks to your project. You might need to fix parts of your project after each update, or the generator's results might slightly change.

## Understanding the World Generator
This product is a versatile 3D voxel simulator for the Unreal Engine. The plugin's purpose is to enable your game to generate worlds randomly during runtime, allowing for further modifications.

## How about a little try? Here is a small demo game:
[[Demo: https://drive.google.com/file/d/1r6CIYK94jyyEHyhj8INv2b36-bGp3stZ/view?usp=sharing

Demo Basic: https://drive.google.com/file/d/1JREu_BlO7llBcksZEjGD7kx15HTJPAZH/view?usp=sharing](https://drive.google.com/file/d/1LlEpoCH1QIWoiMPZ3wJWUH_lk68wz42b/view?usp=sharing)
](https://drive.google.com/file/d/1LlEpoCH1QIWoiMPZ3wJWUH_lk68wz42b/view?usp=sharing)
## Who is the Generator For?
Whether you're a beginner or an advanced C++ developer, it doesn't matter much. All relevant configuration variables and functions are embedded, commented, and documented within Unreal's Blueprint system. With the provided example assets, even beginners can generate their first world within a few hours. Additionally, since the plugin's source code is included with the purchase, advanced C++ developers have plenty of opportunities to keep themselves engaged.

## Any Considerations?
The plugin prioritizes performance, maximizing the use of available resources. While beneficial for players, this might occasionally frustrate developers, as not all features expected from the Unreal Engine are supported. However, if this occurs, we can explore possible implementations.

## What are the Features?
To avoid delving too deep, here are some brief descriptions:

### FastNoise2
One of the fastest noise frameworks developed for CPUs, benefiting from the SIMD commands available on CPUs. It offers excellent performance. Feel free to check out the repository and give it a star: [GitHub Repository Link](https://github.com/Auburn/FastNoise2), Fork: [Modified Repository Link](https://github.com/EnginFirestorm/FastNoise2).

### Biome Configurations
You can create a data table to configure the generator, defining various biomes based on noise settings. This allows for randomized mixing of biomes or deliberate placement.

### Chunk Configurations
You have complete control over the appearance and features of chunks. You can define their shape, supported features, and rendering methods. A dynamic LOD concept allows you to use extended viewing distances without significantly affecting the gameplay performance.

### Block Render style
A variety of render concepts determine how blocks appear in your world, including functions for rendering distorted and soft polygons.

### Terraforming
The system allows for world modification, offering a range of functions to replace blocks, query positions, and determine chunk and LOD settings.

### Multi-Threading
Supports up to 20 threads for improved performance, with most tasks handled in a separate thread pool to minimize impact on gameplay.
(There is no limit to the number of threads, it's just that it's not necessarily efficient for one generator instance to manage more)

### Actor Tracing
Registers multiple actors with the generator to ensure the generated world remains interactive and visible in the range of this actors.

### Cache Functions
Stores generated chunks in memory and on disk for faster retrieval, significantly improving performance. Storage space is not an issue due to a fast compression function.

### Save Functions
Similar to caching, but specific to terraforming data. These data are stored separately, allowing for easy world transfer between computers.

### Pre Generator
Allows for preloading of chunks not currently in view, reducing loading times.

## What's Next?

### Self-Discovery
Initially, we will focus on fixing bugs and improving the documentation to achieve a user-friendly state.

### Object Placements
Planned feature for efficiently handling mesh or world-embedded structures placement, enhancing the generator's capabilities.

### More Chunk Type and Block Tools
At the moment we only support one type and it's quite rough. In order to provide a good basis for MultiMaterials, for example, we definitely need more [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools)

### Mass processing of terraform commands
to, for example, spawn structures

## Useful ideas

### Noise Blueprint Editor
Some new blueprint nodes to enable to build the FastNoise commands in Unreal Engine, which should also be supported at runtime.

### A Brush for the Editor
There will likely be many who want to prepare complete landscapes and then upload them along with the game. Therefore, it makes sense to work on a slightly larger scale.

## Possible ideas without a guarantee of success

### A mesh render system similar to Nanite
if implemented in the runtime, would make RAM on the graphics card and the system memory barely an issue. The result would be larger visible ranges at the cost of some graphical performance (a good deal with a CPU noise generator)

### SIMD support 
for material distribution and surface calculation certainly offers accelerated loading of chunks without negative impacts on the process. With proper execution, this could lead to a significant performance boost for x86 systems

### GPU-based noise calculation 
is certainly a plausible idea, although it's difficult to say whether we would achieve a performance improvement through it. However, it's a good solution for CPU-intensive games or in server operation (as long as it has a graphics card)