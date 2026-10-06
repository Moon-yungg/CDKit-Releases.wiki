# Troubleshooting and FAQ

## CDKit cannot find the game

**File > Set game folder...** and choose the folder that contains `bin64\CrimsonDesert.exe` – usually
`...\steamapps\common\Crimson Desert`.

## "… is in use (is the game running?)" when installing

Close Crimson Desert completely (check the task manager) and click **Install** again. The game locks its files while it
runs.

## My changes are not in the game

1. Did you **save** them? Tabs with unsaved changes show a `*`; the quest designer shows *pending* changes.
2. Did you **install** the project after the last change? The start page shows *installed* / *not installed*; install
   again after every change.
3. Was there a **game update**? Then build and install again – see
   [Building and installing](Building-and-Installing#after-a-game-update).
4. Is another mod changing the same thing? The mod installed **last** wins.

## The game crashes or behaves strangely after installing my mod

1. Uninstall the mod (Project panel > **Uninstall**) and check that the game works again.
2. Undo your last changes step by step, or remove files from the project, until you find the cause.
3. Steam's **Verify integrity of game files** always restores the original game.

Please report the problem on [Discord](https://discord.gg/HfkShRJZU) with what you changed.

## How do I get rid of all mods?

Uninstall them in CDKit, or let Steam **Verify integrity of game files**.

## The 3D view is slow

Lower the settings in **View > Rendering**: **Visual quality** (Performance), **Anti-aliasing** (Off), **Shadows** off,
and switch off **Ground cover** (**V**). Zoomed far out, the world shows much more at once – zoom in.

## Play here is greyed out

The tooltip tells you why. Usually the **World Builder plugin** (`bin64\cdmodkit.asi`) is not installed, or no game
folder is set. See [Play mode](Play-Mode-and-Live-Preview).

## Unreal import: "no Unreal Engine installation found"

Install Unreal Engine with the Epic Games Launcher – at least the version the package was made for.

## Virtual drive: "Dokany runtime is not installed"

Install the Dokany 2.x driver – see [Virtual drive](Virtual-Drive).

## I want the old start behaviour back (last session restored)

Untick **Show the start page when CDKit starts** at the bottom of the start page.

## The window layout is messed up

**View > Reset panel layout**.

## CDKit crashed

Crash reports are written to `%LOCALAPPDATA%\CDKit\crashes`. Please send the newest one on
[Discord](https://discord.gg/HfkShRJZU) together with what you were doing. Your project folder contains everything you
saved; unsaved edits are lost, so save often or switch on **Editor > Auto save to project**.

## Where are my settings?

In `CDkit.json` next to `CDkit.exe`. Delete it to start with default settings.
