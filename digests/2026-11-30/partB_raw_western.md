# Part B — Research → Product (Western companies) — Weekly Sweep
Window: 2026-09-01 to 2026-11-30 (UTC). Compiled 2026-11-30.

Companies in scope: Google/DeepMind, Microsoft, Meta, Amazon, Apple, Sony (PlayStation/SIE/Sony AI), Ubisoft, Electronic Arts (EA/SEED), Intel, Qualcomm; borderline AMD/Autodesk kept+flagged.

---

## Genie 4 (Project Genie)
- **Company:** Google / DeepMind
- **Status:** Public beta/preview · **Released:** 2026-11-18 (broad rollout to eligible subscribers; first given to trusted testers ~2026-10-27) · **New**
- **Surface:** Consumer app (Project Genie, gated to eligible Google AI Ultra subscribers) + cloud API (Gemini API, Google AI Studio "genie-4" live model)
- **Primary source:** https://deepmind.google/models/genie/ (see also https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/ for the Project Genie consumer surface, dated 2026-01-29 for the original Genie 3 rollout)
- **Underlying research:** no traceable paper — DeepMind has published no arXiv paper for Genie 3 or Genie 4; only blog posts, a model card, and a "Genie prompt guide" (https://deepmind.google/models/genie/prompt-guide/) are cited.
- **Availability:** Project Genie (labs.google/projectgenie) rolling out to "eligible" Google AI Ultra subscribers (not all tiers/geographies confirmed); also reachable via the Gemini API and Google AI Studio. Generated video/audio carries SynthID watermarking.

**What shipped (≤3 sentences):** Google DeepMind shipped Genie 4, described as "our most realistic and interactive world model yet," inside the existing Project Genie consumer prototype and simultaneously as a live model ("genie-4") in the Gemini API and Google AI Studio. Users type natural-language prompts to generate and then modify an explorable 3D-like environment in real time — changing weather, adding characters, moving the camera — with native audio generation.
**What research it translates (≤3 sentences):** This is the next generation of DeepMind's Genie line of "foundation world models" (Genie 2, Dec 2024; Genie 3, Aug 2025 research preview), which generate action-controllable, playable environments frame-by-frame from a learned world model rather than a traditional rendering pipeline. Genie 4 adds Gemini Omni for anchoring simulated appearance/behavior to real-world priors and other Gemini models for reasoning/coherence, continuing DeepMind's stated path toward using such models to train and evaluate embodied agents (e.g., SIMA).
**Practical significance (≤3 sentences):** Google states Genie 4 can produce "plausible cause-and-effect" interactive scenes with colliding objects, flowing water and swaying trees, aimed at creators prototyping explorable worlds without a game engine. Its presence in the Gemini API/AI Studio alongside the gated consumer surface is the first time this specific world-model line is reachable by third-party developers rather than only demo users.
**Engineering details (≤3 sentences):** Google says sessions support roughly a minute of continuous interaction, visual detail can drift over longer sessions, and real-world locations are not simulated with perfect accuracy. In-world text is generally legible only when it appears in the input prompt, and audio accuracy is still described as improving.
**Limitation / caveats (≤3 sentences):** Access remains gated ("eligible" Ultra subscribers only, with Pro-tier users limited to a waitlist), so it is Public beta/preview rather than GA on the consumer side; API-side access via Gemini API/AI Studio is less restricted but still labeled an early, evolving preview. Modeling multiple independent interacting agents in a shared environment remains an open problem per DeepMind's own stated limitations.

---

## AMD FSR Upscaling 4 on Xbox Series X|S (and ROG Xbox Ally)
- **Company:** AMD (borderline) / Microsoft Xbox
- **Status:** GA · **Released:** 2026-11-04 · **Update**
- **Surface:** Engine/console SDK (Microsoft GDK sample + AMD FSR SDK integration)
- **Primary source (new page, different from prior tracked AMD FSR entries):** https://developer.microsoft.com/en-us/games/articles/2026/11/amd-fsr-upscaling-4-is-now-available-for-xbox/
- **Underlying research:** no traceable paper — page cites only AMD/Microsoft developer blog and social posts, no academic reference (consistent with the already-tracked FSR SDK entries, which are also paper-less).
- **Availability:** Shipping now to Xbox developers via the Microsoft GDK sample; targets Xbox Series X|S and ASUS ROG Xbox Ally handhelds. No price (platform SDK feature, free to licensed Xbox developers).

**What shipped (≤3 sentences):** Update since 2026-09-13 (prior first_seen for the tracked "AMD FSR SDK 2.3" line): Microsoft and AMD brought machine-learning-based FSR Upscaling 4 (the GDK sample text calls it "FSR 4.1") natively to Xbox Series X|S and the ROG Xbox Ally, via a GDK sample with "Full" and "Lite" INT8 model variants tuned for the consoles' RDNA 2-based GPUs. This is the first console-native (vs. PC/RDNA 3-4 GPU) integration documented for this generation of FSR.
**What research it translates (≤3 sentences):** FSR Upscaling 4 is AMD's INT8 neural super-resolution model, the same ML upscaling lineage already tracked moving from RDNA 4 to RDNA 3 (FSR SDK 2.3) and RDNA 2 (FSR SDK 2.4) on PC; this item is the same model family's first shipped console (fixed-hardware, GDK) deployment path rather than a new model.
**Practical significance (≤3 sentences):** Microsoft publishes concrete per-frame GPU-cost tables (e.g., Series X Full model: 1.95ms at 1440p output, 3.86ms at 4K; Series S Full: 2.9–5.2ms), letting Xbox developers budget ML upscaling cost directly against FSR 3 as a fallback. This extends AI upscaling, previously PC/PS5-centric in this tracker, to the Xbox console install base.
**Engineering details (≤3 sentences):** The GDK sample lets developers toggle between Full, Lite, and FSR 3 with on-screen quality/performance metrics; the page is internally inconsistent about naming ("Upscaling 4" in the title vs. "FSR 4.1" in the sample text).
**Limitation / caveats (≤3 sentences):** This is a developer-facing SDK/sample, not yet confirmed shipping in a specific Xbox retail game at time of writing; actual end-user availability depends on individual studios adopting it. No independent image-quality benchmarking is cited on the primary page itself.

---

### Announced only (not yet usable)
- Hologram (photorealistic real-time avatar for calls) · Meta · 2026-09-23 · https://about.fb.com/news/2026/09/new-features-for-meta-ray-ban-display-navigation-hologram/ — re-checked this window; still "Early Access... later this fall" with no confirmed ship date, so remains Announced-only/no material tier change.

### Near-misses
- Project PICA PICA (EA SEED) · Electronic Arts · reason: old (~2018) tech demo/experiment resurfaced in search, not a 2026 product; academic/demo-only, no current shipped surface.
- Audio To Expression (Meta Movement SDK) · Meta · reason: genuinely shipped AI facial-animation feature, but first published 2024-12-11 (Horizon OS v71) — outside the 90-day window, not a new/updated item this cycle.
- Immersive Web SDK 1.0 / "Build for Meta VR with v0 by Vercel" · Meta · reason: AI-coding-agent tooling for building WebXR scenes, not itself a 3D/world-model/character-animation/game-engine AI feature — off-topic for Part B, closer to generic dev tooling.
- "A kernel-centric path to real-time video generation on Trainium" · Amazon · reason: generative video/ML-infra research blog post, no consumer/enterprise product surface named; research-only, no traceable shipped offering.
- Qorpo/Aneemate generative AI features "with AWS" · Amazon (customer story) · reason: third-party product (Aneemate) using AWS infrastructure, not an Amazon-authored product/feature — not attributable to Amazon itself.

---

### Companies checked with no qualifying new items or material updates found this window
Intel (XeSS 3/MFG shipped Feb 2026, outside window; no window-dated follow-on found), Ubisoft (no AI/3D/animation/engine news items dated Sep–Nov 2026 found on news.ubisoft.com), Sony AI (ai.sony — no dated Sep–Nov 2026 posts found distinct from already-tracked PlayStation Blog QSSR/PSSR items), Microsoft Research (no gaming/3D-relevant post in window; closest was an unrelated biology "world model"), Xbox Wire/Muse (no update since Feb 2025 debut found in window), Apple Newsroom (landing page yielded no dated article list via fetch; RealityKit/Reality Composer Pro primary pages re-checked, unchanged since first_seen), Autodesk (3ds Max 3DGS and Maya MotionMaker BYOD primary pages re-checked, no version/date change beyond what's already tracked), Qualcomm (Adreno Neural Fusion primary/OnQ pages re-checked, no November update found), AMD ASD Compiler (version history shows only routine driver-compatibility bumps through Nov 2026, not a material tier/capability change).

### Budget note
Used roughly 30 of the ~40 allotted search/fetch calls. WebSearch quota for this session turn was exhausted partway through (shared across agents); remaining research after that point relied on direct WebFetch of primary-source pages, which may have missed items that only trade press indexed (e.g., very recent announcements not yet linked from a company's top-level blog listing page). Sony SIE blog (sie.com/en/blog) and Vertex AI/Azure AI Foundry model catalogs were not separately checked this cycle due to budget.
