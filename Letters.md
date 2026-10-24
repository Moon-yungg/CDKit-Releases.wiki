# Letters

Letters, notes, diaries and books the player can pick up and read in the game – with your own text, your own look and
icon, placed anywhere in the world.

![A letter in its tab](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/letter.png)

## Create a letter

1. **Ctrl+5** (**Story**) > **Letters** > **New letter** (or the **New letter** tile on the start page). You need an open
   project.
2. **Made as**: **An own letter** (the default) – you choose every part yourself. **Start from an existing letter** makes
   a copy of one of the game's readable items instead (its icon, look and kind come along; over 900 to choose from).
3. For an own letter, choose:
   - **Paper or book** – the look: **Choose look…** lists the game's paper sheets and books with a picture each; **Show
     the 3D model** opens the model in the Model panel. A sheet shows one page, a book several.
   - **Inventory kind** – where the inventory lists it (document, book, poster, provisions …), taken from game items of
     that kind.
   - **Icon** – the look's icon, another game icon (**Choose icon…**), or **Own picture…**: a PNG, JPEG, BMP, TIFF or
     DDS image, made into a 256 × 256 item icon when you save.
   - **Map pin** – the marker the map shows for it (letter, book, scroll, memo … or none).
   - **Value** – its trade value.
   - **Knowledge when read** – none, an existing knowledge entry, or **An own knowledge entry**: a new entry in the
     knowledge book (pick its **Knowledge group**; its title and description default to the letter's). In a book every
     page has its own choice under its text – like the game's books, pages can teach different things or nothing.
4. Texts:
   - **Language** – *Every language without its own text* writes the same text for all languages; or pick one language
     to give it its own text,
   - **Title** – the name the player sees,
   - **Description** – shown in the inventory,
   - **Letter text** – the letter itself; line breaks are kept. With a book look, **Add page** adds pages (up to 14);
     they are read left, right, left … like the game's books,
   - **Page picture** (books) – what the page itself shows: the look's page by default, another page of the game's books
     (**Choose page…**: drawings, written pages, blank paper) or **Own picture…** (made into a 512 × 1024 page when you
     save),
   - **Internal name** – suggested from the title (`Letter_<Group>_<TitleWords>`); letters, digits and `_`.
5. **Save** (**Ctrl+S**). The letter is now an item of your project – it also appears in the **Data** area's item list.

Not tried in the game yet: own letters (books with several pages, own icons, own knowledge entries, another kind or map
pin) are written, read back and built by CDKit, but nobody has picked one up in the game so far. A letter copied from a
game letter was read in the game.

## Put it into the world

1. In the World tab (**Ctrl+3**), point the camera at the ground where the letter should lie.
2. Back in the letter's tab, click **Place at the camera** in the inspector's **Letter placement** part (the toolbar
   button opens that part). It lands on the ground in the middle of the view, the way the game lays down items, and is
   selected there.
3. **Ctrl+S** in the World tab.

Or drag the letter from the **Letters** list – or from **Prefab Browser > Items** (search its name) – straight into
the 3D view: it lands where you drop it.

The letter shows in the 3D view the way the game shows it on the ground (the **Items** layer; placing a letter turns
that layer on if you had switched it off), and a message tells you where it was placed. If you never opened the World
tab, CDKit asks you to open it first.

The **Letter placement** part lists every place where the letter lies, marked **not saved** until you save the world;
click one to fly there. Place it as often as you like, move it with the gizmo like any object. **Ctrl+Z** in the World tab
takes a placement back.

## Change or delete

Click a letter in the **Letters** list to open it, change it and save. **Delete letter** removes the letter with its
texts, its own icon and knowledge entry, and every place where it lies (save the world first). It does not ask:
**Undo** in the message that follows, or **Ctrl+Z** in the Letters list, brings it back.

On the command line: `cdkit-cli letter-new` (own letters: `--look`, `--kind`, `--icon` / `--icon-file`, `--pin`,
`--price`, `--knowledge`, `--page2` …; `cdkit-cli letter --choices` lists what to choose from), `letter-place`,
`letter --list` – see [Command line](Command-Line).
