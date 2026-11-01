# More editors

## Skills

**Data** area (**Ctrl+6**) > **Skills**. The skill trees are grouped by character (Kliff, Yann, Damiane, Oongka) and by
faction or craft; double-click one to open it.

![A skill tree](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/skills.png)

The tree is laid out by **what needs what**: each branch is a block of its own, named after its first skills, and its
skills stand in columns from left to right – a skill to the right needs the one it is linked from. Links that a longer
chain already implies are left out. Click a skill: its whole chain of prerequisites and follow-ups lights up, everything
else steps back, and the right side shows its description, every level with its cost, what it requires and what it
unlocks. Skills linked to nothing in this tree are gathered under **Other skills**. **Game layout** switches to the
positions the game itself uses. Search a skill by name, internal name or key; the star marks favourites.

**This skill in the skill table** and **Its knowledge** open the rows in the tables (see [Data tables](Data-Tables)).

With a project open, the skill's values can be changed right below its description (press **Enter** after each):

- **Skill** – cooldown, maximum level;
- **Resource use** – what using it costs (stamina, energy ...);
- **Effects** – the values of what it does (**Show values**; named where the game names them);
- **Level cost** – the items each level costs (abyss artifacts);
- **In the tree** – where its box stands (*x,y* in the big character trees, *column,row* in the grid trees) and which
  skill its line comes from.

**New skill…** (a skill chosen) adds a skill of your own: a copy of the chosen one with its levels, costs and effects,
your internal name, name and description (in every language), and a box in this tree beside it, its line coming from the
skill you give (or from where the copied one's comes from). Every change is one step you can undo. Not tried in the game
yet.

## Knowledge

**Data** area > **Knowledge** – the entries the player learns about people, places and things, grouped as in the game
(notes, places, quests …).

![A knowledge entry](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/knowledge.png)

- **Properties**: *Blocked*, *Shown in knowledge UI*, *Show alert*, *Legendary animal*, *Use alert description*,
  *Default entry*.
- **Localized details**: name and description of every level, per language or for all.
- On the right: **Cover** with **Replace cover…**, **Crop cover…** and **Export as PNG…**, its keys, the **quests that reference this entry** and related entries.
- **Create knowledge…** (+ in the navigator) makes a new entry with an internal name and the name of its first level;
  it is written into your project at once. Changes to an existing entry are saved with **Ctrl+S**.

## Pets, mounts and vehicles

In **Data → Pets** or **Mounts and vehicles**, browse the matching native character rows in a virtualized list with appearance thumbnails. Search by name or key; the vehicle list also filters by vehicle class. **Open in table** takes a character row to `characterinfo`, where its native fields can be inspected or edited. These lists describe game data: pet candidates are not saved pet instances, and rideable rows do not establish ownership or taming behavior.

## Mod and start screens

**Project > Mod & start screens…** (also in the **Project** area > **Mods**, or on the start page). Your mod's name, author, version, URL and
description, and your own **start screens**: boot splash, the intro clips, the title screen, the loading logo and
background, title and loading music, the portal at the end of the loading scene and a voice over it, plus the colours
and fog of the world-entry scene. Each slot shows whether it uses the game's own content or your file, with **Choose…**,
**Play back** / **Show** and **Reset**. They become game files when the mod is built at game start. See
[Projects and version control](Projects-and-Version-Control#mod--start-screens).

## Audio

Open a sound or voice file (`.wem`, `.bnk`) in [Game files](Game-Files) to play it. A sound bank shows its **object
tree**: **Events** with the actions they run (Play, Stop, Set state ...) and the containers, music and sounds they play,
down to each **Media** entry; then the bank's **Busses**, the **States and switches** it uses, objects no event of the
bank reaches and the rest (attenuations, effects). Names come from the game's sound listings; containers and sounds
have no names in the game, they show their id. Select a media entry, a sound or a music track to play it (streamed
media play from their own file).

With a project open, **Replace sound** (the icon next to Stop) asks for an audio file (WAV, MP3, M4A, WMA, or a ready
`.wem`) and puts it in place of the selected media: it is encoded at the original's sample rate and channels, and the
project gets its own copy of the bank. Banks under `soundcommon` (menus, the map, the title screen) play only Vorbis
sounds, so there your file is encoded to Wwise Vorbis (a banner says so) and a PTADPCM `.wem` is refused; in the other
banks (`sound`) it is encoded to PTADPCM, which plays in game. Music tracks keep their timing, so a longer file is cut
where the original ended. A looping PTADPCM sound gets a warning: the game has no looping PTADPCM sound of its own, so
try it in game. The same from the command line: `cdkit-cli bnk replace <bank or event> <media id> <file>`, and
`cdkit-cli bnk encode <file.wav> <out.wem>` makes a Vorbis `.wem` on its own.

The Assets area's **Audio > Audio files** page also indexes every loose voice WEM, bank sound effect and music track in four
categories. Search by dialogue text, event, sound or filename, filter voices by language, and play any row. Select
several rows to export MP3 or original WEM files. With a project open, replace rows from MP3/WAV/M4A/WMA or ready WEM
files. A single file applies to all selected rows; multiple files match by filename stem and then selection order.
The CLI has the same list, preview, export and replacement commands: `cdkit-cli audio-library list`, `play <target>`,
`export <target>... --out <dir> --format mp3|original` and `replace <target>=<file>... --project <dir>`. A bank target
is `<bank-path>#<media-id>`; `list --json` provides targets and a TSV manifest supports large batches. See
[Command Line](Command-Line#audio-library) for examples.

In the quest designer, **Dialogue > Voice files** plays every line in every voice language. **Replace voice…** accepts
MP3/WAV/M4A/WMA (converted to the game's voice codec) or an already encoded WEM.

## Clothing, action charts and models

See [Characters and NPCs](Characters-and-NPCs) for clothing and action charts, [Game files](Game-Files) for the model,
collision and hex editors, and [Placing objects](Placing-Objects#building-your-own-prefabs) for the prefab structure
editor.
