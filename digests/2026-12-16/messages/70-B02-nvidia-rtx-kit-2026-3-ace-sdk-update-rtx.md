**[B02 · Update] NVIDIA RTX Kit 2026.3 + ACE SDK update (RTX Character Rendering 1.4, RTX Neural Shading 1.4, RTX Mega Geometry 2.0, ACE Nemotron Speech 3.5 Streaming ASR, Qwen3 TTS)**
- **Company:** NVIDIA
- **Status:** GA · **Released:** 2026-12-15 · **Update**
- **Surface:** graphics API / SDK (RTX Kit — RTX Neural Shading, RTX Neural Texture Compression; consumed via DirectX 12 game engines)
- **Primary source:** <https://developer.nvidia.com/blog/whats-new-for-game-developers-directx-shader-model-6-10-and-rtx-mega-geometry/>
- **Underlying research:** no traceable paper (post links none)
- **Availability:** Agility SDK 1.621 (DirectX 12), free via NVIDIA Developer Program sign-in for the developer driver; Nsight Graphics capture/replay support for the new API (article cites Agility SDK 1.721 for the Nsight preview, inconsistent with the 1.621 release version it also cites).

**What shipped:** Update since 2026-09-22: NVIDIA states that DirectX Linear Algebra (LinAlg) — which merges the previously separate Cooperative Vectors and WaveMMA previews — is now "generally available in Shader Model 6.10" via Agility SDK 1.621, letting developers "run neural network operations in HLSL shaders on NVIDIA RTX GPUs." NVIDIA states the RTX Neural Texture Compression SDK "now includes a platform-independent LinAlg path," where compression support "was previously limited to CUDA," and that the RTX Neural Shading SDK will support the newly-GA API through RTX Kit.
**What research it translates:** RTX Neural Shading and RTX Neural Texture Compression run small neural networks inside real-time shaders to compress textures and shade materials; this update moves the DirectX-side inference API underlying both (LinAlg) from preview to general availability.
