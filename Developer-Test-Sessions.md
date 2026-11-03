# Developer test sessions

A developer session runs experiments against copies of the game's saves and records file changes so it can restore the player's state. The headless service owns the session; it continues to track recovery if the MCP client or the editor disconnects.

This is research tooling. Use it on a test copy, review the session report, and end the session before returning to ordinary play.

## Before starting

Check these conditions with `dev.status` and `session.update_guard`:

- The game is closed and no other tool has a session marker in `bin64`.
- Steam has no update pending.
- Steam Cloud is either already off for Crimson Desert, or can be switched safely by CDKit. Automatic Cloud switching is enabled by default. It needs Steam's own `.cef-enable-remote-debugging` marker and save records that match the local saves. If Cloud is on and either check fails, session start refuses without moving files and explains how to turn Cloud off in Steam.
- A previous Cloud restore is complete.

The service uses a saved test set when `testSave` is supplied. Otherwise it uses the default `testsaves` set if present, or creates copies from the player's current saves.

## Session lifecycle

Use the typed developer tools in order:

1. **Start** with `session.start`. This requires confirmation. Options include `park` to temporarily move selected installed mods aside, `runtime` to install CDKit's runtime for this session, `devAsi` for the in-game read layer, `allowWrite` for separately guarded writes and engine calls (it also requires game-program tools to be enabled), `background` for input that does not take focus, `flightrec` for the optional recorder, and `saveSafety: false` to explicitly use live saves without save-content backup/restore or Cloud protection.
2. **Launch** with `session.game_start`. It starts only the game owned by this session. A pending update or Cloud turning back on blocks launch.
3. **Wait** with `session.wait_world`. It combines game-log evidence with a settled, non-black picture. The picture test is a heuristic; visual motion such as wind in nearby leaves can keep it unsettled. A timeout may still return log evidence.
4. **Observe and interact** with `capture.game`, `drive.*`, and, when enabled, `probe.*` or `ctl.*`. Read and write capabilities depend on the session switches and individual tool guards.
5. **Stop and restore** with `session.game_stop` if needed, then `session.end`. Ending also stops a game the session started.

The session tools' full argument schemas, confirmation requirements and CLI forms are listed in the reference pages for their respective interfaces.

## What the session tracks

Before swapping files, the service records a manifest and journals each tracked write. It keeps the player's saves aside, installs the selected test copies, and can park selected mods. At the end, test saves and added side-state are quarantined; the player's files and journaled game changes are restored. The session report includes save comparison, differences, failures, conflicts and quarantine paths.

Review `savesUnchanged`, `diff`, and `failures` in the end report. If recovery reports a failure or conflict, the session stays active so recovery can be retried. Do not launch the game on test saves while recovery is incomplete. The end does not silently overwrite a changed installed mod; it reports it.

## Explicitly disabling save and Cloud protection

Set `saveSafety: false` only for a deliberate research run. It uses the player's live saves, creates no save-content backup, does not restore changed saves, leaves Steam Cloud as-is, and skips Cloud/sync and pending-restore checks. Steam may sync or overwrite those saves. The session still refuses while the game runs, an update is pending, or another session marker exists. This mode cannot be combined with `testSave`.

## Steam Cloud behavior

Cloud handling is automatic by default when its safety checks pass:

- If Cloud was on, CDKit checks Steam's local save records against the local files, journals the prior state, and switches Cloud off through Steam before the game starts.
- After the game exits, CDKit waits for Steam's save scan before restoring files. It switches Cloud back on only when the save restore had no failure or save conflict and the saves match the recorded state.
- If Cloud was already off, it remains off after the session.
- If the Steam marker is missing, save records disagree, Steam cannot complete a switch, or another restore is pending, the service refuses or leaves Cloud off and records what needs attention. `session.cloud_restore` retries a pending restore when it is safe.
- `CDKIT_DEV_STEAM_CLOUD_SWITCH=0` disables automatic switching. With Cloud on, the service then refuses; turn Cloud off in Steam before starting.

A Steam update pending also blocks a new session and a session game launch.

## Recovery after interruption

| Interruption | Recovery |
| --- | --- |
| MCP client or editor disconnects | The service retains ownership; reconnect and call `dev.status`, then `session.end`. |
| Service exits while the game runs | Start the service again so it takes ownership of the session. After the game exits, end the session or let its idle recovery run. |
| Service exits with no game running | The next service start or a normal `cdkit-cli` command resumes recovery. You can also run `cdkit-cli dev restore`. |
| Power is lost | Recovery resumes on the next service start or `cdkit-cli dev restore`. If the game is started first, it may see test saves, so restore before launching it. |
| Steam Cloud could not be restored | Keep the service available, check the report, and call `session.cloud_restore` when the recorded saves still match. |

The service will not restore while the game is running. Do not delete the journal or the content store while a session or recovery is pending.

## Evidence and limits

Agent-run sessions on save copies have reported byte-identical save files after ending and Cloud returning to its prior state. Earlier real Cloud runs used the prior manual opt-in, so they did not validate the current automatic-switch default. Recovery after a service or power failure on real save paths, and a real crash under the watch, have not been demonstrated. These results have not been independently checked by a person.
