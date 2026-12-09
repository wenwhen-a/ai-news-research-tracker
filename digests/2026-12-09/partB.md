# Part B — Research → Product
Window: last 90 days (2026-09-10 to 2026-12-09). Daily light check (non-Monday): ~10 primary surfaces (NVIDIA dev blog/GeForce news, Unreal Engine news/forums, Unity blog, Roblox newsroom/devforum, Adobe blog, Tencent Hunyuan, ByteDance Volcano Engine/Seed, Alibaba Model Studio, Kuaishou Kling, PlayStation Blog) checked for items dated 2026-12-02 to 2026-12-09. Products: 1 new, 0 updated.

---

## High-Fidelity Motion (Character Controller Library motion system)
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-08 · **New**
- **Surface:** engine / studio tool (Roblox Studio, Character Controller Library)
- **Primary source:** https://devforum.roblox.com/t/studio-beta-high-fidelity-motion-leveling-up-roblox-character-movement/5023799
- **Underlying research:** no traceable paper
- **Availability:** Studio Beta, self-serve opt-in — creators enable the CCL beta in Studio's Beta Features, restart Studio, then select "High-Fidelity" under Avatar Settings > Movement > Motion System. Not yet default for templates; existing published games are unaffected and Classic Movement remains supported.

**What shipped (≤3 sentences):** Roblox shipped an opt-in motion system for its Character Controller Library that replaces the legacy Animate script's looping clips with Motion Matching and Root Motion, adding over 150 new animation clips covering walking/running/sprinting in all directions, crouch transitions, dedicated strafe animations, directional jumps with soft/hard landings, and idle breathing variation.
**What research it translates (≤3 sentences):** No traceable underlying research paper was found; Roblox's devforum post does not cite one.
**Practical significance (≤3 sentences):** Roblox states all CCL animation, including Classic Movement, now runs on Animation Graphs instead of the Animate script, giving creators a built-in motion-matching system without needing third-party animation middleware.
**Engineering details (≤3 sentences):** Opt-in via Studio Beta Features; selected per-experience under Avatar Settings > Movement > Motion System; built on Roblox's Animation Graphs runtime.
**Limitation / caveats (≤3 sentences):** Beta only — not yet the default for new or existing templates; Roblox gives no GA date.

---

### Announced only (not yet usable)
- Terrain Early Access — Signed Distance Fields, Virtual Texturing, Projected Decals (plus Stamp/Flatten/Fill Water terrain tools) · Roblox · 2026-12-02 · https://devforum.roblox.com/t/create-expansive-immersive-worlds-signed-distance-fields-virtual-texturing-and-projected-decals/5012799
- Input Action System motion-sensor input (gyro/accelerometer bindings for tilt-to-steer, gyro aiming, gesture detection) · Roblox · 2026-12-08 · https://devforum.roblox.com/t/early-access-program-build-motion-controls-with-the-input-action-system/5023613

Near-misses: 0 (the AnimatedImage Early Access → Studio Beta tier change, dated 2026-12-02, was already reported in the 2026-12-07 Monday sweep — state/product_seen.json already carried that exact update — so it is excluded here as previously reported, not re-listed. One sub-threshold item also excluded — Roblox "Studio MCP Server Updates: More Open Cloud Access and Avatar Item Validation," 2026-12-03, adds a validation Skill/API scopes to an already-tracked product with no tier/version/platform/pricing change; one lead dropped for lacking a primary source — a reported Tencent Cloud Hy3D 3.6 billing-tier change, no official Tencent page found; one lead dropped as off-topic — Alibaba Model Studio's "happywan" video-generation model, plain text/image/reference-to-video with no world-model framing).
Verification: all primary-source URLs above were fetched directly and dates/claims confirmed against Roblox's own devforum posts; this was a daily light check (not the Monday full sweep), covering NVIDIA, Unreal Engine, Unity, Roblox, Adobe, Tencent Hunyuan, ByteDance Seed/Volcano Engine, Alibaba Model Studio, Kuaishou Kling, and PlayStation Blog — only Roblox had qualifying items this window.
