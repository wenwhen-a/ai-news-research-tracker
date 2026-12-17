## Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation
- **arXiv:** 2612.27215 · https://arxiv.org/abs/2612.27215
- **Submitted:** 2026-12-16
- **Authors:** Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat
- **Qualifying affiliation(s):** NVIDIA — Chao Liu, Shaowei Liu, Julius Berner, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Arash Vahdat (other authors: UIUC, University of Toronto, Stanford)
- **Categories:** cs.CV, cs.LG
- **Open release:** demo (project page: research.nvidia.com/labs/genair/causal-pdd); no code/weights link found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Causal Parallel Decoding Distillation (Causal PDD) is a single-stage distillation framework for turning video diffusion teachers into few-step autoregressive, causal video generators. It matches the chunk-wise trajectory of a causal teacher together with the window-wise distribution of a bidirectional teacher, and adds a learnable KV compressor/selector that compresses older frames and retrieves relevant history.
**Purpose (≤3 sentences):** Causal (autoregressive) video generation can visually drift over long horizons and needs large context, and prior fixes add extra distillation stages that reduce sample diversity; the authors aim to fix this in a single distillation stage.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art quality and real-time long-horizon consistency on text-to-video, camera-controlled image-to-video, and depth-conditioned video-to-video generation.
**Tools & method (≤3 sentences):** Single-stage distillation combining chunk-wise trajectory matching (causal teacher) with window-wise distribution matching (bidirectional teacher); a learnable KV compressor and selector bounds attention cost over long sequences by compressing/retrieving history.
**Limitation (≤3 sentences):** Not explicitly stated in the available abstract text.

---

## LidarCity: LiDAR Simulation in a Procedurally Generated World
- **arXiv:** 2612.27206 · https://arxiv.org/abs/2612.27206
- **Submitted:** 2026-12-16
- **Authors:** Anastasiia Lelekova, Alexandra Ovsyannikova, Anastasiia Leskova, Daniil Baryshev, Maksim Petukhov, Boris Kovalenko, Vlas Zyrianov
- **Qualifying affiliation(s):** Yandex — Maksim Petukhov, Boris Kovalenko, Vlas Zyrianov; FLAG: borderline (Yandex is not on the core tracked list but is a top-tier industry lab in autonomous-driving/3D simulation; other authors are at Higher School of Economics)
- **Categories:** cs.CV
- **Open release:** code + demo (source code and video visualizations linked from the abstract at zyrianov.org/lidarcity)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** LidarCity uses frontier LLM agents to tune a procedural simulator that, once configured, generates new LiDAR scenes without further LLM inference. The pipeline reconstructs real driving sequences as 3D scenes, extracts assets from them, and tunes the generator per region before synthesizing scans via raycasting with inserted animated dynamic assets.
**Purpose (≤3 sentences):** End-to-end generative LiDAR models need large training budgets and have unclear failure modes; the authors instead have LLMs configure a procedural generator so that scene generation at inference time needs no further LLM calls.
**Breakthrough (≤3 sentences):** The authors report competitive results on KITTI-360 and Waymo Open benchmarks, with much faster inference and using under 4% of the training data compared to the baselines they test against.
**Tools & method (≤3 sentences):** LLM-agent-tuned procedural scene generator; 3D reconstruction of real driving sequences for asset extraction; per-region generator tuning; raycasting-based LiDAR scan synthesis with animated dynamic assets.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

---

## Perceptually Uniform Sliders for 3D Editing
- **arXiv:** 2612.27192 · https://arxiv.org/abs/2612.27192
- **Submitted:** 2026-12-16
- **Authors:** David Serrano-Lozano, Duygu Ceylan, Yannick Hold-Geoffroy, Iliyan Georgiev, Javier Vazquez-Corral, Anna Frühstück
- **Qualifying affiliation(s):** Adobe Research — Duygu Ceylan, Yannick Hold-Geoffroy, Iliyan Georgiev, Anna Frühstück (other authors: Computer Vision Center / Universitat Autònoma de Barcelona)
- **Categories:** cs.GR, cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents a training-free method that turns a 3D asset and a text instruction into a continuous sequence of edits, where equal slider steps produce roughly equal perceptual change. An image-guided editor builds the maximum-strength endpoint by lifting an edited render to 3D and merging it with the input so only edited regions regenerate, and intermediate assets are generated independently but anchored to both endpoints.
**Purpose (≤3 sentences):** The authors aim to give 3D editing continuous, perceptually uniform slider control — preserving identity and avoiding jumps between steps — rather than single-strength or inconsistent edits.
**Breakthrough (≤3 sentences):** The authors report that their sliders show better uniformity and monotonicity than existing methods and the highest edit fidelity among compared 3D editors, evaluated on a benchmark for continuous 3D editing introduced in this paper.
**Tools & method (≤3 sentences):** Image-guided editor that lifts an edited 2D render to 3D and merges it with the input to build a maximum-strength endpoint; intermediate assets generated independently and anchored to both endpoints; sliders can be composed across multiple instructions and ported to other 3D generators.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

