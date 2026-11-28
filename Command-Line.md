# Command line (`cdkit-cli`)

`cdkit-cli.exe` lies next to `CDKit.exe`. It does most of what the editor does, without a window – for scripts, batch
jobs, quick lookups, and a few expert tasks the editor does not offer yet. Open a terminal (PowerShell or Command Prompt)
in the CDKit folder.

The game is found through Steam; otherwise add `--game "<game folder>"` or set the environment variable `CDKIT_GAME`.
Commands that change something take `--project <dir>` and write into that project only.

`cdkit-cli help` lists every command with its options.

## Looking things up

```
cdkit-cli info                            the game's packages and installed mods
cdkit-cli dlc info [--tag dlc_01]         DLC packages, groups, chunks, overrides and fresh files
cdkit-cli dlc summary                     counts by folder and extension across DLC packs
cdkit-cli dlc ls [substring] [--overrides] list files introduced or overridden by DLC
cdkit-cli dlc tables [substring] [--dlc-only] validate static tables and misc caches across DLC
cdkit-cli <command> --no-dlc              run any CLI command ignoring DLC packs
cdkit-cli ls horse -l                     search game files (with package, sizes, flags)
cdkit-cli extract ui/texture out\         export files (--plain: textures as ordinary DDS)
cdkit-cli dump <path> -o x.json           a game file as JSON (.paloc as TSV)
cdkit-cli thumb <prefab> -o x.png         the preview picture the editor shows for a prefab, tree or model
cdkit-cli effect <path.pae>               a particle effect: emitters, --set changes, --frames PNG preview
cdkit-cli table iteminfo --limit 20       a data table; --row <key> one row
cdkit-cli table iteminfo --weapons        only item rows with a weapon equip type
cdkit-cli quest 1000127                   a quest: chain, objectives, dialogue, rewards
cdkit-cli quests groups --stats           how the quest list groups the quests (kind, chapter, region, faction), counted
cdkit-cli skill                           skill trees, levels, costs (--project: with your own)
cdkit-cli levels --at -10637,-3849        the place there and the level new objects go into
cdkit-cli spawns --at -10637,-3849        who spawns there
cdkit-cli schedule <name>                 an NPC's daily routine: who stands where and when (--check: every schedule)
cdkit-cli schedule <name> set <entry> <node> time 09:30 --project <dir>   change a stop (time, stay, type, pos, character)
cdkit-cli pastage <name> [--json]         a stage chart: its states, branches and function calls (--check: every chart)
cdkit-cli verify                          read-only self test against your game
cdkit-cli anim --face-check -v            facial morph files and every scalar clip: preview / GLB pose checks, including LOD
cdkit-cli formats <path>                  a small game format read out (.pampg, .imp, .seqmt, .pasound, .spline, .staticinfomisc ...)
cdkit-cli pathc <texture>                 a texture's entry in the texture header list (size, format, mips, block sizes)
cdkit-cli texture encode pic.png out.dds --like <game texture>   a picture as a DDS in that texture's size and format (BC1-BC7, BC6H)
cdkit-cli formats pampg-clear <level .pampg> --at x,z --radius 50 --project <dir>   far trees around a spot out
cdkit-cli formats far-trees --at x,z [--radius 25]                                 the far trees of every level around a spot
cdkit-cli formats far-trees-clear --at x,z --radius 25 --project <dir>             ... taken out of all of them
cdkit-cli formats seqmt-grid <.seqmt> --size 8x8 --project <dir>                     a flip-book table for a new grid
cdkit-cli shader 3455b3f4 --disasm        a compiled shader: what it belongs to, inputs / outputs, resources, its code
cdkit-cli shader --material Standard      the compiled shaders a material draws with
cdkit-cli xml <path>                      a game XML file read out (fracture settings, sockets, animation set, materials ...)
cdkit-cli xml socket <file> set RHand_Socket --at 0,0.05,0 --project D:\Mods\EmberHollow   a socket moved
cdkit-cli xml material <path.pami> <part> _normalTexture texture/path.dds --type Texture --project <dir>
                                          change a material texture; other parameters such as roughness work the same way
cdkit-cli xml material-class <path.pami> <part> Standard --project <dir>   switch the part to a material/dist class
cdkit-cli xml materials rough [--limit 100]   find material classes by part of their name
cdkit-cli pac <path.pac> --cloth          a character mesh's cloth simulation, collision shapes and how its vertices follow
cdkit-cli pbd <path.pbd>                  the cloth data of a flag, tent or rope mesh
cdkit-cli bnk ui_start_loading_start --hierarchy   a sound bank (path, file or one of its events): events, containers, media
cdkit-cli bnk replace <bank> <media id> new.wav --project D:\Mods\EmberHollow   one sound replaced in the project's bank
cdkit-cli game-check                      game files that installs of older CDKit versions changed, after a game update
cdkit-cli game-check --repair reinstall   put those mods back (--repair remove: take them out); writes the game folder
cdkit-cli game-update [--check] [--recent] [<project dir> ...]   the game version against the recorded one: what changed,
                                          every check that depends on it, projects' game files the update changed
cdkit-cli game-update --accept            the installed game version becomes the reference
```

