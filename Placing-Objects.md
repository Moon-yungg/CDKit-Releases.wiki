# Placing objects and blueprints

## The prefab browser

Everything you can place – buildings, rocks, barrels, furniture, trees – is a **prefab**. In the **World** workspace,
the **Prefab Browser** panel shows them as pictures.

![The prefab browser](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/prefab-browser.png)

- **Categories** on the left: Favourites, Recently used, All prefabs and trees, Prefabs, Trees, your own imports
  (**Project imports**) and **CDKit blueprints**.
- **Search** with words of the name or folder, e.g. `cliff her` or `barrel`.
- The **Preview size** slider makes the pictures bigger or smaller.

## Placing

1. Open the [World editor](World-Editor) (**Ctrl+M**) and fly to the spot.
2. Find the object in the prefab browser.
3. **Drag** the picture into the 3D view. A preview follows the ground; release the mouse to place it.
   Or select it and click **Place at the camera** – it lands where the view is looking.
4. Adjust it with **1** (move), **2** (rotate), **3** (scale). **G** sets it onto the ground.
5. **Save to project** (**Ctrl+S**).

The bar at the top of the World tab tells you which place a new object belongs to (*New objects go into …*).

**Right-click a picture** for more: add it to your favourites, open a 3D preview, edit the prefab, copy its game path.
**Double-click** opens the 3D preview.

You can also drop a model file (`.fbx`, `.obj`, …) straight from Windows Explorer onto the 3D view – CDKit then
[imports it](Importing-Models) and places it there.

## Replacing objects

Select one or more objects and click **Replace prefab** in the World tab. Each is replaced by the prefab you choose,
keeping its position, rotation and size.

## Blueprints: reusable groups of objects

A blueprint is a saved group of objects – for example a furnished camp – that you can place again anywhere.

- **Save:** select the objects, then **Project > Save selection as CDKit blueprint...**
- **Place:** **Project > Place CDKit blueprint...**, or drag it from **Prefab Browser > CDKit blueprints** into the
  view (double-click places it too).

Blueprints are stored in the `blueprints` folder of your project, so you can copy them to other projects or share them.

## Importing from the World Builder

If you built something with the in-game **World Builder** plugin, bring it into CDKit with
**Project > Import from World Builder...**:

- **`.cdproj`** (World Builder projects): the objects are placed where you built them.
- **`.cdgroup`** (World Builder blueprints): become CDKit blueprints in the prefab browser.

Not taken over: NPCs, terrain changes, notes and group names. A report after the import lists what was skipped.
