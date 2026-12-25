**[B01] Hy World 3 — text/image/panorama-to-navigable, editable 3D world generator**
- **Company:** Tencent (Hunyuan)
- **Status:** Public beta/preview (stated online trial entrance; GA vs. gated access not independently confirmed — the live product page is JS-rendered and could not be fetched directly) · **Released:** 2026-12-22 · **New**
- **Surface:** Web app — Tencent Hunyuan 3D (3d.hunyuan.tencent.com)
- **Primary source:** Tencent's own announcement, as referenced by secondary outlets (e.g. <https://pandaily.com/tencent-hunyuan-hy-world-3-navigable-editable-3d-worlds>); a direct hunyuan.tencent.com/3d.hunyuan.tencent.com bulletin URL could not be independently resolved this check — primary-source confirmation is partial.
- **Underlying research:** arXiv paper "Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation," submitted 2026-12-21 by the Hy-World Team (arXiv:2612.34622, already tracked in Part A, first reported 2026-12-23)
- **Availability:** Stated public "online trial entrance" (在线体验入口); no pricing or waitlist/invite mentioned in secondary coverage, but this could not be confirmed directly from Tencent's own page this check.

**What shipped:** Hy World 3 generates an explorable, editable 3D world from text, one or more reference images, or a panorama, via three stages: a generator that produces an 8K panorama and novel views, a reconstructor that builds a 3D Gaussian scene from those views, and a composer that uses coding agents plus Tencent's own Hy3D mesh model to separate objects from the background so they can be individually repositioned (e.g. moving a chair without rebuilding the room).
**What research it translates:** Directly productizes the Hy World 3 paper (Part A, arXiv:2612.34622), itself an iteration on Tencent's earlier Hy-World 2 world-generation line.
