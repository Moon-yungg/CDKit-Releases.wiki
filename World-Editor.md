# World editor

The world editor shows the open world in 3D – as the game shows it – and lets you edit it right where things are.

![The world editor](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-view.png)

## Opening the world

- **View > World map** (**Ctrl+M**) opens the 3D world in a tab called **World**.
- Or: **World** workspace (**Ctrl+1**) > **Maps** panel > **Open world**.
- The **Maps** panel also lists every place (level) of the game. Double-click one to open just that place in its own
  tab. **World Map** in the same list opens the game's 2D map.

![The Maps panel](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/maps-panel.png)

## Finding a place

- Type a place name or coordinates (`x, z`) into **Go to place or x, z** at the top of the World tab.
- **Camera bookmarks** > **Save current camera...** remembers a view; pick it from the same menu later.
- The line at the top always tells you where you are: the place, its region and the coordinates.

![The 2D world map](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-map.png)

On the **2D world map**, right-click **Open** to jump the 3D view to that spot. Tick **World region information** to see
the regions.

## Moving the camera

| Action | How |
| --- | --- |
| Look around | Hold the **right mouse button** and move the mouse |
| Fly | **W A S D**, **E** up, **Q** down (Shift = faster, Ctrl = slower) |
| Fly speed | Mouse wheel **while holding the right mouse button** |
| Zoom | Mouse wheel (zooms towards the mouse pointer) |
| Orbit | **Alt** + left mouse button drag |
| Pan | Middle mouse button drag |
| Frame the selection | **F** (without selection: everything) |
| Walk on foot | Right-click an empty spot > **Walk from here** (Space jumps, Esc leaves) |

The **mini map** (**M**) shows where you are; click it to move there.

## Selecting objects

- **Click** an object to select it. **Ctrl+click** adds or removes objects from the selection.
- **Esc** clears the selection.
- The **Outliner** panel (right) lists the objects; you can filter, select and delete there as well.
- **Locked** objects cannot be selected by clicking – right-click them and choose **Unlock**.

## Moving, rotating, scaling

| Key | Tool |
| --- | --- |
| **1** | Move – drag an arrow; drag the centre (or hold Shift) to move along the ground |
| **2** | Rotate – drag a ring |
| **3** | Scale – drag to make it bigger or smaller |
| **Ctrl+D** | Duplicate |
| **Delete** | Delete |
| **G** | Snap to the ground |

**Snapping:** in the **Properties** panel under *Gizmo and snapping*, tick **Snap** and set the **Position step** (default
1 m) and **Angle step** (default 30°). You can also switch single axes off there.

**Exact values:** the **Properties** panel shows position, rotation and scale of the selected object as numbers.
**View > Object Properties** opens a window to move, rotate or scale a whole selection around its centre, group objects,
lock them and write notes.

**Right-click** in the 3D view for the most common actions: frame, move/rotate/scale, duplicate, snap to ground, delete,
lock.

## Other tools in the World tab

| Button | What it does |
| --- | --- |
| **Focus** | Edit only the area of the selection (or under the camera). Everything else stays visible but cannot be selected. |
| **Replace prefab** | Replaces every selected object with another object, keeping position, rotation and size |
| **Phase** | Shows places in another state of the story (e.g. before or after a quest) |
| **Terrain** | The [terrain brushes](Terrain) |
| **Routes** | Shows and edits the paths characters walk |
| **Road graph** | Shows and edits roads |
| **Live** | [Live preview in the running game](Play-Mode-and-Live-Preview#live-preview) |
| **Save to project** | Saves your edits (**Ctrl+S**) |

## Display options

The small list at the top right of the 3D view switches layers on and off. Each also has a key:

| Key | Layer |
| --- | --- |
| T | Terrain |
| L | Surroundings |
| X | Textures |
| V | Ground cover (grass) |
| K | Collision |
| N | Navigation (where characters can walk) |
| B | Borders of the places |
| M | Mini map |

**View > Rendering** has the quality settings (anti-aliasing, visual quality, shadows, time of day, FPS display …) –
lower them if the view is slow on your PC.

## Saving

Edits show up as `World *` in the tab and **Changed areas: N** in the bar. Click **Save to project** (**Ctrl+S**), then
[build and install](Building-and-Installing). **Editor > Auto save to project** saves automatically.

**Undo:** **Ctrl+Z**, **Redo:** **Ctrl+Y**, or click a step in the **History** panel.
