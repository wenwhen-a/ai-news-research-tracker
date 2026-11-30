**[B02] ERNIE-Wizshot-ME (文心一镜微表情大模型)**
- **Company:** Baidu
- **Status:** GA · **Released:** 2026-11-11 · **New**
- **Surface:** Cloud API (enterprise/paid)
- **Primary source:** <https://cloud.baidu.com/doc/qianfan-api/s/8mwbylac7> (priced at <https://cloud.baidu.com/product-s/qianfan_home>)
- **Underlying research:** no traceable paper
- **Availability:** Baidu AI Cloud Qianfan platform, API key auth, pay-per-second (¥0.7/sec list price for 1080p video generation); announced for "enterprise customers and partners," no invite/whitelist language found on the API docs themselves.

**What shipped:** Baidu shipped ERNIE-Wizshot-ME, a video-generation API that takes a reference headshot image plus a 10–60s voice sample and produces a 4–15 second, 1080p video of that person speaking a scripted line, with per-line controls for emotional trajectory, facial-expression/body "performance," and voice delivery.
**What research it translates:** The product packages talking-head/portrait animation and audio-and-text-driven facial-expression/body-performance generation into a production API with explicit expression and camera controls.
**Practical significance:** Baidu states the model performs at an "industry-leading level" for podcast and short-drama use cases and claims generation costs roughly 50% below an unspecified "industry average," with a faster variant able to render near real-time.
**Engineering details:** The endpoint (`POST /v2/mm/ernie/ernie-wizshot-me`) takes 1–10 `personas` (each an avatar image + WAV voice sample) organized into `shots`, with each dialog "segment" specifying an `emotion` trajectory, optional `performance`, and `voice_settings`, plus support for overlapping/interrupting speech.
