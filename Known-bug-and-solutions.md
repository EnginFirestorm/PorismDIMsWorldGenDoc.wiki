# Plugin fails to load right after installing from Fab

A fresh install through Fab or the Epic Games Launcher can miss two files that the plugin needs at startup. On launch you will see one of these:

- **Missing FastNoise.dll**: "Plugin 'PorismDIMsWorldGenerator' failed to load ... Missing import: FastNoise.dll". The plugin ships `FastNoise.dll` inside its `Source` folder, but the Launcher does not always place a copy next to the plugin binaries where the editor looks for it.
- **Missing shader folder**: "Assertion failed: bDirectoryExists ... /PorismDIMsWorldGenerator/Shaders". The editor looks for the plugin's shaders under `<Engine>\Plugins\PorismDIMsWorldGenerator\Shaders`, and on some installs that folder is never created.

Both come from the packaging step, not from your project, so nothing you built is broken. You only need to put the two files where the editor expects them. Pick either the automatic repair script or the manual procedure below, whichever you prefer. Both only copy files that already came with the plugin, nothing is downloaded or removed.

## Automatic repair

Save the script below as `Repair-PorismDIMsWorldGenPlugin.ps1`, then right-click it and choose **Run with PowerShell**. It finds every Unreal Engine on your machine, repairs every installed copy of the plugin, and skips anything that is already fine. If you see access-denied messages, run it again from an elevated (Administrator) PowerShell.

