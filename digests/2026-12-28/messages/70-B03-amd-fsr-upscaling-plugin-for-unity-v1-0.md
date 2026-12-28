**[B03] AMD FSR Upscaling plugin for Unity (v1.0.0)**
- **Company:** AMD (borderline — tracked list includes AMD/GPUOpen by exception)
- **Status:** GA · **Released:** 2026-12-15 · **New**
- **Surface:** GPUOpen developer tools / Unity Asset integration (open-source plugin)
- **Primary source:** <https://gpuopen.com/learn/unity-fsr/>
- **Underlying research:** no traceable paper (AMD has not published an arXiv/technical paper for the FSR 4 ML upscaler; GPUOpen describes it only as trained on AMD Instinct GPUs on proprietary game data)
- **Availability:** Open source, MIT license, source on GitHub (GPUOpen-LibrariesAndSDKs/AMD-FSR-Unity). Targets Unity 2022 LTS (2022.3) with modified HDRP or URP 14.0.12 packages; Unity 6 LTS support "planned for a later update." Built-in Render Pipeline not supported.

**What shipped:** AMD released the first official FSR plugin for Unity, bundling the ML-based FSR Upscaling 4.1.2 (DX12/Vulkan, RDNA 2/3/4 + select Ryzen AI iGPUs), the analytical FSR 3.1.6 fallback for RX 500-series-and-up GPUs from any vendor, and an FSR 2.2.1 DirectX 11 path.
**What research it translates:** The plugin packages AMD's existing FSR Upscaling 4 ML model (already shipped as "Redstone" in the FSR SDK and the Unreal Engine plugin) for a new engine target rather than introducing a new algorithm.
**Practical significance:** Unity developers previously had no first-party AMD upscaler and relied on third-party Asset Store ports of FSR 2/3; this gives Unity studios the same ML-based upscaler already available to Unreal Engine titles, with broad AMD hardware support down to RDNA 2 and non-AMD GPUs via the FSR 3/2 fallbacks.
**Engineering details:** The release ships as modified copies of Unity's own HDRP/URP packages (version-pinned to 14.0.12), meaning each future plugin release will be tied to a specific Unity render-pipeline package version.
