**[B04] ERNIE-Wizshot-ME-2.0 (文心一镜微表情大模型 2.0)**
- **Company:** Baidu
- **Status:** GA (self-serve API) · **Released:** documentation last updated 2026-12-11 (no separate launch date stated) · **New**
- **Surface:** Cloud API (Baidu Qianfan)
- **Primary source:** <https://cloud.baidu.com/doc/qianfan-api/s/zmxea96va>
- **Underlying research:** no traceable paper
- **Availability:** Self-serve POST/GET REST endpoints on Qianfan; no stated price, plan tier, or waitlist.

**What shipped:** Baidu added ERNIE-Wizshot-ME-2.0 to its Qianfan cloud catalog, alongside the existing ERNIE-Wizshot-ME (first_seen 2026-11-30) and ERNIE-Wizshot-R1. The documented task takes one text description, 1-9 storyboard reference images, and up to 3 reference audio clips (≤30s each), producing a 4-to-16-second clip at 16:9, 9:16, or auto aspect ratio.
**What research it translates:** No traceable paper; Baidu's documentation describes only API parameters, with no cited method.
**Practical significance:** The original ERNIE-Wizshot-ME takes one reference headshot plus one voice sample for a single talking-head clip. ME-2.0's parameters — multiple storyboard images plus multiple audio clips in one call — extend this toward multi-shot sequences assembled from several references, per Baidu's own parameter list.
**Engineering details:** Two REST endpoints (create/query task). Inputs: text prompt up to 7,000 characters; 1-9 storyboard images; up to 3 reference audio clips (wav/mp3, ≤30s); output 4-16s at 16:9/9:16/auto.
**Limitation / caveats:** No pricing or explicit GA/beta label is stated; the 2026-12-11 date is the documentation page's own last-edit timestamp, not a confirmed model-launch date.
