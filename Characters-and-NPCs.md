# Characters and NPCs

CDKit has two workspaces for characters:

- **Characters** – every character of the game, to look at and to change their model,
- **NPCs** – the characters **you** created, with all their settings.

## Characters

Open **Characters** in the workspace bar (**Ctrl+Alt+5**).

![The Characters workspace](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/characters.png)

- Search by name and browse the pictures.
- **Preview appearance** shows the character in 3D with its outfit.
- In the 3D preview you can pick an **animation** from the list and play it, **Export rigged model...** as `.glb`
  (for Blender), and **Import edited model...** to bring your edited version back.
- **Import and replace model...** gives the character a completely new model.
- **Edit character info** opens the character's raw data row (for experts, see [Data tables](Data-Tables)).

## NPC manager

Open **NPCs** in the workspace bar (**Ctrl+Alt+4**). It lists the characters of your project.

![The NPC manager](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/npc-manager.png)

Start with **New character...** – the [New character assistant](New-Characters) walks you through model, role,
animations and place. Then fine-tune the character on these tabs:

| Tab | What you set |
| --- | --- |
| **General** | Name, model and scale, and which game character it **behaves like** |
| **Stats** | Health, damage and other values |
| **Reactions and senses** | How it notices and reacts to the player |
| **Faction** | Whom it is friendly or hostile to, and which groups it belongs to |
| **Loot and weapons** | What it drops (item, chance, minimum, maximum) and which weapons it carries |
| **AI** | Its behaviour (view only for now) |

Click **Save NPC into the project** when you are done. **Delete NPC** removes the character from your project, together
with its texts and loot.

## Where characters appear

Characters and creatures that appear in an area are set in [Spawns](Spawns). To put your character where a game
character stands, use step 4 of the [New character assistant](New-Characters#step-4--name-and-place).
