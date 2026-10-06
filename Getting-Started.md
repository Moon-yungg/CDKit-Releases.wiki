# Getting started

This page walks you through your first mod: create a project, change something, and see it in the game.

## 1. Start CDKit and create a project

When CDKit starts for the first time it asks for a **project**. A project is a folder that collects everything you
change. CDKit never changes the game's own files; instead, it builds your project into an extra package that the game
loads on top of its own data.

In the **Choose a project** window:

1. Click **New project...**
2. Pick an **empty folder** (or create a new one) for the project, for example `Documents\CDKit\MyFirstMod`.
3. Enter a **mod name** – any name you like, e.g. `My First Mod`.
4. Enter a **pack group name**. This is the technical name of your mod inside the game folder:
   - only lowercase letters `a-z`, digits `0-9` and `_`, at most 32 characters,
   - not only digits, and not a name the game itself uses.
   - Example: `myfirstmod`

Next time, CDKit reopens your last project automatically. Other projects are listed under **Recent projects**.

> Without a project CDKit cannot save anything, so it always asks for one. **Quit** closes CDKit instead.

## 2. The start page

After the game data has loaded (a few seconds) you land on the **start page**:

![The start page](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/start-page.png)

| Area | What it shows |
| --- | --- |
| **Project** | Your open project: name, how many game files it changes, whether it is installed. Buttons to **Install into game...**, **Build**, open its folder, edit its details or switch to another project. |
| **Continue** | **Resume last session** reopens what you were working on last time. Below it: your recent projects. |
| **Wizards and tools** | One click to the most common tasks: new character, new letter, quest designer, NPC manager, imports and more. |
| **Learn and community** | This wiki, video tutorials and our Discord. |
| **Environment** | Whether the game folder was found, the game data is loaded, the World Builder plugin is installed (needed for play mode), and the AI interface port. |
| **Top right** | Your CDKit version and update status. |

You can always come back with **Help > Start page** or the **Start** tab.

## 3. Make a first change

A simple first change: rename an item.

1. Click **Items** in the workspace bar at the top (or press **Ctrl+Alt+2**).
2. Type a name into the search box, e.g. `bread`, and select the item.
3. Click **Visual editor…**, go to **Name and text** and change the name.
4. Click **Save item changes**. The change is now stored in your project.

Or move something in the world: open the [World editor](World-Editor) with **Ctrl+M**, click an object, press **1**
for the move tool, drag one of the arrows, then click **Save to project** (**Ctrl+S**).

## 4. Put it into the game

1. **Close the game** if it is running.
2. On the start page (or in the Project panel) click **Install into game...** and confirm.
3. Start Crimson Desert – your change is there.

To remove your mod again, click **Uninstall** in the [Project panel](Building-and-Installing). Details, and what to do
after a game update: [Building and installing](Building-and-Installing).

## What next?

- Learn your way around: [The editor at a glance](Editor-Overview)
- Build something in the world: [World editor](World-Editor), [Placing objects](Placing-Objects), [Terrain](Terrain)
- Test without restarting the whole game: [Play mode and live preview](Play-Mode-and-Live-Preview)
- Add a character of your own: [New characters](New-Characters)
- Write a quest: [Quest designer](Quest-Designer)
