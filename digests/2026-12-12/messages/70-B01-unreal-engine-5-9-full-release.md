**[B01 · Update] Unreal Engine 5.9 (full release)**
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-12-10 · **Update**
- **Surface:** engine (Unreal Engine)
- **Primary source:** <https://forums.unrealengine.com/t/unreal-engine-5-9-released/2880274>
- **Underlying research:** arXiv:2603.15546, "Kimodo: Scaling Controllable Human Motion Generation" (NVIDIA) — covers the Kimodo pose generator used by the new GaiA animation plugin; no traceable paper for Unreal Canvas, Unreal Assistant/MCP, or the web export target
- **Availability:** Free download via Epic Games Launcher, GitHub, or Epic's Linux page; engine source on the new UnrealEngine/UnrealEngine GitHub repo is now covered by an updated EULA (dated 2026-12-10) that Epic says permits redistributing engine source, including modified versions, to anyone

**What shipped:** Update since 2026-11-09: Unreal Engine 5.9 moved from the "MegaJam Preview" build (Public beta/preview) to a full general-availability release.
**What research it translates:** The experimental GaiA plugin adds AI-assisted animation generation inside Sequencer, using NVIDIA's Kimodo (arXiv:2603.15546) as its first pose generator; Kimodo is a two-stage diffusion model for controllable human/robot motion trained on roughly 700 hours of motion-capture data, per NVIDIA's paper.
**Practical significance:** Epic states the release lets developers connect external coding agents (Claude Code, Codex, Cursor, OpenCode) directly to the editor via Unreal Assistant and an always-running Unreal MCP server, and generate concept art, images, and meshes in-editor via Unreal Canvas without routing through Epic's own services.
**Engineering details:** New experimental systems include Gaussian Splat import (PLY/SPZ), an Unreal Animation Framework with Motion Matching and State Tree, a Mass Characters crowd system, and an experimental WebAssembly/WebGPU web export target requiring a source build and C++ project.
