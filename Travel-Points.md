# Travel points

A travel point is an **Abyss Nexus of your own**: the lantern and **Blinding Flash** reveal it, the player activates it
by standing on it, then it shows on the map and the player can fast travel there – exactly like the game's own Abyss
Nexuses. Travel points live in the **World** area (**Ctrl+3**) > **Travel points** (under **More sections** when the
navigator is narrow).

## A new travel point

1. Open a project – the point is saved into it.
2. **World** > **Travel points** > **New travel point…**
3. Set the **Place**: type x, y, z, or **Pick on the world map** (right-click the map where it should be and choose
   **Use this point**). **Put it on the walkable ground** moves it onto the ground characters walk on near the point.
4. **Turn (degrees)** turns it about the vertical axis.
5. **Map name** is the name the map shows, in every language. Leave it empty to keep the game's own name
   (*Abyss Nexus*).
6. **Create**. A message says where the point went and offers **Undo**.

**Pick open ground.** The nexus is a round platform about 10 m wide. Put it on a street, a square or a field – not
inside a house or right next to a wall.

## How it works

The game keeps **136 free Abyss Nexus places** – empty slots in its list of nexuses (in Hernand, Demeniss, Delesyia,
Kweiden and the Crimson Desert). CDKit fills one of them with your point: the slot of the region you placed it in,
highest number first. That is why the list shows names such as `AbyssRuins_Her_0070`. Because the game already knows
the slot, your point gets everything a game nexus has: the glow, the activation, the map icon and the travel target.

Two mods that use the same slot cannot both be installed. CDKit skips slots that another installed mod already uses
when it picks one.

## The list

Each point of the project is listed with its slot and position. **Show in the world** flies the World tab there;
**Remove travel point…** takes it out again, with everything it added.

## In the game

- Install the project as usual (**Project > Install current mod**, see [Building and installing](Building-and-Installing))
  and start the game.
- Use the lantern or **Blinding Flash** near the point: it glows like any undiscovered Abyss Nexus.
- Stand on it to activate it. From then on it is on the map and you can travel there.

## Command line

```
cdkit-cli travel-point --at x,y,z [--yaw deg] [--ground] [--map-name "My camp"] [--slot <slot>] --project <dir>
cdkit-cli travel-point --slots --at x,y,z --project <dir>      the free slots for a place, best first
cdkit-cli travel-point --placed --project <dir>
cdkit-cli travel-point --remove <slot> --project <dir>
```

See also [World editor](World-Editor) and [Command line](Command-Line).
