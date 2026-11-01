# Texture Workshop

**Texture Workshop** is CDKit's offline image editing panel. It lets you change texture pixels, preview the result, undo edits, export a PNG, or save a compressed DDS override to the open Mod project. It does **not** modify installed game files.

Open **Assets → Materials**, choose a DDS texture if you want to edit an existing game or project image, select **Texture Workshop** in the toolbar and click **Open with tool**. The same Materials page includes the other image workbenches in its tool selector.

## Open an image

Use **Open picture…** for a PNG, JPEG, WebP or BMP on your computer. Use **Open DDS or picture…** for the Windows file picker, which can also decode supported DDS textures. Both choices load the picture into the editor's canvas.

The picture is scaled down if necessary: the editing canvas supports at most **2048 pixels on either axis**, and the native DDS picker provides a preview, not always the original full-resolution data. Keep an original backup when working with large or special-purpose textures.

## Edit and preview

Choose an operation in the **Operation** selector, adjust its value if the tool offers one, then click **Apply**. Operations are computed on a worker so the UI can remain responsive. The available operations include:

| Group | Operations |
| --- | --- |
| Color | Grayscale, invert, sepia, warm/cool tint, brightness, contrast, saturation, hue rotation, gamma |
| Pixel selection | Posterize, black-and-white threshold |
| Color channels | Red, green, blue, alpha-channel preview |
| Transparency | Opacity, alpha cutoff |
| Geometry | Horizontal flip, vertical flip, 90°/180°/270° rotations |
| Detail | Blur and sharpen |

Changes update the live canvas. **Undo** and **Redo** recover previous edits; **Show original / Show edited** compares the current result with the source. The editing history has a limited number of states, so keep the source image if you need longer-term versions.

### Paint transparency

Choose **Paint transparent** or **Paint opaque** to erase or restore alpha under a circular brush. Adjust the **Brush radius** and drag on the canvas. Each completed brush stroke is recorded as one undoable change. Turn the brush off before using other controls if you no longer want to paint.

Alpha editing changes the stored pixels of the edited texture. Use PNG export to preserve alpha; when saving as DDS, review the chosen texture's channel semantics.

## Export PNG

Click **Export PNG…**, choose a location in the Windows save dialog, and save the edited image. Exporting does not require a Mod project and does not overwrite game assets.

## Save DDS to a Mod project

1. Open or create a Mod project.
2. Load and edit an image in Texture Workshop.
3. Enter a **canonical game DDS texture path** (a relative path ending in `.dds`) for the override you intend to create.
4. Click **Save DDS to project** and review the confirmation.
5. Inspect the new override in the project's file list and verify its material usage.

The editor encodes the pixels to DDS and writes them to the current Mod project, not into the game installation. A texture saved under a **new** path is not automatically connected to a material; change the related material reference separately. Existing project overrides at that path may be replaced after confirmation.

**Important texture limitations:** this is a general-purpose color/alpha editing workbench, not an automatic normal-map, packed ORM, shader, or HDR workflow. Filtering, resizing and lossy BCn compression may change channel values or fine detail. Always check target dimensions, format and material rendering before publishing. No in-game result is implied by the editor showing a valid preview.

## Related tools

- **[Bulk texture auto-match](Game-Files#bulk-texture-auto-match)** suggests game-file targets for external textures and lets you review a batch replacement into the Mod project. It prevents duplicate destinations. Source and target extensions must match; **PNG bytes cannot be written as DDS bytes**.
- **Recolor Variants** generates four distinct color variants, lets you select outputs, and saves PNGs or project DDS files.
- **Item Icon Creator** makes a framed 256×256 icon from a picture or an item's rendered model and can attach it to an item.
- **Layer Studio** provides separate image layers, blending modes, alpha masks, editable `.cdlayers` projects and flattened PNG/DDS output.
- **Texture Converter** decodes and encodes BCn DDS with mipmap controls and a side-by-side decoded readback preview.
- **Texture Upscale** uses a separately installed Real-ESRGAN NCNN executable for single images or folders.
- **[Command line](Command-Line)** has `texture edit` for the same 25 pixel operations, plus texture encode/decode and batch commands. The source image is never edited in place.

See also [Game files](Game-Files) and [Items, shops and loot](Items-Shops-and-Loot) for using texture changes in equipment Mods.
