# Part B — Research → Product
Window: last 90 days (2026-09-29 to 2026-12-28). Weekly full sweep (Monday). Products: 6 new, 2 updated.

---
## XYN Spatial Scan Editor (Lab) & Spatial Virtual Videographer (Lab)
- **Company:** Sony (XYN brand, Sony Electronics)
- **Status:** Public beta/preview (labeled "Lab") · **Released:** 2026-12-28 · **New**
- **Surface:** Studio tool (web apps) for 3D/virtual-production pipelines
- **Primary source:** https://xyn.sony.net/en/news/new-lab-apps-released-spatial-scan-editor-and-spatial-virtual-videographer
- **Underlying research:** "no traceable paper" (no model name or citation given beyond "AI-generated camera work")
- **Availability:** Web browser, sign-in via XYN Account; object-selection tooling requires scans generated with XYN Spatial Scan's "Venus FE" or "Venus H FE (Beta)" modes. No price disclosed.

**What shipped (≤3 sentences):** Two new browser-based Lab tools for working with Gaussian Splat captures (.ply/.splat/.ksplat/.sog/.spz): Spatial Scan Editor lets users level a scene, delete/duplicate elements, set real-world scale, and fill holes; Spatial Virtual Videographer turns a Gaussian Splat scene into video, with camera moves either AI-generated, hand-drawn as a path, or chosen from a template, exporting MP4 and USD camera data.
**What research it translates (≤3 sentences):** Not disclosed; Sony names no model or paper for either the splat-editing operations or the AI camera-path generation.
**Practical significance (≤3 sentences):** Sony frames the Videographer tool as usable for previsualization — letting a virtual-production or game-cinematics team turn a captured 3D scene directly into a rough camera-blocked video without manual keyframing, while the Editor cleans up capture artifacts before that use. Both shipped the same day as this sweep, so real-world adoption evidence does not yet exist.
**Engineering details (≤3 sentences):** Fully web/browser-based against XYN's cloud backend; outputs for the Videographer include both a rendered MP4 and a USD camera track for re-use in other 3D tools.
**Limitation / caveats (≤3 sentences):** Explicitly unstable "Lab" status — Sony states features may change or be discontinued without notice and are not individually supported; object-level editing depends on scans captured with a specific (and itself beta) Venus FE mode, narrowing who can use the full feature set today.

---
## Seedance 2.6 (flagship + Flash)
- **Company:** ByteDance (Volcano Engine / Doubao)
- **Status:** GA · **Released:** 2026-12-16 · **New**
- **Surface:** Volcano Engine / Doubao model catalog (video generation), CapCut (consumer rollout)
- **Primary source:** https://www.volcengine.com/product/doubao (lists "Doubao-Seedance-2.6" and "Doubao-Seedance-2.6-flash" alongside 2.5/2.0 as live catalog entries, no waitlist language)
- **Underlying research:** No arXiv report found for 2.6 specifically; predecessor architecture documented in arXiv:2604.14148, "Seedance 2.0: Advancing Video Generation for World Complexity" (Team Seedance, submitted 2026-04-15)
- **Availability:** Listed on Volcano Engine's official Doubao model page as flagship and Flash variants; trade press (TechNode, Pandaily, WaveSpeedAI) reported the API as "not yet callable" and CapCut listing it "coming soon" at the Dec 16 unveiling, but the official catalog page (fetched 2026-12-28) now shows both live without an invite/waitlist marker.

