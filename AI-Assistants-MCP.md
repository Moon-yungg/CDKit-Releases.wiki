# AI assistants (MCP)

CDKit exposes tools through the Model Context Protocol (MCP) on two endpoints. The editor endpoint works with the open project and editor UI. A game-program service handles offline executable analysis, guarded test sessions, logs and live-game research. The editor can expose the same game-program catalog through a managed MCP connection; both endpoints use the shared tool implementation.

## Choose an endpoint

### Editor MCP

The editor endpoint is for actions tied to the open CDKit window and project. Start CDKit and connect an MCP client to:

```text
http://127.0.0.1:8767/mcp
```

**Settings > MCP server** switches it on or off, changes the port and shows the connection command. While it is on, the
editor starts the server again by itself when its service ended (a crash, a replaced `cdkit-cli.exe`); after three
failed starts in a row it stops trying until you change the setting. For Claude Code:

```text
claude mcp add --transport http cdkit-web http://127.0.0.1:8767/mcp
```

CDKit must stay open while an assistant uses this endpoint.

### Game-program MCP

`cdkit-cli.exe` starts the shared game-program MCP service without opening the editor. For Claude Code:

```text
claude mcp add cdkit-program -- "<CDKit folder>\\cdkit-cli.exe" mcp --stdio
```

The default service endpoint is `http://127.0.0.1:8768/mcp`. The service owns game-program jobs and session state independently of editor windows and MCP clients.

With the editor open, **Settings > MCP server > Developer tools** can expose the same game-program catalog through port 8767; it is off by default. The editor endpoint also adds tools for its UI. An independently launched editor does not expose tools for managing editor instances.

## Available tools

The editor offers tools for:

- **Project and mods:** project state and files, mod load order, conflicts, packages, install state and game updates.
- **Game data:** search, data tables, strings, quests, letters, NPCs, AI and action charts, gimmicks, weather and saves.
- **World and assets:** files, models, previews, camera, object placement, screenshots and editor UI automation.
- **Automation:** run the editor's named commands, inspect controls, click and type inside CDKit, and use the bundled CLI through `cli.run`.

The game-program catalog adds:

- **Offline reads:** game archive, table, text, asset and executable inspection.
- **Testing:** save-copy sessions, game start/stop, wait for the world, frame capture and crash watch.
- **Diagnostics:** crash reports, plugin log runs, unified timelines, executable signatures, disassembly and call traces. The optional [flight recorder](Flight-Recorder) can retain a rolling call window when a configured trigger fires.
- **In-game research:** guarded memory and object reads, game state, input and control tools through the session-only dev layer.

The complete catalog includes editor and game-program tools, argument schemas, and safety notes in [MCP tools and protocol reference](MCP-Tools). A running server's `tools/list` response shows the tools enabled in that process; `dev.help` describes game-program workflows.

## Calls, results and long jobs

Typed tools check argument types, required fields, ranges and allowed values. Prefer a typed tool when available. `cdkit.request` is the editor's generic request route; it is an escape hatch for editor routes without a typed tool, and it cannot bypass guarded write routes. `cli.run` starts `cdkit-cli.exe` without a shell and returns a session id; use `cli.wait`, `cli.status`, `cli.end` or `cli.restart` to follow it.

Long operations such as imports, searches, game checks and developer sessions can return a `jobId`. Use `jobs.wait`, `jobs.status` or `jobs.list`; a timeout only stops waiting, not the underlying job. The editor shows progress in its status bar.

## Safety and limits

- Both MCP endpoints listen on your own PC's loopback address. The editor endpoint checks request origin and host; the in-game API also requires its per-session token.
- Project edits go into the open project and can be reviewed, undone or discarded. Some pending editor documents still need their save tool.
- Calls that write to the game folder, change the installed mod list, start or stop the game, overwrite a save, or start/end a development session require explicit confirmation. If a command may write, CDKit asks in its own dialog.
- By default, a game-program session uses copies of saves, journals the swap, and handles Steam Cloud only when Steam's own marker and matching save records are present. Otherwise it refuses and explains how to turn Cloud off in Steam. Pending game updates also block sessions. `saveSafety: false` explicitly uses the player's live saves, makes no save-content backup or restore, leaves Cloud untouched, and skips Cloud/sync and pending-restore checks; Steam may sync or overwrite those saves. See [Developer test sessions](Developer-Test-Sessions).
- `cdkit-dev.asi` is loaded only during a development session. Memory writes, allocations and engine calls require the separate `allowWrite` switch and remain guarded by the in-game layer.
- Input sent from outside the game can take the foreground and mouse. Background input requires the separate in-game layer and an explicitly configured session.
- In-game developer features are research. Agent observations are not a substitute for a person checking the game.

## Examples

- "Open the quest *The Face Behind the Mask* and translate its objective texts into French."
- "Find all items with *bread* in the name and set their maximum stack to 50."
- "Show the game-program tools available and inspect the newest game crash report."
- "Start a test session on a save copy, capture the game at the title screen, then end the session."
- "Fly the world view to Hernand and take a screenshot."
