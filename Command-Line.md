# Command line (`cdkit-cli`)

`cdkit-cli.exe` lies next to `CDkit.exe`. It does most of what the editor does, without a window – for scripts, batch
jobs, quick lookups, and a few expert tasks the editor does not offer yet. Open a terminal (PowerShell or Command Prompt)
in the CDKit folder.

The game is found through Steam; otherwise add `--game "<game folder>"` or set the environment variable `CDKIT_GAME`.
Commands that change something take `--project <dir>` and write into that project only.

`cdkit-cli help` lists every command with its options.

## Looking things up

```
cdkit-cli info                            the game's packages and installed mods
cdkit-cli ls horse -l                     search game files (with package, sizes, flags)
cdkit-cli extract ui/texture out\         export files (--plain: textures as ordinary DDS)
cdkit-cli dump <path> -o x.json           a game file as JSON (.paloc as TSV)
cdkit-cli thumb <prefab> -o x.png         the preview picture the editor shows for a prefab, tree or model
cdkit-cli effect <path.pae>               a particle effect: emitters, --set changes, --frames PNG preview
cdkit-cli table iteminfo --limit 20       a data table; --row <key> one row
cdkit-cli quest 1000127                   a quest: chain, objectives, dialogue, rewards
cdkit-cli quests groups --stats           how the quest list groups the quests (kind, chapter, region, faction), counted
cdkit-cli skill                           skill trees, levels, costs
cdkit-cli levels --at -10637,-3849        the place there and the level new objects go into
cdkit-cli spawns --at -10637,-3849        who spawns there
cdkit-cli verify                          read-only self test against your game
cdkit-cli game-check                      the game files CDKit's installs changed, after a game update
cdkit-cli game-check --repair reinstall   put the mods back (--repair remove: take them out); writes the game folder
```

## Projects

```
cdkit-cli project new D:\Mods\EmberHollow "Ember Hollow" ember_hollow    create a project
cdkit-cli project status D:\Mods\EmberHollow                            what it changes
cdkit-cli project build D:\Mods\EmberHollow                             build it
cdkit-cli project install D:\Mods\EmberHollow                           install it (game closed)
cdkit-cli project uninstall D:\Mods\EmberHollow                         remove it from the game
```

A line `navigation = 0` in the project's `project.cdkit` skips the NPC navigation step of the build (for projects that
empty whole regions, where it would take hours).

`project install` / `uninstall` are the game-native install into the game folder. The load order (the editor's
**Install current mod**) is `cdkit-cli mods`; it writes nothing into the game folder:

```
cdkit-cli mods                                       the load order and whether it is installed
cdkit-cli mods add D:\Mods\EmberHollow               add a project (or a .cdpkg) on top; --at N, --off
cdkit-cli mods move 2 1                              entry 2 to the top (higher wins)
cdkit-cli mods disable 3                             keep it in the list, leave it out (enable, remove)
cdkit-cli mods conflicts                             what the mods change in common, and who wins
cdkit-cli mods choose "<conflict id>" ember_hollow   another winner for one conflict (default: back to the order)
cdkit-cli mods deploy                                build and install the load order (game closed)
cdkit-cli mods undeploy                              uninstall it: the game reads only its own files
```

## Changing content

```
cdkit-cli table iteminfo --csv items.csv                            export a table
cdkit-cli table iteminfo --csv items.csv --members                  the same, list and struct values as <part>=<value>
cdkit-cli table questinfo --members                                 which part of a field each value is, with value counts
cdkit-cli table-import iteminfo items.csv --project <dir>           import your changes
cdkit-cli row iteminfo 2200 _maxStackCount 5000 --project <dir>     set one value
cdkit-cli row-add iteminfo --from 2200 --project <dir>              a new row as a copy
cdkit-cli text-add item <key> "Text" --lang all --project <dir>     a text in every language
cdkit-cli import-model chair.fbx --name Chair --project <dir>
cdkit-cli import-character knight.fbx --name Knight --project <dir>
cdkit-cli customization <file.paccd> --set hairLength1=40 --project <dir>   a customization parameter
cdkit-cli variation <file.pabc> --skeleton <file.pab> --bone "Bip01 L Calf" --length 1.1 --project <dir>
                                                                     a bone's proportions in a skeleton variation
cdkit-cli anim <clip.paa> --lod <skeleton.pab> -o clip_lod.paa      the distant-NPC copy of a clip
cdkit-cli anim-files <file>                                          an animation side file decoded (metadata, share values ...)
cdkit-cli letter-new Letter_Ember_Hello --title "Hello" --text letter.txt --all-langs --project <dir>
cdkit-cli npc --internal CdkitBrann --name "Brann" --behaves-like 441 --appearance <app_xml> --project <dir>
cdkit-cli place <level> <prefab> <x> <y> <z> --project <dir>        place a prefab
cdkit-cli place <level> tree/<name>.pat <x> <y> <z> --project <dir>  place a tree (the game's own kind)
cdkit-cli level-flags <level> --min-range 1 -o <file>               a level's streaming switches: --proxy 0 (no far
                                                                     shell), --min-range 1 (load only within 10 m),
                                                                     --loadable 0 (never, unless a phase switches it on)
```

## Quests

The same edits as the [quest designer](Quest-Designer), each saved into the project at once:

```
cdkit-cli quest-edit <quest> show --project <dir>
cdkit-cli quest-new <template quest> --name Quest_Ember_Road --title "The Ember Road" --empty --project <dir>
cdkit-cli quest-edit <quest> objective-new "Talk to Brann" 16 --project <dir>
cdkit-cli quest-edit <quest> reward-add <objective> item 1 50 100 --chance 50 --project <dir>
cdkit-cli quest-edit <quest> line-add <first line key> "A new line." --project <dir>
cdkit-cli quest-giver quest.json --project <dir>        a complete quest with its quest giver (the assistant's JSON)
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
cdkit-cli gimmick-remove <key> --project <dir>
```

## Play mode

```
cdkit-cli play --sectors -42,-16 --project <dir>     start the game with only this area (World Builder plugin)
cdkit-cli play --stop                                leave play mode
```

See also [Play mode](Play-Mode-and-Live-Preview).

## The editor's own command line

`CDkit.exe --help` lists the options of the editor itself, for example:

```
CDkit.exe --project D:\Mods\EmberHollow       open this project (without remembering it)
CDkit.exe --game "D:\Games\Crimson Desert"    use this game folder for this session
CDkit.exe --open <game path>                  open a file as a tab
CDkit.exe --workspace story                   start in an area
CDkit.exe --theme light                       this session in the light theme
```
