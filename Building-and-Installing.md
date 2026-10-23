# Installing and testing your mod

CDKit does not write your mod into the game's pack files. The **CDKit runtime** (`cdkit.asi` in the game's `bin64`
folder) builds every enabled mod when the game starts and shows the result to the game. The game's own files stay
unchanged.

## What you need once

- An **ASI loader** in the game's `bin64` folder, for example *Ultimate ASI Loader* (as `winmm.dll` or `dinput8.dll`).
  CDKit does not install one; without it the game never loads `cdkit.asi`.
- The **CDKit runtime** itself. CDKit installs `cdkit.asi` into `bin64` when it knows the game folder; **Project >
  Manage installed mods…** shows *CDKit runtime: Installed* and offers **Install/update CDKit runtime** otherwise.

## Install your project

1. Save your project (**Ctrl+Shift+S**) and close Crimson Desert.
2. **Project > Install current mod** (also on the start page and in the **Project** area > **Mods**). It adds your
   project folder to the mod list (at the end when it is new) and saves the list.
3. Start the game. The runtime builds the enabled mods from their saved sources against your game version.

Your project folder stays **linked**: save an edit there and it is in the game at the next start – there is no separate
build or install step to repeat. **Project > Disable current mod** switches it off again for the next start.

## The mods folder

Everything the runtime uses lives in `bin64\CDKit` beside `cdkit.asi`:

| Path | What |
| --- | --- |
| `bin64\CDKit\mods\` | the mods: one `.cdpkg` file or one project folder each |
| `bin64\CDKit\loadorder.txt` | the order, which mods are on, and your conflict choices |
| `bin64\CDKit\runtime\cdkit-redirect.log` | what the runtime did at the last start (sources found, build, errors) |

You do not need the editor to add a mod: drop a `.cdpkg` (or an exported project folder, **Project > Export project
folder…**) into `bin64\CDKit\mods` and start the game. A new mod goes to the end of the list, switched on. Folders whose
name starts with a dot (such as `.previous`, the kept versions for **Undo update**) are never loaded.

## Manage several mods

**Project > Manage installed mods…** lists all mods in their **load order**: the mod higher in the list wins where two
mods change the same thing. Drag a row by its number or use **Move up** / **Move down** to change the order; **Sort by
name** puts it back in name order. Switch mods on or off, remove them from the list (their files stay), import a
`.cdpkg` or a mod-site ZIP, add the current project or another project folder, and check conflicts. Every change can be
undone (**Ctrl+Z** / **Ctrl+Y** or the arrows below the list). **Install runtime and save mod list** checks for blocking
conflicts, saves the list and updates the runtime. Details: [Sharing and combining mods](Sharing-and-Combining-Mods).

Disabling every mod (**Disable all mods**) gives you the plain game at the next start. The game's original packages and
your saves are never replaced.

## What happens at game start

The runtime rebuilds only when something changed: a mod's saved content, the load order, your conflict choices, or the
game's own packages (a game update, or another mod manager's groups such as `dmmma`). Otherwise it starts from the
cache in about two seconds.

![The runtime's loading screen while it builds the mods](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/asi-loading-building.png)

While it builds, a **loading screen** of its own appears before the game window: the current step (reading the game's
indexes, merging mods, building tables, texts and files, generating world data and navigation, packing), a progress
bar with percent, the time so far and the time left, each mod of the list with its state, and the build's warnings.
When it is done it says *Ready – starting the game* and closes, and the game window opens. The first start after
terrain or level edits takes longer (about a minute and a half in a large test); later starts with the cache show no
loading screen at all. The loading screen never takes the keyboard focus, follows the Windows language, and cannot
stop a running build.

If the build fails, the loading screen says so, names the log and offers **Open log** and **Continue without mods**;
after 10 seconds the game starts without mods by itself. Your mods are not changed – fix the cause and start again.

Generated files (navigation, world map, prefab and level indexes, gimmick charts, animations, start screens) are made
once over all enabled mods together. Groups installed by other mod managers stay mounted; where they change the same
file as a CDKit mod, the CDKit mod wins.

CDKit notices changes to game files by their size and modification time (the whole `bin64` folder is left out, so the
runtime's own files and logs never cause a rebuild). A file whose content changes while both stay the same is not
noticed.

## Testing

- For a quick look at one place, use [Play mode](Play-Mode-and-Live-Preview) (**F5**).
- Otherwise start the game, load a save and visit the changed area.
- A mod being switched on does not by itself mean the last build succeeded: if something is missing, read
  `bin64\CDKit\runtime\cdkit-redirect.log` and the **Problems** panel.

## After a game update

Nothing to do in most cases: at the next start the runtime sees the changed game packages and builds your mods again,
so your patches (table rows, texts, level objects) land on the new game files. Whether CDKit still reads the new
version correctly and which of your projects use files the update changed is a separate check:
[Game updates](Game-Updates).

## Share your mod

Use **Project > Publish mod…** for a `.cdpkg` and a mod-site ZIP, or **Project > Export project folder…** for a portable
project folder. Each player's runtime builds it against their own game version. See
[Sharing and combining mods](Sharing-and-Combining-Mods).

> Older CDKit versions had a **Build** / **Install into the game** step that wrote a pack group into the game folder.
> That is gone: the command line still has `cdkit-cli project build` as an export tool ([Command line](Command-Line)).