**What shipped (≤3 sentences):** ByteDance's Volcano Engine unveiled Seedance 2.6 and a faster Seedance 2.6 Flash variant at its FORCE 2026 conference in Shanghai on Dec 16, improving video editing and extension over Seedance 2.5. Per third-party benchmark trackers (Artificial Analysis), 2.6 ranks second in image-to-video and third in text-to-video/video-editing categories. Reported specs (unconfirmed by ByteDance directly): 4–30 second clips, up to 4K for the flagship, 720p/1080p for Flash.
**What research it translates (≤3 sentences):** No 2.6-specific paper is published yet; the model line's prior technical report (Seedance 2.0, arXiv:2604.14148) describes a unified text/image/audio-to-video architecture aimed at "world complexity" — multi-shot consistency and physically plausible motion — which 2.6 is a direct iteration of per company statements.
**Practical significance (≤3 sentences):** Developers and Volcano Engine/BytePlus customers get a materially stronger video model in the same API family as 2.5, with CapCut as the first consumer surface; this replaces 2.5 as ByteDance's flagship commercial video-generation offering.
**Engineering details (≤3 sentences):** Two SKUs (flagship, Flash) mirror the 2.0/2.5 pattern of a full-quality and a cost/latency-optimized tier; company-run blind Elo comparisons against 2.5 reportedly covered six categories (editing, extension, creativity, etc.), per trade coverage of the FORCE keynote — not an official benchmark page.
**Limitation / caveats (≤3 sentences):** No official ByteDance blog post for 2.6 was locatable (only the Seedance 2.0/2.5 posts exist on seed.bytedance.com); exact pricing, max duration, and resolution ceilings are only confirmed via the live catalog listing, not a dedicated announcement page, so treat granular specs as provisional. Seedance 3.0 was teased as "coming soon" at the same event with no date.

---
## AMD FSR Upscaling plugin for Unity (v1.0.0)
- **Company:** AMD (borderline — tracked list includes AMD/GPUOpen by exception)
- **Status:** GA · **Released:** 2026-12-15 · **New**
- **Surface:** GPUOpen developer tools / Unity Asset integration (open-source plugin)
- **Primary source:** https://gpuopen.com/learn/unity-fsr/
- **Underlying research:** no traceable paper (AMD has not published an arXiv/technical paper for the FSR 4 ML upscaler; GPUOpen describes it only as trained on AMD Instinct GPUs on proprietary game data)
- **Availability:** Open source, MIT license, source on GitHub (GPUOpen-LibrariesAndSDKs/AMD-FSR-Unity). Targets Unity 2022 LTS (2022.3) with modified HDRP or URP 14.0.12 packages; Unity 6 LTS support "planned for a later update." Built-in Render Pipeline not supported.

**What shipped (≤3 sentences):** AMD released the first official FSR plugin for Unity, bundling the ML-based FSR Upscaling 4.1.2 (DX12/Vulkan, RDNA 2/3/4 + select Ryzen AI iGPUs), the analytical FSR 3.1.6 fallback for RX 500-series-and-up GPUs from any vendor, and an FSR 2.2.1 DirectX 11 path. It is upscaling-only — no frame generation is included in this release. Five quality presets ship: Native AA, Quality, Balanced (default), Performance, and Ultra Performance.
**What research it translates (≤3 sentences):** The plugin packages AMD's existing FSR Upscaling 4 ML model (already shipped as "Redstone" in the FSR SDK and the Unreal Engine plugin) for a new engine target rather than introducing a new algorithm. No paper accompanies the release; GPUOpen's documentation describes training and architecture only at a high level.
**Practical significance (≤3 sentences):** Unity developers previously had no first-party AMD upscaler and relied on third-party Asset Store ports of FSR 2/3; this gives Unity studios the same ML-based upscaler already available to Unreal Engine titles, with broad AMD hardware support down to RDNA 2 and non-AMD GPUs via the FSR 3/2 fallbacks. It is free and open source, so any Unity team can integrate it today without a licensing step.
**Engineering details (≤3 sentences):** The release ships as modified copies of Unity's own HDRP/URP packages (version-pinned to 14.0.12), meaning each future plugin release will be tied to a specific Unity render-pipeline package version. Building requires a native C++ toolchain (CMake + MSVC) plus the Vulkan SDK even for a Unity-only workflow, which is a heavier setup step than importing a typical Unity package.
**Limitation / caveats (≤3 sentences):** No frame generation yet, no Unity 6 LTS support at launch (promised later), and no support for Unity's Built-in Render Pipeline — all significant gaps versus AMD's Unreal Engine plugin and versus Unity's existing DLSS/XeSS integrations.

