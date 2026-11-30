## ERNIE-Wizshot-ME (文心一镜微表情大模型)
- **Company:** Baidu
- **Status:** GA · **Released:** 2026-11-11 · **New**
- **Surface:** cloud API (enterprise/paid)
- **Primary source:** https://cloud.baidu.com/doc/qianfan-api/s/8mwbylac7 (listed/priced at https://cloud.baidu.com/product-s/qianfan_home)
- **Underlying research:** no traceable paper
- **Availability:** Baidu AI Cloud Qianfan platform, API key auth, pay-per-second (¥0.7/sec list price for 1080p video generation); announced for "enterprise customers and partners," no invite/whitelist language found on the API docs themselves

**What shipped (≤3 sentences):** Baidu shipped ERNIE-Wizshot-ME, a video-generation API that takes a reference headshot image plus a 10–60s voice sample and produces a 4–15 second, 1080p video of that person speaking a scripted line, with per-line controls for emotional trajectory, facial-expression/body "performance," and voice delivery (rate/pitch/tone). It supports up to 10 characters and multi-shot storyboards (camera movement + framing) in one request, aimed at podcast- and short-drama-style content. It launched alongside Baidu's ERNIE-5.5-Flash-Preview and a "Flash deep-thinking" model at Baidu World 2026 (Nov 11–12, 2026).
**What research it translates (≤3 sentences):** The product packages talking-head/portrait animation and audio-and-text-driven facial-expression/body-performance generation into a production API with explicit expression and camera controls. Neither Baidu's own API docs nor the launch coverage cite a specific arXiv paper; it is framed as part of the general ERNIE multimodal family.
**Practical significance (≤3 sentences):** Baidu states (via its Baidu World 2026 announcement, reprinted by Xinhua/STDaily) that the model performs at an "industry-leading level" for podcast and short-drama use cases and claims generation costs roughly 50% below an unspecified "industry average," with a faster variant able to render near real-time (about 1 minute of output per minute of compute). These are Baidu's own, independently unverified claims.
**Engineering details (≤3 sentences):** The endpoint (`POST /v2/mm/ernie/ernie-wizshot-me`) takes 1–10 `personas` (each an avatar image + WAV voice sample), organized into `shots` carrying camera-movement/framing images, with each line ("segment") specifying dialog text (4–16s), an `emotion` trajectory, optional `performance` (expression/body) and `voice_settings`, and support for overlapping speech (interruption, simultaneous, paralinguistic reaction). A separate query-task endpoint retrieves the rendered output via `task_id`.
**Limitation / caveats (≤3 sentences):** No independent benchmark was found; the API docs give no resolution spec beyond "1080p" and no explicit GA/beta label, though the live priced endpoint with full parameter docs and a task-query flow indicates GA rather than invite-only. Each line is capped at 16 seconds, and the `film` scene-type mode is explicitly marked experimental (vs. the default `podcast` mode).

## Kling Video Commerce
- **Company:** Kuaishou (Kling)
- **Status:** GA · **Released:** 2026-09-07 · **New**
- **Surface:** cloud API + Agent workflow
- **Primary source:** https://kling.ai/document-api/updates/api.md
- **Underlying research:** no traceable paper
- **Availability:** Callable via API and via Kling's "Agent" workflow per Kling's own changelog; no invite/whitelist language in the entry

**What shipped (≤3 sentences):** Kuaishou added "Video Commerce" to the Kling API: a talking-head generator that turns a character/presenter image plus a voiceover script into a spokesperson-style video, with an added product-promotion workflow when product images/assets are supplied.
**What research it translates (≤3 sentences):** This is an applied, commerce-targeted extension of Kling's audio/text-driven character and facial-animation video-generation stack (the same underlying line as Kling's Omni Reference and AI Avatar features) rather than a new model; Kling's changelog cites no underlying paper.
**Practical significance (≤3 sentences):** Kuaishou positions this as letting a merchant generate a talking spokesperson/product video without filming, reachable by direct API call or an automated "Agent" workflow — this is Kuaishou's own framing in its changelog, not independently verified.
**Engineering details (≤3 sentences):** Per the changelog, billing is based on total generated video duration (input + output), and the feature is exposed within Kling's existing character-driven video API family alongside AI Avatar and Omni Reference rather than as a standalone model line.
**Limitation / caveats (≤3 sentences):** The public changelog entry is a single terse paragraph with no parameter reference, resolution/duration limits, or standalone pricing table found; a deeper endpoint-level doc page for this specific feature could not be located within the research budget for this sweep.

### Announced only (not yet usable)
- (none new this cycle — GIGA, Tencent's previously-tracked game-playing agent framework, remains Announced-only with no product-surface change found)

### Near-misses
- ERNIE-5.5-Flash-Preview "3D modeling" claim · Baidu · Xinhua/STDaily's reprint of Baidu's Nov 11 2026 press release states the model was specially trained for Blender/CAD text-to-3D modeling, but Baidu's own Qianfan model-catalog listing for ERNIE-5.5-Flash-Preview shows only general text-generation tags (coding/agent/knowledge-work), with no 3D-modeling tag or doc surface found — treated as unconfirmed on a primary product page, Part A candidate instead.
- Seed3D 2.0 · ByteDance · in-scope 3D-generation model (part-level segmentation, URDF export for Isaac Sim, live API on Volcano Engine) but released 2026-04-23, outside the Sept 1–Nov 30, 2026 window; no newer Seed3D version found inside the window.
- "The Hidden Ones: Real-time AI Generation of Kung Fu Motions" (Tencent Games GDC 2026 session) · Tencent · GDC Vault/schedule page returned 403 and could not be verified; unclear whether this is a distinct shipped tool, an extension of the already-tracked Motus pipeline, or a research-only talk.
- Tencent Hunyuan 3D Studio (consumer app at 3d.hunyuan.tencent.com) · Tencent · press reports describe a v1.2 update (upgraded PartGen 1.5, brush-based component splitting, underlying hy-3d-3.1 model) but it is dated January 2026, before the tracking window, and the live site could not be fetched (empty response) to confirm any Sept–Nov 2026 change.

### Companies not fully covered this cycle
miHoYo/HoYoverse and NetEase could not be meaningfully searched beyond the already-tracked items: hoyoverse.com, mihoyo.com, hoyolab.com and game.163.com either returned empty JS-shell pages, a 404, or garbled encoding via WebFetch, and the web-search tool's budget was exhausted mid-sweep (shared across the session) before alternate queries for these two companies could be run. No new candidates or confirmed updates were found for either company this cycle, but coverage should be treated as incomplete rather than a clean negative result.
