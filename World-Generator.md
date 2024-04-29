The World Generator (ChunkWorld) is the central unit of the plugin. Its purpose is to define where to render and to select a thread for this task. Since the generator is an actor instance, you can easily start multiple generators at once.


Correspondingly, it is of course also the point of contact for exchanges linked to terraforming (but more on this in another article)

Starting with the configuration options of the generator. Here are the variables:

# World Gen Def

In this category you will find all variables related to the surface. Changes in this area will directly influence the gameplay.

## Seed
One of the founding pillars of the generated world. The same seed will be used for the whole generator, meaning if the settings of two computers are equal, and the seed matches too, the same world will be generated.

## World Gen Def Type
This reference to the "World Generator Definition" (WorldGenDef) class can determine how the surface is generated, react to collisions and lastly how it has to be rendered.

These settings are deliberately isolated so that you can easily overwrite them with this variable. Please do not forget that the generator should be switched off when changing. Caution, if you handle this incorrectly while editing, you could damage the save files.

## Mesh Component
The component that is used for rendering and physics. Normally there is nothing to change here, but if you want to create an extension of the component, this is the way to install it.

![Demo](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5a1da2ca-5b8a-4dae-8004-017f527c2a92)

# Chunk World Per

Settings in this area only affect performance.

## Chunk Refresh Time
Determines how often the generator checks for position changes of the observed "Chunk World Walker". (ChunkWorldWalker is an interface that you can install in your game character, for example, so that the generator follows it, but more on that in a separate article)

This specification is in frames, so the number 20 would determine that the generator only checks the positions every 20 frames.
If you set -1, it will always check every frame. 

![CheckChunkPoses](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/de1d920f-95d8-4a0d-b7d1-46049222db53)

How often you want to check depends entirely on the use case of the generator. If you are working with a short range of vision at very high speeds, a check per frame would be advisable to avoid falling out of the map. If you are only traveling rather slowly in the game and have a higher range of vision up to the edge of the map, less frequent checks are also completely sufficient.

It is true that a different thread is used for this check, but you don't want to permanently stress a CPU core with the refrain of the world.

## Chunk Out Of Range
With this variable, you can decide how long a chunk may be out of range before it is deleted. This specification refers to the "Chunk Refresh Time" interval, which means that, for example, with a setting of 5, a chunk may be out of range for a maximum of 5 refresh cycles before it is deleted from the surface.

Why keep the chunks at all?
Creating a chunk costs the CPU 20 ms, for example, depending on its size and complexity. 1000 chunks can be created in one refresh cycle. If the player is now mainly running in circles, we would be wasting a huge amount of power if we didn't keep the chunks at least a little longer.

So why delete them at all?
Also, a good question, chunks need Memory, load the physics and the graphics card. If you only have one small map, you can theoretically manage without deleting. But if you can run several million blocks, things look a little different.

Also important, what happens when you teleport or move quickly? If you wait too long before deleting, it can take up a lot of Memory.

# Chunk World Threads

All variables listed in this category always refer in some way to the thread pool of the generator.

Before we go into the variables, we should probably first clarify what a task is in this context. In this case, a task is the render request of a chunk. This is always processed on a thread from the pool.

This request then entails more or less work, depending on the situation. 
For new chunks, it is first necessary to generate them, while old chunks can be retrieved from the hard disk or the memory.
Once the thread has received all the relevant data from one of the two sources, it starts to create the mesh. Depending on whether the chunk is relevant to collision, the collision mesh is then created with the help of Unreal's physics engine.

![Workload](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/806a57e6-0894-4122-8d9a-e08512376d21)

## Max Pri Tasks
Hierbei handelt es sich um die maximalzahl an Threads welche ausschließlich nur für die Primärzone der Spielfläche verwendet werden dürfen.
Unter der Primärzone versteht man einen durch "Primary Range" definierten Bereich um die "ChunkWorldWalker" herum, der mit höchste Priorität abgearbeitet werden muss. Diese Threads werden für gewöhnlich nur bei maximaler Last verwendet.
Es ist also ok hier CPU Kerne mit einzubuchen, welche du eigentlich für andere Aufgabe im Spiel gedacht hast.

