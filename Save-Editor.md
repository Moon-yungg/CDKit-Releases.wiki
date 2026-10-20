# Save editor

**Start** area > **Save editor**. It opens a Crimson Desert save game (`save.save`) and changes it directly: quests,
items, equipment, relationships, pets, mercenaries, knowledge, skills and upgrades. Unlike everything else in CDKit it
does **not** go through a mod project – there is nothing to build or install, the save file itself is rewritten when you
choose **Save**.

> **Before you edit:** close the game (or at least leave to the main menu) and keep your own copy of the save. The save
> editor keeps one backup of its own (see [Where Save writes](#where-save-writes)), but a copy you made yourself is the
> safest way back.

## Finding a save

When the panel opens, CDKit scans the game's local save folder (`%LOCALAPPDATA%\Pearl Abyss\CD\save`) and shows every
`save.save` it finds as a card under **Game saves**. The **autosave** (slot 0) comes first, then the manual saves, newest
first. Each card shows the profile, the date, the size and format version, and the authentication state.

- Click a card to open that save.
- **Rescan saves** scans the folder again (for example after you saved in the game).
- **Import save file...** opens any `.save` file, for example a copy you keep elsewhere. If no save was found at all,
  **Open...** on the empty page does the same.
- **Export save file...** writes the save as it is now (including edits not yet saved) to another file. It refuses to
  overwrite the save it came from, so the original stays as it was.
- **Back to saves** returns to the list of saves.

Opening another save, or going back to the list, while there are unsaved edits asks first: those edits are discarded.

## Authentication

Every save carries a signature that the game checks. The save editor checks it too and shows the result on each card and
at the top of the opened save:

- **Save authentication valid** – the save can be edited, saved and exported; CDKit signs it again when it writes.
- **Authentication failed — read-only** – CDKit could not verify this save. You can still look through every section,
  but editing, **Save** and **Export save file...** are disabled.

## Sections

The opened save starts on **Overview**: one card per section with the number of entries found. A section is greyed out
when the save holds no data for it. The tabs above lead to the same sections; each has a search field, and item, pet
and character names and pictures come from the game data (they need the game folder set up, see
[Getting started](Getting-Started)).

| Section | What you can do |
| --- | --- |
| **Quests** | The saved quests and quest steps with their progress state, which you can change. |
| **Items** | Every inventory (bag, funds, bank storage) with names, pictures and quantities. **Add item** picks an item from the game's item list; per item **Fill stack** (up to the item's stack limit), **Repair item**, **Open remaining sockets**, **Duplicate item** and **Remove item**. |
| **Equipment** | The equipped gear per slot: enchant level, durability (**Repair item**), sharpness, socket gems (choose a gem this save already has, or **Remove gem**) and dye colours per dye slot (colour, alpha, recent colours). |
| **Affinity** | Relationships with characters: affinity level and affinity experience, **Remove relationship**. |
| **Pets** | Pets and animals with level and experience. **Add pet** picks one of the game's pet-friendly characters that the save does not have yet; **Remove pet**. |
| **Mercenaries** | The mercenaries saved in this file (number, level, main mercenary). **Add mercenary** picks a game mercenary, grouped as combat, work and shop mercenaries; it is added as a copy of a mercenary of the same kind already in the save, so a kind the save has none of cannot be added. **Remove mercenary**. |
| **Knowledge** | The knowledge entries with their level; **Set maximum** raises one to its highest level. |
| **Skills & artifacts** | Learned skills with their artifact use, the skill point pools and the player's skill points. **Add skill** picks a skill the save has not learned yet (only skills the game stores as knowledge); **Remove skill**. |
| **Upgrades** | Upgrade tracks with their level (*Level x of y*). A level can go up to the highest level this save has reached on that track, never beyond it; **Set to recorded maximum** sets it there. A track without a recorded maximum cannot be edited. |
| **Raw save data** | Every block of the save and its fields, for anything the sections above do not cover. Search for a field by name or value, change single values, and **Add copy** / **Duplicate** / **Remove** list entries. **Show absent fields** lists the fields a block could hold but this save leaves out. |

Type a value and press **Apply**. It is checked against its field first (a number must fit the field's size, a level its
limit); **Apply** stays disabled until it fits. Removing anything asks first.

## Pending changes, undo and redo

Every edit changes the save **in memory** only; the top line then shows **Unsaved changes**. The toolbar has:

- **Undo** / **Redo** – step back and forward through the edits (up to 20 steps; **Ctrl+Z** / **Ctrl+Y** work too while
  the Save editor is the tab in front);
- **Review pending changes** – the list of edits made since the last save, each marked as applied, current or undone,
  with **Undo** and **Redo** buttons;
- **Save** – writes the edits to the save file. After saving, the undo history starts over.

## Where Save writes

**Save** writes back to the file you opened – for a save from the list, the game's own save in
`%LOCALAPPDATA%\Pearl Abyss\CD\save\<profile>\<slot>\save.save`. CDKit rebuilds the file, opens it again to make sure it
reads correctly, and only then replaces the original in one step, so a failed write leaves the old save untouched.

The **first** time CDKit saves over a file it keeps the original next to it as `save.save.cdkit.bak`. This backup is not
replaced by later saves: it stays the save as it was before CDKit first touched it. To go back, close the game and copy it
over `save.save`.

To try changes without touching the game's save, **Export save file...** to another file first, or edit a copy you
opened with **Import save file...**.