## Combined project checks and game logs

`anim --face-check` validates the character morph pose files, then checks every full and LOD animation containing
facial scalar curves. It resolves each curve to its named pose and compares every 30 fps frame against the exported
and re-imported GLB, including the face preview result. Add `-v` for clip paths and per-clip results, or put a game
path prefix after `anim` to narrow the clips. This command reads the game files and writes temporary conversion
files for validation; it does not change the installed game.

`cdkit-cli gimmick --check` reads every mounted runtime chart and checks its base/DLC caches. The report separates
entries that match the mounted chart from verified DLC overrides. An override passes only when the original cache
matches its original chart and the DLC cache matches the mounted chart; genuine mismatches still fail. With
`--every N`, cache entries whose charts were not selected are reported as unsampled.

`check` accepts multiple project folders and any number of custom files. Each custom file maps a game path to a local
file. CDKit simulates an installed result from official game data, chooses full-file owners by source priority, applies
the merged patches, then checks the resulting files and companions. It also runs project build checks, checks each
selected project's package in temporary storage, and validates original game files used as build dependencies. It
reports conflicts across all sources and lists unsupported files as skipped. Projects follow command-line order; custom
files follow the project folders in the order given.

```powershell
cdkit-cli check D:\Mods\EmberHollow D:\Mods\Stormbound --file "object/character/example.pam=D:\work\example.pam"
cdkit-cli check D:\Mods\EmberHollow --file "object/character/example.pac=D:\work\example.pac" --game "C:\Games\Crimson Desert"
```

Supported offline checks cover `.pam`, `.pac`, `.pat`, `.pbd`, TAG0 `.hkx`, skeleton and bone-volume `.pab`, `.pabc`,
`.pabv`, static and legacy table pairs, `.paloc`, known XML families, standalone reflection resources, PARC containers,
DDS headers and supported small resource formats. The
check reports errors and warnings separately: errors block the plan; warnings describe conditions or limits that do not
block it. Unsupported file types are skipped. The check simulates effective files and runs build validations, but does
not globally scan untouched game files or reproduce every runtime asset lookup and launch-state check. The
editor has the same combination check under **Project > Check projects and files…**.

The game writes `Launcher_*.log` files to `%LOCALAPPDATA%\Pearl Abyss\log`. `list` shows the recent files, `read`
prints the last 300 lines by default, and `follow` streams new lines from the latest log. Use `--dir` for a different
folder and `--errors-only` to filter likely error lines.

```powershell
cdkit-cli game-log list --limit 20
cdkit-cli game-log read latest --tail 500 --errors-only
cdkit-cli game-log follow latest --errors-only
```

`follow` starts at the end of the current log; add `--from-start` to include existing lines. When the game starts from
the editor, **Game > Game logs** opens and follows the newly written launcher log automatically.

## Audio library

`audio-library` indexes voice recordings by language and groups bank media as sound effects or background music. `list`
prints TSV rows by default; `--json` includes stable targets you can pass to the other commands. A bank row's target is
`<bank-path>#<media-id>`.

