**[B02 · Update] Roblox Studio MCP Server — mid-playtest editing, permissions, MCP-only plugin building**
- **Company:** Roblox
- **Status:** GA · **Released:** 2026-12-16 (announced), capabilities live 2026-12-17 · **Update**
- **Surface:** Studio tool / external AI-agent tooling (Studio MCP Server)
- **Primary source:** <https://devforum.roblox.com/t/studio-updates-better-studio-performance-and-new-mcp-capabilities/5035671>
- **Underlying research:** no traceable paper
- **Availability:** Free, built into Roblox Studio's MCP server for any connected external AI-agent client (e.g. Claude Code, Cursor); no opt-in/beta gate stated.

**What shipped:** Update since 2026-11-05: Roblox expanded its Studio MCP server (previously GA for Open Cloud access and Blender/Maya asset import) so external AI agents can now edit a place while a playtest is running, manage new granular permissions via an MCP tab on the Start Page, and — as of the morning of 2026-12-17 — build, reload and publish Studio plugins entirely through MCP-only plugin-building APIs.
**What research it translates:** This is tooling/infrastructure work (an MCP server exposing more of Studio's editing surface to agents), not a new ML model; Roblox's post cites no underlying paper.
**Practical significance:** Roblox states agents can now build and iterate on Studio plugins themselves, and can make and test edits mid-playtest without a human stopping and restarting the session.
**Engineering details:** Playtest edits in edit-mode persist after the playtest ends; server/client changes made during a playtest apply only to that session and saving is blocked until the playtest stops.
**Limitation / caveats:** Roblox's post does not explicitly label this feature set as beta or GA; it appears to be a direct, ungated extension of the already-GA Studio MCP server.
