# Stability during save operations

Unreal may occasionally crash while saving a level or project that contains a running generator. The root cause is that Unreal pauses and serializes the actor while the generator's worker threads are still active, which those threads don't tolerate.

Workarounds:

- Stop the generator (`Stop Gen` on the actor) before saving, then start it again afterward. Wait for `Is Running` to return false before the save.
- For scheduled saves in-game, call [Manual Save](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#cache-and-save-management) on the generator, then let it finish before your Unreal save.

We continue to work on this on our side, every thread interaction has to be handled individually, so expect improvements in future patches.

---

# Re-compilation required after some updates

When the plugin is updated to a version that includes changes to the bundled FastNoise2 framework, Unreal's build system doesn't always detect this. New functions may be missing, or the plugin may fail to load.

Fix: **delete the project's `Binaries`, `Build`, and `Intermediate` folders**, then relaunch Unreal so it rebuilds everything from scratch. Safe to do whenever a plugin update behaves oddly.

---

# Reporting new issues

If you hit something not listed here, please report it on the Discord: https://discord.gg/GfNJUjvGM9

The more context the better, crash logs (`Saved/Logs/`), reproduction steps, and the generator settings involved all help us narrow things down quickly.

---

# Where to go next

- **Stats to read when something feels off**: [Debug Tools](Debug-Tools) and [Debug Stats](Debug-Stats).
- **The save and cache behavior behind the save-crash workaround**: [Save and Cache System](Save-and-Cache-System).
- **Common questions that are not bugs**: [Frequently Asked Questions](Frequently-Asked-Questions).
- **If nothing fits**, Discord is fastest: https://discord.gg/GfNJUjvGM9
