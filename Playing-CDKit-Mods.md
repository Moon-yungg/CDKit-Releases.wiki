# Playing CDKit mods

You found a mod made with CDKit and just want to play it? You do **not** need CDKit for that. The **CDKit Runtime** is
a small download with only the part that loads mods into the game, `cdkit.asi`. It never changes the game's own files:
remove it and the game is exactly as before.

> Making mods yourself? Then install [CDKit](Installation-and-Updates) instead: it contains the runtime and manages your
> mods in [Sharing and combining mods](Sharing-and-Combining-Mods).

## What you need

- **Crimson Desert** (Steam).
- **CDKit Runtime**: `CDKit-Runtime-<version>.zip` on the
  [releases page](https://github.com/Moon-yungg/CDKit-Releases/releases/latest), under *Assets*. Take the newest one,
  or the version the mod's page asks for (or newer).
- **An ASI loader.** It is not part of CDKit; get it from its own page. The common one is
  [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) (the x64 build). Rename its DLL to
  `winmm.dll` (or `dinput8.dll`) and put it into the game's `bin64` folder. Already using other ASI mods? Then you have
  one: keep it.
- The **Microsoft Visual C++ Redistributable** (x64). The game needs it too, so it is normally installed already.

## Install

1. Open the game folder: in Steam, right-click **Crimson Desert > Manage > Browse local files**. It contains `bin64`.
2. Unzip the CDKit Runtime **into the game folder**. Afterwards `cdkit.asi` is in `bin64` next to `CrimsonDesert.exe`,
   and there is a folder `bin64\CDKit\mods`.
3. Put your mods into `bin64\CDKit\mods`:
   - a `.cdpkg` file: as it is, do not unzip it;
   - a `.zip` from a mod site: unzip it and move the `.cdpkg` from inside it;
   - an unpacked CDKit project folder (one with a `project.cdkit` file): the whole folder.
4. Start the game as usual.

```
Crimson Desert\
  bin64\
    CrimsonDesert.exe
    winmm.dll            <- the ASI loader (yours)
    cdkit.asi            <- CDKit Runtime
    CDKit\
      mods\
        better-balance.cdpkg
        new-quests.cdpkg
      loadorder.txt      <- appears after the first start
```

## The first start

After you add, update or remove a mod, the game builds the mods once at its next start. A CDKit window shows what it is
doing: the current step, each mod's state, a progress bar and the time left. This takes from a few seconds to a few
minutes, depending on the mods; then the window closes and the game opens. The next starts without changes skip it.

If the build fails, the window says why and the game **starts without mods** (it continues by itself after 10
seconds). The full log is `bin64\CDKit\runtime\cdkit-redirect.log`; attach it when you ask for help.

## Order, and switching mods off

After the first start, `bin64\CDKit\loadorder.txt` lists your mods. Open it with Notepad while the game is closed:

```
cdkit-loadorder 2
# (a few lines explaining the format)
on mods\better-balance.cdpkg
off mods\new-quests.cdpkg
on mods\my-folder-mod
```

- One mod per line, **highest priority first**: where two mods change the same thing, the upper one wins. Move lines
  to change the order. Mods that change different things all work together.
- `off` switches a mod off but keeps it in the list; change it back to `on` to switch it on.
- A mod in `mods` that has no line yet is added at the end, switched on.
- To remove a mod, delete its file (or folder) from `bin64\CDKit\mods`.
- Lines starting with `#` are comments. `ignore` and `choose` lines come from the CDKit editor; leave them alone.

Save the file; the next game start rebuilds the mods in the new order.

## Updates

- **A mod:** replace its `.cdpkg` in `bin64\CDKit\mods` with the new one.
- **The CDKit Runtime:** unzip the new download over the old one. Your mods and `loadorder.txt` stay.
- **The game:** nothing to do. The next start notices the update and rebuilds the mods. If a mod no longer fits the new
  game version, the window says so and the game starts without mods: switch that mod `off` or wait for its update.

## Uninstall

Delete `bin64\cdkit.asi` and the folder `bin64\CDKit` (your mods are in it: keep the `.cdpkg` files you want). Remove
the ASI loader's DLL too if no other mod uses it. Nothing else is left: the game's own files were never changed. Steam's
**Verify integrity of game files** may remove these files as well; unzip again to bring them back.

## Windows SmartScreen and antivirus warnings

`cdkit.asi` is not code-signed, and it does what game mods do: the ASI loader puts it into the game, where it sends the
game's file reads to the built mods. Antivirus programs sometimes flag such files, especially a new release that few
people have downloaded yet. You may see:

- in the browser or from SmartScreen: "not commonly downloaded" or "Windows protected your PC";
- from Microsoft Defender or another antivirus: the file is quarantined or deleted, often under a generic name such as
  `Wacatac`, `Trojan:Win32/...!ml` or "suspicious".

How to proceed safely:

1. Only use the CDKit Runtime from the official [releases page](https://github.com/Moon-yungg/CDKit-Releases/releases),
   never a re-upload.
2. Check the file: in PowerShell in `bin64`, `Get-FileHash .\cdkit.asi` must match the line **cdkit.asi SHA-256** in
   that release's notes.
3. For a second opinion, scan it on [VirusTotal](https://www.virustotal.com/). A few generic or machine-learning
   detections are typical for an unsigned mod file; many detections are not.
4. If it matches and you trust it, restore it (Windows Security > Virus & threat protection > Protection history >
   Actions > Restore) and allow it. Never switch your antivirus off as a whole.

Please report a false positive, so the next release is not flagged: for Microsoft Defender at the
[Microsoft file submission](https://www.microsoft.com/en-us/wdsi/filesubmission) ("Home customer", "Incorrectly detected
as malware", naming *CDKit Runtime* and its version); other vendors have a similar form. Tell us on
[Discord](https://discord.gg/HfkShRJZU) too, with the vendor, the detection name and the version.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| No CDKit window, mods missing, no `bin64\CDKit\runtime` folder | The ASI loader is missing or has the wrong name, or `cdkit.asi` is not directly in `bin64`. Check the antivirus quarantine. Install the current [Visual C++ Redistributable](https://aka.ms/vc14/vc_redist.x64.exe). |
| The window shows a failure | Read its message; the log is `bin64\CDKit\runtime\cdkit-redirect.log`. Switch the mod it names `off` in `loadorder.txt`. |
| A mod has no effect | Is it `on` in `loadorder.txt`? Is a mod above it changing the same thing? Is it really a `.cdpkg` (not still inside a `.zip`)? |
| The first start takes long | Normal after a change: the mods are built once. Later starts are fast again. |
| "Problem with the game installation" after the 2026-10-29 update | An older runtime or another mod manager changed `meta\0.papgt`. Let Steam verify the game files and use CDKit Runtime 0.4.0 or newer. |
| The game closes right after the splash screen | Another ASI mod with its own file loading (such as a Crimson Route build) runs beside `cdkit.asi`. Move one of them out of `bin64`. |
| UI mod: the game hangs on a black screen | The mod's panels need compiled `.uibinary` files: use CDKit Runtime 0.4.0 or newer; the log names a panel it could not compile. |

More: [Troubleshooting and FAQ](Troubleshooting), or ask on [Discord](https://discord.gg/HfkShRJZU).
