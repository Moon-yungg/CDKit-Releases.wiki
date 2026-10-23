# Getting started

This page takes you from the first start to your first change in the game: the setup, a project, a change and the
install. It takes about ten minutes.

## 1. The first-start setup

On its very first start CDKit asks you to accept its **license** (summarised in
[Installation and updates](Installation-and-Updates#install)). Click **I accept** to continue; **Decline and quit**
closes CDKit. You are asked only once. The full text is in `LICENSE.txt` in the CDKit folder and in **Help > About**.

Then CDKit opens the **Setup** tab with three short steps. Everything can be changed later in
**Settings** (**Ctrl+,**), and **Help > Run setup wizard again…** brings the setup back.

![Step 1 of the setup: language and appearance](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/setup.png)

1. **Language and appearance** – the language of the editor (11 languages), the theme (System, Dark, Light), the accent
   colour and the density (*Compact*, or *Comfortable* for more room). Every choice applies at once.
2. **Game folder** – CDKit shows the folder it found through Steam. Click **Apply** or choose another one with
   **Browse…**. No game installed yet? Click **Later**: projects, their files and texts and this wiki work without it.
3. **First project** – see the next step.

## 2. Create a project

A **project** is a folder that collects everything you change. When the game starts, the CDKit runtime builds your
project into an extra package the game loads on top of its data; the game's own files stay unchanged
([How mods work](How-Mods-Work)).

![Step 3 of the setup: the first project](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/setup-project.png)

You have three choices:

- **New project…** – an empty project. Enter a **mod name** (any name, e.g. `Ember Hollow`) and a **pack group** – the
  technical name of your mod in the game folder:
  - only lowercase letters `a-z`, digits `0-9` and `_`, at most 32 characters, not only digits,
  - not a name the game itself uses. Example: `ember_hollow`.

  Then choose an **empty folder** for it, for example `Documents\CDKit\Ember Hollow`.
- **Open project…** – a project folder you already have.
- **Create sample project…** – a small project made from the game data, with one item, one text and one quest, to look
  around. Nothing in the game changes until you install it. When it is ready, the setup lists what is inside with an
  **Open** button for each.

Next time, CDKit reopens your last project automatically, together with the tabs you had open.

## 3. The start page

**Start** (**Ctrl+1**) is your home base:

![The start page](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/start-page.png)

| Card | What it shows |
| --- | --- |
| **Project** | Your open project: mod group, version, author, how many game files it changes, whether it is installed – and **the next sensible step** as a button: *Save all* when something is unsaved, *Install current mod* when the project is not in the mod list yet, *Start the game* when it is installed. Below: **Mod & start screens…**, **Switch project…** and more under **…** |
| **Continue** | Reopens the tabs of your last session for this project |
| **Recent projects** | One click to switch; projects that no longer exist are grey and can be removed from the list |
| **Wizards and tools** | New character, new letter, quest designer, NPC manager, skill manager, world map, model and character import, Unreal import … |
| **Getting ready** | Game folder, game data, project, the World Builder plugin for play mode, the MCP server – each with the fix next to it when something is missing |
| **Sample project** | Create the sample project at any time |
| **Learn** | This wiki (one page per area), video tutorials and our Discord |

Untick *Show the start page when CDKit starts* in **Settings > Startup** to start in the world view instead.

## 4. Make a first change

**Rename an item:**

1. Press **Ctrl+6** (the **Data** area). The navigator shows **Items**.
2. Type a name into the search box, e.g. `bread`, and **double-click** the item. It opens in its own tab.
3. On **Name and text**, change the **Name**.
4. Press **Ctrl+S**. The `*` after the tab name disappears – the change is in your project.

**Or move something in the world:**

1. Press **Ctrl+3** (the **World** area) and type a place into **Go to place or x, z** at the top of the World tab, e.g.
   `Hernand`.
2. Click a building, drag one of the coloured arrows of the gizmo.
3. Press **Ctrl+S**.

More: [Items, shops and loot](Items-Shops-and-Loot), [World editor](World-Editor).

## 5. Put it into the game

1. **Close the game** if it is running. You need an **ASI loader** in the game's `bin64` folder once (for example
   Ultimate ASI Loader), see [Installing and testing](Building-and-Installing#what-you-need-once).
2. On the start page click **Install current mod** (or **Project > Install current mod**). Your project joins the mod
   list, and CDKit installs its runtime `cdkit.asi` into `bin64` if needed.
3. Start Crimson Desert. The first start after a change builds your mod (a CDKit loading screen shows the progress) –
   then your change is there.

From now on the project stays linked: save an edit and it is in the game at the next start. To switch the mod off:
**Project > Disable current mod**. Details, several mods and what happens after a game update:
[Building and installing](Building-and-Installing).

> Want to test without starting the whole game? **Game > Play here** (**F5**) starts the game with only the place you are
> editing – see [Play mode](Play-Mode-and-Live-Preview).

## What next?

- Learn your way around: [Editor overview](Editor-Overview) and [Keyboard shortcuts](Keyboard-Shortcuts)
- Build something in the world: [World editor](World-Editor), [Placing objects](Placing-Objects), [Terrain](Terrain)
- Add a character of your own: [New characters](New-Characters)
- Write a quest with your own NPC: [Your first quest](Your-First-Quest)
