# The editor at a glance

![The CDKit window](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-view.png)

The CDKit window has five parts:

1. **Menu bar** – File, Project, Game, Edit, Editor, View, Appearance, Screenshot, Help, MCP.
2. **Workspace bar** – the row of buttons below the menu. Each workspace shows the panels for one kind of task.
3. **Side panels** – lists and browsers of the current workspace (left), details and properties (right).
4. **Documents** – the large area in the middle. Everything you open (the world, a quest, a table, a model) gets a tab
   here. The first tab is always the **Start** page.
5. **Output** – messages and progress at the bottom; the **status bar** below it shows the game folder and, when there
   is one, an available update.

## Workspaces

| Workspace | Shortcut | For |
| --- | --- | --- |
| World | Ctrl+1 | [Editing the world](World-Editor): maps, prefab browser, outliner, properties |
| Project | Ctrl+2 | [Your project's files, build and install](Building-and-Installing) |
| Files | Ctrl+3 | [Browsing all game files](Game-Files) |
| Prefabs | Ctrl+4 | [Prefabs (objects) and their parts](More-Editors#prefabs-and-clothing) |
| Bodies | Ctrl+5 | [Body models](More-Editors#bodies) |
| Action Charts | Ctrl+6 | [Animation sets of characters](More-Editors#action-charts) |
| Data | Ctrl+7 | [The game's data tables](Data-Tables) and the skill manager |
| Texts | Ctrl+8 | [Texts and translations](Texts-and-Translations) |
| Quests | Ctrl+9 | [Quest designer](Quest-Designer) |
| Knowledge | Ctrl+Alt+1 | [Knowledge entries](More-Editors#knowledge) |
| Items | Ctrl+Alt+2 | [Items](Items-Shops-and-Loot#items) |
| Shops | Ctrl+Alt+3 | [Merchants](Items-Shops-and-Loot#shops) |
| NPCs | Ctrl+Alt+4 | [Your own characters](Characters-and-NPCs#npc-manager) |
| Characters | Ctrl+Alt+5 | [All characters of the game](Characters-and-NPCs#characters) |
| Clothing | Ctrl+Alt+6 | [Clothing and equipment](More-Editors#prefabs-and-clothing) |
| Drops | Ctrl+Alt+7 | [Loot](Items-Shops-and-Loot#loot-drops) |
| Spawns | Ctrl+Alt+8 | [Spawns](Spawns) |

## Panels

- Panels can be dragged to another place, docked as tabs, or floated as separate windows.
- **View** lists every panel; tick one to show it again.
- **View > Reset panel layout** puts everything back to the original arrangement.
- CDKit remembers the window layout and the last workspace.

## How saving works

Nothing you do changes the game directly. Every change goes into your **project**:

- **Documents** (the world, tables, texts, files) collect your edits until you click **Save to project** (**Ctrl+S**).
  A tab with unsaved changes shows a `*` after its name.
- The **Quest designer** has its own **Undo**, **Discard** and **Save to project** buttons.
- **Editor windows** for items, shops, loot, knowledge, NPCs and letters save when you click their save button.
  **Spawns** saves every change immediately.
- **Editor > Auto save to project** saves document edits automatically about a second after each change.

When you are happy, [build and install](Building-and-Installing) the project to see it in the game.

> If two editors would write the same file (for example a table that is open in a tab with unsaved changes), CDKit asks
> you to save or close the tab first, so no change is lost.

## Undo

**Editor > Undo** (**Ctrl+Z**) and **Redo** (**Ctrl+Y**). In the world editor the **History** panel lists every step.

## Appearance and language

- **Appearance**: **System**, **Dark** or **Light** theme, an **Accent color**, and the **Language** of the editor
  (11 languages).
- The language of game texts (item names, quests …) follows the game's language setting.
- **File > Application settings...** (**Ctrl+,**) has further options, for example auto save.

## Screenshots of your work

**Screenshot > Capture screenshot** (**F12**) captures the open 3D view. In the same menu you choose whether it is saved
to a file or copied to the clipboard, and the resolution (window size up to 8K).
