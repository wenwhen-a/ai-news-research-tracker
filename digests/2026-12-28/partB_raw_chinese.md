# Part B raw — Chinese company group (Tencent / ByteDance / miHoYo-HoYoverse / NetEase / Alibaba / Baidu / Kuaishou)
Window: 2026-09-29 to 2026-12-28 (new products) · Update check window: 2026-12-21 to 2026-12-28

## Seedance 2.6 (flagship + Flash)
- **Company:** ByteDance (Volcano Engine / Doubao)
- **Status:** GA · **Released:** 2026-12-16 · **New**
- **Surface:** Volcano Engine / Doubao model catalog (video generation), CapCut (consumer rollout)
- **Primary source:** https://www.volcengine.com/product/doubao (lists "Doubao-Seedance-2.6" and "Doubao-Seedance-2.6-flash" alongside 2.5/2.0 as live catalog entries, no waitlist language)
- **Underlying research:** No arXiv report found for 2.6 specifically; predecessor architecture documented in arXiv:2604.14148, "Seedance 2.0: Advancing Video Generation for World Complexity" (Team Seedance, submitted 2026-04-15)
- **Availability:** Listed on Volcano Engine's official Doubao model page as flagship and Flash variants; trade press (TechNode, pandaily, WaveSpeedAI) reported the API as "not yet callable" and CapCut listing it "coming soon" as of the Dec 16 unveiling, but the official catalog page (fetched 2026-12-28) now shows both live without an invite/waitlist marker.

**What shipped (≤3 sentences):** ByteDance's Volcano Engine unveiled Seedance 2.6 and a faster Seedance 2.6 Flash variant at its FORCE 2026 conference in Shanghai on Dec 16, improving video editing and extension over Seedance 2.5. Per third-party benchmark trackers (Artificial Analysis), 2.6 ranks second in image-to-video and third in text-to-video/video-editing categories. Reported specs (unconfirmed by ByteDance directly): 4–30 second clips, up to 4K for the flagship, 720p/1080p for Flash.

**What research it translates (≤3 sentences):** No 2.6-specific paper is published yet; the model line's prior technical report (Seedance 2.0, arXiv:2604.14148) describes a unified text/image/audio-to-video architecture aimed at "world complexity" — multi-shot consistency and physically plausible motion — which 2.6 is a direct iteration of per company statements.

**Practical significance (≤3 sentences):** Developers and Volcano Engine/BytePlus customers get a materially stronger video model in the same API family as 2.5, with CapCut as the first consumer surface; this replaces 2.5 as ByteDance's flagship commercial video-generation offering.

**Engineering details (≤3 sentences):** Two SKUs (flagship, Flash) mirror the 2.0/2.5 pattern of a full-quality and a cost/latency-optimized tier; company-run blind Elo comparisons against 2.5 reportedly covered six categories (editing, extension, creativity, etc.), per trade coverage of the FORCE keynote — not an official benchmark page.

**Limitation / caveats (≤3 sentences):** No official ByteDance blog post for 2.6 was locatable (only the Seedance 2.0/2.5 posts exist on seed.bytedance.com); exact pricing, max duration, and resolution ceilings are only confirmed via the live catalog listing, not a dedicated announcement page, so treat granular specs as provisional. Seedance 3.0 was teased as "coming soon" at the same event with no date.

---

## HappyOyster 1.5 "Adventure" (update)
- **Company:** Alibaba (ATH Innovation Business Group / Model Studio) — borderline unit, flagged
- **Status:** Public beta/preview · **Released:** 2026-12-22 · **Update** (since first_seen 2026-09-19, happyoyster-1.0-adventure)
- **Surface:** Alibaba Cloud Model Studio Open API (Beijing + Singapore regions)
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models (entry dated 2026-12-22, model id happyoyster-1.5-adventure)
- **Underlying research:** No traceable paper (HappyOyster has no public technical report found)
- **Availability:** Open API via Model Studio, both Beijing and Singapore/international regions; same self-serve access tier as the 1.0 release, version bump to 1.5.

**What shipped (≤3 sentences):** Update since 2026-09-19: the real-time interactive world model's "Adventure" mode moved from version 1.0 to 1.5, adding selectable 480p/720p output, preset character actions (waving, item pickup), natural-language control of scenes/characters, and a session-length extension from 2 to 10 minutes. This is a version upgrade on the same Open API endpoint family, not a new product.

**What research it translates (≤3 sentences):** No traceable paper; HappyOyster is positioned by Alibaba's ATH unit as a real-time interactive world model product line without an associated arXiv report found in this search.

**Practical significance (≤3 sentences):** Longer sessions (10 vs. 2 minutes) and natural-language scene/character control make the interactive demo usable for longer creative or marketing sessions; still a gray-test/preview-tier API per Model Studio's own listing style.

**Engineering details (≤3 sentences):** Resolution is now selectable (480p/720p) rather than fixed; preset gesture/action support (wave, pick up items) is additive to the existing Adventure-mode action set (sprint, jump, mount, etc.) documented at the 1.0 release.