```
cdkit-cli audio-library list --category voice --lang eng --filter "questdialog" --json
cdkit-cli audio-library list --category effect --filter "door" --limit 100
cdkit-cli audio-library play "sound/windows/english(us)/_circusmachine_9000_boss_00_00001.wem"
cdkit-cli audio-library export "sound/windows/english(us)/_circusmachine_9000_boss_00_00001.wem" --out .\audio --format mp3
cdkit-cli audio-library export "<bank-path>#<media-id>" --out .\audio --format original
cdkit-cli audio-library replace "sound/windows/english(us)/_circusmachine_9000_boss_00_00001.wem"=replacement.mp3 --project D:\Mods\EmberHollow
cdkit-cli audio-library replace "<bank-path>#<media-id>"=replacement.wav --project D:\Mods\EmberHollow
```

`--category` accepts `all`, `voice`, `effect`, `music` or `other`; `--lang`, `--filter`, `--limit` and `--project` narrow the
list. `export` and `replace` can also read one or more tab-separated manifests with the target in the first column and
the replacement source in the second column for `replace`. Export supports decoded MP3 or original WEM; replacement
accepts WAV, MP3, M4A, WMA and WEM. One replacement file applies to every selected target; with multiple files, the
command takes one explicit `<target>=<file>` mapping per row.

## Projects

```
cdkit-cli project new D:\Mods\EmberHollow "Ember Hollow" ember_hollow    create a project
cdkit-cli project status D:\Mods\EmberHollow                            what it changes
cdkit-cli project install D:\Mods\EmberHollow                           add it to the load order, switched on
cdkit-cli project uninstall D:\Mods\EmberHollow                         switch it off for the next game start
cdkit-cli project build D:\Mods\EmberHollow                             a local test build into build\<group> (not used by the game)
cdkit-cli project export-cdpkg D:\Mods\EmberHollow ember.cdpkg          the project's sources as one .cdpkg
```

A line `navigation = 0` in the project's `project.cdkit` skips the NPC navigation step of the build (for projects that
empty whole regions, where it would take hours).

`project install` / `uninstall` are the editor's **Install current mod** / **Disable current mod**. The whole load order
is `cdkit-cli mods`; it keeps mod packages, the list and the runtime's build in `bin64\CDKit` beside `cdkit.asi`. The
runtime builds the enabled mods at the next game start:

```
cdkit-cli mods                                       the load order with each mod's state and kept packages
cdkit-cli mods add D:\Mods\EmberHollow               add a project (or a .cdpkg) at the end; --off: switched off
cdkit-cli mods move 2 1                              entry 2 to the top (higher wins)
cdkit-cli mods sort                                  the order back to file / folder names
cdkit-cli mods disable 3                             keep it in the list, leave it out (enable, remove)
cdkit-cli mods conflicts                             what the mods change in common, and who wins
cdkit-cli mods choose "<conflict id>" ember_hollow   another winner for one conflict (default: back to the order)
cdkit-cli mods check                                 build the load order now, as the next game start would; changes nothing
cdkit-cli mods deploy                                check conflicts and save the list for the next game start
cdkit-cli mods undeploy                              switch every mod off: the game reads only its own files
cdkit-cli mods import D:\Downloads\ember_hollow-1.2.zip  import a shared mod (.cdpkg or mod-site ZIP); updates its entry
cdkit-cli mods update 2 D:\Downloads\ember-1.3.cdpkg    entry 2 from a newer package of the same mod
cdkit-cli mods revert ember_hollow                   undo the last update (again: redo)
cdkit-cli mods info 2                                details of a mod or a package file
cdkit-cli mods uninstall 2                           switch one mod off, keep the others
cdkit-cli project publish D:\Mods\EmberHollow          .cdpkg + mod-site ZIP with README, screenshots, game build
```

`cdkit-cli mods list` shows each mod's state (installed, not installed yet, changed since the install, disabled,
missing). See [Sharing and combining mods](Sharing-and-Combining-Mods).

