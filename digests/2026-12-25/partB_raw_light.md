## Hy World 3 [NEW]
- Company: Tencent (Hunyuan)
- Status: Public beta/preview (self-serve online trial entrance announced; could not independently verify the live sceneTo3D tool page directly — it renders via JavaScript — so GA vs. gated access is not fully confirmed from the page itself)
- Released: 2026-12-22
- Surface: Web app — Tencent Hunyuan 3D (3d.hunyuan.tencent.com), with a stated online trial entrance ("在线体验入口")
- Primary source: Tencent's own announcement is referenced by multiple outlets (e.g., https://pandaily.com/tencent-hunyuan-hy-world-3-navigable-editable-3d-worlds) as sourced from Tencent's official site/social account; a direct hunyuan.tencent.com/3d.hunyuan.tencent.com bulletin URL could not be independently resolved (page is JS-rendered, WebFetch returned empty content) — treat primary-source confirmation as partial.
- Underlying research: arXiv paper "Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation," submitted 2026-12-21 by the HyWorld Team (exact arXiv ID not confirmed in this check — multiple secondary sources cite the submission but no direct arxiv.org/abs link was found).
- Availability: Described as having a published "online trial entrance" for the public; no explicit mention of pricing or waitlist/invite found in secondary coverage, but independent confirmation from Tencent's own page was not possible this check.
- What shipped (facts, 2-3 sentences): Hy World 3 generates an explorable, editable 3D world from text, one or more reference images, or a panorama. It works via three stages — a generator that produces an 8K panorama and novel views, a reconstructor that builds a 3D Gaussian scene from those views, and a composer that uses coding agents plus Tencent's own Hy3D mesh model to separate objects from the background so they can be individually repositioned (e.g., moving a chair in Blender without rebuilding the room).
- Practical significance (attributed claims, 1-2 sentences): Per the team's own (self-reported, not independently verified) human evaluation cited in press coverage, Hy World 3 scored 3.07/5 versus 2.71 for Tencent's own prior Hy World 2.1 and 1.50 for a competing model (Lyra 2.0), positioning it as an upgrade over Tencent's previous 3D-world-generation model.
- Limitation/caveats (1-2 sentences): Geometric quality was reported as the weakest dimension in Tencent's own evaluation; this check could not directly verify the live product page's access model (open vs. gated), so the "Public beta/preview" tier above should be treated as provisional pending direct primary-source confirmation.

---

## Kling 4.5 Preview and Kling 4.0 Flash (incl. Omni Reference) — now on Alibaba Cloud Model Studio [UPDATE]
- Company: Kuaishou (Kling), surfaced via Alibaba Cloud
- Status: Public beta/preview (Kling 4.5 Preview) / GA (Kling 4.0 Flash) — tier unchanged from existing entries; this update is about availability, not tier
- Released: 2026-12-25
- Surface: Cloud API — Alibaba Cloud Model Studio (Beijing/China region), model IDs kling-v4.5-preview-video-generation, kling-v4-flash-video-generation, kling-v4-flash-omni-reference-video-generation
- Primary source: https://help.aliyun.com/zh/model-studio/newly-released-models
- Underlying research: no traceable paper (consistent with existing Kling entries)
- Availability: Listed as newly released, live, callable models on Alibaba Cloud Model Studio's own release catalog as of 2026-12-25 (Beijing/华北2 region); kling-v4.5-preview supports text-to-video, first-frame, and first-last-frame generation, 1080p final or 480p draft output, 3-45s with audio; kling-v4-flash and kling-v4-flash-omni-reference support text-to-video/first-frame/reference-based generation and video editing, 3-20s 720p output with audio.
- If UPDATE: first_seen in product_seen.json for "Kling 4.5 Preview" was 2026-12-14 (release_date 2026-12-14, via kling.ai); first_seen for "Kling 4.0 Flash API" was 2026-11-16 (release_date 2026-11-04, via kling.ai). What changed: both models are now also directly callable through Alibaba Cloud's Model Studio API catalog (a new cloud-platform surface outside Kling's own kling.ai/API), i.e., availability on a new platform.
- What shipped (facts, 2-3 sentences): Alibaba Cloud Model Studio's "newly released models" page added three Kling video-generation endpoints on 2026-12-25: kling-v4.5-preview-video-generation, kling-v4-flash-video-generation, and kling-v4-flash-omni-reference-video-generation, each with stated resolution/duration/audio specs matching Kling's own published capabilities.
- Practical significance (attributed claims, 1-2 sentences): This gives Alibaba Cloud Model Studio customers direct access to Kuaishou's Kling 4.5 Preview and Kling 4.0 Flash models without going through Kling's own API/website, widening distribution of an already-tracked product to a new cloud marketplace.
- Limitation/caveats (1-2 sentences): This is a third-party cloud distribution listing, not a change to the underlying Kling models themselves; borderline for this tracker since Kuaishou (not Alibaba) built the models — flagged, same pattern as the already-tracked PixVerse-on-Alibaba-Cloud entry.
