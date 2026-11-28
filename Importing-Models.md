# Importing models

CDKit turns your own 3D models into objects and characters the game can use. All imports are in the **Project** menu
(and in the command palette, **Ctrl+K**, type `import`).

## Static objects and trees

**Project > Import model...** – for anything that does not move by itself: buildings, props, rocks, trees.

Formats: `.obj .fbx .gltf .glb .dae .stl .ply .3ds .blend .3mf .x3d` (everything the importer can read).

The import window shows a live preview of every level of detail and lets you choose:

| Option | Meaning |
| --- | --- |
| **Behavior** | **Static object** (`.pam` / `.prefab`) for normal objects, **Native tree** (`.pat`) for trees that sway in the wind – with **Simulate wind** in the preview; how far each branch and leaf card moves is worked out from your model's shape |
| **Up axis** | X, Y or Z is up – turn it if your model lies on its side |
| **Engine material**, **Alpha handling** | The game material per material of your model, and how transparency is handled (opaque, alpha test, translucent) |
| **Textures** | Which of the model's maps are taken over, the texture quality (Fast / Balanced / High) and the **Base-color texture format**: BC1 / BC3 (smaller) or BC7 (sharper color gradients and alpha edges; the same size as BC3, twice BC1's) |
| **Static model LODs** | Simpler versions for far distances, with their triangle counts |
| **Collision** | Makes the object solid so players cannot walk through it |

After the import a report lists what was converted and what was missing. The object appears in the Prefab Browser under
**Project imports**, ready to be [placed](Placing-Objects).

- **Project > Import model folder...** imports every model of a folder and its subfolders in one go.
- Drop a model file from Windows Explorer onto the 3D view to import it and place it there.

### Textures from Blender

An FBX from Blender takes its pictures along only if they are files on disk or embedded in the FBX. Pictures that live
only inside the `.blend` – for example every picture of a model you opened from a `.glb` – are just a name in the FBX
and arrive missing (the object gets a neutral grey). In Blender's **Export FBX** window set **Path Mode** to **Copy**
and turn on **Embed Textures** (the small button next to it). The import window says so when a texture of an FBX is
**File not found**.

A model **with a skeleton** belongs into the character import below.

## Rigged characters

**Characters** area > **Character import** (or **Project > Character import**) – for models with a skeleton and
optionally animations. Formats: FBX, glTF / GLB, Collada.

| Option | Meaning |
| --- | --- |
| **Name** | Name of the character in your project |
| **Body type** | Human man, human woman, troll … – which game skeleton it uses (suggested from the skeleton) |
| **Fit** | **Keep the model's proportions**, or stretch it onto the game skeleton |
| **Character scale** | Size correction, with the resulting height |
| **Equipment** | For models made of several pieces: which piece goes into which slot (head, torso, hands, legs, feet) |
| **Bone mapping** | Which of your bones matches which game bone – filled in automatically, editable |
| **Textures, materials** | Texture size and the material for each part |
| **Convert the model's animations** | Takes your animations along |
| **Use it for the game's …** | Replaces the look of an existing game character with your model |

The preview plays the model's own clips (retargeted) or the game's motions for its type; right-drag to orbit, wheel to
zoom.

For a character that also appears in the world, use the [New character assistant](New-Characters) – it includes this
import as its first step.

## Unreal Engine packages

**Project > Import from Unreal Engine...** imports **MetaHuman** and **Fab** packages (`.mhpkg`, `.zip`, `.uproject`).

- You need **Unreal Engine** installed through the Epic Games Launcher, at least as new as the package. CDKit uses it in
  the background to export the package; progress shows in the status bar.
- The first import of a package can take several minutes (Unreal prepares shaders). Later imports are fast.
- The body becomes the character, the other meshes become outfit pieces in their slots.

## Replacing a game character's model

**Characters** area > **Characters** > a character > **Import and replace model...** gives that character your model.

## Exporting models

- **Project > Export model...** (with a model file open): OBJ, glTF (`.glb`), FBX or Collada; a character `.pac` also
  **rigged** on its game skeleton; a tree at a chosen level of detail. Armour, cloaks, saddles and bags export rigged as
  well. glTF and FBX carry the base-color textures inside the file.
  A rigged character GLB also connects normal, packed AO/roughness/metalness, emissive and alpha-mask maps; alpha masks
  are combined into base-color alpha. Its skeleton keeps weighted or animated bones and their parent chain, so unrelated
  rig branches do not clutter the Blender armature. The game's layered grime/cloth blend is still approximate.
- In the Model view of a character: **Export rigged model...** (mesh, skeleton, textures and the playing motion),
  **Export skeleton animation...** and **Import edited animation...** – edit an animation in Blender and bring it back.
  An edited model also goes back into armour, cloaks and heads: their cloth and face data stay as in the game file
  (the cloth simulation does not follow a changed shape).
  An imported or edited animation goes into the project together with its metadata file (with the new length; a game
  clip's foot contacts kept) and the copy distant characters play, as every game animation has them.
  Facial scalar clips use the skeleton's named pose set in preview and export. GLB carries the resulting facial
  motion as ordinary bone rotation and position keys, preserving bone scale keys as well, including clips that
  contain only facial curves.
  Importing an edited GLB keeps those bone keys; it does not restore the original scalar controls or apply them again.
  Export reports an error if the matching pose set or a required named pose is missing.
  Imported GLB files are released immediately, so you can save over or delete the exchange file while CDKit is open.

Use it to edit a game model in Blender and import it again. An edited cloak or other cloth piece keeps the game's cloth
simulation: its new vertices are attached to the simulation as the game's own are - hair, beards and chains to the
strand of the part they belong to (not tried in the game yet).

**Edit in Blender…** opens the model in an empty Blender scene and saves it back with every bone influence (the game
moves a vertex with up to six bones; Blender's own glTF export keeps four unless told otherwise). If you export a GLB
from Blender yourself, tick **Data > Armature > Include All Bone Influences** in the glTF export window, keep the
material names, and leave the armature in its rest pose; otherwise the outfit can bend apart from the body in the game.
