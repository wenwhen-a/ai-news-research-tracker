# Part B — Research → Product
Window: last 90 days (2026-09-02 to 2026-12-01). Products: 1 new, 1 updated.

---
## Roblox Studio/Engine — Pixelated ResampleMode for Meshes, Decals, and Textures
- **Company:** Roblox
- **Status:** GA · **Released:** 2026-11-24
- **Surface:** Engine / studio tool (rendering property on 3D surfaces)
- **Primary source:** https://devforum.roblox.com/t/keep-pixel-art-sharp-on-meshes-decals-and-textures/5003488
- **Underlying research:** no traceable paper
- **Availability:** Opt-in now for every creator via `ResampleMode = Enum.ResamplerMode.Pixelated` on `SurfaceAppearance`, `Decal`, and `Texture` instances; no waitlist or beta flag mentioned; existing games are unaffected until a creator switches the property (default remains `Default`).

**What shipped (≤3 sentences):** Roblox added a new "Pixelated" resampling mode for `SurfaceAppearance`, `Decal`, and `Texture` instances that renders each source pixel as a crisp square on 3D surfaces instead of the previous default bilinear blur. Creators can now upload pixel art at its native resolution and have it stay sharp on meshes rather than manually upscaling it or scripting a nearest-neighbor workaround. The mode still uses mipmaps at a distance so far-away pixel art blends normally with other textures.
**What research it translates (≤3 sentences):** This is a conventional real-time texture-filtering feature (nearest-neighbor-style resampling), not a model derived from a published paper; Roblox's own announcement cites no research basis, consistent with "no traceable paper."
**Practical significance (≤3 sentences):** Roblox states the feature replaces long-standing community workarounds — upscaling textures before import or writing custom nearest-neighbor scripts — that pixel-art-style Roblox games had relied on for years, per numerous prior Developer Forum feature requests. It is a direct, immediately usable rendering-quality improvement for retro/pixel-art titles built in Roblox Studio.
**Engineering details (≤3 sentences):** The property is set per-instance; on a `SurfaceAppearance` with multiple PBR maps, every map is sampled on the color map's pixel grid, and on a tiled `Texture` the setting applies to every tile. Roblox notes pixelated textures are stored uncompressed and stay fully loaded rather than streaming at a lower resolution at distance, which increases per-pixel memory cost.
**Limitation / caveats (≤3 sentences):** The mode does not apply to `MeshPart.TextureID`, terrain, or `MaterialVariant` — a mesh needs an attached `SurfaceAppearance`, `Decal`, or `Texture` child for it to work — and PBR maps that don't match the color map's resolution get resampled and can misalign. Roblox's thread leaves open whether the mode will extend to `MaterialVariant`/UGC Accessories or fix separate blurring of `ImageLabel`/`ImageButton` on console and mobile.

---
## Fortnite / UEFN Conversations — Gemma 4 26B NPC-tuned language model
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-11-30 · **Update**
- **Surface:** Engine / creator tool (UEFN Conversations AI-NPC dialogue system)
- **Primary source:** https://forums.unrealengine.com/t/introducing-a-new-language-model-for-conversations-that-reduces-latency-and-makes-npc-dialogue-more-natural/2875206
- **Underlying research:** arXiv:2607.02770, "Gemma 4 Technical Report" (Google DeepMind) — the base model Epic fine-tuned; Epic has not published a separate paper for its own NPC-specific fine-tune.
- **Availability:** Opt-in now via the model dropdown on the Persona Modifier in UEFN (free, no separate licensing mentioned); all islands using Conversations switch automatically on 2027-03-01, when the outgoing model (Gemini 3.1 Flash-Lite) retires.

**What shipped (≤3 sentences):** Update since 2026-10-26 (prior tracked change: Conversations' voice backend moved to ElevenLabs Eleven v4 Turbo). Epic added a new language-model backend for UEFN's Conversations NPC-dialogue system — `gemma-4-26b-npc-v1`, a version of Google's Gemma 4 26B A4B model that Epic fine-tuned on simulated (non-player) conversations for NPC dialogue — as an opt-in alternative to the existing Gemini 3.1 Flash-Lite backend ahead of a mandatory March 2027 cutover.
**What research it translates (≤3 sentences):** The base model is Google DeepMind's openly published Gemma 4 family (arXiv:2607.02770), a decoder-only transformer line spanning five sizes (E2B through 31B) with a "thinking mode." Epic's post describes its own NPC-dialogue fine-tune but does not cite or publish a paper for that fine-tuning work specifically.
**Practical significance (≤3 sentences):** Epic reports a median voice-to-reply latency of 1 second versus 1.8 seconds for the outgoing model in its internal tests, plus higher internal scores for staying in-character and fewer repetitive replies — Epic's own, independently unverified benchmarks. Epic frames this as making UEFN's AI NPCs feel more responsive in published Fortnite/UEFN experiences without any change required to existing personas, prompts, or Verse code.
**Engineering details (≤3 sentences):** The new model is selected per-NPC from a dropdown on the Persona Modifier in UEFN's Conversations tool; existing personas, prompts, Verse code, and struct definitions carry over unchanged, though Epic warns that prompts tuned for Gemini may need revision. Epic also reports its internal structured-output error rate fell from 8% to 6% under the new model.
**Limitation / caveats (≤3 sentences):** Epic names Google's Gemma 4 as the base model but discloses no hosting/serving details beyond that, and gives only internal, non-independent benchmark figures with the caveat that real-world latency varies with player location and service load. Creators must manually test and possibly rewrite prompts before the automatic March 1, 2027 cutover, when the Gemini-based model is retired entirely.

---

### Announced only (not yet usable)
- none

Near-misses: NVIDIA developer-blog post "How to Run NVIDIA Cosmos 3 on Local AI Devices Using Hugging Face Diffusers" (2026-11-24) — an open-weights/local-inference tutorial on the already-tracked Cosmos 3 line, not a new product surface, per product-criteria.md's exclusion of open-weights/Diffusers demos; NVIDIA's "Path of Exile 2 GeForce and RTX Spark Game Ready Driver Released" (2026-12-01) — could not confirm it adds a new DLSS generation/feature beyond the already-tracked DLSS 4.5 line, so treated as "one more game" rather than a reportable item; Roblox newsroom post "Building The Next Era of Creation on Roblox" (2026-11-13, outside the 7-day window) — a vision/recap piece naming existing tools (Build, Studio MCP server, Assistant, Cube) with no new product announced.
Verification: every item above was checked against its stated primary source (both fetched directly and read in full); roughly 25 primary/source pages were fetched across NVIDIA, Epic/Unreal, Roblox, Unity, Adobe, Alibaba Cloud, ByteDance Seed, Kuaishou Kling, PlayStation Blog, and Tencent surfaces during this run. Could not reach: blog.adobe.com's Substance-3D topic tag page (404) and 3d.hunyuan.tencent.com (returned an empty JS shell) — covered via each company's alternate primary pages instead (Adobe's main blog feed; Tencent Cloud's Hunyuan product/docs page, checked in a prior run) — so near-term Adobe Substance 3D and Tencent Hunyuan 3D consumer-site updates in this exact window carry a slightly lower confidence of completeness than the other surfaces.
