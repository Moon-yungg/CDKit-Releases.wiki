# How mods work

What CDKit does with your project, why it is safe, and what is known about the game. You do not need this page to use
CDKit – but it answers most "why" questions.

## Packages, not changed files

Crimson Desert reads its data from **packages** (pack groups `0000`, `0001`, … in the game folder). A small index,
`meta\0.papgt`, lists them in order; for every file the game takes the first package that has it.

A CDKit mod is **one more package** (`<game>\<your group>\0.pamt` + `0.paz`) entered at the **top** of that list. The
game then finds your version of a file first. The game's own packages stay as they are; to load yours, CDKit changes a
few small game files:

- `meta\0.papgt`, the package list: your mod's entry. CDKit keeps a backup of the list in `%LOCALAPPDATA%\CDKit\backups`
  on every change.
- `meta\0.pathc`, the texture header list: only for replaced textures that need other values. The game's values are kept
  in `<game>\<your group>\pathc_restore.txt` (and the unchanged file once as `0.pathc.clean` in the backups folder).
- A base package's index (for example `0015\0.pamt`): only when your project changes a sector root level. One letter of
  the name of the game's copy is changed so the game loads your copy instead of both
  ([Sector levels](World-Editor#sector-levels)); the original letter is kept in `<game>\<your group>\pamt_restore.txt`.

**Uninstall** puts all of it back. Steam's **Verify integrity of game files** restores the original files and removes all
mods.

### After a game update

An update can replace the package list or a base package index on its own. CDKit checks this every time it starts: when
the game files no longer match what it installed, it lists what is wrong and offers **Reinstall mods** (put them back as
installed) or **Remove mods** (take them out and restore the game's files). Until then the game may not load all of its
files. Quit the game first. `cdkit-cli game-check` does the same from the command line.

## Changes, not copies

The game always loads whole files – it has no idea of "changes". CDKit keeps the changes **in your project** and applies
them to the game's current file **when you build**:

| In the project | Used for |
| --- | --- |
| `patches/<path>.cdpatch` | table rows (items, quests, NPCs …), texts, objects in levels, small byte ranges – a readable list of *what* changed |
| `files/<path>` | new files and whole replacements: models, textures, terrain tiles, scenes |

After a game update you **build again**: the patches are applied to the *new* game files, so your item still has its new
price even if the update changed other columns of the same table. A patch that no longer fits is reported, never applied
half.

## What the build adds by itself

- **World map**: new land you created is painted into the map.
- **Navigation**: where characters can walk, regenerated for changed terrain and levels (cached in `build/navgen.cache`).
- **Prefab index**: new prefabs are entered in the game's index – without the entry the game would crash as soon as a
  character wearing them appears.
- **Animations per character**: your character's own clips get their own copy of the action charts, other characters
  keep theirs.
- **Start screens**: your clips, images and music in the formats the game needs.
- **Textures** that do not fit the game's compressed blocks are shipped uncompressed and registered accordingly.

## New rows and their keys

New items, quests, objectives, NPCs, conditions … get keys from a **block of your own** (derived from your pack group),
far away from the numbers the game counts up. Before writing a new row CDKit checks the key against the game and your
mod; if a later game update takes one of your keys, the build leaves that row out and warns.

## Confirmed in the game

| What | Status |
| --- | --- |
| Placing objects in the world | works |
| Own letters placed in the world | can be picked up and read |
| Terrain heights, new islands and terrain tiles, walkable and solid | works (new sector streams in when visited) |
| Generated navigation | enemies path over generated ground |
| Own animations for one character | works |
| New objectives in an existing quest | appear in the quest log, are tracked and complete |
| **New quests** | start as faction quests, complete after their last objective |
| **Own NPCs as quest partners** | work when the NPC is *unique* (CDKit takes this from the character it behaves like) |
| **Own dialogue lines** | need their own `localstringinfo` row – CDKit adds it, the build warns if one is missing; own voice files under the line's key play |
| Own faction tile in the faction quest overview | works, with own picture; at most 18 factions with quests per row |
| A mod's text or voice for an **existing** dialogue key | ignored – the game keeps its own; use new keys |
| Own NPC patrols (stages of your own) | an NPC patrols lap after lap when every leg of the route stays on walkable ground |
| Own start screens (splash, title clips, credit line) | shown |

Not tried in the game yet: deleting or duplicating single parts of an object group, an edited text of a game string file
on its own.

## Known limits

- Textures must keep the size, mip count and format of the original.
- Scenes (cutscenes) cannot be edited, only swapped for other existing scenes.
- A conversation can complete a quest step but never start a quest.
- Play mode and live preview need the World Builder plugin; live preview cannot move the game's own objects.

The detailed research notes are in the CDKit sources (`docs/KNOWLEDGE.md`, `docs/formats/`).
