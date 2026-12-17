**[B01] Roblox Studio — Revamped OBJ Exporter (Studio Beta)**
- **Company:** Roblox
- **Status:** Public beta/preview (opt-out Studio Beta, enabled by default) · **Released:** 2026-12-15 · **New**
- **Surface:** Creator/developer tool (Roblox Studio, 3D export pipeline)
- **Primary source:** <https://devforum.roblox.com/t/studio-beta-export-large-scenes-to-obj-with-the-revamped-exporter/5033771>
- **Underlying research:** no traceable paper
- **Availability:** Roblox Studio, File > Beta Features (on by default); exports to Wavefront OBJ (shares a unified dialog with the existing glTF exporter).

**What shipped:** Roblox launched a revamped OBJ Exporter as an opt-out Studio Beta, rebuilding the exporter to run asynchronously so Studio stays responsive during large exports, and adding progress tracking, cancellation, and a shared OBJ/glTF export dialog with a texture-inclusion toggle.
**What research it translates:** No research paper or model is cited; this is an engineering rewrite of an existing export pipeline, not a research-derived feature.
**Practical significance:** Roblox states the legacy exporter "struggled with larger scenes which led to Studio crashing unexpectedly"; the rewrite targets creators exporting large scenes/terrain to external 3D tools (e.g. Blender) without crashes or silent data loss.
**Engineering details:** Asynchronous export pipeline; a single dialog chooses Wavefront OBJ or glTF and whether to include textures; files write to a folder on the local filesystem.
**Limitation / caveats:** Roblox notes a known issue when texture names include the "/" character; this remains an opt-out beta, not yet a full release.