```powershell
# Repair-PorismDIMsWorldGenPlugin.ps1
#
# Fixes the two known startup issues of PorismDIMsWorldGenerator 1.0.3
# when installed from Fab / the Epic Launcher:
#
#   1) "Plugin failed to load ... Missing import: FastNoise.dll"
#      -> copies FastNoise.dll from the plugin's Source\ThirdParty folder
#         next to the plugin binaries (Binaries\Win64).
#
#   2) "Assertion failed: bDirectoryExists ... /PorismDIMsWorldGenerator/Shaders"
#      -> the plugin looks for its shaders under
#         <Engine>\Plugins\PorismDIMsWorldGenerator\Shaders; this script
#         creates that folder and copies the shipped Shaders folder there.
#
# The script finds every installed Unreal Engine on this machine and repairs
# every installed copy of the plugin automatically. It only copies files that
# already came with the plugin - nothing is downloaded or removed.
#
# HOW TO RUN:
#   Right-click the file -> "Run with PowerShell", or from a terminal:
#     powershell -ExecutionPolicy Bypass -File .\Repair-PorismDIMsWorldGenPlugin.ps1
#
#   If you see "access denied" errors, run it again from an elevated
#   (Administrator) PowerShell.

$ErrorActionPreference = 'Stop'
$script:Failures = 0

function Write-Step([string]$Tag, [string]$Message) {
    $color = 'Gray'
    if ($Tag -eq 'OK')    { $color = 'Green' }
    if ($Tag -eq 'FIXED') { $color = 'Green' }
    if ($Tag -eq 'SKIP')  { $color = 'DarkGray' }
    if ($Tag -eq 'ERROR') { $color = 'Red'; $script:Failures++ }
    Write-Host ("  [{0}] {1}" -f $Tag, $Message) -ForegroundColor $color
}

# --- Discover engine installations ------------------------------------------

function Get-EngineRoots {
    $roots = New-Object System.Collections.Generic.List[string]

    # Primary source: the Epic Launcher's own installation list.
    $dat = Join-Path $env:ProgramData 'Epic\UnrealEngineLauncher\LauncherInstalled.dat'
    if (Test-Path $dat) {
        try {
            $json = Get-Content $dat -Raw | ConvertFrom-Json
            foreach ($i in $json.InstallationList) {
                if ($i.InstallLocation -and (Test-Path (Join-Path $i.InstallLocation 'Engine\Plugins'))) {
                    $roots.Add([string]$i.InstallLocation)
                }
            }
        } catch { }
    }

    # Fallback / additional: UE_* folders at drive roots and in Program Files.
    foreach ($d in (Get-PSDrive -PSProvider FileSystem)) {
        foreach ($pat in @((Join-Path $d.Root 'UE_*'), (Join-Path $d.Root 'Program Files\Epic Games\UE_*'))) {
            try {
                foreach ($dir in (Get-Item $pat -ErrorAction SilentlyContinue)) {
                    if (Test-Path (Join-Path $dir.FullName 'Engine\Plugins')) { $roots.Add($dir.FullName) }
                }
            } catch { }
        }
    }

    $roots | ForEach-Object { $_.TrimEnd('\') } | Sort-Object -Unique
}

# --- Locate installed copies of the plugin ----------------------------------

$installs = @()
$engineRoots = @(Get-EngineRoots)
foreach ($er in $engineRoots) {
    $marketplace = Join-Path $er 'Engine\Plugins\Marketplace'
    if (-not (Test-Path $marketplace)) { continue }
    foreach ($dir in (Get-ChildItem $marketplace -Directory -ErrorAction SilentlyContinue)) {
        if (Test-Path (Join-Path $dir.FullName 'PorismDIMsWorldGenerator.uplugin')) {
            $installs += [pscustomobject]@{ EngineRoot = $er; PluginDir = $dir.FullName }
        }
    }
}

Write-Host ""
Write-Host ("Engines found : {0}" -f $engineRoots.Count)
Write-Host ("Plugin copies : {0}" -f $installs.Count)

if ($installs.Count -eq 0) {
    Write-Host ""
    Write-Host "No installed copy of PorismDIMsWorldGenerator was found under any" -ForegroundColor Yellow
    Write-Host "<Engine>\Engine\Plugins\Marketplace folder. Nothing to repair." -ForegroundColor Yellow
    exit 1
}

# --- Repair each installation ------------------------------------------------

foreach ($p in $installs) {
    Write-Host ""
    Write-Host ("Plugin: {0}" -f $p.PluginDir) -ForegroundColor Cyan

    # -- Fix 1: FastNoise.dll next to the plugin binaries ---------------------
    $dllSource = Join-Path $p.PluginDir 'Source\ThirdParty\FastNoise2\libs\Windows-x86-64\FastNoise.dll'
    $binDir    = Join-Path $p.PluginDir 'Binaries\Win64'
    $dllTarget = Join-Path $binDir 'FastNoise.dll'

    if (Test-Path $dllTarget) {
        Write-Step 'OK' 'FastNoise.dll already present in Binaries\Win64'
    } elseif (-not (Test-Path $dllSource)) {
        Write-Step 'ERROR' "FastNoise.dll not found in the plugin package ($dllSource). Please re-install the plugin via the Epic Launcher, then run this script again."
    } else {
        try {
            if (-not (Test-Path $binDir)) { New-Item -ItemType Directory -Force $binDir | Out-Null }
            Copy-Item $dllSource $dllTarget -Force
            Write-Step 'FIXED' 'FastNoise.dll copied to Binaries\Win64'
        } catch {
            Write-Step 'ERROR' ("Could not copy FastNoise.dll: {0} (try running as Administrator)" -f $_.Exception.Message)
        }
    }

    # -- Fix 2: Shaders folder at <Engine>\Plugins\PorismDIMsWorldGenerator ---
    $shaderSource = Join-Path $p.PluginDir 'Shaders'
    if (-not (Test-Path $shaderSource)) {
        Write-Step 'SKIP' 'Plugin version has no Shaders folder - shader fix not needed'
    } else {
        $plainDir  = Join-Path $p.EngineRoot 'Engine\Plugins\PorismDIMsWorldGenerator'
        $marker    = Join-Path $plainDir 'Shaders\Private\ChunkVertexFactory.ush'

        if (Test-Path (Join-Path $plainDir 'PorismDIMsWorldGenerator.uplugin')) {
            # A real plugin already lives at the plain path - do not touch it.
            Write-Step 'SKIP' 'A full plugin copy already exists at <Engine>\Plugins\PorismDIMsWorldGenerator'
        } elseif (Test-Path $marker) {
            Write-Step 'OK' 'Shader folder already in place'
        } else {
            try {
                if (-not (Test-Path $plainDir)) { New-Item -ItemType Directory -Force $plainDir | Out-Null }
                $shaderTarget = Join-Path $plainDir 'Shaders'
                if (Test-Path $shaderTarget) { Remove-Item $shaderTarget -Recurse -Force }
                Copy-Item $shaderSource $shaderTarget -Recurse -Force
                Write-Step 'FIXED' ("Shaders copied to {0}" -f $shaderTarget)
            } catch {
                Write-Step 'ERROR' ("Could not copy Shaders: {0} (try running as Administrator)" -f $_.Exception.Message)
            }
        }
    }
}

# --- Summary ------------------------------------------------------------------

Write-Host ""
if ($script:Failures -eq 0) {
    Write-Host "Done. Start your project again - the plugin should now load normally." -ForegroundColor Green
    Write-Host "Note: if the Epic Launcher re-installs or updates the plugin, simply run this script once more."
} else {
    Write-Host ("Done with {0} error(s) - see the [ERROR] lines above." -f $script:Failures) -ForegroundColor Red
    Write-Host "Most copy errors are fixed by running this script from an elevated (Administrator) PowerShell."
    exit 1
}
```

