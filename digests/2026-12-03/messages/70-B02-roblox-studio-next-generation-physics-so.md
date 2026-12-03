**[B02] Roblox Studio — Next Generation Physics Solver**
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta, opt-in) · **Released:** 2026-12-02 · **New**
- **Surface:** engine / studio tool (Roblox Studio)
- **Primary source:** <https://devforum.roblox.com/t/studio-beta-next-generation-physics-solver-a-more-stable-foundation-for-physics/5012672>
- **Underlying research:** no traceable paper
- **Availability:** Studio-only opt-in beta (File > Beta Features, then set Workspace.NextGenerationPhysicsSolver = Enabled); not usable in published/live games yet.

**What shipped:** Roblox's Physics Team shipped a Studio Beta of a ground-up replacement for its rigid-body physics solver, targeting stability problems in part stacks, high mass-ratio setups, long constraint chains, stiff systems, and aerodynamic mechanisms. Roblox states it works with the same parts, constraints, and APIs developers already use.
**What research it translates:** No traceable paper for this specific solver; Roblox's prior (different) solver work was described only in a 2020 engineering blog post on a Projected Gauss-Seidel / hybrid LDL-PGS method, not a formal publication, and that post is not cited here.
**Practical significance:** Roblox states the new solver addresses long-standing instability in complex vehicles, machinery and aerodynamic builds; creators can enable it per-place to compare behavior against the existing solver before any live-game rollout.
**Engineering details:** Enabled via a new Workspace.NextGenerationPhysicsSolver property after turning on the beta flag; Roblox states the new solver currently runs slower than the existing one pending performance work, and some mechanisms may need re-tuning.
**Limitation / caveats:** Roblox states this beta is "for Studio testing only," so publishing a place does not switch a live game to the new solver; an opt-in for live games is planned as a later, undated phase.
