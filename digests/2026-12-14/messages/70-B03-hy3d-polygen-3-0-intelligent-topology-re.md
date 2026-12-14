**[B03] Hy3D PolyGen 3.0 (intelligent-topology / retopology model)**
- **Company:** Tencent
- **Status:** GA · **Released:** 2026-12-09 · **New**
- **Surface:** Studio tool (Hunyuan 3D Studio) + cloud API (Tencent Cloud TokenHub)
- **Primary source:** <https://cloud.tencent.com/act/pro/hy3d>
- **Underlying research:** no traceable paper
- **Availability:** Four variants ship together (Image / Flash Image / Mesh / Flash Mesh 3.0); usable now inside Hunyuan 3D Studio or via the Tencent Cloud TokenHub API, with a free trial; no separate price stated for PolyGen 3.0 itself.

**What shipped:** Tencent's Hunyuan 3D team released Hy3D PolyGen 3.0, an automated retopology model that turns a 2D image or an existing high-poly mesh into a clean, game-ready low-to-mid-poly mesh, in a flagship tier (~30 seconds per asset, per Tencent) and a "flash" tier (as little as 15 seconds for a low-poly pass).
**What research it translates:** No traceable paper. Tencent describes it only as an internal model upgrade — geometric spatial precision raised from 1,024 to 4,096 levels per axis, face cap raised from 20,000 to 60,000 — with no cited technical report.
**Practical significance:** Tencent states generated low-poly meshes are automatically split into independently editable components (e.g., separating a vehicle's hull, turret and tracks), and that across five of its own test cases average quad-face share rose from 58.7% to 88.6%. Tencent states PolyGen 3.0 is already wired into its internal production platforms LAP, Miora and WorkRally.
**Engineering details:** Image-to-low-poly and mesh-to-low-poly retopology are separate model variants, each with a Flash counterpart. Output is tunable up to 60,000 faces at 4,096³ spatial precision with quad-dominant topology.
**Limitation / caveats:** Tencent's product page gives no PolyGen-3.0-specific pricing (only discounted pricing for the separate Hy3D 3.6 generation model).
