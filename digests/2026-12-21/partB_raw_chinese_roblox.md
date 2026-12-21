<!-- NEW -->
## Roblox Studio — Full Release of Luau Asset Creation APIs (CreatePlatformContentAsync)
- **Company:** Roblox
- **Status:** GA ("Full Release", out of beta) · **Released:** 2026-12-16 · **New**
- **Surface:** Studio / Creator tooling — Open Cloud, Studio MCP, Assistant, Creator Store plugins
- **Primary source:** https://devforum.roblox.com/t/full-release-luau-asset-creation-apis-for-plugins-mcp-open-cloud/5035325
- **Underlying research:** no traceable paper
- **Availability:** `CreateAssetAsync` and `CreateAssetVersionAsync` move out of beta; new `AssetService:CreatePlatformContentAsync` unifies asset/version creation for Creator Store plugins, Studio MCP, Assistant and Open Cloud Luau tasks. Roblox's FAQ states these APIs are "for creator tooling only" and cannot be used inside published games.

**What shipped (≤3 sentences):** Roblox took its Luau asset-creation APIs out of beta and added a new unified method, `CreatePlatformContentAsync`, that publishes assets and new asset versions — including nested content such as EditableMesh and EditableImage objects alongside Models, Plugins and Animations — from plugins, MCP agents and Open Cloud tasks. Errors are now raised as structured errors with stable codes.
**What research it translates (≤3 sentences):** This is tooling/infrastructure work (asset publishing pipeline), not a published research result; Roblox does not cite a paper.
**Practical significance (≤3 sentences):** Plugin and MCP-agent developers can programmatically create and publish 3D meshes, images, models and animations as first-class platform assets in one call, rather than stitching together separate legacy endpoints. Roblox states mesh/image versioning specifically is not yet supported and is expected "early 2027."
**Engineering details (≤3 sentences):** Supports asset types Model, Plugin, Animation, EditableMesh, EditableImage, plus Studio-only Audio; nested content (meshes/textures) publishes alongside the parent asset in one call. Errors use a structured-error format with stable codes instead of ad hoc messages.
**Limitation / caveats (≤3 sentences):** Creator-tooling only — not usable from code running inside a published experience. Mesh and image versioning is explicitly not yet available (promised "early 2027", not yet shipped).

## Roblox Studio — Better Studio Performance and New MCP Capabilities
- **Company:** Roblox
- **Status:** GA (shipped; no beta/early-access label used) · **Released:** 2026-12-16 (updated 2026-12-17) · **New**
- **Surface:** Studio / MCP (AI-agent tooling inside Roblox Studio)
- **Primary source:** https://devforum.roblox.com/t/studio-updates-better-studio-performance-and-new-mcp-capabilities/5035671
- **Underlying research:** no traceable paper
- **Availability:** Live in Roblox Studio today; plugin-building MCP capability is described as MCP-only for now (no equivalent in the Studio UI yet).

