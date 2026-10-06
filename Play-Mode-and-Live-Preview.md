# Play mode and live preview

Testing a change normally means: build, install, start the game, load a save, travel there. Play mode and live preview
make this much faster.

Both need the **World Builder plugin** (`cdmodkit.asi` in the game's `bin64` folder). The start page shows under
**Environment** whether it is installed. Without it, the menu items are greyed out and the tooltip tells you why.

## Play mode ("Play here")

Starts Crimson Desert with **only the scene you have open** in CDKit, and your project already installed. You spawn at
the spot the editor camera looks at.

1. Open what you want to test: the [world](World-Editor), a single place, or a prefab.
2. **Game > Play here** (**F5**).
3. If you have unsaved edits, choose **Save and play** or **Play without them**.
4. Check the settings in the dialog and click **Play**:
   - **Install project … before playing** – on by default when your project changes something.
   - **Uninstall the project after play mode** – removes the mod again afterwards.
   - **Also load the levels drawn around it for orientation**.
5. The game starts with just that scene. If it is already running, CDKit offers to quit and restart it.

While in play mode, other places, NPCs and animals are not loaded and **saving the game is blocked**, so your normal save
games are safe.

**Leave play mode:** **Game > Stop play mode**, or **Ctrl+Shift+End** in the game.

> Your mod **stays installed** after play mode unless you ticked *Uninstall the project after play mode*. Uninstall it
> in the [Project panel](Building-and-Installing) when you want the original game back.

## Live preview

With **Live** switched on in the World tab, the objects you place or duplicate **appear in the running game
immediately**. Moving, rotating, scaling and deleting them follows when you release the mouse. Switching Live off
removes them from the game again.

Requirements: the game is running with the World Builder plugin, its **HTTP API** is enabled (World Builder settings),
and a save game is loaded.

Two more buttons appear while Live is on:

- **Camera to game** – moves the game's free camera to your editor view.
- **To the player** – moves the editor view to where your character stands.

Limits: live preview is only a preview. Nothing is saved in the game; your objects become permanent only when you
[install the project](Building-and-Installing). The game's own objects cannot be moved live, trees are not mirrored, and
uneven scaling is averaged.

## Jump to where you are in the game

**Game > Open the player's scene** opens the World tab exactly where your character currently stands. This also needs
the running game with the plugin's HTTP API.

## Port settings

The plugin's HTTP API uses port 8765 by default. If you changed it in the World Builder, set the same port in the
**Play here** dialog under **World Builder HTTP port** (Auto reads it from the plugin's settings).

## Other items in the Game menu

**Start game**, **End game**, **Open game folder**, **Open Bin64 folder**.
