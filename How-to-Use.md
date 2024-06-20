Technically there is not much to do, to test the plugin as we have some demo content.

However, you should always keep an eye on the following page: [Known bug and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions)

We will of course put together a more appealing setup ourselves over time, but for now:

The plugin already contains a demo map with a preconfigured WorldGenerator Actor. 
You do not necessarily need the map.

But you can take the Actor and place it directly in your map.

![MainContent](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/cb174aaf-b490-4561-a9a2-b1847ddc203e)

With the Actor itself, there is no real need to start a game, the generator is also able to render in the editor view.

All you have to do is press the “Try Start Gen” button and the rest should happen automatically.

![GenStart](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/bb18363e-c5b3-41a6-a543-8e42805bf385)

To go a little deeper into the demo content, let's take a look at what was defined in the blueprints to get a playable map:

Probably the most important is the start command, simple but effective.

In the example here also with multiplayer conditions, but not worth mentioning for the basics. 
(The short version is that the server automatically informs the clients whether the generator has started.)

![GenInGameStart](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/ec5d447b-e79f-4447-bd11-1370f4042543)

Things get a little more interesting with the Player Actor, which has 2 tasks at the start. (At least in multiplayer.)

He has to register with the world generator as a “Chunk World Walker”. This is necessary so that the generator knows that the playing field must be simulated around this Actor.

If we now also have a multiplayer session, the next step is to register the player controller.
This tells the WorldGenerator on the server side that it must synchronize the client, so that changes to the interface and other commands are forwarded directly to the owner of the player controller.
(The delay is merely a precautionary measure to ensure that the client has had enough time and is ready to accept commands from the server.)

![PlayerBeginnPlay](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/17db8d55-856b-4129-be8b-b3c45d2e1362)

The only important thing to note here is that the Actor uses the “Chunk World Walker” interface, which then gives you the option of defining further functions to provide the WorldGenerator with the necessary data.

You can read more about this under [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker).

![ChunkWorldWalkerInterface](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/8d9f69da-c17d-4a2d-9aa7-44ec3084b0da)

So much for the basics, now that we have successfully started the WorldGenerator, let's take another look at the rest of the character. Since it can already terraform.

There is a function for the right mouse button to quickly destroy blocks. You can use this as possible inspiration for your own variants.

In the end, it's really only about the 3 nodes in the “Destroy Block” area.

For more detailed explanations, you can also take a look at the [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming) section.

![Laser](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/c3408da1-5b96-43be-b268-c930b5ee9d5e)
![Laser2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/3f105178-2ca9-4481-8281-b51c87f7e7a5)


Ok, but what if you want to start editing something now?
That depends a little on what you want to edit.

If it's about biomes, take a look at the [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) article.

If you want to change the behavior and appearance of the chunks, click here: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) or here [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools)

If you have problems with the performance or want to change basic settings, you can find the right information here: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) and here [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)

No success with the search? In that case, there is still the option of taking a look at [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) or of course the Discord https://discord.gg/mT4FzdWtfe