**What shipped (≤3 sentences):** Roblox shipped new MCP-agent capabilities in Studio: editing a place during an active playtest, a permissions tab on the Start Page that agents must request access through, agent-driven open/save/publish of places (save/publish still require the developer's confirmation), and one-session plugin creation/reload/test/save/publish by an agent.
**What research it translates (≤3 sentences):** This is agentic-tooling/engineering work on top of the MCP protocol integration, not a published research result; no paper is cited.
**Practical significance (≤3 sentences):** Roblox reports Studio uses up to 18% less memory at startup (place-dependent) and keeps full frame rate while an AI agent works in the background, so agent-driven playtests no longer slow down the editor. This extends the Studio MCP Server already tracked as GA (2026-11-05) with live-editing and plugin-building powers.
**Engineering details (≤3 sentences):** Permission grants are scoped and surfaced in a dedicated MCP tab; edit-mode changes made by an agent persist after a playtest, while Server/Client-mode changes apply only to that session. Plugin-building APIs are currently reachable only through MCP, not the ordinary Studio plugin workflow.
**Limitation / caveats (≤3 sentences):** Roblox does not use the word "GA" and some capabilities (e.g. Studio-side streaming for very large places, raised by commenters) are not addressed. Plugin building via these APIs is MCP-only for now (observed, not stated as a permanent restriction).

<!-- UPDATE -->
## Roblox Build — mobile AI creation tab
- **Company:** Roblox
- **Status:** Public beta/preview (staged rollout; not stated as GA) · **Released:** 2026-09-13 (first_seen) · **Update**
- **Surface:** Consumer app — Roblox mobile app creation tab
- **Primary source:** https://about.roblox.com/newsroom/2026/07/build-without-limits-on-roblox
- **Underlying research:** no traceable paper
- **Availability:** Began rolling out to eligible players in the U.S. on 2026-12-08, expanding from the prior public alpha (Canada, New Zealand, Singapore, Serbia, Thailand since July). Global rollout still planned for 2027. Published Build games are initially limited to players 16+ and must pass the same review as other Roblox games before appearing to Kids/Select accounts.

**What shipped (≤3 sentences):** Update since 2026-09-13: on 2026-12-08 Roblox began rolling Build out to eligible U.S. players, moving it beyond the five-country public alpha, per https://about.roblox.com/newsroom/2026/12/scaling-build-for-the-us-and-beyond. Roblox also replaced its single general-purpose Build AI agent with a team of specialist agents (world generation, UI, logic, assets).
**What research it translates (≤3 sentences):** Multi-agent orchestration for game generation (specialist agents per subsystem rather than one monolithic agent); no paper is cited.
**Practical significance (≤3 sentences):** Roblox states the multiagent switch cut cost per prompt by about 90% (measured 2026-09-18 to 2026-12-07) while reducing latency and improving quality, which is what let it expand access to a much larger U.S. player base.
**Engineering details (≤3 sentences):** Specialist agents are split by function: world generation, UI, logic and assets, replacing the earlier single-agent design referenced in the original September tracking entry.
**Limitation / caveats (≤3 sentences):** Still a staged rollout, not full GA; global availability remains slated for "2027." Published games face an initial 16+ age gate and standard review before appearing in Kids/Select-account surfaces.

## HappyOyster — real-time interactive world model
- **Company:** Alibaba (ATH Innovation Business Group)
- **Status:** Public beta/preview (new version 1.5 announced; access surface for 1.5 not confirmed) · **Released:** 2026-09-13 (first_seen, v1.0) · **Update**
- **Primary source:** https://www.happyoyster.cn
- **Underlying research:** no traceable paper
- **Availability:** v1.0 (Adventure/Directing/Acting modes) remains available via Alibaba Cloud Model Studio Open API. v1.5 was announced via Alibaba's cloud blog with a demo video; the blog post names no API/console surface for v1.5, and a check of the Model Studio "newly released models" catalog on 2026-12-21 found no `happyoyster-1.5` entry yet.

**What shipped (≤3 sentences):** Update since 2026-09-13: on 2026-12-16 Alibaba announced HappyOyster 1.5, adding real-time text-driven control so a user can type prompts to swap characters, choreograph actions or transform the environment mid-session, per https://www.alibabacloud.com/blog/alibaba-unveils-happyoyster-1-5-world-model-and-qwen-audio-3-1-live-voice-model_603892. Alibaba also reports improved visual fidelity/motion rendering and continuous real-time sessions "three minutes or longer," which it describes as a 50% increase over the prior version.
**What research it translates (≤3 sentences):** Interactive/controllable world-model generation (text-conditioned scene and character control within a running session); no underlying paper is cited by Alibaba for either 1.0 or 1.5.
**Practical significance (≤3 sentences):** If and when exposed on an API/console surface, text-driven in-session control would let developers direct a HappyOyster world model without the camera/movement-only controls of v1.0. As published, the announcement links only to a demo video, not a product surface.
**Engineering details (≤3 sentences):** Alibaba states typed prompts take effect "within seconds" on screen and that session length at full quality rose to 3+ minutes (+50% vs. prior version); no model architecture or hardware detail is given.
**Limitation / caveats (≤3 sentences):** Alibaba's own post does not state a GA/beta tier, and no Model Studio catalog entry for happyoyster-1.5 was found as of this check — so, unlike v1.0, v1.5's customer-usable surface is unverified as of 2026-12-21.

<!-- ANNOUNCED-ONLY -->
- Roblox Reality (hybrid Roblox Game Engine + Video World Model for photorealistic live multiplayer games; first player preview) · Roblox · 2026-12-16 · https://about.roblox.com/newsroom/2026/12/inside-roblox-realitys-first-player-preview (new item this run; flag: gated to "select Roblox Plus subscribers" aged 13+ "in select sessions" — paid-plan-gated but also appears individually selected, so kept as Announced-only rather than Public beta; Roblox calls it an "experimental... research preview")
- Roblox Terrain — Signed Distance Fields, Virtual Texturing & Projected Decals · Roblox · originally 2026-12-02, re-verified 2026-12-21 · https://devforum.roblox.com/t/create-expansive-immersive-worlds-signed-distance-fields-virtual-texturing-and-projected-decals/5012799 (re-checked: still Early Access Program only, more creators admitted 2026-12-10 and 2026-12-18 but GA/Studio-Beta not reached; Roblox's own FAQ now targets "sometime next year" for exiting Early Access — no tier change)
- Improved Navigation (rebuilt NPC pathfinding/navmesh) · Roblox · posted 2026-12-16, re-verified 2026-12-21 · https://devforum.roblox.com/t/early-access-improved-navigation-better-pathfinding-for-npcs-of-every-size/5035446 (re-checked: still invite-only Early Access, Studio-only during this phase; Roblox states Studio Beta is planned "early next year" — no tier change)
- Headless Roblox Studio MCP · Roblox · 2026-12-18, re-verified 2026-12-21 · https://devforum.roblox.com/t/early-access-program-headless-roblox-studio-mcp/5038555 (re-checked: still an application-based Early Access Program, admitted in waves — no tier change)

<!-- NEAR-MISS -->
- Roblox "Cloud Play" (server-side client rendering streamed to the device) · excluded — limited to "a small, random group" of Roblox Plus subscribers in North America on specific Android devices; not a self-serve opt-in, and Roblox itself warns it "may not be released in its current form or at all" (https://devforum.roblox.com/t/introducing-cloud-play-smoother-more-stable-gameplay-on-lower-end-devices/5026467, posted 2026-12-10)
- Roblox Atmosphere "StartDistance" fog property · excluded — a single-property addition with no stated GA/beta status; a (unofficial) forum reply from 2026-12-10 says it's only reachable via FFlags, suggesting it isn't broadly released (https://devforum.roblox.com/t/atmosphere-fog-can-now-start-away-from-the-camera/5025106, posted 2026-12-09)
- "Server Authority: Improvements and What's Next" (Roblox, posted 2026-12-18) · excluded — networking/server-authority topic, not on the tracked 3D/world-model/character-animation/game-engine-graphics scope (https://devforum.roblox.com/t/server-authority-improvements-and-whats-next/5035614)
- "[Studio Beta] UIBlur" (Roblox, posted ~2026-12-21) · excluded — a UI visual effect, not 3D/animation/world-model topic (https://devforum.roblox.com/t/studio-beta-uiblur/5025072)
- ByteDance "Seedance 2.6" · excluded — trade press (e.g. TestingCatalog, Pandaily) reports a Volcano Engine FORCE-conference launch around 2026-12-16, and a `doubao-seedance-2-6` model ID is referenced on Volcano Engine's product page, but no primary blog post, changelog entry, date or tier could be confirmed from seed.bytedance.com or volcengine.com in this session
- Tencent "Hunyuan 3D Engine" global launch / Hunyuan 3D Model API (via Tencent Cloud) · excluded — the only primary document found (PR Newswire) is datelined 2025-11-25/26, outside the 90-day window (2026-09-22 to 2026-12-21); not a December 2026 item despite surfacing in a "recent" search
- miHoYo / HoYoverse · no items found — hoyoverse.com's news page is client-rendered and returned no readable article list this session; no verifiable Part B item on the tracked topics was found for the 90-day window
- NetEase · no items found — fuxi.163.com's most recent dated items predate September 2026 (nothing on character animation/NPC/3D tools in-window), and game.163.com's news list was not legible (encoding issue) with no confirmed in-window AI/3D items
- Roblox newsroom: "Roblox Expands AI Capabilities Through Acquisition of Customuse and Flowstate" and "How Roblox Uses AI to Review 30,000 Code Changes a Week" (+ Part 2) · excluded — acquisition news and an internal engineering/code-review AI tool, not a customer-facing 3D/world-model/character-animation/game-engine product

**Verification pass:** Every NEW and UPDATE item above was checked directly against its listed primary-source URL in this session (devforum.roblox.com, about.roblox.com, and alibabacloud.com pages were fetched and read); dates, tiers and the specific claims quoted were taken from that fetched content, not from trade press. Re-checked Announced-only Roblox items (Terrain SDF, Improved Navigation, Headless Studio MCP, and previously High-Fidelity Motion) against their own devforum threads and found no tier change as of 2026-12-21 (High-Fidelity Motion, still Studio Beta, is omitted above since nothing changed). WebSearch quota was exhausted partway through the session (after ~4 queries); remaining research-paper and company-blog checks relied on WebFetch to specific or company-internal-search URLs only, per the no-workaround rule — this is noted wherever it limited verification (Seedance 2.6; miHoYo).
