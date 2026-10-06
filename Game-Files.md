# Game files

The **Files** workspace (**Ctrl+3**) shows every file of the game – over two million – as a folder tree. You can look at
any of them, export them, or replace them with your own version.

![The Files workspace](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/files.png)

## Finding files

- Type into the search box. Words match file names; a term with `/` matches whole paths.
- Narrow down with `path:folder` and `type:.dds` (or `ext:`), e.g. `horse type:.prefab`.
- **Favorites only** shows just the files you marked (right-click > **Add to favorites**).
- **View > Find file** (**Ctrl+Shift+F**) jumps to the search; **File > Open game path...** (**Ctrl+P**) opens a path you
  copied.

## Looking at files

Double-click a file. CDKit opens it in the matching viewer; tabs at the bottom switch between views:

| File | Views |
| --- | --- |
| Models, objects, places | 3D view; models also **Model Edit** |
| Characters | 3D view and **Animation** (play its animations) |
| Textures | Image view with channels and mip levels |
| Sounds and voices | **Audio** player |
| Data tables | **Table** – see [Data tables](Data-Tables) |
| Text tables | **Strings** – see [Texts](Texts-and-Translations) |
| Structured data | **Tree** and **JSON** |
| Everything | **Hex** (raw bytes) |

![A prefab in the 3D viewer](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/prefab-viewer.png)

The **File Info** panel shows which package a file comes from – and whether a mod replaces it.

## Exporting

Right-click a file > **Extract...**, or select several and **Export selected...** (keeps the folder structure).
Textures are exported as normal `.dds` files.

## Changing a file

- **Add to project** – copies the file into your project. From then on CDKit opens your copy; edit it and **Save to
  project** (**Ctrl+S**).
- **Replace from external file...** – replaces the file with one of yours (e.g. an edited texture). For several files at
  once, the files must have the same names as the game's.
- Right-click a folder: **Create file here...**, **Import files here...**, **Import folder here...** to add new files.

> Textures must keep the size and format of the original, otherwise the game cannot use them – the build warns you.

Files that your project changes are highlighted in the tree.

## Tip

To open game files directly in other programs (an image editor, a text editor …), mount them as a
[virtual drive](Virtual-Drive).
