# Keyboard shortcuts

**Help > Keyboard shortcuts** (**Ctrl+F1**) lists every shortcut of the editor you have: all commands with keys, grouped
like the menus, then the keys each editor handles itself (3D view, hex view, file tree, action chart, quest overview,
lists). Type in its filter to find an action or a key. Every command also has its shortcut listed in the **command
palette** (**Ctrl+K**). Shortcuts follow the key positions, so they work the same on every keyboard layout; AltGr never
triggers them.

## Everywhere

| Keys | Action |
| --- | --- |
| **Ctrl+K**, **Ctrl+Shift+P** | Command palette |
| **Ctrl+P** | Quick search (`q:` quests, `i:` items, `n:` NPCs, `t:` table rows, `@` places, `>` commands) |
| **Ctrl+Shift+F** | Search (results in the bottom panel) |
| **Ctrl+1 … Ctrl+8** | Areas: Start, Search, World, Project, Story, Data, Characters, Assets |
| **Ctrl+S** / **Ctrl+Shift+S** | Save the tab in front / save all |
| **Ctrl+W** | Close the tab (asks when it has unsaved edits) |
| **Ctrl+Tab** / **Ctrl+Shift+Tab** | Next / previous tab of the area |
| **Alt+Left** / **Alt+Right**, mouse buttons 4 / 5 | Back / forward to the tab shown before (see [Navigating between tabs](Editor-Overview#back-and-forward)) |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo in the tab in front |
| **Ctrl+B** | Show / hide the navigator |
| **Ctrl+J** | Show / hide the bottom panel |
| **Ctrl+,** | Settings |
| **Ctrl+N** / **Ctrl+O** | New / open project |
| **Ctrl+Shift+B** | Build… |
| **Ctrl+M** | World map |
| **F1** | The wiki page for what you are doing |
| **Ctrl+F1** | Keyboard shortcuts (this list, in the editor) |
| **F5** | Game > Play here |
| **F8** / **Shift+F8** | Next / previous problem (opens its cause) |
| **F11** | Focus mode: the 3D view alone |
| **F12** | Screenshot of the 3D view |
| **Ctrl+Shift+I** | Developer tools |

These keys also work while a 3D view has the keyboard: the view passes the areas (**Ctrl+1 … Ctrl+8**), **Ctrl+N**,
**Ctrl+O**, **Ctrl+Shift+S**, the palette, search and panel keys on to the editor.

## Delete, rename, duplicate

**Delete**, **F2**, **Ctrl+D** and **Ctrl+C** (Edit > Delete, Rename, Duplicate, Copy) act on the list or tree you
clicked last; in a 3D view or the Outliner they act on the selected objects. Anything that removes something asks first.

| Where | **Delete** | **F2** | **Ctrl+D** | **Ctrl+C** |
| --- | --- | --- | --- | --- |
| Project files | Delete the selected files | Rename the file | | Copy the path |
| Characters > NPCs | Delete the NPC | | | Copy the key |
| Story > Letters | Delete the letter | | | Copy the key |
| Data > Items | | | Duplicate as a new item | Copy the key |
| Other entity lists | | | | Copy the key |
| Quest overview (story and diagram) | Remove the selected objective (a selected link: the link) | | Add a copy of the objective | |

## Lists and trees

| Shortcut | Action |
| --- | --- |
| **Up / Down**, **Page Up / Page Down**, **Home / End** | Move through the list |
| **Right / Left** | Open a group / go into it, close it / go to its parent |
| **Enter** (or double click) | Open the entry as a kept tab (a single click opens a preview tab) |
| Letters | Jump to the next entry starting with them |
| **Shift**+click, **Shift**+arrows | Select a range from the last clicked entry |
| **Ctrl**+click, **Ctrl+Space** | Add or remove one entry |
| **Ctrl**+arrows | Move the cursor without changing the selection |
| **Ctrl+A** | Select every entry shown |
| **Delete** / **Ctrl+C** | Delete / copy the keys of the selected entries |

## Quest designer

| Key | Action |
| --- | --- |
| **Alt+Up** / **Alt+Down** | On an objective card or a step of the Story tab: move it one place up or down (when they run one after another) |

## 3D views (World, levels, models)

| Keys / mouse | Action |
| --- | --- |
| Right mouse button + move | Look around |
| **W A S D** (with the right mouse button) | Fly; **E** up, **Q** down; **Shift** ×4 faster, **Ctrl** ×0.25 slower |
| Mouse wheel | Move towards the point under the mouse; with the right button held: fly speed |
| **Alt** + left drag | Orbit around the selection (or the ground in the middle) |
| Middle mouse button drag | Pan |
| **F** | Frame the selection |
| **G** | Put the selection onto the terrain |
| **1** / **2** / **3** | Gizmo: only arrows (move) / rings (rotate) / cubes (scale) |
| Left click / **Ctrl**+click | Select / add or remove from the selection |
| Drag in empty space | Selection rectangle (**Ctrl** adds) |
| **Esc** | Clear the selection |
| **Ctrl+D** | Duplicate |
| **Delete** | Delete |
| **Ctrl+A** | Select all visible objects |
| **Ctrl+C** / **Ctrl+V** | Copy / paste objects |
| Shift while dragging an object | Move it vertically |
| **Ctrl** while rotating | Rotate without snapping (15° steps) |

### Layers

| Key | Layer |
| --- | --- |
| **T** | Terrain |
| **K** | Collision |
| **N** | Nav voxels (where characters can walk) |
| **B** | Levels (the level areas' outlines) |
| **L** | Surroundings (in level tabs) |
| **X** | Textures |
| **V** | Ground cover (grass and small objects) |
| **M** | Mini map |

### Walk mode

Right-click an empty spot > **Walk from here**: **W A S D** walk, **Space** jumps, **Esc** leaves.

## Text and code documents

| Keys | Action |
| --- | --- |
| **Ctrl+F** / **F3** / **Shift+F3** | Find / next / previous |
| **Ctrl+H** | Replace |
| **Ctrl+G** | Go to line |
| **Ctrl+Enter** | Save the text you are editing (string files, Git commit message) |

## Hex view

| Keys | Action |
| --- | --- |
| Arrow keys, **Page Up** / **Page Down** | Move the cursor |
| **Home** / **End** | First / last byte |
| **0–9**, **A–F** | Type a hex digit (in the text column: a character) |
| **Delete** / **Backspace** | Set the byte to zero |
| **Esc** | Hide the cursor |

## File tree (structured game files)

| Keys | Action |
| --- | --- |
| Arrow keys | Move; **Right** / **Left** open or close a node |
| **Enter** / **F2** | Edit the value |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo in the file's tree |

## Action charts

| Keys | Action |
| --- | --- |
| Arrow keys | Move between rows |
| **Enter** / **Esc** | Apply / cancel the cell edit |
| **Ctrl+S** | Save the chart package |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo in the chart |

## Model editor

| Keys | Action |
| --- | --- |
| **G** | Move the selection; **X** / **Y** / **Z** lock to an axis, **Enter** or click applies, **Esc** or right click reverts |
| Click, **Ctrl**+click, **Shift**+click | Select, toggle, add vertices / edges / faces |
| Right mouse button | Rotate the view |
