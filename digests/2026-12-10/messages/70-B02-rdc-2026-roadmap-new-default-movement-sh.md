**[B02 · Update] RDC 2026 roadmap — "New Default Movement" ships early as High-Fidelity Motion (Studio Beta)**
- **Company:** Roblox
- **Status:** Public beta/preview for this item (bundle overall remains Announced only) · **Released:** 2026-12-08 · **Update**
- **Surface:** Roblox Studio / Engine (avatar movement system)
- **Primary source:** <https://devforum.roblox.com/t/studio-beta-high-fidelity-motion-leveling-up-roblox-character-movement/5023799>
- **Underlying research:** no traceable paper (motion matching and root motion are established commercial game-animation techniques; Roblox cites no specific paper)
- **Availability:** Studio Beta, opt-in via File > Beta Features > "AvatarAbilities Character Controller Library" (requires Studio restart), then enabled per-place via Avatar Settings > Movement > Motion System > High-Fidelity. Not yet publishable to live games during the beta; a demo obstacle course is playable on Mac/PC via the Roblox app or Studio using the Advanced Rig avatar "Manni."

**What shipped:** Update since 2026-09-19: Roblox shipped High-Fidelity Motion as a Studio Beta, implementing the RDC 2026 roadmap's "New Default Movement" item — a new default character-movement system combining Motion Matching (searches 150+ animation clips every frame for the best match to pose/velocity/trajectory/input) and Root Motion (animation-driven displacement blended with physics), covering walking/running/sprinting, crouching, camera-locked strafing, directional jumps, and breathing idle variation.
**What research it translates:** Applies motion matching and root motion, techniques already used in commercial AAA game animation; Roblox's announcement does not describe this as AI or cite a research paper.
**Practical significance:** Lets creators opt existing or new experiences into more realistic default locomotion without hand-building a custom movement controller.
