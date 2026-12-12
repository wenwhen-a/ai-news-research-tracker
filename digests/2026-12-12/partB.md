# Part B — Research → Product
Window: last 7 days (light check; 2026-12-05 to 2026-12-12). Products: 3 new, 1 updated.

---
## Unreal Engine 5.9 (full release)
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-12-10 · **Update**
- **Surface:** engine (Unreal Engine)
- **Primary source:** https://forums.unrealengine.com/t/unreal-engine-5-9-released/2880274
- **Underlying research:** arXiv:2603.15546, "Kimodo: Scaling Controllable Human Motion Generation" (NVIDIA) — covers the Kimodo pose generator used by the new GaiA animation plugin; no traceable paper for Unreal Canvas, Unreal Assistant/MCP, or the web export target
- **Availability:** Free download via Epic Games Launcher, GitHub, or Epic's Linux page; engine source on the new UnrealEngine/UnrealEngine GitHub repo is now covered by an updated EULA (dated 2026-12-10) that Epic says permits redistributing engine source, including modified versions, to anyone

**What shipped (≤3 sentences):** Update since 2026-11-09: Unreal Engine 5.9 moved from the "MegaJam Preview" build (Public beta/preview) to a full general-availability release. Epic shipped it alongside a new public GitHub repository and an updated EULA that, per the forum announcement, allows distributing UE5.9+ source code (including modified versions) to anyone, a change from the prior EpicGames/UnrealEngine repo's terms.

**What research it translates (≤3 sentences):** The experimental GaiA plugin adds AI-assisted animation generation inside Sequencer, using NVIDIA's Kimodo (arXiv:2603.15546) as its first pose generator; Kimodo is a two-stage diffusion model for controllable human/robot motion trained on roughly 700 hours of motion-capture data, per NVIDIA's paper. Unreal Canvas and Unreal MCP are tool integrations (text/image/scene-to-mesh generation, agent-editor connectivity) rather than releases of a specific new research model, so no single paper underlies them.

**Practical significance (≤3 sentences):** Epic states the release lets developers connect external coding agents (Claude Code, Codex, Cursor, OpenCode) directly to the editor via Unreal Assistant and an always-running Unreal MCP server, and generate concept art, images, and meshes in-editor via Unreal Canvas without routing through Epic's own services. The EULA change is significant for engine licensing: Epic says it now permits broader redistribution of UE5.9+ source, which previously required special arrangements.

**Engineering details (≤3 sentences):** New experimental systems include Gaussian Splat import (PLY/SPZ), an Unreal Animation Framework with Motion Matching and State Tree, a Mass Characters crowd system, and an experimental WebAssembly/WebGPU web export target requiring a source build and C++ project. MetaHuman Animator's markerless motion capture adds tilt correction and an SMPL-FN skeleton but remains Beta, Windows-only, and limited to one performer with a static camera.

