# Letters

Letters, notes and scrolls the player can pick up and read in the game – with your own text, placed anywhere in the
world.

![A letter in its tab](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/letter.png)

## Create a letter

1. **Ctrl+3** (**Story**) > **Letters** > **New letter** (or the **New letter** tile on the start page). You need an open
   project.
2. Fill in:
   - **Copy of** – which of the game's readable items it is a copy of: its icon, how it looks in the world and in the
     hand, and how it is read (letter, scroll, note …; over 900 to choose from),
   - **Language** – *Every language without its own text* writes the same text for all languages; or pick one language
     to give it its own text,
   - **Title** – the name the player sees,
   - **Description** – shown in the inventory,
   - **Letter text** – the letter itself; line breaks are kept,
   - **Internal name** – suggested from the title (`Letter_<Group>_<TitleWords>`); letters, digits and `_`.
3. **Save** (**Ctrl+S**). The letter is now an item of your project – it also appears in the **Data** area's item list.

## Put it into the world

1. In the World tab (**Ctrl+2**), point the camera where the letter should lie.
2. Back in the letter's tab, click **Place at the camera** – in the toolbar or in the inspector's **Letter placement**
   part. It lands on the ground in the middle of the view, the way the game lays down items.
3. **Ctrl+S** in the World tab.

The **Letter placement** part lists every place where the letter lies; click one to fly there. Place it as often as you
like, move it with the gizmo like any object.

## Change or delete

Click a letter in the **Letters** list to open it, change it and save. **Delete letter…** removes the letter with its
texts and every place where it lies (save the world first).

On the command line: `cdkit-cli letter-new`, `letter-place`, `letter --list` – see [Command line](Command-Line).
