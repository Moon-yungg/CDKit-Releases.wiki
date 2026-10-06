# AI assistants (MCP)

CDKit can be operated by an **AI assistant** such as Claude. The assistant can read what CDKit shows, click buttons, fill
in fields, open files, move the 3D camera, take screenshots of the views and edit tables – inside CDKit only. It cannot
use your mouse or keyboard or control other programs. Everything it touches is briefly highlighted, so you can follow
along.

This works through **MCP** (Model Context Protocol), a standard way for AI apps to use tools.

## Set up

1. Start CDKit. The interface is on by default; the start page shows its port under **Environment**.
2. **MCP > MCP server...** shows the address and lets you switch it on or off or change the port. **Copy URL** copies
   the address:

   ```
   http://127.0.0.1:8766/mcp
   ```

3. In your AI app, add an MCP server of type **HTTP** (also called *streamable HTTP*) with that address.
   - **Claude Code:** `claude mcp add --transport http cdkit http://127.0.0.1:8766/mcp`
   - Other apps: see their documentation for "remote MCP server" or "HTTP MCP server".

CDKit must be running while you use it.

## Examples of what to ask

- "Open the quest *Ambush* and translate its objective texts into French."
- "Find all items with *bread* in the name and set their maximum stack to 50."
- "Fly the world view to Calphade and take a screenshot."
- "Export all textures of this prefab to `C:\Export`."

## Safety

- The interface only accepts connections from **your own PC** (127.0.0.1); other computers cannot reach it.
- Changes go into your **project**, like your own edits – review them, and use **Undo** or **Discard** if needed.
- Switch it off in **MCP > MCP server...** if you do not use it.
