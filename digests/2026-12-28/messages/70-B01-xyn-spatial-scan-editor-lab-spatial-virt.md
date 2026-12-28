**[B01] XYN Spatial Scan Editor (Lab) & Spatial Virtual Videographer (Lab)**
- **Company:** Sony (XYN brand, Sony Electronics)
- **Status:** Public beta/preview (labeled "Lab") · **Released:** 2026-12-28 · **New**
- **Surface:** Studio tool (web apps) for 3D/virtual-production pipelines
- **Primary source:** <https://xyn.sony.net/en/news/new-lab-apps-released-spatial-scan-editor-and-spatial-virtual-videographer>
- **Underlying research:** "no traceable paper" (no model name or citation given beyond "AI-generated camera work")
- **Availability:** Web browser, sign-in via XYN Account; object-selection tooling requires scans generated with XYN Spatial Scan's "Venus FE" or "Venus H FE (Beta)" modes. No price disclosed.

**What shipped:** Two new browser-based Lab tools for working with Gaussian Splat captures (.ply/.splat/.ksplat/.sog/.spz): Spatial Scan Editor lets users level a scene, delete/duplicate elements, set real-world scale, and fill holes; Spatial Virtual Videographer turns a Gaussian Splat scene into video, with camera moves either AI-generated, hand-drawn as a path, or chosen from a template, exporting MP4 and USD camera data.
**What research it translates:** Not disclosed; Sony names no model or paper for either the splat-editing operations or the AI camera-path generation.
**Practical significance:** Sony frames the Videographer tool as usable for previsualization — letting a virtual-production or game-cinematics team turn a captured 3D scene directly into a rough camera-blocked video without manual keyframing, while the Editor cleans up capture artifacts before that use.
**Engineering details:** Fully web/browser-based against XYN's cloud backend; outputs for the Videographer include both a rendered MP4 and a USD camera track for re-use in other 3D tools.
