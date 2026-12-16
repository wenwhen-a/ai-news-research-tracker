# Part B — Research → Product
Window: last 90 days (2026-09-17 to 2026-12-16). Products: 1 new, 1 updated.

---
## Seed3D 3.0
- **Company:** ByteDance
- **Status:** GA · **Released:** 2026-12-14 · **New**
- **Surface:** consumer app (Jimeng / 即梦, web) + cloud API (announced, not yet live)
- **Primary source:** https://seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control
- **Underlying research:** Seed3D 2.0 technical paper (arXiv:2605.13862, "Seed3D 2.0: Advancing High-Fidelity Simulation-Ready 3D Content Generation") — no dedicated Seed3D 3.0 paper or technical report has been published yet
- **Availability:** Live now in Jimeng's web app (Create → Generate → 3D Generation → Seed 3D); ByteDance states an API will follow "on Volcano Engine/BytePlus," with no date given. No price stated for either surface.

**What shipped (≤3 sentences):** ByteDance shipped Seed3D 3.0, an image-to-3D generation model, live today inside Jimeng's web interface, with five geometry-quality tiers (Low/Medium/High/XHigh/Ultra) generating meshes with up to 4K geometry resolution from 1–6 reference images. It outputs PBR textures (base color, metalness, roughness) at 4K or 8K resolution and supports part-level decomposition and selective refinement of individual components. A Volcano Engine/BytePlus API is announced but not yet available; ByteDance has not published a paper or technical report for this version.

**What research it translates (≤3 sentences):** Seed3D 3.0 is the third generation of ByteDance's Seed3D line, whose prior version (Seed3D 2.0) was documented in a ByteDance technical paper (arXiv:2605.13862) covering simulation-ready, high-fidelity 3D content generation. No equivalent paper has been linked for 3.0's specific advances (multi-reference-image conditioning, part decomposition/refinement, 8K textures), so those cannot be attributed to a specific publication.

**Practical significance (≤3 sentences):** ByteDance states its internal evaluation, using 120 professional 3D-modeling reviewers, rated Seed3D 3.0 ahead of five unnamed competing models — a company claim not independently verified. The model gives Jimeng users a self-serve path to production-oriented 3D assets (multi-view-conditioned geometry, PBR textures, per-part editing) without needing the eventual API or a modeling tool. Practical reach is currently limited to Jimeng's web app; the API that would let third-party pipelines call the model is not yet live.

**Engineering details (≤3 sentences):** Inputs are 1–6 reference images (e.g., side/back views) to improve structural accuracy; generation time ranges from roughly 10 seconds (Low setting) to several minutes (Ultra setting). Texture output includes separate base-color (no baked lighting), metalness and roughness maps at 4K or 8K. No game-engine plugin, mesh-format export list, or hardware requirement is stated in the primary source.

**Limitation / caveats (≤3 sentences):** No arXiv paper or technical report accompanies this release, and ByteDance's comparative-quality claims rely solely on its own internal review panel. The announced Volcano Engine/BytePlus API has no ship date, so developer/pipeline access is not yet usable. Model weights are not public.

---
## NVIDIA RTX Kit 2026.3 + ACE SDK update (RTX Character Rendering 1.4, RTX Neural Shading 1.4, RTX Mega Geometry 2.0, ACE Nemotron Speech 3.5 Streaming ASR, Qwen3 TTS)
- **Company:** NVIDIA
- **Status:** GA · **Released:** 2026-12-15 · **Update**
- **Surface:** graphics API / SDK (RTX Kit — RTX Neural Shading, RTX Neural Texture Compression; consumed via DirectX 12 game engines)
- **Primary source:** https://developer.nvidia.com/blog/whats-new-for-game-developers-directx-shader-model-6-10-and-rtx-mega-geometry/
- **Underlying research:** no traceable paper (post links none)
- **Availability:** Agility SDK 1.621 (DirectX 12), free via NVIDIA Developer Program sign-in for the developer driver; Nsight Graphics capture/replay support for the new API (article cites Agility SDK 1.721 for the Nsight preview, inconsistent with the 1.621 release version it also cites).

