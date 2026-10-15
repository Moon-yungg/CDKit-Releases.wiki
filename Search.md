# Search

CDKit searches game and project file paths, data tables, quests, items, NPCs, prefabs, levels and places. Table searches
include row keys, names, decoded field values and localized text.

## Open Search

- Press **Ctrl+P** to search from anywhere. Press **Enter** to open a result.
- Press **Ctrl+Shift+F** to show the search results in the bottom panel.
- Select the **Search** icon on the activity bar, or press **Ctrl+8**, to keep search open in the navigator while you work.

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

Type `?` to list the prefixes in CDKit.

Names match loosely (the letters in order); long texts, table rows and file paths match only where the words you type
appear as they are.

A search without a prefix covers everything, so the Search panel shows its **best 10,000 results** and says so ("The best
10000 of … results"). Add a prefix to get every match of one kind. **Ctrl+P** lists the best 500.

The first search after starting CDKit can come while the search index is still being built: the panel shows
**Indexing search data**, and the search runs again by itself once the index is ready. **Refresh search index** in the
Search panel builds it anew.

You can paste a game file path into **Ctrl+P** and press **Enter** to open it. Selecting a table row opens its table and
selects that row.
