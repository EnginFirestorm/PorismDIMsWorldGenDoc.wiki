# Quick start

The plugin ships demo maps with pre-configured `ChunkWorld` actors. The fastest way to try the plugin is to open a map, or drag one of the ready generator Blueprints into a map of your own (*PrimaryWorldGenerator* in the plugin's `ExampleMapContent/DefaultGen` folder). A generator needs a world definition in its **World Gen Def Type** field, and the ready ones already carry one. The *BlackForest* map is the richest of them: a forest world with trees, plants, rocks, lakes and ground fog, ready to explore and to learn from. What each of the ten maps shows and what to take from it is on [Example Maps](Example-Maps).

<p><img width="740" alt="The content of the plugin in the Content Browser, found under Plugins as PorismDIMsWorldGenerator Content: the folders DebugContent, EditorContent, ExampleMapContent, Nature, OldExampleContent, PreDefinedContent, PreDefinedFunctions and UEContent" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/plugin-content-folders.png" /></p>

<p><img width="896" alt="The folder ExampleMapContent with one folder per example map: BlackForest, CamCube, DefaultGen, DesertArena, DomainExamples, IslandPy, LargePlanet, MicroBuilderDemo, Sigmond and SmallPlanet" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/example-map-folders.png" /></p>

The actor runs in the editor as well as at runtime, no Play-in-Editor required for a first look. Select the actor and press **TryStartGen** in the **Default** category of its Details panel, and chunks start generating immediately.

<p><img width="520" alt="The Details panel of the generator actor of the Black Forest example map: the buttons TryDeleteCache, TryDeleteSave, TryStartGen and TryStopGen in the Default category, TryStartGen marked" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/try-start-gen.png" /></p>

<p><img width="896" alt="The Black Forest example map a few seconds after TryStartGen, seen from the shore of its lake: reeds and water plants in front, wooded hills on the far side" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/black-forest-lake.jpg" /></p>

> **Before you hit issues**, glance at the [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions) page. A few recurring environment issues are worth knowing about upfront.

---

# Starting the generator in a game

The actor starts itself on Begin Play via a simple Blueprint call, `Start Gen`. The example adds a multiplayer-aware guard so the server tells connected clients when the generator is up:

<p><img width="896" alt="The Begin Play part of the example generator PrimaryWorldGenerator: after Event BeginPlay a Branch with the comment Server or host asks Is Server, and a second Branch with the comment Solo Game asks Is Standalone. Both True outputs carry on to the right, toward the rest of the start sequence" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/start-on-begin-play.png" /></p>

For single-player games, you can skip the multiplayer parts, a plain `Start Gen` is enough.

---

# Registering the player as a walker

Things get a little more interesting with the Player Actor, which has two tasks at start-up, at least in a multiplayer-capable setup.

He has to register with the World Generator as a [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker). The node for that is **Add Chunk World Walker**. This is necessary so that the generator knows the playing field must be simulated around this Actor.

If we now also have a multiplayer session, the next step is to register the player controller. The node for that is **Bind New Client Generator**. It tells the World Generator on the server side that it must synchronize this client, so that the world data and every later change are sent to the owner of the player controller.

<p><img width="896" alt="The demo character PrimaryFirstPersonCharacter after it has called Add Chunk World Walker: a Delay of two seconds, then the comment box Is Server with a Branch on Is Server and a Branch on Is Dedicated Server" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/register-walker.png" /></p>

The delay in the sample above is a precaution to give the client a moment to be ready to accept commands from the server.

<p><img width="600" alt="The comment box New Client of the demo character: Get Controller, Cast To PlayerController and Bind New Client Generator with the controller as its Player, below them a Branch on Is Locally Controlled" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/bind-new-client.png" /></p>

Once registered, the character can respond to interface messages like [Get Tracing Location](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker#get-tracing-location) and [Get Tracing Vector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker#get-tracing-vector), which the generator calls regularly. Get Tracing Location has to return the position the world should load around, usually the actor's location. Get Tracing Vector is still asked but no longer has an effect, so it can stay empty:

![ChunkWorldWalkerInterface](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/chunk-world-walker-interface.png)

---

# Optional: terraforming

The demo character includes multiple "block" actions, good inspiration for your own mining / building systems. It covers the overall process and handling of multiple generators and modes.

<p><img width="1500" alt="CharForm" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/char-form.png" /></p>

See the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) page for the full API.

---

# Setting up your own playable character

Not every game wants to ship the demo `FirstPersonCharacter`. Here's how to add a new playable character from scratch, in this case, a ThirdPersonCharacter.

## 1. Swap the default pawn

In World Settings, change the default pawn class to the character you want:

<p><img width="1500" alt="FirstPerson" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/first-person.png" /></p>

## 2. Add the Chunk World Walker interface

Open the character Blueprint, go to Class Settings → Interfaces, and add **ChunkWorldWalker**:

![AddInterface](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/add-interface.png)

![ChunkWorldWalker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/chunk-world-walker.png)

## 3. Grab the core nodes from the demo

Open the demo character *PrimaryFirstPersonCharacter* (in the plugin's content under `UEContent/FirstPerson/Blueprints`) and copy some Nodes of the **GetTheGenerator**, **Multiplayer**, and **EventTick** graph sections. These are reusable nodes for locating the generator and updating the walker's state.

<p><img width="1500" alt="CharGetTheGenerator" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/char-get-the-generator.png" /></p>

<p><img width="1500" alt="CharSetMultiplayer" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/char-set-multiplayer.png" /></p>

<p><img width="1500" alt="CharTick" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/char-tick.png" /></p>

## 4. Paste and wire up

Paste into your ThirdPersonCharacter, then re-create the three variables the demo uses (the generator reference and two helper variables). Hook `GetTheGenerator` into `BeginPlay` as shown.

![AddVariables](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/add-variables.png)

![Connect](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/connect.png)

## 5. Wire the interface implementations

Finally, fill in `Get Tracing Location` and `Get Tracing Vector` using the helper variables:

![Tracing](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/tracing.png)

## 6. Test

PIE with the new character. Chunks should stream around it the same way they did around the demo character.

![UsingChar](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/How-to-Use/using-char.png)

---

# Where to go next

You now have a generator running with a character that streams chunks around it. Depending on what you want to change next:

- **World contents (terrain, materials, meshes, biomes).** The easiest entry point is the [WorldGen Config Window](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/WorldGen-Config-Window). It's a dedicated Slate editor with thumbnails, drag-and-drop, a tree-based biome editor, and DataTable sync. Far more ergonomic than editing the underlying DataTables by hand.

- **In-editor sculpting and templates.** Check the [Editor Modes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Editor-Modes) page for the **ChunkWorld Tools** mode, which holds all of them in one tool row: paint the world directly with the Brush, extract regions as reusable template assets, bake a noise into a height map, export terrain as static meshes, and measure performance with the Debug Stats tool.

- **Materials and textures.** The plugin ships custom material expression nodes for voxel-specific needs (triplanar mapping, multi-material blending, polygon normal). The **Build Multi-Material** button of the [Config Window](WorldGen-Config-Window) builds the master multi-material for you, and [Material Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Material-Tools) describes the nodes it uses.

- **Biomes and noise.** Start with [A Guide about Biome Generation](A-Guide-about-Biome-Generation) and [A Guide about Noise Modification](A-Guide-about-Noise-Modification). Then dive into [Biome Configurations](Biome-Configurations) and the [Blueprint Noise Editor](Blueprint-Noise-Editor) reference page.

- **Runtime world modification.** [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) covers reading and writing blocks, meshes, and custom per-block data at runtime, plus fragmentation and world transfer for more advanced scenarios.

- **Rendering setup.** The example maps are developed with one particular set of project render settings, and in your own project they render with your project's values. One click in the [WorldGen Render Settings](Performance-Tuning#worldgen-render-settings) window puts your project on the same setup.

- **Performance tuning.** [Debug Stats](Debug-Stats) shows you what the generator is doing. Then revisit the per-LOD settings in [LOD and View Range](LOD-and-View-Range) and thread / cache settings on the [World Generator](World-Generator) actor.

- **Troubleshooting.** [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) and [Known bugs and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions). If nothing fits, the Discord is the fastest channel: https://discord.gg/GfNJUjvGM9