**Limitation / caveats (≤3 sentences):** Most headline features (Unreal Canvas, Gaussian Splats, the web platform, MCP toolsets, Unreal Assistant's agent mode) are marked Experimental or Beta, and Epic's own notes list a known issue (UE-419831) where packaged web games on iPhone iOS 26.0.1 render no UI in any browser, fixed only in a planned 5.9.1. The web export target does not yet support Nanite, virtual shadow maps, or hardware ray tracing, per Epic's release notes.

---
## Roblox Studio — Materials: Coat, Occlusion, and New Surface Controls (Early Access)
- **Company:** Roblox
- **Status:** Public beta/preview (Early Access Program) · **Released:** 2026-12-11 · **New**
- **Surface:** engine / studio tool (Roblox Studio, SurfaceAppearance material system)
- **Primary source:** https://devforum.roblox.com/t/early-access-build-richer-more-believable-materials-coat-occlusion-and-new-surface-controls/5027583
- **Underlying research:** no traceable paper
- **Availability:** Early Access Program — creators apply via a survey, then opt in under Early Access Programs in account settings and restart Studio; no price given

**What shipped (≤3 sentences):** Roblox added runtime-adjustable Roughness, Metalness, and SpecularWeight controls, a transparent "Coat" glossy layer (for car paint, lacquer, glazed ceramic), and an "Occlusion" system (an ambient-occlusion map plus a generated micro-occlusion effect) to its SurfaceAppearance material pipeline, per the devforum announcement. A new Lighting property, AmbientOcclusionIntensity, scales or disables the engine's existing screen-space ambient occlusion.

**What research it translates (≤3 sentences):** This is a standard PBR (physically based rendering) feature set — clear-coat and occlusion maps are long-established real-time rendering techniques — and Roblox's post cites no specific paper or model behind it.

**Practical significance (≤3 sentences):** Roblox states creators previously had to edit and re-upload textures to change a surface's finish; the new controls let a single texture set drive multiple finishes, and occlusion adds visual depth to seams and crevices without extra art assets. The company also added glTF import support for clearcoat, occlusion, and roughness/metallic factors.

**Engineering details (≤3 sentences):** Coat adds a second reflection calculation whose cost scales with screen coverage and light count; occlusion loads only for materials using it and fades with distance, and both scale back at lower graphics-quality settings, per Roblox. Defaults preserve existing SurfaceAppearance rendering, and all new properties are scriptable at runtime.

**Limitation / caveats (≤3 sentences):** Per Roblox, Coat renders only on Windows/Mac at higher quality levels, Occlusion requires desktop at medium quality or above (micro-occlusion needs high quality and a normal map, and is unavailable on mobile), and the features apply only to SurfaceAppearance, not MaterialVariant, terrain, or PBR decals. Team Create and Publish/Save-to-Roblox are unsupported during Early Access, and place files edited with these features cannot be opened outside the program.

---
## Roblox Studio — Motion Controls with the Input Action System (Early Access)
- **Company:** Roblox
- **Status:** Public beta/preview (Early Access Program) · **Released:** 2026-12-08 · **New**
- **Surface:** engine / studio tool (Input Action System)
- **Primary source:** https://devforum.roblox.com/t/early-access-program-build-motion-controls-with-the-input-action-system/5023613
- **Underlying research:** no traceable paper
- **Availability:** Early Access Program — apply via survey; works on Windows, Mac, Android, iOS, PlayStation, and in Studio (not the device emulator); no price given

**What shipped (≤3 sentences):** Roblox extended its Input Action System (IAS) to expose device gyroscope and accelerometer data as bindable KeyCodes (rotation rates, tilt, linear acceleration, gravity, spatial orientation), letting developers wire motion sensors to gameplay actions such as gyro aiming, tilt steering, or orientation-based cameras, per the devforum post. A new CFrame action type supports full orientation output, and an InputBinding layer shapes raw sensor data with composite directions and a recalibration function.

**What research it translates (≤3 sentences):** This is a platform input/API feature rather than a research result, and Roblox's announcement names no underlying paper or model.

**Practical significance (≤3 sentences):** Roblox states this lets creators build motion-based controls (gesture detection, device-tilt steering, gyro aiming) across supported platforms using a consistent right-handed axis convention and physical units (radians, m/s²), replacing ad hoc per-platform sensor handling.

**Engineering details (≤3 sentences):** Values use consistent units and axes across devices; a PrimaryModifier can gate motion input, and Recalibrate() resets the neutral orientation. Motion KeyCodes are created client-side only at runtime, and the server rejects any place saved with them.

**Limitation / caveats (≤3 sentences):** Per Roblox, devices without motion hardware (e.g., Xbox controllers, some older phones) silently fail to fire motion bindings; motion input is not supported on web play; InputBinding.Deadzone does not yet apply to motion KeyCodes; and iOS may initialize with swapped axes pending a fix. Games using the feature cannot be published to players outside the Early Access Program yet.

---
## Roblox — Spawn Effects
- **Company:** Roblox
- **Status:** GA (Plus subscription) · **Released:** 2026-12-08 · **New**
- **Surface:** app (Roblox avatar/marketplace feature)
- **Primary source:** https://devforum.roblox.com/t/introducing-spawn-effects/5022561
- **Underlying research:** no traceable paper
- **Availability:** Free and paid Plus subscribers at launch; free-Plus access to equip effects ends 2026-12-09, after which a paid Plus subscription is required; three launch effects (Sunring, Violet Vortex, Rising Phoenix)

**What shipped (≤3 sentences):** Roblox launched Spawn Effects, short character animations that play when a player's avatar enters or respawns in a game, equippable from Marketplace > Customize > Animations. Effects play by default in games unless a creator disables them via Studio's File > Avatar Settings > Enable Spawn Effects toggle.

**What research it translates (≤3 sentences):** This is a cosmetic avatar-animation feature built on Roblox's existing character-animation pipeline; the announcement names no underlying research paper or model.

**Practical significance (≤3 sentences):** Roblox states this gives Plus subscribers a new avatar-personalization option usable across games without per-game opt-in from creators, and the company says it plans to let creators publish and sell their own Spawn Effects on the Marketplace in the future, though no timeline was given.

**Engineering details (≤3 sentences):** Disabling the feature in a given game only stops the effect from playing there; it does not unequip the effect from the player's avatar globally. The devforum post gives no further implementation detail on how the effects are rendered or triggered.

**Limitation / caveats (≤3 sentences):** The announcement does not address spawn protection, interaction with avatar-loading APIs, or access for UGC creators — questions raised by commenters but left unanswered by Roblox. Only three Roblox-made effects are available at launch; third-party creator effects are not yet supported.

### Announced only (not yet usable)
- Atomic Heart: The CUBE — DLSS 5 (3D-Guided Neural Rendering) support · NVIDIA / Mundfish · 2026-12-10 · https://www.nvidia.com/en-us/geforce/news/atomic-heart-the-cube-exodus-demo-geforce-rtx-geforce-now-rtx-spark-dlss/ (game release "To Be Announced"; DLSS 5 described only as a future "will" feature)
- Roblox Cloud Play (cloud-streamed game client for lower-end Android devices) · Roblox · 2026-12-10 · https://devforum.roblox.com/t/introducing-cloud-play-smoother-more-stable-gameplay-on-lower-end-devices/5026467 (rolling out only to a small, randomly selected group of Plus subscribers; no self-serve opt-in)

Dropped as a repeat: Alibaba Model Studio's Wan3.0-Video/Wan3.0-Video-Prime Singapore-deployment update (2026-12-07) — already reported in the 2026-12-11 digest and already recorded in state/product_seen.json's updates list; not re-posted.

Near-misses: Roblox "Introducing Roblox Archives (.rbx)" (new place/model file format, 2026-12-11) — real engine-infrastructure change but not on-topic for 3D generation/world models/character animation/game-engine graphics, so treated as out of scope rather than a tracked item. Roblox "Atmosphere Fog Can Now Start Away From the Camera" (2026-12-09) — a commenter indicates it is currently gated behind internal feature flags, so availability could not be confirmed as self-serve. A single PR-newswire-style report of Tencent "Hy3D Studio 1.2" reaching full public testing could not be dated or corroborated on 3d.hunyuan.tencent.com and was dropped. A single-outlet (TechNode) report that ByteDance plans a Seedance 3.0 release "in late December" is an unconfirmed rumor, not a primary-source release. Unity 6000.6.12f1 (released 2026-12-03) falls just outside the 7-day window and is a minor patch release in any case.

Verification: every item above was checked against its own primary source (Epic Developer Community forum post, Roblox devforum posts via the forum's own JSON API for exact timestamps, Alibaba Cloud's official Model Studio release-notes page, NVIDIA's GeForce news page). A second pass re-confirmed each URL resolves to the stated page and that tier labels (GA vs. Public beta/preview vs. Announced only) match the access mechanism each source describes (self-serve vs. survey-gated vs. randomly-selected/no opt-in).
