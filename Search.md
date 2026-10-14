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
| `t:` | data table rows and their field values, such as `t: sword` |
| `@` | places; `@hernand` moves the World camera there |
| `>` | commands and settings |

You can paste a game file path into **Ctrl+P** and press **Enter** to open it. Selecting a table row opens its table and
selects that row.
