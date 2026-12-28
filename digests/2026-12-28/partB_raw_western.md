# Part B — Research→Product sweep (Western/Japanese/Korean company group)
Window: 2026-09-29 to 2026-12-28. Company group: Google/DeepMind, Microsoft, Meta, Amazon, Apple, Sony/PlayStation, EA, Ubisoft, Activision Blizzard, Take-Two/Rockstar, Krafton, Nexon, NCSoft, Square Enix, Sega, Capcom, Bandai Namco, Konami, Embracer, CD Projekt, Qualcomm, Intel.

## XYN Spatial Capture Solution — Object 3DCG Asset Generation
- **Company:** Sony (Sony Interactive Entertainment's consumer electronics sibling, Sony Marketing/Sony Electronics — XYN brand)
- **Status:** GA · **Released:** 2026-10-27/28 · **New**
- **Surface:** Studio tool / cloud app (virtual production & game-asset pipeline)
- **Primary source:** https://xyn.sony.net/en/news/news/2026-spatial-press_02 (corroborated by https://www.sony.jp/professional/News/Press/20261027/)
- **Underlying research:** "no traceable paper" (Sony names only its internal "XYN Venus" generation algorithm; no arXiv or publication found)
- **Availability:** XYN Spatial Scan (cloud app), XYN Spatial Scan Navi (capture app), XYN Spatial Renderer Plugin (Unreal Engine). Rolled out in Japan and North America (US ex-territories, Canada). New pricing tiers: Free, Creation 500 (¥3,300/mo), Creation 2000 (¥11,108/mo), Creation 2000 + Renderer (¥34,494/mo), plus pay-as-you-go Tokens (¥3,300 / 500 tokens).

**What shipped (≤3 sentences):** Sony's XYN Venus algorithm, previously used only to generate background CG assets for virtual-production shoots, now also generates standalone 3D object assets (not just environments) from a spatial capture of up to 500 images. Users can bound the capture to a specific object and choose from four quality presets; output is a PLY-format 3D asset usable for in-camera VFX, game/film production, or digital twins. New subscription tiers and a per-use token add-on shipped alongside the feature.

**What research it translates (≤3 sentences):** Sony describes Venus only as a proprietary generation algorithm distinct from photogrammetry and Gaussian splatting, claiming it better handles reflective/glossy surfaces, glass transparency, and thin structures. No paper, preprint, or named model architecture is disclosed on the primary pages.

**Practical significance (≤3 sentences):** Sony states the feature is meant to let game, film, and digital-twin teams turn a real object into a usable 3D asset without a dedicated photogrammetry rig, as a self-serve cloud workflow integrated with its existing Unreal Engine renderer plugin. It is priced as a creator subscription rather than enterprise-only, per the published tiers.

**Engineering details (≤3 sentences):** Processing is cloud-hosted; capture is done via the XYN Spatial Scan Navi mobile app (now with an object-capture guidance mode for sizing the scan range), and results are previewed/downloaded as PLY via the XYN Spatial Scan web app.

**Limitation / caveats (≤3 sentences):** Exact resolution/geometry fidelity numbers are not published; Sony's own pages caveat that pricing may change and that a companion "Lab" feature on the same page is explicitly unstable. No independent benchmark was found; "no traceable paper" means quality claims are Sony's own.

---

## XYN Motion Studio (Web) Lab — text/pose/trajectory-driven motion generation
- **Company:** Sony (XYN brand, Sony Electronics)
- **Status:** Public beta/preview (labeled "Lab") · **Released:** 2026-11-12 · **New**
- **Surface:** Studio tool (web app, character-animation pipeline) for existing XYN Motion Studio (mocopi) users
- **Primary source:** https://xyn.sony.net/en/news/xyn-motion-studio-web-lab-app-release
- **Underlying research:** Likely related to Sony's own "MoLA: Motion Generation and Editing with Latent Diffusion Enhanced by Adversarial Training" (arXiv 2406.01867, code at github.com/sony/MoLA) — a Sony-authored text-to-motion + motion-editing diffusion model matching the shipped feature set (generation + Tween/Extend editing). Not explicitly cited by the product page, so treat the link as plausible, not confirmed.
- **Availability:** Web browser, for existing XYN Motion Studio users signed in with an XYN Account + Motion Studio User ID (an open tutorial mode is available to anyone). No price disclosed; feature set explicitly unstable ("Lab").

**What shipped (≤3 sentences):** A browser-based "Lab" companion to XYN Motion Studio that generates new motion clips from a text prompt, from a specified pose, or along a drawn movement trajectory. It ships with editing tools — Tween/Extend (in-between motion generation), Avatar Change & IK Retargeting, Background Asset Import, and Foot-sliding Correction.

**What research it translates (≤3 sentences):** The feature set (text-conditioned motion generation plus Tween-style editing) matches the capabilities Sony's own MoLA paper describes (fast, variable-length motion generation with multiple editing tasks via latent diffusion). Sony's product page does not name MoLA or any model, so this is an inferred link via method-name/capability match, not a confirmed citation.

**Practical significance (≤3 sentences):** Sony positions this as a way for existing mocopi/Motion Studio customers to generate and clean up motion data without a mocap shoot — e.g., drafting locomotion or filling in transitions from a text description or trajectory sketch. It is opt-in and free to try for existing account holders, not gated behind an enterprise allowlist.

**Engineering details (≤3 sentences):** Runs entirely in-browser against a cloud backend (cs.xyn.sony.net); retargeting and foot-sliding correction operate on generated or imported motion against a chosen avatar skeleton.

**Limitation / caveats (≤3 sentences):** Sony explicitly warns the Lab app's "specifications and availability may change, be added, or removed without notice," gives no quality/accuracy benchmarks, and restricts full use to existing paying Motion Studio account holders (general public gets only a tutorial).

---

## XYN Spatial Scan Editor (Lab) & Spatial Virtual Videographer (Lab) — Gaussian-Splat editing and AI camera-path generation
- **Company:** Sony (XYN brand, Sony Electronics)
- **Status:** Public beta/preview (labeled "Lab") · **Released:** 2026-12-28 · **New**
- **Surface:** Studio tool (web apps) for 3D/virtual-production pipelines
- **Primary source:** https://xyn.sony.net/en/news/new-lab-apps-released-spatial-scan-editor-and-spatial-virtual-videographer
- **Underlying research:** "no traceable paper" (no model name or citation given beyond "AI-generated camera work")
- **Availability:** Web browser, sign-in via XYN Account; object-selection tooling requires scans generated with XYN Spatial Scan's "Venus FE" or "Venus H FE (Beta)" modes. No price disclosed.

**What shipped (≤3 sentences):** Two new browser-based Lab tools for working with Gaussian Splat captures (.ply/.splat/.ksplat/.sog/.spz): Spatial Scan Editor lets users level a scene, delete/duplicate elements, set real-world scale, and fill holes; Spatial Virtual Videographer turns a Gaussian Splat scene into video, with camera moves either AI-generated, hand-drawn as a path, or chosen from a template, exporting MP4 and USD camera data.

**What research it translates (≤3 sentences):** Not disclosed; Sony names no model or paper for either the splat-editing operations or the AI camera-path generation.

**Practical significance (≤3 sentences):** Sony frames the Videographer tool as usable for previsualization — letting a virtual-production or game-cinematics team turn a captured 3D scene directly into a rough camera-blocked video without manual keyframing, while the Editor cleans up capture artifacts before that use. Both ship the same day as this report (2026-12-28), so real-world adoption evidence does not yet exist.

**Engineering details (≤3 sentences):** Fully web/browser-based against XYN's cloud backend; outputs for the Videographer include both a rendered MP4 and a USD camera track for re-use in other 3D tools.

**Limitation / caveats (≤3 sentences):** Explicitly unstable "Lab" status — Sony states features may change or be discontinued without notice and are not individually supported; object-level editing depends on scans captured with a specific (and itself beta) Venus FE mode, narrowing who can use the full feature set today.

---

## Task 2 — Update checks on previously tracked products (no material change found in 2026-12-21 to 2026-12-28)

- **Gemini Enterprise Live Avatar** (Google/DeepMind, first_seen 2026-10-12) — re-checked primary source (https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-with-live-avatar/). Page is unchanged since its original 2026-09-24 publish date; no revision notice. **No update.**
- **QSSR on base PS5** (Sony Interactive Entertainment, first_seen 2026-10-02) — re-checked primary source (https://blog.playstation.com/2026/10/01/ai-upscaling-is-coming-to-ps5/). No revision notice; original post (2026-10-01) unchanged. **No update.**
- **Genie 4 / Project Genie** (Google/DeepMind, first_seen 2026-11-30) — re-checked https://deepmind.google/models/genie/ and the dedicated rollout post https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/. The most recent substantive change (GA rollout to Google AI Ultra subscribers, Genie 3 session length extended to 3 minutes, chainable worlds, 360° panorama seeding, community gallery) is dated **2026-11-18** — outside the 2026-12-21–2026-12-28 update window. No further change found as of 2026-12-28. **No update in the last 7 days.**
- **Maya 2027.2 MotionMaker "Bring Your Own Data"** (Autodesk — not in this sweep's named company group, but included in the supplied tracked list; flagged as borderline per product-sources.md) — re-checked primary source (https://help.autodesk.com/cloudhelp/2027/ENU/Maya-WhatsNew/files/GUID-49B18BA5-F029-4395-83B5-8B216DBE5914.htm). Page is unchanged and undated; no evidence of a new Maya point release or feature change in the last 7 days. **No update.**

### Announced only (not yet usable)
- Capcom REX ("AI-generation game engine" plan for RE Engine) · Capcom · 2026-10-02 · *No Capcom primary source located (capcom.co.jp pages returned 403/not found); only trade press (Automaton, GameBiz, WCCFTech, PCGamer, etc.) describe the roadmap talk. One concrete deliverable from the same announcement, the RE:Dox data library (github.com/CAPCOM-TD-OSS/REDox, confirmed live, Apache-2.0), is an open-source code drop and per this tracker's rules belongs in Part A, not Part B. The broader REX vision itself has no shipping product surface, no committed ship date, and is unverified on a primary source — listed here only as a flag, not a verified item.*

Near-misses: Meta 3D AssetGen 2.0 (Meta) — announced 2025-05-08 as "rolling out later this year to Horizon creators"; no primary-source confirmation found that the Horizon Worlds rollout has actually happened, and no dated change within the 90-day window, so not included as New or Update. Qualcomm Adreno Neural Fusion / Snapdragon 8 Elite (Extreme) Gen 6 — announced/GA 2026-09-02 and 2026-09-22 respectively, both just before the window opens (2026-09-29); flagged here only because of proximity to the window, not included as New. AWS "Agentic Arcade" (Amazon, re:Invent 2026, Nov 30–Dec 4) — a reference-architecture blog/demo for an agentic 2D-to-3D-to-animated-character pipeline built on third-party tools (Tripo, Blender, DGX Spark); not a customer-facing Amazon product/service, so excluded per the product-surface test.

Verification: Every item above (new products, update checks, and the announced-only/near-miss entries) was checked directly against its stated primary source URL via live fetch; where only trade press could be found (Capcom REX), this is explicitly flagged rather than presented as primary-sourced. No fact, date, or URL in this file was fabricated or inferred without a corresponding fetched source; items that could not be verified on a primary source were downgraded to near-miss/flagged rather than listed as confirmed.
