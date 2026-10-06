# Command line (`cdkit-cli`)

`cdkit-cli.exe` lies next to `CDkit.exe`. It can do most of what the editor does, without a window – useful for
scripts, batch jobs and quick lookups. Open a terminal (PowerShell or Command Prompt) in the CDKit folder.

The game is found through Steam. Otherwise add `--game "<game folder>"`.

`cdkit-cli help` lists every command with its options.

## Looking things up

```
cdkit-cli info                          the game's packages and installed mods
cdkit-cli ls horse -l                   search game files
cdkit-cli extract ui/texture out\       export files
cdkit-cli table iteminfo --limit 20     show a data table
cdkit-cli quest 10001                   a quest: objectives, dialogue, rewards
cdkit-cli verify                        read-only self test against your game
```

## Projects

```
cdkit-cli project new MyMod "My Mod" mymod     create a project
cdkit-cli project status MyMod                 what it changes
cdkit-cli project build MyMod                  build it
cdkit-cli project install MyMod                install it (game closed)
cdkit-cli project uninstall MyMod              remove it from the game
```

## Changing content

```
cdkit-cli table iteminfo --csv items.csv                   export a table
cdkit-cli table-import iteminfo items.csv --project MyMod  import your changes
cdkit-cli row iteminfo 2200 _maxStackCount 5000 --project MyMod
cdkit-cli import-model chair.fbx --name Chair --project MyMod
cdkit-cli import-character knight.fbx --name Knight --project MyMod
cdkit-cli letter-new Letter_MyMod_Hello --title "Hello" --text letter.txt --all-langs --project MyMod
```

## Play mode

```
cdkit-cli play --sectors -29,-3 --project MyMod     start the game with just this area (needs the World Builder plugin)
cdkit-cli play --stop                               leave play mode
```

See also [Play mode](Play-Mode-and-Live-Preview).
