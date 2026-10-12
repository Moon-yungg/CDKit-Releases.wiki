# Quest designer

The quest designer reads a quest from top to bottom like a story – who starts it, what the player has to do, what
happens next – and lets you change every part of it: texts, goals, rewards, dialogue, scenes and conditions. You can also
create new quests.

![The quest designer](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-designer.png)

## Opening a quest

1. **Ctrl+3** – the **Story** area. The navigator's **Quests** section lists every quest by chapter (with a small cover),
   your favourites first. Search by name, internal name or key.
2. Click a quest to preview it, double-click to keep the tab. Several quests can be open side by side.
3. **Ctrl+P** with `q:` finds a quest from anywhere: `q: face behind`.

Without an open project the designer is read-only; a banner offers **New project…** and **Open project…**.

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
setting: the texts, the goal (with pickers for the common kinds of goal, or any game event), the links to the next
objectives (*once done* or *together*, a condition, a delay), the rewards (quantity, chance), the options (optional, time
limit, repeatable).

Warnings tell you when something cannot work: an objective that nothing leads to (it never starts), one with no goal, or
a quest whose branches never come together (it would stay open).

**…** on an objective (or right-click): make it the first objective, change its type, lead to another, add a stage, move,
remove. Where several objectives lead into one, **wait for all of them** / **stop waiting for all** switches whether the
next one waits for all of them.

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
  game's scenes; the scene's location and spawn area fly the World tab there; **+ Stage** copies a stage template.
- **Dialogue** – every spoken line, filterable by speaker, with **文A** per line. **+ Line** adds a line to the quest's
  own conversations. **Voice files** plays each line in every voice language; **Replace from MP3…** puts in your own
  recording. **Export voice script…** writes all lines as a table for voice actors. **Play scene** opens a cutscene in its
  own tab with the actors, their animations, voices, subtitles and the game camera.
- **Settings** – in the quest log (description, chapter, kind), in the game (when people talk about it, repeatable), the
  **quest chain** (**+ Quest before** / **+ Quest after**, with a condition per following quest and whether it starts on
  success or when the quest ends otherwise), the **cover** (choose an image, crop it), the start location and the quest
  giver.
- **Changes** – everything your project changes in this quest, saved and not yet saved.

**Technical details** (checkbox next to the tabs) adds internal names and keys, the game rules behind simple goals, the
**Conditions** tab and *Table row* buttons that open the raw rows.

## Translations (文A)

Next to every text there is a **文A** button: all languages of that text side by side. Each language keeps its own text;
**Fill empty with …** copies your text into every language that has none. A language left empty shows no text in the
game.

## Conditions

Many things only happen *if* something is true (another quest is done, the player has an item, it is night). Conditions
are shown as readable sentences with in-game names. Open one to build it with **and / or / not** from the game's
functions, or type the game's own expression – CDKit checks it while you type.

## New quests

**More > New quest…** starts a new, empty quest with the settings and chapter of the quest you are in. Give it a title,
add objectives, and link it into the chain (**Settings > + Quest before**). A complete walk-through with your own NPC:
[Your first quest](Your-First-Quest).

## Saving

Quest edits stay **pending** until you save – the quest tabs with edits show a `*`, the toolbar says how many quests are
affected. Because one edit can touch several quests (a link between two quests, a new quest after another), **Save**
(**Ctrl+S** in any quest tab) saves the edits of **all** quests, and **Discard** drops all of them. **Ctrl+Z** undoes step
by step – also steps already saved. Covers and voice files are written into the project at once.

## Limits

- Scenes (cutscenes) themselves cannot be edited; a stage can point to another existing scene.
- New dialogue lines have no voice until you add one with **Replace from MP3…**.
- Changing a shared cover image changes it for every quest that uses it.
- A game drop set used as a reward is copied before your first change, so other quests keep theirs.
