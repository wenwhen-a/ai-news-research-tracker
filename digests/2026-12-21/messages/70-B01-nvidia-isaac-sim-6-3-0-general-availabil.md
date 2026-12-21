**[B01] NVIDIA Isaac Sim 6.3.0 (General Availability)**
- **Company:** NVIDIA
- **Status:** GA · **Released:** 2026-12-18 · **New**
- **Surface:** Studio tool / simulation platform (Omniverse ecosystem)
- **Primary source:** <https://github.com/isaac-sim/IsaacSim/releases/tag/v6.3.0> (full notes: <https://docs.isaacsim.omniverse.nvidia.com/6.3.0/overview/release_notes.html>)
- **Underlying research:** no traceable paper
- **Availability:** Free, open on GitHub (isaac-sim/IsaacSim); Linux containers now on an Ubuntu 26.04 base; NVIDIA-provided assets now under the new "NVIDIA Isaac Sim Asset License" (replacing the prior Additional Software and Materials License)

**What shipped:** Isaac Sim 6.3.0 reached general availability on December 18, 2026 (tagged "Isaac Sim 6.3.0 GA" on the official GitHub release), updating the Kit SDK to 110.4.2 and omni.physics to 110.4.8. It adds Newton physics engine 1.9 with a closed-loop Kamino solver, shift-drag manipulation of Newton bodies/articulations during playback, and replaces the "Isaac Teleop" workflow with "Isaac Capture" (including CloudXR via `isaaccapture.cloudxr.service`).
**What research it translates:** The release notes describe expanded NuRec workflow guidance for inspecting sensor outputs and validating Gaussian-splat reconstruction rendering, plus new Cosmos- and AMR-based examples using updated hardware models — continuing Isaac Sim's integration of NVIDIA's Cosmos world-model and NuRec neural-reconstruction technology into the simulator.
**Practical significance:** NVIDIA's release notes state the version adds Viewport Render Outputs for inspecting sensor data directly, a new OmniGraph node that extracts point clouds from PhysX raycast sensors (with parallel ray casting), and ROS 2 "Lyrical" support with new navigation examples — aimed at robotics/simulation developers building and validating synthetic-data and perception pipelines.