---

## SSUP3R: Geometric 3D Vision That Surpasses Its Supervision
- **arXiv:** 2612.27153 · https://arxiv.org/abs/2612.27153
- **Submitted:** 2026-12-16
- **Authors:** Junyu Xie, Tengda Han, Viorica Pătrăucean, Maks Ovsjanikov
- **Qualifying affiliation(s):** Google DeepMind — all four authors
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** SSUP3R builds dense 3D pointmaps and two-view correspondences from 2D image features without 3D ground truth, known camera intrinsics, or pretrained 3D networks. It distills a self-calibrating multi-view solver (itself built on self-supervised 2D features) into a two-view network, then feeds that network's correspondences back into the solver.
**Purpose (≤3 sentences):** The authors aim to predict accurate camera pose and dense depth from as few as two uncalibrated views while removing the need for 3D supervision, known intrinsics, or pretrained 3D backbones.
**Breakthrough (≤3 sentences):** The authors report that the resulting two-view network outperforms its own multi-view teacher on depth, two-view pose, and correspondence tasks, and that classical multi-view solvers match or beat published appearance-based self-supervised networks when many views are available.
**Tools & method (≤3 sentences):** Self-calibrating multi-view solver operating on self-supervised 2D features, distilled into a two-view network whose predicted correspondences are fed back into the solver; the authors report it transfers better across domains than rendering- or photometric-based approaches and scales with unlabeled video and encoder size.
**Limitation (≤3 sentences):** Not stated beyond the comparisons reported in the abstract.

---

## Improving Video Generation with Learned Dense Rewards
- **arXiv:** 2612.26930 · https://arxiv.org/abs/2612.26930
- **Submitted:** 2026-12-16
- **Authors:** Hongchi Xia, Zhonghao Wang, Xiang Li, Akash Gokul, Jinwei Gu, Chen-Hsuan Lin, Ming-Yu Liu, Qianli Ma
- **Qualifying affiliation(s):** NVIDIA — Jinwei Gu, Chen-Hsuan Lin, Ming-Yu Liu, Qianli Ma (listed under the "NVIDIA" affiliation label); Hongchi Xia (work done as an NVIDIA intern); Zhonghao Wang and Xiang Li are also listed under the NVIDIA affiliation label (Akash Gokul is listed under University of Illinois Urbana-Champaign)
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DenseReward trains a dense reward model from short-window video comparisons that scores both temporal windows and spatial crops of a generated video, then applies this spatiotemporal credit assignment to video post-training. The authors compare clip-level, temporal-only, and spatiotemporal credit assignment across three post-training paradigms (DPO, DiffusionNFT, reward-weighted DMD).
**Purpose (≤3 sentences):** The authors aim to give video post-training finer-grained feedback about which regions of a generated video are high or low quality, instead of a single clip-level reward.
**Breakthrough (≤3 sentences):** On NVIDIA's Cosmos 3 Nano model, the authors report that spatiotemporal credit assignment outperforms clip-level and temporal-only supervision across all three post-training paradigms tested, with higher VBench T2V total scores and higher quality ratings in GPT-6 Astra-based evaluation on 346 difficult prompts.
**Tools & method (≤3 sentences):** Dense reward model trained on short-window video comparisons, scoring both time windows and spatial crops; spatiotemporal credit assignment applied to DPO, DiffusionNFT, and reward-weighted DMD; evaluated on Cosmos 3 Nano.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

---

