# Effect preview

A particle effect of the game (a `.pae` file) opens on its **Effect** tab: the effect plays in a 3D view of its own,
and you can change how it looks and save the change into your mod. The first target is the route effect the game
draws to a boss or a goal (`effect/binary__/releasebin/pafx_com_tracking_way_001e.pae`), but every effect opens there.

![The Effect tab of the tracking-way route effect](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/effect-preview.png)

> The preview is an **approximation**. It follows the file's emitters, spawn timing, sub emitters, ribbons, colours and
> textures, with additive light and a glow (bloom). The game's own shaders, curves, vector fields and speed rules are
> not simulated, so check the result in the game.

## Opening an effect

In **Game files** (Assets area), search for `type:.pae` or a name such as `tracking_way`, then open the file. The tab
starts on **Effect**; **Tree** and **JSON** show every field of the file. If your project already changes the file,
you see your version.

## The view

- Left button turns the camera, the right or middle button moves it, the wheel zooms. **F** frames the route,
  **Space** pauses.
- Toolbar: play / pause, start again, frame the route, playback speed (0.1× to 2×), **Bloom** on or off, the time and
  how many particles and ribbon points are alive.
- The grid is 1 m (10 m for long routes); the thin blue line is the sample route.

## Emitters and their values

The list on the right shows the effect's emitters. The checkbox in front of an emitter only hides it in the preview.
A **Carrier** draws nothing itself: it runs along the route and spawns the other emitters (in the route effect the
`beam_003` runner spawns the orange strip `sub_4`, its head `sub_head` and the sparks `par_pillar_weak`).

Select an emitter to change it. Each field's tooltip names the game field it writes.

| Field | What it does |
| --- | --- |
| **Drawn** | whether the game draws this emitter at all |
| **Colour**, **Brightness** | the base colour and its strength; brightness above 1 makes it glow |
| **Glow colour**, **Glow brightness** | the emissive colour and its strength (the light colour the effect casts is adjusted with it) |
| **Opacity** | 0 = only the glow is visible |
| **Width (m)** | the size of a particle, or the width of a ribbon |
| **Lifetime (s)** | how long a particle (or a piece of a ribbon) lives: longer = a longer trail |
| **Pulse interval (s)** | the time between two spawns: on the runner, how often a pulse starts |
| **Spawn count** | how many spawn at a time; 0 turns the emitter off |
| **Most at once** | how many may be alive at the same time |

Colours in the file are linear; the colour picker shows them as normal (sRGB) colours and converts them for you.

## The sample route

The game gives a route effect its points while it runs; the file itself only has a straight placeholder. The preview
therefore uses a **sample route** you can shape: pick a preset (a 40 m curve, or the file's own 100 m straight track),
add or remove points and type their coordinates. **Runner speed** 0 lets a runner cover the whole route in its
lifetime; a value in m/s lets it run at that speed instead. The route is not saved into the file.

## Saving

Your changes play in the preview as you type. **Save into the project** (disk icon) writes them into your project as a
small patch of the game's file; **Discard changes** drops them. A changed effect replaces the game's for everything
that uses it, including the game's own uses of the same file.

Ideas for the route effect: a steadier line instead of short pulses comes from a shorter **Pulse interval** on
`beam_003` (for example 0.25 s, with **Most at once** 16) and a longer **Lifetime** on `sub_4` (for example 4 s).
Setting the runner's **Spawn count** to 0 turns the whole route off.

## Command line

`cdkit-cli effect <path.pae>` lists an effect's emitters and their values (`--json` for scripts).
`--set "<emitter> <key> <value>..."` (several separated by `;`) changes values, into a project with `--project <dir>`
or into a file with `-o`. `--frames <dir>` renders the preview as PNG frames, for example:

```
cdkit-cli effect effect/binary__/releasebin/pafx_com_tracking_way_001e.pae --set "1 color 0.1 0.4 1;1 emissiveColor 0.1 0.4 1" --frames frames --count 60
```

Keys: `color`, `emissiveColor`, `brightness` (three numbers), `emissiveBrightness`, `opacity`, `scale` (width),
`lifetime`, `spawnTerm`, `spawnCount` (min and max), `maxParticles`, `render` (0 or 1). See [Command line](Command-Line).
