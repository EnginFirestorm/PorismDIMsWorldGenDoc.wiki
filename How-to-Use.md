# Overall

Technically there is not much to do, to test the plugin as we have some demo content.

However, you should always keep an eye on the following page: [Known bug and solutions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Known-bug-and-solutions)

We will of course put together a more appealing setup ourselves over time, but for now:

The plugin already contains a demo map with a preconfigured WorldGenerator Actor. 
You do not necessarily need the map.

But you can take the Actor and place it directly in your map.

![PluginLocation](https://github.com/user-attachments/assets/46093bbc-0698-4484-972d-24e604cd73f7)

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

# Set up a new playable Character

Since not every game needs a FirstPersonCharacter, and adding a new character requires some important steps. We will explain step by step on how to add a new playable character.

In this example, we will add a ThirdPersonCharacter:

## 1. Change the current (in this example FirstPersonCharacter) to the ThirdPersonCharacter

You are able to find the current character in the WorldSettings of your world.

![ChangePawnClass](https://github.com/user-attachments/assets/ad069de6-683f-468f-b602-b3e336205515)

## 2. Add the Chunk World Walker interface

By opening the character and clicking on Class Setting, it is possible to add the Chunk World Walker interface

![AddInterface](https://github.com/user-attachments/assets/e3685093-5059-4bc2-86b9-053c51b170e0)
![ChunkWorldWalker](https://github.com/user-attachments/assets/afb02ad9-50c6-488c-88cc-e90756555596)

## 3. Add essentials

After adding the interface, the new character now needs a connection to the generated world. The required nodes can be collected from the demo FirstPersonCharacter in the Plugins folder.

![DemoCharacter](https://github.com/user-attachments/assets/afb4c1e6-8cf8-4b03-b5f2-0a89d077d370)
![WhichSpots](https://github.com/user-attachments/assets/9fc885d0-549e-41cf-b5d2-01e620d90b98)
![GetTheGenerator](https://github.com/user-attachments/assets/71ee0373-1843-4704-8a61-3968a90bc9b0)
![EventTick](https://github.com/user-attachments/assets/682a0803-e838-4dd2-bb41-7045f2e474b4)

We will need the GetTheGenerator and EventTick sets.

## 4. Add variables and connect the node

Now add three needed variables from the previous added sets and connect the GetTheGenerator.

![AddVariables](https://github.com/user-attachments/assets/b7dd7f1a-5e0c-4b9a-b83b-27dfc35c8f06)
![Connect](https://github.com/user-attachments/assets/43ee792f-84c4-4755-b2f3-322ae8213d6b)


## 5. Adjust Get Tracing

In the final step, we need to adjust the two get tracing functions from the interface, by adding the needed variable.

![Tracing](https://github.com/user-attachments/assets/89254700-e245-4fde-a857-4aca517cc7ed)

## Testing

Now, after adjusting the new character, we are able to use it in the generated world.

![UsingChar](https://github.com/user-attachments/assets/308d8a2f-3610-40c6-831c-77abd07b2e4a)

# Other

Ok, but what if you want to start editing something now?
That depends a little on what you want to edit.

If it's about biomes, take a look at the [World Biomes Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table) article.

If you want to change the behavior and appearance of the chunks, click here: [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table) or here [Chunk Type and Block Tools](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-Type-and-Block-Tools)

If you have problems with the performance or want to change basic settings, you can find the right information here: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator) and here [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition)

No success with the search? In that case, there is still the option of taking a look at [Frequently Asked Questions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Frequently-Asked-Questions) or of course the Discord https://discord.gg/mT4FzdWtfe