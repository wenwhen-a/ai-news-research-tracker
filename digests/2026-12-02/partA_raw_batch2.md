## 4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution
- **arXiv:** 2612.01299 · https://arxiv.org/abs/2612.01299
- **Submitted:** 2026-12-01
- **Authors:** Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu
- **Qualifying affiliation(s):** Huawei Technologies Co., Ltd. (2012 Laboratories) — Wenhao Hong, Yi Wei, Siwei Liu (co-authors listed at HKUST as well); FLAG: borderline
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** 4K4World is a feed-forward 3D Gaussian Splatting framework that builds a 4K-resolution, novel-view scene from fewer than 10 forward-facing 4K images in about 2 seconds. It fuses multi-view observations into a sparse, non-uniform frustum voxel grid (finer cells near the camera, coarser farther away) and injects 2K/4K image features, then applies a learned refiner that uses rendering error to correct the Gaussians. Trained only on the DL3DV dataset, the authors report it outperforms feed-forward and per-scene optimization baselines on six real and synthetic indoor/outdoor datasets.

**Purpose (≤3 sentences):** High-resolution (4K) novel-view synthesis is normally constrained by the memory and compute cost of feed-forward Gaussian Splatting at scale. The authors aim to make feed-forward 3D reconstruction practical at 4K from only a handful of sparse input views.

**Breakthrough (≤3 sentences):** The authors report that combining the sparse non-uniform voxel grid with multi-resolution (2K/4K) feature injection and an error-driven refiner lets the method reach 4K reconstruction in roughly 2 seconds while outperforming prior feed-forward and per-scene optimization baselines across six datasets.

**Tools & method (≤3 sentences):** The method fuses multi-view observations into a sparse frustum voxel grid, adds 2K/4K image features to recover fine detail, and trains a refiner that compares renders against the input images to correct voxel features and Gaussians; training uses only the DL3DV dataset.

**Limitation (≤3 sentences):** As described, the method is scoped to fewer-than-10, forward-facing 4K input images and is trained on a single dataset (DL3DV); no broader limitations section was surfaced in the sources checked.

## Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models
- **arXiv:** 2612.01206 · https://arxiv.org/abs/2612.01206
- **Submitted:** 2026-12-01
- **Authors:** Xijun Wang, Yizhen Zhang, Zanwei Zhou, Yuchi Xu, Liangyu Yuan, Yicheng Ji, Wenbo Su, Xin Li, Zhibo Chen, Bo Zheng
- **Qualifying affiliation(s):** Alibaba Group — Xijun Wang, Yizhen Zhang, Zanwei Zhou, Yuchi Xu, Wenbo Su, Xin Li, Zhibo Chen, Bo Zheng (co-authors also listed at University of Science and Technology of China)
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Video-PiD is a pixel-space diffusion renderer for interactive video world models that converts generative latents directly into high-resolution, temporally consistent video in a single forward pass per chunk, replacing a separate VAE decoder plus refinement model. A transformer handles spatiotemporal context while a parallel causal convolutional branch adds fine detail, and lightweight interfaces let one renderer serve several upstream video generators.

**Purpose (≤3 sentences):** Interactive video world models need high-fidelity, low-latency, temporally consistent rendering, but low-resolution latents and few-step sampling typically degrade quality, and standard decode-then-refine pipelines add extra overhead.

**Breakthrough (≤3 sentences):** The authors report that at 2560×1440 on the GenRender-300 benchmark, across five video generators, Video-PiD improves four perceptual quality metrics while running about 2.06–2.09x faster and using 8.1–11.2% less peak GPU memory than VAE decoding followed by FlashVSR Plus Turbo.

**Tools & method (≤3 sentences):** The renderer combines a transformer for spatiotemporal context with a parallel causal convolutional branch for fine detail; it is trained from scratch with a progressive curriculum, fine-tuned on a mix of real and generated data, then post-trained with adversarial losses to enable one-step rendering, and evaluated on GenRender-300 across five upstream generators.

**Limitation (≤3 sentences):** The authors state the renderer needs adaptation/fine-tuning on pseudo-high-quality targets to suppress blur, hallucination, and flicker specific to each upstream generator's outputs, indicating the base renderer does not generalize cleanly without this adaptation step.

## QUADify: Extracting Meshes with Pixel-level Details and Materials from Images
- **arXiv:** 2612.00535 · https://arxiv.org/abs/2612.00535
- **Submitted:** 2026-11-30
- **Authors:** Maximilian Fruehauf, Hayko Riemenschneider, Markus Gross, Christopher Schroers
- **Qualifying affiliation(s):** DisneyResearch|Studios — Hayko Riemenschneider, Markus Gross, Christopher Schroers (Maximilian Fruehauf also at ETH Zürich / DisneyResearch|Studios); FLAG: borderline
- **Categories:** cs.CV (primary); cs.GR (cross-listed)
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** QUADify extracts regular, quad-dominant meshes directly from posed images, learning shape and quad topology end-to-end through a neural implicit representation and a differentiable re-meshing objective. It then applies Catmull-Clark subdivision with per-vertex displacement to recover pixel-level detail, and uses differentiable rendering to decompose materials and lighting.

