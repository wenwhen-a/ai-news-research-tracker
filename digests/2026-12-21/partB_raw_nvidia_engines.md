<!-- NEW -->
## NVIDIA Isaac Sim 6.3.0 (GA)
- **Company:** NVIDIA
- **Status:** GA · **Released:** 2026-12-18 · **New**
- **Surface:** Studio tool / simulation platform (Omniverse ecosystem)
- **Primary source:** https://github.com/isaac-sim/IsaacSim/releases/tag/v6.3.0 (full notes: https://docs.isaacsim.omniverse.nvidia.com/6.3.0/overview/release_notes.html)
- **Underlying research:** no traceable paper
- **Availability:** Free, open on GitHub (isaac-sim/IsaacSim); Linux containers now on an Ubuntu 26.04 base; NVIDIA-provided assets now under the new "NVIDIA Isaac Sim Asset License" (replacing the prior Additional Software and Materials License)

**What shipped (≤3 sentences):** Isaac Sim 6.3.0 reached general availability on December 18, 2026 (tagged "Isaac Sim 6.3.0 GA" on the official GitHub release), updating the Kit SDK to 110.4.2 and omni.physics to 110.4.8. It adds Newton physics engine 1.9 with a closed-loop Kamino solver, shift-drag manipulation of Newton bodies/articulations during playback, and replaces the "Isaac Teleop" workflow with "Isaac Capture" (including CloudXR via `isaaccapture.cloudxr.service`).

**What research it translates (≤3 sentences):** The release notes describe expanded NuRec workflow guidance for inspecting sensor outputs and validating Gaussian-splat reconstruction rendering, plus new Cosmos- and AMR-based examples using updated hardware models — continuing Isaac Sim's integration of NVIDIA's Cosmos world-model and NuRec neural-reconstruction technology into the simulator. The release notes themselves cite no specific arXiv paper or research-blog post as the basis for these features.

**Practical significance (≤3 sentences):** NVIDIA's release notes state the version adds Viewport Render Outputs for inspecting sensor data directly, a new OmniGraph node that extracts point clouds from PhysX raycast sensors (with parallel ray casting), and ROS 2 "Lyrical" support with new navigation examples — aimed at robotics/simulation developers building and validating synthetic-data and perception pipelines.

**Engineering details (≤3 sentences):** Kit SDK 110.4.2, omni.physics 110.4.8, Newton 1.9; container base OS moved to Ubuntu 26.04; new differential IK, operational-space, and joint-impedance controllers, expanded LEAPP policy deployment support, and a System Identification redesign (new module paths, legacy panel UI replaced).

**Limitation / caveats (≤3 sentences):** The release notes state several constraints: Newton MuJoCo does not enforce velocity limits, Kamino forward kinematics is enabled only for closed-loop models, and teleoperation profiles without `schema_version: 2` (or using legacy step-based settings) are rejected. Several APIs were removed as breaking changes, including step-based controller timing APIs, `RootState`/`RobotState.root`/`links`, and the SimReady Explorer / legacy Isaac Sim Assets browser integrations.

<!-- UPDATE -->
(none — revisited NVIDIA RTX Kit 2026.3, Reflex 2 Frame Warp, MetaHuman 5.9, Unreal Engine 5.9, Unity 6.7 LTS, and Fortnite/UEFN v44.00 primary pages for material changes dated 2026-12-14 to 2026-12-21; no further changes found beyond what is already recorded in product_seen.json, e.g. the RTX Kit entry's existing 2026-12-15 DirectX Shader Model 6.10 / RTX Mega Geometry update)

<!-- ANNOUNCED-ONLY -->
(none found this window for NVIDIA, Adobe, Intel/Qualcomm, Unity, or Epic on the tracked topics)

<!-- NEAR-MISS -->
- Unity 7 (beta) · reported by gamedev.net as targeted for a December 2026 beta, but Unity's own release-notes page (unity.com/releases/editor/whats-new, checked 2026-12-21) shows only Unity 6000.7.1f1 (released 2026-12-17, a maintenance release of the Unity 6.7 LTS line with no Unity 7 beta mentioned) — no primary-source confirmation of a Unity 7 beta ship date.
- Intel XeSS 3 Multi Frame Generation + Valve Proton compatibility-layer support · trade press (TechPowerUp, dated 2026-10-19) reported Intel "preparing" XMX-accelerated XeSS for Proton; could not confirm a shipped date or feature list from Intel's own driver release notes (checked intel.com driver download page, latest WHQL driver dated 2026-12-11 lists no XeSS/Proton changes in its visible highlights) within the call budget — dropped for lack of a primary source in the window.
- NVIDIA Omniverse Kit 110.4.2 · a patch release (RTX back-face culling fix for mirrored single-sided meshes) to the already-tracked Kit 110.4 (first_seen 2026-10-26); not a material change per the task's bar (tier/major-version/platform/pricing).
- Adobe blog, week of 2026-12-14–12-21 · posts found (Creative Cloud generative-AI settings, Meta Muse/Microsoft Copilot/Anthropic Claude integrations, OpenAI "agentic AI" partnership, Firefly Boards case study) are all off-topic for 3D/world models/character animation/game engines; no Substance 3D, Firefly 3D, or Project Neo update found in this window.
- NVIDIA ACE Game Agent SDK · still labeled "(Beta)" on developer.nvidia.com/ACE with no GA announcement found; unchanged tier since first_seen (2026-09-13), so not reported as an update.