`cdkit-cli mods check` tests a load order without starting the game. It runs the same build the runtime runs at the
next game start, but into a temporary folder that is deleted afterwards. Nothing in the game folder changes. It lists
the conflicts and every build warning, for example a patch operation that no longer fits the game and is skipped.
The exit code is 0 when everything is fine, 1 when the mods cannot be built together, and 2 when they build with
warnings. Use it after changing the order or adding mods, and in scripts that prepare a load order. It runs the
[load checks](Sharing-and-Combining-Mods#combine-mods-load-order-and-conflicts) first: a load order the game would refuse while loading is
stopped there, with the mod and the row named.

## Mods of other mod managers (DMM)

```
cdkit-cli dmm detect                                 what DMM (Definitive Mod Manager) changes in the game
cdkit-cli dmm import <DMM folder | game | folder> D:\Mods\FromDmm --name "From DMM"   the mod set as a CDKit project
cdkit-cli dmm check D:\Mods\FromDmm                 after a game update: what changed underneath the imported mods
```

`dmm import` turns the mods DMM applied into a CDKit project. Data tables and texts become small patches with only the
rows and texts the mods changed or added, so rows and texts a game update or DLC adds stay visible; other files are
copied as they are (`--full-tables` keeps whole table copies instead). Pass `--dmm <DMM folder>` when CDKit does not
find DMM. `dmm check` lists overrides the update changed, patched rows and fields it changed too and new keys it took;
its exit code is 3 when there is something to look at. Tested on sample data, not yet in the game.

## Pictures of levels

```
cdkit-cli capture --at -10637,-3849 --radius 300 --project D:\Mods\EmberHollow -o hernand.png
cdkit-cli capture --level <level path> --target x,z --distance 80 --pitch 35 -o level.png
```

`capture` draws the 3D level view into a PNG without opening the editor: the game's levels around a spot (`--at`) or
named levels (`--level`, several separated by `;`), with one or more projects' changes applied together
(`--project a;b`, the first wins as in the load order). `--camera` or `--target` place the camera as the editor does,
`--size` and `--supersample` set the picture. It only reads and writes the picture, so AI assistants connected over
[MCP](AI-Assistants-MCP) may run it without asking. The drawing is simpler than the editor's (no shadows, ground cover,
characters or effects): it is meant for checking what a world edit places or removes.

## Changing content