**Limitation / caveats (≤3 sentences):** Alibaba Cloud's own release-notes page is the only source for the 1.5 bump — no dedicated happyoyster.cn blog post for 1.5 was found in this search, so feature wording is taken verbatim from the Model Studio changelog table.

---

## Kling 4.5 Preview / Kling 4.0 Flash — new platform availability on Alibaba Cloud Model Studio (update)
- **Company:** Kuaishou (Kling), surfaced via Alibaba Cloud Model Studio — flagged as third-party model hosted on a tracked company's cloud
- **Status:** GA (on Model Studio) · **Released:** 2026-12-25 · **Update** (since first_seen 2026-12-14 Kling 4.5 Preview / 2026-11-16 Kling 4.0 Flash)
- **Surface:** Alibaba Cloud Model Studio Open API, Beijing and Singapore regions
- **Primary source:** https://help.aliyun.com/zh/model-studio/newly-released-models (2026-12-25 entries: kling/kling-v4.5-preview-video-generation, kling/kling-v4-flash-video-generation, kling/kling-v4-flash-omni-reference-video-generation)
- **Underlying research:** No traceable paper (Kling model line has no public arXiv report found)
- **Availability:** Self-serve Open API on Alibaba Cloud Model Studio in both Beijing and Singapore, in addition to Kling's own klingai.com/API; separately, Kling's own API changelog added a 2026-12-25 feature (multi-image reference, up to 9 `refer_image` inputs, plus new "Kling Skills" for prompt generation) to Kling 4.5 Preview.
- **Note:** This is a material "new platform availability" change for already-tracked Kling products per the tracker's update criteria (new cloud distribution channel), not a new underlying model.

**What shipped (≤3 sentences):** Update since 2026-12-14 (Kling 4.5 Preview) and 2026-11-16 (Kling 4.0 Flash): three Kling video models (4.5 Preview, 4.0 Flash, 4.0 Flash Omni-reference) became available through Alibaba Cloud Model Studio's Open API on Dec 25, extending distribution beyond Kling's own site/API. Separately, Kling's own API changelog added multi-image reference (up to 9 images) and new "Skills" (prompt generation/optimization, video-intro optimization) to Kling 4.5 Preview on Dec 25.

**What research it translates (≤3 sentences):** No traceable paper for the Kling 4.x line.

**Practical significance (≤3 sentences):** Developers already using Alibaba Cloud Model Studio for other models can now call Kling 4.5 Preview/4.0 Flash without a separate Kuaishou account, widening Kling's enterprise/developer reach in China and Singapore; the native multi-image reference feature improves character/product consistency for image-to-video workflows.

