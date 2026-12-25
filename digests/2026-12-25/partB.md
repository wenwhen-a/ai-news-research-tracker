# Part B — Research → Product
Window: last 90 days (2026-09-26 to 2026-12-25). Light check (Friday; ~10 primary surfaces for the last 7 days — NVIDIA developer blog/GeForce news, Unreal Engine news/blog/UEFN release notes, Unity news, Roblox newsroom/devforum, Adobe blog, Tencent Hunyuan, ByteDance Volcano Engine/Seed, Alibaba Model Studio, Kuaishou Kling release notes, PlayStation Blog). Products: 1 new, 1 updated (flagged).

---
## Hy World 3 — text/image/panorama-to-navigable, editable 3D world generator
- **Company:** Tencent (Hunyuan)
- **Status:** Public beta/preview (stated online trial entrance; GA vs. gated access not independently confirmed — the live product page is JS-rendered and could not be fetched directly) · **Released:** 2026-12-22 · **New**
- **Surface:** Web app — Tencent Hunyuan 3D (3d.hunyuan.tencent.com)
- **Primary source:** Tencent's own announcement, as referenced by secondary outlets (e.g. https://pandaily.com/tencent-hunyuan-hy-world-3-navigable-editable-3d-worlds); a direct hunyuan.tencent.com/3d.hunyuan.tencent.com bulletin URL could not be independently resolved this check — primary-source confirmation is partial.
- **Underlying research:** arXiv paper "Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation," submitted 2026-12-21 by the Hy-World Team (arXiv:2612.34622, already tracked in Part A, first reported 2026-12-23)
- **Availability:** Stated public "online trial entrance" (在线体验入口); no pricing or waitlist/invite mentioned in secondary coverage, but this could not be confirmed directly from Tencent's own page this check.

**What shipped (≤3 sentences):** Hy World 3 generates an explorable, editable 3D world from text, one or more reference images, or a panorama, via three stages: a generator that produces an 8K panorama and novel views, a reconstructor that builds a 3D Gaussian scene from those views, and a composer that uses coding agents plus Tencent's own Hy3D mesh model to separate objects from the background so they can be individually repositioned (e.g. moving a chair without rebuilding the room).
**What research it translates (≤3 sentences):** Directly productizes the Hy World 3 paper (Part A, arXiv:2612.34622), itself an iteration on Tencent's earlier Hy-World 2 world-generation line.
**Practical significance (≤3 sentences):** Tencent states (self-reported, not independently verified) that human evaluation scored Hy World 3 at 3.07/5 versus 2.71 for its own prior Hy World 2.1 and 1.50 for a competing model (Lyra 2.0), positioning it as an upgrade over Tencent's previous 3D-world-generation model.
**Engineering details (≤3 sentences):** Three-stage pipeline (generator → reconstructor → composer); scene decomposition and object-level editing is handled by coding agents working with Tencent's Hy3D mesh model; produces 3D Gaussian scenes from an 8K panorama and synthesized novel views.
**Limitation / caveats (≤3 sentences):** Tencent's own evaluation reports geometric quality as the weakest dimension; this check could not directly verify the live product page's access model, so the "Public beta/preview" tier above is provisional pending direct primary-source confirmation.

### Announced only (not yet usable)
(none newly found this run)

Near-misses: 1 — Kling 4.5 Preview and Kling 4.0 Flash (incl. Omni Reference) becoming directly callable on Alibaba Cloud Model Studio (2026-12-25, https://help.aliyun.com/zh/model-studio/newly-released-models). Not counted as a Part B update: the underlying models (Kuaishou's Kling 4.5 Preview, first_seen 2026-12-14; Kling 4.0 Flash, first_seen 2026-11-16) are unchanged — this is a new third-party cloud distribution listing, not a tier change, new version, or new platform/region/pricing change to the product itself. Flagged borderline for the same reason the existing PixVerse-on-Alibaba-Cloud entry is flagged: Kuaishou, not Alibaba, built the model.

Verification: every item above was checked against its stated primary source (Tencent/secondary-outlet announcement for Hy World 3; Alibaba Cloud Model Studio's own release-notes page for the Kling near-miss); surfaces with nothing qualifying in the 2026-12-18 to 2026-12-25 window were NVIDIA developer blog/GeForce news, Unreal Engine/UEFN release notes, Unity, Roblox newsroom/devforum, Adobe blog, ByteDance Volcano Engine/Seed, and PlayStation Blog (all either pre-window or already tracked with no new in-window change).
