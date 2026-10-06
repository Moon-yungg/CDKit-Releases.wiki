# Building and installing your mod

![The Project workspace](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/project.png)

## How a mod gets into the game

The game reads its data from packages listed in a small index file. Your mod becomes **one more package** that is put
at the top of that list, so the game uses your version of a file instead of its own. The original packages are never
changed. Removing the mod just takes the entry out of the list again.

## The Project workspace

Open it with **Project** in the workspace bar (**Ctrl+2**). It shows:

- a status line: how many files the project contains, changes and adds, whether it is built and whether it is installed,
- the **files** of your project as a folder tree (double-click opens one),
- the buttons below.

| Button | What it does |
| --- | --- |
| **New...** / **Open...** / **Close project** | Create, open or close a project |
| **Build** (**Ctrl+B**) | Packs the project into a mod package inside the project folder. Shows a preview of what is added, replaced and generated first. |
| **Install** | Builds and installs the mod into the game |
| **Uninstall** | Removes the mod from the game |
| **Project settings...** | Name, author, version and description of your mod |
| **Show folder** | Opens the project folder in Explorer |
| **New file...** / **Add external files...** / **New folder...** | Manage files of the project by hand |

The same actions are in the **Project** menu (**Install into game...**, **Uninstall from game...**).

## Install

1. **Close Crimson Desert.** The game locks its packages while it runs; CDKit refuses to install instead of leaving a
   half-installed mod.
2. Click **Install** (or **Install into game...** on the start page) and confirm.
3. Start the game.

CDKit keeps a backup of the game's package list in `%LOCALAPPDATA%\CDKit\backups` every time.

**Building can take a while the first time** you change terrain or levels: CDKit then also regenerates the navigation
data for characters and updates the world map. Later builds reuse that work.

## Uninstall

Click **Uninstall** in the Project panel (game closed). The game is exactly as before.

Steam's **Verify integrity of game files** also removes all mods at once and restores the original state.

## After a game update

Steam replaces the game's package list during an update, so your mod is no longer active afterwards. Open your project,
**Build** and **Install** again. Your changes are stored as *changes* where possible (not as copies of whole files), so
they usually carry over to the new game version without any work.

## Sharing your mod

Your project folder is your mod. To share it:

- **Share the project folder** (without the `build` subfolder). Others open it in CDKit and click **Install**. This is
  the best way: CDKit rebuilds it for the player's game version.
- Or share the built package from `build\<group name>\` for players who install mods by hand.

## Several mods at once

You can install several projects. The one installed last has the highest priority when two mods change the same file.

## Removing files from your project

Right-click a file in the project tree: **Remove file** (or **Remove N selected files**). For an imported character,
**Remove character …** removes all of its files at once.
