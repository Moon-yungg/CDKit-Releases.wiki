# Game updates

When Pearl Abyss patches Crimson Desert, some of what CDKit knows about the game's files can change with it. CDKit
notices a new game version by itself, tells you what changed, checks whether it still understands the new files, and
lists which of your projects use game files the update changed.

> This is about the **game's** version. Keeping CDKit itself up to date is described in
> [Installation and updates](Installation-and-Updates).

## The notice

Every time CDKit starts it compares the installed game with the version it recorded last (the first start records it).
After an update you see:

- **Game updated** in the status bar (its tooltip shows the old and the new game version), and
- one warning in the log: *Crimson Desert was updated (old → new). Game > Check the game after an update shows what this
  means for CDKit and your projects.*

Nothing blocks: you can keep working. Installing or removing mods never triggers the notice, only a real change of the
game.

## Check the game after an update

Click the notice or use **Game > Check the game after an update…**. The dialog shows:

- **Installed** and **Recorded reference** – the game version and Steam build of each.
- **What changed** – the game version, the executable, the Steam build, the pack list and the pack groups, each with its
  old and new value.
- *Steam has build … waiting to be installed.* – Steam has downloaded or announced an update it has not applied yet (for
  example while Steam updates are blocked, see [Game file integrity and rollback](Game-File-Integrity-and-Rollback)).

Its buttons:

| Button | What it does |
| --- | --- |
| **Run the check** | Runs every self-test that depends on the game version (pack indexes, tables, condition trees, Havok collision, shaders, sound banks, texture headers, gimmick charts, AI charts, attacks and projectiles, XML files, schedules, stage charts …) and checks your projects. Takes several minutes; it runs in the background with progress and **Cancel** in the status bar, and CDKit stays usable. |
| **Check projects** | Only the project check (seconds). |
| **Accept this game version** | Records the installed game as the new reference: the notice goes away until the next update. Do this once the checks and your projects are dealt with. |

### The checks

Every check shows **OK**, **Changed** or **Broken**:

- **OK** – CDKit reads and writes these files of the new version exactly as before.
- **Changed** – still working, but the data CDKit learned from the game's program may be out of date (new fields, new
  rows). Editing works; new parts of the game may be missing in CDKit until CDKit is updated.
- **Broken** – CDKit no longer understands these files of the new version. Do not install projects that change such
  files until a CDKit update fixes it. Please [report it](Troubleshooting) (Help > Report a bug) with the dialog's text.

### Your projects

The project check covers your recent projects and the open one. For each it shows how many of the game files it changes
were changed by the update, and lists them:

- **Changed in the game** – the update changed the file.
- **Moved in the game packs** – the file was repacked, its content may be the same.
- **Removed from the game** / **New in the game**.

And how your project holds the file:

- *changed by the project: the next build applies the change to the new file* – a table row, a text, a level object:
  your change carries over, because the runtime builds the mods again at the next game start.
- *override: it still holds the old game file* – your project replaces the whole file. It still contains the **old**
  version: check it against the new game file and redo your change on the new one, or the update's changes to that file
  are lost while your mod is installed.

**Rebuild and reinstall this project.** for an installed one – with the current runtime that happens by itself: the
next game start builds the enabled mods from the new game files
([Building and installing](Building-and-Installing#after-a-game-update)). Redo changes in overrides first.

## After an update, step by step

1. Let Steam update the game (allow updates first if you blocked them).
2. Start CDKit. If it offers **Reinstall mods** or **Remove mods** (only for mods an older CDKit installed into the
   pack files), choose one ([Troubleshooting](Troubleshooting#game-files-changed-when-cdkit-starts)).
3. Click **Game updated** and **Run the check**.
4. Redo the changes in overrides it marks. Your mods are built from the new game files at the next game start (the
   loading screen shows it).
5. **Accept this game version**.

## Command line

```
cdkit-cli game-update                           installed game against the recorded reference
cdkit-cli game-update --check --recent          every check, plus your recent projects
cdkit-cli game-update D:\Mods\EmberHollow       one project against the update
cdkit-cli game-update --accept                  the installed game becomes the reference
```

Exit code 0: same version, nothing broken; 3: changed; 1: a check is broken. See [Command line](Command-Line).
