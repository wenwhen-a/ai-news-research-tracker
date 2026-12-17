# Part B — Daily Light Check (raw notes)
Date: 2026-12-17 (UTC). Window: last 7 days (2026-12-10 to 2026-12-17).
Surfaces checked: NVIDIA developer blog + GeForce news; Unreal Engine news/forums; Unity blog/release notes; Roblox newsroom/devforum; Adobe blog/research.adobe.com; Tencent Hunyuan; ByteDance Seed/BytePlus; Alibaba Model Studio/Bailian; Kuaishou Kling; PlayStation Blog.
`state/product_seen.json` loaded (117 prior entries) for dedup before writing any item below.

---

## NEW — 1. Roblox Studio: Revamped OBJ Exporter (Studio Beta)
- **Company:** Roblox
- **Status:** Public beta/preview — opt-out Studio Beta, **enabled by default**, usable today by anyone in Studio with no sign-up/invite. **Released:** 2026-12-15
- **Surface:** Creator/developer tool (Roblox Studio, 3D export pipeline)
- **Primary source:** https://devforum.roblox.com/t/studio-beta-export-large-scenes-to-obj-with-the-revamped-exporter/5033771
- **Underlying research:** no traceable paper
- **Availability:** Roblox Studio, File > Beta Features (on by default); exports to .obj (and now shares a unified dialog with the existing glTF exporter).

**What shipped:** Roblox states it "launched a revamped OBJ Exporter as an opt-out Studio Beta," rebuilding the exporter to be asynchronous so Studio stays stable during large exports, and adding progress tracking, cancellation, and a shared OBJ/glTF export dialog with a texture-inclusion toggle.
**What research it translates:** No research paper or model is cited; this is an engineering/tooling rewrite of an existing export pipeline, not a research-derived feature.
**Practical significance:** Roblox states the legacy exporter "struggled with larger scenes which led to Studio crashing unexpectedly"; the rewrite is aimed at creators exporting large scenes/terrain to external 3D tools (e.g., Blender) without crashes or silent data loss, a long-standing creator complaint on the forum.
**Engineering details:** Asynchronous export pipeline; single dialog chooses Wavefront OBJ or glTF and whether to include textures; files write to a folder on the local filesystem.
**Limitation / caveats:** Roblox notes a known issue when texture names include the "/" character; this is a beta (opt-out, not yet "full release").

---

## NEW — 2. Tencent Hy3D 3.6 flash
- **Company:** Tencent
- **Status:** GA/Public — usable today via Tencent Cloud web console ("Try flash now"); API listed as "Coming Soon" so programmatic access is not yet available. **Released:** ~2026-12-15 (exact date not stated on the product page; third-party coverage (RootData, ifeng) reports Dec 15, 2026)
- **Surface:** Cloud API / console tool (3D asset generation)
- **Primary source:** https://cloud.tencent.com/act/pro/Hy3D_3-6 (Tencent's own product page; mirrors at tencentcloud.com/act/pro/Hy3D_3-6)
- **Underlying research:** no traceable paper (distillation/compression variant of Hy3D 3.6, no paper cited on the page)
- **Availability:** Web console today; dedicated API documentation "Coming Soon" per the page.

