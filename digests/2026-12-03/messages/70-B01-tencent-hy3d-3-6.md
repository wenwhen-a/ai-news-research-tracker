**[B01] Tencent Hy3D 3.6**
- **Company:** Tencent
- **Status:** GA · **Released:** 2026-11-30 · **New**
- **Surface:** cloud API (Tencent Cloud TokenHub) + studio tools (Tencent Design Miora, LAP, WorkRally) + consumer app (Hunyuan 3D Creation Engine)
- **Primary source:** <https://www.prnewswire.com/news-releases/tencent-launches-hy3d-3-6-to-advance-professional-3d-asset-generation-302952420.html>
- **Underlying research:** no traceable paper (the release names no paper; the model's earlier generation is documented in "Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation," arXiv:2501.12202, but Tencent does not state this as 3.6's basis, so it is not recorded as the underlying paper)
- **Availability:** API via Tencent Cloud TokenHub (100 free trial credits for new users, no paid pricing stated); integrated into Tencent Design Miora, LAP (Tencent Games' asset platform) and WorkRally; the consumer Hunyuan 3D Creation Engine site offers 5 free generations/day; no open-weights statement for this version.

**What shipped:** Tencent released Hy3D 3.6 on November 30, 2026, a 3D-asset generation model upgrade aimed at professional workflows, adding higher-fidelity high-poly geometry with clearer component boundaries and physically-based-rendering (PBR) texture generation for skin, fabric, metal, wood and leather.
**What research it translates:** Tencent states the version involved changes to training data, a variational-autoencoder-plus-diffusion-transformer architecture, and post-training via supervised fine-tuning and direct preference optimization, but names no specific paper for this release; the Hy3D line's earlier generations are documented in arXiv:2501.12202 (Hunyuan3D 2.0) and a since-superseded 3.0 system card.
