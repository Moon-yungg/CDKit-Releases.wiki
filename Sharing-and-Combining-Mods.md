# Sharing and combining mods

CDKit mods travel as one file. You **publish** your project as a package; other players **import** it in their mod
manager, combine it with other mods, and the game loads them all together. The game's own files stay unchanged: the
CDKit runtime (`bin64\cdkit.asi`) builds the enabled mods together when the game starts and shows them to the game.

> Press **F1** in the mod manager or the publish dialog to open this page.

> **Your players do not need CDKit.** Tell them to get the small **CDKit Runtime** download
> (`CDKit-Runtime-<version>.zip` on the [releases page](https://github.com/Moon-yungg/CDKit-Releases/releases/latest))
> and to put your `.cdpkg` into `bin64\CDKit\mods`; [Playing CDKit mods](Playing-CDKit-Mods) explains the rest.
> Name the CDKit version you published with ("needs CDKit Runtime 0.3.0 or newer").

## Publish your mod

1. Fill in your mod's **name, version, author and description** under **Project > Mod & start screens…**. Players see
   them in their mod manager; the **version** tells updates apart.
2. Optional: put a `README.md` and a `screenshots` folder (PNG, JPG or WEBP) into your project folder. Without a README,
   CDKit writes one from your mod's settings, with install instructions.
3. **Project > Publish mod…** – check the summary, add screenshots if you like, choose the folder, and click
   **Publish**.

You get two files (named after your pack group and version, e.g. `ember_hollow-1.2.cdpkg`):

| File | For |
| --- | --- |
| `ember_hollow-1.2.zip` | **mod sites** such as Nexus Mods: the package with the README and screenshots beside it |
| `ember_hollow-1.2.cdpkg` | sharing directly (Discord, a friend): the package alone |

Both carry the **game build** you made the mod for, so players see when their game is newer or older. The package holds
your project's sources, not a finished build: each player's CDKit builds it against *their* game, so patches (changed
table rows, texts, level objects) land on the game version they have.

## Import mods

**Project > Manage installed mods… > Import mod…** and pick a downloaded `.zip` or `.cdpkg`.

- CDKit checks the file completely before it keeps anything: a broken or tampered download, a ZIP with several or no
  packages, or unsafe paths are refused with a message.
- The mod is copied into CDKit's mod library, so you can delete the download afterwards.
- A new mod goes to the **end** of the list. A mod that is **already in the list** (same pack group) is **updated**
  where it stands: its place, its on/off switch and your conflict choices stay.
- **Other game build** next to a mod means it was made for another version of the game. It often still works; if not,
  wait for an update from its author.
- **Mod details** (the info button) shows the README, what the mod changes, who made it and for which game build.

## Combine mods: load order and conflicts

![Manage installed mods](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/mods-load-order.png)

- **The order is yours:** drag a mod up or down, or use the **Move up / Move down** buttons. The mod higher in the
  list wins where two mods change the same thing, unless you choose a different winner under **Check conflicts**.
  **Sort by name** puts the list back in name order.
- Switch mods **on or off**, or remove them from the list. You can also add your own project or a project folder.
- Every change to the list can be undone: **Undo / Redo** below the list, or **Ctrl+Z** / **Ctrl+Y**.
- **Check conflicts** lists what the mods change in common: the same file, the same table field or text, a removed
  object, the same new ID. Changes that do not collide are combined automatically – two mods changing *different* rows
  of one table both work. For a real clash, pick the **winner** in the list; your choice is kept, also when one of the
  mods is updated. Conflicts marked **Cannot be combined** (both mods take the same new ID or travel slot) stop the
  install until you switch one mod off. **Hide notes** hides the rows that are only information.
- **Test build** builds the list right now, exactly as the next game start would, but only as a test: nothing is
  installed and nothing in the game folder changes, so you can use it while the game runs. It shows the conflicts and
  every **warning** of the build. A warning that says *skipped* means a change of a mod does not fit the current game
  (for example after a game update, or a hand-written patch with a mistake) and will be missing in the game. Other
  warnings are notes, such as a patch applied to a newer version of a game file. Use it after adding mods or changing
  the order, before you start the game.
- **Load checks** run before every build (Test build, the build at game start, `cdkit-cli mods check`). They look at
  the combined tables for what the game refuses at "game data loading", which would quit the game during loading:
  faction nodes whose radii overlap, a schedule operation key two nodes share, an item copy that kept a gimmick only
  one item may use, an Ally relation only one side returns. Such a load order stops in seconds, before the long
  build, with the mod and the row named. Camp garrisons stacked on one faction node (only one of them ever spawns) and
  copies that kept another row's map name or card are shown as warnings. The last result is in
  `bin64\CDKit\runtime\load-checks.txt`; to build anyway, write `warn` into `bin64\CDKit\load_checks.txt`.

![Test build with warnings](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/mods-test-build.png)

## Install, update, uninstall

- **Install runtime and save mod list** (game closed) checks for blocking conflicts, saves the list and installs or
  updates the runtime. Switching a mod on or off, reordering and choosing winners are saved as you make them. The
  runtime builds the enabled mods at the next game start, with a
  [loading screen](Building-and-Installing#what-happens-at-game-start) while it works. You need an ASI loader in
  `bin64` (for example Ultimate ASI Loader) so the game loads `cdkit.asi`.
- **Without the editor:** a player can also drop a `.cdpkg` into `bin64\CDKit\mods` and start the game; it is added at
  the end of the list, switched on ([The mods folder](Building-and-Installing#the-mods-folder)).
- Each mod shows its **state**: *Installed*, *Not installed yet* (new, or an update waiting – the row shows the
  installed version), *Changed since the install* (a project you edited), *Disabled* or *Missing*. Above the list,
  CDKit says when the sources changed since the last build, which mods **leave the game at the next game start**, and
  when the **game changed** since the last build – in both cases the runtime builds again at the next start by itself.
- **Update a mod:** import the newer download, or click **Update from a newer package…** on its row, then restart the
  game.
- **Undo an update:** **Undo update** on the mod's row brings the previous version back (CDKit keeps the last three
  versions of each mod); clicking it again returns to the newer one. **Ctrl+Z** in the mod manager does the same. A
  project folder stays linked to its original location, so saved edits there apply at the next start without exporting
  a copy.
- **Uninstall one mod:** **Disable mod** on its row (or its switch), or **Remove from load order**; the files stay on
  disk. The next game start rebuilds the remaining mods. **Disable all mods** gives you the plain game at the next start.

## From the command line

```
cdkit-cli project publish D:\Mods\EmberHollow            the .cdpkg and the mod-site ZIP (--out <dir>, --no-zip)
cdkit-cli mods import D:\Downloads\ember_hollow-1.2.zip  import a mod (an update replaces its entry)
cdkit-cli mods list                                      the load order with each mod's state
cdkit-cli mods move 3 1                                  move the third mod to the top
cdkit-cli mods revert ember_hollow                       undo the last update of a mod
cdkit-cli mods conflicts                                 conflicts and who wins (mods choose to change it)
cdkit-cli mods check                                     the Test build without the editor (Command line)
cdkit-cli mods deploy                                    check conflicts and save the list (game closed)
cdkit-cli mods uninstall 2                               switch one mod off, keep the others
cdkit-cli mods sort                                      back to name order
```

More in [Command line](Command-Line). How the load order works inside: [How mods work](How-Mods-Work) and
[Building and installing](Building-and-Installing).

## Limits

- CDKit does not download from mod sites; download the ZIP yourself and import it.
- One mod per ZIP: a ZIP with several packages is refused – import each `.cdpkg` on its own.
- Packages published with README, screenshots or a game build need a CDKit version with this feature to open.
- The game-build check only warns; whether a mod still works after a game update depends on the mod.