```
cdkit-cli table iteminfo --csv items.csv                            export a table
cdkit-cli table iteminfo --csv items.csv --members                  the same, list and struct values as <part>=<value>
cdkit-cli table questinfo --members                                 which part of a field each value is, with value counts
cdkit-cli table-import iteminfo items.csv --project <dir>           import your changes
cdkit-cli row iteminfo 2200 _maxStackCount 5000 --project <dir>     set one value
cdkit-cli romance [search] [--table characterinfo|characterinfo.dlc_01] [--project <dir>] [--json] [--limit N]
cdkit-cli romance edit <character-key> 0|1 --project <dir> [--table characterinfo|characterinfo.dlc_01]
cdkit-cli row-add iteminfo --from 2200 --project <dir>              a new row as a copy
cdkit-cli text-add item <key> "Text" --lang all --project <dir>     a text in every language
cdkit-cli import-model chair.fbx --name Chair --project <dir>
cdkit-cli pac <path.pac> --glb out.glb                                 a character piece as rigged glTF
cdkit-cli pac <path.pac> --import edited.glb --project <dir>          the edited piece back into the game file
cdkit-cli import-character knight.fbx --name Knight --project <dir>
cdkit-cli customization <file.paccd> --set hairLength1=40 --project <dir>   a customization parameter
cdkit-cli variation <file.pabc> --skeleton <file.pab> --bone "Bip01 L Calf" --length 1.1 --project <dir>
                                                                     a bone's proportions in a skeleton variation
cdkit-cli anim <clip.paa> --lod <skeleton.pab> -o clip_lod.paa      the distant-NPC copy of a clip
cdkit-cli anim-files <file>                                          an animation side file decoded (metadata, share values ...)
cdkit-cli combat <file.paatt | .paproj | .papr | .pacpmt>            attacks, projectiles, constraints, character proxies
cdkit-cli combat chart <package.paac>                                the attacks and projectiles a package plays, per clip
cdkit-cli combat tuning <package.paac>                               a package's attacks per clip: damage, stagger, arc, impulse
cdkit-cli combat fields                                              the named attack, projectile, effect slot and shot fields with their confidence
cdkit-cli combat projectile <file.paproj> 0xdc2ac826 collision_radius=0.3 start.delay=0.1 --project <dir>   a projectile's fields and effect slots
cdkit-cli combat attack <file.paatt> 0 damage_level=6 arc=90 --project <dir>   an attack's fields (damage level, hit arc in degrees)
cdkit-cli combat proxy character/model/1_pc/1_phm/phm_01.pab characterMass=90 --project <dir>   a character proxy value
cdkit-cli xml character/descriptors/pbd/material/armor/cloak.xml        a cloth simulation material's values with defaults and meaning
cdkit-cli xml cloth character/descriptors/pbd/material/armor/cloak.xml Gravity=-20 --project <dir>   change them (every model with that material)
cdkit-cli letter-new Letter_Ember_Hello --title "Hello" --text letter.txt --all-langs --project <dir>
cdkit-cli letter --choices looks                                    looks, kinds, icons, map pins, knowledge to choose
cdkit-cli letter-new Book_Ember_Diary --title "Diary" --text p1.txt --page2 p2.txt --look 1000336 --kind 1004393 \
    --icon-file icon.png --knowledge new --page-pictures "-,page2.png" --all-langs --project <dir>
                                                                    an own book: look, kind, own icon, knowledge, page pictures
cdkit-cli npc --internal CdkitBrann --name "Brann" --behaves-like 441 --appearance <app_xml> --project <dir>
cdkit-cli place <level> <prefab> <x> <y> <z> --project <dir>        place a prefab
cdkit-cli place <level> tree/<name>.pat <x> <y> <z> --project <dir>  place a tree (the game's own kind)
cdkit-cli level-flags <level> --min-range 1 -o <file>               a level's streaming switches: --proxy 0 (no far
                                                                     shell), --min-range 1 (load only within 10 m),
                                                                     --loadable 0 (never, unless a phase switches it on)
```

`romance` lists base-game and mounted DLC character rows by `_isMarriageable`; `--table` selects one source, and
`--json` returns the rows for scripts. `romance edit` writes the flag into a Mod project. Changing `0` to `1` prints a
warning not to enable it for child NPCs and then continues.

## AI, action charts, stage charts, skills

```
cdkit-cli ai --chart 1944803973 --depth 5 --ids                     a chart with the ids of its lines
cdkit-cli ai fields 8#1267                                          a line's values, numbered
cdkit-cli ai set 8#1267 2 false --project <dir>                     one value (a shared one gets its own copy)
cdkit-cli ai add-item 5066 1267 --at 2 --project <dir>              a copy of a line into a handler
cdkit-cli ai remove-item 5066 2 --project <dir>
cdkit-cli ai own-chart <character key> --project <dir>              the character's own copy of its AI (edits change it alone)
cdkit-cli ai copy-chart 2709163838 --as MyGuard_AI --project <dir>  a chart copied under a new name (its key is printed)
cdkit-cli action-chart basic_upper_interactive                      a package's states, clips and transitions
cdkit-cli action-chart <package> add-state my_wave --like <state> --clip <animation> --duration 3 --project <dir>
cdkit-cli action-chart <package> add-transition <from> my_wave --project <dir>
cdkit-cli pastage <chart> add-state MY_STATE --project <dir>        a stage chart state (a copy of the first)
cdkit-cli pastage <chart> add-branch MY_STATE PLAY_0 --ui KeyGuidePanel,UiCommonB2 --project <dir>
cdkit-cli pastage <chart> add-branch PLAY_0 MY_STATE --timeline-end --project <dir>     when PLAY_0's timeline ends
cdkit-cli pastage <chart> add-branch MY_STATE PLAY_0 --condition "Player.CheckEnterTrigger(Trigger_00)" --project <dir>
cdkit-cli pastage <chart> add-branch MY_STATE Loading --ui KeyGuidePanel,UiCommonB2 --stage 1019223 --stage-state SCENE_2 --project <dir>
cdkit-cli pastage <chart> add-value _myFlag Bool 0 --project <dir>                       a value the conditions can test
cdkit-cli pastage <chart> add-call MY_STATE functions_48 LetterBox --project <dir>
cdkit-cli skill-edit 10156 --tree 50                                a skill's values, costs and node, numbered
cdkit-cli skill-edit 10156 set 0 1500 --project <dir>               one of them
cdkit-cli skill-edit 10156 cost 2 3 --project <dir>                 level 2 costs 3
cdkit-cli skill-new 50 --like 10156 --name MyStab --text "My Stab" --parent 10274 --x 900 --y 260 --project <dir>
```

