# Quest designer

The quest designer reads a quest from top to bottom like a story – who starts it, what the player has to do, what
happens next – and lets you change every part of it: texts, goals, rewards, dialogue, scenes and conditions. You can also
create new quests.

![The quest designer](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-designer.png)

## Opening a quest

1. **Ctrl+5** – the **Story** area. The navigator's **Quests** section lists every quest (with a small cover), grouped as
   its **Group by** switch says (see below). Search by name, internal name or key: the list opens every group it finds
   something in.
2. Click a quest to preview it, double-click to keep the tab. Several quests can be open side by side.
3. **Ctrl+P** with `q:` finds a quest from anywhere: `q: face behind`.
4. Right-click a quest (or open **More** in its tab) for **Duplicate quest** – a copy with all its objectives, named
   `<internal name>_Copy`, opened in its own tab – and **Delete quest** for a quest your project added (the game's own
   quests stay). Both are quest edits like any other: pending until **Save**, and the message that follows has
   **Undo** (also **Ctrl+Z**).

Without an open project the designer is read-only; a banner offers **New project…** and **Open project…**.

### Group by

The groups come from each quest's own data, never from its name, so a renamed quest or one of your own lands where the
game would put it. The editor remembers your choice.

| Mode | Groups |
| --- | --- |
| **By story** | **Main story** (by chapter) · **Side stories** · **Regions & factions** (by region, then **Forts** or the faction whose page the quest is on) · **Challenges**, **Activities & services** (shops, church, witch, trade, research, minigames, police, weather) and **Background** (schedules, animal encounters, one-time events; closed at first), each by the game's quest group · **Other** |
| **By region** | the territory the quest takes place in, then the area |
| **By faction** | the rows of the quest log's faction page, then the faction |
| **By game group** | the game's own quest groups and **More quests** (the list as it was before) |

