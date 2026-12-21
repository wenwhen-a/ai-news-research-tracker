**[B03 · Update] HappyOyster 1.0 (快乐生蚝 1.0) — real-time interactive world model**
- **Company:** Alibaba (ATH Innovation Business Group)
- **Status:** Public beta/preview (new version 1.5 announced; API/console surface for 1.5 not yet confirmed) · **Released:** 2026-09-13 · **Update**
- **Surface:** Consumer product (happyoyster.cn)
- **Primary source:** <https://www.happyoyster.cn>
- **Underlying research:** no traceable paper
- **Availability:** v1.0 (Adventure/Directing/Acting modes) remains available via Alibaba Cloud Model Studio Open API. v1.5 was announced via Alibaba's cloud blog with a demo video; the blog post names no API/console surface for v1.5, and a 2026-12-21 check of Model Studio's "newly released models" catalog found no `happyoyster-1.5` entry yet.

**What shipped:** Update since 2026-09-13: on 2026-12-16 Alibaba announced HappyOyster 1.5, adding real-time text-driven control so a user can type prompts to swap characters, choreograph actions or transform the environment mid-session, per <https://www.alibabacloud.com/blog/alibaba-unveils-happyoyster-1-5-world-model-and-qwen-audio-3-1-live-voice-model_603892>.
**What research it translates:** Interactive/controllable world-model generation (text-conditioned scene and character control within a running session); no underlying paper is cited by Alibaba for either 1.0 or 1.5.
**Practical significance:** If and when exposed on an API/console surface, text-driven in-session control would let developers direct a HappyOyster world model without the camera/movement-only controls of v1.0. As published, the announcement links only to a demo video, not a product surface.
**Engineering details:** Alibaba states typed prompts take effect "within seconds" on screen and that session length at full quality rose to 3+ minutes (+50% vs. prior version); no model architecture or hardware detail is given.
