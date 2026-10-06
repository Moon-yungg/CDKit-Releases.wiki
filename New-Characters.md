# New characters

The **New character** assistant creates a complete new character in four steps: its model, what kind of character it
is, which animations it plays, and its name and place in the world.

Open it with **Project > New character...**, the **New character...** tile on the start page, or the **NPCs** workspace.
You need a loaded game and an open project.

![The New character assistant](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/new-character.png)

## Step 1 – Model

*Which model should the character have?* Choose one:

- **Open a model file...** – an FBX, glTF/GLB, Collada or Blender file **with a skeleton** (and animations, if you want
  to use your own),
- **Open an Unreal Engine package...** – a MetaHuman or Fab package (`.mhpkg`, `.zip`, `.uproject`); see
  [Importing models](Importing-Models#unreal-engine-packages),
- drag a model file onto **Drop a model file here**,
- or pick a character your project already has.

The import settings appear right away (body type, how the model is fitted, textures …) – see
[Importing models > Characters](Importing-Models#rigged-characters) for what they mean. **Choose another model** goes
back.

## Step 2 – Role

*What is the character?* This decides how it behaves and which of the game's animations it falls back to.

- Choose the **people** (for example a man or woman of a certain people) and a **role** from the list,
- or choose **Or exactly like this game character:** and search for a character it should behave like.

## Step 3 – Animations

*Which of the model's animations does the character play?* The table lists the character's roles (standing, walking,
attacking …) and, for each, **Keep the game's animation** or one of your model's clips. CDKit suggests clips by their
names; select a row to see a preview.

## Step 4 – Name and place

- **Name** – the name the game shows, e.g. *Gork the smith*.
- **Where**:
  - **Do not place it yet** – you can place it later on the map: select a character there and use
    **Put another character here** (see [Spawns](Spawns)), or
  - **It takes the place of this game character** – your character appears where that character is. Filter by
    **Shop counters**, **Daily routines**, **Scenes** or search by name or place.
- **Then look at it in the game** – builds the project and starts the game next to your character.

Click **Create**. The character is now part of your project and appears in the **NPCs** workspace, where you can change
its stats, faction, loot and more – see [Characters and NPCs](Characters-and-NPCs#npc-manager).

## Tips

- Models made for Unreal Engine or Mixamo usually work best; T-pose or A-pose both work.
- If the model looks too big or too small, change **Character scale** in step 1.
- Not happy? Remove it in the Project panel: right-click a file of it > **Remove character …**.
