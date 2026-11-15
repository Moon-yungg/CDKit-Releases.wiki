# Items, shops and loot

All three live in the **Data** area (**Ctrl+6**). The navigator's sections are **Items**, **Shops**, **Drops**,
**Skills**, **Knowledge** and **Tables** (the ones that do not fit are under **⌄**). Every item, shop and drop set opens
as its own tab, so you can have an item, the shop that sells it and the loot that drops it side by side.

## Items

![An item in its tab](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/items.png)

Search by name, internal name or number, with pictures; the **Changed** chip shows only the items your project changes.
The **DLC** chip (also on Shops, Drops, Mini games and Knowledge) shows the rows the game's DLC tables hold
(`iteminfo.dlc_<tag>` ...); such a row opens in its DLC table, not in the item tab.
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

**Ctrl+S** saves the item into your project. Items without any existing tags or passive abilities can still save
changes to their names, properties and prices: the editor does not require optional list fields to be present. Adding
a tag or passive ability creates the corresponding native optional list, subject to schema validation. If a particular
item has a nonstandard list layout, the editor refuses that list change rather than altering unrelated data.

Toolbar: **Duplicate as new item** and **Advanced row** (the raw data row,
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


## Equipment Production Studio (project-backed model and distribution workflows)

Open a Mod project, then run **Equipment Production Studio** from the Data command palette. You can also create a new item with New item wizard, which opens this studio with the new item selected. Operations write the Mod project only; they never modify the installed game.

### 1. Import and associate a world-drop model

Select an item, click Import 3D model, and choose a non-rigged OBJ, FBX or glTF file. CDKit's model importer generates a native PAM mesh, LODs, PAMI material, DDS textures, meshinfo, and static prefab. Review the imported prefab path and click Bind world model and verify. The host preserves the source pickup prefab's GimmickSpawnDataComponent and sockets, adds the imported MeshComponent to a private native prefab, creates a project-owned gimmickinfo row, links iteminfo._gimmickInfo, and reads all three outputs back after an atomic project commit. Directly replacing a pickup prefab with a bare MeshComponent prefab would remove its interaction behavior and is not performed.

**This binds only the dropped/world representation, not the wearable mesh.** A non-rigged static object prefab cannot replace a character's skinned equipment. The item must also have a valid world gimmick template; missing references are refused rather than guessed.

### 2. Save character-specific worn appearance variants

The studio shows existing iteminfo._prefabDataList entries, their prefab paths and character restrictions. Import a rigged model through Character Import or use a character prefab under character/bin__/prefab/. Choose Kliff, Damiane, Oongka or Yahn and add a variant based on a compatible, already-character-restricted template, or replace one existing slot. The host checks that the prefab has a SkinnedMeshComponent, validates partprefabtable.pappt, creates any needed project registry entry, updates stringinfo and iteminfo together, then reads the references back. Missing bones, broken weights and game runtime fit are **not** checked by this offline path. Verify wearability in the game separately.

### 3. Merchant, drop-pool and quest-reward acquisition

Select one or more merchants and drop sets. Enter merchant stock, quantity per purchase, drop chance and minimum/maximum reward quantities. The studio uses the existing native host methods rather than editing the raw stock table as arbitrary JSON:

- For merchants, it reads `shops.load` with indexed stock tuples, calls `shops.add` when the item is absent, and `shops.save` for the exact indexed row. It preserves existing buy/sell price factors and reads back the quantity and stock. A duplicate entry for the item is **refused** for safety rather than silently reordering the shop's save indices.
- For drop sets, it reads `drops.detail`, preserves other rewards and converts percentages into the game's 1/10000% fixed-point representation when saving via `drops.save`. A readback confirms the output entry and quantities.
- To award the same item through a **quest**, select a quest and objective in the studio, then click **Save quest reward**. The existing Quest Editor uses `quests.edit` with `addReward`, its native copy-on-write logic for shared drop sets, `quests.save` and a project readback. If Quest Designer already contains unsaved changes, this operation is refused so it cannot implicitly commit another tab's work. Identical existing rewards are not duplicated.

All targets are preflighted where possible, but shop and drop **cross-table writes are sequential**, not an atomic Mod project transaction. If interrupted, earlier writes may remain. Inspect the project's changed files before retrying.

### 4. Companion and NPC equipment

Choose **Assign equipment to companion or NPC** to open the NPC editor with the selected item in its **Weapons** draft. Inspect the NPC's equipment and use its existing **Appearance Composer** for custom appearance and materials, then explicitly **Save** that NPC. NPC equipment and appearance are distinct from the four playable-character iteminfo whitelists: this workflow does not claim that assigning a player's rigged prefab automatically fits an NPC's skeleton.

### Acceptance evidence and remaining limitations (2026-10-31)

The native CLI successfully created a new equipment item from official iteminfo key `300023` in a scratch-only Mod project, granted Damiane and Yahn permissions, reread the project state and built a Mod package (two files, 1,093,894 bytes). It also imported a synthetic OBJ into native PAM/PAMI/DDS and prefab files; a subsequent read-only `cdkit-cli check` of the expanded scratch project reported 9 effective files, no conflicts and no blocking issues (only optional project metadata warnings and one unsupported-file note). The frontend host-contract, NPC handoff and quest-reward tests pass using mocked host responses. **The actual host UI was not exercised against a live game project and the game was not started.** This is offline validation, **not** gameplay acceptance.

**Still incomplete:** exact geographic locations of crafting stations, some condition-unlock semantics, in-game recipe crafting, model rig fitting, companion bone compatibility, shop restocking and reward awarding. Crafting & Recipes now includes a project-only create/edit wizard and matching CLI commands. Neither has been tested in game.

## Crafting & Recipes (native recipe browser)

Open **Data → Crafting & Recipes** (command palette `data.recipes`) for a native recipe catalog. The browser reads **`multichangeinfo`**, not speculative item-group categories. The installed game currently has **19,187 base recipes**, with actual recipe-level crafting tool keys, materials and counts, material-group requirements, knowledge unlock keys, and output drop sets (including amounts and probabilities). The sidebar has a virtual recipe list: search names, keys, tools, ingredients or products there; select a recipe to open its detail tab in the editor area. Single-click opens a preview tab and double-click keeps it. The recipe row context menu can open its raw table row; linked items and knowledge open in their existing editors. Equipment Production Studio links here too.

One verified native example: **Arrow**, recipe `1`, uses **CraftTool_Smith (30001)**, requires **Timber ×5** and **Iron Ore ×1**, needs knowledge `10001`, and creates **Arrow ×30** through drop set `160100`. The game stores these in `multichangeinfo` and `dropsetinfo`. The browser shows probability when a recipe can have more than one result.

Crafting "where": `_craftToolInfo` identifies **the type of bench** where the recipe is crafted (forge, pot, plate, etc.). The exact **map coordinates** of individual forges/camp kitchens require a separate level-placement index; this page does not claim to know physical coordinates. Some game condition semantics and in-game unlock behavior still need validation.

With a Mod project open, choose **Create recipe…** to copy a selected recipe into a new row, or **Edit selected recipe…** to update its name, crafting tool, knowledge, blocked flag, consume type, fixed materials, material groups and result drop sets. The three-step wizard validates the edits, lists the project files to be changed and asks before writing. An existing recipe name is updated only in the current game language. Creation copies the source recipe's available translations and uses the new name in the current language.

Use the equivalent CLI command to search or export the real catalog:

```text
cdkit-cli recipes [search] [--recipe <recipe-key>] [--station <tool-key>] [--item <result-item-key>] [--search <text>] [--limit N] [--json] [--project <project-dir>] [--game <game-dir>]
cdkit-cli recipes create --from <recipe-key> --internal <ASCII_name> --name <text> --project <project-dir> [--station <key>] [--knowledge <key>]
cdkit-cli recipes edit <recipe-key> --project <project-dir> [--name <text>] [--station <key>] [--knowledge <key>] [--blocked 0|1] [--consume-type <n>]
  [--replace-materials --material kind:key:count[:coupon[:enchant]] ...]
  [--replace-groups --group itemgroupinfo-key:count[:enchant] ...]
  [--replace-results --drop-set key ...] [--replace-additional-results --additional-drop-set key ...]
```

Examples: `cdkit-cli recipes --recipe 1`, `cdkit-cli recipes --station 30001 --limit 20`, `cdkit-cli recipes --item 50001 --json`. `--json` exports the full native structured list for the selected query. Without a filter the game-base JSON is about 30 MB. An opened Mod project's patched recipe rows are read if `--project` is provided.
