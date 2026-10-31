# How mods work

What CDKit does with your project, why it is safe, and what is known about the game. You do not need this page to use
CDKit – but it answers most "why" questions.

## Packages, not changed files

Crimson Desert reads its data from **packages** (pack groups `0000`, `0001`, … in the game folder). A small index,
`meta\0.papgt`, lists them in order; for every file the game takes the first package that has it.

CDKit adds **one more package** (`0.pamt` + `0.paz`) at the **top** of that list, so the game finds your version of a
file first – but it never writes it into the game's package folders or edits `meta\0.papgt`. Since the game update of
2026-10-29 the game refuses to start with a changed `meta\0.papgt` at all, so CDKit adds its package while the game
runs, in memory only.

### The runtime and the load order: game pack files stay unchanged

**Install current mod** and **Manage installed mods** work with a **load order**: your project folders and `.cdpkg`
packages in `bin64\CDKit\mods`, in the order you set (drag, **Move up** / **Move down**; the first wins; new mods go to
the end). The small runtime `cdkit.asi` in `bin64` (loaded by an ASI loader) does the rest when the game starts:

1. it reads the mods and the order, and checks whether anything changed since the last start;
2. if so, it builds all enabled mods together into **one** package in `bin64\CDKit` (with a
   [loading screen](Building-and-Installing#what-happens-at-game-start) while it works), else it reuses the last one;
3. while the game reads its own package list (the DLC's, or the base game's when you do not own the DLC), it puts
   that package on top of the list in memory, so your mods win over the base game and the DLC. The files on disk stay
   as they are; the game still checks its own files and finds them unchanged.

UI mods: since the 2026-10-29 update the game reads its interface only as compiled `.uibinary` files, no longer as
HTML. The build compiles every UI file a mod adds or changes (CDKit 0.4.0 or newer); a panel it cannot compile is
named with file and line in the build warnings.

- **Several mods at once:** where two mods change different things of the same file (two rows of one table, two
  objects of one level), both changes are kept. Where they change the *same* thing, the higher entry wins; **Check
  conflicts** lists every such case with its file and the winner, and you can pick the winner per conflict. A few
  combinations would break the game (two mods taking the same new row key, the same free travel slot, a supplied gimmick
  event pool): CDKit refuses those and names them.
- Generated files (world map, navigation, prefab and level indexes, gimmick charts, animations, start screens) are made
  once for all mods together.
- Mods of other mod managers (DMM): since the 2026-10-29 update the game refuses their changed package lists too.
  Another ASI mod that loads files of its own through the same game functions can crash the game beside `cdkit.asi`
  (seen with a Crimson Route build); run one of them ([Troubleshooting](Troubleshooting#the-game-closes-right-after-the-splash-screen)).
- Steam's **Verify integrity of game files** and game updates leave your mods alone (`cdkit.asi`, the ASI loader and
  `bin64\CDKit` are alongside the game). **Disable all mods** switches the load order off; the game then reads only its
  own files at the next start.

### After a game or mod-manager update

The runtime checks the game's packages and the mounted groups of other mod managers (such as `dmmma`) at every start
and builds the enabled mods again when they changed. Project folders stay linked to their saved sources; imported
packages use the version you imported.

Whether CDKit still reads the new version's files correctly, and which of your projects use files the update changed,
is a separate check: [Game updates](Game-Updates).

## Changes, not copies

The game always loads whole files – it has no idea of "changes". CDKit keeps the changes **in your project** and applies
them to the game's current file **when the mods are built** (at game start, by the runtime):

| In the project | Used for |
| --- | --- |
| `patches/<path>.cdpatch` | table rows (items, quests, NPCs …), texts, objects in levels, small byte ranges – a readable list of *what* changed |
| `files/<path>` | new files and whole replacements: models, textures, terrain tiles, scenes |

After a game update the runtime **builds again** at the next start: the patches are applied to the *new* game files, so your item still has its new
price even if the update changed other columns of the same table. A patch that no longer fits is reported, never applied
half.

## What the build adds by itself

- **World map**: new land you created is painted into the map.
- **Navigation**: where characters can walk, regenerated for changed terrain and levels.
- **Prefab index**: new prefabs are entered in the game's index – without the entry the game would crash as soon as a
  character wearing them appears.
- **Animations per character**: your character's own clips get their own copy of the action charts, other characters
  keep theirs.
- **Start screens**: your clips, images and music in the formats the game needs.
- **Textures**: your own textures are stored compressed like the game's and get their own entry in the texture header
  list; textures that do not fit the game's compressed blocks are shipped uncompressed and registered accordingly.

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

- Own texture entries and replacements of another size or format are not tried in the game yet.
- Scenes (cutscenes) cannot be edited, only swapped for other existing scenes.
- A conversation can complete a quest step but never start a quest.
- Play mode and live preview need the World Builder plugin; live preview cannot move the game's own objects.

The detailed research notes are in the CDKit sources (`docs/KNOWLEDGE.md`, `docs/formats/`).
