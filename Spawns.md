# Spawns

Spawns decide **which creatures and people appear where, when and how many**: wolves in a forest, birds in the sky, fish
in a lake, passers-by on a road, patrols of a faction. They live in the **World** area (**Ctrl+3**) > **Spawns**.

![A faction patrol in the Spawns editor](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/spawns.png)

The Spawns section has two pages.

## Who spawns

The spawn rules of the game, filtered with the chips **Wild animals**, **Birds and flying**, **Fish**, **Passers-by and
wagons**, **Called from bushes**, **Spawning pools**, **Faction patrols** and **Character groups**. Search for creatures
or places, e.g. `wolf` or `Hernand`, and click a rule – it opens as a tab.

A rule has one or more **time slots**. For each you set:

- **Time** – the hours of the day (start to end),
- **Density** – one creature every … metres, and **At most … at once**,
- **groups** of creatures, each with its own chance – **+ Another group** adds one.

**Faction patrols** have **parties** with a **Spacing** between them on the route (**+ Another party**). **Add…** adds a
character or a group (one of its characters at random). **Character groups** have **Members** and show where they are
used.

Every change is **written into your project at once** – a message says *Saved* and offers **Undo**; **Ctrl+Z** in the tab
works too, **Ctrl+Y** (or Redo in the toolbar) does the change again, and the **History** tab lists every change.

## Where they spawn

The places in the world: **Spawn markers**, **Faction nodes** and **placed NPCs**, searchable by name and filterable by
character. Click one to see its details in the inspector's **Spawn** part, with:

- **Fly there** – the World tab moves to it,
- **Put another character here…** – a placed NPC becomes another character, for example one you created with the
  [New character assistant](New-Characters). This is how your own NPCs get a place in the world.
- **Daily routine** – for an NPC with a daily routine, the times of its stops and how long it stays at each can be
  changed right in the routine table (Enter saves into the project). The routine keeps the game's order: a stop
  cannot start before the previous one. Not tried in the game yet.
- whether the **normal game** shows this place (or only some quest state: a *variant*), and the **other places** of the
  same character – a named NPC stands at one of them at a time, depending on the hour and the story. Click one to go
  there.

## Spawns in the views

- In the World tab, **Layers > Spawns** shows the markers coloured by kind, placed NPCs in violet, faction nodes as
  rings, faction roads and patrols. A click on a post selects it, just like in the list.
- **Layers > Characters** draws the characters themselves as their models, at the time of day you choose – see
  [World editor: Work modes](World-Editor#work-modes). A click on a character selects its entry here.
- On the **World map** the **Spawns** option shows the same on the 2D map, plus territories and regions; the character
  filter shows only where a certain character spawns.
