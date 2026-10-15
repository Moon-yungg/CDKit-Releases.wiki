# AI assistants (MCP)

CDKit can be operated by an **AI assistant** such as Claude. The assistant can read what CDKit shows, click buttons,
fill in fields, open files, quests and tables, move the 3D camera, place objects and take screenshots of the views –
inside CDKit only. It cannot use your mouse or keyboard or control other programs.

This works through **MCP** (Model Context Protocol), a standard way for AI apps to use tools.

## Set up

1. Start CDKit. The interface is on by default; the start page shows it under **Getting ready** (*MCP server on port
   8767*).
2. **Settings > MCP server** (the plug icon at the foot of the activity bar) switches it on or off, sets the port and
   shows the address:

   ```
   http://127.0.0.1:8767/mcp
   ```

3. In your AI app, add an MCP server of type **HTTP** (also called *streamable HTTP*) with that address.
   - **Claude Code** – the settings card shows the command to copy:
     `claude mcp add --transport http cdkit-web http://127.0.0.1:8767/mcp`
   - Other apps: see their documentation for "remote MCP server" or "HTTP MCP server".

CDKit must be running while you use it.

## What it can do

- **Read and edit content:** search files, read tables and rows and change values, read and change texts, read quests
  and make the same edits as the quest designer, list and write letters.
- **Operate the editor:** see every control with its name, click, type, choose, switch areas and tabs, scroll lists, run
  any command by its name (the same commands as the command palette).
- **The world:** move the camera, fly to coordinates, place prefabs.
- **Screenshots:** the window as you see it, or a 3D view rendered at a fixed size.
- **Files:** a file picker inside CDKit, import into the project, export game files to a folder of your choice.
- **The command line:** run the bundled `cdkit-cli` ([Command line](Command-Line)). Read-only commands such as
  `verify`, `info` or `ls` run at once; any other command first asks you in CDKit (**Run a CLI command?**), because it
  may write files, including into the game folder. A command that may write is never stopped half-way.

## Examples of what to ask

- "Open the quest *The Face Behind the Mask* and translate its objective texts into French."
- "Find all items with *bread* in the name and set their maximum stack to 50."
- "Fly the world view to Hernand and take a screenshot."
- "Export all textures of this prefab to `C:\Export`."

## Safety

- The interface only accepts connections from **your own PC**; other computers cannot reach it.
- Changes go into your **project**, like your own edits – review them, and use **Undo** or **Discard** if needed.
- No tool writes into the game folder on its own: only a command line run you allowed in CDKit can.
- Switch it off in **Settings > MCP server** if you do not use it.