If the Launcher re-installs or updates the plugin later, just run the script once more.

## Manual repair

If you would rather do it by hand, both fixes are short copy operations.

**Find the plugin folder.** Open your engine install folder (in the Launcher: Unreal Engine, Library, the small arrow next to **Launch**, then the install location, for example `C:\Program Files\Epic Games\UE_5.7`). Go to `Engine\Plugins\Marketplace\` and open the folder whose name starts with `PorismDI...` (for example `PorismDId6b286f9c46fV4`, the exact name differs per machine and version). That folder holds `PorismDIMsWorldGenerator.uplugin` and is the plugin folder used in both steps below.

**Fix the missing FastNoise.dll.** Copy `Source\ThirdParty\FastNoise2\libs\Windows-x86-64\FastNoise.dll` from the plugin folder into the plugin folder's `Binaries\Win64\` (the folder that already contains `UnrealEditor-PorismDIMsWorldGenerator.dll`).

**Fix the shader lookup.** Inside your engine folder, create a new folder `Engine\Plugins\PorismDIMsWorldGenerator`, then copy the whole `Shaders` folder from the plugin folder into it. The result should look like `Engine\Plugins\PorismDIMsWorldGenerator\Shaders\Private\ChunkVertexFactory.ush`.

<p><img width="896" alt="The engine's Plugins folder as a tree: FastNoise.dll is copied from the plugin's Source folder into its Binaries folder, and the plugin's Shaders folder is copied into a new folder Engine, Plugins, PorismDIMsWorldGenerator" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Known-bug-and-solutions/plugin-folders.png" /></p>

Start your project again and the plugin loads normally. If Windows refuses to copy into the engine folder, confirm the administrator prompt, or copy through an elevated Explorer or PowerShell. If the Launcher re-installs or updates the plugin later, repeat these two steps.

---

# Stability during save operations

Unreal may occasionally crash while saving a level or project that contains a running generator. The root cause is that Unreal pauses and serializes the actor while the generator's worker threads are still active, which those threads don't tolerate.

Workarounds:

- Stop the generator (`Stop Gen` on the actor) before saving, then start it again afterward. `Stop Gen` only returns once every worker thread has finished, so the save can follow right after it.
- For scheduled saves in-game, call [Manual Save](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator#cache-and-save-management) on the generator, it writes inside the call, so your Unreal save can follow right after it.

We continue to work on this on our side, every thread interaction has to be handled individually, so expect improvements in future patches.

---

# Noise content written before the FastNoise2 update

The plugin moved from FastNoise2 v0.10 to v1.1.1. That changed the encoded string format outright, so a noise string written by an older version of the plugin cannot be read by the new library at all, and a world built from one will not generate correctly.

Nothing is lost, and nothing has to be rebuilt by hand. On the first editor start after the update the plugin checks your project and offers to convert what it finds, naming how many assets are affected. **Back up your project or put it under source control before you say yes**, because the conversion rewrites those assets and saves them.

If you declined the offer, or the project was opened on a machine that never saw it, run it yourself from **Window, Porism Tools, Convert old noise content**. On a build machine the same job is a commandlet, `-run=PorismNoiseMigration`, with `-DryRun` to report without changing anything.

<p><img width="300" alt="The Window menu of the editor with Convert old noise content marked in the Porism Tools section" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Known-bug-and-solutions/menu-convert.png" /></p>

Noise Blueprints need none of this, they travel automatically. What the conversion is for is the encoded strings. A few nodes also changed name and a few changed behaviour, all listed under [FastNoise2, the v1.1.1 update](FastNoise2#the-v111-update).

---

# Updating from 1.0.3 to 1.1.0

A few things happen once when a project moves from 1.0.3 to 1.1.0. None of them is a bug, but each one can look like one if you do not expect it.

- **Make a backup of your project first.** The noise conversion rewrites assets.
- **Noise graphs from 1.0.3 are converted once.** The editor offers this on the first start, see [the section above](#noise-content-written-before-the-fastnoise2-update).
- **Generated caches are rebuilt once.** The first run after the update generates the world from noise again. Saved changes to the world are kept.
- **Terrain can look slightly different**, most of all on distant LOD layers.
- **Three old example maps were removed**: ArgsDemoMap, AutoFlyDemoMap and AltMapFlat.
- **A biome's own ocean fills without a world ocean.** In 1.0.3 the ocean was only generated when the world itself had an ocean, so a biome with **Overwrite World Ocean** stayed dry in a world without one. Such a world gets its biome ocean now.
- **The Deco Binding Filter says what it does.** An unticked filter has always been a whitelist. 1.0.3 labelled the box *Activate Whitelist (Default: Blacklist)*, 1.1.0 calls it **Activate Blacklist**. The behaviour is unchanged, so a filter that was set by the old label does the opposite of what was meant. Check the filter of each biome once.

---

# Re-compilation required after some updates

When the plugin is updated to a version that includes changes to the bundled FastNoise2 framework, Unreal's build system doesn't always detect this. New functions may be missing, or the plugin may fail to load.

Fix: **delete the project's `Binaries`, `Build`, and `Intermediate` folders**, then relaunch Unreal so it rebuilds everything from scratch. Safe to do whenever a plugin update behaves oddly.

---

# Solid block column at a Distance To Point anchor

If your noise graph uses a [Distance To Point](A-Guide-about-Noise-Modification#distance-to-point) node with the **Euclidean** distance function, you get one column of solid blocks running through the entire world at the anchor position. Most of the time it sits inside the terrain and nobody notices, but on an island or a floating structure it can stick out as a thin pillar.

The cause is in the bundled FastNoise2 library. Euclidean builds its square root as a multiplication with a reciprocal square root, and at a distance of exactly zero that combination produces an invalid number. The generator compares that value against zero to decide solid or air, the comparison fails, and the block ends up solid. Because the anchor sits at the same X and Y for every height, the whole column is affected. Only Euclidean has this, the other distance functions need no square root and are unaffected.

Two workarounds, both fine to ship with:

- Switch the Distance Function to **Euclidean Squared**. It needs no square root at all, and for a falloff the quadratic curve is often the better shape anyway. You will want to re-tune the constant you subtract, because the curve changes.
- Keep Euclidean and move the anchor a fraction off the sampling grid, for example a point of `(0.0004, 0, 0)` instead of the origin. The distance then never reaches exactly zero and the column disappears without any visible change to the shape.

The proper fix has to happen inside the noise library itself rather than in the plugin code around it.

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
