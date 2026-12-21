# Part B — Research → Product
Window: last 90 days (2026-09-22 to 2026-12-21). Monday full sweep: three groups walked product-sources.md (Western big tech/publishers; NVIDIA/Adobe/Intel-Qualcomm/Unity/Epic; Chinese tech/Roblox) and re-checked primary pages of products first seen in the last 90 days for material changes; the GitHub Releases API lead scan (github_releases.py) returned 0 results because this session's GitHub access is scoped to a single repository, so every org query was refused with HTTP 403 — coverage for that lead relied entirely on direct web search/fetch instead. Products: 1 new, 2 updated.

---
## NVIDIA Isaac Sim 6.3.0 (General Availability)
- **Company:** NVIDIA
- **Status:** GA · **Released:** 2026-12-18 · **New**
- **Surface:** Studio tool / simulation platform (Omniverse ecosystem)
- **Primary source:** https://github.com/isaac-sim/IsaacSim/releases/tag/v6.3.0 (full notes: https://docs.isaacsim.omniverse.nvidia.com/6.3.0/overview/release_notes.html)
- **Underlying research:** no traceable paper
- **Availability:** Free, open on GitHub (isaac-sim/IsaacSim); Linux containers now on an Ubuntu 26.04 base; NVIDIA-provided assets now under the new "NVIDIA Isaac Sim Asset License" (replacing the prior Additional Software and Materials License)

**What shipped (≤3 sentences):** Isaac Sim 6.3.0 reached general availability on December 18, 2026 (tagged "Isaac Sim 6.3.0 GA" on the official GitHub release), updating the Kit SDK to 110.4.2 and omni.physics to 110.4.8. It adds Newton physics engine 1.9 with a closed-loop Kamino solver, shift-drag manipulation of Newton bodies/articulations during playback, and replaces the "Isaac Teleop" workflow with "Isaac Capture" (including CloudXR via `isaaccapture.cloudxr.service`).

**What research it translates (≤3 sentences):** The release notes describe expanded NuRec workflow guidance for inspecting sensor outputs and validating Gaussian-splat reconstruction rendering, plus new Cosmos- and AMR-based examples using updated hardware models — continuing Isaac Sim's integration of NVIDIA's Cosmos world-model and NuRec neural-reconstruction technology into the simulator. The release notes themselves cite no specific arXiv paper or research-blog post as the basis for these features.

**Practical significance (≤3 sentences):** NVIDIA's release notes state the version adds Viewport Render Outputs for inspecting sensor data directly, a new OmniGraph node that extracts point clouds from PhysX raycast sensors (with parallel ray casting), and ROS 2 "Lyrical" support with new navigation examples — aimed at robotics/simulation developers building and validating synthetic-data and perception pipelines.

**Engineering details (≤3 sentences):** Kit SDK 110.4.2, omni.physics 110.4.8, Newton 1.9; container base OS moved to Ubuntu 26.04; new differential IK, operational-space, and joint-impedance controllers, expanded LEAPP policy deployment support, and a System Identification redesign (new module paths, legacy panel UI replaced).

**Limitation / caveats (≤3 sentences):** The release notes state several constraints: Newton MuJoCo does not enforce velocity limits, Kamino forward kinematics is enabled only for closed-loop models, and teleoperation profiles without `schema_version: 2` (or using legacy step-based settings) are rejected. Several APIs were removed as breaking changes, including step-based controller timing APIs, `RootState`/`RobotState.root`/`links`, and the SimReady Explorer / legacy Isaac Sim Assets browser integrations.

---
## Roblox Build — mobile AI creation tab
- **Company:** Roblox
- **Status:** Public beta/preview (staged rollout; not stated as GA) · **Released:** 2026-09-13 · **Update**
- **Surface:** Consumer app — Roblox mobile app creation tab
- **Primary source:** https://about.roblox.com/newsroom/2026/07/build-without-limits-on-roblox
- **Underlying research:** no traceable paper
- **Availability:** Began rolling out to eligible players in the U.S. on 2026-12-08, expanding from the prior public alpha (Canada, New Zealand, Singapore, Serbia, Thailand). Global rollout still planned for 2027. Published Build games are initially limited to players 16+ and must pass the same review as other Roblox games before appearing to Kids/Select accounts.