A quest's region is where its stages spawn (their faction node), else where it starts; a quest without a place of its own
(a fort's reconstruction) takes the region of the quest it follows. Your project's new quests stay on top under **New in
the project** and also appear in their group. `cdkit-cli quests groups --stats` prints the same grouping with counts.

## The words the designer uses

The designer uses the game's own structure:

| Term | What it is |
| --- | --- |
| **Chapter** | A group of quests in the quest log ("Howling Hill") |
| **Quest** | One entry of the quest log |
| **Objective** | One step the quest log shows ("Talk to Marius") – objectives can follow each other or run side by side |
| **Step** | What actually completes an objective – its **goal** ("finish the scene Duane", "win the horse race") |
| **Stage** | A scene, spawn or event an objective plays |

## The toolbar

**Save**, **Discard**, undo, then **Edits go to**: *English only* (the editor language) or **All languages** for text
changes. The save state ("all saved", or how many quests have pending edits) and **More** (**New quest…**). Below: the
**title** (editable, with **文A** for all languages), the cover, the chapter and – outside the Story tab – the **quest
chain**: the quests before it, this one, the quests after it (click to open them).

## Story – the main view

The quest reads from top to bottom:

- **Begins** – which quest comes before it, and *quest chain and settings* to change when it becomes available.
- **The objectives**, in the order the game plays them, with a sentence between them that says how the story goes on:
  *once it is done*, *then 3 objectives at the same time, in any order*, *once all of them are done*, or a condition.
- **Quest done** – and which quest follows.

A folded objective shows its name and what the player has to do. Click it to unfold it into sentences: what the player
reads, when it starts, for each step *done when …* and the stages it plays, the reward, options and what follows.

**Every underlined word can be changed.** Click it and the **Objective** part of the inspector opens at exactly that
setting, scrolled into view, focused and briefly highlighted:

| Click in the story | Opens |
| --- | --- |
| what the player reads | the **Texts**, the name field focused |
| **change links** | **How "…" fits into the quest**: what comes before and after, *once done* or *together*, a condition, a delay |
| a step's *done when …* goal | that step's goal form (pickers for the common kinds of goal, or any game event) |
| a step's **N game rule(s)** | that step's rules, one by one |
| **+ add a reward** | the **Add reward** dialog; an existing reward opens the reward list (quantity, chance – reputation and affinity can be negative; a set that picks one entry shows "one of these"; the drop set's name and the open button beside each item, knowledge or character open it in its own tab, **Alt+Left** comes back) |
| the options (*none (required, no time limit)*) | **Options** |
| what follows (*Starts with it: …*) | the link to that objective under **Leads to** |
| **task settings** (with **Technical details**) | the task settings |

The inspector then shows **only that part** (a step's goal or rules: only that step). Clicking an objective's card
(or **Edit in the inspector** in its menu) shows its **overview**: one row per part with what it holds – the texts,
**Done when** with each step and its goal, the reward, the options and what comes before and after. A row opens only
that part or step. The path at the top (*objective › part › step*) leads back: click a level, **Overview**, or press
**Alt+Up**. **All settings** shows every part at once; their headings fold, and folded parts stay folded.

Clicked before the objective's details are read, the inspector shows the objective at once and jumps to the setting as
soon as its details arrive. Without a project the inspector shows everything read-only and says why.

### Steps, map marker and trigger area

An objective is done through its **steps** (the inspector lists them under **Done when**):

- **+ Step** adds a step (e.g. talk, then hand over an item), **Step name** renames it, **Remove this step** removes it.
- The **time limit** belongs to the step; optional and the repeat condition show with **Technical details**.
- **Map marker** – where the map and the compass point while the step runs: **none**, **at a place…** (picked on the world
  map), **where a character stands…**, or as the game data sets it. A step copied from a game objective still points at
  its template's place – the designer warns about that. **Marker and trigger data** below it lists every part of the
  marker by name (icon, guide text, target stages, route guidance …) and the step's trigger shape (shape type, position,
  rotation, size), for reading.
- **Trigger area** – for "Reach the objective's area": **Pick on the world map** with a size, or **Copy from an
  objective…**.
- A "Finish a conversation" goal offers the quest's **Conversation** keys or a new one, and **New conversation…** creates
  the conversation itself (see Dialogue below).
- A **Play a mini game (win, lose)** goal reads as a sentence (*Win the mini game ArrowShot*, *Lose …*, *Finish …*,
  *with 3 players*, *against …*). Its form has the mini game (**Choose…** under **What**), the **Outcome** (**The player
  wins**, **The player loses**, **Either outcome**), the **Players** at a card table (Seotda, JitgoTtaeng; empty = any)
  and an opponent under **Who** (**Choose…** picks a character; empty = any opponent). A condition with more in it
  stays editable as an expression. A counted step whose loss resets the count (e.g. the archery contest) reads as
  *Win the mini game ArrowShot 3 times in a row*; its rules stay below, one by one. Who wins a round is decided by the
  game itself, not by the data.

### Checks

The designer checks the quest all the time and says what would keep it from working in the game: an objective nothing
leads to, a step without a goal or without its conversation, a conversation partner that is not unique or placed
nowhere, a "reach the area" goal without a trigger area, own lines without their string entry, a full faction row, a
quest that nothing starts. They appear on the story cards, as **n problem(s)** in the toolbar and at the top of the
**Changes** tab under **Checks**, each with **Show**.

![The checks on the Changes tab](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-checks.png)

**…** on an objective (or right-click): make it the first objective, change its type, lead to another, add a stage, move,
remove. Where several objectives lead into one, **wait for all of them** / **stop waiting for all** switches whether the
next one waits for all of them.

**Changing the order:** when the objectives run one after another, drag a card by its title onto another card (a line
shows whether it goes above or below), or press **Alt+Up** / **Alt+Down** on a card. The steps of an unfolded objective
move the same way when they run one after another: drag a step, press **Alt+Up** / **Alt+Down**, or right-click it for
**Move up** / **Move down**. CDKit links them anew in the new order; every drop is one step you can undo (**Ctrl+Z**).
Objectives or steps that branch or run side by side keep their order (change their links instead).

The **Used by** tab lists what refers to the quest: other quests that follow it or whose conditions name it, chapters,
and more (see [Search](Search#used-by)).

### Adding objectives

**+ Objective** at the top of the story:

- **New objective...** – a name, a description and the goal, e.g. *talk to a character*, *reach a place*, *defeat*,
  *collect*. CDKit builds a clean objective with one step.
- **From a template (search all game objectives)…** – a deep copy of any objective of the game, with its steps, stages and
  rewards, filtered by *simple*, *has a scene location*, *has a spawn area* …

An empty quest offers **Add the first objective...**.

### The diagram

Tick **Diagram** to see the objectives as a flow chart beside the story. A solid line means "once the previous one is
done", dotted "together with it", dashed "if …" a condition. Click a box to select the objective; drag from the lower
handle of one box onto another to link them; **Delete** removes a selected link. The **Legend** explains the lines.

## Stages, Dialogue, Settings, Changes

- **Stages** – the stages grouped by the objective that plays them. **Choose scene…** switches a stage to another of the
  game's scenes; the scene's location and spawn area fly the World tab there; **+ Stage** copies a stage template (on a
  container objective it goes to its first step) and takes **Initial dialogue lines**, one per line, for a scene that
  starts with a conversation; **Remove stage** takes one out again.
  A stage you copied shows its **Stage chart**: the states its scene runs (the start state marked), what each state
  waits for before it moves on, and the calls it makes on entering, while it runs and on leaving (camera, letter box,
  fades, guide texts, triggers ...). Change a call's values in place; **Add state…** adds a state (a copy of the open
  one, without its branches and calls), **Add branch…** lets a state go to another one and asks what it waits for: a
  button press (*KeyGuidePanel* / *UiCommonB2* by default), the end of the target state's timeline, a condition (for
  example `Player.CheckEnterTrigger(Trigger_00)`), or what the copied branch waited for; **Leads into another stage**
  hands the scene over to another stage (its key and the state it starts in there). **Add value…** adds a value the
  stage's conditions can test (yes / no or a whole number, with its starting value); the stage's values are listed under
  the buttons. **Add call…** adds a call on entering, while it runs or on leaving;
  branches and calls are removed with their delete buttons. The scene copy is saved into your project. Not tried in
  the game yet.
- **Dialogue** – every spoken line, filterable by speaker, with **文A** per line. **New conversation…** creates a whole
  conversation for a step: **Completes the step**, **Who speaks** (a unique character), **Opening line** and **Then** –
  every line gets its own text in all languages and the string entry the game needs. **+ Line** adds a line to the
  quest's own conversations. Editing a line of one of the game's own conversations gives it a new key of your project
  (the game would keep its own text for the old key); a notice says so. **Voice files** plays each line in every voice language; **Replace voice…** accepts MP3/WAV/M4A/WMA (converted to the game's voice codec) or a ready WEM. **Export voice script…** writes all lines as a table for voice actors. **Talk entry data** under a
  conversation lists the whole entry by name for reading: its type, conditions, speakers and per line the speaker,
  play time and pause after the line. **Play scene** opens a cutscene in its
  own tab with the actors, their animations, voices, subtitles and the game camera.
- **Settings** – in the quest log (description, chapter, kind; main story or side quest offers to set the stages'
  priority too), **How it starts** (below), repeatable, the **quest chain** (**+ Quest before** / **+ Quest after**, with a condition per following quest and whether it starts on
  success or when the quest ends otherwise – the latter with Technical details), the **cover** (choose an image and crop
  it, or **Own cover image…** / **Own quest icon…**, which leave the shared game texture alone), the start location and the
  quest giver (changing it changes every speaker and line of its conversation).
- **Doors** – doors of your project that this quest opens; see [Doors](#doors) below.
- **Changes** – everything your project changes in this quest, saved and not yet saved.

**Technical details** (checkbox next to the tabs) adds internal names and keys, the game rules behind simple goals, the
**Conditions** tab and *Table row* buttons that open the raw rows.

### How it starts

![Settings: how the quest starts](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-settings.png)

A quest starts after the quest before it, or as a faction quest on the quest log's faction page. **How it starts** shows
both: the **Faction** (**Choose…**, or **New faction…** with a name, a description, the row of the faction page and a
picture for its tile – a row holds at most 18 factions with quests), whether it starts **immediately**, and **Starts
when** – the condition. A warning appears when nothing would start the quest.

## Doors

![The Doors tab](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-doors.png)

A door that stays locked until the quest gets far enough, or until the player uses a key the quest hands out. The game
has this built in: CDKit places one of the game's **lockable doors** as your project's own and tells the game what
opens it.

The **Doors** tab lists the doors of your project that this quest opens (**All doors of the project** shows every one),
with what opens them and where they stand. **Show in the world** flies the World tab there; **Remove door…** takes one
out again (a key stays in the project, it may already be a reward).

**New door…** opens a dialog:

![New door](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-door-new.png)

- **Door** – **Choose…** one of the game's 48 lockable doors (single doors, double doors, arches, gates).
- **Place** – type x, y, z or **Pick on the world map**; **Turn (degrees)**; **Put it on the walkable ground** sets the
  height to the ground characters walk on there (in towns the paving lies above the terrain).
- **Opens**
  - **When a step of this quest is complete** – choose the step; the door opens when that step is done;
  - **With a new key the quest hands out** – the key's name and description (in every language), **Reward of** which
    objective, and whether it is **Used up when the door opens**;
  - **With an item** – any item of the game or your project.
- **Door name** – the door's name in the game data; the suggestion fits.

**Create** writes everything at once – the key, what opens the door, the door in the level of its place – or nothing;
**Undo** in the message takes it back. The door goes into the smallest level cell of its place (never the sector's
main file: a mod that changes that file breaks every door in the sector).

> A door stands on its own, without a wall: put it in a doorway or an archway. Like the game's own doors it opens from
> one side without a key - lock it from the side the player comes from. A door opened by a step opens when that step is
> **complete**, not when it starts.

On the command line: `cdkit-cli quest-door` (see [Command line](Command-Line)).

## Translations (文A)

Next to every text there is a **文A** button: all languages of that text side by side. Each language keeps its own text;
**Fill empty with …** copies your text into every language that has none. A language left empty shows no text in the
game.

## Conditions

Many things only happen *if* something is true (another quest is done, the player has an item, it is night). Conditions
are shown as readable sentences with in-game names. Open one to build it with **and / or / not** from the game's
functions, or type the game's own expression – CDKit checks it while you type.

**Browse all conditions…** on the **Conditions** tab opens the conditions the game itself ships (the rows of
`conditioninfo`, at most 200 per search): search by name or by a part of the expression, and click a row to copy its
expression as a starting point for your own.

## New quests

**More > New quest…** starts a new, empty quest with the settings and chapter of the quest you are in; the dialog warns
when nothing would start it. Give it a title, add objectives, and link it into the chain (**Settings > + Quest before**)
or give it a faction (**How it starts**). The fastest way to a complete quest with your own quest giver is the assistant:
[Your first quest](Your-First-Quest).

## Saving

Quest edits stay **pending** until you save – the quest tabs with edits show a `*`, the toolbar says how many quests are
affected. Because one edit can touch several quests (a link between two quests, a new quest after another), **Save**
(**Ctrl+S** in any quest tab) saves the edits of **all** quests, and **Discard** drops all of them. **Ctrl+Z** undoes step
by step – also steps already saved. Covers and voice files are written into the project at once.

## Limits

- Scenes (cutscenes) themselves cannot be edited; a stage can point to another existing scene. Of a copied stage's
  chart, states, branches (on a button, the timeline's end, a condition, into another stage), values and calls can be
  added and changed; conditions that use the stage-only functions (`Timeline.…` other than the end, `Player.Macro`)
  cannot be typed in.
- New dialogue lines have no voice until you add one with **Replace voice…**; choose an audio file or an encoded WEM. The game keeps its own recordings for
  its own lines.
- Changing a shared cover image changes it for every quest that uses it – use **Own cover image…** instead.
- A new faction goes into one of the six existing rows of the faction page; a seventh row cannot be made yet.
- A game drop set used as a reward is copied before your first change, so other quests keep theirs.
