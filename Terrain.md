# Terrain

CDKit reshapes and repaints the ground of the open world, paints vegetation, and creates whole new pieces of land.

## The terrain tools

1. Open the World tab (**Ctrl+3**) and fly to the area – close enough that the ground is loaded in detail.
2. Click **Tools** in the World tab's toolbar. A panel opens over the view with the tabs **Gizmo**, **Terraforming**,
   **Texture painting**, **Vegetation**, **NPC routes** and **Roads**.
3. Pick a mode, hold the **left mouse button** over the ground and paint. The brush outline lies on the ground under the
   mouse.

Every stroke is one undo step (**Ctrl+Z**). Choose **Select objects** (Terraforming) or close the panel to go back to
selecting.

### Terraforming

![Terraforming](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/terrain.png)

| Setting | Meaning |
| --- | --- |
| **Raise** / **Lower** | Lift or lower the ground |
| **Flatten** | Level the ground to the height where the stroke starts |
| **Adjust objects to terrain** | Objects standing on the painted ground move with it |
| **Radius**, **Strength** | Size (metres) and strength of the brush |
| **Shape** | Circle, square or triangle (pointing north) |

### Texture painting

![Texture painting](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/texture-painting.png)

Pick a ground material (grass, sand, rock …) from the grid of pictures and paint it. **Pick material** takes the material
from the spot you click. The star marks favourites; favourites and the last eight materials are listed first.

### Vegetation

![Vegetation](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/vegetation.png)

- **Paint vegetation** plants trees of a **vegetation set** along the stroke (green posts preview where they go), each on
  the ground with a random turn. **Erase vegetation** removes trees.
- **Pick vegetation** takes the tree you click; **Save set...** stores your own mix of trees under a name (with
  pictures). Starred sets come first.
- A set can hold any of the game's own trees (pick one in the world or choose it from the list); painted, they are
  the same trees the game plants. The housing decoration trees (`gimmick_tree_*`) are only decoration: they never
  fall when hit.

The same modes are in **Edit > Terrain**, with **Brush radius...** and **Brush strength...**.

## Saving and what the build adds

- Terrain strokes are **world edits**: the World tab shows `World *` until you press **Ctrl+S**.
- When your mod is built at game start, CDKit also updates the **world map** and the **navigation** characters walk on
  for the changed area. The first start after terrain changes takes longer (the loading screen shows the progress);
  later starts reuse that work.
- If the brushes do nothing, zoom in: the ground can only be edited when it is loaded in detail (the World line in the status bar says
  *zoom in to edit* above 1,500 m).

## New land on the world map

Open the **World map** (**Ctrl+M**) and right-click:

- **Create island here…** – new land on an existing tile,
- **Create terrain tile here…** – a new flat 1,024 m tile (tiles -20 … 19),
- **Import 16-bit heightmap here…** – a grey PNG into an empty tile (black = lowest, white = highest, top row = north);
  **Export 16-bit heightmap here…** saves a tile the same way,
- **Copy, rotate or replace terrain tile…**,
- **Edit playable world bounds…** – where the player may go.

These are written into the project at once (they need an open project); the bounds can be undone from the message that
appears.
