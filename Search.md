# Search

CDKit searches game and project file paths, data tables, quests, items, NPCs, prefabs, levels and places. Table searches
include row keys, names, decoded field values and localized text.

## Open Search

- Press **Ctrl+P** to search from anywhere. Press **Enter** to open a result.
- Press **Ctrl+Shift+F** to show the search results in the bottom panel.
- Select the **Search** icon on the activity bar, or press **Ctrl+2**, to keep search open in the navigator while you work.

Use a prefix to focus the search:

| Prefix | Finds |
| --- | --- |
| `q:` | quests, such as `q: ember` |
| `i:` | items, such as `i: sword` |
| `n:` | NPCs |
| `s:` | shops |
| `d:` | drop sets |
| `k:` | knowledge |
| `t:` | data table rows and their field values, such as `t: sword`; `t: fieldinfo` finds a table |
| `loc:` | localized game text, such as `loc: Kliff` |
| `f:` | game files and folders |
| `r:` | your project's files and their contents |
| `p:` | prefabs |
| `b:` | your project's blueprints |
| `m:` | tree models |
| `l:` | levels |
| `a:` | assets (files, prefabs, tree models, blueprints) |
| `@` | places; `@hernand` moves the World camera there |
| `>` | commands and settings |

Sounds have their own prefixes: `aud:` all audio, `voice:` (or `v:`) voice lines, `sfx:` sound effects and `music:`
background music; a result opens in the **Voice** library (Assets area).

Type `?` to list the prefixes in CDKit.

Names match loosely (the letters in order); long texts, table rows and file paths match only where the words you type
appear as they are.

A search without a prefix covers everything, so the Search panel shows its **best 10,000 results** and says so ("The best
10000 of … results"). Add a prefix to get every match of one kind. **Ctrl+P** lists the best 500.

The first search after starting CDKit can come while the search index is still being built: the panel shows
**Indexing search data**, and the search runs again by itself once the index is ready. When the index cannot be built,
the status bar says **Search index could not be built** with the reason instead of staying at a percentage. **Refresh search index** in the
Search panel builds it anew.

You can paste a game file path into **Ctrl+P** and press **Enter** to open it. Selecting a table row opens its table and
selects that row.

## Used by

**Used by** shows where the item, NPC, character, quest, drop set, knowledge entry, shop or prefab in front is referenced.
It is at the end of the side panel of item, drop set, knowledge, shop, NPC and character tabs, beside a `.prefab` file,
and on its own **Used by** tab in the quest designer. The references are grouped:

| Group | What names it |
| --- | --- |
| **Quest objectives** | what completes an objective (for example "have 3 of this item"), with the objective named |
| **Quest rewards** | an objective or stage that hands out a drop set containing it (the drop set is named after *via*) |
| **Conditions** | a condition that names it, with the quest and objective or stage that uses the condition |
| **Drop sets** | drop sets that hand it out |
| **Shops** | merchants that sell it (the store is named) |
| **Spawn rules** | spawn rules and character groups that spawn it |
| **Other references** | any other data table field that holds its key (item groups, characters' loot, …) |

Click a name to open it in its own tab (a quest, item, NPC, drop set, shop or spawn rule; anything else opens as its
table row). The list comes from the search index, so it includes your project's changes once they are saved, and it
shows **Indexing search data** until the index is ready. Placements of a prefab in levels are not listed yet.
