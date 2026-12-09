**[B01] High-Fidelity Motion (Character Controller Library motion system)**
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-08 · **New**
- **Surface:** engine / studio tool (Roblox Studio, Character Controller Library)
- **Primary source:** <https://devforum.roblox.com/t/studio-beta-high-fidelity-motion-leveling-up-roblox-character-movement/5023799>
- **Underlying research:** no traceable paper
- **Availability:** Studio Beta, self-serve opt-in — creators enable the CCL beta in Studio's Beta Features, restart Studio, then select "High-Fidelity" under Avatar Settings > Movement > Motion System. Not yet default for templates; existing published games are unaffected and Classic Movement remains supported.

**What shipped:** Roblox shipped an opt-in motion system for its Character Controller Library that replaces the legacy Animate script's looping clips with Motion Matching and Root Motion, adding over 150 new animation clips covering walking/running/sprinting in all directions, crouch transitions, dedicated strafe animations, directional jumps with soft/hard landings, and idle breathing variation.
**What research it translates:** No traceable underlying research paper was found; Roblox's devforum post does not cite one.
**Practical significance:** Roblox states all CCL animation, including Classic Movement, now runs on Animation Graphs instead of the Animate script, giving creators a built-in motion-matching system without needing third-party animation middleware.
**Engineering details:** Opt-in via Studio Beta Features; selected per-experience under Avatar Settings > Movement > Motion System; built on Roblox's Animation Graphs runtime.
**Limitation / caveats:** Beta only — not yet the default for new or existing templates; Roblox gives no GA date.