## Quests

The same edits as the [quest designer](Quest-Designer), each saved into the project at once:

```
cdkit-cli quest-edit <quest> show --project <dir>
cdkit-cli quest-new <template quest> --name Quest_Ember_Road --title "The Ember Road" --empty --project <dir>
cdkit-cli quest-edit <quest> objective-new "Talk to Brann" 16 --project <dir>
cdkit-cli quest-edit <quest> reward-add <objective> item 1 50 100 --chance 50 --project <dir>
cdkit-cli quest-edit <quest> line-add <first line key> "A new line." --project <dir>
cdkit-cli quest-edit <quest> chart <stage> --project <dir>                          a copied stage's chart (states, calls)
cdkit-cli quest-edit <quest> chart <stage> set <path> <value> --project <dir>       change one value of it
cdkit-cli quest-giver quest.json --project <dir>        a complete quest with its quest giver (the assistant's JSON)
    "place": {"kind": "point", "at": [x,y,z], "patrol": true, "size": 10}
    a stage of the quest at world coordinates instead of a game character's place (patrol optional)
cdkit-cli quest-check                                   the designer's checks on every quest
cdkit-cli quest-door --list                             the game's lockable doors
cdkit-cli quest-door Unlock_Ember_Gate --door 118221008 --at -10631.5,613.4,-3849.4 --ground --missions <step> --project <dir>
cdkit-cli quest-door Unlock_Ember_Store --door 118010023 --at -10631.5,613.4,-3844.4 --ground
    --new-key Key_Ember_Store --key-name "Store key" --reward <quest>:<objective> --project <dir>
cdkit-cli quest-door --placed --project <dir>           the project's doors and what opens them
```

`quest-edit` also has `faction`, `start-at-once`, `talk-add`, `marker`, `step-add`, `step-remove`, `step-move`, `trigger`, `picture`,
`faction-new`, `stage-remove` and `check`; `cdkit-cli help` lists them with their options. NPCs with a game character's
look: `cdkit-cli npc … --looks-like <character key>`.

See [Your first quest](Your-First-Quest).

## Travel points

An Abyss Nexus of your own in one of the game's free nexus slots ([Travel points](Travel-Points)):

```
cdkit-cli travel-point --at -10636,613.35,-3852 --map-name "Ember camp" --project <dir>
cdkit-cli travel-point --slots --at -10636,613.35,-3852 --project <dir>   the free slots there
cdkit-cli travel-point --placed --project <dir>         the project's travel points
cdkit-cli travel-point --remove AbyssRuins_Her_0070 --project <dir>
```

## Gimmick charts

An interactive object of your own: a copy of a game gimmick with its own prefab and chart ([Gimmick charts](Gimmick-Charts)):

```
cdkit-cli gimmick-new switch_climb_lever_03 my_lever_01 --project <dir>     the copy and its prefab
cdkit-cli gimmick-edit x list --project <dir>                              the project's copies with their keys
cdkit-cli gimmick-edit <key> show --project <dir>                          its chart as the build compiles it
cdkit-cli gimmick-edit <key> add-state Hold --end-frame 60 --project <dir>
cdkit-cli gimmick-edit <key> branch-add Hold OnBranchEndFrame PreWait --project <dir>
cdkit-cli gimmick-edit <key> templates --project <dir>                     the frame events a new one can copy
cdkit-cli gimmick-edit <key> frame-add Hold 5 GimmickEvent=OnSwitchOff_FromChild --project <dir>
cdkit-cli gimmick-edit <key> state-attr Hold SaveState=True Interactionable=False --project <dir>   a state's settings
cdkit-cli gimmick-remove <key> --project <dir>
```

