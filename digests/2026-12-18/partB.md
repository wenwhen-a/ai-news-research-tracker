# Part B — Research → Product
Window: last 90 days (2026-09-19 to 2026-12-18). Daily light check (non-Monday) of ten primary surfaces for items dated 2026-12-11 to 2026-12-18. Products: 1 new, 1 updated.

---

## PixVerse V7 (text-to-video / image-to-video / reference-to-video) on Alibaba Cloud Model Studio
- **Company:** PixVerse / AIsphere (flag: borderline — not itself a tracked company; surfaced via Alibaba Cloud Model Studio's own catalog)
- **Status:** GA · **Released:** 2026-12-15 · **New**
- **Surface:** Cloud API (Alibaba Cloud Model Studio / Bailian model catalog, Beijing region)
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models
- **Underlying research:** no traceable paper (PixVerse's own "OmniCore" architecture claim appears only in its marketing blog, with no linked arXiv paper or technical report)
- **Availability:** Three callable model IDs added to Alibaba Cloud Model Studio's "newly released models" catalog on 2026-12-15: `pixverse/pixverse-v7-t2v`, `pixverse/pixverse-v7-it2v`, `pixverse/pixverse-v7-r2v`. All three support 3–60 second clips, optional native audio, and 480P–2K output; Beijing region only per the catalog page.

**What shipped (≤3 sentences):** Alibaba's Model Studio (Bailian) added three PixVerse V7 video-generation endpoints to its self-serve model catalog on 2026-12-15, covering text-to-video, image-to-video and reference-to-video. This follows the same third-party-model-hosting pattern already used for Tripo's 3D pipeline tools on the same catalog. No separate pricing or beta/invite marker was visible on the catalog page itself.
**What research it translates (≤3 sentences):** PixVerse's own announcement (not a peer-reviewed source) attributes V7 to "PixVerse OmniCore," described as a unified generative backbone handling multiple generation/editing tasks without routing between task-specific models. No arXiv paper or other verifiable research publication could be found for this architecture.
**Practical significance (≤3 sentences):** Developers using Alibaba Cloud's Model Studio can now call PixVerse V7 directly alongside Alibaba's own Wan/HappyWan video models and Tripo's 3D tools. PixVerse states on its own blog (unverified by Alibaba) that V7 ranks first on Artificial Analysis's text-to-video leaderboard and ties for first on image-to-video.
**Engineering details (≤3 sentences):** The three endpoints share duration (3–60s), audio, and resolution (480P–2K) support per the Model Studio catalog entry; no further per-endpoint documentation was available there.
**Limitation / caveats (≤3 sentences):** PixVerse is a borderline/untracked company; this entry exists only because its model is hosted on a tracked company's (Alibaba) own cloud surface. PixVerse's own site separately describes V7 as in "Preview" stage, which is not reflected in the Alibaba catalog listing.

---

## Roblox Studio MCP Server — mid-playtest editing, permissions, MCP-only plugin building
- **Company:** Roblox
- **Status:** GA · **Released:** 2026-12-16 (announced), capabilities live 2026-12-17 · **Update**
- **Surface:** Studio tool / external AI-agent tooling (Studio MCP Server)
- **Primary source:** https://devforum.roblox.com/t/studio-updates-better-studio-performance-and-new-mcp-capabilities/5035671
- **Underlying research:** no traceable paper
- **Availability:** Free, built into Roblox Studio's MCP server for any connected external AI-agent client (e.g. Claude Code, Cursor); no opt-in/beta gate stated.

**What shipped (≤3 sentences):** Update since 2026-11-05: Roblox expanded its Studio MCP server (previously GA for Open Cloud access and Blender/Maya asset import) so external AI agents can now edit a place while a playtest is running, manage new granular permissions via an MCP tab on the Start Page, and — as of the morning of 2026-12-17 — build, reload and publish Studio plugins entirely through MCP-only plugin-building APIs. Roblox also reports Studio now uses up to 18% less memory at startup and holds full frame rate while an agent works in the background.
**What research it translates (≤3 sentences):** This is tooling/infrastructure work (an MCP server exposing more of Studio's editing surface to agents), not a new ML model; Roblox's post cites no underlying paper.
**Practical significance (≤3 sentences):** Roblox states agents can now build and iterate on Studio plugins themselves, and can make and test edits mid-playtest without a human stopping and restarting the session. New permission tools (`get_permissions`, `request_permission_change`) let a creator gate what an agent can save or publish.
**Engineering details (≤3 sentences):** Playtest edits in edit-mode persist after the playtest ends; server/client changes made during a playtest apply only to that session and saving is blocked until the playtest stops. Plugin APIs are MCP-only for now; a new place's first save still must be done manually by a human.
**Limitation / caveats (≤3 sentences):** Roblox's post does not explicitly label this feature set as beta or GA; it appears to be a direct, ungated extension of the already-GA Studio MCP server. Agents cannot save during playtests or publish inside Team Create sessions.

### Announced only (not yet usable)
- Roblox Studio — Improved Navigation (per-NPC-size navmesh rebuilt on Recast) · Roblox · 2026-12-16 · https://devforum.roblox.com/t/early-access-improved-navigation-better-pathfinding-for-npcs-of-every-size/5035446 (Early Access by application only; Roblox states self-serve Studio Beta "early next year")

Near-misses: 4 — Roblox "Introducing Roblox Archives (.rbx)" file format (off-topic: archival/versioning format); Epic Assistant on the Fab Epic Developer Community page (off-topic: documentation/support chatbot, not a 3D/animation/engine feature); Kling's 2026-12-15 API-changelog entry for "Kling 4.5 Preview API beta" (same product already tracked from first_seen 2026-12-14, not a distinct new surface or tier change); Unity 6000.7.1f1 released 2026-12-17 (minor patch-level changes only).
Verification: every item above checked directly against its stated primary source; all ten primary surfaces (NVIDIA developer blog/GeForce news, Unreal Engine news/forums, Unity blog/releases, Roblox newsroom/devforum, Adobe blog, Tencent Hunyuan, ByteDance Volcano Engine/Seed, Alibaba Model Studio, Kuaishou Kling, PlayStation Blog) were checked for the 2026-12-11 to 2026-12-18 window; several (NVIDIA, PlayStation Blog, Adobe, Tencent Hunyuan, ByteDance Seed, Unreal Engine) showed nothing new or materially updated in-window beyond what is noted above.