**What shipped (≤3 sentences):** Update since 2026-09-13: on 2026-12-08 Roblox began rolling Build out to eligible U.S. players, moving it beyond the earlier public alpha, per https://about.roblox.com/newsroom/2026/12/scaling-build-for-the-us-and-beyond. Roblox also replaced its single general-purpose Build AI agent with a team of specialist agents (world generation, UI, logic, assets).

**What research it translates (≤3 sentences):** Multi-agent orchestration for game generation (specialist agents per subsystem rather than one monolithic agent); no paper is cited.

**Practical significance (≤3 sentences):** Roblox states the multiagent switch cut cost per prompt by about 90% (measured 2026-09-18 to 2026-12-07) while reducing latency and improving quality, which is what let it expand access to a much larger U.S. player base.

**Engineering details (≤3 sentences):** Specialist agents are split by function: world generation, UI, logic and assets, replacing the earlier single-agent design referenced in the original tracking entry.

**Limitation / caveats (≤3 sentences):** Still a staged rollout, not full GA; global availability remains slated for "2027." Published games face an initial 16+ age gate and standard review before appearing in Kids/Select-account surfaces.

---
## HappyOyster 1.0 (快乐生蚝 1.0) — real-time interactive world model
- **Company:** Alibaba (ATH Innovation Business Group)
- **Status:** Public beta/preview (new version 1.5 announced; API/console surface for 1.5 not yet confirmed) · **Released:** 2026-09-13 · **Update**
- **Surface:** Consumer product (happyoyster.cn)
- **Primary source:** https://www.happyoyster.cn
- **Underlying research:** no traceable paper
- **Availability:** v1.0 (Adventure/Directing/Acting modes) remains available via Alibaba Cloud Model Studio Open API. v1.5 was announced via Alibaba's cloud blog with a demo video; the blog post names no API/console surface for v1.5, and a 2026-12-21 check of Model Studio's "newly released models" catalog found no `happyoyster-1.5` entry yet.

**What shipped (≤3 sentences):** Update since 2026-09-13: on 2026-12-16 Alibaba announced HappyOyster 1.5, adding real-time text-driven control so a user can type prompts to swap characters, choreograph actions or transform the environment mid-session, per https://www.alibabacloud.com/blog/alibaba-unveils-happyoyster-1-5-world-model-and-qwen-audio-3-1-live-voice-model_603892. Alibaba also reports improved visual fidelity/motion rendering and continuous real-time sessions "three minutes or longer," which it describes as a 50% increase over the prior version.

**What research it translates (≤3 sentences):** Interactive/controllable world-model generation (text-conditioned scene and character control within a running session); no underlying paper is cited by Alibaba for either 1.0 or 1.5.

**Practical significance (≤3 sentences):** If and when exposed on an API/console surface, text-driven in-session control would let developers direct a HappyOyster world model without the camera/movement-only controls of v1.0. As published, the announcement links only to a demo video, not a product surface.

**Engineering details (≤3 sentences):** Alibaba states typed prompts take effect "within seconds" on screen and that session length at full quality rose to 3+ minutes (+50% vs. prior version); no model architecture or hardware detail is given.

**Limitation / caveats (≤3 sentences):** Alibaba's own post does not state a GA/beta tier, and no Model Studio catalog entry for happyoyster-1.5 was found as of this check — so, unlike v1.0, v1.5's customer-usable surface is unverified as of 2026-12-21.