## Weather

The [weather](Weather) editor's edits on the command line:

```
cdkit-cli weather                                    the weather stages: chance, interval, condition, regions
cdkit-cli weather show Weather_Rainy_Normal          a stage's sequence by named fields
cdkit-cli weather set Weather_Cloudy_45 cloudiness 1 --project <dir>     one weather value
cdkit-cli weather stage Weather_Rainy_Jungle chance 50 --project <dir>   when and where a stage plays (every, reset, time, regions, exclude, condition)
cdkit-cli weather new My_Storm --like Weather_Rainy_Normal --project <dir>   an own weather
cdkit-cli weather sky _starRatio 2 --project <dir>   the night sky
```

## Terrain editing

The World editor's brushes on the command line ([Terrain](Terrain)):

```
cdkit-cli terrain-brush 100 100 --mode raise --radius 12 --strength 2.5 --project <dir>
cdkit-cli terrain-brush -200 800 --to -180,790 --mode flatten --target 60 --project <dir>
cdkit-cli terrain-material 0:1 100 100 --radius 12 --strength 0.5 --project <dir>
cdkit-cli terrain-material --list
cdkit-cli terrain-material --at 100,100
cdkit-cli terrain-vegetation paint 100 100 --trees all --seed 7 --radius 10 --project <dir>
cdkit-cli terrain-vegetation erase 100 100 --radius 10 --project <dir>
cdkit-cli terrain-vegetation list
```

Height brushes rewrite the tile's height map, normal map and, when the ground leaves the tile's height range, its
heighttable. Material brushes repaint the region and mask maps. Vegetation places or removes native trees in whichever
level owns each spot (a sector, or the area cell there) as patches in the project.

## Play mode

```
cdkit-cli play --sectors -42,-16 --project <dir>     start the game with only this area (World Builder plugin)
cdkit-cli play --stop                                leave play mode
```

See also [Play mode](Play-Mode-and-Live-Preview).

## The editor's own command line

`CDKit.exe --help` lists the options of the editor itself, for example:

```
CDKit.exe --project D:\Mods\EmberHollow       open this project (without remembering it)
CDKit.exe --game "D:\Games\Crimson Desert"    use this game folder for this session
CDKit.exe --open <game path>                  open a file as a tab
CDKit.exe --workspace story                   start in an area
CDKit.exe --theme light                       this session in the light theme
```


## Texture matching safety

The `texture-match` command searches original game file paths using local texture file names. Matching requires the same image file extension on both sides, and each game target is assigned at most once per batch. Automatic `--dir` / `--files` mode selects the highest-ranked candidate. For a reviewed mapping, pass `--map <source-target.tsv>` with one `local-source-path<TAB>game-path` pair per line; the command checks every source, game target, matching extension and duplicate destination before `--replace` writes to a Mod project. A header row `source<TAB>game_path`, blank lines and lines beginning with `#` are accepted. The matcher does **not** convert PNG or JPEG to DDS. Use `texture edit` or `texture encode` to prepare DDS output.

For local reference candidates, combine source `--dir` / `--files` with `--candidate-map <reference-target.tsv>`, repeatable `--candidate-dir <folder>`, `--candidate-file <path>` and/or `--candidate-path <game-path>`. Candidate-map rows pair any local reference file path with an explicit game path. Otherwise, candidate files can be at arbitrary local paths; their names are compared with sources, then exact game filename matches are resolved through the VFS. A mirrored candidate directory can map by its relative game path. If a local filename resolves to multiple game paths, `--replace` stops before writing; add an explicit `--candidate-path` / candidate-map row or use the reviewed source `--map` file.


## Companion CLI commands for the five production workflows

