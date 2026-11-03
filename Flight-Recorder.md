# Flight recorder

CDKit's flight recorder is an optional developer ASI that records a rolling window of selected engine calls. When a configured trigger fires, or the game exits unexpectedly, it keeps that window for later analysis.

## It is off until someone opts in

The recorder installs inline hooks in the normal game process. It can affect ordinary play, so it is never installed by default and requires a person's explicit choice and confirmation.

To prepare a recording:

1. Use `trace.system` to create a checked trace list with `flight: true` and a tag. The generated list must include the recorder's ring mode.
2. With the game closed and no development session active, call `flightrec.install` with that tag. An ASI loader must be installed for the game.
3. Start the game on the next launch. Check `flightrec.status` and `flightrec.log` to see whether it initialized.

For one temporary test, pass `flightrec: "<tag>"` to `session.start`. The session journals the recorder files and removes them when it ends. A session that did not request the recorder keeps it disabled.

## What keeps a recording

The live ring holds about the last ten minutes of the functions selected in the trace list. It is preserved when:

- a traced function marked as a trigger is called;
- a new line in a game's `bin64\*.log` matches a trigger rule; or
- the next launch finds that the previous game process did not exit cleanly.

The watcher also records arrival times for new log lines so untimed plugin logs can join the game's log timeline. Use `trace.view` on a kept JSONL recording to produce a nested call view and a Perfetto JSON file.

## Mod log rules

A mod can declare case-insensitive regular expressions in its `cdkit-dev.json`:

```json
{
  "name": "mymod",
  "flightrecTriggers": {
    "fatal-error": "fatal error|access violation"
  }
}
```

A rule matches new log lines and can trigger at most once per minute. Rules declared by mods are collected when the recorder is prepared. A session can pass additional rules with `flightrecRules`.

## Recordings and cleanup

The default folder is `%LOCALAPPDATA%\CDKit\dev\flightrec`. It contains the active ring under `out`, recorder diagnostics in `flightrec.log`, and preserved copies under `kept\<timestamp>-<reason>`. Preserved copies share a 1 GiB limit; the oldest are removed first and the newest copy is retained.

- `flightrec.status` shows whether it is installed, the data folder, whether it has a configured list, and the names of kept copies.
- `flightrec.uninstall` removes the ASI and its pointer file from the game folder.
- `flightrec.uninstall {purge: true}` also deletes the stored traces and configuration.

The recorder fails closed when its configuration is missing or devtrace refuses a hook. Packed executable code is refused by the trace-list checks.

## Research status

Offline tests check declared trigger rules, ring-list configuration, and fail-closed startup when configuration is missing. Real-game trigger retention and recovery have not been independently checked by a person. The recorder's performance cost and compatibility with other hooks have not been measured, so use it only for a specific, consented research run. The flight-recorder tools and their arguments are included in the full MCP tool catalog.
