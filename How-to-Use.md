# Quick start

The plugin ships with a demo map and a pre-configured `ChunkWorld` actor. The fastest way to try the plugin is to open that map, or drag the actor into a map of your own.

![PluginLocation](https://github.com/user-attachments/assets/7259a625-da5e-44bf-9668-cd6c040e0920)

![PluginMaps](https://github.com/user-attachments/assets/ed561213-f100-4324-b1c2-6439ba1e1b0e)

The actor runs in the editor as well as at runtime — no Play-in-Editor required for a first look. Press **Try Start Gen** on the actor, and chunks start generating immediately.

<img width="600" height="900" alt="EditorMap" src="https://github.com/user-attachments/assets/ada9ce66-d7c9-4f7a-b62b-67ce0ee2ad2d" />

> **Before you hit issues**, glance at the [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions) page. A few recurring environment issues are worth knowing about upfront.

---

# Starting the generator in a game

The demo character starts the generator on Begin Play via a simple Blueprint call — `Start Gen` on the `ChunkWorld` actor reference. The example adds a multiplayer-aware guard so the server tells connected clients when the generator is up:

![GenInGameStart](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/ec5d447b-e79f-4447-bd11-1370f4042543)

For single-player games, you can skip the multiplayer parts — a plain `Start Gen` is enough.

---

# Registering the player as a walker

Things get a little more interesting with the Player Actor, which has two tasks at start-up — at least in a multiplayer-capable setup.

He has to register with the world generator as a [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker). This is necessary so that the generator knows the playing field must be simulated around this Actor.

If we now also have a multiplayer session, the next step is to register the player controller. This tells the WorldGenerator on the server side that it must synchronize the client, so that changes to the interface and other commands are forwarded directly to the owner of the player controller.

![PlayerBeginnPlay](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/17db8d55-856b-4129-be8b-b3c45d2e1362)

The delay in the sample above is a precaution to give the client a moment to be ready to accept commands from the server.

Once registered, the character can respond to interface messages like [Get Tracing Location](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker#get-tracing-location) and [Get Tracing Vector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker#get-tracing-vector), which the generator calls regularly:

![ChunkWorldWalkerInterface](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/8d9f69da-c17d-4a2d-9aa7-44ec3084b0da)

---

# Optional: terraforming

The demo character includes multiple "block" actions — good inspiration for your own mining / building systems. It covers the overall process and handling of multiple generators and modes.

<img width="1500" height="500" alt="CharForm" src="https://github.com/user-attachments/assets/5da8359f-cf41-4427-8345-043fad0a8a49" />

See the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) page for the full API.

---

# Setting up your own playable character

Not every game wants to ship the demo `FirstPersonCharacter`. Here's how to add a new playable character from scratch — in this case, a ThirdPersonCharacter.

## 1. Swap the default pawn

In World Settings, change the default pawn class to the character you want:

<img width="1500" height="200" alt="FirstPerson" src="https://github.com/user-attachments/assets/35d66714-d253-4d77-9630-5234fa38fe84" />

## 2. Add the Chunk World Walker interface

Open the character Blueprint, go to Class Settings → Interfaces, and add **ChunkWorldWalker**:

![AddInterface](https://github.com/user-attachments/assets/e3685093-5059-4bc2-86b9-053c51b170e0)
![ChunkWorldWalker](https://github.com/user-attachments/assets/afb02ad9-50c6-488c-88cc-e90756555596)

## 3. Grab the core nodes from the demo

Open the demo `FirstPersonCharacter` in the Plugins folder and copy some Nodes of the **GetTheGenerator**, **Multiplayer**, and **EventTick** graph sections. These are reusable nodes for locating the generator and updating the walker's state.

<img width="1500" height="500" alt="CharGetTheGenerator" src="https://github.com/user-attachments/assets/f502c34b-67bb-4b82-aaa8-ec275c5d2e64" />
<img width="1500" height="400" alt="CharSetMultiplayer" src="https://github.com/user-attachments/assets/faaf11bf-d337-42e3-8ba6-bcbe29034a45" />
<img width="1500" height="500" alt="CharTick" src="https://github.com/user-attachments/assets/0ac3fbdd-47bc-44c5-b18c-e3a351fad19e" />

## 4. Paste and wire up

Paste into your ThirdPersonCharacter, then re-create the three variables the demo uses (the generator reference and two helper variables). Hook `GetTheGenerator` into `BeginPlay` as shown.

![AddVariables](https://github.com/user-attachments/assets/b7dd7f1a-5e0c-4b9a-b83b-27dfc35c8f06)
![Connect](https://github.com/user-attachments/assets/43ee792f-84c4-4755-b2f3-322ae8213d6b)

## 5. Wire the interface implementations

Finally, fill in `Get Tracing Location` and `Get Tracing Vector` using the helper variables:

![Tracing](https://github.com/user-attachments/assets/dcf5078d-8ee5-4e15-b479-94b55e7e1b97)

## 6. Test

PIE with the new character. Chunks should stream around it the same way they did around the demo character.

![UsingChar](https://github.com/user-attachments/assets/308d8a2f-3610-40c6-831c-77abd07b2e4a)

---

# Where to go next

You now have a generator running with a character that streams chunks around it. Depending on what you want to change next:

- **World contents (terrain, materials, meshes, biomes).** The easiest entry point is the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window). It's a dedicated Slate editor with thumbnails, drag-and-drop, a tree-based biome editor, and DataTable sync. Far more ergonomic than editing the underlying DataTables by hand.

- **In-editor sculpting and templates.** Check the [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes) page for the Brush and Template tools — paint the world directly, extract regions as reusable template assets, and measure performance with the Debug Stats mode.

- **Materials and textures.** The plugin ships custom material expression nodes for voxel-specific needs (triplanar mapping, multi-material blending, polygon normal). The [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) window builds the master multi-material for you.

- **Biomes and noise.** Start with [A Guide about Biome Generation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Biome-Generation) and [A Guide about Noise Modification](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/A-Guide-about-Noise-Modification). Then dive into the [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) and [Blueprint Noise Editor](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Blueprint-Noise-Editor) reference pages.

- **Runtime world modification.** [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) covers reading and writing blocks, meshes, and custom per-block data at runtime — plus fragmentation and world transfer for more advanced scenarios.

- **Performance tuning.** [Debug Stats](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Debug-Stats) shows you what the generator is doing. Then revisit the per-LOD settings in the [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) and thread / cache settings on the [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) actor.

- **Troubleshooting.** [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) and [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions). If nothing fits, the Discord is the fastest channel: https://discord.gg/GfNJUjvGM9
