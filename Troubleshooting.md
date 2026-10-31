# Troubleshooting and FAQ

## CDKit does not start / the window stays white

CDKit's interface needs the **Microsoft Edge WebView2 Runtime**. It is part of Windows 11 and every up-to-date
Windows 10; if it is missing, install it from Microsoft ("WebView2 Runtime, Evergreen") and start CDKit again.

## CDKit cannot find the game

**Settings > Game folder** (or **Game > Set game folder...**): choose the folder that contains `bin64\CrimsonDesert.exe`
– usually `...\steamapps\common\Crimson Desert` – and click **Apply now**. No restart needed.

## "Close Crimson Desert before changing the runtime or installed mods."

Close Crimson Desert completely (check the task manager) and try again. The game holds the runtime and its mod build
open while it runs.

## My changes are not in the game

1. Did you **save**? Tabs with unsaved edits show a `*`; the status bar shows how many are unsaved.
2. Is the project in the mod list and **switched on**? **Project > Install current mod** adds it; **Manage installed
   mods** shows its state. Then **restart the game** – mods are built when the game starts.
3. Is an **ASI loader** in `bin64`? Without one the game never loads `cdkit.asi` and no CDKit mod appears
   ([Installing and testing](Building-and-Installing#what-you-need-once)).
4. Did the build at game start fail? The loading screen says so; read `bin64\CDKit\runtime\cdkit-redirect.log`.
   **Test build** in **Manage installed mods** runs the same build without starting the game. A load order the game
   would refuse while loading is stopped by the [load checks](Sharing-and-Combining-Mods#combine-mods-load-order-and-conflicts), with the mod
   and the row named. A hand-written patch line with a mistake (such as `remove 1 8ec4...` without the `@` before the
   object) is reported with its line number.
5. Does another mod change the same thing? The mod **higher in the load order** wins, unless you chose another winner
   under **Check conflicts**.
6. Look at **Problems** (**Ctrl+J**): it reports what a build had to leave out.

After a game update nothing needs to be done: the runtime builds your mods again at the next start
([Building and installing](Building-and-Installing#after-a-game-update)).

If Install reports that readback verification failed, CDKit has removed the project group from the mount index. Check
the Output panel for the verification error, correct the cause, then install again.

## The world looks broken: sunken or floating buildings

Another mod changes the same levels (for example an older copy of your own project in the mod list, or a mod of another
mod manager). Check **Manage installed mods** and `cdkit-cli info`: every group above `0000` is a mod. Switch off or
remove the ones you do not want – CDKit shows the world as the game would load it, including other installed mods.

## Doors and other gimmicks in one area stop working

The game loaded a sector level (`sector_X_Z.palevel`) twice: every door, lever and other gimmick in that sector breaks –
a door shows a second, rigid leaf, or any key opens it. CDKit prevents this by hiding the game's copy when it installs
your mod, so it happens when the mod was installed another way, or when two mods change the same sector level
(**Problems** lists that under *Sector levels*; `cdkit-cli verify` checks it too). Install your project with CDKit, or
uninstall the other mod. See [Sector levels](World-Editor#sector-levels).

## The game crashes or behaves strangely after installing my mod

1. Switch the mod off (**Project > Disable current mod**, or **Disable all mods** in **Manage installed mods**), start
   the game and check that it works again.
2. Undo your last changes, or remove files from the project, until you find the cause. Your Git history
   ([Changes](Projects-and-Version-Control#changes-git)) makes this much easier.
3. If the game does not start at all, move `cdkit.asi` out of `bin64` (the game then starts without any CDKit mod);
   Steam's **Verify integrity of game files** restores the game's own files.

Please report the problem with **Help > Report a bug…** (see [below](#reporting-a-bug-or-suggesting-a-feature)) or on
[Discord](https://discord.gg/HfkShRJZU), with what you changed.

## Where to find a game loading error

Open **Game > Game logs** in CDKit to see the recent launcher logs and follow the newest one. Starting the game from
CDKit opens the panel and follows the log as the game writes it. The files are also in
`%LOCALAPPDATA%\Pearl Abyss\log`; choose `Launcher_YYYY_MM_DD_HH_MM_SS_PID.log` from the time you started the game.
The CLI can list and read them, or follow the stream:

```powershell
cdkit-cli game-log list
cdkit-cli game-log read latest --errors-only
cdkit-cli game-log follow latest --errors-only
```

For data issues, first use the game's own log and match it to the start that failed. CDKit's combined **Project > Check
projects and files…** catches malformed supported files, reports format-specific warnings and identifies source
conflicts. It skips unknown formats and cannot reproduce asset lookups, launch conditions or every game-side validation.
The executable scan records code references as static research, not a guarantee that a particular error or warning
will happen.

## "Table iteminfo not found" / "table characterinfo not found"

CDKit 0.3.3 and older cannot read the game after its update of 2026-10-29 (DLC 1): the tables moved and changed. Update
CDKit (and the CDKit Runtime) to 0.4.0 or newer ([Installation and updates](Installation-and-Updates)).

## The game says there is a problem with the game installation

Since the 2026-10-29 update the game refuses a changed package list (`meta\0.papgt`), whoever changed it (an older CDKit
install, another mod manager). Let Steam **Verify integrity of game files** and use CDKit 0.4.0 or newer: its runtime
changes no game file.

## The game closes right after the splash screen

Another ASI mod that loads files of its own through the same game functions runs beside `cdkit.asi` (seen with a
Crimson Route build of 2026-10-31). Move one of them out of `bin64` until both share one runtime. After a game update
the runtime's in-memory package stays off until a CDKit release has been checked on that game build; mods then load
file by file (`cdkit-redirect.log` says "In-memory group: off"). `bin64\CDKit\group-inject.off` (an empty file) switches
it off by hand.

## "Game files changed" when CDKit starts

This only concerns mods that an **older CDKit version** installed straight into the game's pack files: a game update,
Steam's file check or another mod tool replaced game files that such an install changed (the package list
`meta\0.papgt`, or a base package index for an edited sector level). Quit the game and choose **Reinstall mods** to put
them back, or **Remove mods** to take them out and restore the game's files. If CDKit says it cannot repair the files,
let Steam **Verify integrity of game files**. Mods in the current load order are not affected: the runtime leaves the
game's files alone ([How mods work](How-Mods-Work#after-a-game-or-mod-manager-update)).

## The build fails with "pack chunk size differs from its index"

Another ASI mod changes the game's pack files while they are read (a modified Seasons did). CDKit now measures the
packs the way the game sees them, so this should no longer stop the build. If it still does, `cdkit-redirect.log`
lists the other plugins and the file functions they hook; send it with **Help > Report a bug…**. When a build stops
because game files changed while it ran, the log names the files that changed, so you can find the program writing
into the game folder.

## The loading screen appears every time I start the game

The runtime builds again when a mod, the load order, a conflict choice or the game's packages changed. If nothing
changed and it still builds every time, a tool may be touching game files outside `bin64` (their size or modification
time changes); `bin64\CDKit\runtime\cdkit-redirect.log` records what the runtime found and what it decided.

## How do I get rid of all mods?

**Project > Manage installed mods… > Disable all mods**; the game reads only its own files at the next start. To remove
CDKit's runtime as well, delete `cdkit.asi` and the `CDKit` folder from `bin64`.

## The 3D view is slow

- **View > Rendering**: *Visual quality* Performance, *Anti-aliasing* off, *Texture detail* Performance, shadows lower,
  *Local lights* off.
- Switch off **Ground cover** (**V**) and **Distant objects** in **Layers**.
- Zoomed far out, the world shows much more at once – zoom in.
- With the game running at the same time, both share the graphics memory; CDKit steps down by itself (*Graphics memory
  low* in the status bar).

## Play here does not work

The **Play** panel and **Getting ready** on the start page tell you why. Usually the **World Builder plugin**
(`bin64\cdmodkit.asi`) is not installed, or the game is already running. See [Play mode](Play-Mode-and-Live-Preview).

## Unreal import: "no Unreal Engine installation found"

Install Unreal Engine with the Epic Games Launcher – at least the version the package was made for.

## Virtual drive: the Dokany runtime is not installed

Install the Dokany 2.x driver – see [Virtual drive](Virtual-Drive).

## CDKit crashed

Next time you open the project, CDKit offers to **restore your unsaved edits** ([Crash recovery](Editor-Overview#crash-recovery)).
Crash reports are written to the `crashes` folder of CDKit's data folder (`%LOCALAPPDATA%\CDKit`, or the `CDkit` folder
beside `CDkit.exe`); the **Crash reports** page (the bug icon at the foot of the
activity bar) lists them with **Send report…**, **Show in Explorer** and **Copy trace**. Please send the newest one:
**Send report…** opens a short form (what you were doing, optionally your Discord name) and posts the crash trace to
our [Discord](https://discord.gg/HfkShRJZU). Your Windows user name and profile folder are removed from the trace first,
and any path like `C:\Users\John\…` (also in what you type) becomes `C:\Users\<user>\…`; the large `.dmp` file stays
on your PC. In the Nexus edition, post the `.txt` on Discord yourself.

## Reporting a bug or suggesting a feature

**Help > Report a bug…** and **Help > Suggest a feature…** send your text straight to our
[Discord](https://discord.gg/HfkShRJZU), together with the CDKit and Windows versions and the editor language. Add your
Discord name if we may ask you about it.

You can add up to **3 screenshots**: **Add image…** picks a file, **Paste** (or **Ctrl+V** in the form) takes one from
the clipboard, for example after **Win+Shift+S**. CDKit never takes a screenshot by itself. Bug reports (and crash
reports) can also attach the **editor log** (the Output panel's lines), with your user name and profile folder
removed; switch it off in the form if you prefer. Feature requests send no log.

The first time, CDKit asks whether it may contact the report server (**Settings > External access > Bug and crash reports (Discord)**). Sending takes a few seconds: a short anti-spam check
runs on your PC first. One report per kind per minute; if you send more, CDKit asks you to wait.

## The window layout is messed up

**View > Reset layout** – your open tabs stay open.

## I want to start in the world, not on the start page

Untick **Show the start page when CDKit starts** in **Settings > Startup**.

## I want to run the setup again

**Help > Run setup wizard again…**

## Where are my settings?

In `webeditor.json` in the `CDkit` folder next to `CDkit.exe`. Delete it (with CDKit closed) to start with default
settings.
