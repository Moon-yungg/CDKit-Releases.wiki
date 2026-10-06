# Data tables

Behind every item, character, skill, quest and shop are **data tables** – long lists of values. The comfortable editors
(items, shops, quests …) change these tables for you. The **Data** workspace gives you direct access to all of them.

> This is the expert view. If there is an editor for what you want to change, use that one.

## Browsing a table

1. Open **Data** in the workspace bar (**Ctrl+7**).
2. Filter the tables by name and double-click one, for example `iteminfo` (items).
3. The table opens: rows on the left (number, internal name, in-game name), the fields of the selected row on the right.

![A data table](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/data-table.png)

## Editing

- **Double-click a value** in the field list to change it.
- **Add new row**, **Copy selected row** (a new row as a copy), **Remove selected rows**.
- **Edit same field on selected rows** sets one field on many rows at once.
- **Paste values into selected rows** pastes a column of values, e.g. from Excel.
- **Save to project** (**Ctrl+S**).

Tables marked **(read-only)** can be viewed but not edited.

## CSV

Work on a table in Excel, LibreOffice or Google Sheets:

1. **Project > Export table as CSV...** – choose the table and save the file. If your project already changes the table,
   your version is exported.
2. Edit the file in your spreadsheet program. Keep the first column (the key) and the column headers as they are.
3. **Project > Import CSV into table...** – CDKit writes the differences into your project and reports how many rows
   were changed, added or unchanged, and which values could not be applied.

The Items workspace has its own **Import items CSV…** button for the same purpose.
