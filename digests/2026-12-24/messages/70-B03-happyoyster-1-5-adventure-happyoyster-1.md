**[B03 · Update] HappyOyster 1.5 "Adventure" (happyoyster-1.5-adventure) · **Update****
- **Company:** Alibaba (ATH Innovation Business Group)
- **Status:** GA (Open API) · **Released:** 2026-12-22 · **Update**
- **Surface:** Cloud API — Alibaba Cloud Model Studio
- **Primary source:** <https://help.aliyun.com/zh/model-studio/newly-released-models>
- **Underlying research:** no traceable paper
- **Availability:** Live, callable Open API in Beijing and Singapore/international regions; no invitation required.

**What shipped:** Update since 2026-11-13 (first_seen for the tracked HappyOyster 1.0 entry): Alibaba Cloud Model Studio's "newly released models" catalog added happyoyster-1.5-adventure as a live, callable world-model Open API, resolving the gap flagged in the prior update ("no Model Studio API/console surface for 1.5 found as of 2026-12-21"). Versus the 1.0 API, the new version adds a choice of 480p or 720p resolution at world creation and new preset interactions (wave, clap, pick up items).
**What research it translates:** Interactive world-model generation (scene/character simulation from a prompt), continuing the HappyOyster line; no paper is cited on the Model Studio catalog page.
**Practical significance:** Alibaba's own catalog page states the update adds natural-language real-time control of scene/character behavior and raises the maximum session length from 2 to 10 minutes, usable today by any Model Studio customer in the listed regions.
**Engineering details:** Accessed as an Open API through Alibaba Cloud Model Studio; available in Beijing and Singapore/international regions; resolution selectable at world-creation time (480p/720p).
**Limitation / caveats:** No separate Alibaba research-blog post found describing the model internals; details are read from the Model Studio catalog page only.
