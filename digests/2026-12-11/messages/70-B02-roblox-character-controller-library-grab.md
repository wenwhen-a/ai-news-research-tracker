**[B02] Roblox Character Controller Library — Grab, Throw, and Use Objects**
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta) · **Released:** 2026-12-10 · **New**
- **Surface:** engine / studio tool (Roblox Studio, Character Controller Library)
- **Primary source:** <https://devforum.roblox.com/t/studio-beta-grab-throw-and-use-objects-with-the-character-controller-library/5026502>
- **Underlying research:** no traceable paper — builds on Roblox's existing Character Controller Library (CCL) and Custom Abilities Studio Beta.
- **Availability:** Opt-in now via Studio > File > Beta Features ("AvatarAbilities Character Controller Library"); object-interaction abilities currently work only with R15 avatars and require AuthorityMode = Server.

**What shipped:** Roblox added four new default CCL abilities — Grab and Hold, Aim and Throw, Orient and Position, and Trigger — letting avatars pick up, hold, aim, throw, and use tagged "Holdable" objects, plus action-slot overflow handling and a Controls HUD.
**What research it translates:** Procedural/physics-driven character interaction animation (object grasping, one- vs. two-handed holds via PrimaryGrip/SecondaryGrip, aim-and-throw poses) generalized into a reusable engine-level ability system.
**Practical significance:** Gives Roblox creators a built-in, no-custom-code system for physical object interaction and throwing mechanics — a common but previously hand-rolled gameplay/animation feature — directly in the engine's character controller.
**Engineering details:** Grab/hold depends on whether an object defines a PrimaryGrip alone (one-handed) or also a SecondaryGrip (two-handed); Orient and Position currently works only on R15 avatars, not R6; object interaction requires AuthorityMode = Server (not Automatic).
**Limitation / caveats:** Beta-only; co-op holds can break; gamepad aiming is reported as imprecise; R6 avatars unsupported for Orient and Position.