**Purpose (≤3 sentences):** Automatically reconstructed 3D meshes often have excessive, irregular triangles that are difficult for artists to edit. The authors aim to produce clean, quad-dominant, editable meshes with displacement and material/lighting decomposition suited to production pipelines.

**Breakthrough (≤3 sentences):** The authors report state-of-the-art geometric accuracy together with lightweight meshes (carrying displacement and textures) that are compatible with professional renderers and game engines.

**Tools & method (≤3 sentences):** The method jointly learns an implicit shape and its quad topology via a differentiable re-meshing objective, applies Catmull-Clark subdivision with vertex displacement for pixel-level detail, and uses differentiable rendering to separate materials and lighting, all from posed input images.

**Limitation (≤3 sentences):** No explicit limitations section was surfaced in the sources checked beyond the method's dependence on posed-image inputs and its differentiable re-meshing/rendering pipeline.

## Large Language and Vision-Language Models as World Models: A Survey
- **arXiv:** 2612.00190 · https://arxiv.org/abs/2612.00190
- **Submitted:** 2026-11-30
- **Authors:** Azmine Toushik Wasi, Sadia Tasnim Meem, Riashat Islam, Md Rizwan Parvez
- **Qualifying affiliation(s):** Microsoft AI Frontiers — Riashat Islam
- **Categories:** cs.LG (primary); cs.CL, cs.CV (cross-listed)
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** This survey organizes the literature on large language models (LLMs) and vision-language models (VLMs) as predictive "world models" able to capture state, causality, and dynamics, rather than only processing text or images. It presents a theoretical taxonomy (pixel-space generative simulators, latent-space predictive architectures, neuro-symbolic/code-coupled models, autoregressive foundation models, hybrid mixtures) alongside an application taxonomy spanning autonomous driving, embodied robotics, interactive simulation and gaming, and social/agentic simulation. The paper is noted as accepted to AACL-IJCNLP 2026 (Findings).

**Purpose (≤3 sentences):** The authors aim to map and synthesize a fast-growing body of work that treats LLMs/VLMs as general-purpose world models, clarifying how different architectural approaches relate to application domains including interactive simulation and gaming.

**Breakthrough (≤3 sentences):** The authors conclude that autoregressive transformers already show emergent topological and causal reasoning, but argue that "robust physical world modeling requires moving beyond next-token prediction," and advocate hybrid architectures combining generative diffusion models with symbolic grounding.

**Tools & method (≤3 sentences):** As a survey, the contribution is the organization of existing literature into the two cross-cutting taxonomies described above, rather than a new model, dataset, or benchmark.

**Limitation (≤3 sentences):** The authors' own conclusion doubles as the field's stated limitation: current next-token-prediction-based autoregressive models alone are, in the authors' assessment, insufficient for robust physical world modeling, which they frame as the main open gap.

# Near-misses
- 2612.00916 · DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation · no verifiable industry affiliation (authors listed at Elastic Robotics and Shanghai Jiao Tong University; Elastic Robotics is not a tracked company and the regex hint "Google" was not found) and off-topic: pure robotics dexterous-manipulation control
- 2612.00753 · Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views · academic only (Oregon State University; regex hint "NetEase" not found in affiliations)
- 2612.00552 · Linearize the World: A Linear-Quadratic Control Framework for World Models · academic only (UC Berkeley IEOR) and off-topic: generic control-theoretic image-goal world model with no 3D/game/character-animation angle
- 2612.00517 · AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation · affiliation found is Nokia (not a tracked/qualifying company) and off-topic: musculoskeletal robot motor-control, not game/character animation
- 2612.00289 · Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene · off-topic: core contribution is robot-manipulation policy learning, not 3D/world-models/character-animation/game-engines (industry affiliation Samsung Robotics eXperience was confirmed, but topic fails)
- 2612.00278 · A Miniature Hybrid-Actuated Soft Manipulator with FBG-Based Shape Sensing for Confined Medical Procedures · off-topic: medical soft-robotics hardware (FBG shape sensing for tracheal intubation), unrelated to 3D/world-models/character-animation/game-engines; affiliation unverifiable (no HTML version; abs page lists no affiliations)
- 2612.00215 · GRAVITY: Physically Grounded Audio-Visual Object Removal · off-topic: audio-visual video/sound editing task, not 3D/world-models/character-animation/game-engines (Adobe Research affiliation confirmed via Sayan Nag and Kuldeep Kulkarni, but topic fails)
- 2612.00084 · DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production · off-topic: short-drama video-generation production pipeline, not 3D/world-models/character-animation/game-engines (Baidu Inc. affiliation confirmed for all 10 authors, but topic fails)
