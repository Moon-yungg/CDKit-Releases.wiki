# Characters and NPCs

The **Characters** area (**Ctrl+5**) holds everything about people and creatures. Its navigator has two tools at the
top – **Character import** and **New character** – and the sections **NPCs**, **Characters**, **Clothing** and
**Action charts**.

- **NPCs** – the characters **you** created, with all their settings.
- **Characters** – every character of the game, to look at and to give a new model.
- **Clothing** – equipment and NPC clothing and what they are made of.
- **Action charts** – which animations a character plays for which action.

## NPCs

![A new NPC](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/npc.png)

Start with **New character…** – the [New character assistant](New-Characters) walks you through model, role, animations
and place – or **New NPC**. Every NPC opens in its own tab; several can be open side by side.

An NPC needs a look. On **General > Appearance** there are three ways:

- **Look like a game character…** – pick any character of the game (with its outfit picture): the NPC wears its
  appearance, skeleton and variation; nothing is imported, and it moves with the game's animations. The Model list then
  shows **Looks like <name>**.
- **Game appearance…** – any outfit (`.app_xml`) of the game, put on the body of a character that wears it.
- A **character model** you imported into the project (**Character import**, or the New character assistant).

| Page | What you set |
| --- | --- |
| **General** | Name (for every language), description, internal name, look (see above) and scale, and the game character it **behaves like** – its AI, action charts, reactions and interactions come from that character, its stats are the starting point. It follows the chosen look until you pick another. |
| **Stats** | Health, damage and other values |
| **Reactions** | How it notices and reacts to the player – also the whole reaction table |
| **Faction** | Its faction, whom it is hostile to, and which groups it belongs to |
| **Loot** | What it drops (item, chance, minimum, maximum) and which weapons it carries – rows open in the inspector's **Loot** part |
| **AI** | Its behaviour tree (to look at) |

**Ctrl+S** saves the NPC into the project. **Delete NPC…** removes it together with its texts and loot.

> An NPC the player should **talk to in a quest** must behave like a **unique** character (a merchant, a quest giver):
> CDKit takes the *unique* setting from that character, and the game only offers quest conversations with unique
> characters. The tab warns when the chosen one is not unique. See [Your first quest](Your-First-Quest).

## Characters

![A game character](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/characters.png)

Every character row of the game with its in-game name, key and a picture of its outfit; search also by appearance file,
star favourites. The chips **Project** and **Appearance** filter. A character's tab shows its appearance, skeleton,
variation, scale, faction, AI chart, groups and drop sets, and:

- **Edit character info** – its raw data row ([Data tables](Data-Tables)),
- **Preview appearance** – the whole outfit in 3D, with every prefab, mesh and texture it is made of (parts the game shows
  only in a certain state, such as the glider, are left out),
- **Show model** – the body in the Model view, where you can play its animations, **Export rigged model...** as `.glb`
  for Blender and **Import edited animation...** back,
- **Import and replace model...** – gives this game character a completely new model (the character import, set up for
  its body type, skeleton and variation),
- **More details** – values of its row by name, saved into your project at once: **Combat and senses** (reaction
  overrides, weak points, ammunition, maximum aggro), **Trade** (prices, bounty, inventories, liked gifts), **Talking and
  interaction** (interactions, AI dialogue overrides, talk tree) and **Look and parts** (docked parts, buff colors). An
  NPC shows the same page read-only: saving the NPC builds these values again from the character it behaves like.

![A game character's outfit in the appearance preview](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/appearance.png)

## Clothing

![Clothing](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/clothing.png)

Equipment items and NPC clothing prefabs, with pictures (chips **Equipment** and **NPC clothing**). A clothing tab has:

- **Prefab** – the picture, **Edit item** (the item's tab), **Open iteminfo row**, the linked prefabs with **Show model**,
  **Import prefab…** (replace it from a `.prefab` file) and **Export prefab…**,
- **Structure & Edit** – the prefab's parts: remove, duplicate, add a model part or a child prefab,
- **3D Models** – the meshes it uses.

Prefab changes are written into the project at once.

## Action charts

![An action chart](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/action-charts.png)

Every action chart package (`.paac`) of the game and your project, by folder. A package shows the packages it includes and
its **clips**: the animation, the reference animation and the duration. With a project you can:

- double-click a clip to change its animation path or duration (or edit it in the inspector's **Clip** part),
- **Global speed** – make every action of the package faster or slower,
- **Replace path prefix…** – point many clips to another folder at once,
- **Export clip table…** / **Import clip table…** – edit the clips in a spreadsheet (TSV),
- **Find package references** – every package that plays the selected clip.

Above the clips, **Motion blending** lists the blending spaces the package's clips blend with (aiming, turning while
riding ...); click one to open its **Blending** tab.

Edits are pending until **Ctrl+S** writes the package into your project; **Ctrl+Z** / **Ctrl+Y** undo and redo.

To give **one** character its own animations without touching the others, use step 3 of the
[New character assistant](New-Characters#step-3--animations).

## Customization and proportions

Open a character's customization file (`character/binary/customization/....paccd`, the `CustomizationFile` of its
appearance) and its **Customization** tab lists the decoration parameters by name (hair length, scar, skin glossiness
...), each with its value, default and range. Change a value and it is written into your project at once.

Open a skeleton variation (`character/binary/skeletonvariation/....pabc`, a body type's proportions) and its
**Proportions** tab lists every bone with its segment scale and length. Pick a bone, change its **Segment scale**
(x, y, z) or its **Length factor**, and **Apply to the bone**: the variation is written into your project with the bones
below it moved along. Mirrored variations (some player bodies, birds, dogs) cannot be edited yet.

Neither has been tried in the game yet.

## Where characters appear

Who appears where is set in [Spawns](Spawns). To put your character where a game character stands, use step 4 of the
[New character assistant](New-Characters#step-4--name-and-place) or **Put another character here…** on a placed NPC.
