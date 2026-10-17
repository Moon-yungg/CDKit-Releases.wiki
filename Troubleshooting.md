# Troubleshooting and FAQ

## CDKit does not start / the window stays white

CDKit's interface needs the **Microsoft Edge WebView2 Runtime**. It is part of Windows 11 and every up-to-date
Windows 10; if it is missing, install it from Microsoft ("WebView2 Runtime, Evergreen") and start CDKit again.

## CDKit cannot find the game

**Settings > Game folder** (or **Game > Set game folder...**): choose the folder that contains `bin64\CrimsonDesert.exe`
– usually `...\steamapps\common\Crimson Desert` – and click **Apply now**. No restart needed.

## "… is in use (is the game running?)" when installing

Close Crimson Desert completely (check the task manager) and install again. The game locks its packages while it runs.

## My changes are not in the game

1. Did you **save**? Tabs with unsaved edits show a `*`; the status bar shows how many are unsaved.
2. Did you **build and install** after the last change? **Build** only creates the local package. **Install into the game...**
   rebuilds and installs it; the Build section and start page mark a mounted but stale or incomplete package *out of date*.
3. Was there a **game update**? Build and install again – see
   [Building and installing](Building-and-Installing#after-a-game-update).
4. Does another mod change the same thing? The mod installed **last** wins.
5. Look at **Problems** (**Ctrl+J**): the build reports what it had to leave out.

If Install reports that readback verification failed, CDKit has removed the project group from the mount index. Check
the Output panel for the verification error, correct the cause, then install again.

## The world looks broken: sunken or floating buildings

Another mod is installed that changes the same levels (for example an older test build of your own project). Check
**Getting ready** on the start page and `cdkit-cli info`: every group above `0000` is a mod. Uninstall the ones you do not
want – CDKit shows the world as the game would load it, including other installed mods.

## Doors and other gimmicks in one area stop working

The game loaded a sector level (`sector_X_Z.palevel`) twice: every door, lever and other gimmick in that sector breaks –
a door shows a second, rigid leaf, or any key opens it. CDKit prevents this by hiding the game's copy when it installs
your mod, so it happens when the mod was installed another way, or when two mods change the same sector level
(**Problems** lists that under *Sector levels*; `cdkit-cli verify` checks it too). Install your project with CDKit, or
uninstall the other mod. See [Sector levels](World-Editor#sector-levels).

## The game crashes or behaves strangely after installing my mod

1. Uninstall the mod (**Project** area > **Build** > **Uninstall from the game...**) and check that the game works again.
2. Undo your last changes, or remove files from the project, until you find the cause. Your Git history
   ([Changes](Projects-and-Version-Control#changes-git)) makes this much easier.
3. Steam's **Verify integrity of game files** always restores the original game.

Please report the problem with **Help > Report a bug…** (see [below](#reporting-a-bug-or-suggesting-a-feature)) or on
[Discord](https://discord.gg/HfkShRJZU), with what you changed.

## "Game files changed" when CDKit starts

A game update, Steam's file check or another mod tool replaced game files that CDKit changed when it installed a mod (the
package list `meta\0.papgt`, or a base package index for an edited sector level). Quit the game and choose
**Reinstall mods** to put your mods back, or **Remove mods** to take them out and restore the game's files. If CDKit says
it cannot repair the files, let Steam **Verify integrity of game files**. Details: [How mods work](How-Mods-Work#after-a-game-update).

## How do I get rid of all mods?

Uninstall them in CDKit, or let Steam **Verify integrity of game files**.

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
