# Characters and NPCs

The **Characters** area (**Ctrl+7**) holds everything about people and creatures. Its navigator has two tools at the
top – **Character import** and **New character** – and the sections **Characters**, **Clothing**, **Body & Face Finder**
and **Action Charts**.

- **Characters** – every character of the game and the NPCs **you** created in one list; the **Modified** chip shows
  only yours and the game characters your project changes. A character's detail tab includes its romance eligibility
  field. **+** (**New NPC**) adds an NPC.
- **Clothing** – equipment and NPC clothing and what they are made of.
- **Body & Face Finder** – the game's body, face, eye, hair and clothing models, filtered by kind, to find a part for a
  look.
- **Action Charts** – which animations a character plays for which action.

## Romance eligibility

Open a character's tab and use **Romance eligibility** to change **Eligible for romance and marriage**. The game's
`_isMarriageable` flag marks eligibility; it does not add romance quests or dialogue. If the same character has a row in
a mounted DLC table, that source gets its own switch, so the base and DLC values are not confused. DLC-only character
rows are still available in the generic table editor. Whether the game loads modified DLC tables has not been verified.

The first time you switch this on, CDKit warns you not to enable it for child NPCs. You can continue after confirming;
the editor does not block the change based on a character's age or identity. The warning appears once in the editor.

The command line offers the same list and edit:

```text
cdkit-cli romance [search] [--table characterinfo|characterinfo.dlc_01] [--project <dir>] [--json] [--limit N]
cdkit-cli romance edit <character-key> 0|1 --project <dir> [--table characterinfo|characterinfo.dlc_01]
```

When an edit changes the flag from `0` to `1`, the CLI prints the child-NPC warning and continues with the edit.

## NPCs

![A new NPC](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/npc.png)

Start with **New character…** – the [New character assistant](New-Characters) walks you through model, role, animations
and place – or **New NPC**. Every NPC opens in its own tab; several can be open side by side.

An NPC needs a look. On **General > Appearance** there are four ways:

- **Look like a game character…** – pick any character of the game (with its outfit picture): the NPC wears its
  appearance, skeleton and variation; nothing is imported, and it moves with the game's animations. The Model list then
  shows **Looks like <name>**.
- **Game appearance…** – any outfit (`.app_xml`) of the game, put on the body of a character that wears it. Both its
  Appearance document and the composer use a viewport-area transparency mask: sky and outfit stay together inside the
  viewport, and the page shows through around its edge. Menus and dialogs keep their separate masks.
- **Create or edit appearance…** – put a look together yourself: a body template (race, age, body type), face or
  head, hair and any number of clothing pieces, previewed as a whole outfit in 3D. Turn on **Skeleton** in the preview
  toolbar to show every bone connection. **Edit skin tint…** and **Edit face and eye materials…** open the chosen
  body's or face's materials. Saving is one step you can undo.
- A **character model** you imported into the project (**Character import**, or the New character assistant).

| Page | What you set |
| --- | --- |
| **General** | Name (for every language), description, internal name, look (see above) and scale, and the game character it **behaves like** – its AI, action charts, reactions and interactions come from that character, its stats are the starting point. It follows the chosen look until you pick another. |
| **Stats** | Health, damage and other values |
| **Reactions** | How it notices and reacts to the player – also the whole reaction table |
| **Faction** | Its faction, whom it is hostile to, and which groups it belongs to |
| **Loot** | What it drops (item, chance, minimum, maximum) and which weapons it carries – rows open in the inspector's **Loot** part. A saved NPC also tells whether every carried item resolves to a worn model: an item whose data is there but whose prefab is not found in the game is why an NPC can look like it wears nothing. |
| **AI** | Its behaviour tree, and with a project its values: see [The AI](#the-ai) below |
| **XML** | A saved NPC's `characterinfo` row as XML: one leaf per editable value, by its patch path (lengths, counts and type tags follow from the data and are not listed). **Save XML** writes the changed values into the project as one undo step and reads the form again; it is switched off while the form has unsaved changes – save those first (**Ctrl+S**). |

**Ctrl+S** saves the NPC into the project. **Delete NPC** (in the tab or by right-clicking it in the Characters list) removes
it together with its texts and loot; **Undo** in the message that follows, or **Ctrl+Z** in the Characters list, brings it
back.

> An NPC the player should **talk to in a quest** must behave like a **unique** character (a merchant, a quest giver):
> CDKit takes the *unique* setting from that character, and the game only offers quest conversations with unique
> characters. The tab warns when the chosen one is not unique. See [Your first quest](Your-First-Quest).

## The AI

The **AI** page shows the AI chart the NPC's behaviour runs: the handlers that react to events (detected, hit, sequencer
...), the packages and their states. Open a package to see its lines: *IF ... THEN*, *GOTO* another package, *FLOW*
into one and back. Hover a line for what its checks and actions do; **(?)** marks one whose meaning is still uncertain.

