# Part B — Research → Product
Window: last 90 days (2026-09-01 to 2026-11-30). Qualifying products: 4 (3 new, 1 updated, 1 flagged borderline). Announced-only: 0 new. Open releases moved to Part A: 0.

---

## Genie 4 (Project Genie)
- **Company:** Google / DeepMind
- **Status:** Public beta/preview · **Released:** 2026-11-18 (broad rollout to eligible subscribers; first given to trusted testers ~2026-10-27) · **New**
- **Surface:** Consumer app (Project Genie, gated to eligible Google AI Ultra subscribers) + cloud API (Gemini API, Google AI Studio "genie-4" live model)
- **Primary source:** https://deepmind.google/models/genie/ (see also https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/)
- **Underlying research:** no traceable paper — DeepMind has published no arXiv paper for Genie 3 or Genie 4; only blog posts, a model card, and a "Genie prompt guide" are cited.
- **Availability:** Project Genie (labs.google/projectgenie) rolling out to "eligible" Google AI Ultra subscribers (not all tiers/geographies confirmed); also reachable via the Gemini API and Google AI Studio. Generated video/audio carries SynthID watermarking.

**What shipped (≤3 sentences):** Google DeepMind shipped Genie 4, described as "our most realistic and interactive world model yet," inside the existing Project Genie consumer prototype and simultaneously as a live model ("genie-4") in the Gemini API and Google AI Studio. Users type natural-language prompts to generate and then modify an explorable 3D-like environment in real time — changing weather, adding characters, moving the camera — with native audio generation.
**What research it translates (≤3 sentences):** This is the next generation of DeepMind's Genie line of "foundation world models" (Genie 2, Dec 2024; Genie 3, Aug 2025 research preview), which generate action-controllable, playable environments frame-by-frame from a learned world model rather than a traditional rendering pipeline. Genie 4 adds Gemini Omni for anchoring simulated appearance/behavior to real-world priors and other Gemini models for reasoning/coherence, continuing DeepMind's stated path toward using such models to train and evaluate embodied agents (e.g., SIMA).
**Practical significance (≤3 sentences):** Google states Genie 4 can produce "plausible cause-and-effect" interactive scenes with colliding objects, flowing water and swaying trees, aimed at creators prototyping explorable worlds without a game engine. Its presence in the Gemini API/AI Studio alongside the gated consumer surface is the first time this specific world-model line is reachable by third-party developers rather than only demo users.
**Engineering details (≤3 sentences):** Google says sessions support roughly a minute of continuous interaction, visual detail can drift over longer sessions, and real-world locations are not simulated with perfect accuracy. In-world text is generally legible only when it appears in the input prompt, and audio accuracy is still described as improving.
**Limitation / caveats (≤3 sentences):** Access remains gated ("eligible" Ultra subscribers only, with Pro-tier users limited to a waitlist), so it is Public beta/preview rather than GA on the consumer side; API-side access via Gemini API/AI Studio is less restricted but still labeled an early, evolving preview. Modeling multiple independent interacting agents in a shared environment remains an open problem per DeepMind's own stated limitations.

---

## ERNIE-Wizshot-ME (文心一镜微表情大模型)
- **Company:** Baidu
- **Status:** GA · **Released:** 2026-11-11 · **New**
- **Surface:** Cloud API (enterprise/paid)
- **Primary source:** https://cloud.baidu.com/doc/qianfan-api/s/8mwbylac7 (priced at https://cloud.baidu.com/product-s/qianfan_home)
- **Underlying research:** no traceable paper
- **Availability:** Baidu AI Cloud Qianfan platform, API key auth, pay-per-second (¥0.7/sec list price for 1080p video generation); announced for "enterprise customers and partners," no invite/whitelist language found on the API docs themselves.

