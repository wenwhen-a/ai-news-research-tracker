**[B01] PixVerse V7 (text-to-video / image-to-video / reference-to-video) on Alibaba Cloud Model Studio**
- **Company:** PixVerse / AIsphere (flag: borderline — not itself a tracked company; surfaced via Alibaba Cloud Model Studio's own catalog)
- **Status:** GA · **Released:** 2026-12-15 · **New**
- **Surface:** Cloud API (Alibaba Cloud Model Studio / Bailian model catalog, Beijing region)
- **Primary source:** <https://help.aliyun.com/zh/model-studio/newly-released-models>
- **Underlying research:** no traceable paper (PixVerse's own "OmniCore" architecture claim appears only in its marketing blog, with no linked arXiv paper or technical report)
- **Availability:** Three callable model IDs added to Alibaba Cloud Model Studio's "newly released models" catalog on 2026-12-15: `pixverse/pixverse-v7-t2v`, `pixverse/pixverse-v7-it2v`, `pixverse/pixverse-v7-r2v`. All three support 3–60 second clips, optional native audio, and 480P–2K output; Beijing region only per the catalog page.

**What shipped:** Alibaba's Model Studio (Bailian) added three PixVerse V7 video-generation endpoints to its self-serve model catalog on 2026-12-15, covering text-to-video, image-to-video and reference-to-video.
**What research it translates:** PixVerse's own announcement (not a peer-reviewed source) attributes V7 to "PixVerse OmniCore," described as a unified generative backbone handling multiple generation/editing tasks without routing between task-specific models.
**Practical significance:** Developers using Alibaba Cloud's Model Studio can now call PixVerse V7 directly alongside Alibaba's own Wan/HappyWan video models and Tripo's 3D tools.
**Engineering details:** The three endpoints share duration (3–60s), audio, and resolution (480P–2K) support per the Model Studio catalog entry; no further per-endpoint documentation was available there.
