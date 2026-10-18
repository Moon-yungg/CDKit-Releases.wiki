# Game files

The **Assets** area (**Ctrl+6**) shows every file of the game – over two million – as the game sees them, merged from
all its packages. You can look at any of them, export them, or replace them with your own version.

![A model opened from Game files](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/model-view.png)

The navigator has **Game files** and **3D Models**, and three tools: **Audio**, **Model** and **Hex**.

## Finding files

- Type into **Search files**: words match file names; a term with `/` matches whole paths. Up to 2,000 hits.
- Narrow down with `path:folder` and `type:.dds` (or `ext:`), e.g. `cart type:.pam`.
- The star shows only your favourites (right-click a file or folder > favourite).
- The list button adds the columns **Size**, **Stored**, **Group** and **Flags**.
- **Ctrl+P** finds files from anywhere, and you can paste a game path there.
- Files that a mod overrides (they are in several packages) are orange.

**3D Models** lists every `.pam` and `.pac` model of the game and your project with a picture, filterable by format and
favourites.

## Looking at files

A single click opens a file as a preview tab, a double click keeps it. The tab has a view for each way to look at the
file:

| File | Views |
| --- | --- |
| Models (`.pam`, `.pamlod`, `.pac`, `.pat`) | **Model** (3D, with size, vertices, triangles, parts), **Edit model**, **Collision** |
| Prefabs | 3D and **Structure** (the prefab's parts) |
| Levels (`.palevel`) | the level in 3D, **Tree**, **JSON** |
| Characters' appearance (`.app_xml`) | **Appearance**: the whole outfit in 3D |
| Particle effects (`.pae`) | **Effect**: the effect animated, its colours and timing changeable ([Effect preview](Effect-Preview)) |
| Animations (`.paa`) | **Animation** on the skeleton, play / pause, timeline; **Clip data**: the clip's metadata file (length, root motion, foot contacts) and its LOD copy |
| Animation metadata (`.paa_metabin`) | **Clip data**: length, root motion keys, foot contacts, ranges |
| Action charts (`.paac`) | the clip table ([Characters and NPCs](Characters-and-NPCs#action-charts)) |
| Motion blending (`.motionblending`) | **Blending**: the skeleton, the blended animations (click to open), the parameter dimensions and examples |
| Attack info (`.paatt`) | **Attacks**: records by type, events and the hit names |
| AI share values (`.pashv`) | **Share values**: every value with its kind, override set and value, filterable |
| Character customization (`.paccd`) | **Customization**: the decoration parameters by name, editable ([Characters and NPCs](Characters-and-NPCs#customization-and-proportions)) |
| Skeleton variations (`.pabc`) | **Proportions**: each bone's segment scale and length, editable ([Characters and NPCs](Characters-and-NPCs#customization-and-proportions)) |
| Textures | image with channels and mip levels |
| Sounds (`.wem`, `.bnk`) | **Audio** player; a bank lists its sounds |
| Data tables | the table ([Data tables](Data-Tables)) |
| String files (`.paloc`) | **Strings** ([Texts](Texts-and-Translations)) |
| Structured data | **Tree** and **JSON**, **Text** for text files |
| Everything | **Hex** (raw bytes) |

The inspector's **File info** shows size, stored size, compression, encryption, which package the file comes from,
which other packages have it – and what your project does with it. Its buttons: **Open**, **Add to project**,
**Export…**.

## Exporting

Right-click a file > **Export…**, or select several (**Ctrl/Shift+click**, **Shift+arrows**, **Ctrl+Space**,
[Selecting several entries](Editor-Overview#selecting-several-entries)) and export them with their folders. Textures
are exported as normal `.dds` files. **Export a path list** writes the paths of a selection into a text file.

## Changing a file

- **Add to project** copies the file into your project; from then on CDKit opens your copy. Edit it and **Ctrl+S**.
  Many edits of a game file are saved as a small patch instead of a full copy, so they survive game updates
  ([How mods work](How-Mods-Work)). **Remove override** in the file's tab takes your version out again.
- **Replace from external file(s)…** replaces a file with one of yours (an edited texture, for example); for several
  files at once the names must match the game's.
- Right-click a folder: **Create file here…**, **Import files here…**, **Import folder here…**; **Rename** a project
  file (this hides the game's file at the old path).
- **Package versions:** right-click > open the version of a file from a specific package (read-only), e.g. to compare
  the original with another mod's.

> Textures must keep the size, mip count and format of the original, otherwise the game cannot use them – the build
> warns you.

## Models, collision and the model editor

- **Edit model** (a `.pam`, or right-click an object in the World tab): select vertices, edges or faces, move them with
  **G** (**X/Y/Z** lock an axis), paint vertex colour, sculpt, smooth, delete, recompute normals, simplify, generate
  levels of detail, take over an OBJ as a new mesh, and change colour, texture and visibility per material. **Save**
  writes the model into your project.
- **Collision** (a `.pam` or `.hkx`): the collision pieces over the model; **Generate collision** decomposes the model
  anew (resolution, number of pieces, concavity); move, rotate and scale single pieces.
- **File > Compare game and project models...** shows the game's model and your project's side by side.

## Hex

**Hex** shows the raw bytes: offset, bytes and text, 16 per row. Click a byte, type to change it; **Save** writes a
checked byte patch (or a full copy) into your project. The length of the file stays the same.

## Tip

To open game files directly in other programs (an image editor, a text editor …), mount them as a
[virtual drive](Virtual-Drive).