With a project open, click a line to edit it:

- its **values** – the numbers, names and switches of the checks and actions it uses (a distance, a chance, the AI value
  it compares, the package and state a GOTO leads to, the animation state an AI state plays). Type a new value and press
  **Enter**. A value other lines share gets its own copy for this line, so the others keep theirs;
- **Copy line** and **Paste below** – put a copy of any line (with its own checks and actions) below the chosen line,
  in the same or another handler;
- **Remove line**.

Each change is one step you can undo. The chart is shared: a change applies to **every character that runs it**, not
only to this NPC.

**Own copy of this AI** (a saved NPC, with a project open) gives this NPC a copy of the chart for itself: from then on
the page shows the copy, and every change applies to this NPC only. Saving the NPC again keeps its own AI; Undo takes
the copy back. Each copy makes the mod larger (about 1 MB for the human chart). Not tried in the game yet.

## Characters

![A game character](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/characters.png)

Every character row of the game with its in-game name, key and a picture of its outfit; search also by appearance file,
star favourites. The chips **Project** and **Appearance** filter. A character's tab shows its appearance, skeleton,
variation, scale, faction, AI chart, groups and drop sets, and:

- **Edit character info** – its raw data row ([Data tables](Data-Tables)),
- **Preview appearance** – the whole outfit in 3D, with every prefab, mesh and texture it is made of (parts the game shows
  only in a certain state, such as the glider, are left out); **Skeleton** draws its bones over the model,
- **Show model** – the body in the Model view, where you can play its animations, **Export rigged model...** as `.glb`
  for Blender and **Import edited animation...** back,
- **Import and replace model...** – gives this game character a completely new model (the character import, set up for
  its body type, skeleton and variation),
