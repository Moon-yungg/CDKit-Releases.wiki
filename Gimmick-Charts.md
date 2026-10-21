# Gimmick charts

A gimmick is an object of the world that does something: a lever, a switch, a gate, a chest. What it does is its
**chart**: its **states** (for example *Wait*, *PreGimmickOn*, *GimmickOn*), what happens in each state (**frame
events**: an effect, a sound, a movement, an event sent to another gimmick) and the **branches** that lead from one state
to the next when an event comes and a condition holds. With **Gimmick charts** you copy a game gimmick into your project
and change its chart – an interactive object of your own. Gimmick charts live in the **World** area (**Ctrl+2**) >
**Gimmick charts** (under **More sections** when the navigator is narrow).

> Not tried in the game yet. Tell us what works on Discord.

## A new gimmick

1. Open a project – the gimmick is saved into it.
2. **World** > **Gimmick charts** > **New gimmick…**
3. Search the game's gimmicks (*lever*, *switch*, *gate* …) and pick one.
4. Give your copy a **Name** (letters, digits and `_`) and **Create**.

Your copy gets a prefab of its own, `/object/cdkit/<group>/gimmick/<name>.prefab`. Place it like any prefab: **World** >
**Prefabs**, drag it into the 3D view ([Placing objects](Placing-Objects)).

## Its chart

Click the arrow in front of your gimmick. Every state shows:

- **End (frames, 30 per second)** – when the state's time is up. A branch on `OnBranchEndFrame` leaves the state then.
- **Keep the game's branches** – the branches the state inherits from the game's chart. Untick it and only the branches
  you add lead out of the state.
- Its settings, as checkboxes:
  - **Kept in the save** – after loading a save the gimmick is in this state again (an opened gate stays open). A new
    state is not kept unless you tick it.
  - **Can be interacted with** – the player gets the gimmick's prompt in this state (the game turns it off on broken and
    deactivated states).
  - **Uses the link signal** / **Ignores link signals** – how the state takes part in the signal of linked gimmicks.
  - **Uses the equipped item on entering** – the gimmick uses the item it is equipped with when the state begins.
  A state with a UI text or an input group shows them below.
- Your own frame events and branches, each with a remove button.

**Show the game's lines** adds what the states inherit from the game, dimmed: each frame event with when it runs (*on
entry*, *on exit*, *on event*, *at* a time) and each branch with its event, target state and condition.

## Changing it

- **Add state…** – a name and an end time.
- The **+** of a state adds a **branch**: the event (`OnBranchEndFrame` and the chart's own events are suggested), the
  state to go to, a **Condition** (for example `IsLevelGimmickMissionComplete()`) and a **Condition on the character**
  (for example the player's `CompleteMission(…)`). Branches are tried in order, the game's first; the first that holds
  wins.
- The frame event button of a state adds a **frame event**: a copy of one the gimmick's own chart has, with its start
  time, an event that starts it and other values. A value can be changed where the copied event holds it exactly once
  (a name such as an effect or an event to send, a position, a whole number); otherwise CDKit says why it cannot.

Each change is checked by building the chart; one that cannot be built is refused with the reason. Each change is one
step of **Undo** (the message's **Undo**, or **Ctrl+Z** in the section).

The game's levers drive other gimmicks by events: a lever's *PreGimmickOn* sends `OnSwitchOn_FromChild` to its parent.
A copied event can send another one.

## Removing one

The delete button of your gimmick takes it and its prefab out of the project. Placed copies of it stop working.

## Command line

See [Command line](Command-Line): `gimmick-new`, `gimmick-edit`, `gimmick-remove`.
