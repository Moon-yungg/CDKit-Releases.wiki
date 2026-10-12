# What's new in the editor

In October 2026 CDKit got a completely new interface. The old editor (built with Qt) was replaced by a new one built on
web technology (WebView2) with the same native 3D views. Everything you could do before is still there – mostly in a
different place, and much of it easier to reach.

![The new CDKit window](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-view.png)

## Updating from the old editor

Nothing to do: the update replaces `CDkit.exe` like every other update. On its first start the new editor takes over
from the old one, once:

- your **UI language**, your **last project** and the list of **recent projects**,
- your **favourites**, **table field presets** and **NPC route templates**,
- the **preview pictures** the old editor already rendered (they are not rendered again).

Your projects need no conversion – the project format is the same. The old settings file `CDkit.json` stays where it is
but is no longer read; the new editor keeps its settings in `webeditor.json` (see
[Installation and updates](Installation-and-Updates#where-cdkit-keeps-things)).

## The big changes

| Before | Now |
| --- | --- |
| 17 workspaces in a bar below the menu | **7 areas** in the activity bar on the left: Start, World, Story, Data, Characters, Assets, Project |
| Panels you opened and arranged from the View menu | Each area has a **navigator** with its lists; what you open becomes a **tab** in the middle |
| One editor window per kind (the item editor, the NPC manager …) | **Every item, quest, NPC, shop, letter and table is its own tab** – several side by side |
| Properties, Object properties and File info as separate panels | One **inspector** on the right that shows what belongs to the current selection |
| Menus for everything | **Command palette** (**Ctrl+K**) and **quick search** (**Ctrl+P**) find every command, file, quest, item, NPC and place |
| Auto save | **Explicit saving**: a `*` marks unsaved tabs, **Ctrl+S** saves, nothing is ever thrown away without asking |
| Unsaved work lost in a crash | **Crash recovery**: after a crash CDKit offers to restore your unsaved edits |
| Dark only | **Dark and light theme**, two densities, your accent colour, Windows 11 Mica |
| — | **First-start setup** and a **sample project** to look around |
| — | **F1** opens the matching page of this wiki |

## Where did it go?

| Old workspace / panel | New place |
| --- | --- |
| World (Ctrl+1) | **World** area (**Ctrl+2**): the World tab, Game levels, Outliner, Prefabs, Spawns |
| Prefab browser (below the view) | World area > **Prefab Browser** (a tab with large pictures) or the **Prefabs** section of the navigator |
| Maps panel | World area > **Game levels** |
| Terrain button in the World tab | **Tools** button in the World tab > Terraforming / Texture painting / Vegetation |
| Project (Ctrl+2) | **Project** area (**Ctrl+7**): Project files, Changes (Git), Build |
| Files (Ctrl+3) | **Assets** area (**Ctrl+6**): Game files, 3D Models, Audio, Model, Hex |
| Prefabs, Bodies, 3D models | Assets area > 3D Models, and **Characters** area > Clothing |
| Action Charts | **Characters** area > Action charts |
| Data (tables, skill manager) | **Data** area (**Ctrl+4**): Items, Shops, Drops, Skills, Knowledge, Tables |
| Texts | **Story** area (**Ctrl+3**) > String files |
| Quests | **Story** area > Quests – each quest opens in its own tab |
| Letters window | **Story** area > Letters – each letter is a tab |
| Items, Shops, Drops, Knowledge | **Data** area |
| NPCs, Characters, Clothing | **Characters** area (**Ctrl+5**) |
| Spawns | **World** area > Spawns |
| Output panel | The **bottom panel** (**Ctrl+J**): Problems, Output, History, Search |
| Appearance menu, language | **Settings** (**Ctrl+,**) > Appearance; the theme also under **View > Theme** |
| Screenshot menu | **View > Screenshot** (**F12**) |
| MCP menu | **Settings > MCP server** (the plug icon at the bottom of the activity bar) |
| Editor > Auto save | removed – see [Saving](Editor-Overview#saving) |
| Help > Start page | still there, and **Ctrl+1** |

The old keyboard shortcuts for workspaces (**Ctrl+1 … 9**, **Ctrl+Alt+1 … 8**) now switch between the seven areas
(**Ctrl+1 … 7**). All shortcuts: [Keyboard shortcuts](Keyboard-Shortcuts).

## Good to know

- **Single click = preview, double click = keep.** A single click on an entry opens it in a *preview tab* (title in
  italics) that the next single click replaces. Double-click, edit something, or choose *Keep open* to keep the tab.
- **Your open tabs come back.** CDKit remembers the tabs of each project and reopens them when you open the project again.
- **Build** moved to **Ctrl+Shift+B**; **Ctrl+B** now shows or hides the navigator.
- **The Qt editor is gone for good.** If something you relied on is missing, tell us on
  [Discord](https://discord.gg/HfkShRJZU).
