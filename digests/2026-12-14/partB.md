# Part B — Research → Product
Window: last 90 days (2026-09-15 to 2026-12-14). Monday full sweep across all tracked companies (Western big tech/publishers; NVIDIA/Sony/Roblox/Unity/Epic; Chinese tech). Products: 5 new, 0 updated.

---
## MetaHuman 5.9 (AI-agent/Python control, SMPL-FN performer skeleton, live multi-user editing)
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-12-10 · **New**
- **Surface:** Studio tool / character-animation pipeline (ships with Unreal Engine 5.9)
- **Primary source:** https://forums.unrealengine.com/t/metahuman-5-9-released/2880278
- **Underlying research:** no traceable paper
- **Availability:** Ships as part of Unreal Engine 5.9 (Epic Games Launcher, GitHub, Linux build); the Markerless Motion Capture plugin is distributed separately via Fab; free to Unreal Engine users under Epic's standard license.

**What shipped (≤3 sentences):** Epic released MetaHuman 5.9 alongside Unreal Engine 5.9 on 2026-12-10. Epic states "every stage of MetaHuman Animator can now be run by an AI agent or a Python script" — footage ingest, processing, calibration, and export — and that MetaHuman Collections/Instances can now be live-edited by a person and an AI agent together, each previewing the other's changes before saving. The Markerless Motion Capture plugin gained a tilt-correction model for camera pitch/roll, and MetaHuman for Maya's Expression Editor got a faster joints-matching model and selective joints matching.

**What research it translates (≤3 sentences):** Epic states the performer skeleton "now uses SMPL-FN," which it says "stays closer to the captured motion and retargets more cleanly." The forum release notes cite no paper, blog post, or arXiv ID for SMPL-FN, the tilt-correction model, or the joints-matching model — no traceable paper.

**Practical significance (≤3 sentences):** Epic states this lets animators or AI agents run the full MetaHuman Animator capture-to-export pipeline without manual GUI steps, and lets Maya riggers retarget to MetaHuman skeletons with less manual joint cleanup. These are Epic's own framing; no independent benchmark or adoption number is given.

**Engineering details (≤3 sentences):** Delivered as part of the Unreal Engine 5.9 full release; AI-agent/Python control works through scripting of MetaHuman Animator and MetaHuman Collections, consistent with UE5.9's broader MCP/Python agent tooling. The Markerless Motion Capture plugin and MetaHuman for Maya ship as separate, Fab-distributed/Maya-side components.

**Limitation / caveats (≤3 sentences):** The forum post does not state whether the AI-agent/Python-automation features, or the updated mocap plugin, are production-ready vs. still beta-labeled, and gives no performance numbers for the new tilt-correction or joints-matching models.

---
## Unity 6.7 LTS (Surface Cache Global Illumination, Native Neural Texture Compression, CoreCLR migration tooling)
- **Company:** Unity
- **Status:** GA (LTS) · **Released:** 2026-12-09 · **New**
- **Surface:** Engine (Unity Editor, Long-Term-Support release)
- **Primary source:** https://unity.com/blog/unity-6.7-lts-is-now-available
- **Underlying research:** no traceable paper
- **Availability:** GA now, free to Unity users as the final release of the Unity 6 family, with two years of LTS support; adds a Steam build profile and XREAL AURA / Meta VR Glasses platform support; positioned as the upgrade path to Unity 7 (expected early 2027).

**What shipped (≤3 sentences):** Unity shipped 6.7 LTS on 2026-12-09, calling it "the last release of the Unity 6 family." It adds Surface Cache Global Illumination — Unity states this brings "dynamic, real-time indirect lighting" "without baking or lightmap UV authoring," scaling "from high-end consoles to mobile" — and Native Neural Texture Compression, which Unity says "uses a trained model to compress textures far beyond traditional formats at near-lossless quality." It also ships a Project Auditor view flagging Mono-dependent code ahead of Unity 7's CoreCLR migration, a public experimental CoreCLR desktop player, and a new Unity CLI for build automation and coding-agent workflows.

**What research it translates (≤3 sentences):** Unity attributes Native Neural Texture Compression to "a trained model" but cites no specific paper, author, or model name, and gives no citation for Surface Cache GI either — no traceable paper from Unity's own sources.

