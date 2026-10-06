# Installation and updates

## What you need

- **Windows 10 or 11**, 64-bit
- **Crimson Desert** installed through Steam
- A graphics card with DirectX 12 for the 3D views
- Optional: the **World Builder plugin** (`cdmodkit.asi`) for [play mode and live preview](Play-Mode-and-Live-Preview)
- Optional: **Unreal Engine** (Epic Games Launcher) if you want to [import Unreal/MetaHuman packages](Importing-Models#unreal-engine-packages)
- Optional: the **Dokany 2.x** driver for the [virtual drive](Virtual-Drive)

## Install

1. Download `CDKit.zip` from the [latest release](https://github.com/Moon-yungg/CDKit-Releases/releases/latest).
2. Unpack it into a folder of your own, for example `C:\Tools\CDKit`.
   - **Do not** unpack it into the game folder. Steam's file check deletes unknown files there.
   - Avoid `C:\Program Files`. CDKit keeps its settings next to `CDkit.exe` and updates itself in that folder, so the
     folder must be writable.
3. Start **`CDkit.exe`**.

CDKit finds the game automatically through Steam. If it cannot, choose **File > Set game folder...** and select the
folder that contains `bin64\CrimsonDesert.exe` (usually `...\steamapps\common\Crimson Desert`).

> CDKit only **reads** the game folder until you install a mod. Installing writes your mod as an extra package and adds
> one entry to the game's package list – see [Building and installing](Building-and-Installing).

## Updates

CDKit checks for a new version when it starts and every few hours afterwards. When one is available you see it in three
places:

- a banner on the **start page** with the release notes,
- **"Update available"** at the bottom right of the status bar,
- a line in the **Output** panel.

![An update offered on the start page](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/update-banner.png)

To update:

1. Click **Download and install**. CDKit downloads the new version and checks that it arrived complete and unchanged.
2. Click **Restart now**. If you have unsaved changes, CDKit asks about them first.
3. CDKit closes, replaces its files and starts again – done.

Your settings (`CDkit.json`) and your projects are not touched by an update.

**Check by hand:** **Help > Check for updates**, or the **Check for updates** button on the start page.
**Turn automatic checks off:** untick **Check for updates automatically** at the bottom of the start page.

### If an update fails

- *"CDKit cannot write to its own folder"* – CDKit is installed in a protected folder. Move it to a folder of your own,
  or download the zip from the release page and unpack it over the old version yourself.
- *"The update server could not be reached"* – check your internet connection; CDKit tries again later.
- If anything went wrong while files were replaced, CDKit puts the old files back and starts the old version. You can
  always download the zip from the release page and unpack it over your installation.

## Where CDKit keeps things

| What | Where |
| --- | --- |
| Settings | `CDkit.json` next to `CDkit.exe` |
| Backups of the game's package list | `%LOCALAPPDATA%\CDKit\backups` |
| Crash reports | `%LOCALAPPDATA%\CDKit\crashes` |
| Your mods | the project folders you create |

## Uninstall CDKit

1. In CDKit, uninstall your mods from the game (Project panel > **Uninstall**), if you want the game back to its
   original state.
2. Delete the CDKit folder.

Steam's **Verify integrity of game files** also restores the game's original state at any time.
