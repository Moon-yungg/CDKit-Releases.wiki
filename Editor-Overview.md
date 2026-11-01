# Editor overview

![The CDKit window](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-view.png)

The CDKit window has six parts, from left to right and top to bottom:

1. **Menu bar** – File, Edit, View, Project, Game, Help. It is also the title bar: drag it to move the window.
2. **Activity bar** – the column of icons on the far left. Each icon is an **area**; at its foot are Crash reports,
   MCP server and Settings. The column grows to fit its labels in every language (a long one wraps onto a second line;
   the tooltip has the full name). Use **View > Navigation bar** to hide or restore this column.
3. **Navigator** – the lists of the chosen area: game levels, quests, items, NPCs, files … with search and favourites.
4. **Editor area** – the large middle. Everything you open becomes a **tab** here: the World, a quest, an item, a file.
5. **Inspector** – on the right; shows and edits what you selected (a world object, a quest objective, a file).
6. **Bottom panel** – Problems, Output, History and Search; below it the **status bar**.

## The nine areas

| Area | Shortcut | Navigator | Opens as tabs |
| --- | --- | --- | --- |
| **Start** | Ctrl+1 | start page, new / open project, sample project, wiki; Save editor | the [start page](Getting-Started#3-the-start-page), the [save editor](Save-Editor) |
| **Search** | Ctrl+2 | global search across game and project data | matching files, table rows and entities ([Search](Search)) |
| **World** | Ctrl+3 | Game levels, Outliner, Prefabs, Spawns, Travel points, Gimmick charts, Weather; World, World map, Prefab Browser, Play | the [World](World-Editor), single levels, the world map, spawn rules, [weather](Weather) |
| **Project** | Ctrl+4 | Project files, Changes, Mods | [Mod & start screens, diffs](Projects-and-Version-Control), [your mods](Building-and-Installing) |
| **Story** | Ctrl+5 | Quests, Letters, String files; New quest, New quest with a quest giver | [quests](Quest-Designer), [letters](Letters), [string files](Texts-and-Translations) |
| **Data** | Ctrl+6 | Items, Shops, Crafting & Recipes, Equipment Production Studio, Pets, Mounts and vehicles, Drops, Mini games, Skills, Knowledge, Tables | [items, shops, recipes](Items-Shops-and-Loot), [tables](Data-Tables), [skill trees, knowledge, pets and mounts](More-Editors) |
| **Characters** | Ctrl+7 | Characters (game characters and your NPCs), Clothing, Body & Face Finder, Action Charts; Character import, New character | [NPCs, characters, clothing, action charts](Characters-and-NPCs) |
| **Assets** | Ctrl+8 | Game files, 3D Models, Materials; Audio, Model, Hex | [any game file](Game-Files) as a document; image tools in [Texture Workshop](Texture-Workshop) |
| **UI** | Ctrl+9 | UI views | the game's UI views |

Clicking the area that is already shown hides the navigator (or press **Ctrl+B**). When an area has more sections than
fit, the rest are in the **⌄** menu next to the section tabs.

Every list in the navigator has its **New** button (**+**) in the same place: right after the search field (New quest,
New item, New NPC, New letter, Create knowledge). What a right-click offers is also in the toolbar: *Delete NPC* for the
NPC tab in front, *Rename* and *Delete* for the selected project files, the Outliner's **…** menu (*Select all visible
objects of this type*, *Group*, *Ungroup*, *Select group*, *Edit note*, *Lock* / *Unlock*), the Tables list's CSV export
and import for the table tab in front, and Game files' **+** menu (*Create file / folder here*, *Import files / folder
here*) for the selected folder. Items can be duplicated from the Items list's context menu.

Rows you can drag say so in their tooltip: prefabs and placeable files go into a 3D view, any other game file drops its
path into a text field.

### Selecting several entries

The lists of quests, items, shops, drops, knowledge, NPCs, characters, letters, AI charts and spawn rules, the Game
files tree and the Project files tree select several entries at once:

- **Ctrl+click** adds or removes an entry, **Shift+click** selects everything from the last clicked entry to this one
  (**Ctrl+Shift+click** adds that range).
- With the keyboard: **Shift+Up / Down** (also Page Up / Down, Home / End) extends the selection, **Ctrl+Up / Down**
  moves the cursor without changing the selection, **Ctrl+Space** adds or removes the entry under the cursor, **Ctrl+A**
  selects every entry shown. A plain click or arrow key selects one entry again.
- Ctrl+click and Shift+click never open a tab; group headings and folders are not selected.

With two or more selected, a bar above the list shows how many and offers what they can do together; the same actions
are in the context menu of a selected entry:

- **Add to / Remove from favorites** for all of them,
- **Copy keys** (one per line; **Ctrl+C** does the same),
- **Open rows in table**: their data table opens with only those rows, all selected (items, shops, drops, knowledge,
  NPCs, characters, letters, quests); *Show all rows* in the table's toolbar shows the whole table again,
