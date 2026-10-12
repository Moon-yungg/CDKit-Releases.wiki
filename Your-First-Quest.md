# Your first quest

This guide builds a small quest of your own: a new character in Hernand asks the player for help, the player talks to
him, does a task, and the quest completes. Everything on this page was **tried in the game** (October 2026).

You need an open project and the game data. Read [Quest designer](Quest-Designer) first if you have not used it yet.

## How quests start in Crimson Desert

Knowing this saves a lot of time:

- **A conversation never starts a quest.** Talking to someone only completes a *step* of a quest that is already running.
- A quest starts either **after the quest before it** (the quest chain), or as a **faction quest** – the quests listed
  under a town or faction in the quest log (for example *Life* in Hernand). Faction quests can be available from the
  start.
- So the usual recipe is: a faction quest that starts at once, whose **first objective is "talk to …"**.

## 1. The character

The player needs someone to talk to. Two rules from the game:

- **The character must be *unique*.** Every character the game lets you talk to in a quest is unique; without it the
  character offers no conversation and the map marker lands somewhere else. CDKit takes this setting from the character
  your NPC **behaves like** – so choose one who talks to the player, such as a merchant or a quest giver.
- **The character must stand somewhere.** The simplest place is the spot of an existing character, for example a shop
  counter.

**With your own model:** use the [New character assistant](New-Characters) (**Characters** area > **New character**):
model, role (*Or exactly like this game character*: a merchant), animations, then in step 4 **It takes the place of this
game character** – e.g. a smith's counter in Hernand.

**Without a model** (the game's look of another character), on the [command line](Command-Line):

```
cdkit-cli npc --project <project> --internal CdkitBrann --name "Brann the Ember Smith" --behaves-like 441 --appearance <app_xml of a game character>
cdkit-cli spawns --at -10637,-3849 --swap <key of the new NPC> --project <project>
```

The second command puts him where the nearest shop keeper stood (here: the smithy in Hernand).

## 2. The quest

1. **Ctrl+3** (**Story**), open a small faction quest of the region you want – its settings and faction come along.
2. **More > New quest…** creates an **empty** quest with those settings in the same chapter. Give it a title.
3. **Settings**: write the description the quest log shows.
4. To make it available **at once**, turn on **Technical details**, click **Table row** and set the quest's
   `_factionStateData#0` to `0` (on the command line: `cdkit-cli row questinfo <quest> _factionStateData#0 0 --project
   <project>`).

## 3. The objectives

1. **+ Objective > New objective...** – name *Talk to Brann*, goal **Finish a conversation**.
2. **+ Objective > New objective...** – name *Bring three iron ingots*, goal **Hand over or use up an item**, item
   (an ingot, for example), 3 times. (Or any other goal: kill, reach an area, buy, craft …)
3. Check the story: *Begins on its own*, objective 1, *once it is done*, objective 2, *Quest done*.

## 4. The conversation

The talk needs a conversation with the character as speaker, and lines of text.

- **New lines** for an existing conversation: **Dialogue > + Line**. Each new line needs its own entry in the game's
  string list (`localstringinfo`) – CDKit adds it for you, and the **build warns** if one is missing. Without it the
  conversation stops right after the camera zooms in.
- A line has no voice until you give it one (**Replace from MP3…**). The game plays voice files named after the line's
  key, so your own lines can have your own recordings.
- A text or voice file of the mod for an **existing** line key is ignored by the game – only new keys are taken.

For a brand-new quest the conversation itself is copied from another quest and pointed at your quest, step and
character; this is still a command-line job – the exact commands are in the developer notes
(`docs/modding/custom-quests.md` in the CDKit sources).

## 5. Rewards and the map marker

- **Reward:** click *+ add a reward* on the last objective – an item, knowledge, reputation or affinity, with quantity and
  chance.
- **Map marker:** an objective copied from a game objective keeps the marker of its template (it may point at the wrong
  place). Set it to your character's position or switch it off in the objective's table row (`_uiDesc`, technical).

## 6. Build, install, test

1. **Ctrl+S**, then **Ctrl+Shift+B** – the build lists warnings in **Problems** (for example a line without its string
   entry).
2. **Install into the game…**, start the game, load a save.
3. Open the quest log: your quest is under its faction. Go to the character – he offers the conversation next to his
   shop – talk, finish the task, and the quest completes.

## Limits found in the game

- At most **18 factions with quests** fit in one row of the faction quest overview; a 19th made the game quit before the
  main menu. An own faction with its own tile and picture works, in an existing row or an own one (the overview has
  six rows).
- Save games store the keys of running quests. What a save does when the mod is removed while such a quest is running
  is not tested yet – finish or abandon the quest first to be safe.

More background: [How mods work](How-Mods-Work).
