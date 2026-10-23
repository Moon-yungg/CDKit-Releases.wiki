# Projects and version control

Your mod is a **project**: a folder that holds everything you changed. The **Project** area (**Ctrl+4**) shows it, keeps
its history with Git, and puts it into the game.

The navigator has three sections:

- **Project files** – the files of your project as a tree,
- **Changes** – Git: what changed since the last commit, commits, branches, history,
- **Mods** – whether everything is saved, the CDKit runtime and your mod are installed, with **Install current mod**,
  **Manage installed mods…** and **Mod & start screens…** ([Installing and testing](Building-and-Installing)).

## Project files

![Project files](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/project-files.png)

At the top: the project's name, mod group, how many files it contains, changes and adds, and whether it is
installed. Then the files as a tree with filter; a single click previews a file, a double click opens it.

The buttons above the tree and the right-click menu:

- **New project…** (**Ctrl+N**), **Open project…** (**Ctrl+O**), **Open project folder**,
- create a file or folder, import external files,
- per file: info, export, export a model, compare with the game's model, **Rename project file…**, **Delete file**
  (several selected files at once), and for an imported character **Delete character …** with all its files. Deleting
  and renaming do not ask: the message that follows has **Undo**, and **Ctrl+Z** in Project files takes it back
  (only very large deletions ask, because they cannot be kept for undo),
- **…** menu: **create a variant** (a copy of the project under another pack group), **import an installed pack** as a
  new project (CDKit only reads the game for this), **export / restore a project archive** (`.cdkitback`).

## The project folder

```
project.cdkit            name, pack group, author, version, description, URL
files/<game path>        whole files: new files, textures, models, terrain tiles …
patches/<game path>.cdpatch   changes to a game file: table rows, texts, level objects, byte ranges
branding/                your own start screens
blueprints/              your blueprints (.cdkitbp)
editor/                  editor notes: object groups, locks, notes
build/<group>/           only from `cdkit-cli project build` (0.pamt + 0.paz) – can always be deleted
```

The patches are small text files that describe *what* changed – the runtime applies them to the game's current file
when it builds the mods at game start. That is why most changes survive a game update ([How mods work](How-Mods-Work)).

## Mod & start screens

**Project > Mod & start screens…** (or the Mods section, or the start page) opens a tab with your mod's details and
your own start screens.

![Mod & start screens](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/mod-and-start-screens.png)

- **Mod**: name, author, version, URL, description – saved as soon as you leave a field. *Show the mod's name, version,
  author and URL on the title screen* adds a line behind the copyright.
- **Start screens**, in the order the game plays them: boot splash (image), studio clip, second clip, title in, title
  loop, title out (H.264 MP4, 1920×1080 or 3840×2160, no sound), loading logo and loading background (images), title
  music and loading music (WAV or MP3), the **portal** the character walks into and a **portal voice**. Each slot shows a
  preview and *Game's own* or *own file*, with **Choose…**, **Play back** / **Show** (also the game's original) and
  **Reset**.
- **World entry scene**: the colour of the misty void, the tunnel and the abyss, and the fog density.

Choosing and resetting can be undone (**Ctrl+Z** in the tab). They become game files when the mod is built at game start.

## Changes (Git)

![Changes](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/changes.png)

If [Git](https://git-scm.com/) is installed and your project folder is a Git repository, **Changes** works like a small
Git client:

- the **branch** (switch, create – also from remote branches), **Pull** and **Push** with ahead / behind,
- the **changes** with file icons: stage, unstage, discard (asks first); click one to see its diff in a tab,
- a **commit message** and **Commit** (**Ctrl+Enter**),
- the **history** (optionally of all branches). Right-click a commit: show it, copy the hash, branch from it, check it
  out, cherry-pick, revert, restore files from it.
- Use the chevron beside **Changes** or **History** to fold that list away; CDKit remembers each open / closed state.
- **…** next to Refresh: create / switch / merge a branch, manage remotes, set your Git identity (name and e-mail, for
  this repository only).

Commands that change your files (discard, switch branch, pull, merge …) ask about unsaved edits first and reload the
project afterwards. Sign in to GitHub and others through the Windows Credential Manager or SSH – CDKit never stores
passwords.

> Not a Git repository yet? Open a terminal in the project folder and run `git init` once – or create the repository
> on GitHub and clone it.

## Sharing a project: `.cdpkg`

**Project > Export .cdpkg…** packs the project's source – `project.cdkit`, `files/`, `patches/`, `branding/` – into one
file. **Project > Open .cdpkg…** unpacks such a file into a new project under `%LOCALAPPDATA%\CDKit\projects\<name>` and
opens it (an existing project is never overwritten). To play a shared mod without editing it, import it in **Manage
installed mods** instead; the runtime builds it at the next game start – see
[Sharing and combining mods](Sharing-and-Combining-Mods).
