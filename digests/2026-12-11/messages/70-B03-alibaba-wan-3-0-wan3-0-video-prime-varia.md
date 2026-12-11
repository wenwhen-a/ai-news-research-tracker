**[B03 · Update] Alibaba Wan 3.0 — wan3.0-video-prime variant and Singapore/international availability**
- **Company:** Alibaba
- **Status:** GA · **Released:** 2026-12-07 · **Update**
- **Surface:** Cloud & API (Alibaba Cloud Model Studio)
- **Primary source:** <https://help.aliyun.com/zh/model-studio/newly-released-models>
- **Underlying research:** likely builds on Alibaba's open Wan video-generation model line (arXiv:2503.20314, "Wan: Open and Advanced Large-Scale Video Generative Models"); no distinct Wan 3.0 paper confirmed.
- **Availability:** Alibaba Cloud Model Studio API, Beijing (China) and Singapore (international) regions.

**What shipped:** Update since 2026-09-21: Alibaba Cloud Model Studio added a faster "wan3.0-video-prime" variant of the already-GA Wan 3.0 video model (same capability set as wan3.0-video, up to 30-second multimodal reference-to-video) and, per its own release log dated 2026-12-07, confirmed standard and prime availability in the Singapore (international) Model Studio region alongside the existing Beijing listing.
**What research it translates:** World-model-adjacent large-scale video generation (multimodal text/image/video/audio-conditioned video synthesis), now offered in a lower-latency inference variant.
**Practical significance:** Extends Wan 3.0's commercial reach to international (non-China) Model Studio customers and adds a speed-tier option, relevant to studios wanting faster iteration on video-generation-based prototyping.
**Engineering details:** wan3.0-video-prime matches wan3.0-video's capability set (text-to-video, image-to-video, reference-to-video) at faster task completion; both support up to 30-second output per Alibaba's documentation.
