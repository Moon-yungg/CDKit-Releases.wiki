# World editor

The world editor shows the open world in 3D – streamed as the game shows it – and lets you edit it right where things
are.

![The world editor in Hernand](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-view.png)

## Opening the world

Press **Ctrl+3** for the **World** area. The navigator has:

- **World** – the 3D world in a tab called *World* (always one).
- **World map** – the game's 2D map (**Ctrl+M**).
- **Prefab Browser** – large pictures of everything you can place ([Placing objects](Placing-Objects)).
- **Play** – [play mode and live preview](Play-Mode-and-Live-Preview).
- Sections **Game levels**, **Outliner**, **Prefabs**, [**Spawns**](Spawns), [**Travel points**](Travel-Points),
  [**Gimmick charts**](Gimmick-Charts) and [**Weather**](Weather) (sections that do not fit are under the **⌄** menu).

**Game levels** lists every place of the game, grouped (areas and places, gameplay layers, terrain / caves / dungeons,
roads, triggers / regions / sea, world sectors, levels nothing else loads). **Double-click** a level to open just that
level in its own tab – with its sub-levels, its terrain and nothing else. Double-click a name plate of a neighbouring
level in that tab to open it too.

## Finding a place

- Type a place or coordinates (`x, z`) into **Go to place or x, z** at the top of the World tab, or use the quick search
  with `@`: **Ctrl+P**, `@hernand`.
- **Camera bookmarks** (the star) remember a view; pick one from the same menu later.
- The line in the status bar at the bottom always says (while the World tab is in front) where you look, where new objects go, which level the selection is
  in and how many levels are shown and changed.
- On the **World map** right-click > **Show in the world** to jump the 3D view there.

![The 2D world map](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-map.png)

## Moving the camera

| Action | How |
| --- | --- |
| Look around | Hold the **right mouse button** and move the mouse |
| Fly | **W A S D** while holding the right button, **E** up, **Q** down (**Shift** faster, **Ctrl** slower) |
| Fly speed | Mouse wheel **while holding the right button** |
| Zoom | Mouse wheel (towards the point under the mouse) |
| Orbit | **Alt** + left drag |
| Pan | Middle mouse button drag |
| Frame the selection | **F** |
| Walk on foot | Right-click an empty spot > **Walk from here** (Space jumps, Esc leaves; *Ignore collision* in the same menu lets you walk through walls) |
| Only the view | **F11** focus mode |

## Selecting

- **Click** an object to select it; **Ctrl+click** adds or removes. **Drag** in empty space for a selection rectangle.
- **Esc** clears the selection, **Ctrl+A** selects everything visible.
- The **Outliner** (navigator) lists the objects of the selection's level with pictures – click to select, double-click
  to fly there. The globe button switches it to every level the world view shows. Star objects as favourites.
- **Locked** objects let clicks through – unlock them in the Outliner's context menu.

## Moving, rotating, scaling

Selected objects get a **gizmo**: arrows move along an axis, rings rotate, the cubes scale, the yellow square moves over
the ground. **1**, **2**, **3** show only arrows, rings or cubes; **Shift** while dragging moves vertically.

| Key | Action |
| --- | --- |
| **Ctrl+D** | Duplicate |
| **Delete** | Delete |
| **G** | Put onto the terrain |
| **Ctrl+C** / **Ctrl+V** | Copy / paste |

**Exact values:** the inspector's **Properties** shows position, rotation and scale as numbers – type new values there.
**Object Properties** moves, rotates and scales a whole selection around its centre, groups objects, locks them and
keeps notes.

**Tools > Gizmo** (button in the World tab) switches single axes off and sets **Snap** with a grid (m) and angle (°).

More in the **Edit** menu and the **right-click menu** of the view:

- **Array copy…** / **Mirror copy…** – copies in a row, a grid, a circle or mirrored, as one undo step.
- **Replace with another item** – every selected object becomes another prefab, same place and size.
- **Snap to surface** – onto the first surface below (other objects or terrain); **Align to terrain** – tilts objects to
  the slope.

Moving an object far out of its level moves it into the level that owns the new spot, as one undo step.

### Sector levels

The open country is made of **sector levels** (`sector_X_Z`, 256 m squares), many of them split into smaller **sub
cells**. You can change both:

- New, pasted and moved objects go into the **smallest sub cell** of the sector at that spot, or into the sector level
  where it has no sub cell (the World line in the status bar names the level).
- Objects that belong to a sector level itself (cliffs, rocks, big trees and many more) are edited in place. Dragged far
  away they move into the level of their new spot, like any other object.
- A changed sector level must belong to one mod only: when installing, CDKit hides the game's own copy so the game does
  not load the level twice. If another installed mod changes the same sector level, **Problems** lists it under *Sector
  levels* and installing is refused until that mod is uninstalled.

