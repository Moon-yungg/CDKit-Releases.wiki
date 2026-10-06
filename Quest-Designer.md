# Quest designer

The quest designer shows a quest as a diagram of its objectives and lets you change texts, objectives, rewards,
dialogue and conditions – or create new quests.

![The quest designer](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/quest-designer.png)

## Opening a quest

1. Click **Quests** in the workspace bar (**Ctrl+9**).
2. The list on the left shows all quests by chapter. Filter by name.
3. Click a quest – it opens in the quest designer.

Without an open project the quest designer is read-only; a banner offers to create or open a project.

## The header

- **← / →** go back and forward between quests you opened.
- The **title** can be edited directly.
- On the right: how many changes are pending, **Undo**, **Discard**, **Save to project** (**Ctrl+S**) and **…** (more:
  **New quest...**).
- **Edits go to**: whether text changes apply to **your editor language only** or to **all languages**.

## Flow – the objectives

The **Flow** tab draws the objectives (the steps of the quest) as boxes; arrows show which objective follows which.
Click a box to edit it on the right; right-click for actions (make it the first objective, link it, add a stage, remove
it). **Ctrl+wheel** zooms, **Fit** shows everything.

**+ Add objective > From a template** creates a new objective from any objective of the game – filter by simple ones,
ones with a location, with rewards, timed or optional.

The editor on the right has four tabs:

| Tab | What you set |
| --- | --- |
| **General** | Name, task text, text when done, time limit, optional, whom to talk to, and what completes the objective |
| **Leads to** | Which objective comes next (**+ Link**) |
| **Stages** | The scenes and log texts of the objective |
| **Rewards** | Items, knowledge, reputation or affinity the player gets (**+ Reward**) |

**Show on the map** jumps to where the objective takes place.

## Stages, Dialogue, Settings, Changes

- **Stages** – all stages of the quest in one list.
- **Dialogue** – every spoken line. The pencil edits a line, **+ Line** adds one. **Voice files** lets you play the
  recordings in any voice language and **Replace from MP3...** with your own recording. **Preview scene** plays a
  cutscene with its actors and camera.
- **Settings** – description, chapter, type, whether it is repeatable, when it is available, where it starts, the
  **quest chain** (**+ Quest before** / **+ Quest after**) and the **cover image**.
- **Changes** – everything your project changes in this quest, saved or not yet saved.

## Translations (文A)

Next to every text there is a **文A** button. It opens all languages of that text side by side. Each language keeps its
own text; **Fill empty with …** copies your text into every language that has none. A language left empty shows no text
in the game.

## Conditions

Many things only happen *if* something is true (e.g. another quest is done). Conditions appear as text such as
*always (no condition)*. Click **+ Condition** or **Edit** to build one with **and / or / not**. Experts can type the
game's own expressions under **Advanced**; CDKit tells you whether it **Compiles**.

## New quests

**… > New quest...** copies an existing quest as a starting point. Choose an internal name, a title and which quest comes
before it, then change everything you like.

## Saving

Changes stay **pending** (the header shows how many) until you click **Save to project**. **Undo** goes back step by
step, **Discard** throws away everything not yet saved. Then [build and install](Building-and-Installing) as usual.

## Limits

- Cutscenes themselves cannot be edited; a stage can only point to a different existing scene.
- New dialogue lines have no voice recording unless you add one with **Replace from MP3...**.
- Changing a shared cover image changes it for every quest that uses it.
