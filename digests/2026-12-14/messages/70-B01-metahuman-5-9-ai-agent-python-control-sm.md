**[B01] MetaHuman 5.9 (AI-agent/Python control, SMPL-FN performer skeleton, live multi-user editing)**
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-12-10 · **New**
- **Surface:** Studio tool / character-animation pipeline (ships with Unreal Engine 5.9)
- **Primary source:** <https://forums.unrealengine.com/t/metahuman-5-9-released/2880278>
- **Underlying research:** no traceable paper
- **Availability:** Ships as part of Unreal Engine 5.9 (Epic Games Launcher, GitHub, Linux build); the Markerless Motion Capture plugin is distributed separately via Fab; free to Unreal Engine users under Epic's standard license.

**What shipped:** Epic released MetaHuman 5.9 alongside Unreal Engine 5.9 on 2026-12-10. Epic states "every stage of MetaHuman Animator can now be run by an AI agent or a Python script" — footage ingest, processing, calibration, and export — and that MetaHuman Collections/Instances can now be live-edited by a person and an AI agent together, each previewing the other's changes before saving.
**What research it translates:** Epic states the performer skeleton "now uses SMPL-FN," which it says "stays closer to the captured motion and retargets more cleanly." The forum release notes cite no paper, blog post, or arXiv ID for SMPL-FN, the tilt-correction model, or the joints-matching model — no traceable paper.
**Practical significance:** Epic states this lets animators or AI agents run the full MetaHuman Animator capture-to-export pipeline without manual GUI steps, and lets Maya riggers retarget to MetaHuman skeletons with less manual joint cleanup.
**Engineering details:** Delivered as part of the Unreal Engine 5.9 full release; AI-agent/Python control works through scripting of MetaHuman Animator and MetaHuman Collections, consistent with UE5.9's broader MCP/Python agent tooling.