**Practical significance (≤3 sentences):** Unity states Surface Cache GI gives projects dynamic indirect lighting by default with no bake step, targeting console/PC and mobile alike, and that Native Neural Texture Compression cuts runtime memory and download sizes for textures. These are Unity's own stated benefits; no third-party benchmark is cited.

**Engineering details (≤3 sentences):** Ships as Unity Editor 6000.7, with two years of LTS support. Also new: Fast Enter Play Mode on by default for new projects, Native Dictionary serialization editable in the Inspector, and a new Steam build profile.

**Limitation / caveats (≤3 sentences):** Unity gives no numeric figures for Native Neural Texture Compression's memory/size savings and does not state which graphics APIs/hardware it requires or whether it is opt-in. The CoreCLR desktop player is explicitly labeled "public experimental."

---
## Hy3D PolyGen 3.0 (intelligent-topology / retopology model)
- **Company:** Tencent
- **Status:** GA · **Released:** 2026-12-09 · **New**
- **Surface:** Studio tool (Hunyuan 3D Studio) + cloud API (Tencent Cloud TokenHub)
- **Primary source:** https://cloud.tencent.com/act/pro/hy3d
- **Underlying research:** no traceable paper
- **Availability:** Four variants ship together (Image / Flash Image / Mesh / Flash Mesh 3.0); usable now inside Hunyuan 3D Studio or via the Tencent Cloud TokenHub API, with a free trial; no separate price stated for PolyGen 3.0 itself.

**What shipped (≤3 sentences):** Tencent's Hunyuan 3D team released Hy3D PolyGen 3.0, an automated retopology model that turns a 2D image or an existing high-poly mesh into a clean, game-ready low-to-mid-poly mesh, in a flagship tier (~30 seconds per asset, per Tencent) and a "flash" tier (as little as 15 seconds for a low-poly pass).

**What research it translates (≤3 sentences):** No traceable paper. Tencent describes it only as an internal model upgrade — geometric spatial precision raised from 1,024 to 4,096 levels per axis, face cap raised from 20,000 to 60,000 — with no cited technical report.

