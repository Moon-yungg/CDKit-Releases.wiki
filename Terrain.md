# Terrain

CDKit can reshape and repaint the ground of the open world, and paint or erase vegetation.

## Brushes

1. Open the [World editor](World-Editor) (**Ctrl+M**) and fly to the area.
2. Click **Terrain** in the bar at the top of the World tab. A second row with the brush settings appears.
3. Choose a mode:

| Mode | Effect |
| --- | --- |
| **Raise** | Lifts the ground |
| **Lower** | Lowers the ground |
| **Flatten** | Levels the ground to the height where you start |
| **Paint selected material** | Paints the chosen ground material (grass, sand, rock …) |
| **Paint vegetation** | Plants the chosen vegetation set (trees, bushes …) |
| **Erase vegetation** | Removes vegetation |

4. Set the **radius** (1–128 m), the **strength** (0.05–1) and the **shape** (circle, square, triangle).
5. Hold the **left mouse button** and paint.

**Materials:** pick one from the list, or use **Pick material** and click the ground to take the material from there.
Mark materials you use often with ★.

**Vegetation:** choose a **Vegetation set**, or click **Pick vegetation** and then an existing tree to use its kind.
**Save set...** stores your own mix.

The same modes are in **Edit > Terrain**, together with **Brush radius...** and **Brush strength...**.

## Good to know

- Terrain is **saved to your project with every stroke** – there is no separate save step.
- When you build the project, CDKit also updates the **world map** and the **navigation** for characters in the changed
  area. The first build after terrain changes can take up to a minute.
- If the brushes do nothing, zoom in: terrain can only be edited close up. The message *Open a terrain level or sector
  detail to edit terrain* means the area under the camera is not loaded in detail yet.

## New land

On the **2D world map** (Maps panel > **World Map**), right-click:

- **Create island here...** – new land in the sea,
- **Create terrain tile here...** – a new piece of ground,
- **Edit playable world bounds...** – where the player is allowed to go.

These need an open project.
