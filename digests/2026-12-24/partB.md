# Part B — Research → Product
Window: last 90 days (2026-09-25 to 2026-12-24). Light check (Thursday; ~10 primary surfaces for the last 7 days — NVIDIA developer blog/GeForce news, Unreal Engine news/forum/Fortnite ecosystem release notes, Unity news, Roblox newsroom/devforum, Adobe blog, Tencent Hunyuan, ByteDance Volcano Engine/Seed, Alibaba Model Studio, Kuaishou Kling, PlayStation Blog). Products: 1 new, 2 updated.

---
## UEFN Markerless Motion Capture (Experimental) — full-body MetaHuman Animator capture in UEFN
- **Company:** Epic Games
- **Status:** Public beta/preview (Experimental) · **Released:** 2026-12-17 · **New**
- **Surface:** Creator/developer tool — UEFN (Unreal Editor for Fortnite) / Fortnite Ecosystem v44.10
- **Primary source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes
- **Underlying research:** no traceable paper
- **Availability:** Available today to any UEFN creator via the built-in MetaHuman Animator capture/animation tools inside the UEFN editor; captures from a single consumer camera (webcam or supported smartphone); no invitation or waitlist, but labeled Experimental.

**What shipped (≤3 sentences):** A markerless motion-capture pipeline built into UEFN that generates body-only animation, or combined face+body animation, from a single-camera performance recording of one actor, without an optical mocap stage. The output works with both native Fortnite characters (for NPCs/cinematics) and MetaHuman characters exported from MetaHuman Creator in Unreal Engine 5. Animation is solved offline for higher fidelity, and all data is processed locally.
**What research it translates (≤3 sentences):** Markerless/monocular human performance (body+face) capture, extending the existing facial-only MetaHuman Animator capture pipeline to full body. Epic's release notes cite no specific paper for this feature.
**Practical significance (≤3 sentences):** Epic states the feature "expands MetaHuman Animator beyond facial capture" to full-body, letting UEFN creators produce NPC and cinematic animation using a webcam or phone instead of a marker suit or dedicated optical-mocap volume, directly inside the UEFN editor.
**Engineering details (≤3 sentences):** Single actor, single camera, with optional simultaneous face capture; animation is solved offline (not real-time) for fidelity, and all processing happens locally; integrated into MetaHuman Animator's existing capture/animation tools in UEFN, with an accompanying "Animation from Mono Video Capture" guide.
**Limitation / caveats (≤3 sentences):** Explicitly labeled Experimental, not production-ready; single actor only per capture; offline/non-real-time solve, so not usable for live performance-driven animation.

---
## Seedance 2.6 (and Seedance 2.6 Flash) · **Update**
- **Company:** ByteDance
- **Status:** GA · **Released:** 2026-12-16 to 2026-12-19 · **Update**
- **Surface:** Cloud API — Volcano Engine / Doubao model catalog
- **Primary source:** https://www.volcengine.com/product/doubao
- **Underlying research:** no traceable paper
- **Availability:** Live, priced models ("Doubao-Seedance-2.6" and "Doubao-Seedance-2.6-flash") on Volcano Engine's Doubao product page; no official seed.bytedance.com blog post for 2.6 found as of this check.

**What shipped (≤3 sentences):** Update since 2026-09-13 (first_seen for the tracked Seedance 2.5 entry): ByteDance's Volcano Engine unveiled Seedance 2.6 (flagship + Flash) at its FORCE conference on 2026-12-16, succeeding the previously tracked Seedance 2.5. As of this check, Volcano Engine's own Doubao model product page lists both variants as live, priced models, corroborating earlier trade-press reports of a 2026-12-19 API rollout.
**What research it translates (≤3 sentences):** Video/reference-guided generation, continuing the Seedance line; no specific paper cited on the Doubao product page for the 2.6 update.
**Practical significance (≤3 sentences):** ByteDance's own catalog page states improved reference/editing/extension performance, aesthetics, and instruction-following versus 2.5, available now to any Volcano Engine customer.
**Engineering details (≤3 sentences):** Flagship and "Flash" (lighter/faster) variants both listed; accessed via the Doubao/Volcano Engine API; no official blog post with further technical detail was located.
**Limitation / caveats (≤3 sentences):** No official seed.bytedance.com research blog post confirms model internals for 2.6 as of this check; claims are read from the vendor's own product/pricing page only.

---
## HappyOyster 1.5 "Adventure" (happyoyster-1.5-adventure) · **Update**
- **Company:** Alibaba (ATH Innovation Business Group)
- **Status:** GA (Open API) · **Released:** 2026-12-22 · **Update**
- **Surface:** Cloud API — Alibaba Cloud Model Studio
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models
- **Underlying research:** no traceable paper
- **Availability:** Live, callable Open API in Beijing and Singapore/international regions; no invitation required.

**What shipped (≤3 sentences):** Update since 2026-11-13 (first_seen for the tracked HappyOyster 1.0 entry): Alibaba Cloud Model Studio's "newly released models" catalog added happyoyster-1.5-adventure as a live, callable world-model Open API, resolving the gap flagged in the prior update ("no Model Studio API/console surface for 1.5 found as of 2026-12-21"). Versus the 1.0 API, the new version adds a choice of 480p or 720p resolution at world creation and new preset interactions (wave, clap, pick up items).
**What research it translates (≤3 sentences):** Interactive world-model generation (scene/character simulation from a prompt), continuing the HappyOyster line; no paper is cited on the Model Studio catalog page.
**Practical significance (≤3 sentences):** Alibaba's own catalog page states the update adds natural-language real-time control of scene/character behavior and raises the maximum session length from 2 to 10 minutes, usable today by any Model Studio customer in the listed regions.
**Engineering details (≤3 sentences):** Accessed as an Open API through Alibaba Cloud Model Studio; available in Beijing and Singapore/international regions; resolution selectable at world-creation time (480p/720p).
**Limitation / caveats (≤3 sentences):** No separate Alibaba research-blog post found describing the model internals; details are read from the Model Studio catalog page only.

### Announced only (not yet usable)
(none newly found this run)

Near-misses: Roblox's acquisition of Customuse (agentic 3D asset creation) and Flowstate (AI eval), announced 2026-12-18 — Customuse's workflows are stated to be coming "soon" to Roblox Studio/Build but are not yet shipped inside a Roblox product surface, so not counted as a Roblox item. A Roblox devforum post referencing a "Luau Asset Creation APIs full release" (activity dated 2026-12-21) could not be independently verified (search and direct fetch did not resolve the specific thread) and is left unlogged. NVIDIA's GeForce News item on AION2 adopting DLSS 4 Multi Frame Generation (dated around 2026-12-24 per the article, though its own dateline reads 2025-12-18) is one more existing game adopting an already-shipped DLSS 4 feature, excluded per the "not an update" rule for single-game feature adoption. Unity 6000.7.1f1 (released 2026-12-17) is a routine patch release with no confirmed material 3D/animation/world-model content.
Verification: every item above was checked directly against its primary page (web-fetch) — UEFN/Fortnite release notes, Volcano Engine's Doubao product page, and Alibaba Cloud Model Studio's release catalog — before being counted as new or updated; near-misses were likewise checked and excluded for the stated reasons.
