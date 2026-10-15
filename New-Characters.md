# New characters

The **New character** assistant creates a complete new character in four steps: its model, what kind of character it
is, which animations it plays, and its name and place in the world.

Open it with **Characters** area (**Ctrl+5**) > **New character**, **Project > New character...**, or the **New
character…** tile on the start page. You need the game data and an open project. It opens as a tab, so you can look at
other things while it is open.

![The New character assistant](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/new-character.png)

## Step 1 – Model

*Which model should the character have?* A model with a skeleton is bound to the game's skeleton and keeps its own
animations.

- **Open a model file…** – FBX, glTF / GLB or Collada, with skeleton (and animations, if you want to use your own),
- **Open an Unreal Engine package…** – a MetaHuman or Unreal character package (`.mhpkg`, `.zip`, `.uproject`); see
  [Importing models](Importing-Models#unreal-engine-packages),
- drop a model file anywhere on the page,
- or pick a character your project already has,
- or **Or look like a game character:** – **Look like a game character…**: no model is imported, the character wears the
  look of a game character and moves with the game's animations; step 3 (Animations) is then skipped.

The import settings appear right away (body type, how the model is fitted, scale, textures, equipment pieces, bone
mapping) with a live preview – see [Importing models](Importing-Models#rigged-characters). **Choose another model** goes
back. **Next** does not import twice.

## Step 2 – Role

*What is the character?* This decides its behaviour and the game animations the model does not bring itself.

- Choose the **people** (a man or a woman of a certain people, with how many such characters the game has) and a role
  (*behaves like …*),
- or **Or exactly like this game character:** and search for the character it should behave like.

## Step 3 – Animations

*Which of the model's animations does the character play?* Each of the game's roles (idle, walk, run, attack …) is
mapped to one of your model's clips, or keeps the game's animation. CDKit suggests clips by their names and picks the
calmest looping clip as idle. A live preview plays the imported character with play / pause and speed.

These animations apply **only to this character** – other characters of the same type keep theirs.

## Step 4 – Name and place

- **Name** – the name the game shows, e.g. *Gork the smith*.
- **It takes the place of this game character:** – your character appears where that character is. Filter by **Shop
  counters**, **Daily routines**, **Scenes** or everything else, or search by name or place. The list shows the first
  2000 matches ("… and N more"): type a name or place to narrow it. Or leave it unplaced and place it later with
  **Put another character here…** in [Spawns](Spawns).
- **Then look at it in the game (builds the project, starts the game next to it)** – the World tab flies to the place
  and the [Play panel](Play-Mode-and-Live-Preview) is ready to start.

Click **Create**. The character is now part of your project: the NPC opens in its tab, where you can set its stats,
faction, loot and more – see [Characters and NPCs](Characters-and-NPCs#npcs).

## Tips

- Models made for Unreal Engine or Mixamo usually work best; T-pose or A-pose both work.
- If the model looks too big or too small, change **Character scale** in step 1.
- Not happy? In **Project files**, right-click a file of the character > **Remove character …** removes all of its files.
