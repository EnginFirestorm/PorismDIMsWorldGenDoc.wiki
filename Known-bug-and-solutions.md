# Missing file (Solved)
![Error](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/01acda67-19bd-45db-8b11-84bec93249e7)
A short warning in advance, there is still a bug that is quite difficult to solve at the moment, as new versions of the plugin have to be uploaded for this.
You can easily solve it by moving the following file:

![CheckFolder](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/80d8f0cd-6cf9-41ef-8575-04b20380eba6)

If the file is missing here, you can copy it from the following location, that will solve it.

![FoundLib](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/299e053c-aa52-47c7-9513-c000b9695dda)

# Stability problem 
Unreal may crash during certain actions. This is usually related to the saving of files that are used by the generator.

The cause is that the generator instance is processed by Unreal when saving and does not like this at all due to the active multi-threading.

This is all solvable, but takes time, as each constellation has to be checked separately.

Workaround for you is to shut down the generator before saving data and then start it manually.

# Problem after Update 
It is necessary to clean up the UE5 project after some updates. 
(Delete binaries, build and intermediate)

UE5 does not correctly recognize that the FastNoise2 framework has been adapted.

If this step is omitted, new functions may be missing or the plugin may even crash.