- **More details** – values of its row by name, saved into your project at once: **Combat and senses** (reaction
  overrides, weak points, ammunition, maximum aggro), **Trade** (prices, bounty, inventories, liked gifts), **Talking and
  interaction** (interactions, AI dialogue overrides, talk tree) and **Look and parts** (docked parts, docked part events,
  buff colors). A value inside a condition or another typed object is named with its type (a condition's item, a
  reaction override's own and target condition). An NPC shows the same page read-only: saving the NPC builds these
  values again from the character it behaves like.

![A game character's outfit in the appearance preview](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/appearance.png)

## Clothing

![Clothing](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/clothing.png)

Equipment items and NPC clothing prefabs, with pictures. The **Equipment**, **NPC clothing** and **Weapons** chips
filter the list; weapon rows are identified by the game's equip type. A clothing tab has:

- **Prefab** – the picture, **Edit item** (the item's tab), **Open iteminfo row**, the linked prefabs with **Show model**,
  **Import prefab…** (replace it from a `.prefab` file) and **Export prefab…**,
- **Structure & Edit** – the prefab's parts: remove, duplicate, add a model part or a child prefab,
- **3D Models** – the meshes it uses. Select a mesh and choose **Show model** to preview it; a `.pam` also opens
  directly in **Edit model**. Open a `.pac` in the Model panel to use **Edit in Blender…** for rigged mesh and skinning
  changes, then import the edited GLB back through that panel.
- **Character access** – on equipment items, the playable-character grants for each equipment variant. Check or
  clear characters for that variant; the change is saved to the project.

Character access changes are saved as iteminfo patches. Body-type restrictions are preserved; keep at least onecharacter selected because an empty whitelist means unrestricted. The same native whitelist can cover weapons, armor,
quest wearables, disguises and faction uniforms. Prefab structure changes are written into the project at once, each
with **Undo** in its message; **Ctrl+Z** / **Ctrl+Y** in the clothing tab undo and redo them.

## Action charts

Facial `.paa` clips from game 2.06 now drive the face in animation previews, including scalar-only clips and their
LOD copies. CDKit reads the matching character morph poses, overlays the face on the current body animation, and
includes the result when exporting an animated GLB. In Blender the expression is represented by baked bone
animation. Importing that GLB back uses those bone keys without applying the original facial curves a second time.
If a clip needs a missing morph set or names an unknown pose, CDKit reports the missing resource or curve.

The read-only `cdkit-cli anim --face-check -v` checks the game's morph files and compares all scalar facial clips
with their exported/imported GLB poses. These checks validate offline previews and conversion; character-specific
runtime facial masks and intensity settings are not included in this preview model.

![An action chart](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/action-charts.png)

Every action chart package (`.paac`) of the game and your project, by folder. A package shows the packages it includes and
its **clips**: the animation, the reference animation and the duration. With a project you can:

- double-click a clip to change its animation path or duration (or edit it in the inspector's **Clip** part),
- **Global speed** – make every action of the package faster or slower,
- **Replace path prefix…** – point many clips to another folder at once,
- **Export clip table…** / **Import clip table…** – edit the clips in a spreadsheet (TSV),
- **Find package references** – every package that plays the selected clip.
- **States** – switch to the package's states: each with the clip it plays and its transitions (to which state it can
  go). Choose a state, then **Add state…** makes a copy of it that plays an animation of your own (name, animation,
  duration), **Add transition…** lets it go to another state (by name), and the bin icon removes a transition. An AI
  chart plays a state by its name (see [The AI](#the-ai)). Not tried in the game yet.

Above the clips, **Motion blending** lists the blending spaces the package's clips blend with (aiming, turning while
riding ...); click one to open its **Blending** tab. When the selected clip deals a hit or fires something,
**Attacks and projectiles** lists those moments ("Attack at 0.33 s"); click one to open the attack or projectile it
plays, already selected.

Edits are pending until **Ctrl+S** writes the package into your project; **Ctrl+Z** / **Ctrl+Y** undo and redo.

The two `commonactioninfo` packages under `actionchart/xml/description/` are no action charts: they open on an **On-hit
and detection** view – the events a hit triggers per character or character group (skill, level, damage, AI event)
and the attack detection events (distance, reaction, condition). Select a row to change its values; each change is
saved into the project at once. Not tried in the game yet.

To give **one** character its own animations without touching the others, use step 3 of the
[New character assistant](New-Characters#step-3--animations).

## Attacks and projectiles

A package's attacks live in its attack info file (`actionchart/bin__/attackinfo/<the package's path>.paatt`), its
projectiles in the projectile files (`actionchart/bin__/projectileinfo/*.paproj`). Their tabs:

- **Attacks** – the **attack tuning** list of a weapon's or creature's attacks: for every attack where it plays (the
  package's animations with the moment of the hit, or the projectiles that fire it), its **damage** and **stagger** (a
  skill at a level, for example `Damage_Percent level 4` and `CC_PushLight level 1`), **hit arc** (360 degrees all
  around, 90 ahead ...), **impulse level** and **attack names** (Slash, Kick, Arrow ...). Type in the filter to find an
  animation, a skill or a name. Pick one to see all its fields with their meaning (hover a field) and how sure that
  meaning is (high, medium, low): raise the **damage level** for a harder hit, choose **CC_KnockDown** as the stagger
  skill to knock down, change the **hit material** for another hit sound and effect. Skills are chosen from a
  searchable list, names from the game's lists; every change is written into your project at once. Every value of a
  record has a name (for example **hit bone** and **hit socket**, picked from the file's own lists, and a thrown
  attack's **throw distance**); fields marked low are guesses: change them one at a time and try in game.
- **Projectiles** – every projectile with its shot data by name (**speed**, **gravity**, **life time** ...) and its
  effects; the shot table of `projectileshotinfo.paproj` too. A *selector* (type 10) picks the projectile by the
  equipped ammunition: it lists which projectile each arrow fires. Pick a projectile to see the attacks its hit plays
  with their damage and stagger; click one to open it (the damage of an arrow is set there, in
  `attackinfo/projectileinfo/`). Shot values are changeable the same way. Each projectile also shows its kind (arrow-like
  shot, guided shot, laser, wave, repeated, attached to a character ...) and its values: **hit radius** and hit box,
  flight and start sound, the ammunition item; below them its **effect slots** (start, flight, trail, hit, landing ...)
  with their effect and delay. Pick a slot to change its effect, offset, rotation, scale, colour or opacity.

Two more tabs belong to the characters' bodies: `character/bin__/characterproxymatchingtable.pacpmt` opens on
**Character proxies** (per skeleton the movement capsule's height, width and depth, mass, obstacle box and swim heights;
pick one to change its values), and a character's animation constraints (`.papr`, beside its skeleton) open on
**Constraints** (the bones that follow others: jiggle bones, look-at helpers, twist bones with expressions; change a
target's weight or an expression).

Nothing of this has been tried in the game yet.

## Customization and proportions

Open a character's customization file (`character/binary/customization/....paccd`, the `CustomizationFile` of its
appearance) and its **Customization** tab lists the decoration parameters by name (hair length, scar, skin glossiness
...), each with its value, default and range. Change a value and it is written into your project at once.

Open a skeleton variation (`character/binary/skeletonvariation/....pabc`, a body type's proportions) and its
**Proportions** tab lists every bone with its segment scale and length. Pick a bone, change its **Segment scale**
(x, y, z) or its **Length factor**, and **Apply to the bone**: the variation is written into your project with the bones
below it moved along. Mirrored variations (some player bodies, birds, dogs) cannot be edited yet.

Neither has been tried in the game yet.

## Where characters appear

Who appears where is set in [Spawns](Spawns). To put your character where a game character stands, use step 4 of the
[New character assistant](New-Characters#step-4--name-and-place) or **Put another character here…** on a placed NPC.
