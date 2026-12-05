**[B03] Roblox Studio — ParticleEmitter Secondary Detail Texture, Warp, and Alpha Erosion Effects (Studio Beta)**
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-04 · **New**
- **Surface:** engine
- **Primary source:** <https://devforum.roblox.com/t/studio-beta-particleemitter-secondary-detail-texture-warp-and-alpha-erosion-effects/5016333>
- **Underlying research:** no traceable paper
- **Availability:** Opt-in now via File > Beta Features ("Particle Emitter Detail & Warp Effects", plus a separate "UI Particles" toggle for 2D emitters) in Studio; games cannot yet be published live using the new effects.

**What shipped:** Roblox's Rendering Team added three new rendering layers to ParticleEmitter and ParticleEmitter2D: a scrolling secondary Detail texture, a UV-distorting Warp layer, and Alpha Erosion that dissolves a particle's alpha over its lifetime, all animatable via NumberSequence curves.
**What research it translates:** no traceable paper.
**Practical significance:** Gives creators film/VFX-style particle shading (detail overlays, distortion, dissolve) natively in Roblox's rendering engine instead of shader workarounds, though it is not yet usable in published, live experiences.
**Engineering details:** Works on both the 3D ParticleEmitter and the UI-facing ParticleEmitter2D, reusing existing NumberSequence/texture API patterns rather than introducing new scripting primitives.
**Limitation / caveats:** Studio Beta only; Roblox states particles using the new effects simply display without them if a game is published during the beta, and gives no date for release to live games.
