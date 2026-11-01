# Weather

Crimson Desert picks its weather itself: for each **weather kind** (rain and snow, sun, clouds, wind speed, wind
direction) it rolls every few hours whether one of that kind's **weather stages** starts. A stage starts when its
chance hits, its condition holds and the player is in one of its regions; it then plays a **sequence** that fades its
weather in, holds it for a while and fades it out again. Bosses and quests start their own, **scripted** weather.

CDKit shows all of it in the **World** area (**Ctrl+3**) > **Weather** and lets you change when a weather plays, how it
looks, and add a weather of your own.

> Nothing of the weather editor has been tried in the game yet. Start with one small change and check it in the game
> before you build on it.

## The Weather list

- The random weather, grouped by kind, each stage with its chance and how often it is rolled (*20 % every 4 h*).
- **Show scripted weather (bosses, quests)** adds the weather that quests and boss fights start.
- **Weather presets** – the looks the sequences blend to (sky, clouds, fog, light).
- **Filter weather** narrows the list. A click on a row opens it in its own tab.

## A weather tab

**When it plays** (a stage only):

| Field | What it does |
| --- | --- |
| **Quest** | the weather quest the stage belongs to (one per kind) |
| **Chance per roll (%)** | how likely the stage starts at each roll |
| **Roll every (hours)** | how often the game rolls |
| **Reset (hours)** | how long before the stage can play again |
| **Condition** | a condition expression, e.g. `CheckTime(6, 18)`; empty: always |
| **Only in regions** / **Not in regions** (random stages) | `regioninfo` keys, separated by commas; empty: everywhere |
| **Time of day (from, to, otherwise)** | `HH:MM`; outside the window the clock is set to the third time |

**Timeline** – the parts of the sequence (fade in, hold, fade out) with their times, how long the weather lasts with its
fades, and every keyed value (for example the cloudiness rising over the fade-in) with its keys to edit.
**Hold repeats (ING)** sets how often the middle part plays before the weather fades out – only for a weather of your
own; a game weather keeps its count.

**The weather objects** – every value of the weather, the atmosphere (fog, clouds, light, aerosols), the sea and the
post-processing, by group with a readable name; hover a field for the game's meaning and the range the game's files use.
An empty field with *Default* is one the file leaves out; **Show the fields this file leaves at their default** lists
those too. A field marked *Switched off* is skipped by the game's blend until you change it – changing it switches it on.

Every change is saved into the project at once. Without an open project the tab is read-only.

## A weather of your own

**New weather…** (above the list): give it a name and pick a random game weather to start from. CDKit copies that
stage with a sequence of its own into the same weather quest, so it takes part in the same roll. Then set its chance,
regions, condition and values in its tab. A weather of your own is the safer way to change how the weather looks:
whether the game takes an edited **game** sequence from a mod is not confirmed yet.

## In the game

Install the project as usual (**Project > Install current mod**, see [Building and installing](Building-and-Installing))
and start the game. The roll happens every few in-game hours: to see a change quickly, give the stage a chance of 100 %
and a short interval while you test, and switch it back afterwards.

## On the command line

The same edits, plus the night sky (stars, milky way, moon) and the sky and climate textures:

```
cdkit-cli weather                                                          the stages
cdkit-cli weather stage Weather_Rainy_Jungle chance 100 --project <dir>   when and where a stage plays
cdkit-cli weather set Weather_Cloudy_45 cloudiness 1 --project <dir>      one value
cdkit-cli weather new My_Storm --like Weather_Rainy_Normal --project <dir>
cdkit-cli weather sky _starRatio 3 --project <dir>                        brighter stars at night
cdkit-cli weather texture                                                  the sky and cloud textures
```

See [Command line](Command-Line).
