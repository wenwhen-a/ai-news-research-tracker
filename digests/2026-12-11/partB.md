# Part B — Research → Product
Window: last 90 days (2026-09-12 to 2026-12-11). Daily light check (non-Monday; 10 primary surfaces) for items dated 2026-12-04 to 2026-12-11. Products: 2 new, 1 updated.

---
## NVIDIA Reflex 2 with Frame Warp (shipped in THE FINALS)
- **Company:** NVIDIA
- **Status:** GA · **Released:** 2026-12-09 · **New**
- **Surface:** GeForce news / shipped game (Embark Studios' THE FINALS)
- **Primary source:** https://www.nvidia.com/en-us/geforce/news/reflex-2-frame-warp-available-now-in-the-finals/
- **Underlying research:** no traceable paper — Frame Warp is a shipped extension of NVIDIA's Reflex low-latency line (camera-space frame reprojection/extrapolation) that NVIDIA had previously described only as a research/demo concept.
- **Availability:** Available now in Embark Studios' THE FINALS on GeForce RTX GPUs and RTX Spark, requiring the matching game update. NVIDIA states a Reflex 2 SDK will follow so other developers can add Frame Warp to their own multiplayer titles.

**What shipped (≤3 sentences):** NVIDIA states it has "released NVIDIA Reflex 2 with Frame Warp for Embark Studios' THE FINALS," the first shipped game to carry Frame Warp, which NVIDIA's own article previously described only as a research concept. Frame Warp re-projects the last rendered frame to a newer camera position using the latest input and fills the resulting gaps with a predictive algorithm, reducing camera-rotation latency; combined with Reflex Low Latency, NVIDIA claims up to 74% PC latency reduction in THE FINALS.
**What research it translates (≤3 sentences):** Real-time rendering latency reduction via camera-space frame reprojection/warping, a technique conceptually related to VR asynchronous reprojection/space-warp, adapted for flat-panel competitive multiplayer rendering.
**Practical significance (≤3 sentences):** NVIDIA's own 4K/RTX 5070 benchmark shows latency falling from 50ms (no Reflex) to 26ms (Low Latency) to 13ms (Frame Warp) — the first real-world, shipped validation of the Frame Warp concept, with an SDK promised next so other studios can adopt it.
**Engineering details (≤3 sentences):** Frame Warp only corrects camera-rotation latency, not mouse-click/fire latency, and NVIDIA states Reflex 2 is not compatible with DLSS Frame Generation. Requires GeForce RTX GPUs or RTX Spark and the game's own Reflex 2 integration.
**Limitation / caveats (≤3 sentences):** Single-game launch so far with no SDK yet for third-party studios; does not address click-input latency; incompatible with DLSS Frame Generation.

---
## Roblox Character Controller Library — Grab, Throw, and Use Objects
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta) · **Released:** 2026-12-10 · **New**
- **Surface:** engine / studio tool (Roblox Studio, Character Controller Library)
- **Primary source:** https://devforum.roblox.com/t/studio-beta-grab-throw-and-use-objects-with-the-character-controller-library/5026502
- **Underlying research:** no traceable paper — builds on Roblox's existing Character Controller Library (CCL) and Custom Abilities Studio Beta.
- **Availability:** Opt-in now via Studio > File > Beta Features ("AvatarAbilities Character Controller Library"); object-interaction abilities currently work only with R15 avatars and require AuthorityMode = Server.