- **Delete** (also the **Delete** key) where the list deletes: the project's NPCs, letters and the project's own quests.
  It is one undo step: **Undo** in the message, or **Ctrl+Z** in the list, brings all of them back.
- **Clear selection** keeps only the entry under the cursor.

## Tabs

- **Single click = preview.** A single click in a navigator list opens the entry in a *preview tab* (title in italics).
  The next single click replaces it – handy for browsing.
- **Double click = keep.** Double-click the entry (or the tab), edit something in it, or choose *Keep open*, and the tab
  stays.
- **Several side by side.** Drag a tab to the edge of the editor area to split it, e.g. two quests or an item next to
  its shop.
- **Per project.** CDKit remembers the open tabs of each project and opens them again with the project.
- **Side panels can be resized.** Drag the line beside a side panel (an item's or NPC's side panel, a model's info, the
  character import's settings, the world map's places) or focus it and use the arrow keys. The width is kept.
- **Views stay as you left them.** After a restart, a table keeps its sort and column widths, a quest or NPC opens on
  the page you used last, and the Outliner keeps its filter (per project), sort and *Favorites only* switch.
- **Ctrl+Tab** / **Ctrl+Shift+Tab** switch tabs, **Ctrl+W** closes one.

### Back and forward

CDKit remembers which tab was in front, like a web browser. **Alt+Left** (or the mouse's back button, button 4) goes
back to the tab shown before, **Alt+Right** (or button 5) forward again; **View > Back** / **View > Forward** and the
command palette do the same. A tab you closed meanwhile opens again. Opening a tab after going back drops the forward
steps.

**Links between editors.** Names in accent colour are links: an item in a quest's rewards, a drop set's target, the
characters and quests that hand out a drop set, the drop sets that hand out an item. A link opens the entry in its own
editor (an item tab, a character, a drop set …), so you can follow a quest to its reward item and on to the drop sets
that drop it – and come back with **Alt+Left**. A goal that names an item or a character (*Kill 5 x Wolf*, *Obtain
an item*) has an open button next to it. **Advanced row** still opens the raw data row.

## Command palette and quick search

![The command palette](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/command-palette.png)

- **Command palette** – **Ctrl+K** (or **Ctrl+Shift+P**): every menu command, area, panel and settings section, with its
  shortcut. Type a few letters, press **Enter**. The commands you used last come first, also after a restart. Each area
  adds its own: **New quest…**, **New letter**, **New item…**, **Duplicate as new item**, **Create knowledge…**,
  **New NPC**, and **Go to quest… / item… / NPC… / level… / prefab… / game file…**, **Open table…**, which open the quick
  search with the matching prefix.
- **Quick search** – **Ctrl+P**: one search box for game files, project files, quests, items, NPCs, prefabs, levels and
  places. Narrow it down with a prefix:

| Prefix | Searches |
| --- | --- |
| `q:` | quests – `q: ember` |
| `i:` | items – `i: sword` |
| `n:` | NPCs |
| `@` | places – `@hernand` flies the world camera there |
| `>` | commands (the command palette) |

You can also paste a game path (with quotes or backslashes) – Enter opens the file. With nothing typed (or only a
prefix), the quick search lists the results you opened last, kept across restarts.

![Quick search](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quick-search.png)

- **Search** – **Ctrl+Shift+F** searches the same things and keeps the results in the bottom panel.

## The inspector

The inspector shows parts that belong to your current selection, and each part can be folded:

| Part | Appears when you … |
| --- | --- |
| **Properties**, **Object Properties** | select an object in a 3D view or the Outliner – position, rotation, scale, groups, lock, notes |
| **File info** | select a file in Game files or Project files – size, package, compression, *Open*, *Add to project*, *Export…* |
| **Objective** | select an objective in a quest |
| **Letter placement** | work on a letter – place it at the camera, see where it lies |
| **Spawn**, **Route**, **Road node** | pick a spawn marker, an NPC route or a road node |
| **Loot**, **Clip**, **Bone** | edit an NPC's loot, an action-chart clip, a character bone |

**Play** sits as a tab beside the inspector – see [Play mode](Play-Mode-and-Live-Preview). **View > Inspector** shows or
hides it.

While there is nothing to show (the start page, a document without a selection) the inspector steps aside and gives the
editor area its width; it comes back with the next selection or the World. If you hide it yourself (**View > Inspector**),
it stays hidden until you show it again.

## The bottom panel and the status bar

**Ctrl+J** shows or hides the bottom panel:

- **Problems** – warnings and errors from builds, conditions, imports and crash recovery. Click one to jump to its cause.
  The error, warning and information counts in its toolbar are switches: click one to hide or show those rows.
  **F8** / **Shift+F8** (or the arrows in the toolbar) jump to the next / previous problem and open its cause.
- **Output** – the log: what CDKit did, with times. Its toolbar filters the lines by text, hides or shows errors,
  warnings and information with the same count switches, copies the shown lines and clears the log.
- **History** – the undo steps of the tab in front. Click a step to go back to it.
- **Search** – the results of **Ctrl+Shift+F**.

The **status bar** shows the game state, your project with the number of unsaved tabs (click it: a list with *Save* per
entry and *Save all*), running tasks with a progress bar and **Cancel**, and the number of problems.

## Tabs per area

![The tab strip of the Data area with the Other areas menu](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/tab-areas.png)

The tab strip shows the tabs of the area you are in: in **Data** your items and tables, in **Story** your quests and
letters. Tabs of the other areas stay open – they are in the **Other areas (n)** menu at the end of the strip, sorted by
area, unsaved ones marked with **\***. Choosing one there switches to its area and brings the tab forward. Settings and
Crash reports belong to no area and are always shown.

Switching the area brings back the tab you last had in front there. A tab of another area that you open from somewhere
else (an item from a quest) stays visible while it is in front. **Ctrl+Tab** / **Ctrl+Shift+Tab** go through the tabs the
strip shows.

## Saving

CDKit never writes into your project behind your back:

- **Edits are pending until you save.** A tab with unsaved edits shows a `*` after its name. **Ctrl+S** saves the tab in
  front, **Ctrl+Shift+S** saves everything. The tab toolbars have **Save** and **Discard** in the same place everywhere.
- **Nothing is thrown away without asking.** Closing a tab, switching to another entry, switching or closing the project,
  a Git command that changes files, and closing CDKit all ask: **Save** / **Discard** / **Cancel**.

  ![The question when closing an unsaved tab](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/unsaved-question.png)

- **Some actions are written at once**, because they are steps you take deliberately: creating or importing files,
  adding a table row or editing a [data table](Data-Tables) cell, adding or removing shop rows, changing spawn rules,
  placing a letter, creating knowledge, terrain tiles on the world map, Git staging and commits. A small message
  ("Saved") appears, usually with **Undo**.
- **Deleting does not ask first**: deleting or renaming a project file, deleting an NPC or a letter, editing a prefab's
  structure and replacing a linked prefab happen at once, and the message that follows has **Undo**. **Ctrl+Z** takes it
  back too – in the list it came from (Project files, NPCs, Letters) or the prefab's tab. Deleting a quest does not ask
  either, but it is a pending quest edit like any other.
- **The quest designer** keeps one set of pending edits for all quests (they can touch several quests at once); saving
  any quest tab saves them all.

There is no auto save: the crash recovery below protects your unsaved work instead.

## Undo

**Ctrl+Z** / **Ctrl+Y** undo and redo **in the tab in front**: every tab has its own history (the world, a quest, a
table, a model, an action chart, the spawns, the General page …). The **History** tab of the bottom panel lists the
steps by name – click one to jump back (or forward) to it. Text fields keep their own undo while you
type in them.

Actions written into the project at once (a deleted file, NPC or letter, a prefab edit) are undone in the section or
tab they were made in, and only while their files are unchanged: if something else changed them since, CDKit says so
and leaves the files alone. Opening another project ends these undo steps.

## Crash recovery

CDKit takes a snapshot of everything unsaved every 30 seconds – outside your project and outside the game folder. If
CDKit crashed or was killed, it says so the next time you open the project:

- **Restore** brings the checked entries back as **unsaved** edits (`*`) – nothing is written into the project until you
  save. If a file changed in the meantime (for example by a Git checkout), that part is skipped, never overwritten.
- **Discard** drops them, **Later** keeps the offer for the next start.

An error in one lazily loaded editor panel stays in that panel; use its **Reload page** button to load it again. The
rest of CDKit remains available.

## Appearance and settings

**Settings** (**Ctrl+,**, or the gear at the foot of the activity bar) is one page of cards:

| Card | Contains |
| --- | --- |
| **Appearance** | Language of the editor (11 languages), theme (System / Dark / Light), density (Compact / Comfortable), accent colour, window material (off by default; Mica, Mica Alt or Acrylic on Windows 11) |
| **Editor** | Word wrap, line numbers and syntax highlighting of text documents |
| **Game folder** | Where Crimson Desert is; **Apply now** reloads the game without a restart |
| **Startup** | Show the start page when CDKit starts |
| **Updates** | Version, **Check now**, automatic checks |
| **MCP server** | The interface for [AI assistants](AI-Assistants-MCP) |

![Settings](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/settings.png)

The language of **game texts** (item names, quests …) follows the editor language where the game has it.

The light theme:

![CDKit in the light theme](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/world-light.png)

## More useful things

- **F1** opens the page of this wiki that belongs to what you are doing.
- **Help > Report a bug…** / **Suggest a feature…** send a report to our Discord from inside CDKit
  ([Troubleshooting](Troubleshooting#reporting-a-bug-or-suggesting-a-feature)).
- **F11** – focus mode: the 3D view alone; F11 again brings everything back.
- **F12** – a screenshot of the 3D view. **View > Screenshot** chooses file or clipboard and the size (window, 1080p up to
  8K).
- **View > Reset layout** puts the navigator, inspector and bottom panel back to their places; your tabs stay open.
- **View > Show differences** marks what your project changed in tables, texts and the world.
