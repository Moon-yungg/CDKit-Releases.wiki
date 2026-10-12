# More editors

## Skills

**Data** area (**Ctrl+4**) > **Skills**. The skill trees are grouped by character (Kliff, Yann, Damiane, Oongka) and by
faction or craft; double-click one to open it.

![A skill tree](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/skills.png)

The tree is laid out by **what needs what**: each branch is a block of its own, named after its first skills, and its
skills stand in columns from left to right – a skill to the right needs the one it is linked from. Links that a longer
chain already implies are left out. Click a skill: its whole chain of prerequisites and follow-ups lights up, everything
else steps back, and the right side shows its description, every level with its cost, what it requires and what it
unlocks. Skills linked to nothing in this tree are gathered under **Other skills**. **Game layout** switches to the
positions the game itself uses. Search a skill by name, internal name or key; the star marks favourites.

The skill trees are for looking things up: **This skill in the skill table** and **Its knowledge** open the rows where
values can be changed (see [Data tables](Data-Tables)).

## Knowledge

**Data** area > **Knowledge** – the entries the player learns about people, places and things, grouped as in the game
(notes, places, quests …).

![A knowledge entry](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/knowledge.png)

- **Properties**: *Blocked*, *Shown in knowledge UI*, *Show alert*, *Legendary animal*, *Use alert description*,
  *Default entry*.
- **Localized details**: name and description of every level, per language or for all.
- On the right: the picture, its keys, the **quests that reference this entry** and related entries.
- **Create knowledge…** (+ in the navigator) makes a new entry with an internal name and the name of its first level;
  it is written into your project at once. Changes to an existing entry are saved with **Ctrl+S**.

## Mod and start screens

**Project** area > **Build** > **Mod & start screens...** (or the start page). Your mod's name, author, version, URL and
description, and your own **start screens**: boot splash, the intro clips, the title screen, the loading logo and
background, title and loading music, the portal at the end of the loading scene and a voice over it, plus the colours
and fog of the world-entry scene. Each slot shows whether it uses the game's own content or your file, with **Choose…**,
**Play back** / **Show** and **Reset**. The build turns them into game files. See
[Projects and version control](Projects-and-Version-Control#mod--start-screens).

## Audio

Open a sound or voice file (`.wem`, `.bnk`) in [Game files](Game-Files) to play it – a sound bank lists the sounds inside.
In the quest designer, **Dialogue > Voice files** plays every line in every voice language and **Replace from MP3…** puts
in your own recording.

## Clothing, action charts and models

See [Characters and NPCs](Characters-and-NPCs) for clothing and action charts, [Game files](Game-Files) for the model,
collision and hex editors, and [Placing objects](Placing-Objects#building-your-own-prefabs) for the prefab structure
editor.
