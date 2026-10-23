# Game file integrity and rollback

Two commands in the **Game** menu work on the installed game files themselves:

- **Verify game file integrity…** checks every file of an installed Steam game against Steam's own file list and shows
  what is missing, changed or added. It can repair the missing and damaged files.
- **Roll back game version…** puts an older version of the game back, for example when a game update broke a mod you
  rely on. Afterwards CDKit keeps Steam from updating the game again until you allow it.

Both open the same dialog, a short wizard (*Step 1 of 3* …). Quit the game first: CDKit does not check, repair or roll
back files while the game is running.

> The **Nexus edition** has no **Roll back game version…** and does not repair: it opens no internet connection of its
> own. **Verify game file integrity…** still checks the files; to repair them, use Steam: **Properties > Installed
> Files > Verify integrity of game files**. See [Editions](Installation-and-Updates#editions).

## Verify game file integrity

1. **Game > Verify game file integrity…**
2. Choose the **Game**. The list has every installed Steam game, Crimson Desert is selected; the game's folder is shown
   below it.
3. Click **Check files**. CDKit lists the game folder, compares every file block with the version Steam has installed
   and sorts out added files and folders. **Cancel integrity check** stops it.

The result:

- **Information** – the numbers of modified files, missing files, changed blocks, added files and missing folders, and
  the estimated download size of a repair.
- **File list** – every file, grouped: *Missing*, *File integrity check failed*, *File integrity verified*.
- **Modified files**, **Missing files**, **Added files**, **Missing folders** – the paths, for a changed file with how
  many of its blocks differ.

*No missing, modified, or added game files were found.* means the game is exactly as Steam installed it.

Installed mods show up here too: CDKit's runtime (`bin64\cdkit.asi`), the ASI loader and the mod folder `bin64\CDKit`
as **added files**. That is expected – see [How mods work](How-Mods-Work). Mods that an older CDKit version installed
into the pack files also show the game's package list (`meta\0.papgt`) as a **modified file**.

### Repair

If files are missing or damaged, **Repair missing and damaged files** appears under the result:

1. Read the **Repair authorization** (the same download and sign-in notice as for a rollback, see below) and tick
   *I have read this notice and authorize downloading and writing the selected game files.*
2. Click **Repair missing and damaged files**. CDKit signs in to Steam, downloads only the files that need it, and checks
   each download.
3. Review the list, then **Apply repair**. The files are written the same safe way as a rollback.

A repair puts back the original of every modified file. Added files (the runtime and your mods in `bin64\CDKit`) stay,
and the runtime builds your mods against the repaired files at the next game start. Mods an older CDKit installed into
the pack files are put back when CDKit reports *Game files changed* on its next start (**Reinstall mods**).

## Roll back game version

### Step 1: Choose version and settings

- **Game** – the Steam game to roll back.
- **Platform depot** – the game's Steam download depot (usually there is only one).
- **Filter versions** – type a version number or a Manifest ID to narrow the list.
- **Version to restore** – CDKit's list of the Crimson Desert versions with their date and Manifest ID. *Installed*
  marks the version you have, *Cached* one that is already downloaded. You can also type any Manifest ID of the depot
  (for example from SteamDB). For other Steam games the list shows the versions whose manifests are in Steam's cache.
- **External download and privacy** – what CDKit downloads and keeps (see [Steam sign-in](#steam-sign-in)), and
  **Keep Steam login files**.
- **Block Steam updates for this game folder** – ticked while the block is on. A finished rollback switches it on by
  itself, see [Update block](#update-block).
- Tick *I have read this notice and authorize downloading and writing the selected game files.*

Click **Roll back old version** (it appears once you choose a version that is not installed).

### Step 2: Analyze installed files

CDKit downloads DepotDownloader the first time, signs in to Steam (a QR code, see below), loads the file list of the
chosen version and compares it with your installed files. Only files that differ are downloaded. Then it checks the
download size against the free space.

**Review download plan** shows the **Estimated download size**, the **Available cache space**, the **Download cache**
folder and the file list. Click **Confirm and download**.

### Step 3: Download and verify files

The files are downloaded into CDKit's rollback cache and each one is checked against Steam's file list (*Downloading*,
*Downloaded, awaiting verification*, *File integrity verified*). **Pause** and **Resume** at any time. A download that
was interrupted – even by closing CDKit – comes back paused; **Resume** continues where it stopped.

When all files are verified (*Files are ready for review*), click **Apply rollback**.

### How the rollback is applied

The rollback is one transaction: either all files change, or none.

1. Before it writes anything, CDKit backs up every game file it will replace or remove, and Steam's app manifest for
   the game, into the rollback cache, and records what it is about to do.
2. Each new file is checked once more, then swapped in. Files that the old version did not have are removed.
3. Steam's app manifest is set to the old version, so Steam knows which version is installed.
4. The backups are deleted, and the [update block](#update-block) is switched on.

If a step fails, CDKit puts the backed-up files back at once. If the apply is interrupted – CDKit closed, a crash, a
power cut – CDKit recovers on its next start: the dialog opens by itself, puts the original files back and shows
*Interrupted transaction recovered*. Click **Apply rollback** again when you are ready.

While a rollback task is pending (downloading, paused, ready or applying), the dialog stays open and **Close** is
unavailable. Finish it, or click **Cancel** to give it up. After a restart CDKit reopens the dialog at the step where the
task stopped.

> After a rollback the runtime builds your mods against the older game files at the next start. A mod made for a newer
> game version may not work with the older one (the mod list marks it **Other game build**).

## Steam sign-in

The download from Steam uses **DepotDownloader**, an open-source Steam download tool by SteamRE (licence: GPL-2.0).

- CDKit does not include it. It downloads the official Windows release from the project's GitHub page the first time
  you need it, checks its size and SHA-256 checksum against fixed values before unpacking, and checks the program again
  before every start. A file that does not match is never run.
- It runs unmodified, as a separate program in the background. CDKit only reads its output.
- It is not in the Nexus edition of CDKit.

Signing in:

1. CDKit shows a QR code: **Scan this QR code with the Steam mobile app**.
2. *After scanning, approve the sign-in request in the Steam app.*

The Steam account must own the game. CDKit never sees your password or Steam Guard codes, and saves neither.

### Keeping the login

After a successful sign-in, CDKit keeps DepotDownloader's login files so the next download needs no QR code.
**Keep Steam login files** decides for how long: **Until CDKit closes**, or 1, 3, 7, 14, 30 or 90 days after the last
use. When the time is up, CDKit deletes them on its next start; with **Until CDKit closes** it deletes them when CDKit
closes. The login files include the sign-in token DepotDownloader remembers for Steam.

To sign out at once, clear **Steam login files** in [Free up space](#free-up-space). That removes CDKit's login files
and the sign-in token that DepotDownloader remembered for Steam, so the next download asks for a QR code again.

## Update block

Without it, Steam would update the game straight back to the newest version. After a rollback CDKit denies your Windows
account write access to the game folder and to Steam's app manifest of the game, so Steam's updater cannot change them.

- **Allow updates again:** **Game > Roll back game version…**, untick **Block Steam updates for this game folder**.
  CDKit puts back the exact permissions the folder had before, and Steam can update the game again.
- You can tick the box yourself too, to hold the current version (the game must be closed).
- Only one game folder can be blocked at a time.
- Changing the mod list or the runtime with CDKit (editor or `cdkit-cli`) still works while the block is on: CDKit
  lifts it for its own write and puts it back right after, and says so in the log. If CDKit is closed in between, it
  puts the block back on its next start.

Other tools cannot write into the game folder while it is blocked – allow updates first, or install through CDKit.

## Free up space

**File > Free up space…** (or **Settings > Storage > Free up space…**) shows three entries for this feature:

| Entry | What it is | Clear |
| --- | --- | --- |
| **Steam rollback download cache** | the downloaded files of rolled-back versions and repairs | Not while a rollback task is pending – finish or cancel it first. A finished rollback no longer needs it. |
| **DepotDownloader tool** | the downloaded DepotDownloader program | Downloaded again the next time it is needed. |
| **Steam login files** | the saved Steam sign-in | Signs you out: the next download shows the QR code again. |

All three live in the `CDkit` folder next to `CDkit.exe` (`steam\rollback`, `tools\depotdownloader`,
`steam\depotdownloader-login`). The rollback cache can grow to many gigabytes; the check in step 2 tells you before the
download starts if the drive is too small.

## Common messages

- *Steam's depot manifest cache was not found. Open Steam, verify the game once, then retry.* – the check needs Steam's
  own file list of the installed version. Let Steam verify the game once.
- *Quit the running game before …* – close Crimson Desert, then try again.
- *Another Steam game folder is already locked.* – allow updates for the other game first.
- *The installed game version changed after the download.* – Steam updated the game in the meantime; start the rollback
  again.
- *Steam was not found on this computer.* – these commands work only with a Steam installation.
