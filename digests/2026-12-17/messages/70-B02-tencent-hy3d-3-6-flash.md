**[B02] Tencent Hy3D 3.6 flash**
- **Company:** Tencent
- **Status:** GA (web console); API "Coming Soon" · **Released:** ~2026-12-15 (exact date not stated on the product page) · **New**
- **Surface:** Cloud console tool (3D asset generation)
- **Primary source:** <https://cloud.tencent.com/act/pro/Hy3D_3-6>
- **Underlying research:** no traceable paper (fast-tier variant of Hy3D 3.6; the page does not cite a method)
- **Availability:** Usable today via the Tencent Cloud web console ("Try flash now"); dedicated API documentation listed as "Coming Soon."

**What shipped:** Tencent's product page describes "Hy3D 3.6 flash" as a fast tier of its Hy3D 3.6 3D-generation model, geared at batch production and instant preview: it generates geometry in about 20 seconds and completes texturing in about 60 seconds, roughly one-third of the standard Hy3D 3.6's time and, per the page, about one-third of its cost.
**What research it translates:** Tencent's own page states no method; third-party coverage (not independently verified against a Tencent primary source) attributes the speedup to step distillation combined with parameter compression, sparse attention, and quantization of the existing Hy3D 3.6 model.
**Practical significance:** Positioned by Tencent as the fast/cheap sibling of Hy3D 3.6 (first reported 2026-12-03) for rapid iteration and batch generation, versus the standard model's high-poly/PBR-detail focus.
**Engineering details:** Accessed via the Tencent Cloud console today; no absolute pricing is given on the page, only "~1/3 of Pro's cost."
**Limitation / caveats:** No official API yet ("Coming Soon"); the distillation/quantization method claim comes from third-party reporting, not Tencent's own page, and could not be independently verified against a Tencent primary source.