---
## Autodesk Maya 2027.3 — Autodesk Assistant "Do work for me" (Maya MCP server tools, Tech Preview)
- **Company:** Autodesk (borderline — keep and flag per sources list)
- **Status:** Public beta/preview (Tech Preview, opt-in, off by default) · **Released:** ~2026-11-20 (exact day not stated by Autodesk's own help page) · **New**
- **Surface:** Maya 2027.3 in-app AI assistant / Model Context Protocol (MCP) server
- **Primary source:** https://help.autodesk.com/cloudhelp/2027/ENU/Maya-Assistant/files/MAYA_ASSISTANT.html
- **Underlying research:** no traceable paper (wraps third-party LLM clients via MCP; Autodesk cites no internal model or paper)
- **Availability:** Included with Maya 2027.3 and later (and Maya Creative 2027.3) for existing subscribers; no separate purchase mentioned. Requires a Maya restart to enable Level 3; admins can lock/disable the feature.

**What shipped (≤3 sentences):** Autodesk Assistant gained a third, read-write access level in Maya 2027.3: "Do work for me," which plans a task, shows the MEL/Python script it intends to run, and executes it after user approval, powered by new "Maya MCP server tools" (Tech Preview, off by default). Third-party reporting (CG Channel, digitalproduction.com) says external MCP clients such as Claude or Cursor can also connect.
**What research it translates (≤3 sentences):** An engineering/product integration of the Model Context Protocol (an open agent-tooling standard) into Maya's scripting layer, not a result from an Autodesk research paper; Autodesk's documentation cites no model or research source, being client-agnostic.
**Practical significance (≤3 sentences):** For the first time, any Maya 2027.3 subscriber can opt into having an AI agent directly edit a Maya scene (fixing textures, modifying rigs, etc.) via approved script execution, rather than only querying documentation. Because it is tech preview and opt-in, no customer is forced into it, but it is usable today by any subscriber without a waitlist.
**Engineering details (≤3 sentences):** Enabling Level 3 requires turning on "Maya MCP server tools," selecting "Read-write" tool capability, and restarting Maya; Maya blocks certain MEL/Python functions as a non-configurable safety floor, auto-checks in with the user after 10 consecutive tool steps, and hard-stops at 25 steps.
**Limitation / caveats (≤3 sentences):** Autodesk's own help page does not state the exact release date — that detail comes from third-party coverage and should be treated as corroborating, not primary. No pricing/licensing detail is given beyond "special terms" (unspecified).

---
## XYN Motion Studio (Web) Lab — text/pose/trajectory-driven motion generation
- **Company:** Sony (XYN brand, Sony Electronics)
- **Status:** Public beta/preview (labeled "Lab") · **Released:** 2026-11-12 · **New**
- **Surface:** Studio tool (web app, character-animation pipeline) for existing XYN Motion Studio (mocopi) users
- **Primary source:** https://xyn.sony.net/en/news/xyn-motion-studio-web-lab-app-release
- **Underlying research:** Plausibly related to Sony's own "MoLA: Motion Generation and Editing with Latent Diffusion Enhanced by Adversarial Training" (arXiv 2406.01867, code at github.com/sony/MoLA) — matches the shipped feature set, but not explicitly cited by the product page, so treat as plausible, not confirmed.
- **Availability:** Web browser, for existing XYN Motion Studio users signed in with an XYN Account + Motion Studio User ID (an open tutorial mode is available to anyone). No price disclosed; feature set explicitly unstable ("Lab").

**What shipped (≤3 sentences):** A browser-based "Lab" companion to XYN Motion Studio that generates new motion clips from a text prompt, from a specified pose, or along a drawn movement trajectory. It ships with editing tools — Tween/Extend (in-between motion generation), Avatar Change & IK Retargeting, Background Asset Import, and Foot-sliding Correction.
**What research it translates (≤3 sentences):** The feature set (text-conditioned motion generation plus Tween-style editing) matches the capabilities Sony's own MoLA paper describes; the product page does not name MoLA or any model, so this is an inferred link via capability match, not a confirmed citation.
**Practical significance (≤3 sentences):** Sony positions this as a way for existing mocopi/Motion Studio customers to generate and clean up motion data without a mocap shoot — e.g., drafting locomotion or filling in transitions from a text description or trajectory sketch. It is opt-in and free to try for existing account holders, not gated behind an enterprise allowlist.
**Engineering details (≤3 sentences):** Runs entirely in-browser against a cloud backend (cs.xyn.sony.net); retargeting and foot-sliding correction operate on generated or imported motion against a chosen avatar skeleton.
**Limitation / caveats (≤3 sentences):** Sony explicitly warns the Lab app's "specifications and availability may change, be added, or removed without notice," gives no quality/accuracy benchmarks, and restricts full use to existing paying Motion Studio account holders (general public gets only a tutorial).

---
## XYN Spatial Capture Solution — Object 3DCG Asset Generation
- **Company:** Sony (Sony Interactive Entertainment's consumer electronics sibling, Sony Marketing/Sony Electronics — XYN brand)
- **Status:** GA · **Released:** 2026-10-27/28 · **New**
- **Surface:** Studio tool / cloud app (virtual production & game-asset pipeline)
- **Primary source:** https://xyn.sony.net/en/news/news/2026-spatial-press_02 (corroborated by https://www.sony.jp/professional/News/Press/20261027/)
- **Underlying research:** "no traceable paper" (Sony names only its internal "XYN Venus" generation algorithm; no arXiv or publication found)
- **Availability:** XYN Spatial Scan (cloud app), XYN Spatial Scan Navi (capture app), XYN Spatial Renderer Plugin (Unreal Engine). Rolled out in Japan and North America. Pricing tiers: Free, Creation 500 (¥3,300/mo), Creation 2000 (¥11,108/mo), Creation 2000 + Renderer (¥34,494/mo), plus pay-as-you-go Tokens (¥3,300 / 500 tokens).

**What shipped (≤3 sentences):** Sony's XYN Venus algorithm, previously used only to generate background CG assets for virtual-production shoots, now also generates standalone 3D object assets from a spatial capture of up to 500 images. Users can bound the capture to a specific object and choose from four quality presets; output is a PLY-format 3D asset usable for in-camera VFX, game/film production, or digital twins.
**What research it translates (≤3 sentences):** Sony describes Venus only as a proprietary generation algorithm distinct from photogrammetry and Gaussian splatting, claiming it better handles reflective/glossy surfaces, glass transparency, and thin structures. No paper, preprint, or named model architecture is disclosed.
**Practical significance (≤3 sentences):** Sony states the feature is meant to let game, film, and digital-twin teams turn a real object into a usable 3D asset without a dedicated photogrammetry rig, as a self-serve cloud workflow integrated with its existing Unreal Engine renderer plugin.
**Engineering details (≤3 sentences):** Processing is cloud-hosted; capture is done via the XYN Spatial Scan Navi mobile app (now with an object-capture guidance mode), and results are previewed/downloaded as PLY via the XYN Spatial Scan web app.
**Limitation / caveats (≤3 sentences):** Exact resolution/geometry fidelity numbers are not published; no independent benchmark was found, so quality claims are Sony's own.

---
## Kling 4.5 Preview / Kling 4.0 Flash — new platform availability on Alibaba Cloud Model Studio
- **Company:** Kuaishou (Kling), surfaced via Alibaba Cloud Model Studio — flagged as a third-party model hosted on a tracked company's cloud
- **Status:** GA (on Model Studio) · **Released:** 2026-12-25 · **Update** (since first_seen 2026-12-14 Kling 4.5 Preview / 2026-11-16 Kling 4.0 Flash)
- **Surface:** Alibaba Cloud Model Studio Open API, Beijing and Singapore regions
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models (2026-12-25 entries: kling-v4.5-preview-video-generation, kling-v4-flash-video-generation, kling-v4-flash-omni-reference-video-generation)
- **Underlying research:** No traceable paper (Kling model line has no public arXiv report found)
- **Availability:** Self-serve Open API on Alibaba Cloud Model Studio in both Beijing and Singapore, in addition to Kling's own klingai.com/API.

**What shipped (≤3 sentences):** Update since 2026-12-14 (Kling 4.5 Preview) and 2026-11-16 (Kling 4.0 Flash): three Kling video models (4.5 Preview, 4.0 Flash, 4.0 Flash Omni-reference) became available through Alibaba Cloud Model Studio's Open API on Dec 25, extending distribution beyond Kling's own site/API. Separately, Kling's own API changelog added multi-image reference (up to 9 images) and new "Skills" (prompt generation/optimization) to Kling 4.5 Preview the same day.
**What research it translates (≤3 sentences):** No traceable paper for the Kling 4.x line.
**Practical significance (≤3 sentences):** Developers already using Alibaba Cloud Model Studio for other models can now call Kling 4.5 Preview/4.0 Flash without a separate Kuaishou account, widening Kling's enterprise/developer reach in China and Singapore; the multi-image reference feature improves character/product consistency for image-to-video workflows.
**Engineering details (≤3 sentences):** Image-to-video now accepts up to 9 reference images via the `refer_image` parameter; the Model Studio listings mirror Kling's existing resolution/duration specs (480p drafts, 1080p finals, 3–45s).
**Limitation / caveats (≤3 sentences):** This is a distribution/platform change rather than a model capability jump; Kling's full (non-preview) 4.5 release remains pending per Kling's own blog ("more complete Kling 4.5, stay tuned").

---
## HappyOyster 1.5 "Adventure"
- **Company:** Alibaba (ATH Innovation Business Group / Model Studio) — borderline unit, flagged
- **Status:** Public beta/preview · **Released:** 2026-12-22 · **Update** (since first_seen 2026-09-19, happyoyster-1.0-adventure)
- **Surface:** Alibaba Cloud Model Studio Open API (Beijing + Singapore regions)
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models (entry dated 2026-12-22, model id happyoyster-1.5-adventure)
- **Underlying research:** No traceable paper (HappyOyster has no public technical report found)
- **Availability:** Open API via Model Studio, both Beijing and Singapore/international regions; same self-serve access tier as the 1.0 release, version bump to 1.5.

**What shipped (≤3 sentences):** Update since 2026-09-19: the real-time interactive world model's "Adventure" mode moved from version 1.0 to 1.5, adding selectable 480p/720p output, preset character actions (waving, item pickup), natural-language control of scenes/characters, and a session-length extension from 2 to 10 minutes. This is a version upgrade on the same Open API endpoint family, not a new product.
**What research it translates (≤3 sentences):** No traceable paper; HappyOyster is positioned by Alibaba's ATH unit as a real-time interactive world model product line without an associated arXiv report found.
**Practical significance (≤3 sentences):** Longer sessions (10 vs. 2 minutes) and natural-language scene/character control make the interactive demo usable for longer creative or marketing sessions; still a gray-test/preview-tier API per Model Studio's own listing style.
**Engineering details (≤3 sentences):** Resolution is now selectable (480p/720p) rather than fixed; preset gesture/action support (wave, pick up items) is additive to the existing Adventure-mode action set (sprint, jump, mount, etc.) documented at the 1.0 release.
**Limitation / caveats (≤3 sentences):** Alibaba Cloud's own release-notes page is the only source for the 1.5 bump — no dedicated happyoyster.cn blog post for 1.5 was found, so feature wording is taken verbatim from the Model Studio changelog table.

### Announced only (not yet usable)
- Capcom REX ("AI-generation game engine" plan for RE Engine) · Capcom · 2026-10-02 · trade press only (Automaton, GameBiz, WCCFTech); no Capcom primary source reachable
- NVIDIA "Frontier AI Agents" Omniverse/Isaac Sim workflow showcase · NVIDIA · 2026-12-17 · https://blogs.nvidia.com/blog/developers-simulation-frontier-ai-agents/ (workflow using third-party agents, not a discrete product surface)
- Seed-World 1.0 Preview (豆包世界模型) · ByteDance (Volcano Engine/Doubao) · 2026-12-16 · invitation-only; no primary seed.bytedance.com/volcengine.com page found — technode.com (trade press)
- MagicLomix (unified game-engine/DCC/generative-model workspace) · Tencent Games Central Tech · demoed SIGGRAPH Asia 2026 (Dec 1–4) · no release date, no primary page found — cogconnected.com (trade press)
- Motus Rigging V3.0 Agent · Tencent Games Central Tech · demoed SIGGRAPH Asia 2026 · "slated for release soon," no date
- Motus Video Motion Capture V2.0 · Tencent Games Central Tech · demoed SIGGRAPH Asia 2026 · no date
- Hy-World 3 (Tencent Hunyuan 3D world model) · reported ~2026-12-22, arXiv technical report submitted 2026-12-21 · primary Tencent pages (hunyuan.tencent.com, 3d.hunyuan.tencent.com) returned empty/JS-only content this run, so GA/beta status remains unconfirmed from a primary source despite being already tracked

Near-misses: Meta 3D AssetGen 2.0 (Meta, Horizon Worlds rollout never confirmed on a primary source); Qualcomm Adreno Neural Fusion / Snapdragon 8 Elite Gen 6 (both announced just before the 90-day window opened); AWS "Agentic Arcade" (re:Invent 2026 reference-architecture demo, not a shipped Amazon product); AMD FSR UE plugin Nov-16 update (same product line as already tracked, outside the 7-day re-check window); AMD WorldMotion TetCageAPI (AMD's own post disclaims it as research code — Part A material); Maya 2027.3 Arnold Accelerated Mode / USD 0.38 Composition Editor (bundled with the Assistant release above, not independently primary-verified); NVIDIA Isaac Sim v7.0.0a2 alpha pre-release (github.com/isaac-sim/IsaacSim, 2026-12-23 — build-from-source only, not a tier change to the already-GA 6.3.0, so not counted as a separate update); Baidu Apollo World (embodied/autonomous-driving world model, domain borderline); ERNIE 5.5 Flash Preview's text-to-3D/Blender feature (general LLM capability, not a dedicated product surface).

Verification: Every new and updated item above was checked directly against its stated primary source (company blog/newsroom/docs/changelog/cloud console release-notes page) via live fetch; where only trade press could be found (Capcom REX, Seed-World, MagicLomix, Motus successors, Hy-World 3's shipping status), this is explicitly flagged and the item is held in Announced-only or left unconfirmed rather than presented as primary-sourced. Dozens of already-tracked products (Roblox Studio betas, NVIDIA/Unity/Epic releases, Tencent/ByteDance/Alibaba/Kuaishou/Baidu models) were re-checked against their primary pages for the 2026-12-21–2026-12-28 window and showed no material change; these are not re-listed per the "products reported once" rule. Coverage gaps: `github_releases.py` returned HTTP 403 on all org queries this run (proxy/auth issue, lead-generator only); miHoYo/HoYoverse and NetEase/Fuxi's own tech-blog sections could not be directly browsed this run (third-party coverage only), a real gap rather than a confirmed absence of activity.
