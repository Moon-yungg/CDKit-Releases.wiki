# Game files

The **Assets** area (**Ctrl+8**) shows every file of the game – over two million – as the game sees them, merged from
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

**Audio** has two pages: **Audio files** is a searchable library grouped into **Voice**, **Sound effects**, **Background music** and
**Unclassified audio**. Voice rows include all installed language media and show matching dialogue text where available;
recordings without text stay in the list. Loose WEMs with no reachable bank event stay in Unclassified audio. Sound rows
show event and sound names where the bank provides them. Play a row immediately, or
select several rows to export MP3 or original WEM files. With a project open, replace selected recordings with WAV,
MP3, M4A, WMA or ready WEM files. One source file applies to every selected row; multiple files are matched by filename
stem and then selection order. The **Sound** page plays a selected `.wem`, `.bnk` or `.wav` file and inspects banks.

## Looking at files

A single click opens a file as a preview tab, a double click keeps it. The tab has a view for each way to look at the
file:

| File | Views |
| --- | --- |
| Models (`.pam`, `.pamlod`, `.pac`, `.pat`) | **Model** (3D, with size, vertices, triangles, parts; trees sway, **Wind** turns it off; **Cloth** on cloaks, armour, flags and ropes: the cloth simulation's particles - pinned ones red - their links and the collision shapes; the **Cloth simulation** section shows and changes the simulation material's values), **Edit model**, **Collision** |
| Prefabs | 3D and **Structure** (the prefab's parts) |
| Levels (`.palevel`) | the level in 3D, **Tree**, **JSON** |
| Characters' appearance (`.app_xml`) | **Appearance**: the whole outfit in 3D |
| Particle effects (`.pae`) | **Effect**: the effect animated, its colours and timing changeable ([Effect preview](Effect-Preview)) |
| Animations (`.paa`) | **Animation** on the skeleton, play / pause, timeline; **Clip data**: the clip's metadata file (length, root motion, foot contacts) and its LOD copy |
| Animation metadata (`.paa_metabin`) | **Clip data**: length, root motion keys, foot contacts, ranges |
| Action charts (`.paac`) | the clip table ([Characters and NPCs](Characters-and-NPCs#action-charts)) |
| Motion blending (`.motionblending`) | **Blending**: the skeleton, the blended animations (click to open), the parameter dimensions and examples |
| Attack info (`.paatt`) | **Attacks**: the attack tuning list (where each attack plays, damage and stagger skill with level, hit arc, impulse level, attack names); pick one to change its fields ([Characters and NPCs](Characters-and-NPCs#attacks-and-projectiles)) |
| Projectile info (`.paproj`) | **Projectiles**: every projectile with its named shot data (speed, gravity, life time), what each arrow fires, the attacks a hit plays; shot values changeable |
| Character proxies (`characterproxymatchingtable.pacpmt`) | **Character proxies**: every skeleton's movement capsule (height, width, mass, obstacle box, swim heights), changeable |
| Animation constraints (`.papr`) | **Constraints**: the bones driven by constraints and expressions (jiggle bones, look-at helpers), weights and expressions changeable |
| AI share values (`.pashv`) | **Share values**: every value with its kind, override set and value, filterable |
| Character customization (`.paccd`) | **Customization**: the decoration parameters by name, editable ([Characters and NPCs](Characters-and-NPCs#customization-and-proportions)) |
| Skeleton variations (`.pabc`) | **Proportions**: each bone's segment scale and length, editable ([Characters and NPCs](Characters-and-NPCs#customization-and-proportions)) |
| Shaders (`.padxil`) | **Contents**: the render pass and pipeline the shader belongs to, its stage, inputs and outputs, resources; **Disassembly**: its compiled code ([Shaders](#shaders)) |
| Game XML: fracture settings (`_fractureconfig.xml`), sockets (`.sockets.xml`), animation sets (`.animset.xml`), physics flags (`.hkt.xml`), material instances (`.pami`, `.pac_xml`), materials (`.material`), skinned decals (`.mi`), customization (`.paccd_xml`), cloth parameters, UI atlases | **Data**: what the file holds in plain words; fracture settings, sockets, animation sets and material values editable ([Sockets, breakable models, materials](#sockets-breakable-models-and-material-parameters)) |
| Textures | image with channels and mip levels |
| Sounds (`.wem`, `.bnk`) | **Audio** player; a bank shows its events, containers and media, each playable and replaceable ([More editors](More-Editors#audio)) |
| Data tables | the table ([Data tables](Data-Tables)) |
| String files (`.paloc`) | **Strings** ([Texts](Texts-and-Translations)) |
| Structured data | **Tree** and **JSON**, **Text** for text files |
| Far-distance trees (`.pampg`), tree impostors (`.imp`, `.impostor`), effect flip-books (`.seqmt`), splines (`.spline`, `.spline2d`), sound bank lists (`.pasound`), root signatures (`.pars`) and other small game formats | **Contents**: what the file holds in plain words |
| Everything | **Hex** (raw bytes) |

The inspector's **File info** shows size, stored size, compression, encryption, which package the file comes from,
which other packages have it – and what your project does with it. Its buttons: **Open**, **Add to project**,
**Export…**.

## Exporting

Right-click a file > **Export…**, or select several (**Ctrl/Shift+click**, **Shift+arrows**, **Ctrl+Space**,
[Selecting several entries](Editor-Overview#selecting-several-entries)) and export them with their folders. Textures
are exported as normal `.dds` files. **Export a path list** writes the paths of a selection into a text file.

## Downloadable Content (DLC)

Crimson Desert's downloadable content resides in the `dlc/` directory (for example `dlc/dlc_01/`).
By default, CDKit automatically mounts all official DLC pack groups with priority over base-game packages,
merges texture header caches (`dlc/<tag>/meta/0.pathc`), and decodes DLC tables and levels.

- **Toggle & Selection in UI**: Under **Settings** (**Ctrl+,**) > **Downloadable content (DLC)**, you can turn DLC loading on or off globally (default: on) and select or deselect specific DLC packages (e.g. `dlc_01`). Click **Apply & reload** to reload game data with the chosen DLC configuration without restarting.
- **World Editor Classification**: DLC levels, ocean ruins, islands and boss-rush stages are classified into their own dedicated **DLC** level group (`dlc`), allowing you to view and toggle DLC map footprints independently.
- **Command Line**: Pass `--no-dlc` to any `cdkit-cli` command to ignore DLC packages, or use `cdkit-cli dlc` (`info`, `summary`, `ls`, `tables`) to inspect DLC packs and data.

## Changing a file

- **Add to project** copies the file into your project; from then on CDKit opens your copy. Edit it and **Ctrl+S**.
  Many edits of a game file are saved as a small patch instead of a full copy, so they survive game updates
  ([How mods work](How-Mods-Work)). **Remove override** in the file's tab takes your version out again.
- **Replace from external file(s)…** replaces a file with one of yours (an edited texture, for example); for several
  files at once the names must match the game's.
- Right-click a folder: **Create file here…**, **Import files here…**, **Import folder here…**; **Rename** a project
  file (this hides the game's file at the old path; **Undo** in the message, or **Ctrl+Z** here, renames it back).
- **Package versions:** right-click > open the version of a file from a specific package (read-only), e.g. to compare
  the original with another mod's.

> Textures must keep the size, mip count and format of the original, otherwise the game cannot use them – the build
> warns you.

## Models, collision and the model editor

- **Edit model** (a `.pam`, or right-click an object in the World tab): select vertices, edges or faces, move them with
  **G** (**X/Y/Z** lock an axis), paint vertex colour, sculpt, smooth, delete, recompute normals, simplify, generate
  levels of detail, take over an OBJ as a new mesh, and toggle each material submesh in **Layers**. In **Materials**,
  change colour and the base-colour texture, or open **Material parameters** for the full named material values, such
  as switching the material class, gloss / roughness and the normal-map texture when the material declares them. A texture value can search the game
  and project for `.dds` files, open its current file, or replace it from an external file. Class and parameter edits
  share the mesh editor's **Undo** and **Save to project**.
- **Collision** (a `.pam` or `.hkx`): the collision over the model, each part with its shape type (convex, box,
  cylinder, capsule, triangle mesh, ...) and its **Surface** (what the game plays and shows when something touches it:
  stone, wood, ice, cloth, ... or any number). **Generate collision** builds a new one from the model: **Automatic**
  (what the game would use: one hull for solid shapes, the exact triangle mesh for large or open ones such as floors,
  walls and stairs, convex pieces for the rest), **One convex hull**, **Convex pieces** (resolution, number of pieces,
  concavity) or **Exact triangle mesh**; move, rotate and scale single pieces. A surface change alone is saved into the
  file as it is, nothing else in it changes.
- **Physics files** (characters, vehicles and ragdolls, `character/bin__/havokphysics`) open in the same tab with their
  bodies, materials and joints: set a body's motion (static, keyframed, dynamic), material, mass, damping, gravity and
  switches (does not collide, trigger events, bounces, soft contacts, back faces), and a material's friction, static
  friction and bounciness (restitution). The game's own per-body settings from the `.hkt.xml` beside the file
  (BlockWallUp, IsPhantom, UseFreeClimb, ...) are shown with them. Their shapes cannot be regenerated.
- **File > Compare game and project models...** shows the game's model and your project's side by side.
- **Shaders of a material**: in the **Model** panel the code button beside a part lists the compiled shaders its
  material draws with, per render pass and stage, with how many variants agree with the material's settings (for
  example **AlphaTest**); a click opens the shader.

## Sockets, breakable models and material parameters

The **Model** panel shows more of a model than its geometry:

- **Sockets**: the named points other things attach to (weapons in the hand, items on the back, effect trails). The
  **Sockets** toggle draws them on the skeleton as small axes (x red, y green, z blue), moving with the animation.
  Below **Sockets** in the side pane, pick a socket to change its name, parent bone, position and rotation, add a copy
  under a new name or remove it. The changes go into your project's copy of the socket file.
- **Breakable**: a mesh that breaks in the game comes with a broken copy (`_breakable.pam`) and the settings the
  fracture tool cut it with (`_fractureconfig.xml`). The section shows them per mesh node: fracture type (wood,
  concrete, metal, glass, tree), smallest debris size, split into parts, do not break, no collision and more. The game
  breaks the precomputed copy, so a change here shows in the game only once the copy is made again; CDKit does not
  make it yet.
- **Material parameters**: the settings button beside a part lists its material's parameters by name with value,
  type, default and range (the description from the game's material file in the tooltip), also the ones left at their
  default. Typing a value saves it into the project's `.pami` / `.pac_xml`.

The **Animation** tab of a clip and a chosen clip in an action chart list the **Animation sets** it belongs to: an
attachment (a tail, a cloak, a weapon part) plays its own clip while its parent plays this one. Open an
`.animset.xml` to change those pairs, its suffix and default clip on its **Data** tab.

## Shaders

The game's shaders are the `.padxil` files under `shadercache__/d3d12/windows` (about 77,000, compiled ahead of time;
there is no shader source in the game). Opening one shows what it is for: the render pass (for example
`GBufferBindlessTerrainRenderPass`), the pipeline, the shader file and function it was compiled from, its switches
(permutation), its inputs and outputs and the resources it reads. The **Disassembly** tab shows its compiled code
as Microsoft's shader compiler prints it. Shaders are read-only in CDKit: changing one is not supported.

## Contents

**Contents** reads out the small game formats that have no editor of their own: which tree models a level's
far-distance view places and where, the frame grid of an effect flip-book, the events and banks of a sound bank list,
the points of a spline, and so on. Two of them can be changed there (a project must be open):

- **Far trees** (`leveldata/.../proxylod/<level>.pampg`): enter a world X / Z and a radius, then **Remove**. The trees
  the game draws in the distance around that spot are taken out of this level's far view – useful when you cleared an
  area of vegetation and the trees would still show from afar. Your project gets its own copy of the file.
- **Flip-book grid** (`effect/texture/<texture>.seqmt`): when you replace a flip-book texture with one that has a
  different number of cells, enter its columns and rows and **Apply grid**; every frame then covers its whole cell.

Neither has been tried in the game yet.

A spline file (`.spline`, `.spline2d`) also draws its curves above the text: an effect path in 3D (drag to turn it),
a curve preset flat.

To take the far trees out of every level around a spot at once, use the World view's **Far trees** layer
([World editor](World-Editor)).

## Hex

**Hex** shows the raw bytes: offset, bytes and text, 16 per row. Click a byte, type to change it; **Save** writes a
checked byte patch (or a full copy) into your project. The length of the file stays the same.

## Tip

To open game files directly in other programs (an image editor, a text editor …), mount them as a
[virtual drive](Virtual-Drive).


## Texture Workshop (offline image editing)

The **Assets > Texture Workshop** panel provides editable pixel operations, a canvas preview and project export. You can also open it from the command palette by searching for **Texture Workshop**. It works with images from your own disk, without requiring a game session.

Open a PNG, JPEG, WebP or BMP with **Open picture…**, or use **Open DDS or picture…** for the Windows image picker (including supported DDS formats). The workbench offers grayscale, inversion, sepia, brightness, contrast, saturation, hue, gamma, posterization, threshold, warm/cool tint, RGB/alpha channels, opacity and cutoff, flips, 90/180/270-degree rotation, blur and sharpening. Choose a tool and click **Apply**; the pixel work runs on a worker thread. **Undo**, **Redo** and **Show original / Show edited** are available. **Paint transparent / Paint opaque** edits the alpha mask with an adjustable circular brush; each stroke is one undoable change.

**Export PNG…** opens the Windows save dialog and exports the edited pixels. With a project open, entering a canonical in-game DDS asset path and clicking **Save DDS to project** produces a compressed DDS project override after confirmation. It does not change the installed game files or automatically rewire any material to the new asset path. Maximum edit dimensions are 2048 px on either axis (native DDS import uses a reduced preview); lossy resizing/compression and BCn encoding may not preserve special packed texture semantics. Verify target dimensions, channel layout and resulting appearance before publishing. These pixel tools are not yet available as separate CLI commands.

For bulk replacement, **Bulk texture auto-match** scans source images, proposes game-file matches and lets you correct targets before applying. A selected source-to-target mapping is preserved when saving; an ambiguous or duplicate game target must be resolved. The source file extension must match the target file extension (convert PNG to DDS in the Texture Workshop first when necessary).


## Five UI-first CDMW-style production workflows

The Assets area now includes five independently usable workflows; documentation and limitations are in `CDKit/docs/CDMW_FIVE_CORE.md`.

**Bulk Texture Auto-Match:** choose a source folder, review ranked game-path candidates, manually correct a destination, select rows, confirm the source-to-target map and apply to the open Mod project. Sources and targets must use the same file type; a PNG is not a DDS replacement. The host preserves the reviewed mapping and protects against duplicate destination paths.

**Recolor Variants:** import a texture, generate ruby/jade/azure/violet RGBA variants, compare the four images and choose which to export. The output can be PNG files in a local folder or new DDS texture assets in an open Mod project. You must still connect each result to an equipment material manually.

**Layer Studio:** import up to eight images as real pixel layers (PNG/JPEG/WebP/BMP or DDS via the system picker). Reorder layers, toggle visibility, set per-layer opacity and normal/multiply/screen blending, and erase or restore per-layer alpha mask areas. Undo/redo, flattening to PNG or project DDS, and **Save/Open editable layer project…** are available. The `.cdlayers` project stores all source layers and masks and can be reopened for further editing. The maximum editing canvas is 1024×1024; project downloads use the embedded browser's download handling.

**Texture Converter:** open a picture or DDS, pick BC1, BC3, BC4, BC5, BC7 or BC6H and the Mipmap count, export a DDS to disk or save it to the current Mod project, then compare the original preview with an actual decoded readback of the output. This is CPU encoding, not GPU/DX12 acceleration. BC1/BC4/BC5 discard some channels; normal maps and packed material channels require careful target selection.

All changes to a Mod project require that project to be open. These workflows do **not** write to the installed game, do not attach new textures to materials automatically, and do not certify results inside the live game.
