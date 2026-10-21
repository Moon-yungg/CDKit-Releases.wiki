# Building and installing your mod

## How a mod gets into the game

The game reads its data from packages listed in a small index file (`meta\0.papgt`). Your mod becomes **one more
package** at the top of that list, so the game uses your version of a file instead of its own. With the **load order**
(the default) CDKit builds your enabled mods together into one package in its own folder, and the `cdkit.asi` runtime
in `bin64` shows it to the game at start – no game file is changed. More: [How mods work](How-Mods-Work).

## The Build section

**Project** area (**Ctrl+7**) > **Build**:

![The Build section](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/build.png)

Three lines tell you where you are – *Everything is saved into the project*, whether the project needs a build, and
whether its package is *Installed*, *Not installed*, or *out of date* in the game – and the buttons below do the next step:

| Button | What it does |
| --- | --- |
| **Build...** (**Ctrl+Shift+B**) | Packs the project into a mod package in the project's `build` folder. This does not install it. |
| **Install into the game...** | Rebuilds from the saved project, installs the package, then reads the installed files and mount index back to verify them |
| **Uninstall from the game...** | Removes it from the game again |
| **Mod & start screens...** | Your mod's details and start screens ([more](Projects-and-Version-Control#mod--start-screens)) |

The same commands are in the **Project** menu, and the start page always shows the next one as its main button. Running
builds and installs show their progress in the status bar, with **Cancel**.

## Build

**Build...** first shows a preview:

![The build preview](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/build-dialog.png)

- the **pack group** and the **output directory**,
- what the build **adds** (new files) and **replaces** (game files your project changes) – untick a file to leave it out
  of this build,
- whether the package is current, not installed, or mounted but out of date.

Besides your files, the build creates what the game needs to see them: it updates the **world map** and the
**navigation** for changed terrain and levels, adds your new prefabs to the **prefab index**, the action charts of your
characters' own animations, and your start screens. The first build after terrain or level changes can take up to a
minute; later builds reuse that work.

Warnings – a texture of the wrong size, a dialogue line without its string entry, a row whose key the game now uses –
appear in **Problems** (**Ctrl+J**) with a link to the cause.

## Install (load order)

1. **Close Crimson Desert.**
2. **Project > Install current mod**: your project goes to the top of the load order and the load order is installed –
   CDKit builds all enabled mods together into `bin64\CDKit` beside `cdkit.asi`, and installs or updates `cdkit.asi` in
   `bin64`. You need an ASI loader in `bin64` (for example Ultimate ASI Loader) so the game loads `cdkit.asi`.
3. Start the game.

**Project > Manage installed mods** shows the load order:

![Manage installed mods](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/mods-load-order.png)

- Drag entries (or move them up and down; higher wins), switch them on or off, remove them, **Import mod…** a shared
  `.cdpkg` or mod-site ZIP, and add the current project or another project folder. Each mod shows its version and
  whether it is installed; Undo / Redo (Ctrl+Z / Ctrl+Y) take back changes to the list. Details:
  [Sharing and combining mods](Sharing-and-Combining-Mods).
- **Check conflicts** lists where mods change the same thing: the kind (same file, same field, removed object, same new
  ID …), the file, the change and who **wins**. Pick another winner in the list where CDKit offers a choice. Conflicts
  marked *Cannot be combined* stop the install until you change or disable one of the mods.
- **Install load order** builds and installs the list as shown; **Uninstall this mod** takes one mod out and installs
  the rest again; **Uninstall mods** takes all of them out (the game then reads only its own files).

The same from the command line: `cdkit-cli mods add|move|enable|disable|conflicts|choose|deploy|undeploy`
([Command line](Command-Line)).

## Game-native install

The earlier install into the game folder is under **Project > Game-native package tools**:

1. **Close Crimson Desert.** The game locks its packages while it runs; CDKit refuses to install instead of leaving a
   half-installed mod.
2. **Install into the game...** – CDKit lists what it will write into the game folder and asks. Confirm.
3. Start the game.

CDKit keeps a backup of the game's package list in `%LOCALAPPDATA%\CDKit\backups` every time. It reports success only
after checking that the new group is first in `meta\0.papgt` and that its installed `.pamt` and `.paz` files match the
build. If the readback fails, CDKit removes the project group and reports the error.

## Uninstall

**Uninstall from the game...** (game closed). The game is exactly as before. Steam's **Verify integrity of game files**
also removes all mods at once.

## After a game update

Steam replaces the game's package list during an update, so your mod is no longer active afterwards. When CDKit starts
it notices this and offers **Reinstall mods** or **Remove mods** (see [How mods work](How-Mods-Work#after-a-game-update)):
a project that changes a sector root level needs one of them before the game loads all of its files again. To bring in
your changes for the new game version, open your project, **Build** and **Install** again. Your changes are stored as *changes* where possible, not as copies of whole files, so
they carry over to the new game version in almost all cases. If the update took a key one of your new rows used, the
build leaves that row out and warns you.

The **Game updated** notice in the status bar opens a check of the new game version and lists which of your projects
use game files the update changed, see [Game updates](Game-Updates).

## Sharing your mod

- **Best: publish it.** **Project > Publish mod…** writes a `.cdpkg` with your README, screenshots and the game build,
  plus a ZIP for mod sites; players import either in **Manage installed mods > Import mod…**
  ([Sharing and combining mods](Sharing-and-Combining-Mods)).
- **Share the project.** **Project > Export .cdpkg…** writes one file with your project's sources. Others open it
  with **Project > Open .cdpkg…**, then click **Build** and **Install** – CDKit rebuilds it for *their* game version.
  (Sharing the project folder without its `build` folder works the same way.)
- **For players without CDKit:** share the built package from `build\<group>\` (`0.pamt` and `0.paz`); they need a way to
  register it in the game's package list, e.g. `cdkit-cli install <group>`.

## Several mods at once

Put them all in the load order. Changes to different parts of the same file (different rows of one table, different
objects of one level) are combined; where two mods change the same thing, the higher entry wins unless you pick another
winner under **Check conflicts**. (With the game-native install, the project installed **last** wins whole files.)
