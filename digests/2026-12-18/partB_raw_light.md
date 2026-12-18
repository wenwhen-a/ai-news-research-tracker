## PixVerse V7 (text-to-video / image-to-video / reference-to-video) on Alibaba Cloud Model Studio
- **Company:** PixVerse / AIsphere (borderline — not itself a tracked company; surfaced via Alibaba Cloud (tracked), flagged)
- **Status:** GA (no invite/whitelist marker on the Model Studio catalog listing) · **Released:** 2026-12-15 · **New**
- **Surface:** Cloud API (Alibaba Cloud Model Studio / Bailian model catalog, Beijing region)
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models
- **Underlying research:** no traceable paper (PixVerse's own "OmniCore" architecture claim appears only in its marketing blog, https://pixverse.ai/en/blog/pixverse-unveils-v7, with no linked arXiv paper or technical report found)
- **Availability:** Three callable model IDs added to Alibaba Cloud Model Studio's "newly released models" catalog on 2026-12-15: `pixverse/pixverse-v7-t2v` (text-to-video), `pixverse/pixverse-v7-it2v` (image-to-video), `pixverse/pixverse-v7-r2v` (reference-to-video, accepting reference images/video/audio). All three support 3–60 second clips, optional native audio, and 480P–2K output, Beijing region only per the catalog page read.

**What shipped (≤3 sentences):** Alibaba's Model Studio (Bailian) added three PixVerse V7 video-generation endpoints to its self-serve model catalog on 2026-12-15, covering text-to-video, image-to-video and reference-to-video. This follows the same third-party-model-hosting pattern already used for Tripo's 3D pipeline tools on the same catalog. No separate pricing or beta/invite marker was visible on the catalog page itself.

**What research it translates (≤3 sentences):** PixVerse's own announcement (not a peer-reviewed source) attributes V7 to "PixVerse OmniCore," which it describes as a unified generative backbone handling multiple generation/editing tasks without routing between task-specific models. No arXiv paper, technical report, or other verifiable research publication could be found for this architecture.

**Practical significance (≤3 sentences):** Developers using Alibaba Cloud's Model Studio can now call PixVerse V7 directly alongside Alibaba's own Wan/HappyWan video models and Tripo's 3D tools, without going through PixVerse's own site. PixVerse states (on its own blog, not verified by Alibaba) that V7 ranks first on Artificial Analysis's text-to-video leaderboard and ties for first on image-to-video; this claim is the company's own and unverified here.

**Engineering details (≤3 sentences):** The three endpoints share duration (3–60s), audio, and resolution (480P–2K) support per the Model Studio catalog entry; no further per-endpoint technical documentation was available on the catalog page itself. PixVerse's own site separately describes V7 as in a "Preview" stage with "final API details and pricing to be confirmed at launch," which is not reflected in the Alibaba catalog listing's wording.

**Limitation / caveats (≤3 sentences):** PixVerse is a borderline/untracked company; this entry exists only because its model is hosted on a tracked company's (Alibaba) own cloud surface, following the precedent set for Tripo's tools. No underlying research paper could be verified, and PixVerse's own site describes the model as a "Preview" even though Alibaba's catalog shows no such marker — the two sources disagree on maturity.

---

## Roblox Studio MCP Server — playtest editing, permissions, plugin building (update)
- **Company:** Roblox
- **Status:** GA · **Released:** 2026-12-16 (announced), capabilities live 2026-12-17 · **Update**
- **Surface:** Studio tool / external AI-agent tooling (Studio MCP Server)
- **Primary source:** https://devforum.roblox.com/t/studio-updates-better-studio-performance-and-new-mcp-capabilities/5035671
- **Underlying research:** no traceable paper
- **Availability:** Free, built into Roblox Studio's MCP server for any connected external AI-agent client (e.g., Claude Code, Cursor); no opt-in/beta gate stated.

**What shipped (≤3 sentences):** Update since 2026-11-05: Roblox expanded its Studio MCP server (previously GA for Open Cloud access and Blender/Maya asset import) with the ability for external AI agents to edit a place while a playtest is running, manage new granular permissions via an MCP tab on the Start Page, open/save/publish places, and — as of the morning of 2026-12-17 — build, reload and publish Studio plugins entirely through MCP-only plugin-building APIs. Roblox also reports Studio now uses up to 18% less memory at startup and holds full frame rate while an agent works in the background.

**What research it translates (≤3 sentences):** This is tooling/infrastructure work (an MCP server exposing more of Studio's editing surface to agents) rather than a new ML model or published research result; Roblox's post cites no underlying paper.

**Practical significance (≤3 sentences):** Roblox states agents can now build and iterate on Studio plugins themselves, and can make and test edits mid-playtest without requiring a human to stop and restart the session — extending the agentic-development workflow Roblox previously built around Studio Assistant and the open-source MCP server. New permission tools (`get_permissions`, `request_permission_change`) let a creator gate what an agent can save or publish.

**Engineering details (≤3 sentences):** Playtest edits in edit-mode persist after the playtest ends; server/client changes made during a playtest apply only to that session and saving is blocked until the playtest stops. Plugin APIs are MCP-only for now; a new place's first save still must be done manually by a human, and agents cannot save during playtests or publish inside Team Create sessions.

**Limitation / caveats (≤3 sentences):** Roblox's post does not label this feature set as beta or GA explicitly; it appears to be a direct, ungated extension of the already-GA Studio MCP server. Several stated limitations remain (no agent-initiated first save, no publish during Team Create, Open Cloud calls require an open place).

### Announced only (not yet usable)
- Roblox Studio — Improved Navigation (per-NPC-size navmesh rebuilt on Recast, `NavigationMeshConfiguration`/`NavigationGenerator`/`NavigationPathFollower` APIs) · Roblox · 2026-12-16 · https://devforum.roblox.com/t/early-access-improved-navigation-better-pathfinding-for-npcs-of-every-size/5035446 (Early Access by application only; Studio-only, cannot publish live experiences; Roblox states it moves to self-serve Studio Beta "early next year")

Near-misses: 4 — Roblox "Introducing Roblox Archives (.rbx)" file format (off-topic: archival/versioning format, not 3D/world-model/animation/engine-rendering); Epic's "Epic Assistant is now available in the Fab Epic Developer Community page" (off-topic: a documentation/support chatbot for Fab marketplace sellers, not a 3D/animation/engine-generation feature); Kling's 2026-12-15 API-changelog entry for "Kling 4.5 Preview API beta" (same product already captured at first_seen 2026-12-14 as a consumer early-access preview — the changelog entry does not represent a distinct new surface or tier change); Unity 6000.7.1f1 (released 2026-12-17, but contains only minor patch-level changes — a Shader Graph sample-light-texture node and an iOS windowing setting — not a material update).
Verification: every item above checked against its stated primary source.
