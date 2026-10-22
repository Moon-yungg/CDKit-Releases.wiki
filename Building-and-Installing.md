# Installing and testing your mod

## Install a project or package

1. Save your project and close Crimson Desert.
2. Choose **Project > Install current mod**, or open **Manage installed mods** and add a project folder or import a `.cdpkg`.
3. Choose **Install runtime and save mod list**. An ASI loader is required in the game's `bin64` folder.
4. Start the game. CDKit builds the enabled mods from their current saved sources for this game version.

Project folders stay linked to the folder you selected. Save an edit there and it is included at the next game start; there is no separate editor build to update. Imported packages are kept in CDKit's library, so the downloaded copy can be removed. Import a newer package to update it.

The editor's former PAZ/PAMT build and direct game installation commands have been removed. Share a `.cdpkg` or a portable project folder so each player can use the sources with their own game version.

## Manage several mods

**Project > Manage installed mods** lists the enabled sources and the last successful game-start build. Sources are sorted by file or folder name; the first name wins where changes conflict. **Check conflicts** offers a winner choice where supported. Changes to different fields or objects are combined automatically.

Disable or remove a source, save the list, then restart the game to apply it. Disabling every source restores the game's usual files on the next start. The list and source packages live under `bin64\CDKit`; the game's original packages and saves are not replaced.

## What happens at game start

CDKit rebuilds when saved source content changes, when the game's mounted groups change, or when its generated package is missing or incomplete. Unchanged inputs reuse the existing package. Generated navigation and world-map files are included when the source edits require them. The first build after terrain or level edits can take longer.

Groups installed by other mod managers, including `dmmma`, remain mounted. Changes to those groups also cause CDKit to rebuild against the current files. Conflicting edits still need to be resolved in the mod list.

CDKit checks file additions, removals, sizes and modification times outside `bin64`, including package data files. The whole `bin64` folder is excluded, so ASI updates and logs do not cause rebuilds. Loose files placed under existing game resource folders are included below your enabled CDKit mods. When applying edits, CDKit uses those loose files first, then the current package order, preserving other managers' non-conflicting changes. If a file's content changes while both its size and modification time are preserved, this check cannot detect it.

If a mod fails to load, check `bin64\CDKit\runtime\cdkit-redirect.log`. A source being enabled does not by itself mean the last game-start build succeeded. For visual testing, load a save and visit the changed area.

## Share your mod

Use **Project > Publish mod…** for a `.cdpkg` and a mod-site ZIP, or export a portable project folder. See [Sharing and combining mods](Sharing-and-Combining-Mods) and [Play mode](Play-Mode-and-Live-Preview).
