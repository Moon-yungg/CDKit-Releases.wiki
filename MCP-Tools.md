# MCP tools and protocol reference

This page is a complete, standalone reference to CDKit's MCP interface and its registered tools.

## Endpoints and transport

- Game-program tools: `http://127.0.0.1:8768/mcp` by default.
- Editor tools: `http://127.0.0.1:8767/mcp` by default. This endpoint acts on the running editor and can expose the game-program catalog when that optional access is enabled.
- The port can be changed when starting the endpoint.
- The CLI provides `cdkit-cli mcp --stdio`, `--service`, `--start-service`, and `--stop` modes.
- The server listens on loopback only, validates Host and Origin, and accepts requests up to 1 MiB.

## JSON-RPC methods

| Method | Purpose |
| --- | --- |
| `initialize` | Negotiate the MCP protocol version and capabilities. Supported versions are `2025-03-26`, `2025-06-18`, and `2025-11-25`. |
| `notifications/initialized` | Complete initialization; this notification has no response. |
| `ping` | Health check. |
| `tools/list` | List the tools available on the selected endpoint with their input schemas. |
| `tools/call` | Call a registered tool by name with a JSON arguments object. |
| `resources/list` | List resources; the editor endpoint exposes the current editor-state resource. |
| `resources/read` | Read `cdkit://editor/state` from the editor endpoint. |

## Safety and results

- Tool tables mark required arguments with `*`. The server validates types, required values, enums, ranges, and nested objects.
- A tool that changes game files, starts or stops the game, or overwrites saves requires `confirm: true`; an unconfirmed call is refused.
- Long-running tools return a `jobId` when they exceed their requested wait. `jobs.wait`, `jobs.status`, and `jobs.list` inspect those jobs.
- `editor.manager.*` tools are available only on the editor endpoint started by a verified CDKit parent.

## Complete tool catalog

