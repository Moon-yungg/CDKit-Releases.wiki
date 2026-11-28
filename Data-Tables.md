# Data tables

Behind every item, character, skill, quest and shop are **data tables** – long lists of values. The comfortable editors
(items, shops, quests …) change these tables for you. **Data** area (**Ctrl+6**) > **Tables** gives you direct access to
the game's tables and the mounted DLC tables.

> This is the expert view. If there is an editor for what you want to change, use that one.

![The iteminfo table](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/data-table.png)

## Browsing a table

1. **Tables** in the navigator (under **⌄** if it does not fit). The tables are grouped (*Items & economy*, …); the search
   finds them by name, e.g. `iteminfo`.
2. Double-click one. It opens as a tab: every row with its key, in-game name, internal name and all fields as columns.
   Large tables load their rows as you scroll.
3. **Search rows** filters by key, name or any value. Click a column header to sort (numbers as numbers), drag a border
   to resize. Each table keeps its sort and column widths, also after a restart.

You can also search table contents from anywhere: use **Ctrl+P** with `t:` (for example, `t: sword`) or open the
**Search** activity area with **Ctrl+2**. Select a result to open that row in the table editor.

Other editors jump straight to a row with **Advanced row** or **Table row**.

## Editing

**Table edits are saved automatically** – the tab's toolbar says so. Each change is checked (the whole row must still
decode the way the game reads it; a key, for example, cannot be changed) and written into your project as a small
patch. Changed rows get an orange bar.

The 140 table schemas have been refreshed for game 2.06.00, including the DLC-only tables. They read all installed
base and DLC rows in offline checks. `factionmanagement` still preserves its later management data as raw bytes;
some member names remain unidentified. Modified DLC table loading has not been verified in game; `--with-dlc` is a
read-only view with an assumed join.

The game's new table format keeps internal names in the table header. CDKit preserves these names when editing or
copying rows. `_staticInfoIndex` is maintained automatically and cannot be edited; new-row index allocation,
especially when a base table also has DLC additions, still needs testing in the game.

With **View > Show differences** a table gets a **Status** column (added, modified, deleted, unchanged) and opens
with **Changes only** switched on: just the rows your project changes. The **Changes only** button in the toolbar (or
*Show all rows* when the project changes none) brings back every row. In a DLC table (`<table>.dlc_<tag>`) **DLC only**
beside it shows just the rows that differ from the base table.

- Double-click a cell, type, **Enter**.
- The values of the selected row are listed on the right. A field with several values (a list, a struct) shows each one
  as `#n` and the part it belongs to, for example `#19 _dialogFlowList._dialogTextList._text` (a line of a conversation)
  or `#3 _price`. Names that start with `_` are the game's own; names without it (such as `iteminfo`, `count`, `x`/`y`/`z`/`w`)
  were worked out from the data, `iteminfo` meaning "a key of the iteminfo table". The filter above the values also
  matches these names.
- **Ctrl+Z** in the tab takes the last change back.
- Toolbar: **new row** (+, a typical row of the table, key suggested from your project's own range) and **remove rows**
  (bin) are buttons; the **Rows** menu beside them has *edit the selected row*, **copy row**, **set the same field in all
  selected rows**, **paste a column** of values (e.g. from Excel) into the selected rows, and **field presets** to save
  and apply a set of values. **Ctrl+click** / **Shift+click** selects several rows.
- **Lists** inside a row (for example the objectives of a quest) can grow and shrink: append a copy of an element, or
  remove one.

Every action is one undo step (**Ctrl+Z**, **Ctrl+Y** or the toolbar's Undo / Redo; the **History** tab names each one);
if one value fails, nothing of the action is kept.

Some values are refused with a message instead of being changed: a negative number in a field that only holds positive
ones, a text with a NUL character, and an empty text where the game would then read the row differently (the field
would vanish from the row).

## CSV

Work on a table in Excel, LibreOffice or Google Sheets:

1. **Project > Export table as CSV...** (or the button in the Tables section: it takes the table tab in front). If
   your project already changes the table, your version is exported.
2. Edit the file. Keep the first column (the key) and the column headers as they are.
3. **Project > Import CSV into table...** – CDKit writes the differences into your project and shows what changed, what
   was added and what could not be taken over.

The Items section has its own **Import items CSV…** for the same purpose. On the command line: `cdkit-cli table <name>
--csv` and `cdkit-cli table-import`. `cdkit-cli table <name> --csv <file> --members` writes each value of a list or
struct as `<part>=<value>` (`_price=300`), so the cells say what they hold; the import reads both kinds of file.

For game 2.06.00, `_stringKey` is the editable internal name, including when adding a row through CSV.
`_staticInfoIndex` is left out of exports and cannot be imported. The `name` column remains the displayed in-game name.

Inside a condition, a buff or an item use, the part names start with the object's type as the game calls it
(`DamageBuffData._minValue`, `ConditionData_CheckHaveItem.iteminfo`), so you can see which kind of buff or condition a
value belongs to. Positions, sizes and offsets (three numbers stored together) show as `x y z` in the row inspector and
the editors' detail pages; they are read-only there.
