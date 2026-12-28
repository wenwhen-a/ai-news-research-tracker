**[B07 · Update] Kling 4.5 Preview / Kling 4.0 Flash — new platform availability on Alibaba Cloud Model Studio**
- **Company:** Kuaishou (Kling), surfaced via Alibaba Cloud Model Studio — flagged as a third-party model hosted on a tracked company's cloud
- **Status:** GA (on Model Studio) · **Released:** 2026-12-25 · **Update** (since first_seen 2026-12-14 Kling 4.5 Preview / 2026-11-16 Kling 4.0 Flash)
- **Surface:** Alibaba Cloud Model Studio Open API, Beijing and Singapore regions
- **Primary source:** <https://help.aliyun.com/zh/model-studio/newly-released-models> (2026-12-25 entries: kling-v4.5-preview-video-generation, kling-v4-flash-video-generation, kling-v4-flash-omni-reference-video-generation)
- **Underlying research:** No traceable paper (Kling model line has no public arXiv report found)
- **Availability:** Self-serve Open API on Alibaba Cloud Model Studio in both Beijing and Singapore, in addition to Kling's own klingai.com/API.

**What shipped:** Update since 2026-12-14 (Kling 4.5 Preview) and 2026-11-16 (Kling 4.0 Flash): three Kling video models (4.5 Preview, 4.0 Flash, 4.0 Flash Omni-reference) became available through Alibaba Cloud Model Studio's Open API on Dec 25, extending distribution beyond Kling's own site/API.
**What research it translates:** No traceable paper for the Kling 4.x line.
**Practical significance:** Developers already using Alibaba Cloud Model Studio for other models can now call Kling 4.5 Preview/4.0 Flash without a separate Kuaishou account, widening Kling's enterprise/developer reach in China and Singapore; the multi-image reference feature improves character/product consistency for image-to-video workflows.
**Engineering details:** Image-to-video now accepts up to 9 reference images via the `refer_image` parameter; the Model Studio listings mirror Kling's existing resolution/duration specs (480p drafts, 1080p finals, 3–45s).