**Engineering details (≤3 sentences):** Image-to-video now accepts up to 9 reference images via the `refer_image` parameter (per Kling's own API changelog); the Model Studio listings mirror Kling's existing resolution/duration specs (480p drafts, 1080p finals, 3–45s).

**Limitation / caveats (≤3 sentences):** This is a distribution/platform change rather than a model capability jump; Kling's full (non-preview) 4.5 release remains pending per Kling's own blog ("more complete Kling 4.5, stay tuned").

---

### Announced only (not yet usable)
- Seed-World 1.0 Preview (豆包世界模型) · ByteDance (Volcano Engine/Doubao) · 2026-12-16 · invitation-only, API access only via account manager application — https://technode.com/2026/12/16/bytedance-unveils-seed-world-model-for-interactive-virtual-environments/ (trade press; no seed.bytedance.com or volcengine.com page found confirming self-serve access — checked both, neither mentions Seed-World)
- MagicLomix (unified game-engine/DCC/generative-model workspace) · Tencent Games Central Tech · demoed SIGGRAPH Asia 2026 (Dec 1–4, Kuala Lumpur) · no release date, no primary tencent.com page found — https://cogconnected.com/2026/12/tencent-games-central-tech-in-the-spotlight-at-siggraph-asia-2026-bringing-advanced-graphics-research-into-game-production/
- Motus Rigging V3.0 Agent · Tencent Games Central Tech · demoed SIGGRAPH Asia 2026, described as "slated for release soon," no date — same source as above
- Motus Video Motion Capture V2.0 (improved finger articulation, camera-occlusion handling) · Tencent Games Central Tech · demoed SIGGRAPH Asia 2026, "will soon add," no date — same source as above
- Hy-World 3 (Tencent Hunyuan 3D world model, successor to Hy-World 2.x) · Tencent Hunyuan · reported ~2026-12-22, technical report submitted to arXiv 2026-12-21 ("Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation") — https://pandaily.com/tencent-hunyuan-hy-world-3-navigable-editable-3d-worlds and https://technode.com/2026/12/23/tencent-launches-hy-world-3-to-turn-images-into-editable-3d-worlds/ ; **could not verify a working primary Tencent product page this run** — hunyuan.tencent.com, 3d.hunyuan.tencent.com and 3d-models.hunyuan.tencent.com/world/ all returned empty/JS-only content to WebFetch, so GA/beta vs. announced-only status remains unconfirmed from a primary source despite being already tracked (first_seen 2026-12-25)

Near-misses: Baidu Apollo World (具身世界模型), disclosed 2026-11-03 — a world model for physical AI / autonomous driving (Robotaxi validation), domain borderline for this tracker's game/3D/character focus, listed as near-miss rather than a tracked item (https://www.news.cn/tech/20261104/38e7bae3b4094da796b3f51e2252cefe/c.html, trade press); ERNIE 5.5 Flash Preview's text-to-3D/Blender-CAD capability (announced 2026-11-11) — a general-purpose LLM feature, not a dedicated 3D product surface, so kept as near-miss only.

## Checked for update, no material change found in 2026-12-21–2026-12-28 window
(URLs re-fetched against the already-tracked list; dates/content inspected, no version bump, tier change, or new platform/pricing found in this window)
- Tencent Hy3D 3.6 / Hy3D 3.6 flash / Hy3D PolyGen 3.0 — https://cloud.tencent.com/act/pro/hy3d and https://cloud.tencent.com/product/hunyuan still show Hy3D 3.6 / PolyGen 3.0 as the latest; `Hy3D_3-6` act page link now 404s (possible expired promo URL, worth re-checking next run)
- ByteDance Seed3D 3.0 — seed.bytedance.com post still dated 2026-12-14, no newer version referenced
- ByteDance Seedream 5.5 — post dated 2026-11-09 (earlier than the first_seen label of 2026-11-23), no update found; a "Pro version" is mentioned as upcoming with no date
- Kuaishou Kling 4.5 Preview blog post — still dated 2026-12-14, "full release" still pending; see the separate update item above for the Dec 25 API-changelog feature add
- Kuaishou Kling 4.0 (full launch), Kling 4.0 Flash, Kling Image 4.0, Kling Video Commerce — api.md changelog shows no entries for these specific items in the Dec 21–28 window (latest unrelated entries are Dec 25/Dec 15/Dec 1 as listed above)
- Baidu ERNIE-Wizshot-ME-2.0 — doc page shows "更新时间：2026-12-23" but no described content change; ERNIE-Wizshot-ME (v1) doc page dated 2026-11-23, unchanged
- Alibaba HappyWan (standard + prime) — alibabacloud.com/help page dated 2026-12-17, no newer version; Model Studio release list shows happywan-prime-us added 2026-12-08 (before window)
- Alibaba Cloud Tripo 3D pipeline tools — no Tripo entries found in the Model Studio release-notes list for Sept 29–Dec 28, 2026 beyond the original 2026-10-27 entry
- Tencent Hunyuan 3D Cloud API (HY-3D 3.1) — cloud.tencent.com/product/hunyuan still lists HY-3D-3.1 only in a free-quota footnote, superseded by 3.6 on the same page (already captured under Hy3D 3.6)
- Tencent Motus / MagicDawn / GIGA — magicdawn.tencent.com shows no dated news/changelog entries; Gamescom-era (Aug 2026) description unchanged; see Announced-only section for SIGGRAPH Asia (Dec 1–4) previews of successor features
- Alibaba Wan 3.0 — no primary tongyi/Model Studio update found dated in the window; wan3.0-video / wan3.0-video-prime Singapore global-deployment entries are dated 2026-12-07, before the window
- NetEase 《逆水寒：新世界》 character rendering upgrade — h.163.com announcement page covers the June 26, 2026 update and teases a Dec 25, 2026 "New Year" version with a concert, but no character-rendering-specific changelog was found confirming a Dec 21–28 content drop beyond that general mention
- Alibaba HappyOyster 1.0 (directing/acting modes) — no dated update found for these specific modes in the window; only the Adventure mode moved to 1.5 (see update item above)

miHoYo/HoYoverse and NetEase fresh search: No dated 2026 tech-blog or dev-talk post was found on hoyoverse.com or fuxi.163.com themselves in this search; all located material was third-party coverage of SIGGRAPH Asia 2026 (which covered Tencent, not miHoYo/NetEase) or a Dec 2025 NetEase Fuxi conference talk on 3D AIGC (outside this 90-day window). This is a coverage gap, not a confirmed absence of activity — official hoyoverse.com and fuxi.163.com tech-blog sections were not directly browsable via search in the calls available this run.

Verification: All items above were checked against a primary company source where one could be located and fetched (Volcano Engine's Doubao catalog page, Alibaba Cloud Model Studio release-notes page, Kuaishou's own API changelog, Tencent Cloud product pages, Baidu Qianfan API docs). Where no primary source could be reached or found (Seed-World 1.0 Preview, Hy-World 3, MagicLomix, Motus Rigging V3.0/Video MoCap V2.0), items are explicitly held in the Announced-only list and flagged as trade-press-sourced rather than being promoted to GA/beta. ~38 web calls used against the ~40 cap.