### Editor state, generic requests and the CLI

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `editor.state` | none | read | The editor's state: game folder and load state, the open project, the selection in the world view, the camera. |
| `editor.manager.list` | none | read | List CDKit editor windows and report the MCP port and project for instances this manager started. Available only on a manager-launched editor endpoint. |
| `editor.manager.start` | `project`: string, `game`: string, `workspace`: string, `port`: integer 1024..65535, `devTools`: boolean | edits | Start another editor with its own settings/data folder and MCP port; optionally open a project, game folder and workspace. The new editor can also manage editor instances. |
| `editor.manager.close` | `pid`*: integer | edits | Ask a running editor window to close through its normal close path; unsaved changes can cancel. |
| `editor.manager.open_project` | `pid`*: integer, `project`*: string | edits | Open a project in this manager or in an editor instance it started. |
| `editor.manager.mcp_state` | `pid`*: integer | read | Read the enabled state, port, URL and game-program tool visibility of a managed editor's MCP endpoint. |
| `editor.manager.mcp_set` | `pid`*: integer, `enabled`*: boolean, `port`*: integer 1024..65535, `devTools`*: boolean | edits | Set a managed editor's MCP state, port and game-program tool visibility. |
| `cdkit.request` | `method`*: string, `params`: object | edits | Any request of the editor's router by method name (docs/MCP.md, "cdkit.request"), e.g. spawns.list, roads.*, git.*, settings.get. Its params as an object. Prefer a typed tool where one exists: it checks the arguments and says when the user must agree. |
| `cli.run` | `args`*: string[], `workingDirectory`: string, `timeoutMs`: integer 0..110000, `confirm`: boolean | outside project | Start the bundled cdkit-cli.exe with an argument array (no shell). Returns a sessionId and captured combined stdout/stderr. timeoutMs (0-110000, default 30000) controls only how long this call waits; a timed-out process keeps running. Close completed or unwanted sessions with cli.end. Commands other than info, ls, verify, text-hash, world-info, row-list, prefab-uses, spawn-who, quest-check, capture (writes only its -o .png, never into the game folder) and help may write files (install/uninstall, the game folder too): by default CDKit asks in its own dialog; pass `confirm: true` only after the user approved to skip it. |
| `cli.wait` | `sessionId`*: string, `timeoutMs`: integer 0..110000 | read | Wait for a CLI session for timeoutMs (0-110000, default 30000) and return its current output and status. Timing out does not stop the process; call cli.wait again, or use cli.end / cli.restart. |
| `cli.status` | `sessionId`*: string | read | Return the current status and captured output of a CLI session without waiting. |
| `cli.end` | `sessionId`*: string, `timeoutMs`: integer 0..110000 | outside project | Explicitly terminate a CLI session (a command that may write is never killed half-way: refused while it runs) and wait up to timeoutMs (0-110000, default 30000) for it to stop. If the wait times out, the session remains available for cli.wait or another cli.end call. |
| `cli.restart` | `sessionId`*: string, `timeoutMs`: integer 0..110000 | outside project | Explicitly stop and restart a CLI session (refused while a command that may write runs) with its original arguments and working directory. timeoutMs (0-110000, default 30000) controls the wait; if it expires, call cli.restart again to continue or cli.wait to inspect it. |
| `editor.get_state` | none | read | Read the current game, project, document, and workspace state. |
| `api.batch` | `calls`*: {name, arguments}[] | read | Run up to 32 read-only editor API queries in one request (editor.get_state, editor.list_workspaces, project.list_files, document.list, ui.list_docks, world.camera.get, filesystem.get_selection). Results are snapshots. |
### Jobs and editor tasks

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `jobs.wait` | `jobId`*: string, `timeoutMs`: integer 0..110000 | read | Wait up to timeoutMs (0-110000, default 30000) for a job a long-running tool returned (its jobId) and return its state: running, or done with ok and result / error. Timing out does not stop the job. |
| `jobs.status` | `jobId`*: string | read | A job's state without waiting (running, or done with ok and result / error). |
| `jobs.list` | none | read | The MCP jobs of this editor session (the last 64): id, tool, running, ok. |
| `tasks.list` | none | read | The editor's running background tasks (status bar: imports, builds, game checks, searches) with id, title and progress. |
| `tasks.cancel` | `id`*: integer 1.. | edits | Ask a running editor task (tasks.list id) to stop; answers whether it was found. A cancelled tool's job ends with the error Cancelled. |
### Mods and the load order

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `mods.list` | none | read | The mod load order (first entry wins): each source with name, group, version, kind (project \\| cdpkg), enabled, state (installed \\| changed \\| not-installed \\| disabled \\| missing), previous (kept older packages: mods.revert can undo an update); the conflict choices; whether the runtime is installed, the game runs and the game changed since the install. |
| `mods.details` | `source`*: string | read | A mod package's or project folder's details: name, group, version, author, description, game build it was made for (gameMatch), readme, file counts. |
| `mods.enable` | `source`: string, `group`: string, `confirm`*: boolean | outside project, confirm | Enable one mod in the load order (by source or group). Writes the load order in the game folder (bin64/CDKit): confirm: true. The game uses it at its next start. |
| `mods.disable` | `source`: string, `group`: string, `confirm`*: boolean | outside project, confirm | Disable one mod in the load order (it stays listed; nothing is deleted). Writes the load order in the game folder: confirm: true. |
| `mods.disable_all` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Disable every mod in the load order (the game reads only its own files at its next start). Writes the game folder: confirm: true. |
| `mods.move` | `source`: string, `group`: string, `to`*: integer 0.., `confirm`*: boolean | outside project, confirm | Move a mod to position `to` (0 = first = highest priority; clamped to the list). Writes the load order in the game folder: confirm: true. |
| `mods.sort` | `confirm`*: boolean | outside project, confirm | Sort the load order by the sources' file or folder names (case-insensitive), as the dialog's Sort by name and cdkit-cli mods sort. Writes the game folder: confirm: true. |
| `mods.remove` | `source`: string, `group`: string, `confirm`*: boolean | outside project, confirm | Take a mod out of the load order (its files stay on disk). Writes the game folder: confirm: true. |
| `mods.add_folder` | `folder`*: string, `confirm`*: boolean | outside project, confirm | Add a CDKit project folder to the load order (enabled, at the end; one already listed keeps its place). Writes the game folder: confirm: true. |
| `mods.import` | `file`*: string, `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Import a mod package (.cdpkg or its .zip) into the mod library beside the runtime and put it into the load order (a mod of the same group is replaced where it stands, else appended enabled). Writes the game folder: confirm: true. Long: may answer with a jobId. |
| `mods.update` | `file`*: string, `group`*: string, `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Update an installed mod from a newer package: the package's group must be `group`; the older package is kept, so mods.revert undoes the update. Writes the game folder: confirm: true. Long: may answer with a jobId. |
| `mods.revert` | `group`*: string, `confirm`*: boolean | outside project, confirm | Undo a mod update: the kept older package of `group` becomes the active one again (calling it again redoes the update). Writes the game folder: confirm: true. |
| `mods.conflicts` | `waitMs`: integer 0..110000 | read, job | Plan the current load order: which mods are built and every conflict (id, kind, severity blocking \\| choice \\| info, path, mods, winner, chosen). Read-only; reads every enabled mod, so it may answer with a jobId. |
| `mods.choose` | `id`*: string, `winner`*: string, `confirm`*: boolean | outside project, confirm | Choose the winner of a `choice` conflict (mods.conflicts id; winner: one of its mods; the first-listed mod drops the choice). Writes the game folder: confirm: true. |
| `mods.deploy` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Save the load order and install the matching CDKit runtime (cdkit.asi) into the game's bin64; the runtime builds the mods at the next game start. This is how a project gets into the game: add it (mods.add_folder) and deploy. Refused while the game runs or world edits are unsaved; answers blocked: true with the conflicts when one blocks. Writes the game folder: confirm: true. |
| `mods.install_runtime` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Install or update only the CDKit runtime (cdkit.asi) in the game's bin64. Refused while the game runs. Writes the game folder: confirm: true. |
### Project

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `project.list_files` | none | read | List game paths changed by the open mod project. |
| `project.import_selected` | `targetDirectory`: string | edits | Import files from the last user-selected files or folder into the open project, preserving a selected folder's relative paths. |
| `project.overview` | none | read | The open project's status line: pack group, changed / added file counts, whether it is installed (installed \\| outdated \\| not installed) and the runtime state. null without a project. |
| `project.publish_info` | none | read | What publishing the open project would write: name, group, version, author, description, readme, screenshots, game build, default output folder and file name. |
| `project.publish` | `out`*: string, `zip`: boolean, `screenshots`: string[], `waitMs`: integer 0..110000 | outside project, job | Publish the open project as <group>-<version>.cdpkg (and a .zip for mod sites) into the folder `out` (never the game folder; refused while world edits are unsaved). Long: may answer with a jobId; tasks.cancel stops it. |
| `project.undo_list` | none | read | The open project's undo steps, oldest first ({id, label, scope, undone}): NPC, gimmick, AI chart, file removal and other project edits. |
| `project.undo` | `id`*: integer | edits | Take a project undo step back (its id from project.undo_list or a tool's `undo` answer), while its files are as it left them. |
| `project.redo` | `id`*: integer | edits | Do an undone project step again (its id). |
### Game update and game files

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `game_update.status` | `waitMs`: integer 0..110000 | read, job | Whether the installed game changed since the recorded baseline: state same \\| changed \\| recorded, the changed fields, installed and baseline builds. The first call for a game folder records the baseline (minutes): may answer with a jobId. |
| `game_update.check` | `deep`: boolean, `projects`: string[], `waitMs`: integer 0..110000 | read, job | Check what a game update broke: the CDKit areas (ok \\| changed \\| broken) and, for each project root in `projects` (editor.state's projectDirectory), its files the update changed, moved or removed. deep: every build check (minutes). Read-only. Long: may answer with a jobId; tasks.cancel stops it. |
| `game_update.accept` | `projects`: string[], `waitMs`: integer 0..110000 | edits, job | Record the installed game build as the new baseline (after the check, once the projects are fixed); also checks `projects`. Writes CDKit's app data only. Long: may answer with a jobId. |
| `game.check_files` | `waitMs`: integer 0..110000 | read, job | The game files mod installs changed, against their restore lists (a game update replacing one): issues with kind, group, path, repairable. Read-only. |
### Play and the game

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `play.status` | none | read | Play mode: the World Builder plugin, its HTTP API, whether the game runs. |
| `game.state` | none | read | The game folder, its bin64 and whether Crimson Desert runs. |
| `play.scene` | `source`: world \\| level \\| prefab, `doc`: string, `path`: string, `around`: boolean | read | What play mode would start (source world \\| level \\| prefab, path, around): levels, sectors, objects, the project and whether it has unsaved edits. |
| `play.start` | `source`: world \\| level \\| prefab, `doc`: string, `path`: string, `around`: boolean, `install`: boolean, `isolate`: boolean, `restart`: boolean, `uninstallAfter`: boolean, `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Start the game in play mode at the scene (install: the open project's changes first, default true; isolate: only the scene, default true; restart: quit a running game first; uninstallAfter). Writes the game folder (runtime, project registration) and starts the game: confirm: true. Long: may answer with a jobId. |
| `play.stop` | `confirm`*: boolean | outside project, confirm | Ask the game in play mode to quit (through the World Builder plugin). Stops the game: confirm: true. |
| `game.start` | `confirm`*: boolean, `waitMs`: integer 0..110000 | outside project, confirm, job | Start Crimson Desert normally with the installed mods (installs the CDKit runtime into bin64 first). Writes the game folder and starts the game: confirm: true. |
| `game.end` | `confirm`*: boolean | outside project, confirm | End every running CrimsonDesert.exe at once (unsaved game progress is lost). Stops the game: confirm: true. |
### Global search

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `search.global` | `query`: string, `kinds`: string[], `scope`: {table, path, types, keys}, `includeAll`: boolean, `limit`: integer 1..10000, `translatedQueries`: string[] | read | The editor's global search: entities (quest, item, npc, shop, drops, knowledge, tableRow, table), files (file, directory, projectFile, stringFile), world (prefab, treeAsset, level, place). kinds narrows it (all matches then), scope narrows to a table, a path prefix, file types or keys; an unfiltered search returns the best 10000 and total. pending lists index parts still being built (ask again). Open a hit with search.open. |
| `search.open` | `kind`*: string, `key`*: string, `name`: string, `x`: number, `z`: number | edits | Open a search hit as the editor does on a click: an entity as its tab, a file as a document, a place by flying the world camera there, a level as its 3D document. Pass the hit's kind and key (and x / z for a place). |
| `search.references` | `table`: string, `key`: string, `prefab`: string | read | What uses an entity ("Used by"): a table row (table + numeric key) or a prefab path. pending: the index is still being built (ask again). |
| `search.refresh` | `game`: boolean | edits | Rebuild the search index in the background (game: also the game's segments, else only the project's). |
### Data tables and string tables

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `tables.list` | none | read | The data tables with a schema (iteminfo, characterinfo, storeinfo, skill, questinfo ...). |
| `tables.open` | `table`*: string | read | Decodes a table (once; answers ready:false until done, ask again). |
| `tables.rows` | `table`*: string, `text`: string, `sort`: integer, `desc`: boolean, `offset`: integer, `count`: integer | read | Rows of an opened table: filtered by text (key, names, any value), sorted by field index (-1 key, -2 name), a page from offset. |
| `tables.row` | `table`*: string, `key`*: string | read | One row's editable leaves (path, field, type, text). |
| `tables.set` | `table`*: string, `key`*: string, `leaf`*: string, `value`*: string | edits | Sets one leaf of a row (checked by applying the whole patch) and saves it into the project. |
| `tables.undo` | `table`*: string | edits | Takes the table's last edit back. |
| `tables.redo` | `table`*: string | edits | Does the table's last undone edit again. |
| `texts.languages` | none | read | The string tables' languages (eng, ger, fre ...). |
| `texts.files` | `lang`: string | read | The string table files of a language. |
| `texts.rows` | `lang`: string, `stem`*: string, `compare`: string, `text`: string, `offset`: integer, `count`: integer | read | Entries of a string table: filtered by key or text (also in a compare language), a page from offset. |
| `texts.set` | `lang`: string, `stem`*: string, `key`*: string, `value`*: string | edits | Replaces a text (or adds a key) and saves it into the project. |
### Quests and letters

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `quests.list` | `by`: string | read | The chapters with their quests (ready:false while the quest catalog is read); by story\\|region\\|faction\\|group: the quest navigator's tree from the quests' data (kind, chapter, region, faction). |
| `quests.read` | `quest`*: integer | read | One quest as the designer shows it: texts, objectives in play order with links, givers and rewards, conditions. |
| `quests.edit` | `op`*: string, `quest`: integer | edits | A quest designer edit, pending until quests.save: op setText\\|addObjective\\|removeObjective\\|moveObjective\\|setStart\\|addLink\\|removeLink\\|setGiver\\|addReward\\|setReward\\|removeReward\\|setCondition\\|linkQuests\\|setGroup\\|newQuest\\|duplicateQuest (title)\\|deleteQuest (a quest the project added)\\|deleteQuests (quests: several the project added, one undo step) with that op's fields (see host/quests.cpp). |
| `quests.save` | none | edits | Writes the pending quest edits into the project. |
| `quests.undo` | none | edits | Takes the last quest edit back. |
| `quests.changes` | `quest`*: integer | read | What the project changes for a quest. |
| `letters.list` | none | read | The project's readable letters and where they lie. |
| `letters.write` | `key`: string, `internal`*: string, `from`: string, `look`: string, `kind`: string, `icon`: string, `mapPin`: string, `price`: integer, `knowledge`: string, `pageKnowledge`: string[], `pagePictures`: string[], `titles`: object, `descriptions`: object, `pages`: object[], `texts`: object | edits | Writes a letter (new: empty key) with titles, descriptions and pages (texts per language, "*": every other). Empty from: an own letter of look / kind (readable item keys from letters.choices), icon / mapPin (stringinfo keys), price and knowledge ("", a knowledgeinfo key or "new"); from = a readable game item: a copy of it. |
| `letters.choices` | none | read | What an own letter is made of: the game's readable looks, kinds, icons, map pins and knowledge ({ready:false} while read). |
### NPCs and their AI

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `npcs.list` | none | read | The NPC editor's choices: the project's NPCs (npcs: key, internal, name, appearance, added) and what an NPC can use (characters, items, factions, groups, allies, imported models). |
| `npcs.read` | `key`*: string, `game`: boolean | read | One NPC as the NPC editor shows it: names, appearance, behavesLike, faction, groups, loot, equipment, stats, reactions, senses. game: the game's character, ignoring the project. |
| `npcs.save` | `spec`*: object | edits | Write an NPC into the project: spec as npcs.read answers it, edited (name, behavesLike and appearance or looksLike required; stats only when stats.editable). Answers key and notes. |
| `npcs.remove` | `keys`*: string[], `name`: string | edits | Remove NPCs the project added (keys; all or none), one project undo step. |
| `npcs.ai` | `behaviour`*: string, `key`: string | read | The AI chart tree an NPC uses (its own copy, else its behavesLike character's): chart, own, and the top nodes (kind, text, expandable, chart, type, index, container, position). |
| `npcs.ai_children` | `kind`*: integer 0..5, `chart`*: integer, `type`*: integer, `index`*: integer | read | A node's children in the AI chart tree (kind, chart, type, index from an npcs.ai node). Call npcs.ai first. |
| `npcs.ai_fields` | `type`*: integer, `index`*: integer | read | An AI chart node's editable fields (kind, owner, label, value, shared) by its type and index. |
| `npcs.ai_edit` | `op`*: set \\| add \\| remove, `type`: integer, `index`: integer, `field`: integer 0.., `value`: string, `container`: integer, `like`: integer, `position`: integer 0.. | edits | Edit the project's AI chart (aichart.pai), one project undo step: op set (type, index, field: npcs.ai_fields index, value), add (container, like: the index copied, position), remove (container, position). |
| `npcs.ai_own` | `key`*: string, `name`: string | edits | Give an NPC its own copy of the AI chart it uses (then npcs.ai_edit changes only it). |
### Action charts

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `charts.list` | none | read | The action chart packages (.paac / .paacdesc) of the game (paths) and those the project ships (project). |
| `charts.package` | `path`*: string | read | One action chart package: states with their branches (target, condition), clips (animation, reference, duration), blendings, speed, pending edits (modified, undo, redo), editable. |
| `charts.description` | `path`*: string | read | A .paacdesc's entries (name, file, slot, subs). |
| `charts.edit` | `path`*: string, `op`*: clip \\| speed \\| prefix \\| addState \\| addTransition \\| removeTransition \\| import, `clip`: integer 0.., `field`: animation \\| reference \\| duration, `value`: string, `rate`: number, `from`: string or integer, `to`: string, `name`: string, `like`: integer, `animation`: string, `duration`: number, `index`: integer 0.., `file`: string | edits | An action chart edit, pending until charts.save (charts.undo / redo / discard): op clip (clip, field animation \\| reference \\| duration, value), speed (rate), prefix (from, to), addState (name, like: state hash, animation, duration), addTransition (from: state hash, to: state name or #hash), removeTransition (from, index), import (file: a clip table TSV). Needs a project. |
| `charts.save` | `path`*: string | edits | Write a package's pending edits into the project. |
| `charts.undo` | `path`*: string | edits | Take a package's last pending edit back. |
| `charts.redo` | `path`*: string | edits | Do a package's last undone edit again. |
| `charts.discard` | `path`*: string | edits | Drop a package's pending edits. |
| `charts.references` | `motion`*: string, `waitMs`: integer 0..110000 | read, job | Which action chart packages use a motion clip (character/motion path). Parses every package: may answer with a jobId. |
### Gimmick charts

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `gimmicks.sources` | `filter`: string, `limit`: integer 1..2000 | read | Game gimmicks (interactive objects) whose name holds filter: key, name, prefab, xml. |
| `gimmicks.clones` | none | read | The project's own gimmicks (copies of game ones): key, name, prefab, sourceKey, edited. |
| `gimmicks.view` | `key`*: string | read | A gimmick's state chart: states (attributes, frames, branches, end time, inherit), templates, events. |
| `gimmicks.new` | `source`*: string, `name`*: string | edits | Copy a game gimmick (source: key or name) as the project's own gimmick `name` with its prefab; one project undo step. |
| `gimmicks.edit` | `key`*: string, `name`: string, `kind`*: addState \\| removeState \\| endFrame \\| inherit \\| addBranch \\| removeBranch \\| addFrame \\| removeFrame \\| stateAttribute, `state`: string, `endFrame`: string, `event`: string, `execute`: string, `condition`: string, `targetCondition`: string, `inherit`: boolean, `index`: integer, `attributes`: object | edits | Edit an own gimmick's chart, one project undo step: kind addState (state, endFrame), removeState (state), endFrame (state, endFrame), inherit (state, inherit), addBranch (state, event, execute: destination state, condition, targetCondition), removeBranch (state, index), addFrame (state, attributes), removeFrame (state, index), stateAttribute (state, attributes {name: value}). |
| `gimmicks.remove` | `key`*: string, `name`: string, `prefab`: string | edits | Remove an own gimmick (its rows and prefab), one project undo step. |
### Weather

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `weather.list` | none | read | The weather stages (key, name, chance, repeat, reset, regions, times, condition) and the weather presets (paths). |
| `weather.open` | `target`*: string | read | A weather stage (key or name), sequence or preset (game path): its blocks with every value (type, label, meaning, range, stored, text), tracks with keys, sections, loops, duration. |
| `weather.set` | `path`*: string, `block`: string, `field`: string, `value`: string, `loops`: integer 0.., `track`: integer 0.., `key`: integer 0.. | edits | Set a weather value in the project: path plus either block, field ("Class._member") and value; or loops; or track, key and value. |
| `weather.stage` | `stage`*: string, `what`*: chance \\| repeat \\| reset \\| time \\| regions \\| exclude \\| condition, `percent`: number 0..100, `values`: integer[], `text`: string | edits | Set a weather stage's rule: what chance (percent 0-100), repeat / reset (values: seconds, -1 none), time (values: begin, end, change), regions / exclude (values: region keys), condition (text: an expression). |
| `weather.new` | `name`*: string, `like`*: string | edits | A new weather preset `name` copied from a random weather stage (like: key or name); answers its key. |
### Save editor

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `save.scan` | none | read | The game's save files (%LOCALAPPDATA%/Pearl Abyss/CD/save/**/save.save): path, profile, slot, autosave, modified, version, authenticated. |
| `save.open` | `path`*: string | edits | Open a scanned save (its path from save.scan) in the save editor; answers its summary. Unsaved edits of a save open before are dropped. |
| `save.summary` | none | read | The open save: path, version, block and type counts, authenticated, changed. |
| `save.blocks` | `offset`: integer 0.., `limit`: integer 1..500 | read | A page of the open save's blocks (index, type, fieldCount, size). |
| `save.fields` | `block`*: integer 0.., `offset`: integer 0.., `limit`: integer 1..500 | read | A page of a block's fields (index, path, name, type, editable, value). |
| `save.lists` | none | read | The open save's editable lists (inventory, pets, mercenaries ...): block, field, path, count. |
| `save.list_entries` | `block`*: integer 0.., `field`*: integer 0.., `query`: string, `deep`: integer, `offset`: integer 0.., `limit`: integer 1..100 | read | A page of a list's entries with their fields (block, field from save.lists; query filters; deep includes nested fields). |
| `save.search` | `query`: string, `category`: "" \\| quest \\| inventory \\| affinity \\| pets \\| mercenaries | read | Fields of the open save matching query, optionally in a category (quest \\| inventory \\| affinity \\| pets \\| mercenaries); at most 500. |
| `save.quest_states` | none | read | The open save's quest states (key, name, state, completed, mission and stage counts); ready:false while the quest tables load. |
| `save.set_field` | `block`*: integer 0.., `field`*: integer 0.., `value`*: string, `label`: string | edits | Set a scalar field of the open save (block, field index, value as text); in memory until save.write, undoable with save.undo. |
| `save.undo` | none | edits | Take the open save's last edit back. |
| `save.redo` | none | edits | Do the open save's last undone edit again. |
| `save.history` | none | read | The open save's edit history (canUndo, canRedo, steps). |
| `save.write` | `confirm`*: boolean | outside project, confirm | Overwrite the open save file with the edits (the user's game save, outside the project; the game must not be running). Ask the user first: confirm: true. |
| `save.close` | none | edits | Close the open save, dropping unwritten edits. |
### Files, world and models

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `files.search` | `text`*: string, `limit`: integer | read | Game and project files whose path contains a text; optionally provide a result limit. |
| `files.read` | `path`*: string, `offset`: integer, `length`: integer, `project`: boolean | read | Bytes of a game file (base64), a page at a time: offset, length (at most 1 MiB); project: the project's version. |
| `level.place` | `prefab`*: string, `x`: number, `y`: number, `z`: number | edits | Places a prefab (game path object/.../x.prefab) or tree (.pat) into the world at x, y, z (else the view's centre), one undo step. |
| `view.goTo` | `x`*: number, `z`*: number, `distance`: number | edits | Moves the world view's camera to look at world x, z from a distance in metres. |
| `model.open` | `path`*: string | edits | Shows a mesh, prefab or character mesh in the Model panel (read on a worker; model.info says when). |
| `model.info` | none | read | What the Model panel shows: size, counts, parts, a character's skeleton, motion count and the motion playing. |
| `model.motions` | `filter`: string, `offset`: integer, `limit`: integer | read | A page of the Model panel character's motions whose file name holds every word of filter. |
| `filesystem.choose_file` | `multiple`: boolean, `filter`: string | edits | Open CDKit's own file picker (a page dialog) so its controls can be inspected and operated with UI tools (targets mcp:picker.*). The chosen paths stay inside the picker until accepted. |
| `filesystem.choose_folder` | none | edits | Open CDKit's own folder picker. The chosen folder supplies a default location for listing, import, or export; other explicit paths remain available. |
| `filesystem.get_selection` | none | read | Read the last file or folder selection made in CDKit's picker. |
| `filesystem.list_directory` | `path`: string, `recursive`: boolean, `limit`: integer 1..1000 | read | List files in any supplied directory path; when omitted, use the current CDKit file-picker location. |
| `assets.export` | `gamePaths`*: string[], `destinationDirectory`: string | edits | Batch-export up to 1000 game virtual paths to a supplied destination directory (never the game folder). If omitted, CDKit opens its own folder picker. Project versions are exported when present; DDS files are expanded. |
| `world.camera.get` | none | read | Read the active world or level view's camera: target on the ground in world metres, sector, yaw / pitch in degrees, distance. |
| `world.camera.set` | `target`*: number[], `distance`: number, `yaw`: number, `pitch`: number, `snapToGround`: boolean | edits | Set the active view's camera from a world target; snapToGround puts the target on the terrain. |
| `world.camera.pan` | `delta`*: number[] | edits | Move the active camera by a world-space x,y,z offset, without keyboard navigation. |
| `world.camera.orbit` | `yaw`*: number, `pitch`*: number, `distance`: number | edits | Set camera yaw and pitch in degrees around its current target. |
| `world.camera.zoom` | `distance`: number, `factor`: number | edits | Zoom the active camera to a distance or by a scale factor. |
| `world.camera.frame` | `selectionOnly`: boolean | edits | Frame the current selection or all loaded objects in the active 3D view. |
### UI automation

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `editor.list_workspaces` | none | read | List named editor workspaces. |
| `ui.inspect` | `query`: string, `includeHidden`: boolean, `limit`: integer 1..500 | read | Inspect visible CDKit controls, menu actions, dock panels and workspaces. Returns handles (ui:n, short-lived) and stable addresses (panel:, menu:, workspace:, name:) with accessible labels, state and values; no screen coordinates. |
| `ui.invoke` | `target`*: string | edits | Schedule a click on a discovered button, tab, menu action, panel or workspace inside CDKit and return immediately, so dialogs it opens can then be inspected and controlled. The target is highlighted first. |
| `ui.set_value` | `target`*: string, `value`*: string or number or integer or boolean | edits | Change a discovered text, number, slider, checkbox, select or text editor control inside CDKit (or a checkable menu action). The target is highlighted first. |
| `ui.send_keys` | `target`*: string, `keys`*: string[] | edits | Send named key presses (ENTER, TAB, ESC, BACKSPACE, DELETE, UP, DOWN, LEFT, RIGHT, HOME, END, PAGEUP, PAGEDOWN, SPACE, letters, digits, F1-F12, with Ctrl+ / Shift+ / Alt+) to the specified CDKit control; no system focus, mouse or other application is used. |
| `ui.press_shortcut` | `shortcut`*: string, `target`: string | edits | Trigger a CDKit keyboard shortcut (Ctrl+1 ... Ctrl+9, Ctrl+0, Ctrl+Shift+F, Ctrl+S, F5, F12 ...), optionally at a target control. |
| `editor.set_workspace` | `name`*: start \\| world \\| project \\| files \\| prefabs \\| models \\| 3d-models \\| bodies \\| action-charts \\| data \\| texts \\| quests \\| knowledge \\| items \\| shops \\| npcs \\| characters \\| clothing \\| drops \\| spawns | edits | Switch the visible editor workspace and highlight its toolbar button. |
| `editor.set_panel_visible` | `id`*: string, `visible`*: boolean | edits | Show or hide (close) a named dock panel (its id such as files, outliner, quests, or its title) and highlight it. |
| `editor.send_text` | `target`*: string, `text`*: string | edits | Insert text at the cursor of a specified CDKit text field or text editor without using system keyboard focus. |
| `ui.get_tabs` | `target`: string | read | Read tab labels and the selected tab of a dock group (group:<panel>, panel:<id>) or a tab bar inside a panel; without a target the document area's group. |
| `ui.activate_tab` | `target`*: string, `index`*: integer | edits | Activate and highlight a tab by index without moving the system mouse or keyboard focus. |
| `ui.list_docks` | none | read | List every dock panel, its visibility state, and its group's tabs. |
| `ui.get_items` | `target`*: string, `offset`: integer, `limit`: integer 1..100, `thumbnails`: boolean | read | Read the rows of a list, tree, or table in a panel (the rows the page has drawn: scroll for more), with thumbnails where they are pictures. |
| `ui.select_item` | `target`*: string, `row`*: integer | edits | Select, scroll to, and highlight a row of a CDKit list, tree, or table by its row index (as ui.get_items counts). |
| `ui.activate_item` | `target`*: string, `row`*: integer | edits | Select and highlight a row, then activate it (a double click: opens it). |
| `ui.scroll` | `target`*: string, `delta`*: integer | edits | Scroll and highlight a named CDKit view by delta pixels without moving the mouse or taking focus. |
| `ui.capture` | `target`: string, `width`: integer 64..1600, `height`: integer 64..1200 | read | Capture the editor window (page and native 3D views) as PNG; target view / panel:world / panel:level:... gives the 3D renderer's image (width, height: a fixed-size shot), any other target the window cut to that control. |
| `ui.batch` | `steps`*: {name, arguments}[] | edits | Run a short sequence of non-modal UI changes and navigation (ui.set_value, ui.scroll, ui.select_item, ui.activate_tab) in one call. Stops on the first error. |
| `document.list` | none | read | List open document tabs with paths, modified state, and active content tab. |
| `document.read_text` | `target`: string, `offset`: integer, `length`: integer 1..100000 | read | Read a bounded segment of the text or JSON editor of an open document (target panel:file:<path>, else the active document). |
| `document.replace_text` | `target`*: string, `text`*: string | edits | Replace the text editor contents of an open document (unsaved until the document is saved, as typing). |
| `document.read_hex` | `target`: string, `offset`*: integer, `length`*: integer 1..4096 | read | Read a bounded range of an open document's bytes (the project's version when it has one). |
| `document.write_hex` | `target`*: string, `offset`*: integer, `hex`*: string | edits | Write bytes at an offset of an open document, saved as the project's full copy of the file (the file keeps its length). An open project is required. |
### Game-program tools

| Tool | Arguments (`*` required) | Kind | Description |
| --- | --- | --- | --- |
| `dev.status` | none | read | The dev service: process id (the same while it lives), port, start time, tool groups, jobs, the game folder and whether the game runs, the active session. |
| `dev.help` | `topic`: string | read | Start here in a new session: workflows, every tool by group, where to look things up. topic narrows it: a workflow name, a group name or "docs". |
| `fmt.archive_find` | `pattern`*: string, `limit`: integer 1..1000 | read, job | Game files by a regular expression over their path: vpath, group, size, stored size, flags; total counts every match. |
| `fmt.archive_extract` | `vpath`*: string, `out`: string, `plain`: boolean | job | One game file to a local file (exact path only; never into the game folder). plain: a texture as an ordinary DDS. |
| `fmt.strings_find` | `text`*: string, `lang`: string, `limit`: integer 1..1000 | read, job | Localized text holding a substring: table, key, text; total counts every match. |
| `fmt.strings_export` | `table`*: string, `lang`: string, `only`: string | job | One string table as TSV to a file (`cdkit-cli text-tsv`). |
| `fmt.table_list` | `filter`: string | read, job | The data tables: name, rows, schema class. |
| `fmt.table_rows` | `table`*: string, `keys`: array, `names`: string[], `fields`: string[], `lang`: string, `all`, `conditions`: boolean, `from`, `fromSchemas`: string | read, job | Rows decoded by CDKit's schema, field by field: the bits as `value`, a labelled `guess` beside them where the schema gives only a width, `empty`, `_conditions` as text; with no keys or names the row list; `all`: every row's fields in a file, the rows the schema does not read named; `from`: vanilla, current or a folder. |
| `fmt.table_diff` | `table`*: string, `from`, `to`, `fromSchemas`, `toSchemas`, `project`: string, `recordA`, `recordB`: string or integer | read, job | Two copies of a table, field by field: changed, added, removed rows, each value before and after, every row not compared with why; or two rows of one copy. |
| `fmt.table_patch` | `table`*: string, `intents`*: object[], `project`: string | read, job | A dry run of edits, nothing written: before and after per edit, every edit that does not apply with why. |
| `fmt.texture_to_png` | `vpath`, `file`: string, `from`: current or vanilla, `max`: integer 16..4096, `mip`: integer, `alpha`: checker, keep or ignore, `sprite`: string | job | A .dds or a UI atlas picture as a PNG file: path, size, source format, mip. |
| `fmt.mesh_preview` | `vpath`, `file`: string, `from`: current or vanilla, `lod`: integer 0..7, `size`: integer 64..2048, `views`: string[], `textured`: boolean | job | A mesh's flat-shaded views as a PNG file, its counts, bounds and a colour legend; `textured` or a prefab: one textured picture. |
| `fmt.asset_read` | `vpath`, `file`: string, `from`: current or vanilla, `select`: string, `depth`: integer 0..64, `offsets`, `prove`, `names`: boolean | read, job | A reflection asset as lines of path, type, value and byte offset; long lists in a file. |
| `fmt.asset_find` | `pattern`*, `field`*: string, `value`: string, number or boolean, `max`: integer 1..5000, `from`: current or vanilla | read, job | Values across reflection assets: path, value, byte offset per hit. |
| `dev.archive_diff` | `vpath`*: string, `from`, `to`: vanilla, current or a folder, `context`: integer 0..20, `maxLines`: integer 10..5000 | read, job | One game file between two sources: a unified diff, or sizes and the first differing byte. |
| `fmt.ui_tree` | `vpath`, `file`, `selector`: string, `depth`: integer 0..64, `attrs`: key, all or none, `from`: current or vanilla | read, job | A UI file's elements or rules; a selector's matches with their paths; long lists in a file. |
| `fmt.css_probe` | `vpath`*, `select`*: string, `project`: string, `merge`: object[], `property`: string, `from`: current or vanilla | read, job | Which rules style one element, the winner per property, every loser with why. |
| `fmt.mod_validate` | `dir`*: string | read, job | A project folder's files and checks, no deploy: ok and the lines that say why. |
| `fmt.project_build` | `dir`*: string | job | A project folder built into its own build folder, no deploy: the summary and the game paths it holds. |
| `fmt.mod_list` | `roots`: string[] | read | The load order and each mod folder's `cdkit-dev.json`, mod sources under roots. Writes nothing. |
| `fmt.files_loaded` | `filter`: string, `tail`: integer | read | From the runtime's log: the files it served, every request of a traced path. |
| `fmt.file_override_set` | none | read | Answers how a game file is changed instead: there is no override in a running game. |
| `fmt.file_override_clear` | none | read | Answers how a change is taken back instead. |
| `fmt.game_status` | none | read | Whether the game runs (its process id) and the game folder, with the editor closed. |
| `fmt.game_log` | `file`: string, `tail`: integer 1..10000, `errorsOnly`: boolean, `grep`: string, `list`: boolean | read, job | The launcher log's last lines and what the log says about its run, or the list of logs. |
| `exe.rtti_find` | `filter`*: string, `limit`: integer 1..1000 | read, job | RTTI classes of the installed exe by a regular expression: TypeDescriptor rva, every vtable rva. Cached per build. |
| `exe.builds` | none | job | The exe builds kept under app data, which caches they have, and the installed one (archived when first seen). |
| `exe.string_id` | `name`: string, `id`: integer or hex | read, job | Interned string ids: name to the globals its registration writes, or a global's rva to its name. |
| `exe.strings` | `substring`: string, `regex`: string, `encoding`: ascii, utf16, both, `xrefs`: boolean, `file`: string, `max`: integer, `minLen`: integer | read, job | Strings in the exe or another PE by substring or regex, code sections too. |
| `exe.vtable_find` | `slotTargets`: rvas, `minSlots`: integer, `maxSlots`: integer, `rttiOnly`: boolean, `max`: integer | read, job | Vtables by shape, classes without RTTI too; with slotTargets the runs holding a target or a jmp thunk of one. |
| `exe.read` | `rva`*: integer or hex, `len`: integer, `as`: hex, qwords, u32, f32, string, jumptable, `count`: integer | read, job | The file bytes at an rva, typed; qwords and jump tables labelled. |
| `exe.string_xrefs` | `text`: string, `targets`: string[], `utf16`: boolean | read, job | A literal and every RIP lea/mov referencing it, with the function; several texts in one scan. |
| `exe.disasm` | `rva`: integer or hex, `function`: integer or hex, `targets`: rvas, `count`: integer 1..400 | read, job | Intel text with annotations: from an rva, a whole function, or several functions. |
| `exe.callers` | `rva`: integer or hex, `targets`: rvas, `max`: integer, `args`: boolean | read, job | Every reference to an address: branches, through thunks, RIP operands, qwords; with args what each caller passes. |
| `exe.vtable_slots` | `class`: string, `targets`: string[], `from`, `to`: integer, `touches`: offset, `calls`: rva, `vtable`: integer | read, job | A class's vtable functions; touches and calls keep the slots that use a field or reach a function. |
| `exe.insn_grep` | `pattern`: string, `field`: offset, `access`: any, read, write, `callTo`: rva, `range`, `function`, `all`: scope, `context`: integer, `max`: integer | read, job | An instruction over a range, a function or the whole exe. |
| `exe.sigs_check` | `names`: string[], `build`: string, `mods`: string[] | job | The signature registry against a build: hit counts, resolved rva, witness; a failure is named. Stored per build; labels `exe.disasm`. |
| `exe.aob_make` | `rva`*: integer or hex, `minLen`, `maxLen`: integer, `build`: string | read, job | A unique wildcarded pattern for an address; for data also a rip candidate from a code reference. |
| `exe.sigport` | `old`, `new`: string, `names`: string[], `allResolved`, `rematch`: boolean, `tag`: string, `mods`: string[] | job | Pairs two builds' functions and proposes new addresses and rungs for signatures; proposals in a file. |
| `exe.proofs_check` | `build`: string, `write`: boolean, `out`: string, `values`: boolean, `proofsDir`: string | job | The witnesses of `data/dev/proofs` on a build: which per-build tables hold, a failing one named with why; `write` keeps a layout file with those that hold. |
| `exe.schema_derive` | `table`*: string, `cls`: string, `compare`, `prefix`: boolean, `schemaFile`, `headerFile`, `bodyFile`: string | read, job | A table's layout from the exe's row deserializer, proved on the table: exact tiling of every row and a byte-identical re-encode; `compare` beside CDKit's own schema. |
| `crash.report` | `sinceMs`: integer, `context`: boolean, `exeArchive`: string, `sigsFile`: string | read, job | The newest crash dump read: exception, module, function, nearest signature, Windows events, log tails, known messages, a verdict with why (`docs/modding/crash-reports.md`). |
| `log.plugin` | `name`*: string, `list`: boolean, `run`: string, `grep`: string, `tail`: integer 1..100000, `out`: string | read, job | A plugin's log in `bin64`, split into runs, each tagged session or the player's own play. |
| `log.timeline` | `around`, `from`, `to`: string or integer, `seconds`: integer 1..86400, `sources`: array, `grep`, `actor`, `cid`: string, `tail`: integer 1..2000, `files`: array | read, job | Every log of a window on one clock, ordered and filtered; the whole view goes to a file. |
| `log.stamp` | `action`*: start, stop or status | writes app data | The detached stamper: each new `bin64` log line's arrival time, for logs without times. |
| `state.status` | none | read | The active session, the checkpoints, the journal position. |
| `state.checkpoint` | `name`*: string | writes app data | Names the journal's current position. |
| `state.rollback` | `name`*: string | **confirm** | Undoes every journaled change after a checkpoint, byte for byte; refused while the game runs and past a session's start. |
| `state.restore_vanilla` | none | **confirm** | Undoes every journaled change ever; refused while the game runs or a session is active. |
| `store.gc` | `dryRun`: boolean | writes app data, job | Lists, or deletes, the kept file copies no record can ask for. |
| `session.start` | `flightrec`: string, `flightrecRules`: object, `testSave`: string, `saveSafety`: boolean (default true), `park`: array, `parkData`: boolean, `runtime`: object, `devAsi`: boolean, `allowWrite`: boolean, `background`: boolean | **confirm**, job | By default, swaps the player's saves for test copies, journals the swap and checks/controls Steam Cloud. `saveSafety: false` uses live saves, makes no save-content backup or restore, leaves Cloud untouched and skips Cloud/sync and pending-restore checks; Steam may sync or overwrite live saves. Cannot combine with `testSave`. Still refuses with the game running, an update pending or another session marker. |
| `session.end` | none | **confirm**, job | Protected mode restores test saves; saveSafety:false leaves live-save changes in place. `savesUnchanged`, `savesDiff`, `diff`, failures, quarantine, side state and parked mods are reported. |
| `capture.game` | `crop`: object, `max`: integer 16..3840, `quality`: integer 1..100, `png`: boolean, `image`: boolean | writes app data | A picture of the running game's window with nothing injected: JPEG or PNG under the dev folder, the path and image content. |
| `session.game_start` | `timeoutSec`: integer 1..1800 | **confirm**, job | Starts the game through Steam inside a session and waits for its process; arms the crash watch. Refused with no session, a game running or an update pending. Cloud must be off in protected mode; saveSafety:false deliberately leaves it unchanged. |
| `session.game_stop` | none | **confirm**, job | Stops the game this session started; any other is left alone. |
| `session.wait_world` | `timeoutSec`: integer 1..1800, `intervalMs`: integer 100..10000, `titleActions`: array, `titleRetrySec`: integer 2..120, `settleSec`: integer 0..120 | **confirm**, job | Waits for the world by the game's log and a settled picture; can press actions at the title. |
| `ctl.status` | none | read, job | Live control recipes on the installed build: ready or off with why; which per-build tables hold. |
| `ctl.read` | `control`*: string | read, job | A recipe read in the running game: its chain, its fields. |
| `ctl.player_state` | none | read, job | The controlled character: world position, rotation, yaw and facing. |
| `ctl.world_state` | none | read, job | Not running, loading, title screen or in world, with the evidence. |
| `ctl.table_live` | `table`*: string, `keys`: array, `fields`: array, `max`: integer, `compare`: boolean | read, job | A table's rows as the game holds them in memory; against the shipped table on request. |
| `ctl.actors_near` | `radius`: number, `rows`: array, `names`: string, `max`: integer, `includeChildOnly`: boolean, `includeObjects`: boolean | read, job | The actors around the player: name, distance, bearing, relation, rendered, health. |
| `ctl.actors_watch` | `seconds`: integer, `intervalMs`: integer, `radius`: number, `names`: string | read, job | Polls the actors around the player into a result file. |
| `ctl.inventory_state` | `type`: integer, `items`: boolean, `keys`: array, `maxItems`: integer, `countOnly`: boolean, `records`: boolean, `dupes`: boolean, `category`: integer, `group`: integer or string | read, job | The player's inventories: buckets, slots, counts, duplicates. |
| `ctl.teleport` | `place`: string, `x`, `y`, `z`, `yaw`, `toleranceM`: number, `timeoutSec`: integer, `waitIdle`: boolean, `settleMs`, `idleTimeoutSec`: integer, `force`: boolean | **confirm**, job | The game's stage reload to a place or coordinates, with its refusals and the fall guard. |
| `ctl.set_time` | `hour`, `minute`, `day`, `settleMs`: integer, `read`: boolean | **confirm**, job | Sets or reads the time of day; checks the write stuck. |
| `ctl.places_list` | `kind`, `filter`: string | read | The named test spots: usable, deadly, wanted. |
| `ctl.places_import` | none | job | Places from the game's tables into app data, for this build. |
| `ctl.places_find` | `text`, `kind`: string, `near`: string or object, `radius`: number, `max`: integer, `spoilerSafe`: boolean | read | Searches the imported places. |
| `ctl.world_survey` | `place`, `kind`: string, `near`: string or object, `n`: integer, `radius`: number, `shotMax`: integer | **confirm**, job | Goes to places and records what is there. |
| `ctl.game_save` | `slot`, `downs`, `skipSaveable`, `holdMs`, `timeoutMs`, `settleMs`: integer, `allowSlot100`, `close`: boolean | **confirm**, job | Saves through the game's menus, in a session only; protected mode uses isolated saves, while saveSafety:false writes the player's live saves. |
| `ctl.game_load` | `slot`, `row`, `holdMs`, `timeoutSec`, `settleMs`: integer, `close`: boolean | **confirm**, job | Loads through the game's menus, in a session only; protected mode uses isolated saves, while saveSafety:false loads the player's live saves. |
| `ctl.kit_status` | none | **confirm**, job | The control plugin in the running game: each unit on or off with its reason. |
| `ctl.set_weather` | `rain`, `snow`, `windSpeed`, `windBlend`, `off` | **confirm**, job | Overrides the weather through the control plugin. The data side is `weather.*`. |
| `ctl.free_camera` | `on`, `x`, `y`, `z`, `yaw`, `pitch` | **confirm**, job | Places the renderer camera through the control plugin. |
| `ctl.spawn_npc` | `characterKey`, `x`, `y`, `z`, `spawnType`, `timeoutMs`, `verify`, `verifyMs`, `verifyRadiusM` | **confirm**, job | Spawns a character through the engine's own request; they do not fight. |
| `ctl.spawn_item` | `itemKey`, `count`, `timeoutMs` | **confirm**, job | Gives an item, skipping the cheat request's permission gate on purpose; by default effects use isolated save copies, while saveSafety:false can persist changes to live saves. |
| `ctl.drop_items` | `key`, `count`, `n`, `spread`, `around`, `timeoutMs` | **confirm**, job | Stages loot on the ground around the player. |
| `ctl.godmode` | `on`, `timeoutMs` | **confirm**, job | No HP damage for the player in a session; everyone else untouched. |
| `trace.system` | `systems`, `roots`, `depth`, `mode`, `stack`, `arm`, `tag`, `activate`, `load`, `ttd` | **confirm**, job | A checked hook list for the devtrace plugin; refuses packed code. |
| `trace.view` | `tag`, `jsonl` | job | A recording as a nested, named call view and Perfetto JSON. |
| `ttd.record` | `action`, `mode`, `timeoutSec`, `ringMb`, `waitSeconds` | **confirm**, job | Attaches Microsoft's time-travel recorder, elevated, to the game of a session. It records a protected process; external, and named when absent. |
| `ttd.walk` | `trace`, `focus`, `depth`, `island`, `hide`, `names`, `functions` | job | A trace as named call trees, per island. |
| `re.search` | `query`, `kinds`, `limit`, `offset` | job | What is known about the program, ranked, each hit with its source. |
| `re.lookup` | `rva`, `name`, `detailed` | job | One card of everything known about a function. |
| `scenario.list` | none | unspecified | The scenarios found; a file that does not read, with its error. |
| `scenario.run` | `file`, `vars`, `session` (`saveSafety`: boolean, default true) | **confirm**, job | One scenario with its session and teardown; pass or fail per step, the report's path. `session.saveSafety: false` uses live saves and skips save/Cloud protections for a deliberate research run. |
| `regression.run` | `filter`, `vars`, `session` (`saveSafety`: boolean, default true) | **confirm**, job | Every scenario in one session. `session.saveSafety: false` uses live saves and skips save/Cloud protections for a deliberate research run. |
| `scenario.baseline_update` | `scenario`, `name` | unspecified | The newest capture of a step as its baseline. |
| `image.probe` | `file`, `crop` | unspecified | Average colour of a region. |
| `image.diff` | `a`, `b`, `crop`, `threshold` | unspecified | Differing pixels between two pictures. |
| `image.mockup_compare` | `mockup`, `gamePng`, `tab`, `regions`, `width`, `height`, `threshold` | job | An HTML mockup next to a game screenshot: pairs, sheet, a ratio per region. |
| `flightrec.status` | none | unspecified | Is the flight recorder installed; its kept copies. |
| `flightrec.install` | `tag` | **confirm** | Installs the flight recorder, only on a person's own choice. |
| `flightrec.uninstall` | `purge` | **confirm** | Takes it out. |
| `drive.pad` | `buttons`: array, `lx`, `ly`, `rx`, `ry`, `lt`, `rt`: number, `holdMs`, `gapMs`: integer, `sequence`: array, `user`, `connectMs`: integer, `off`: boolean | **confirm**, job | Gamepad presses through a virtual XInput controller; fails if the game did not read them. |
| `ctl.ui_root_state` | `name`*: string, `max`: integer | read, job | Is a screen shown: its root class's instances, displayed by the flag rule. |
| `ctl.ui_focus` | `root`: string, `displayedOnly`: boolean, `max`: integer | read, job | The item lists and their focus, the focused one first. |
| `ctl.ui_element` | `id`*: string, `root`: string, `depth`: integer, `maxNodes`: integer | read, job | An element by markup id: flags, displayed, text, component, children. |
| `ctl.open_panel` | `panel`*: string, `waitMs`: integer | **confirm**, job | The game's own menu call for a view name, behind the session's switch; checks a panel opened. |
| `ctl.screen_list` | none | read | The screen recipes. |
| `ctl.open_screen` | `name`*: string, `closeFirst`: boolean | **confirm**, job | A screen by recipe: steps, check, retry. Never moves the player. |
| `dev.mod_reload` | `package`: string, `timeoutSec`: integer | **confirm**, job | Stop, replace the session's package, start, wait for the world. |
| `dev.ui_iterate` | `package`: string, `screen`: string, `timeoutSec`: integer | **confirm**, job | Reload, open a screen, a PNG. |
| `drive.keys` | `keys`*: string, `holdMs`: integer 0..10000, `modGapMs`: integer 0..1000, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `expectLog`: object | **confirm**, job | Keys into the game this session started, by physical position; scan-code SendInput from outside its process. |
| `drive.click` | `x`*: integer, `y`*: integer, `button`: string, `expectLog`: object | **confirm**, job | A click at client-area pixels; side buttons too. |
| `drive.wheel` | `notches`*: integer -20..20, `x`: integer, `y`: integer, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `expectLog`: object | **confirm**, job | The mouse wheel. |
| `drive.action` | `action`*: string, `binding`: string, `repeat`: integer 1..100, `gapMs`: integer 0..10000, `modGapMs`: integer 0..1000, `expectLog`: object | **confirm**, job | The key the game binds to a named action. |
| `drive.mode` | `background`: boolean | unspecified | Background input of a session: its state, or the switch to real input and back. |
| `drive.actions_list` | `filter`: string | read, job | The game's input actions, their bindings and what drive.action would send; offline. |
| `port.update` | `mods`, `dry`, `install`, `commit` | **confirm**, job | Plan only by default; set `dry: false` to run the update. A real update requires confirmation. |
| `port.snapshot` | `label`: string, `includeMods`, `deep`: boolean, `lang`: string, `tablePack`, `exe`: boolean | job | Digests of this build (files, tables per row, UI, strings, RTTI, signatures) and its table pack, in the app data folder. |
| `port.snapshot_diff` | `from`*, `to`*: string | read, job | Two snapshots compared, or the game-update baseline against one. |
| `port.impact` | `mods` | job | What the installed build means for each mod. |
| `port.pair` | `old`, `new`, `work`, `values` | job | Values carried by two ways, with a byte check. |
| `release.package` | `name`, `dir`, `version`, `project`, `plugins`, `sideFiles`, `out`, `overwrite`, `zip` | job | A mod's release package with hashes. |
| `release.install` | `name`, `package`, `backup`, `settleSec`, `group` | **confirm**, job | Into the game folder: backup, mods deploy, plugin files, hashes; waits for a running game. |
| `release.install_status` | `name` | unspecified | The newest install, and whether its files still match. |
| `release.uninstall` | `name` | **confirm**, job | Takes it out again; the diff against before. |
| `release.cold_start` | `runs`: integer 1..5, `timeoutSec`: integer 20..600, `ready`: object, `plugins`: array | **confirm**, job | A cold start of what is installed through Steam, no session: each plugin's ready line, stopped at the title, no save loaded. |
| `session.cloud_restore` | none | **confirm**, job | Tries again to switch Steam Cloud back on after a session that could not; only with the saves as they were. |
| `session.update_guard` | none | read | Steam's pending update and auto-update setting, CDKit's update block, a pending Cloud restore. |
| `session.testsave_capture` | `name`*: string | writes app data | Copies only isolated session saves to a named test save set; unavailable with saveSafety:false. |
| `session.testsave_list` | none | read | The named test save sets. |
| `probe.status` | none | read | The in-game dev layer of a session started with devAsi: true (docs/DEV_ASI.md). Its version, the game's build stamp and size, module base, uptime, the game-thread hook's state and how the frame function was found, the queue depth. |
| `probe.rtti_vtable` | `name`*: string | read | Resolves an RTTI class in the running game to its vtable address and RVA. name: without namespace (pa:: then global is tried), a::b, or mangled. |
| `probe.objects_find` | `name`*: string, `max`: integer 1..4096, `budgetMs`: integer 1..30000 | read | Live instances of an RTTI class: a scan of private read-write memory for its vtable pointer. complete: false: the budget ran out or more than max exist. |
| `probe.object_typeof` | `addr`*: string | read | The RTTI class of the object at addr: its vtable pointer, then COL and TypeDescriptor. 404 when *addr is no vtable. |
| `probe.object_read` | `addr`*: string, `follow`: array, `layout`*: {name, off, type}[], `typeof`: boolean | read | Typed fields of a game object. follow: offsets of a pointer chain applied first. layout: {name, off, type}[], type u8 i8 u16 i16 u32 i32 u64 i64 f32 f64 ptr bool str wstr bytes:N. typeof adds the class. |
| `probe.object_explore` | `addr`*: string, `depth`: integer 0..6, `size`: integer 16..4096, `maxNodes`: integer 1..2000, `find`: number or string, `findAs`: enum | read | A read-only pointer walk from addr, breadth first up to depth: every qword classified (vtable, RTTI object, pointer into the exe, heap, vector, text, numbers); a pointer seen before ends there. find: a value (a whole number, a fraction, 0x.. or a text): every path where it stands. The full dump goes to a file named in the answer. |
| `probe.mem_read` | `addr`*: string, `len`: integer 1..4096 | read | Up to 4096 bytes of game memory, each page checked and the read guarded; hex. An unreadable range is an error, no fault. |
| `probe.aob_scan` | `pattern`*: string, `max`: integer 1..256, `where`: enum, `budgetMs`: integer 1..30000 | read | A byte pattern over the live game: ?? and nibble wildcards, gaps [a-b], a \| marker. where: image (default) or heap. budgetMs bounds it; complete says whether it covered all. |
| `probe.ping` | none | read | Runs an empty job on the game thread: its thread id and frame count, the proof that the frame hook runs. 503 no hook, 504 no frame took it within 2 s. |
| `probe.perf` | `frames`: integer 1..4096 | read | Frame times over the last frames, measured at the frame hook: avg, p50, p95, p99, max, fps. |
| `probe.log` | `tail`: integer 1..1000, `grep`: string, `module`: string | read | The dev layer's log, newest last. tail: lines (default 100). grep: an expression, module: a text the line holds; both search the last 1000. |
| `probe.mem_write` | `addr`*: string, `hex`*: string | **confirm** | Writes bytes to game memory on the game thread, data only: an executable page is refused. The answer holds the previous bytes, so another write undoes it; gone with the process. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `probe.mem_alloc` | `size`*: integer 1..1048576 | **confirm** | Zeroed read-write memory owned by the dev layer, at most 64 live blocks: room for strings a call needs. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `probe.mem_free` | `addr`*: string | **confirm** | Frees a block of probe.mem_alloc. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `probe.call` | `rva`: string, `addr`: string, `args`: array, `floatArgs`: array, `allowNoPdata`: boolean, `timeoutMs`: integer 1..10000 | **confirm** | Calls a game function on the game thread under a fault guard: rva or addr, exactly one, a function start inside the game image (a 5-byte jmp thunk is followed one level; allowNoPdata accepts a leaf after padding; a mid-function address is refused). args: up to 12 hex values. floatArgs: f32s for positions 1-4, null where none. rax comes back; a fault answers 500 and the game runs on. Behind the session's switch: refused unless it started with allowWrite (docs/DEV_ASI.md "The switch"). |
| `probe.dll_load` | `path`*: string, `name`: string | **confirm** | Hot-loads a dev plugin DLL into the running game: a copy under the shadow folder (the build's own file stays free), LoadLibrary, its init on the game thread (docs/DEV_ASI.md "Plugin ABI"). Behind the session's switch (allowWrite). |
| `probe.dll_unload` | `name`*: string | **confirm** | Unloads a hot-loaded plugin: its shutdown on the game thread, then FreeLibrary. A fault or a missing frame keeps it loaded and says so. |
| `probe.dll_list` | none | read | The plugins the dev layer has loaded: name, path, base, when. |
| `probe.plugin_reload` | `name`*: string, `test`: boolean, `settleMs`: integer 0..60000, `readyPattern`: string, `timeoutSec`: integer 10..900 | **confirm**, job | One call per native change in a running session, no game restart: dev.native_build, then a tracer and the plugin's previous copy out, the new DLL in, its log lines since (settleMs, or until readyPattern). A failed build answers with file:line and the game keeps the old copy. A mod's installed .asi keeps running unless the session parked it. Behind the session's switch (allowWrite). |
| `dev.native_build` | `name`*: string, `test`: boolean, `timeoutSec`: integer 10..900 | read, job | Builds a plugin: cmake --build <a mod root>\<name>\native\build, errors as file, line, code, text; its *_tests.exe run unless test: false. Mod roots: CDKIT_DEV_MOD_ROOTS. native/build must be configured. |