**What shipped (≤3 sentences):** Roblox added four new default CCL abilities — Grab and Hold, Aim and Throw, Orient and Position, and Trigger — letting avatars pick up, hold, aim, throw, and use tagged "Holdable" objects, plus action-slot overflow handling and a Controls HUD. Roblox's post states this "builds on the CCL and the Custom Abilities Studio Beta," extending its existing avatar-ability system rather than replacing it.
**What research it translates (≤3 sentences):** Procedural/physics-driven character interaction animation (object grasping, one- vs. two-handed holds via PrimaryGrip/SecondaryGrip, aim-and-throw poses) generalized into a reusable engine-level ability system.
**Practical significance (≤3 sentences):** Gives Roblox creators a built-in, no-custom-code system for physical object interaction and throwing mechanics — a common but previously hand-rolled gameplay/animation feature — directly in the engine's character controller.
**Engineering details (≤3 sentences):** Grab/hold depends on whether an object defines a PrimaryGrip alone (one-handed) or also a SecondaryGrip (two-handed); Orient and Position currently works only on R15 avatars, not R6; object interaction requires AuthorityMode = Server (not Automatic).
**Limitation / caveats (≤3 sentences):** Beta-only; co-op holds can break; gamepad aiming is reported as imprecise; R6 avatars unsupported for Orient and Position.

---
## Alibaba Wan 3.0 — wan3.0-video-prime variant and Singapore/international availability
- **Company:** Alibaba
- **Status:** GA · **Released:** 2026-12-07 · **Update**
- **Surface:** Cloud & API (Alibaba Cloud Model Studio)
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models
- **Underlying research:** likely builds on Alibaba's open Wan video-generation model line (arXiv:2503.20314, "Wan: Open and Advanced Large-Scale Video Generative Models"); no distinct Wan 3.0 paper confirmed.
- **Availability:** Alibaba Cloud Model Studio API, Beijing (China) and Singapore (international) regions.

**What shipped (≤3 sentences):** Update since 2026-09-21: Alibaba Cloud Model Studio added a faster "wan3.0-video-prime" variant of the already-GA Wan 3.0 video model (same capability set as wan3.0-video, up to 30-second multimodal reference-to-video) and, per its own release log dated 2026-12-07, confirmed standard and prime availability in the Singapore (international) Model Studio region alongside the existing Beijing listing.
**What research it translates (≤3 sentences):** World-model-adjacent large-scale video generation (multimodal text/image/video/audio-conditioned video synthesis), now offered in a lower-latency inference variant.
**Practical significance (≤3 sentences):** Extends Wan 3.0's commercial reach to international (non-China) Model Studio customers and adds a speed-tier option, relevant to studios wanting faster iteration on video-generation-based prototyping.
**Engineering details (≤3 sentences):** wan3.0-video-prime matches wan3.0-video's capability set (text-to-video, image-to-video, reference-to-video) at faster task completion; both support up to 30-second output per Alibaba's documentation.
**Limitation / caveats (≤3 sentences):** Moderate-confidence finding: this is a documentation-changelog entry rather than a dedicated press announcement, so the practical magnitude of the Singapore-region expansion is not independently confirmed beyond Alibaba's own release log.

### Announced only (not yet usable)
- none found this check

Near-misses: NVIDIA "MockOptix" OptiX dev-testing tool (2026-12-10, too dev-infra-focused, not a shipped product); Atomic Heart: The CUBE adding DLSS 5 (2026-12-10, excluded — one more game adopting an already-tracked feature); three Roblox devforum items (Terrain SDF/Virtual Texturing, AnimatedImage tier change, Web Play public beta) whose original posts fell just outside the window (Dec 1–2) despite later in-window edits; Roblox "Cloud Play" cloud-streaming infrastructure (doesn't squarely fit the four tracked topics); Roblox Atmosphere Fog tuning and a Roblox 2D-feedback survey post (both too minor/not shipped features).
Verification: all ten primary surfaces were checked directly (official blog/newsroom/release-notes/devforum pages via web search and page fetch); two surfaces (Unreal Engine's own site, bot-blocked HTTP 403; Tencent Hunyuan and ByteDance Seed's JS-rendered pages, returned empty via fetch) could not be positively confirmed or ruled out and are flagged above as unverified rather than confirmed-empty. No item was accepted on trade-press coverage alone — both new products and the one update were verified against their own primary pages.
