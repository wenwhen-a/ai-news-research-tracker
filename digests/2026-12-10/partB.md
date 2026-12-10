# Part B — Research → Product
Window: last 90 days (2026-09-11 to 2026-12-10). Daily light check (non-Monday; 10 primary surfaces). Products: 1 new, 1 updated.

---
## HappyWan (video generation model, standard + prime variants)
- **Company:** Alibaba (ATH Innovation Business Group / Model Studio) — flagged borderline: general video generation, not itself 3D, a world model, character animation, or an engine feature; adjacent to Alibaba's already-tracked Wan 3.0 and HappyOyster (world model) lines
- **Status:** GA · **Released:** 2026-12-07 · **New**
- **Surface:** Cloud & API (Alibaba Cloud Model Studio)
- **Primary source:** https://www.alibabacloud.com/help/en/model-studio/happywan
- **Underlying research:** no traceable paper (no arXiv paper or technical report found; third-party reporting, unconfirmed by Alibaba, says the model merges the Wan and HappyHorse/ATH teams)
- **Availability:** Self-serve via Alibaba Cloud Model Studio API, listed 2026-12-07, page last updated 2026-12-08. Regions: China (Beijing), Singapore (International scope), Japan (Tokyo), Germany (Frankfurt), US (Virginia), Hong Kong (Global scope). No waitlist or invite marker. Two model IDs: happywan (standard) and happywan-prime (faster).

**What shipped (≤3 sentences):** Alibaba Cloud Model Studio added HappyWan, described on its official page as "an all-in-one reference video generation model (standard version)" supporting text-to-video, image-to-video (first frame, last frame, or first+last frames), reference-to-video, and video extension, with output at 480P/720P/1080P and videos up to 45 seconds.

**What research it translates (≤3 sentences):** No traceable paper. Alibaba Cloud positions it as the "next-generation video model" from ATH, the group behind the already-tracked HappyOyster world model; unconfirmed third-party coverage says it merges the Wan and HappyHorse model teams.

**Practical significance (≤3 sentences):** Developers can call the model via the Model Studio API at official per-second list prices (480P $0.041256, 720P $0.082513, 1080P $0.165025 in most regions; Singapore $0.05/$0.10/$0.20) to generate up to 45-second single-pass videos from text, image, or reference inputs plus extension — longer than Alibaba's existing Wan 3.0 (30 seconds).

**Engineering details (≤3 sentences):** Two model IDs: happywan (standard) and happywan-prime (faster, same capabilities). Inputs: text, image, video, audio; output: video only. Explicitly unsupported per the official page: prompt rewriting, Playground, function calling, structured output, web search, batch inference, fine-tuning.

**Limitation / caveats (≤3 sentences):** Alibaba's own page is a pricing/catalog entry with no dedicated launch blog post; product framing beyond that page comes from leads-only coverage (Cryptopolitan, OrcaRouter, WaveSpeed), not Alibaba itself. Topic fit for this tracker (3D / world models / character animation / engines) is borderline since this is general video generation.

---
## RDC 2026 roadmap — "New Default Movement" ships early as High-Fidelity Motion (Studio Beta)
- **Company:** Roblox
- **Status:** Public beta/preview for this item (bundle overall remains Announced only) · **Released:** 2026-12-08 · **Update**
- **Surface:** Roblox Studio / Engine (avatar movement system)
- **Primary source:** https://devforum.roblox.com/t/studio-beta-high-fidelity-motion-leveling-up-roblox-character-movement/5023799
- **Underlying research:** no traceable paper (motion matching and root motion are established commercial game-animation techniques; Roblox cites no specific paper)
- **Availability:** Studio Beta, opt-in via File > Beta Features > "AvatarAbilities Character Controller Library" (requires Studio restart), then enabled per-place via Avatar Settings > Movement > Motion System > High-Fidelity. Not yet publishable to live games during the beta; a demo obstacle course is playable on Mac/PC via the Roblox app or Studio using the Advanced Rig avatar "Manni."

**What shipped (≤3 sentences):** Update since 2026-09-19: Roblox shipped High-Fidelity Motion as a Studio Beta, implementing the RDC 2026 roadmap's "New Default Movement" item — a new default character-movement system combining Motion Matching (searches 150+ animation clips every frame for the best match to pose/velocity/trajectory/input) and Root Motion (animation-driven displacement blended with physics), covering walking/running/sprinting, crouching, camera-locked strafing, directional jumps, and breathing idle variation.

**What research it translates (≤3 sentences):** Applies motion matching and root motion, techniques already used in commercial AAA game animation; Roblox's announcement does not describe this as AI or cite a research paper.

**Practical significance (≤3 sentences):** Lets creators opt existing or new experiences into more realistic default locomotion without hand-building a custom movement controller. Roblox states it will eventually become the default for new templates, but existing published games are unaffected unless a developer opts in, and it cannot yet be published to live games during the beta.

**Engineering details (≤3 sentences):** Runs on Roblox's Animation Graph system (all CCL/Classic Movement animation now routes through Animation Graphs instead of the legacy Animate script); requires enabling Workspace.UseFixedSimulation above 60 FPS as a temporary workaround; supports both Automatic and Server AuthorityMode.

**Limitation / caveats (≤3 sentences):** Studio Beta only (not publishable to live games); no climbing or swimming; custom/player-equipped animation overrides are not applied; landing animations cannot be interrupted and can look wrong on rapid direction changes; knockdown animations incomplete; strafing hard-coded to the Z key as a temporary stand-in; setting does not reliably persist in Team Create/Team Test; not suited to precision platformers per Roblox's own caveat. The bundle's other two roadmap items (NPC Dynamic Behavior, Silhouette-preserving Layered Clothing) remain unshipped/Announced only.

### Announced only (not yet usable)
(none this check)

Near-misses: 7 — Roblox AnimatedImage (posted one day before window, weak topic fit), Roblox Terrain SDF/Virtual-Texturing/Decals Early Access (still invite-gated, only roster expanded, no tier change), Roblox Avatar Joint Upgrade notice (enforcement-deadline reminder for an already-shipped feature), Unreal Engine 5.9 Preview 2 (already tracked, no new material change found in window), Epic Developer Assistant forum thread (stale UE5.6 thread, reply bump only), Unity 6.7 LTS (still beta/"coming soon" per Unity's own docs, GA date unconfirmed), Tencent Hy3D 3.6 (released 2026-11-30, 3 days before the 7-day light-check window).
Verification: all primary-source URLs and dates double-checked against official pages (Alibaba Cloud Model Studio, Roblox devforum) before inclusion; no claim beyond what each source states.
