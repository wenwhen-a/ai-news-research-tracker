**[B02] Roblox Studio — Materials: Coat, Occlusion, and New Surface Controls (Early Access)**
- **Company:** Roblox
- **Status:** Public beta/preview (Early Access Program) · **Released:** 2026-12-11 · **New**
- **Surface:** engine / studio tool (Roblox Studio, SurfaceAppearance material system)
- **Primary source:** <https://devforum.roblox.com/t/early-access-build-richer-more-believable-materials-coat-occlusion-and-new-surface-controls/5027583>
- **Underlying research:** no traceable paper
- **Availability:** Early Access Program — creators apply via a survey, then opt in under Early Access Programs in account settings and restart Studio; no price given

**What shipped:** Roblox added runtime-adjustable Roughness, Metalness, and SpecularWeight controls, a transparent "Coat" glossy layer (for car paint, lacquer, glazed ceramic), and an "Occlusion" system (an ambient-occlusion map plus a generated micro-occlusion effect) to its SurfaceAppearance material pipeline, per the devforum announcement.
**What research it translates:** This is a standard PBR (physically based rendering) feature set — clear-coat and occlusion maps are long-established real-time rendering techniques — and Roblox's post cites no specific paper or model behind it.
**Practical significance:** Roblox states creators previously had to edit and re-upload textures to change a surface's finish; the new controls let a single texture set drive multiple finishes, and occlusion adds visual depth to seams and crevices without extra art assets.
**Engineering details:** Coat adds a second reflection calculation whose cost scales with screen coverage and light count; occlusion loads only for materials using it and fades with distance, and both scale back at lower graphics-quality settings, per Roblox.
