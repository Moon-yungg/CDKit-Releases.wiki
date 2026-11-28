# Your first quest

The **quest giver assistant** builds a complete quest of your own in five pages: a character in the world asks the
player for help, the player talks to them, does a task, comes back and gets a reward. Everything it writes follows the
recipe that was **tried in the game** (October 2026): a unique quest giver at a shop counter, a faction quest that is
available at once, conversations with your own lines, map markers.

Open it with **Project > New quest with a quest giver…**, the tile on the start page, the command palette, or the
person icon in the **Story** area's quest list. You need the game data and an open project.

## How quests start in Crimson Desert

Knowing this helps to understand the assistant's choices:

- **A conversation never starts a quest.** Talking to someone completes a *step* of a quest that is already running.
- A quest starts either **after the quest before it**, or as a **faction quest** – the quests listed under a faction
  on the quest log's faction page (for example *Hernand Requests*). Faction quests can be available at once.
- So the recipe is: a faction quest that is available at once, whose **first objective is "talk to …"**.

## 1. Quest giver

![Page 1: who gives the quest](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-giver-1.png)

*Who gives the quest?*

- **A new character**: a name, and a look – **Look like a game character…**, **Look like <name>** (the character whose
  place it takes), or a character model your project already has. Or **A character of the project**.
- **Where it stands: it takes the place of this game character** – choose from **Shop counters**, **Daily routines**,
  **Scenes** or all, with a search box (the first 2000 matches are listed: type to narrow it). Shop counters are the
  place confirmed in the game.
- **At a point of its own…** – pick world coordinates on the map and (optional) a patrol loop size. The quest gets a
  stage of its own that places the giver there; no game character's place is taken, so nothing else in the world moves.
  Standing givers (without a patrol loop) run under the continuous `Gate_Entrance` quest (1000136), ensuring the NPC is
  present in the world even before the quest is accepted.
- **Behaves like** – its AI and what it does at its place. **It must be unique**: the game offers quest conversations
  only with unique characters. The assistant offers only those.

## 2. Quest

![Page 2: the quest](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-giver-2.png)

- **Title** and **Description** – what the quest log shows.
- **Faction** – whose tile on the faction page lists the quest: **The template's faction**, **Another faction**, or
  **New faction…** with a name, a description, the row of the faction page and a picture. A row holds at most **18
  factions with quests**; the assistant shows how many a row has.
- **Start** – **Available at once** (the faction starts it as soon as the game reaches it), or **After this quest is
  complete**.

## 3. Story

![Page 3: the story](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-giver-3.png)

The objectives in the order the player does them; each starts when the one before is done.

- The first is always **Talk to the quest giver**: a name for the quest log, an **Opening line** and what the giver
  says **Then**. Every line gets its own text in every language (no voice recording).
- **Add objective**: **Talk to the quest giver again**, **Obtain an item**, **Hand over or use up an item**, **Kill
  enemies or animals**, **Reach a place** (a trigger area picked on the world map), **Learn knowledge** or **Mount a
  horse or another mount**. **How many
  times**, move up, move down, remove.
- **Reward (on the last objective)**: an item, knowledge or reputation, with an amount from … to.

## 4. Map markers

![Page 4: map markers](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-giver-4.png)

For each objective, where the map and the compass point while it runs: **where <giver> stands**, **at a place…** (the
place to reach for an area), or **none**.

## 5. Summary and create

The last page lists everything that will be written. **Create** writes it into the project **in one step – or nothing**
if any part is refused. Afterwards:

- **Open in the quest designer** – the quest with its objectives, ready to be refined
  ([Quest designer](Quest-Designer)). Its checks should report no problems.
- **Save and play** – the World tab flies to the giver's place and the [Play panel](Play-Mode-and-Live-Preview)
  opens; it asks before it writes anything into the game.
- **Undo** – takes the whole creation back, as long as you have not changed the files since.

![The new quest in the quest designer](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-giver-done.png)

## Test it in the game

1. Close the game, then **Save and play** (or **Project > Install current mod** and start the game). Back up your save
   first.
2. At the giver's place: your character stands where the game character stood and offers a conversation ("Hear the
   request" or similar).
3. The quest is listed under its faction; the marker points at the giver.
4. Do the objectives – the marker moves on, the second talk shows your lines – and the reward is paid out.
5. Switch the project off afterwards (**Project > Disable current mod**) if you want the original game back.

## A door for the quest

After creating the quest you can add doors on the quest designer's **Doors** tab: a door that opens when a step is
reached, or one that opens only with a key the quest gives as a reward. See [Quest designer](Quest-Designer#doors).

## Doing it by hand

Everything the assistant does is also available on its own in the [quest designer](Quest-Designer): **New quest…**,
**How it starts** in Settings, **New conversation…**, the **Map marker** of a step, **New faction…**, **Own cover
image…**. And on the command line: `cdkit-cli quest-giver <spec.json> --project <dir>` creates the same quest from a JSON
description (see [Command line](Command-Line)).

## Limits found in the game

- **Combat objectives must stay outside safe zones**: Hostile enemies for defeat objectives must be placed well away
  (at least 60m+) from city/settlement safe zones (such as Hernand North Gate). Fighting and weapons are disabled inside
  safe areas; enemies chasing the player into a safe zone become unkillable and soft-lock the mission.
- **Stage header matching**: Every custom NPC stage must have its pivot and bounding boxes mirrored byte-exact in
  `sequencerstageheader.paseqh`. If missing or pointing to the wrong bounds, the engine's streaming culler will never spawn the stage.
- **The quest giver must be unique** and must stand somewhere; a giver placed in a daily routine or a scene works
  differently and is only warned about.
- **Own dialogue lines** need their own string entries (CDKit adds them). A mod's text or voice for an **existing** line
  is ignored by the game – edited game lines get a new key automatically.
- At most **18 factions with quests** fit in one row of the faction page; a 19th made the game quit before the main menu.
  The page has six rows.
- Save games store the keys of running quests. What a save does when the mod is removed while such a quest is running
  is not tested yet – finish or abandon the quest first to be safe.

More background: [How mods work](How-Mods-Work).
