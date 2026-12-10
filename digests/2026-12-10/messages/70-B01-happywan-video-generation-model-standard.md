**[B01] HappyWan (video generation model, standard + prime variants)**
- **Company:** Alibaba (ATH Innovation Business Group / Model Studio) — flagged borderline: general video generation, not itself 3D, a world model, character animation, or an engine feature; adjacent to Alibaba's already-tracked Wan 3.0 and HappyOyster (world model) lines
- **Status:** GA · **Released:** 2026-12-07 · **New**
- **Surface:** Cloud & API (Alibaba Cloud Model Studio)
- **Primary source:** <https://www.alibabacloud.com/help/en/model-studio/happywan>
- **Underlying research:** no traceable paper (no arXiv paper or technical report found; third-party reporting, unconfirmed by Alibaba, says the model merges the Wan and HappyHorse/ATH teams)
- **Availability:** Self-serve via Alibaba Cloud Model Studio API, listed 2026-12-07, page last updated 2026-12-08. Regions: China (Beijing), Singapore (International scope), Japan (Tokyo), Germany (Frankfurt), US (Virginia), Hong Kong (Global scope). No waitlist or invite marker. Two model IDs: happywan (standard) and happywan-prime (faster).

**What shipped:** Alibaba Cloud Model Studio added HappyWan, described on its official page as "an all-in-one reference video generation model (standard version)" supporting text-to-video, image-to-video (first frame, last frame, or first+last frames), reference-to-video, and video extension, with output at 480P/720P/1080P and videos up to 45 seconds.
**What research it translates:** No traceable paper.
**Practical significance:** Developers can call the model via the Model Studio API at official per-second list prices (480P $0.041256, 720P $0.082513, 1080P $0.165025 in most regions; Singapore $0.05/$0.10/$0.20) to generate up to 45-second single-pass videos from text, image, or reference inputs plus extension — longer than Alibaba's existing Wan 3.0 (30 seconds).
**Engineering details:** Two model IDs: happywan (standard) and happywan-prime (faster, same capabilities).