## The World tab's toolbar

| Button | What it does |
| --- | --- |
| **Go to place or x, z** | Search places or jump to coordinates |
| **Camera bookmarks** | Save and recall views |
| **Phase** | Shows places in another state of the story (e.g. before or after a quest); *Back to the default everywhere* |
| **Tools** | Gizmo, [Terraforming, Texture painting, Vegetation](Terrain), NPC routes, Roads |
| **Layers** | What the view draws (below) |
| **Focus mode** | The view alone (**F11**) |
| **…** | **Focus on this area** (only the level of the selection can be clicked; everything around it is shown as grey ghosts – the button stays highlighted while a focus is on), **New area…** (a place or an interior of your own around the centre of the view – see [Level areas](#level-areas)), **Live preview** (the running game's camera – [Live preview](Play-Mode-and-Live-Preview#live-preview)) |

The **work modes** sit in the view's top right corner (below), and the line saying where you look is in the status
bar at the bottom.

## Work modes

The box in the view's top right corner sets the view up for what you are working on: **Everything**, **Terrain**,
**Buildings and objects**, **Characters**, **Technical** (also **Alt+1** … **Alt+5** in the view). Each mode switches
the layers that matter for it and dims everything else – drawn grey and darker, but still there for orientation – and
opens what fits it:

| Mode | Brings forward | Dimmed or hidden | Opens |
| --- | --- | --- | --- |
| **Everything** | the layers as you set them | nothing | – |
| **Terrain** | the ground, its plants and far trees | buildings and objects dimmed; characters and items hidden | **Tools > Terraforming**, its brush on *Select objects* (pick a brush to start) |
| **Buildings and objects** | buildings, objects, items, level outlines | the ground dimmed; characters hidden | **Tools > Gizmo**, the Prefab Browser's prefabs |
| **Characters** | NPCs, monsters and animals | the world dimmed behind them | the Prefab Browser's **Characters** |
| **Technical** | navigation, roads, spawn points, level outlines | the world dimmed | – |

A mode never closes anything you opened, and never switches on a tool that would change something with your next
click (the road and route tools stay where you put them).

Sky, shadows, textures, parallax and wind stay as you set them. If you switch a layer yourself afterwards, the mode
stays, its button gets a dashed edge and its name says *adjusted*; clicking it again sets its layers once more.
Dimming costs no frame rate.

![The Characters mode at the Hernand market](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/characters-emphasis.png)

**Characters** shows its options right under the mode buttons (fold them away with the arrow; also **Layers >
Characters: time of day, variants…**):

- **Time of day** – NPCs with a daily routine stand where they are at that hour (half-hour steps). Slide it to see a
  market fill in the morning and empty in the evening.
- **Normal game** / **All variants** – *Normal game* shows what a player meets in an ordinary playthrough: shopkeepers
  and daily routines, and a named NPC only at one place. *All variants* adds, as see-through ghosts, the people of quest
  and story scenes (who appear only while their quest plays) and the other places of named NPCs.
- **Shops, Daily routines, Quest scenes, Animals and enemies, Project** – which kinds are drawn.

Click a character to see its spawn entry in [Spawns](Spawns): whether the normal game shows it, and where else the same
character stands (click one of those places to fly there).

## Layers

**Layers** switches what is drawn, grouped into World, Life, Technical and Rendering; most layers also have a key:

| Layer | Key | Shows |
| --- | --- | --- |
| Terrain | T | the ground |
| Objects / Distant objects / Sky / Shadows / Parallax | | the world itself |
| Items | | items lying in the world (letters, recipes, notes, books) as the game shows them – the level has no model of its own for them. On by default; placing an item (a letter's **Place at the camera**, or an entry of the **Letters** or **Items** list dragged into the view) turns it on again |
| Characters | | NPCs, monsters and animals where they spawn, drawn as their models standing at rest: the people a town's routines and scenes put there, shopkeepers at their counters, the animals and monsters of the spawn markers, and the characters your project places. No level places characters, so the editor draws them from the spawn data. By default you see the normal game at noon: shopkeepers and daily routines, a named NPC only once; quest scenes and a named NPC's other places are *variants*. The Characters mode sets the time of day and shows the variants – see [Work modes](#work-modes). Only the area right around the camera (about 750 m) shows them. On by default; click one to see its spawn entry in [Spawns](Spawns) |
| Spawns | | spawn markers coloured by kind, placed NPCs, faction nodes, patrols – see [Spawns](Spawns) |
| Roads | | the road graph |
| Collision | K | what is solid |
| Nav voxels | N | where characters can walk |
| Levels | B | the outlines of the nearest level areas on the ground, coloured by group; an interior's or dungeon's box drawn whole – see [Level areas](#level-areas) |
| Level groups | | which groups the Levels layer outlines (by default cells, places, dungeons, interiors and DLC) |
| What would the game load here? | | the levels the game would load with the player at the centre of the view (green) and those it shows only as a far shell (grey) |
| Surroundings | L | in a level tab: the neighbouring levels around it |
| Textures | X | off: every part in its material's plain colour |
| Ground cover | V | grass and small objects near the camera |
| Far trees | | the trees, bushes and crops the game draws far away (its far-distance view) within 500 m: a box around the nearest, a line up the others – see below |
| Wind | | trees sway in the wind (from the game's tree files; their shadows stay still) |
| Show NPC routes | | the routes characters walk |
| Mini map | M | the world map in the corner of the view, following the camera – see below |
| Show compass, FPS | | overlays |

**The mini map** shows the game's world map around the camera, north up, with the camera as a dot and its view cone; the header names the place you are over (towns, areas – not sectors). **Drag** it to look around without moving the camera, the **wheel** zooms (around the cursor once dragged), a **click** moves the camera there. After dragging, the **centre button** in its corner brings it back to the camera. It outlines one level, dashed: the selected object's, else the one new objects go into; with *View > Show differences* also the levels your project changes, in green.

**Far trees** shows what the game puts in the distance instead of the real vegetation: each level's far view
places stand-in trees (impostors) of its own, which stay when you clear the real trees of an area. With the layer on,
right-click the ground > **Remove far trees here** and pick a radius (10 to 100 m): those stand-ins are taken out of the
far views of all levels there, and your project gets its own copies of those files (**Ctrl+Z** or the message's
**Undo** puts them back). Not tried in the game yet. The same from the [command line](Command-Line):
`cdkit-cli formats far-trees --at x,z` lists them, `formats far-trees-clear --at x,z --radius m --project <dir>` removes
them.

**View > Rendering** has the quality settings: anti-aliasing, visual quality and *Game tone*, texture detail, shadows,
local lights, time of day, brightness and the graphics card. Lower them if the view is slow – or when the game is running
at the same time; CDKit also steps down by itself when graphics memory runs low (the status bar says *Graphics memory
low*).

## Level areas

The game's world is made of over 24,000 levels. CDKit sorts each into one of nine groups with a plain name: **Ground
grid** (the 256 m sector squares), **Detail cell** (their smaller cells), **Named place** (towns, areas), **Dungeon**,
**Interior**, **Story variant** (a place in another state of the story), **Gameplay layer**, **Container**, and **Downloadable content (DLC)**
(additional maps, ruins, ocean areas, air pockets and boss rush arenas from DLC packs). The view draws no level boxes by default; the selected
object's level (or the focused one) is always outlined on the ground.

- The **Levels** layer (**B**) outlines the areas around the camera, each group in its own colour; **Layers > Level
  groups** chooses the groups.
- **Layers > What would the game load here?** shows what the game would load with the player standing at the centre of
  the view: green for the levels it loads, grey for those it shows only as a far shell.
- The inspector's **Level area** part explains the selected object's level, or a level you click by its name plate:
  what it is, its parent levels, from how far the game loads it, in which story stages, what it holds, whether your
  project changes it and whether objects lie outside its box. **Fit area to its objects** fits the box exactly around
  them (one undo step); **Open in its own tab** opens the level alone.
- When you save, every changed level's box grows around its objects, so the game loads them where they stand. A game
  level's box never becomes smaller than the game's own (unless you fit it by hand); a big jump in its loading range is
  reported in the **Output** and **Problems** panels.
- **New area** (toolbar) makes a level of your own around the centre of the view: a **place** (you type its name) or an
  **interior** of the sector cell there, with width, depth and height. It becomes the focus: what you place next goes
  into it. Dungeons and story variants cannot be made yet. Not tried in the game yet.

## NPC routes and roads

- **Tools > NPC routes**: the paths characters walk, within 2 km. Drag a point to move it, **Ctrl+click** inserts one,
  **Alt+click** deletes one. **Edit > Routes** saves a route's layout as a template and applies it to another route.
- **Tools > Roads**: **Draw road** sets connected nodes with each click (**Shift+click** starts a new road), **Add
  isolated node** a single one; drag a node to move it.

## Saving

World edits are collected until you save: the World tab shows `World *`. Press **Ctrl+S** (or **File > Save**); with
the project [installed](Building-and-Installing) the change is in the game at the next start. **Ctrl+Z** / **Ctrl+Y** undo and redo; the **History** tab lists every
step and jumps back to one.

> Objects you delete stay hidden in the level until the mod is built at game start, so undo always works.