**Practical significance (≤3 sentences):** Tencent states generated low-poly meshes are automatically split into independently editable components (e.g., separating a vehicle's hull, turret and tracks), and that across five of its own test cases average quad-face share rose from 58.7% to 88.6%. Tencent states PolyGen 3.0 is already wired into its internal production platforms LAP, Miora and WorkRally.

**Engineering details (≤3 sentences):** Image-to-low-poly and mesh-to-low-poly retopology are separate model variants, each with a Flash counterpart. Output is tunable up to 60,000 faces at 4,096³ spatial precision with quad-dominant topology.

**Limitation / caveats (≤3 sentences):** Tencent's product page gives no PolyGen-3.0-specific pricing (only discounted pricing for the separate Hy3D 3.6 generation model).

---
## ERNIE-Wizshot-ME-2.0 (文心一镜微表情大模型 2.0)
- **Company:** Baidu
- **Status:** GA (self-serve API) · **Released:** documentation last updated 2026-12-11 (no separate launch date stated) · **New**
- **Surface:** Cloud API (Baidu Qianfan)
- **Primary source:** https://cloud.baidu.com/doc/qianfan-api/s/zmxea96va
- **Underlying research:** no traceable paper
- **Availability:** Self-serve POST/GET REST endpoints on Qianfan; no stated price, plan tier, or waitlist.

**What shipped (≤3 sentences):** Baidu added ERNIE-Wizshot-ME-2.0 to its Qianfan cloud catalog, alongside the existing ERNIE-Wizshot-ME (first_seen 2026-11-30) and ERNIE-Wizshot-R1. The documented task takes one text description, 1-9 storyboard reference images, and up to 3 reference audio clips (≤30s each), producing a 4-to-16-second clip at 16:9, 9:16, or auto aspect ratio.

**What research it translates (≤3 sentences):** No traceable paper; Baidu's documentation describes only API parameters, with no cited method.

**Practical significance (≤3 sentences):** The original ERNIE-Wizshot-ME takes one reference headshot plus one voice sample for a single talking-head clip. ME-2.0's parameters — multiple storyboard images plus multiple audio clips in one call — extend this toward multi-shot sequences assembled from several references, per Baidu's own parameter list.

**Engineering details (≤3 sentences):** Two REST endpoints (create/query task). Inputs: text prompt up to 7,000 characters; 1-9 storyboard images; up to 3 reference audio clips (wav/mp3, ≤30s); output 4-16s at 16:9/9:16/auto.

**Limitation / caveats (≤3 sentences):** No pricing or explicit GA/beta label is stated; the 2026-12-11 date is the documentation page's own last-edit timestamp, not a confirmed model-launch date.

---
## Kling 4.5 Preview
- **Company:** Kuaishou (Kling)
- **Status:** Public beta/preview · **Released:** 2026-12-14 · **New**
- **Surface:** Consumer app (Kling Creative Studio) + limited API/MCP/CLI access
- **Primary source:** https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access
- **Underlying research:** no traceable paper
- **Availability:** Open to subscribers now on the consumer app; API access limited to select enterprise customers and developers; Kuaishou states a full release is still to come.

**What shipped (≤3 sentences):** Kuaishou shipped Kling 4.5 Preview, an early-access look at its next video-generation model, on 2026-12-14. Subscribers get access now; Kuaishou says a full release follows later.

**What research it translates (≤3 sentences):** No traceable paper; Kuaishou has not published a technical report for Kling 4.5.

**Practical significance (≤3 sentences):** Kuaishou states the preview raises single-generation video length to up to 45 seconds (from 30s on Kling 4.0) and prompt length to 16,000 tokens (from 8,000), and claims improved handling of fast/large-scale motion and complex camera moves — company claims, not independently verified. A new Draft Mode offers a lower-cost 480p pass before a 1080p final render.

**Engineering details (≤3 sentences):** Adds an API-only Precision Mode for enterprise users supplying a defined script/storyboard, 18 newly supported languages, and two-channel stereo audio for dialogue/music/sound effects.

**Limitation / caveats (≤3 sentences):** No specific price is given beyond calling Draft Mode "lower-cost"; API access is limited to "select" customers; not yet reflected in Kling's public API changelog, which still lists Kling 4.0 as newest.

### Announced only (not yet usable)
- Roblox Terrain — Signed Distance Fields, Virtual Texturing & Projected Decals · Roblox · 2026-12-02 · https://devforum.roblox.com/t/create-expansive-immersive-worlds-signed-distance-fields-virtual-texturing-and-projected-decals/5012799 (invite-gated Early Access Program; place files cannot be opened/played outside the program)

Near-misses: 33 leads checked and excluded across the three sweep groups. Notable: Qualcomm "MindSand AI Behavior Engine" (Starship Troopers: Extermination) — Qualcomm's own post calls it "an experimental collaboration and technology demonstration only," and the engine was released open-source (Part A territory, not Part B). Unity Spark closed beta — appears globally accessible with only age/region gating (arguably a tier change) but its 2026-12-01–03 launch falls outside this week's update window and conflicts with earlier "invite-only" framing; flagged for next sweep. Tencent's SIGGRAPH Asia 2026 showing (MagicLomix 3DGS engine, MagicDawn Arm GI claims, Motus Rigging V3.0/Video MoCap V2.0) — trade-press only, no Tencent primary source confirming availability. ByteDance Seedance 3.0 — still no official Volcano Engine/Seed announcement despite trade-press speculation tied to the Dec 16-18 FORCE event; excluded as unofficial. NVIDIA DLSS 5 in additional titles (Atomic Heart: The CUBE, Assetto Corsa EVO) — excluded as "one more game adopting an existing feature," not a material update. All previously-reported entries with first_seen inside the 90-day window were re-checked on their primary pages this week (Gemini Enterprise Live Avatar, Genie 4, Hologram, RealityKit Gaussian Splatting, Adobe Substance 3D/Firefly Design, Adreno Neural Fusion, EA Markerless Motion Capture, NVIDIA Cosmos/Isaac Sim/Omniverse Kit, Sony mocopi, PlayStation Blog items, Alibaba Model Studio entries, Kuaishou Kling API changelog) with no material change found.
Verification: every new and announced-only item above was checked against its own primary-source URL for release date, releasing company, on-topic fit, and status tier; research-paper linkage came back "no traceable paper" for all five after checking each primary page's own citations. One sub-agent (Chinese-tech group) reported its session WebSearch quota was exhausted partway through and relied on WebFetch against known URLs for the remainder — a possible coverage gap for further miHoYo/NetEase/PICO items this week.