## Max Sec Tasks
Mit diesen Threads wird alles verarbeitet, das außerhalb der Primärzone liegt. (weit entfernte chunks für gewöhnlich)
Es ist aber auch möglich, das diese Threads beim arbeiten in der Primärzone helfen, abhängig vom Arbeitsvolumen.

## Max File Tasks
Im Gegensatz zu den anderen 2 Tasktypen wird bei diesem nicht gerendert sondern nur generiert. Hierbei handelt es sich nämlich um Chunks die noch nicht in Sichtreichweite sind aber in Zukunft relevant werden könnten.
Es ist nämlich so, dass das generieren eines neuen Chunks in etwas 90% der gesamt Arbeitszeit brauch, die anderen 10% gehen dann zum großen Teil an die Mesh Vorbereitung.
Der Algorithmus hinter diesem Prozess ist so aufgebaut, das er möglichst effizient ohne Lücken eine große menge Chunks vorbereiten kann und diese im Anschluss im Cache ablegt bis sie vielleicht gebraucht werden.
Solltest du mit dem Festplatten Cache arbeiten, wäre dringend zu empfehlen dies Funktion zu verwenden, da Sie effizienter ist und ein flüssigeres Gameplay ermöglicht.
Stell hier am besten die Anzahl an CPU Kerne ein, die du dem Generator permanent zur Verfügung stellen kannst.

![Tasks](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/9b2b4e46-ace7-4c27-8bee-5144adc08d81)

## Primary Range
Bestimmt wie weit die Primäre Zone geht, zur Berechnung wird die Sichtreichweite der Detail Zone der "World Chunks Data Table" herangezogen.
Ist diese nun 128 Blöcke lang und man hier 2 eingestellt wäre das Ergebnis 256 Blöcke, was auch einen Teil der zweiten Zone abdeckt. (Zahlen größer wie 1 sind für gewöhnlich auch zu empfehlen, da wir zunächst den qualitativ minderwertigeren chunk generieren müssen, bevor wir eine chunk mit besserer Qualität draufsetzen können)

## File Range
Um noch einmal auf die Hintergrund Tasks ohne Runderen zurück zu kommen, hier kannst du die Reichweite einstellen, wie weit diese vor generiert werden sollten. Wichtig hier nur zu beachten, 1 File entspricht 8x8x8 Chunks bedeutet das die Einstellung "1" das gleiche ist wie die Sichtreichweite 8 Chunks. 
Versuch es lieber nicht zu übertreiben, da das ziemlich viel Arbeit verursachen kann.
eine Einstellung zwischen 1-3 ist völlig ausreichend, wobei du bei 3 bereits mit einige Sekunden bis Minuten rechen must bis die Fläche um den Spieler komplett vorbereitet wurde, immerhin wären das 24 Chunks Sichtreichweite auf allen Detail Ebenen.

## Virtual Thread Stack
Wer sich damit bereits befasst hat weis was der Stack Arbeitsspeicher ist, beim "Virtual Thread Stack" ist das zwar ähnlich aber nicht das gleiche, da dieser nur zugewiesen wird, wenn es Arbeit gibt, das spart Arbeitsspeicher.
Du must hier die Zahl etwas anpassen, wenn der Generator beginnt abzustürzen, das kann passieren wenn du z.b. die Anzahl an Blöcke im Chunk änderst (Standard sind 32x32x32 blöcke pro Chunk) oder wenn du beim generieren mit sehr vielen Biomen arbeitest.

# Chunk World Cache

Variablen von dieser Kategorie beziehen sich ausschließlich auf die temporäre oder permanente Speicherung der generierten oder bearbeiteten Chunks.
Das Cachen der Generator Erzeugnisse ist im Punkt Performance eine der wichtigsten Funktionen des Generators, da sie doppelte Arbeit verhindert.

![CacheUse](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/293e81c5-b44c-4e67-a22c-bb79cb539637)