## Cameras Inside My Heads: In-Head Ray Encoding for Video Diffusion Transformers
- **arXiv:** 2612.26568 · https://arxiv.org/abs/2612.26568
- **Submitted:** 2026-12-16
- **Authors:** Samuel Rota Bulò, Lorenzo Bertoni, Denis Rozumny, Duncan Zauss, Peter Kontschieder
- **Qualifying affiliation(s):** Meta Reality Labs — all five authors
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** InHeRE (In-Head Ray Encoding) adds camera control to a pretrained video diffusion transformer by giving a subset of its existing attention heads extra value channels built from per-token ray cameras, letting attention itself carry the relative camera transform for each cross-frame match. The camera signal never enters the attention logits, so the model is unchanged at initialization and its output is invariant to the choice of world coordinate frame.
**Purpose (≤3 sentences):** Prior camera-control methods either add a separate attention branch that must learn correspondence from scratch, or inject absolute camera rays that tie attention to an arbitrary world frame; the authors aim to avoid both drawbacks by reusing pretrained attention heads that already track cross-frame correspondences.
**Breakthrough (≤3 sentences):** Across text-to-video, image-to-video, and multi-image-to-video generation on three backbones, the authors report that InHeRE follows requested camera trajectories more closely than state-of-the-art camera encodings and adapts faster, without degrading video quality.
**Tools & method (≤3 sentences):** Extra value channels added to select pretrained attention heads, built from per-token ray cameras, so that attention delivers the relative camera transform; no new attention logits or branch is introduced.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

---

## Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators
- **arXiv:** 2612.26425 · https://arxiv.org/abs/2612.26425
- **Submitted:** 2026-12-16
- **Authors:** Qin Zhao, Haobo Li, Yanhong Zeng, Xinyang Wang, Zeyu Lou, Yujun Shen, Bo Dai
- **Qualifying affiliation(s):** Ant Group — Qin Zhao (also Zhejiang University), Yanhong Zeng, Xinyang Wang, Yujun Shen; FLAG: borderline (lead-screen match was "Alibaba," but the verified author affiliation is Ant Group, a separate but related company listed as a borderline organization to flag; other authors: Shanghai Jiao Tong University, Nanjing University, University of Hong Kong)
- **Categories:** cs.RO, cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper tests whether action-conditioned world models can substitute for real robot rollouts when evaluating robot policies. The authors build TwinTrial, a paired open-loop/closed-loop evaluation protocol run on a Franka DROID setup across 419 real trials of three policies, and Ego-100k, a world model pretrained on egocentric human video.
**Purpose (≤3 sentences):** The authors investigate whether high correlation between a world model's imagined success rates and real success rates implies that the model's individual pass/fail verdicts can be trusted for policy evaluation.
**Breakthrough (≤3 sentences):** The authors report that high aggregate correlation does not imply per-trial agreement: models often label real successes as failures, closed-loop agreement is well below the agreement between repeated real trials, and single-rollout trust signals miss the most confident false failures. They report that human-video pretraining, longer post-training, and use of real policy rollouts reduce these errors.
**Tools & method (≤3 sentences):** TwinTrial paired open-loop/closed-loop evaluation protocol; Ego-100k world model pretrained on egocentric human video; evaluation on a Franka DROID robot setup with 419 real trials across three policies.
**Limitation (≤3 sentences):** The authors report that their mitigations (human-video pretraining, longer post-training, real rollouts) only reduce evaluator errors rather than close the gap to real-trial agreement; single-rollout trust signals still miss the most confident false failures.

# Near-misses
- 2612.26939 · EtherWM: Large Video Models for Minute-Long Robot World Modeling · academic/research-institute only — verified author affiliations are Tsinghua University, HUST, CityU Hong Kong, Beijing Jiaotong University, UCAS, University of Sussex, Renmin University of China, Beihang University, BAAI, BIGAI, and "TensorWell"; none is a qualified or flagged-borderline company, so the lead-screen's "Google" match is not substantiated.
- 2612.26353 · SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital Humans · academic only — verified author affiliations are TU Berlin and FAU Erlangen–Nuremberg; NVIDIA's Audio2Face and Unity are tools used in the dataset pipeline, not author affiliations, so the lead-screen's "NVIDIA" match is not substantiated.
