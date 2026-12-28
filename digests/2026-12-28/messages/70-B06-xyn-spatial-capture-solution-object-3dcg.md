**[B06] XYN Spatial Capture Solution — Object 3DCG Asset Generation**
- **Company:** Sony (Sony Interactive Entertainment's consumer electronics sibling, Sony Marketing/Sony Electronics — XYN brand)
- **Status:** GA · **Released:** 2026-10-27/28 · **New**
- **Surface:** Studio tool / cloud app (virtual production & game-asset pipeline)
- **Primary source:** <https://xyn.sony.net/en/news/news/2026-spatial-press_02> (corroborated by <https://www.sony.jp/professional/News/Press/20261027/>)
- **Underlying research:** "no traceable paper" (Sony names only its internal "XYN Venus" generation algorithm; no arXiv or publication found)
- **Availability:** XYN Spatial Scan (cloud app), XYN Spatial Scan Navi (capture app), XYN Spatial Renderer Plugin (Unreal Engine). Rolled out in Japan and North America. Pricing tiers: Free, Creation 500 (¥3,300/mo), Creation 2000 (¥11,108/mo), Creation 2000 + Renderer (¥34,494/mo), plus pay-as-you-go Tokens (¥3,300 / 500 tokens).

**What shipped:** Sony's XYN Venus algorithm, previously used only to generate background CG assets for virtual-production shoots, now also generates standalone 3D object assets from a spatial capture of up to 500 images.
**What research it translates:** Sony describes Venus only as a proprietary generation algorithm distinct from photogrammetry and Gaussian splatting, claiming it better handles reflective/glossy surfaces, glass transparency, and thin structures.
**Practical significance:** Sony states the feature is meant to let game, film, and digital-twin teams turn a real object into a usable 3D asset without a dedicated photogrammetry rig, as a self-serve cloud workflow integrated with its existing Unreal Engine renderer plugin.
**Engineering details:** Processing is cloud-hosted; capture is done via the XYN Spatial Scan Navi mobile app (now with an object-capture guidance mode), and results are previewed/downloaded as PLY via the XYN Spatial Scan web app.
