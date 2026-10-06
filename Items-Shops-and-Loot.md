# Items, shops and loot

## Items

Open **Items** in the workspace bar (**Ctrl+Alt+2**).

![The Items workspace](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/items.png)

Search by name, internal name or number. Select an item to see its picture and details.

**Visual editor…** opens the item editor:

| Tab | What you change |
| --- | --- |
| **Name and text** | Name and description, one tab per language |
| **Properties** | Maximum stack, required level, type, category, tier |
| **Tags** | Tags of the item |
| **Prices** | Price, currency and price modifiers |
| **Attributes and effects** | Passive abilities and bonuses (**Add ability…**, **Remove ability**) |

Tick **Use the current language's values for every language** to apply your text to all languages. Click **Save item
changes** – the change is in your project.

> Equipment bonuses come from abilities linked to the item. There is no single "attack power" value.

More buttons:

- **New item…** / **Duplicate as new item…** – a new item based on an existing one,
- **Replace cover…**, **Crop cover…**, **Export PNG…** – the item's picture,
- **Open asset** / **Replace asset…** – the item's 3D model,
- **Import items CSV…** – change many items at once from a spreadsheet (see [Data tables](Data-Tables#csv)).

## Shops

Open **Shops** (**Ctrl+Alt+3**).

![The Shops workspace](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/shops.png)

- Search a merchant – or search an **item** to find every merchant who sells it.
- The stock table shows each item with its base price, stock, and buy and sell factors.
- **Add stock item…** adds an item, **Remove stock row** removes one, **Save selected stock row** saves a changed row.
- **Edit linked item…** jumps to the item.

Changes are saved to your project immediately. **Base prices** are set on the item itself (Items workspace), not here.

## Loot (drops)

Open **Drops** (**Ctrl+Alt+7**).

![The Drops workspace](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/drops.png)

Choose what to look at: **Drop sets**, **Characters**, **Breakable objects** or **Quests**, and select an entry.

**Visual drop-set editor…** shows what a drop set gives: each row has a **reward type** (item, knowledge, reputation,
affinity), the **target**, a **chance in %** and a **minimum** and **maximum** amount.
**Add drop row**, **Remove drop row**, **Choose target…** and **Save drop set**.

> A drop set is often shared by many characters or chests. Changing it changes the loot of all of them.
