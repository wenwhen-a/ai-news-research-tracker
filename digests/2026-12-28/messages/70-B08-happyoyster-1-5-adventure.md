**[B08 · Update] HappyOyster 1.5 "Adventure"**
- **Company:** Alibaba (ATH Innovation Business Group / Model Studio) — borderline unit, flagged
- **Status:** Public beta/preview · **Released:** 2026-12-22 · **Update** (since first_seen 2026-09-19, happyoyster-1.0-adventure)
- **Surface:** Alibaba Cloud Model Studio Open API (Beijing + Singapore regions)
- **Primary source:** <https://help.aliyun.com/zh/model-studio/newly-released-models> (entry dated 2026-12-22, model id happyoyster-1.5-adventure)
- **Underlying research:** No traceable paper (HappyOyster has no public technical report found)
- **Availability:** Open API via Model Studio, both Beijing and Singapore/international regions; same self-serve access tier as the 1.0 release, version bump to 1.5.

**What shipped:** Update since 2026-09-19: the real-time interactive world model's "Adventure" mode moved from version 1.0 to 1.5, adding selectable 480p/720p output, preset character actions (waving, item pickup), natural-language control of scenes/characters, and a session-length extension from 2 to 10 minutes.
**What research it translates:** No traceable paper; HappyOyster is positioned by Alibaba's ATH unit as a real-time interactive world model product line without an associated arXiv report found.
**Practical significance:** Longer sessions (10 vs. 2 minutes) and natural-language scene/character control make the interactive demo usable for longer creative or marketing sessions; still a gray-test/preview-tier API per Model Studio's own listing style.
**Engineering details:** Resolution is now selectable (480p/720p) rather than fixed; preset gesture/action support (wave, pick up items) is additive to the existing Adventure-mode action set (sprint, jump, mount, etc.) documented at the 1.0 release.
