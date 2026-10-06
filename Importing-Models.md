# Importing models

CDKit turns your own 3D models into objects and characters the game can use. All imports are in the **Project** menu.

## Static objects

**Project > Import model...** – for anything that does not move by itself: buildings, props, rocks, trees.

Supported formats: `.obj .fbx .gltf .glb .stl .ply .dae .3ds .blend .3mf .x3d`

The import window shows a preview and lets you choose:

| Option | Meaning |
| --- | --- |
| **Asset type** | **Static object** for normal objects, **Native tree** for trees that sway in the wind |
| **Up axis** | Turn this if your model lies on its side |
| **Smooth normals** | Smooth shading for models without their own normals |
| **Reduce polygon count** | Makes very detailed models lighter |
| **Import … textures / normal maps / surface maps / height maps** | Which of the model's textures to take over |
| **Material** | The game material used for each material of your model, and how transparency is handled |
| **Texture quality** | Fast / Balanced / High |
| **Collision** | Makes the object solid, so players cannot walk through it |
| **Generate reduced LODs** | Simpler versions for far distances (better performance) |

After the import the object appears in the prefab browser under **Project imports**, ready to be
[placed](Placing-Objects).

**Project > Import model folder...** imports every supported model of a folder (and its subfolders) in one go.

> Tip: you can also drag a model file from Windows Explorer straight into the 3D view.

A model **with a skeleton** is automatically handled as a character (below).

## Rigged characters

**Project > Import character...** – for models with a skeleton (and optionally animations).
Formats: `.fbx .gltf .glb .dae .blend`

| Option | Meaning |
| --- | --- |
| **Name** | Name of the character in your project |
| **Body type** | Human man, human woman, or troll (big) – which game skeleton it uses |
| **Fit** | **Keep the model's proportions**, or **Stretch onto the game skeleton** |
| **Character scale** | Size correction |
| **Equipment** | For models made of several parts: which part goes into which slot (head, torso, hands …) |
| **Texture size**, **Materials** | Texture resolution and material choice |
| **Bone mapping** | Which of your bones matches which game bone (filled in automatically) |
| **Convert the model's animations** | Takes your animations along |
| **Use it for the game's …** | Replaces the look of an existing game character with your model |

The preview can show the model **on the game skeleton** or **on the model's skeleton** (right-drag to orbit, wheel to
zoom). After the import CDKit shows a report of what it did.

To make a full character that appears in the world, use the [New character](New-Characters) assistant – it includes
this import as its first step.

## Unreal Engine packages

**Project > Import from Unreal Engine...** imports **MetaHuman** and **Fab** packages (`.mhpkg`, `.zip`, `.uproject`).

- You need **Unreal Engine** installed through the Epic Games Launcher, at least as new as the package. CDKit uses it in
  the background to export the package.
- The first import of a package can take several minutes (Unreal prepares shaders). Later imports of the same package
  are fast.
- The file dialog opens in your Fab library folder if you have one.

## Replacing a character's model

In the **Characters** workspace, select a character and choose **Import and replace model...** to give an existing game
character your model.

## Exporting models

**Project > Export model...** saves the open or selected model:

- characters as **rigged glTF** (`.glb`, with skeleton) or OBJ,
- objects and trees as **OBJ**.

Use it to edit a game model in Blender and import it again.