**What shipped (≤3 sentences):** Update since 2026-09-22: NVIDIA states that DirectX Linear Algebra (LinAlg) — which merges the previously separate Cooperative Vectors and WaveMMA previews — is now "generally available in Shader Model 6.10" via Agility SDK 1.621, letting developers "run neural network operations in HLSL shaders on NVIDIA RTX GPUs." NVIDIA states the RTX Neural Texture Compression SDK "now includes a platform-independent LinAlg path," where compression support "was previously limited to CUDA," and that the RTX Neural Shading SDK will support the newly-GA API through RTX Kit. RTX Mega Geometry is also mentioned shipping in Gears of War: E-Day, a game already tracked under this entry's prior update.

**What research it translates (≤3 sentences):** RTX Neural Shading and RTX Neural Texture Compression run small neural networks inside real-time shaders to compress textures and shade materials; this update moves the DirectX-side inference API underlying both (LinAlg) from preview to general availability. No specific paper is cited in the post for this change.

**Practical significance (≤3 sentences):** NVIDIA frames this as removing RTX Neural Texture Compression's dependence on CUDA, so DirectX-only engines and titles can use it without a separate compute path — a company-stated platform-availability change, not an independently measured adoption figure. No performance or adoption numbers are given for this specific change.

**Engineering details (≤3 sentences):** Agility SDK 1.621 brings DirectX LinAlg (merged Cooperative Vectors + WaveMMA) to general availability in Shader Model 6.10; Nsight Graphics is stated to support capture/replay of LinAlg workloads. WaveWorks 2.2 was also released the same day as an open-source (MIT) water-simulation library update — noted here as context but not counted as a Part B item (open-source SDK release, no product surface claim beyond the library itself).

**Limitation / caveats (≤3 sentences):** The post does not state a GA/beta status for the RTX Neural Shading or RTX Neural Texture Compression SDKs themselves — only for the underlying LinAlg API — so it is unclear whether those SDKs changed tier. No RTX Mega Geometry version number or new capability beyond the already-tracked Gears of War: E-Day integration is given. Materiality of this update is moderate: it is an enabling-API change (new platform support for RTX Neural Texture Compression) rather than a renamed product or new major version.

### Announced only (not yet usable)
None identified in this window.

Near-misses: Roblox's "Scaling Build for the U.S. and Beyond" (US rollout of the Build mobile AI-creation tool, fulfilling a "later this year" promise) was published 2026-12-08 on about.roblox.com/newsroom — one day before this run's 7-day window (since 2026-12-09) — so it is flagged here rather than reported; NVIDIA's WaveWorks 2.2 open-source water-simulation release (2026-12-15, gpuopen/developer.nvidia.com) is an open-source code drop with no distinct product surface, so it is excluded per Part B rules; Unity's unity.com/releases/unity-7 page now reads "Unity 7 Preview is now available," but no dated primary announcement of a tier change beyond the already-tracked public Alpha (since 2026-10-13) could be confirmed, so no update was recorded; Alibaba Cloud Model Studio added PixVerse v7 (2026-12-15) and DeepSeek V4.1-Flash (2026-12-15/16), but both are third-party models hosted on Alibaba's platform, not Alibaba's own research, so they are excluded per the company-gate rule.

Verification: Each item above was checked directly against its stated primary source — the ByteDance Seed/Jimeng blog post (seed.bytedance.com) and the NVIDIA developer blog post (developer.nvidia.com/blog) — confirming publish date, company, availability claims, and every quoted statement; the NVIDIA RTX Kit entry was additionally cross-checked against the existing product_seen.json record it updates. Ten-plus primary surfaces (NVIDIA developer blog, GeForce news, Unreal Engine news/forums, Unity blog/releases, Roblox newsroom/devforum, Adobe blog, Tencent Hunyuan/Tencent Cloud, ByteDance Seed/Volcano Engine, Alibaba Model Studio release notes, Kuaishou Kling changelog, PlayStation Blog) were checked for the 2026-12-09–2026-12-16 window; most hits on these surfaces in-window were already present in product_seen.json from prior runs (e.g. Kling 4.5 Preview, Unreal Engine 5.9 GA, MetaHuman 5.9, Unity 6.7 LTS, Hy3D PolyGen 3.0, ERNIE-Wizshot-ME-2.0, Roblox Character Controller Library Grab/Throw, NVIDIA Reflex 2 Frame Warp) and are not repeated here.