### Announced only (not yet usable)
- Roblox Reality (hybrid Roblox Game Engine + Video World Model for photorealistic live multiplayer games; first player preview) · Roblox · 2026-12-16 · https://about.roblox.com/newsroom/2026/12/inside-roblox-realitys-first-player-preview — gated to select Roblox Plus subscribers aged 13+ in select sessions; Roblox calls it an "experimental... research preview"
- Roblox Terrain — Signed Distance Fields, Virtual Texturing & Projected Decals · Roblox · originally 2026-12-02, re-verified 2026-12-21 · https://devforum.roblox.com/t/create-expansive-immersive-worlds-signed-distance-fields-virtual-texturing-and-projected-decals/5012799 — still Early Access Program only; Roblox's FAQ now targets "sometime next year" for exiting Early Access, no tier change
- Improved Navigation (rebuilt NPC pathfinding/navmesh) · Roblox · posted 2026-12-16, re-verified 2026-12-21 · https://devforum.roblox.com/t/early-access-improved-navigation-better-pathfinding-for-npcs-of-every-size/5035446 — still invite-only Early Access, Studio-only; self-serve Studio Beta planned "early next year," no tier change
- Headless Roblox Studio MCP · Roblox · 2026-12-18, re-verified 2026-12-21 · https://devforum.roblox.com/t/early-access-program-headless-roblox-studio-mcp/5038555 — still an application-based Early Access Program admitted in waves, no tier change

Near-misses: 11 — Roblox "[Full Release] Luau Asset Creation APIs for Plugins, MCP, Open-Cloud" (2026-12-16, https://devforum.roblox.com/t/full-release-luau-asset-creation-apis-for-plugins-mcp-open-cloud/5035325) reached GA this week but is a generic asset-publishing/versioning API for creator tooling, not 3D content generation, a world model, or character/animation/engine-graphics feature — excluded as off-topic, consistent with this same item's exclusion in the 2026-12-19 digest; Roblox "Studio Updates: Better Studio Performance and New MCP Capabilities" (2026-12-16/17, https://devforum.roblox.com/t/studio-updates-better-studio-performance-and-new-mcp-capabilities/5035671) describes mid-playtest editing, MCP permissions and plugin-building already recorded as a 2026-12-17 update to the tracked "Studio MCP Server — Open Cloud Access & Asset Import" entry — not reported again; Roblox "Cloud Play" (limited device/region trial, not self-serve, Roblox itself says it "may not be released in its current form or at all"); Roblox Atmosphere "StartDistance" fog property (FFlag-only, no stated GA/beta status); "Server Authority: Improvements and What's Next" (networking topic, out of scope); "[Studio Beta] UIBlur" (UI visual effect, not 3D/animation/world-model topic); ByteDance "Seedance 2.6" (Volcano Engine FORCE-conference launch reported 2026-12-16 by trade press and referenced by a model ID on Volcano Engine's product page, but no primary blog post, changelog entry or date confirmed on seed.bytedance.com/volcengine.com); Tencent "Hunyuan 3D Engine" global launch (only primary document found is datelined 2025-11-25/26, outside the 90-day window); miHoYo/HoYoverse (hoyoverse.com news page is client-rendered, no readable article list this session); NetEase (fuxi.163.com's most recent dated items predate September 2026; game.163.com's news list had an encoding issue); Unity 7 (beta) (gamedev.net reports a December 2026 beta target, but unity.com/releases/editor/whats-new shows only a 2026-12-17 Unity 6.7 LTS maintenance release, no Unity 7 beta); Intel XeSS 3 + Valve Proton support (trade press only; Intel's own December 11 WHQL driver notes list no XeSS/Proton changes).

Verification: every NEW and UPDATE item above was checked directly against its listed primary-source URL (github.com/isaac-sim, about.roblox.com, alibabacloud.com) in this session; dates, tiers and quoted claims were taken from the fetched primary page itself, not from trade press. Re-verified announced-only items (Terrain SDF, Improved Navigation, Headless Studio MCP) against their own devforum threads and found no tier change since they were last recorded. The GitHub Releases API lead scan (github_releases.py) returned 0 usable leads — every organization query (google-deepmind, microsoft, facebookresearch, NVIDIA, nv-tlabs, NVlabs, NVIDIA-Omniverse, nvidia-cosmos, apple, Tencent, and the rest of the configured orgs) was refused with HTTP 403, because this session's GitHub access is scoped to a single repository rather than the public API generally; all Part B leads this window came from direct web search and primary-source fetches instead. WebSearch quota was exhausted partway through two of the three sub-agent sessions (Western group, Chinese/Roblox group); remaining verification in those sessions relied on WebFetch against specific or company-internal-search URLs only, which limited further discovery (noted where it affected a specific item above: Seedance 2.6, miHoYo).
