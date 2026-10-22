# Play mode and live preview

Testing a saved change normally means: enable the project, start the game, load a save, travel there. Play mode and live preview
make this much faster.

Both need the **World Builder plugin** (`cdmodkit.asi` in the game's `bin64` folder). The start page shows under
**Getting ready** whether the runtime plugin is installed.

## Play mode ("Play here")

Starts Crimson Desert with **only the scene you are editing**, your project already installed, and you standing where
the editor camera looks.

![The Play panel](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/play.png)

1. Open what you want to test: the World tab, a single level, or a prefab – and point the camera at the spot.
2. **Game > Play here** (**F5**), or **Play** in the World area's navigator. The **Play** panel opens beside the
   inspector and shows exactly what will happen: the scene (e.g. *World map: 9 sectors around sector -42, -16*), where you
   spawn, and every level that will be loaded.
3. Check the options:
   - **Enable project … for playing** – on by default when your project changes something; it lists how many files.
   - **Disable the project after play mode** – disables its source once the game closes.
   - **Only these sectors** – the rest of the world stays empty (faster, and nothing else gets in the way).
   - **World Builder HTTP port** – *Auto* reads it from the plugin's settings.
4. Click **Play here**. CDKit asks first, registers the saved project folder, updates its runtime if needed, and starts the game through Steam. The game-start runtime builds the enabled sources against the currently installed game and other mounted mod groups.

While in play mode, other places, NPCs and animals are not loaded and **saving the game is blocked**, so your normal
saves are safe. It does not work while the game is already running (the packages are locked).

**Leave play mode:** **Stop play mode** in the panel or **Game > Stop play mode**, or **Ctrl+Shift+End** in the game.

> Your project stays enabled after play mode unless you ticked **Disable the project after play mode**. You can also disable it in **Manage installed mods**, then restart the game.

## Live preview

With **Live preview** switched on in the World tab's toolbar (or *Mirror placed objects into the game* in the Play
panel), the objects you place in this session **appear in the running game immediately** and follow when you move,
delete or undo them.

Requirements: the game is running with the World Builder plugin, its **HTTP API** is enabled (World Builder settings),
and a save game is loaded.

- **Camera to game** – puts the game's free camera at your editor view.
- **To the player** – moves the editor view to where your character stands.

Limits: live preview is only a preview – nothing is saved in the game; your objects become permanent when you
[install the project](Building-and-Installing). The game's own objects cannot be moved live.

## Jump to where you are in the game

**Game > Open the player's scene** names the area, sector or level your character is in and flies the World tab there.
This needs the running game with the plugin's HTTP API.

## Other items in the Game menu

**Start game**, **End game** (asks first), **Open game folder**, **Open Bin64 folder**.