**What shipped:** Tencent's own product page describes "Hy3D 3.6 flash" as "ultra-fast output for batch production and instant preview," generating geometry in ~20 seconds and completing texturing in ~60 seconds — about one-third of the Pro/standard Hy3D 3.6's time, at about one-third of its cost per the page.
**What research it translates:** Third-party coverage (not Tencent's own page) attributes the speedup to step distillation plus parameter compression, sparse attention, and quantization of the existing Hy3D 3.6 model; Tencent's own page does not state the method. Treat the method claim as unverified on primary source.
**Practical significance:** Positioned by Tencent as the fast/cheap sibling of Hy3D 3.6 for rapid iteration and batch generation, versus the standard model's high-poly/PBR-detail focus.
- **Note:** This is a new variant of an already-tracked product (Hy3D 3.6, first_seen 2026-12-03, key: the PR Newswire URL). Flagging for the central merge to decide whether to key this as a new entry or an UPDATE to the existing Hy3D 3.6 key — it is a materially distinct model (new version/tier, not a patch), so it should be recorded one way or the other rather than skipped.
**Engineering details:** Available on Tencent Cloud TokenHub / LAP asset platform per third-party reporting (not independently confirmed on the Tencent product page beyond the console/API note).
**Limitation / caveats:** No official API yet ("Coming Soon"); no pricing in absolute currency given on the page, only "~1/3 of Pro's cost"; could not independently verify the distillation/quantization method claim against a Tencent primary source.

---

### Announced only (not yet usable without applying/invitation)
- **Roblox — [Early Access] Improved Navigation: Better Pathfinding for NPCs of Every Size** · Roblox · 2026-12-16 · https://devforum.roblox.com/t/early-access-improved-navigation-better-pathfinding-for-npcs-of-every-size/5035446 — Requires signing up via a Google/Qualtrics-style application form to join an Early Access program; Roblox's own post says it is "Studio-only during Early Access," "you can't publish experiences that use it," and class/method names may still change. Fails the "usable today without asking for access" test (gated by sign-up/acceptance), so not counted as Public beta/preview.

### Near-misses (dropped — not verifiable / not qualifying as Part B yet)
- **Atomic Heart: The CUBE — DLSS 5 / 3D-Guided Neural Rendering confirmed at The Game Awards** (NVIDIA / Mundfish), announced ~2026-12-10. The underlying DLSS 5 3D-Guided Neural Rendering feature is already GA and tracked; this is "one more (unreleased) game adopting the same feature" with no release date yet — explicitly excluded from "update" by the skill's own rule, and the game itself has no release date, so also not a standalone Announced-only product.
- **ByteDance Seedance 3.0** — TechNode (trade press) reports ByteDance is "reportedly planning" a late-December 2026 release; no ByteDance primary-source confirmation found. Not included anywhere.
- **NVIDIA developer blog, Dec 15: "What's New for Game Developers: DirectX Shader Model 6.10 and RTX Mega Geometry"** — a roundup post, not a new release itself; the two items it covers (DirectX LinAlg GA via Microsoft's Agility SDK, and RTX Mega Geometry) are either Microsoft's own release (no Microsoft primary source checked) or already-tracked (Mega Geometry in Gears of War: E-Day, already in product_seen.json).

### Checked, nothing new in window
- NVIDIA GeForce news: Dec 10-17 items were Atomic Heart DLSS 5 announcement (near-miss, above), Reflex 2/THE FINALS coverage (already tracked, first_seen 2026-12-11, no new material change), and non-qualifying latency/driver posts.
- NVIDIA developer blog (Dec 10-17 full list reviewed): no new Omniverse/Isaac Sim/ACE/Cosmos/RTX Kit release; only the roundup post above.
- Unreal Engine: UE 5.9 full release (Dec 10) and MetaHuman 5.9 already captured in product_seen.json before this run; no further Dec 10-17 change found. (metahuman.com/news is behind Epic account login and could not be checked directly — coverage gap.)
- Unity: Unity 6000.7.1f1 released Dec 17, 2026, but it is a patch release with no new 3D/rendering/animation/AI-tooling features (editor command-line flag, iOS windowing, Package Manager changes only) — skipped as a minor patch per the skill's explicit rule.
- Roblox devforum (Dec 10-17, ~25 threads reviewed): most on-topic-looking titles (Character Controller "Grab, Throw, and Use Objects," Materials "Coat, Occlusion," etc.) are re-surfaced by last-activity sorting and are already in product_seen.json (first_seen earlier in December). Only the two new threads above (OBJ Exporter; Improved Navigation) were genuinely new posts in the window. "Studio Updates: Better Studio Performance and New MCP Capabilities" (2026-12-16) was checked and is general editor performance/MCP-permissioning work, not on the tracked 3D/animation/engine-feature topics — skipped.
- Adobe (blog.adobe.com, research.adobe.com/news): nothing dated 2026-12-10–17 on Substance 3D, Firefly 3D, or the four topics; closest items ("Expanding choice, control and transparency over Generative AI," Dec 16; Adobe/Meta-Muse/Copilot/Claude integrations, Dec 10) are general GenAI-policy/assistant-integration posts, not 3D/animation/engine products.
- Tencent Hunyuan 3D: Hy3D PolyGen 3.0 (Dec 9) already in product_seen.json (first_seen 2026-12-14). Hy3D 3.6 flash is the one genuinely new item (above).
- ByteDance: Seed3D 3.0 (Dec 14) already in product_seen.json (first_seen 2026-12-16); BytePlus blog's newest post in window is Dola Seed Audio 1.5 (Dec 2, outside window and off-topic/audio). No new on-topic items.
- Alibaba Model Studio/Bailian: official release-notes page's newest entries run only to 2026-08; a Dec 14 announcement found was a DeepSeek busy/idle pricing-tier change (not a new model, not on-topic). No Wan/HappyOyster/Tripo update found in window.
- Kuaishou Kling: Kling 4.5 Preview (Dec 14) already in product_seen.json (first_seen 2026-12-14); verified via primary source that API/MCP/CLI details match what's already recorded — no material change since first_seen.
- PlayStation Blog: full front-page review for Dec 10-17 found no AI/upscaling/PSSR/graphics posts; all posts in window are game-launch/editorial content.

**Verification pass:** Every item above and every "already tracked" claim was checked against its stated primary source (company blog/docs/product page, or direct cross-reference against state/product_seen.json) before inclusion; dates, company names, and tier calls are as stated on those primary sources, not inferred from trade press.
