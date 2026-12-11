**[B01] NVIDIA Reflex 2 with Frame Warp (shipped in THE FINALS)**
- **Company:** NVIDIA
- **Status:** GA · **Released:** 2026-12-09 · **New**
- **Surface:** GeForce news / shipped game (Embark Studios' THE FINALS)
- **Primary source:** <https://www.nvidia.com/en-us/geforce/news/reflex-2-frame-warp-available-now-in-the-finals/>
- **Underlying research:** no traceable paper — Frame Warp is a shipped extension of NVIDIA's Reflex low-latency line (camera-space frame reprojection/extrapolation) that NVIDIA had previously described only as a research/demo concept.
- **Availability:** Available now in Embark Studios' THE FINALS on GeForce RTX GPUs and RTX Spark, requiring the matching game update. NVIDIA states a Reflex 2 SDK will follow so other developers can add Frame Warp to their own multiplayer titles.

**What shipped:** NVIDIA states it has "released NVIDIA Reflex 2 with Frame Warp for Embark Studios' THE FINALS," the first shipped game to carry Frame Warp, which NVIDIA's own article previously described only as a research concept.
**What research it translates:** Real-time rendering latency reduction via camera-space frame reprojection/warping, a technique conceptually related to VR asynchronous reprojection/space-warp, adapted for flat-panel competitive multiplayer rendering.
**Practical significance:** NVIDIA's own 4K/RTX 5070 benchmark shows latency falling from 50ms (no Reflex) to 26ms (Low Latency) to 13ms (Frame Warp) — the first real-world, shipped validation of the Frame Warp concept, with an SDK promised next so other studios can adopt it.
**Engineering details:** Frame Warp only corrects camera-rotation latency, not mouse-click/fire latency, and NVIDIA states Reflex 2 is not compatible with DLSS Frame Generation.
**Limitation / caveats:** Single-game launch so far with no SDK yet for third-party studios; does not address click-input latency; incompatible with DLSS Frame Generation.
