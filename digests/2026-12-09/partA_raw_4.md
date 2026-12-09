## Atlas: Autoregressive View Synthesis from Reconstruction to Generation
- **arXiv:** 2612.12474 · https://arxiv.org/abs/2612.12474
- **Submitted:** 2026-12-08 (v1)
- **Authors:** Keunhong Park, Justin Johnson, Ben Mildenhall, Panini Bhamidipati, Jason Bunk, Minhao Chen, Zeyi Chen, Jen-Hao Cheng, Karan Desai, Mohamed El Banani, Raghav Garg, Nikunj Gupta, Winnie Lin, Baqiao Liu, Bailey Miller, Eryn Qian, Katja Schwarz, Gowthami Somepalli, Chris Wendler, Chao-Yuan Wu, Chongjie Ye, Hao Zhang, Bingbing Zhuang, Daniel Chao, Mukesh Hira, Yi Hua, Eunjae Kim, Neilson Koerner-Safrata, Oscar Lorentzon, Anushka Sagar, Joned Sarwar, Madhumitha Sivaraj, Vibhaa Sivaraman, Andreas Sundquist, Zach Teed, David Tian, Jos van der Westhuizen, Yunhua Zhang, Yufeng Zhou, Martin Casado, Bardienus Duisterhof, Sheldon Lewis, Alexander Mcneilly, David Pantera, Li Fei-Fei
- **Qualifying affiliation(s):** World Labs — all listed authors (single company affiliation on the paper); FLAG: borderline — World Labs is not on the explicit company list, but is a prominent, well-funded spatial-intelligence lab (founded by Li Fei-Fei, with former Google/NVIDIA researchers Ben Mildenhall and Justin Johnson as project leads), of comparable standing to the listed companies.
- **Categories:** cs.CV, cs.AI
- **Open release:** none stated in the paper text read; project page only (https://worldlabs.ai/blog/atlas-paper) — no code/weights/demo release statement found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Atlas is an autoregressive diffusion model that unifies 3D reconstruction and generation, treating them as two ends of a single spectrum rather than separate tasks. It produces one frame at a time, conditioned on all prior frames whether observed or generated, representing scenes as "posed spacetime images" via a new camera encoding scheme. The authors report it beats previous methods in nearly every setting on novel view synthesis benchmarks, from dense to sparse inputs.

**Purpose (≤3 sentences):** The paper argues reconstruction and generation share the same underlying requirement — producing consistent views of a world — differing only in how much the input constrains the output, and builds one model to span that spectrum. This design lets Atlas train directly on large-scale image and video data rather than requiring paired 3D supervision. It is evaluated on view-synthesis and reconstruction benchmarks including Mip-NeRF 360, DL3DV-140, DTU, ETH3D, KITTI, ScanNet, RealEstate10K, and Tanks and Temples.

**Breakthrough (≤3 sentences):** The authors report that Atlas "beats previous methods in nearly every setting, from dense to sparse inputs" on novel view synthesis benchmarks. They further report that, once post-trained on depth data, Atlas outperforms specialist models built specifically for 3D reconstruction. The final model is a 14B-parameter network with a 460K-token native context (128 frames at 1280×720).

**Tools & method (≤3 sentences):** Atlas is a diffusion model conditioned on text, images, depth maps, and timestamps, using a novel camera encoding scheme and the posed-spacetime-image representation. Training data is internal images/video posed with an internal structure-from-motion pipeline (Kannala–Brandt and Brown–Conrady camera models), plus unspecified smaller depth datasets for depth post-training; the system uses HSDP with Ulysses sharding, BF16 attention, and MXFP8 matmuls.

**Limitation (≤3 sentences):** The authors state that autoregressive drift "frustrates streaming inference" on long rollouts, only partly mitigated by hierarchical sampling and self-gradient forcing. They note videos generated at high FPS flicker between frames, which they suggest may stem from using an image VAE rather than a video VAE. They also state Atlas takes camera poses as input but does not predict them, unlike the comparison method VGGT-Ω.

---

## Hybrid3D-RL: Hybrid-Space Reinforcement Learning for High-Fidelity 3D Generation
- **arXiv:** 2612.12430 · https://arxiv.org/abs/2612.12430
- **Submitted:** 2026-12-08 (v1)
- **Authors:** Jiaye Fu, Youtian Lin, Shuang Wu, Jiachen Qian, Siwei Ma, Feihu Zhang, Jiaqi Zhang, Yao Yao
- **Qualifying affiliation(s):** Envision AI — Jiaye Fu and Jiachen Qian (internship at Envision AI), Feihu Zhang (Envision AI); FLAG: borderline — Envision AI is not on the explicit company list; it is a Shenzhen spatial/physical-AI foundation-model startup founded in 2026 by ex-Apple spatial-AI chief Long Quan and DreamTech co-founder Feihu Zhang, working directly in the tracked 3D-generation domain.
- **Categories:** cs.CV
- **Open release:** none stated
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Hybrid3D-RL is a reinforcement-learning post-training framework for improving high-fidelity, single-image-to-3D generation with a VoxSet-based generator. It combines an explicit, rendering-based appearance reward with an Implicit Latent Reward Model (I-LRM) that scores mesh quality directly from latent representations without decoding. The authors report consistent gains over the pre-trained base generator and several other 3D generation systems.

**Purpose (≤3 sentences):** RL post-training is already standard for image/video generation but hard to extend to 3D: rewards computed from rendered images alone miss geometric quality, while explicit 3D-metric supervision is ill-posed for single-image inputs because unobserved regions have no uniquely determined geometry. I-LRM is trained without human annotation, using preference pairs built through multi-granularity VAE re-encoding. HRPO (Hybrid-space Ranking Preference Optimization) then fuses the implicit latent reward with the explicit appearance reward to post-train the generator.

**Breakthrough (≤3 sentences):** The authors report I-LRM reaches 88.12% ranking accuracy on 1,000 held-out mesh pairs and 85.71% agreement with human preference on 140 generated-mesh pairs. In a 24-participant user study, Hybrid3D-RL wins against the pre-trained model 82.9% of the time on geometric quality and 71.7% on image-geometry consistency (ties counted in the denominator). On image-to-3D tests it scores highest among compared systems including Hunyuan3D-2.1, Direct3D-S2, UltraShape-1.0, and TRELLIS.2 on Uni3D/OpenShape/ULIP-2 metrics.

**Tools & method (≤3 sentences):** Source meshes are 25% Objaverse, 25% Objaverse-XL, and 50% licensed private data (~520K meshes for pretraining, ~10K for I-LRM, ~4K image-conditioned examples for HRPO). The Stage-2 model is a 4B-parameter DiT paired with a 3B-parameter VAE, trained on 16 NVIDIA A800 GPUs (~12 hours for I-LRM, ~2 days for HRPO); inference cost was measured on an NVIDIA L20-48GB.

**Limitation (≤3 sentences):** The authors state their single scalar reward entangles geometric quality with image-geometry consistency, so users cannot independently control the trade-off between the two. They list disentangled, controllable rewards as future work.

---

## Seen2Map: Generative 3D Scene Priors for Active Mapping
- **arXiv:** 2612.12324 · https://arxiv.org/abs/2612.12324
- **Submitted:** 2026-12-08 (v1)
- **Authors:** Jiahui Zhang, Feng Qiao, M. Usman Rafique, Yu Zhang
- **Qualifying affiliation(s):** Zoox, Inc. — listed as one of three group affiliations (Boise State University, Washington University in St. Louis, Zoox, Inc.) on the paper's flattened author block; the arXiv HTML did not preserve which specific author maps to Zoox. FLAG: borderline — Zoox is an Amazon subsidiary (self-driving vehicles), not itself on the explicit company list.
- **Categories:** cs.CV, cs.RO
- **Open release:** none stated; project page https://seen2map.github.io hosts a supplementary video only
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Seen2Map is a framework for active 3D mapping that uses generative 3D scene priors, instead of deterministic occupancy prediction, to choose camera viewpoints that reveal the most unseen surface within a limited movement budget. It encodes a partial 3D map into a shared latent volume and projects it along each candidate's viewing frustum to generate only the surfaces relevant to coverage scoring, avoiding dense per-candidate volume decoding. A two-step generative replanner then selects viewpoints maximizing combined new coverage.

**Purpose (≤3 sentences):** The authors note that existing deterministic occupancy predictors (e.g. SCONE, MACARONS, MAGICIAN) average over the many plausible structures behind occlusions, producing blurry geometry, and compensate with costly beam search over hundreds of candidate views per step. Seen2Map aims to improve both exploration performance and planning efficiency by replacing this with a rectified-flow-based generative prior. It is trained and evaluated on indoor (Matterport3D) and outdoor (Macarons++) benchmarks.

**Breakthrough (≤3 sentences):** The authors report a 44.0% AUC@20 improvement over MAGICIAN on the outdoor Macarons++ benchmark while evaluating only 38 candidate viewpoints per step versus 599 (16× fewer), reaching 80% coverage 2.4× faster (119 s vs. 283 s). On indoor Matterport3D validation floors, Seen2Map reaches 0.568 final coverage at 150 steps versus 0.410 for SCONE and 0.363 for MAGICIAN — a reported 38.5% gain over the strongest baseline.

**Tools & method (≤3 sentences):** The method pairs a 3D VAE that encodes a partial TSDF map into a latent volume (refreshed every 10 steps) with frustum-guided projection, a conditional rectified-flow U-Net that predicts first-surface hits only within unobserved ray intervals (K=4 samples, 10 Euler steps), and a two-step joint-coverage replanner that executes only the first move before replanning. Training ran for 40,000 iterations on four NVIDIA L40S GPUs, using the Matterport3D training split and Macarons++ training scenes; runtime comparisons also used NVIDIA L40S GPUs.

**Limitation (≤3 sentences):** The authors state the method chooses among discrete candidate viewpoints in static scenes with known camera poses, leaving continuous trajectory optimization under localization/sensor noise, and dynamic or semantic exploration, as future work. They also report in an appendix that two-step lookahead can delay reaching distant informative regions when the starting pose is locally constrained, and that deeper lookahead did not consistently help.

---

# Near-misses
- 2612.12429 · Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction · academic-only (Singapore Management University, Harbin Institute of Technology Shenzhen, Hangzhou Dianzi University; no industry co-author)
- 2612.12409 · MotionID: Motion-Aware Identity Anchoring for Identity-Preserving Video Generation · academic-only (Guangdong University of Technology, Hiroshima University; no industry co-author)
- 2612.12344 · StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation · academic-only (Hong Kong University of Science and Technology; MiniMax-H3 appears only as the evaluated baseline model, not an author affiliation)
- 2612.12341 · ARMem: Autoregressive Latent Memory for Streaming Video Generation · off-topic (Wuhan University + Tencent Youtu Lab authors would satisfy the affiliation gate, but the paper is a general long-video-generation memory technique with no 3D, world-model/simulation, character-animation, or game-engine framing)
- 2612.12298 · UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation · academic-only (Independent University Bangladesh and Therap (BD) Ltd. authors; one author's affiliation line names "Amazon GenAI," but the paper's own footnote states "Work does not relate to position at Amazon," so no genuine qualifying industry affiliation)
- 2612.12293 · RAPID: Route-Conditioned Diffusion for Controllable Motion Generation · academic-only (Southern University of Science and Technology, Lingnan University, University of Science and Technology of China; no industry co-author)
- 2612.12185 · Tokenized Neural Fields: Structured Representations of Continuous Signals · academic-only (no institutional affiliation shown on either the abstract or HTML page); also off-topic (a general continuous-signal tokenization method evaluated mainly on physics/weather data, with 3D scenes only one of several test domains)
- 2612.12180 · TAP3R: Temporal Annealing of Pacing for Recurrent 3D Reconstruction · academic-only (University of Washington, Boston University; no industry co-author)
- 2612.12136 · AGT: Amodal 4D Reconstruction from Obstructed Driving Videos · academic-only (University of Michigan, Texas A&M, University of Liverpool, and General Motors; GM is an automotive manufacturer, not a qualifying 3D/world-model/animation/game-engine industry lab)
- 2612.12129 · SAM 4D: Temporally Coherent Online Object Reconstruction · academic-only (University of Freiburg; builds on Meta's SAM 3D as a base model/tool, which does not establish a Meta author affiliation)
- 2612.12106 · FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments · off-topic (Michigan State University, University of Groningen, Wayne State University; a multi-agent fire-rescue navigation benchmark, not 3D/world-model/character-animation/game-engine, and no industry co-author)
