# Virtual drive

The virtual drive shows the game's files – together with your project's changes – as a normal drive in Windows Explorer,
for example `V:\`. Any program can open them directly: an image editor for textures, a text editor for data, Blender for
exported models.

**Saving a file on that drive saves it into your project.** New files and renamed files go into your project too.
Deleting files is not supported.

## Requirements

- The **Dokany 2.x** driver. Download it from the [Dokany releases](https://github.com/dokan-dev/dokany/releases) and
  install it once. Without it CDKit says that the Dokany runtime is not installed – everything else works without it.
- Loaded game data and an open project.

## Mount

**File > Mount virtual files** >

- **Mount as drive...** – choose a free drive letter (V to Z), or
- **Mount in folder...** – choose an **empty folder** on an NTFS drive.

The drive is called *Crimson Desert*. **File > Unmount virtual files** removes it again; closing CDKit unmounts it too.
Only one mount is possible at a time.