## Use Cache
Steuert ob der Cache auf die Festplatte gespeichert werden darf, ist im Normalfall immer zu empfehlen, da es bei größeren Maps den CPU entlastet und über mehrere Spielsitzungen hinweg erhalten bleibt.
Du solltest diese Einstellung nur vielleicht deaktivieren, wenn du an den Bioms arbeitest. (Der Generator verwendet eine Prüfkennung in den Cache files um sicher zustellen, dass der Cache passt, bei Änderungen in den Biomes oder dem Seed wird der Cache überschrieben)
Die Daten werden bereits im Arbeitsspeicher Komprimiert, du musst dir also auch keine sorgen wenden der Festplatte machen, auch eine SATA SSD ist hier völlig ausreichend.

Hier ein Beispiel für die Nutzung des Cache, man kann in dem Bild gut erkennen, wieviel Zeit sich sparen lässt, wenn es bereits Cachedaten gibt.
So wurde in der gleichen Zeit wo #1 einen Chunk generiert gleich mehr wie 20 Chunks mit #2 neu geladen.

![Workload](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/07e3ed6e-c403-4645-9851-959511c5ecf2)

## Max Cache Mem Use
Die maximal menge in MiB, die der Cache vom Arbeitsspeicher beanspruchen darf, größere Zahlen reduzieren die Anzahl der zugriffe auf die Festplatte.

## Cache Target
Ist der Absolute oder Relative Zielordner in dem die Cache Daten auf die Festplatte gespeichert werden. Wenn du mit mehreren Maps/Spielständen/Seeds oder ähnlichem arbeitest ist es zwingend notwendig für jeden einen eigenen Ordner zu verwenden.

## Save Target
Ebenso wie "Cache Target" die gleichen Regeln, nur hier geht es um die durch Terraforming verursachten Daten.
Solltest du eine Map mit dem gleichen Seed zwischen Computern übertragen wollen, ist es auch völlig ausreichend nur diesen Ordner zu kopieren, der Cache dient nur zur Beschleunigung des Spiels und kann von jedem Computer wiederhergestellt werden.

# Chunk World Debug

Hier findest du alles was mit Debug zu tun hat.

## Debug Colors
Aktiviert einen speziellen Darstellungsmodus in dem die Chunks je nach Ihrem Detaillevel eingefärbt werden.
Praktisch um z.b. die Kollision Reichweite zu prüfen.

![Debug2](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/43bf8589-18e2-436f-af62-01b5b7767566)

# Chunk World Gen

Bei dieser Kategorie handelt es sich nicht um Variablen sondern um Funktionen, die du brauchst um den Generator bedienen zu können.

![Notes](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/fe27e015-bc78-469a-ab1a-cc4e0c0d25ff)

## Is Runing
Gib einen Bool zurück der aussagt ob der Generator aktuell eingeschalten ist. Kann auch zum prüfen verwendet werden, wenn dieser ausgeschalten werden soll. (Der Generator benötigt für einen sauberen stop mehrere Frames)

## Add Chunk World Walker
Fügt einen weiteren Actor mit dem "ChunkWorldWalker" Interface hinzu um diesen für das Rendern der Map zu tracken.

## Remove Chunk World Walker
Lösche den angegeben Actor aus der Liste insoweit er zuvor eingetragen war.

## Set Chunk World Walkers
Wenn du weist, wer beobachtet werden soll, hast du hier auch die Möglichkeit gleich hier mit das ganz Array zu ersetzten.

## Start Gen
Führt die Start sequens des Generators aus, ein erneutest abrufen dieser Funktion würde zu einem Neustart führen, dieser könnte aber einige Frames brauchen, da der Generator erst herunterfahren muss.

## Stop Gen
Fährt den Generator kontrolliert herunter und gibt wieder den Arbeitsspeicher frei. Bitte beachte, dass das mehrere Frames in Anspruch nehmen wird, das ist keine Funktion für "EndGame" und sollte im Vorfeld geplant werden bevor das Spiel gestoppt wird.

## Get Chunk Layer Count
Gibt die Anzahl an definierte Chunk Detail Layer / LODs zurück, diese Angabe entspricht der Stückzahl der Definitionen in WorldGenDefType -> WorldChunksDT.

Bitte beachten, diese Funktion arbeitet nur korrekt wenn der Generator gestartet wurde.
![GetChunkLayerCount](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/2abb7e13-aa97-4536-8429-5260b279d701)
