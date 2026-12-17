# Part B — Research → Product
Window: last 90 days (2026-09-18 to 2026-12-17). Light check (non-Monday). Products: 2 new, 0 updated.

---
## Roblox Studio — Revamped OBJ Exporter (Studio Beta)
- **Company:** Roblox
- **Status:** Public beta/preview (opt-out Studio Beta, enabled by default) · **Released:** 2026-12-15 · **New**
- **Surface:** Creator/developer tool (Roblox Studio, 3D export pipeline)
- **Primary source:** https://devforum.roblox.com/t/studio-beta-export-large-scenes-to-obj-with-the-revamped-exporter/5033771
- **Underlying research:** no traceable paper
- **Availability:** Roblox Studio, File > Beta Features (on by default); exports to Wavefront OBJ (shares a unified dialog with the existing glTF exporter).

**What shipped (≤3 sentences):** Roblox launched a revamped OBJ Exporter as an opt-out Studio Beta, rebuilding the exporter to run asynchronously so Studio stays responsive during large exports, and adding progress tracking, cancellation, and a shared OBJ/glTF export dialog with a texture-inclusion toggle.
**What research it translates (≤3 sentences):** No research paper or model is cited; this is an engineering rewrite of an existing export pipeline, not a research-derived feature.
**Practical significance (≤3 sentences):** Roblox states the legacy exporter "struggled with larger scenes which led to Studio crashing unexpectedly"; the rewrite targets creators exporting large scenes/terrain to external 3D tools (e.g. Blender) without crashes or silent data loss.
**Engineering details (≤3 sentences):** Asynchronous export pipeline; a single dialog chooses Wavefront OBJ or glTF and whether to include textures; files write to a folder on the local filesystem.
**Limitation / caveats (≤3 sentences):** Roblox notes a known issue when texture names include the "/" character; this remains an opt-out beta, not yet a full release.

---
## Tencent Hy3D 3.6 flash
- **Company:** Tencent
- **Status:** GA (web console); API "Coming Soon" · **Released:** ~2026-12-15 (exact date not stated on the product page) · **New**
- **Surface:** Cloud console tool (3D asset generation)
- **Primary source:** https://cloud.tencent.com/act/pro/Hy3D_3-6
- **Underlying research:** no traceable paper (fast-tier variant of Hy3D 3.6; the page does not cite a method)
- **Availability:** Usable today via the Tencent Cloud web console ("Try flash now"); dedicated API documentation listed as "Coming Soon."

**What shipped (≤3 sentences):** Tencent's product page describes "Hy3D 3.6 flash" as a fast tier of its Hy3D 3.6 3D-generation model, geared at batch production and instant preview: it generates geometry in about 20 seconds and completes texturing in about 60 seconds, roughly one-third of the standard Hy3D 3.6's time and, per the page, about one-third of its cost.
**What research it translates (≤3 sentences):** Tencent's own page states no method; third-party coverage (not independently verified against a Tencent primary source) attributes the speedup to step distillation combined with parameter compression, sparse attention, and quantization of the existing Hy3D 3.6 model.
**Practical significance (≤3 sentences):** Positioned by Tencent as the fast/cheap sibling of Hy3D 3.6 (first reported 2026-12-03) for rapid iteration and batch generation, versus the standard model's high-poly/PBR-detail focus.
**Engineering details (≤3 sentences):** Accessed via the Tencent Cloud console today; no absolute pricing is given on the page, only "~1/3 of Pro's cost."
**Limitation / caveats (≤3 sentences):** No official API yet ("Coming Soon"); the distillation/quantization method claim comes from third-party reporting, not Tencent's own page, and could not be independently verified against a Tencent primary source.

### Announced only (not yet usable)
- Roblox — [Early Access] Improved Navigation: Better Pathfinding for NPCs of Every Size · Roblox · 2026-12-16 · https://devforum.roblox.com/t/early-access-improved-navigation-better-pathfinding-for-npcs-of-every-size/5035446 (sign-up/application-gated Early Access; Studio-only, cannot publish experiences using it yet)

Near-misses: 3 — Atomic Heart: The CUBE's announced DLSS 5 support (unreleased game adopting an already-tracked feature, no release date); ByteDance Seedance 3.0 (trade-press "reportedly planning" report only, no ByteDance primary source); an NVIDIA developer-blog roundup post covering only already-tracked or non-NVIDIA items (DirectX Agility SDK, RTX Mega Geometry).
Verification: Every item above, and every "checked, unchanged" claim against `state/product_seen.json`, was confirmed against its own primary source (company blog, docs, or product/devforum page) before inclusion; ten primary surfaces were checked for the 2026-12-10 to 2026-12-17 window (NVIDIA dev blog/GeForce news, Unreal Engine news/forums, Unity blog/release notes, Roblox newsroom/devforum, Adobe blog/research, Tencent Hunyuan, ByteDance Seed/BytePlus, Alibaba Model Studio, Kuaishou Kling, PlayStation Blog); metahuman.com/news was not directly reachable (Epic account login), but UE 5.9/MetaHuman 5.9 were already confirmed via forums.unrealengine.com in an earlier run, so no material coverage loss.