The graphical editor remains the primary surface; these commands expose corresponding batch operations in the CLI.

- `cdkit-cli texture-match --dir <source-folder> [--replace --project <project>] [--game <game-folder>]` — rank and apply compatible filename matches, excluding duplicate destinations or incompatible file extensions.
- `cdkit-cli texture-match --dir <source-folder> --candidate-dir <reference-folder> [--candidate-file <path> ...] [--candidate-path <game-path> ...] [--candidate-map <reference-target.tsv>] [--replace --project <project>]` — rank source textures against local reference files and explicit game paths; only verified game targets can be written.
- `cdkit-cli texture-match --map <source-target.tsv> [--replace --project <project>] [--game <game-folder>]` — apply explicit, reviewed source-to-game-path pairs after validating files, formats, existing game paths and unique destinations.
- `cdkit-cli texture recolor <source.png|.dds> <output-folder> [--format bc7] [--mips 0]` — generate four color variants (ruby, jade, azure, violet) as separate verified DDS files.
- `cdkit-cli texture icon <source.png|.dds> <out.png> [--theme silver|gold|obsidian] [--zoom 100] [--angle 0] [--offset-x 0] [--offset-y 0]` — compose a 256×256 PNG icon with matching framing controls.
- `cdkit-cli texture layer <base> <overlay> <out.dds> [--opacity 100] [--mode normal|multiply|screen] [--format bc7] [--mips 0]` — flatten two layers with non-premultiplied source-over blending and DDS readback. Complex multi-layer projects remain a UI feature.
- `cdkit-cli texture layer-project <source.cdlayers> <out.png|.dds> [--format bc7] [--mips 0] [--overwrite]` — flatten the saved Layer Studio project, preserving order, masks, visibility, opacity and blend modes (up to eight layers).
- `cdkit-cli texture encode <image> <out.dds> [--format bc7] [--mips 0]` and existing `texture decode` — DDS conversion and inspection.
- `cdkit-cli texture edit <source.png|.dds> <output.png|.dds> --op <name> [--value N] [--format bc7] [--mips 0] [--overwrite]` — apply one of the Texture Workshop's 25 color, channel, filter or geometry operations. Operation names match the UI (`grayscale`, `hue`, `alphaCutoff`, `rotate90`, `blur`, etc.); parameter defaults and ranges match the UI. The source is never edited in place.

Use the UI for interactive preview, brush strokes, selection, editable layer files and Mod-project item icon binding. The CLI does not create or edit material links automatically; output verification should be performed on representative assets before a game build.

## Native crafting recipe catalog

`cdkit-cli recipes [search] [--recipe <recipe-key>] [--station <tool-key>] [--item <output-item-key>] [--search <text>] [--limit N] [--json] [--project <dir>] [--game <dir>]` reads the game's 19,187 base `multichangeinfo` recipes and linked `crafttoolinfo` / `dropsetinfo` tables. It shows real required item quantities, material-group requirements, workbench tool type, knowledge prerequisite, and output rewards/chances. `--json` exports structured recipes for scripting. Examples: `cdkit-cli recipes --recipe 1`; `cdkit-cli recipes --station 30001 --limit 50`; `cdkit-cli recipes --item 50001 --json`.

Create or edit a recipe in a Mod project (never the installed game):

```text
cdkit-cli recipes create --from <recipe-key> --internal <ASCII_name> --name <text> --project <dir> [--station <key>] [--knowledge <key>]
cdkit-cli recipes edit <recipe-key> --project <dir> [--name <text>] [--station <key>] [--knowledge <key>] [--blocked 0|1] [--consume-type <n>]
  [--replace-materials --material kind:key:count[:coupon[:enchant]] ...]
  [--replace-groups --group itemgroupinfo-key:count[:enchant] ...]
  [--replace-results --drop-set key ...] [--replace-additional-results --additional-drop-set key ...]
```


## Complete command list

For the full command and option synopsis from the current CLI build, see the [CLI command reference](CLI-Command-Reference). Run `cdkit-cli --help` to see the current list for the binary you have installed. The reference separates game-resource commands, game-program commands and editor-endpoint commands.
