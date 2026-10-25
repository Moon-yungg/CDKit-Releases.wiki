# Placing objects and blueprints

## Finding something to place

Everything you can place – buildings, rocks, barrels, carts, furniture, trees – is a **prefab**. There are two ways to
browse them in the **World** area (**Ctrl+3**):

- **Prefab Browser** (navigator) – a tab with large pictures and categories; the chosen prefab's details (picture,
  name, category, game path) and its buttons stand on the right side of the same tab. Drag the dividers between the
  categories, the pictures and the details to change their widths (the picture in the details grows with them); the
  browser keeps the widths:

  ![The prefab browser](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/prefab-browser.png)

- **Prefabs** section of the navigator – the same prefabs as a compact list next to the 3D view, with the chips *All*,
  *Favorites* and *Recently used*.

In both:

- **Search** with any words of the in-game name, file name, folder or path – e.g. `wagon`, `cliff her`. The best hits
  come first.
- **Categories** on the left: Favorites, Recently used, all prefabs and trees by folder, native trees, your own imports
  and **CDKit blueprints**.
- The slider changes the picture size. **Ctrl/Shift+click** or a box dragged over the grid selects several.
- **Right-click** a picture: place, favourite, 3D preview, edit the prefab, generate collision, open the file, copy the
  game path.

### Items

The Prefab Browser's **Items** category lists every item of the game and of your project – letters, notes, recipes,
weapons, anything with an item entry – with its inventory icon, name and key. It has its own **Favorites** (the same
list as the star in **Data > Items**), **Recently used** and **Project items** (the items your project adds or changes).

- **Search** by in-game name, internal name or key (e.g. `ice spear`, `MagicBullet_Dark_IceSpear`, `1000482`).
- **Drag** an item into the 3D view to lay it on the ground or object where you drop it, the way the game places items,
  or select it and click **Place at the camera**. The **Items** layer is turned on so you can see it; save the world
  (**Ctrl+S**) to keep it.
- The details show the item's look in the world (the model the game draws where it lies) – **Open 3D preview** shows it
  in the Model panel. **Open item** (or a double-click) opens the item's tab in the Data area.
- A letter or item you create or rename appears here and in the search within a few seconds, no restart or refresh
  needed.

### Characters

The Prefab Browser's **Characters** category lists every character of the game and of your project – NPCs, monsters,
animals – with a picture of its look, name and key. It has its own **Favorites** (the same list as the star in the
**Characters** area), **Recently used** and **Project characters** (the NPCs your project adds or changes).

- **Search** by in-game name, internal name or key (e.g. `Rhett`, `NTM_Unique_Rhett_441`, `441`).
- **Drag** a character into the 3D view to make it spawn where you drop it, or select it and click **Place at the
  camera**. This needs an open project: the character gets a small scene of its own in your project (the same kind
  **Create NPC patrol** makes), walking a 10 m loop that starts at the spot – adjust the loop's points like any NPC
  route. The **Characters** layer is turned on so you see it standing there; save the world (**Ctrl+S**) to keep it,
  **Ctrl+Z** takes it back.
- **Open character** (or a double-click) opens the character – one of your NPCs as its NPC tab. **Open 3D preview**
  shows its look in the Model panel.
- An NPC you create or rename (**Project > New character**, the NPC manager) appears here and in the search within
  a few seconds.

## Placing

1. Fly to the spot in the World tab.
2. **Drag** the picture into the 3D view – the prefab itself appears under the cursor, standing on the ground or the
   object you point at, and follows the mouse; release to place it exactly there (one **Ctrl+Z** undoes it). Large
   prefabs show blue boxes for the parts still loading. **Esc** or leaving the view cancels. Or select it and click
   **Place at the camera**: it lands on the ground in the middle of the view.
3. Adjust it with the gizmo (**1** move, **2** rotate, **3** scale). **G** sets it onto the ground.
4. **Ctrl+S**.

The World line in the status bar says which level new objects go into (*New objects go into …*). Use **… > Focus on this area** to
keep everything in one level, or open a level in its own tab – whatever you place there lands in that level. Out in the
open country that is the smallest sub cell of the sector – see [Sector levels](World-Editor#sector-levels).

You can also drop a model file (`.fbx`, `.obj`, …) from Windows Explorer onto the view – CDKit
[imports it](Importing-Models) and places it.

## Replacing objects

Select one or more objects and choose **Edit > Replace with another item** (also in the right-click menu). Each one is
replaced by the prefab you pick, keeping position, rotation and size.

## Groups, locks and notes

In the inspector's **Object Properties**: **Group** selected objects (select the whole group with one click later),
**Lock** objects so clicks pass through them, and write a **note** on an object. These are stored in your project's
`editor` folder and saved at once.

## Blueprints: reusable groups of objects

A blueprint is a saved group of objects – a furnished camp, a market stall – that you can place again anywhere.

- **Save:** select the objects, then **Project > Save selection as CDKit blueprint...** (also in the right-click menu).
- **Place:** **Project > Place CDKit blueprint...**, or drag it from **Prefab Browser > CDKit blueprints** into the view
  (double-click places it too). Each object goes into the level that owns its spot.

Blueprints are files in the `blueprints` folder of your project – copy them to other projects or share them.

## Building your own prefabs

Right-click a prefab > **Edit (Item)** (or the same button in the details) opens its **Structure** tab: its parts as a tree beside a 3D view. You can
remove parts, duplicate a branch, add a child prefab (drag one in from the Prefabs section), add a `.pam` or `.pac` model
as a part, and combine several prefabs into a new **assembled prefab**. Every change is saved into the project at once.
**Generate collision** builds what makes an object solid – see [Game files](Game-Files#models-collision-and-the-model-editor).

## Importing from the World Builder

Built something with the in-game **World Builder** plugin? **Project > Import from World Builder...**:

- **`.cdproj`** (World Builder projects): the objects are placed where you built them.
- **`.cdgroup`** (World Builder blueprints): become CDKit blueprints.

Not taken over: NPCs and terrain changes. A report lists what was skipped.
