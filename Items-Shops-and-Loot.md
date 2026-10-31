# Items, shops and loot

All three live in the **Data** area (**Ctrl+6**). The navigator's sections are **Items**, **Shops**, **Drops**,
**Skills**, **Knowledge** and **Tables** (the ones that do not fit are under **⌄**). Every item, shop and drop set opens
as its own tab, so you can have an item, the shop that sells it and the loot that drops it side by side.

## Items

![An item in its tab](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/items.png)

Search by name, internal name or number, with pictures; the **Changed** chip shows only the items your project changes.
Double-click an item to open it. The tab has:

| Page | What you change |
| --- | --- |
| **Name and text** | Name, description and secondary description – per **Language**, or tick *Use the current language's values for every language* |
| **Properties** | Maximum stack, required level, type, category, tier and the switches of the item |
| **Tags** | The item's tags |
| **Attributes and effects** | Passive abilities and bonuses (**Add ability…**, **Choose ability…**, **Remove ability**) |
| **Prices** | Per row the **Currency**, **Price**, **Symbol number** and **Currency item** (whole numbers only: a value with a decimal point, a minus sign, an exponent or out of range is marked and explained under the grid, and the last valid value is kept) |
| **More details** | What the pages above do not cover, each value named: **Equipment** (equipment type, occupied equip slots, sharpness, enchant levels, drop defaults and sockets, repair), **Icons and look** (icons, map icon, prefabs), **Use** (cooldown, bundle, inventory change) and **Capturing** (what the item can capture). Saved into your project at once. |
| **Cover** | The inventory picture: **Replace cover…** (with cropping), **Crop cover…**, **Export as PNG…** |

On the right: the cover, the internal name and the **linked assets** (the 3D model and icons) with **Open asset** and
**Replace asset…**, and **Used by**: the drop sets, shops, quests, spawn rules and other data that name the item, each a
link to its own tab (see [Search](Search#used-by)).

**Ctrl+S** saves the item into your project. Toolbar: **Duplicate as new item** and **Advanced row** (the raw data row,
see [Data tables](Data-Tables)). In the navigator: **New item** (+) and **Import items CSV…** to change many items at
once from a spreadsheet.

> Equipment bonuses come from the abilities linked to an item – there is no single "attack power" value. Use
> **Attributes and effects** to change what an item does.

## Shops

![A merchant's stock](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/shops.png)

The **Shops** section lists every merchant (the NPC and its store); search by merchant, or by an **item** to find everyone
who sells it. A shop tab shows the stock with icons, item key, base price, **stock after a refill**, stock per purchase and
the **lowest** and **highest price factor** (the game's price range for the row; earlier versions called them buy and
sell factor) and the **Shop price**: the item's price in the store's currency times the factor, rounded up (a range when
the two factors differ; trade stores price in Camp Funds, the others in Copper).

- **Add stock item…** opens a searchable picker where you can select several items and add them together. Each new row
  starts with one available item, one item per purchase and a price factor of 1; the rows are written into your project
  together. Check the boxes in the first column to select stock rows; the box in the header selects all rows.
- Select one row to edit it on the right (**Stock row**): the linked item, stock after a refill, stock per purchase,
  lowest and highest price factor and **Price in this shop** (type a price and press Enter: both factors are set to it)
  – then **Ctrl+S**. Select multiple rows to set their stock after a refill, stock per purchase or price factors at once;
  leave a field unchanged to keep each row's current value. The linked item, its price list and other row fields stay
  editable one row at a time. **Choose linked item…** swaps the item, **Edit linked item…** opens it in its own tab.
- **Remove stock row** / **Remove selected stock rows** writes the removal into your project at once. Below the rows,
  **Selected stock row** lists every other value of the chosen row by name (conditions, refill, whether it can be bought
  or sold here, buy-back item), and the **Store** values (store type, reset day and hour, stock rows, what it buys) are
  saved at once while there are no unsaved stock edits.
- **Advanced store row** and **Open NPC row** open the raw rows.

**Base prices** belong to the item (Items > Prices), not to the shop.

**When a price shows in game:** the game picks each row's price between the two factors when the store resets (at
midnight every *reset day* in-game days, shown in the banner) and keeps it in your save. In a save that already exists, a
changed factor, or a row you added, shows its new price only after that reset; until then an added row sells at the
item's base price. Wait or sleep past midnight in game and open the shop again.

## Loot (drops)

![A drop set](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/drops.png)

A **drop set** is what something hands out: a chest, an enemy, a quest reward, a gathering spot. Each row has a **reward
type** (item, knowledge, reputation, affinity), the **target** (with a search picker), a **chance %** and a
**minimum** / **maximum** amount. **Add drop row**, **Remove drop row**, **Ctrl+S**. Rows of the game's other reward
types show their name (mercenary, dead body, character, knowledge group, faction affinity, gimmick, faction change,
experience, skill, game variable change, global game event, registered resident, management) and keep their type;
only the four above can be chosen for a row.

Under the rows, **Roll** shows how the set draws (**Roll type**: 0 every row on its own, 2 the chances are weights of
one draw; **Rolls**, needed slots, skip chance …) and, for the selected row, **Selected drop row** lists its other values
by name: its conditions, enchant level, second chance and drop tag. These are saved at once, while the rows have no
unsaved change.

On the right the tab shows **who hands it out**: linked characters and NPCs, and quests that use it as a reward – each
name is a link, **Open linked character** shows the character, **Open linked NPC** opens it in the NPC editor. The
targets' names in the drop rows are links too (an item, knowledge or a character opens in its own tab). **Alt+Left**
goes back ([Back and forward](Editor-Overview#back-and-forward)).

> A drop set is often shared by many characters or chests. Changing it changes the loot of all of them. The quest
> designer copies a shared drop set before you change a quest's reward, so other quests keep theirs.

## Spreadsheets

Items and every other table can be exported to CSV, edited in Excel, LibreOffice or Google Sheets and imported again –
see [Data tables](Data-Tables#csv).


## New item wizard (current limitations)

The **New item wizard…** command in the Data area guides template selection, naming, cover image, item tier, level, durability, stacks, passive ability and optional merchant/loot distribution. The cover image crop selection is applied when the item cover is written. If one of the later steps fails, the wizard keeps the newly created item key for a retry instead of creating another item entry; it replaces that item's merchant/loot entry rather than appending duplicates. Shop/drop selection and the minimum-to-maximum drop quantity range are validated before creating.

The wizard currently writes the data through several project operations rather than one atomic transaction: if an intermediate operation fails, part of the item may already exist. Inspect project changes before retrying, and undo or remove partial overrides if you decide not to keep them. The visible model path field can preview a model, but it does **not** currently install or bind a replacement model to the new item; use the item's linked asset workflows to do so manually. Neither the complete CDMW multi-model workflow nor in-game item creation has been verified.


## Item Icon Creator

From **Assets > Item Icon Creator**, open a PNG/JPEG/WebP/BMP or use the DDS-aware Windows image picker. Choose silver, gold or obsidian frame, then adjust the 2D image zoom, angle and X/Y position. The editor creates a 256×256 icon preview and can export it as PNG.

To use the icon for a real item, first open a Mod project, supply an existing `iteminfo` key and choose **Set item cover**. After a confirmation dialog the editor writes the compressed icon image and updates that item's `_defaultTexturePath` patch via the existing item-cover write logic. This is 2D image composition; it is not an automatic 3D model camera capture. Validate the Mod project contents before publishing.