**What shipped (≤3 sentences):** Baidu shipped ERNIE-Wizshot-ME, a video-generation API that takes a reference headshot image plus a 10–60s voice sample and produces a 4–15 second, 1080p video of that person speaking a scripted line, with per-line controls for emotional trajectory, facial-expression/body "performance," and voice delivery. It supports up to 10 characters and multi-shot storyboards (camera movement + framing) in one request, aimed at podcast- and short-drama-style content, and launched alongside ERNIE-5.5-Flash-Preview at Baidu World 2026 (Nov 11–12).
**What research it translates (≤3 sentences):** The product packages talking-head/portrait animation and audio-and-text-driven facial-expression/body-performance generation into a production API with explicit expression and camera controls. Neither Baidu's API docs nor launch coverage cite a specific arXiv paper; it is framed as part of the general ERNIE multimodal family.
**Practical significance (≤3 sentences):** Baidu states the model performs at an "industry-leading level" for podcast and short-drama use cases and claims generation costs roughly 50% below an unspecified "industry average," with a faster variant able to render near real-time. These are Baidu's own, independently unverified claims.
**Engineering details (≤3 sentences):** The endpoint (`POST /v2/mm/ernie/ernie-wizshot-me`) takes 1–10 `personas` (each an avatar image + WAV voice sample) organized into `shots`, with each dialog "segment" specifying an `emotion` trajectory, optional `performance`, and `voice_settings`, plus support for overlapping/interrupting speech. A separate query-task endpoint retrieves the rendered output via `task_id`.
**Limitation / caveats (≤3 sentences):** No independent benchmark was found; the API docs give no resolution spec beyond "1080p." Each line is capped at 16 seconds, and the `film` scene-type mode is explicitly marked experimental (vs. the default `podcast` mode).

---

## Kling Video Commerce
- **Company:** Kuaishou (Kling)
- **Status:** GA · **Released:** 2026-09-07 · **New**
- **Surface:** Cloud API + Agent workflow
- **Primary source:** https://kling.ai/document-api/updates/api.md
- **Underlying research:** no traceable paper
- **Availability:** Callable via API and via Kling's "Agent" workflow per Kling's own changelog; no invite/whitelist language in the entry.

**What shipped (≤3 sentences):** Kuaishou added "Video Commerce" to the Kling API: a talking-head generator that turns a character/presenter image plus a voiceover script into a spokesperson-style video, with an added product-promotion workflow when product images/assets are supplied.
**What research it translates (≤3 sentences):** This is an applied, commerce-targeted extension of Kling's audio/text-driven character and facial-animation video-generation stack (the same underlying line as Kling's Omni Reference and AI Avatar features) rather than a new model; Kling's changelog cites no underlying paper.
**Practical significance (≤3 sentences):** Kuaishou positions this as letting a merchant generate a talking spokesperson/product video without filming, reachable by direct API call or an automated "Agent" workflow — this is Kuaishou's own framing, not independently verified.
**Engineering details (≤3 sentences):** Per the changelog, billing is based on total generated video duration (input + output), and the feature is exposed within Kling's existing character-driven video API family alongside AI Avatar and Omni Reference rather than as a standalone model line.
**Limitation / caveats (≤3 sentences):** The public changelog entry is a single terse paragraph with no parameter reference, resolution/duration limits, or standalone pricing table found; a deeper endpoint-level doc page could not be located within this sweep's research budget.

---

## AMD FSR Upscaling 4 on Xbox Series X|S (and ROG Xbox Ally)
- **Company:** AMD (borderline) / Microsoft Xbox
- **Status:** GA · **Released:** 2026-11-04 · **Update**
- **Surface:** Engine/console SDK (Microsoft GDK sample + AMD FSR SDK integration)
- **Primary source:** https://developer.microsoft.com/en-us/games/articles/2026/11/amd-fsr-upscaling-4-is-now-available-for-xbox/
- **Underlying research:** no traceable paper
- **Availability:** Shipping now to Xbox developers via the Microsoft GDK sample; targets Xbox Series X|S and ASUS ROG Xbox Ally handhelds. Free to licensed Xbox developers.

