# Installation and updates

## What you need

- **Windows 10 or 11**, 64-bit (on Windows 11, Mica and other window materials are optional and off by default)
- **Crimson Desert** installed through Steam
- A graphics card with **DirectX 12** for the 3D views
- The **Microsoft Edge WebView2 Runtime** – already part of Windows 11 and of every up-to-date Windows 10
- An **ASI loader** in the game's `bin64` folder (for example Ultimate ASI Loader) so the game loads CDKit's runtime
  `cdkit.asi` and with it your mods – see [Installing and testing](Building-and-Installing#what-you-need-once)
- Optional: the **World Builder plugin** (`cdmodkit.asi`) for [play mode and live preview](Play-Mode-and-Live-Preview)
- Optional: **Unreal Engine** (Epic Games Launcher) to [import Unreal/MetaHuman packages](Importing-Models#unreal-engine-packages)
- Optional: the **Dokany 2.x** driver for the [virtual drive](Virtual-Drive)
- Optional: **Git** for the [Changes section](Projects-and-Version-Control#changes-git)

## Install

1. Download `CDKit.zip` from the [latest release](https://github.com/Moon-yungg/CDKit-Releases/releases/latest).
2. Unpack it into a folder of your own, for example `C:\Tools\CDKit`.
   - **Not** into the game folder: Steam's file check deletes unknown files there.
   - Not into `C:\Program Files`: CDKit keeps its settings next to `CDKit.exe` and updates itself in that folder, so the
     folder must be writable.
3. Start **`CDKit.exe`** (capital K). On the first start Windows may show "Windows protected your PC": click **More info** and
   **Run anyway**. Older versions used different capitalization; the updater replaces the old executable with the correctly
   cased name on Windows.

On the very first start CDKit asks you to accept its **license**: CDKit is free and may be shared unchanged; it may not
be sold or shared in changed versions. What you make with CDKit belongs to you, and what you do with it is up to you.
You are responsible for holding the rights to every asset in your mods (models, textures, sounds, texts, code); mods
with assets you have no licence for - for example files of Crimson Desert or other games - may not be distributed, and
the CDKit authors are not liable for mods. The full text is `LICENSE.txt` beside `CDKit.exe`.

Then the **setup** opens: language and appearance, the game folder, and your first project – see
[Getting started](Getting-Started). CDKit finds the game through Steam; if it cannot, choose the folder that contains
`bin64\CrimsonDesert.exe` (usually `...\steamapps\common\Crimson Desert`). You can change it any time in
**Settings > Game folder** – **Apply now** takes effect without a restart.

> CDKit never changes the game's own files. Installed mods are kept in `bin64\CDKit`, and the `cdkit.asi` runtime in
> `bin64` builds them and shows them to the game when it starts, so Steam's file check and game updates leave them
> alone – see [How mods work](How-Mods-Work).

## Updates

CDKit checks for a new version when it starts and every few hours afterwards. When one is ready you see it

- as a banner on the **start page** with the release notes,
- in **Settings > Updates**,
- as a line in the **Output** panel.

To update:

1. Click **Download and install**. CDKit downloads the new version and checks its size and checksum.
2. Click **Restart now**. If anything is unsaved, CDKit asks first (Save all / Discard all / Cancel).
3. CDKit closes, replaces its files and starts again – done.

If something goes wrong while the files are replaced, CDKit puts the old files back, starts the old version and tells
you in **Settings > Updates**.

- **Check by hand:** **Help > Check for updates**, or **Check now** in **Settings > Updates**.
- **Turn automatic checks off:** untick **Look for updates automatically** in **Settings > Updates**.

### If an update fails

- *CDKit cannot write to its own folder* – it is installed in a protected folder. Move it to a folder of your own, or
  unpack the zip from the release page over the old version yourself.
- *The update server could not be reached* – check your internet connection; CDKit tries again later.
- *The last update could not be installed; CDKit kept the previous version* – a file of CDKit was in use (for example by
  a virus scanner). Try again, or unpack the zip from the release page over your installation.
- You can always download `CDKit.zip` from the release page and unpack it over your installation.

## Editions

CDKit comes in two editions with the same editors:

- **Standard** (`CDKit.zip` from the [release page](https://github.com/Moon-yungg/CDKit-Releases/releases/latest)) can
  reach the internet when you allow it. It has the updater, [automatic translation](Translation), the built-in wiki,
  the Web panel, the Steam download ([game version rollback and repair](Game-File-Integrity-and-Rollback)), and bug,
  feature and crash reports sent from inside CDKit ([Troubleshooting](Troubleshooting#reporting-a-bug-or-suggesting-a-feature)).
- **Nexus edition** (on Nexus Mods) opens no internet connection of its own, as Nexus Mods requires for tools. It
  leaves out all of those features:
  - updates come through the Nexus page: unpack the new zip over your installation;
  - **F1** and **Help > Wiki** open this wiki in your browser;
  - links open in your browser instead of the Web panel;
  - **Verify game file integrity** only checks the files. To repair them, use Steam's **Verify integrity of game
    files**;
  - bug reports and crash reports go to our [Discord](https://discord.gg/HfkShRJZU) by hand (**Copy trace** on the
    Crash reports page).

  The Changes section's push, pull and fetch stay. They run your own installed Git with the remotes you set up.

You can tell the Nexus edition by its title bar, which reads **CDKit (Nexus Edition)**. **About CDKit** and the start page
say so too.

## Where CDKit keeps things

| What | Where |
| --- | --- |
| Settings (`webeditor.json`), preview pictures, caches, crash-recovery snapshots | the `CDkit` folder next to `CDKit.exe` |
| Installed mods, their load order and the runtime's build and log | `bin64\CDKit` in the game folder, beside `cdkit.asi` |
| Backups of the game's package list (only from older CDKit versions that installed into the pack files) | `%LOCALAPPDATA%\CDKit\backups` |
| Crash reports | `%LOCALAPPDATA%\CDKit\crashes` |
| Your mods | the project folders you create |

## Uninstall CDKit

1. If you want the game without mods, choose **Project > Manage installed mods… > Disable all mods** first.
2. Delete the CDKit folder.
3. To remove the runtime completely, delete `cdkit.asi` and the `CDKit` folder from the game's `bin64` folder (and the
   ASI loader, if nothing else uses it). Steam's file check does not remove them, because they are not game files.
