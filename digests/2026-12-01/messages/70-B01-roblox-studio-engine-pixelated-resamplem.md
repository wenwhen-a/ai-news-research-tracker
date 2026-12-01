**[B01] Roblox Studio/Engine — Pixelated ResampleMode for Meshes, Decals, and Textures**
- **Company:** Roblox
- **Status:** GA · **Released:** 2026-11-24
- **Surface:** Engine / studio tool (rendering property on 3D surfaces)
- **Primary source:** <https://devforum.roblox.com/t/keep-pixel-art-sharp-on-meshes-decals-and-textures/5003488>
- **Underlying research:** no traceable paper
- **Availability:** Opt-in now for every creator via `ResampleMode = Enum.ResamplerMode.Pixelated` on `SurfaceAppearance`, `Decal`, and `Texture` instances; no waitlist or beta flag mentioned; existing games are unaffected until a creator switches the property (default remains `Default`).

**What shipped:** Roblox added a new "Pixelated" resampling mode for `SurfaceAppearance`, `Decal`, and `Texture` instances that renders each source pixel as a crisp square on 3D surfaces instead of the previous default bilinear blur.
**What research it translates:** This is a conventional real-time texture-filtering feature (nearest-neighbor-style resampling), not a model derived from a published paper; Roblox's own announcement cites no research basis, consistent with "no traceable paper."
**Practical significance:** Roblox states the feature replaces long-standing community workarounds — upscaling textures before import or writing custom nearest-neighbor scripts — that pixel-art-style Roblox games had relied on for years, per numerous prior Developer Forum feature requests.
**Engineering details:** The property is set per-instance; on a `SurfaceAppearance` with multiple PBR maps, every map is sampled on the color map's pixel grid, and on a tiled `Texture` the setting applies to every tile.