**What shipped (≤3 sentences):** Update since 2026-09-13 (prior first_seen for the tracked "AMD FSR SDK 2.3" line): Microsoft and AMD brought machine-learning-based FSR Upscaling 4 (the GDK sample text calls it "FSR 4.1") natively to Xbox Series X|S and the ROG Xbox Ally, via a GDK sample with "Full" and "Lite" INT8 model variants tuned for the consoles' RDNA 2-based GPUs. This is the first console-native (vs. PC/RDNA 3-4 GPU) integration documented for this generation of FSR.
**What research it translates (≤3 sentences):** FSR Upscaling 4 is AMD's INT8 neural super-resolution model, the same ML upscaling lineage already tracked moving from RDNA 4 to RDNA 3 (FSR SDK 2.3) and RDNA 2 (FSR SDK 2.4) on PC; this item is the same model family's first shipped console (fixed-hardware, GDK) deployment path rather than a new model.
**Practical significance (≤3 sentences):** Microsoft publishes concrete per-frame GPU-cost tables (e.g., Series X Full model: 1.95ms at 1440p output, 3.86ms at 4K; Series S Full: 2.9–5.2ms), letting Xbox developers budget ML upscaling cost directly against FSR 3 as a fallback. This extends AI upscaling, previously PC/PS5-centric in this tracker, to the Xbox console install base.
**Engineering details (≤3 sentences):** The GDK sample lets developers toggle between Full, Lite, and FSR 3 with on-screen quality/performance metrics; the page is internally inconsistent about naming ("Upscaling 4" in the title vs. "FSR 4.1" in the sample text).
**Limitation / caveats (≤3 sentences):** This is a developer-facing SDK/sample, not yet confirmed shipping in a specific Xbox retail game at time of writing; actual end-user availability depends on individual studios adopting it. No independent image-quality benchmarking is cited on the primary page itself.

---

### Announced only (not yet usable)
(No newly-discovered announced-only items this cycle. Meta's Hologram was re-checked and remains unchanged — still Early Access/no ship date — so it is not re-listed per the no-repeat rule.)

Near-misses: 14 — 5 from the Western-companies sweep (an old 2018 EA SEED tech demo resurfaced in search; Meta's Audio To Expression, shipped 2024, outside window; Meta's WebXR coding-agent tooling, off-topic; an Amazon video-generation research blog post with no product surface; a third-party vendor's AWS customer story, not Amazon's own product), 5 from the engines/NVIDIA/Adobe sweep (a Roblox pixel-art texture-sampling QoL fix; NVIDIA's robotics-only SOMA motion retargeter; an NVIDIA Cosmos robotics-data tutorial; minor Roblox Studio MCP server API additions; an unverified, 403'd Roblox commerce feature), and 4 from the Chinese-companies sweep (Baidu's ERNIE-5.5-Flash-Preview 3D-modeling claim, unconfirmed on its own product catalog — kept as a Part A lead instead; ByteDance's Seed3D 2.0, outside the 90-day window; an unverified Tencent GDC 2026 talk that may overlap the already-tracked Motus pipeline; a Tencent Hunyuan 3D Studio v1.2 update dated before the window). Full detail in digests/2026-11-30/partB_raw_western.md, partB_raw_engines.md, partB_raw_chinese.md.
Verification: every included item's primary source was fetched and its date, company, status tier and stated claims re-checked before inclusion. Coverage gaps (reported by the sweeping agents, not silently dropped): a shared WebSearch quota was exhausted mid-run, leaving Intel, Ubisoft, Sony AI, Apple Newsroom and the Azure AI Foundry/Vertex AI catalogs with only light checks on the Western side, and miHoYo/HoYoverse and NetEase un-searchable beyond already-tracked items on the Chinese side (their primary sites returned empty JS shells, 404s, or garbled encoding) — treat "nothing new found" for those as incomplete coverage, not a confirmed negative.
