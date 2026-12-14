**[B02] Unity 6.7 LTS (Surface Cache Global Illumination, Native Neural Texture Compression, CoreCLR migration tooling)**
- **Company:** Unity
- **Status:** GA (LTS) · **Released:** 2026-12-09 · **New**
- **Surface:** Engine (Unity Editor, Long-Term-Support release)
- **Primary source:** <https://unity.com/blog/unity-6.7-lts-is-now-available>
- **Underlying research:** no traceable paper
- **Availability:** GA now, free to Unity users as the final release of the Unity 6 family, with two years of LTS support; adds a Steam build profile and XREAL AURA / Meta VR Glasses platform support; positioned as the upgrade path to Unity 7 (expected early 2027).

**What shipped:** Unity shipped 6.7 LTS on 2026-12-09, calling it "the last release of the Unity 6 family." It adds Surface Cache Global Illumination — Unity states this brings "dynamic, real-time indirect lighting" "without baking or lightmap UV authoring," scaling "from high-end consoles to mobile" — and Native Neural Texture Compression, which Unity says "uses a trained model to compress textures far beyond traditional formats at near-lossless quality." It also ships a Project Auditor view flagging Mono-dependent code ahead of Unity 7's CoreCLR migration, a public experimental CoreCLR desktop player, and a new Unity CLI for build automation and coding-agent workflows.
**What research it translates:** Unity attributes Native Neural Texture Compression to "a trained model" but cites no specific paper, author, or model name, and gives no citation for Surface Cache GI either — no traceable paper from Unity's own sources.
**Practical significance:** Unity states Surface Cache GI gives projects dynamic indirect lighting by default with no bake step, targeting console/PC and mobile alike, and that Native Neural Texture Compression cuts runtime memory and download sizes for textures.
**Engineering details:** Ships as Unity Editor 6000.7, with two years of LTS support.
