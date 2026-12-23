## EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations
- **arXiv:** 2612.37754 · https://arxiv.org/abs/2612.37754
- **Submitted:** 2026-12-22
- **Authors:** Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo
- **Qualifying affiliation(s):** NVIDIA — Shengze Wang, Hyunsoo Cha, Alex Trevithick, Shalini De Mello
- **Categories:** cs.CV
- **Open release:** none found stated in the abstract/HTML text

**Summary (≤3 sentences):** EgoUniVerse is a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion from egocentric observations. A single model generates all three signals from a first frame and text prompt, recovers camera/body motion from video, and synthesizes video following a given camera and body motion. It represents camera and body pose as video-like 2D maps processed alongside a pretrained video transformer.
**Purpose (≤3 sentences):** The authors aim to couple video, camera trajectory, and full-body motion in a single egocentric world model, since in egocentric video the wearer's motion shapes both the camera path and the visual observations.
**Breakthrough (≤3 sentences):** The authors report introducing a canonical body map that stores the full body (including parts outside the view) and applying flow matching on the manifold of camera and body poses to tightly couple the three signals. They report that EgoUniVerse outperforms specialized estimators and video generators in reconstruction and simulation on NymeriaPlus and Ego-Exo4D.
**Tools & method (≤3 sentences):** The method uses an "embodied tower" coupled to a pretrained video transformer to leverage its video priors, with video-like 2D maps encoding camera and body pose. Evaluation datasets are NymeriaPlus and Ego-Exo4D.
**Limitation (≤3 sentences):** Not explicitly stated in the abstract/available text; (observed, not stated) the approach's reliance on a canonical body map representation may limit generalization to body shapes or occlusion patterns not well covered by training data.

## Mira-Action: Canonical Visual Action Maps for Robotic World Models
- **arXiv:** 2612.36781 · https://arxiv.org/abs/2612.36781
- **Submitted:** 2026-12-22
- **Authors:** Zeyuan He, Tianjia Liu, Yang-Tian Sun, Zehuan Huang, Rui Wang, Yan-Pei Cao, Li Jiang, Xiaojuan Qi
- **Qualifying affiliation(s):** VAST — Zehuan Huang, Yan-Pei Cao (FLAG: borderline — VAST is a Chinese 3D/AI lab, not on the primary tracked-company list)
- **Categories:** cs.RO
- **Open release:** none found stated in the abstract/HTML text

**Summary (≤3 sentences):** Mira-Action introduces a visual action representation, canonical coordinate maps (CCMs), that expresses robot motion as pixel-aligned maps storing each valid robot pixel's normalized surface coordinate in a fixed reference pose. It serves as both a conditioning signal for action-conditioned world modeling and a prediction target for robot action prediction, enabling action recovery from RGB video and joint prediction of future video plus action maps.
**Purpose (≤3 sentences):** The authors aim to align low-dimensional, embodiment-specific robot commands with the rich visual/motion priors of pretrained video diffusion models, which otherwise lack a direct connection to raw action commands.
**Breakthrough (≤3 sentences):** The authors report that predicted CCMs can be converted to executable actions via either a learned neural decoder or a training-free optimization-based solver exploiting canonical surface correspondences. They report improved video prediction, action recovery, and policy performance on RoboTwin2.0, plus robustness to visual distractors and object-position changes in real-world manipulation experiments.
**Tools & method (≤3 sentences):** The method supports cross-embodiment training via a shared visual action format with robot-specific decoding, and includes additional RGB-CCM pretraining experiments the authors say suggest scalability. Experiments are run on the RoboTwin2.0 benchmark plus real-world manipulation tests.
**Limitation (≤3 sentences):** Not explicitly stated in the abstract/available text; (observed, not stated) the canonical-pose representation may depend on accurate surface/geometry estimation that could degrade under heavy occlusion or novel object geometries.

## VoxelMem: video generation with 4D voxel control and memory
- **arXiv:** 2612.36479 · https://arxiv.org/abs/2612.36479
- **Submitted:** 2026-12-22
- **Authors:** Zhiyuan Zhang, Jingbo Zhang, Zhitong Huang, Qi Sun, Haitao Lin, Shenghao Zhang, Yuzhen Liu, Jing Liao
- **Qualifying affiliation(s):** Tencent — one or more authors affiliated with "Robotics X, Tencent" / "ARC Lab, Tencent" (author-to-affiliation mapping not individually marked in the HTML; remaining authors list City University of Hong Kong)
- **Categories:** cs.CV
- **Open release:** none found stated in the abstract/HTML text (a project page, https://bestzzhang.github.io/VAM/, is linked but the text does not state what it hosts)

**Summary (≤3 sentences):** VoxelMem is a long video generation framework that uses 4D voxels as both controllable primitives and memory carriers, storing time-dependent geometry, visibility, segmentation identity, and local appearance per voxel. This enables multi-granularity control (object-level layout to part-level motion) and long-term consistency when objects leave and re-enter the view.
**Purpose (≤3 sentences):** The authors target weak controllability, spatial drift, and memory loss in long video generation, specifically when previously seen objects re-enter the camera's view.
**Breakthrough (≤3 sentences):** The authors report combining locally propagated voxel-motion appearance with globally retrieved history frames (via future voxel coverage) for fine-grained spatial correspondence plus holistic scene reference. They report extending VoxelMem to streaming generation by distilling the bidirectional model into a causal generator.
**Tools & method (≤3 sentences):** The authors construct 4D video-voxel training data from synthetic rendered scenes and real-world videos to support multi-granularity control and memory learning. A footnote states the Tencent-affiliated work was done during an internship at Robotics X, Tencent.
**Limitation (≤3 sentences):** Not explicitly stated in the abstract/available text; (observed, not stated) reliance on synthetic rendered scenes for part of the training data could introduce a sim-to-real gap in voxel-geometry estimation.

## CHIME: Camera-Controllable Egocentric Interaction Generation via Dynamic Positional Warping
- **arXiv:** 2612.36132 · https://arxiv.org/abs/2612.36132
- **Submitted:** 2026-12-22
- **Authors:** Zhufeng Xu, Henglei Lv, Bailin Deng, Yikang Ding, Xiaoqiang Liu, Guoxin Zhang, Hongbo Fu, Lin Gao
- **Qualifying affiliation(s):** Kuaishou — Yikang Ding, Xiaoqiang Liu, Guoxin Zhang (listed affiliation: Kling AI)
- **Categories:** cs.CV
- **Open release:** none found stated in the abstract/HTML text

**Summary (≤3 sentences):** CHIME generates egocentric video from an initial image, 3D hand trajectories, and a target camera path, expressing hand motion in a common reference frame and predicting how points visible in the initial image move during the interaction. It projects those points into the target view and updates positional encodings of reference tokens so the video generator can reuse initial appearance at locations consistent with both scene and camera motion.
**Purpose (≤3 sentences):** The authors address the problem that, in egocentric video, both hand manipulation and camera movement jointly change where an object appears in frame, and aim to generate egocentric video controllable by both hand trajectory and camera path.
**Breakthrough (≤3 sentences):** The authors report training the scene predictor and video generator jointly with reconstruction, temporal correspondence, and geometric losses. They report CHIME achieves the best paired reconstruction scores, lowest aligned joint error, and lowest camera errors on EgoVid and EgoDex among evaluated methods, and the lowest hand/rotation errors in cross-scene transfer.
**Tools & method (≤3 sentences):** Evaluation uses the EgoVid and EgoDex datasets. The method relies on dynamic positional warping of reference tokens based on projected 3D points.
**Limitation (≤3 sentences):** The authors state CHIME "ranks second on perceptual video quality" in cross-scene transfer, implying it is not the top performer on that specific metric.

## TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models
- **arXiv:** 2612.35525 · https://arxiv.org/abs/2612.35525
- **Submitted:** 2026-12-21
- **Authors:** Yufeng Yuan, Shuaiting Li, Jiahao Wang, Jingye Chen, Qiuyu Wang, Hao Ouyang, Yujun Shen, Haibin Shen, Yao Yao
- **Qualifying affiliation(s):** Alibaba (Ant Group) — Yufeng Yuan, Shuaiting Li, Jiahao Wang, Jingye Chen, Qiuyu Wang, Hao Ouyang, Yujun Shen (affiliation block lists "Nanjing University, Zhejiang University, Ant Group")
- **Categories:** cs.CV
- **Open release:** none found stated in the abstract/HTML text

**Summary (≤3 sentences):** TRACER is a post-quantization key/value calibration method for causal world models that addresses visual degradation during long-horizon rollouts of quantized Diffusion Transformer (DiT) backbones. It traces the degradation to causal context propagation in the KV cache and allocates a finite low-rank correction budget guided by causal attention sensitivity.
**Purpose (≤3 sentences):** The authors aim to reduce the memory footprint and latency of causal world models used for interactive, camera/action-controlled video generation, since weight-activation quantization causes severe degradation over long rollouts when applied directly.
**Breakthrough (≤3 sentences):** The authors report that TRACER calibrates a low-rank correction branch in closed form against full-precision targets via a two-pass recollection on self-generated quantized trajectories. They report that across four world models and four quantizers, TRACER consistently improves visual quality/plausibility, and under W4A8 reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16.
**Tools & method (≤3 sentences):** The method targets Diffusion Transformer (DiT)-backboned causal world models and is evaluated across four (unnamed in the abstract) world models and four quantizers under a W4A8 setting.
**Limitation (≤3 sentences):** Not explicitly stated in the abstract/available text; (observed, not stated) the calibration is described as being guided by self-generated quantized trajectories, which may not capture all distribution shifts encountered at deployment.

## MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation
- **arXiv:** 2612.33958 · https://arxiv.org/abs/2612.33958
- **Submitted:** 2026-12-21
- **Authors:** Yifan Niu, Yang-Tian Sun, Haoran Feng, Lu Sheng, Yan-Pei Cao, Zehuan Huang
- **Qualifying affiliation(s):** VAST — Yifan Niu, Yang-Tian Sun, Haoran Feng, Yan-Pei Cao, Zehuan Huang (FLAG: borderline — VAST is a Chinese 3D/AI lab, not on the primary tracked-company list)
- **Categories:** cs.CV
- **Open release:** none found stated in the abstract/HTML text

**Summary (≤3 sentences):** MultiLive is an on-policy dual-teacher distillation framework for multi-view video generation that combines separately learned video and multi-view priors inside a single generator. A video teacher guides per-view motion while a multi-view teacher guides cross-view geometry/appearance, both matched against the student's own generated samples.
**Purpose (≤3 sentences):** The authors target the shortage of synchronized multi-view training data and the cross-view consistency errors introduced by depth/3D-proxy-based geometry-guided methods.
**Breakthrough (≤3 sentences):** The authors report that MultiLive achieves high visual quality, strong cross-view consistency, and coherent temporal dynamics without any multi-view video training data, using only 4 denoising steps at inference.
**Tools & method (≤3 sentences):** The approach concurrently matches the temporal and multi-view distributions of the student's own generations to two separate teacher priors, updating the student from the same generated sample for both objectives, without explicit 3D reconstruction.
**Limitation (≤3 sentences):** Not explicitly stated in the abstract/available text; (observed, not stated) relying on distillation from two separately trained teachers could cap the student's quality at whichever teacher is weaker in a given scenario.

## NeuRender: Photorealistic Generative Rendering from Engine Signals
- **arXiv:** 2612.31579 · https://arxiv.org/abs/2612.31579
- **Submitted:** 2026-12-18
- **Authors:** Mahesh Reddy, Puria Azadi Moghadam, Ramin Nakhli, Ruan Erasmus, Antoine Mercier, Fatih Porikli, Guillaume Berger
- **Qualifying affiliation(s):** Qualcomm — Mahesh Reddy, Ramin Nakhli, Ruan Erasmus, Antoine Mercier, Fatih Porikli, Guillaume Berger (listed as "Qualcomm AI Research," a Qualcomm Technologies, Inc. initiative)
- **Categories:** cs.CV
- **Open release:** none found stated in the abstract/HTML text

**Summary (≤3 sentences):** NeuRender is a streaming generative renderer that maps game-engine signals (G-buffers and/or the engine's rendered frame) to photorealistic video, aiming to complement explicit engine simulation with learned appearance from real video. A single model handles either input signal type and renders causally in a few steps.
**Purpose (≤3 sentences):** The authors aim to address indirect illumination, translucency, and detailed material appearance that real-time rendering still handles via costly approximations or artist authoring.
**Breakthrough (≤3 sentences):** The authors report deriving training pairs from real videos (each kept as the target) by estimating an aligned engine-style render, estimated G-buffers, and an optional shading residual, since real engine/real-video paired data otherwise doesn't exist. They report that on real-video, game, and synthetic benchmarks plus their new NeuRender-Unreal benchmark of native engine output, NeuRender balances realism and input fidelity better than recent approaches, tolerates incomplete G-buffers, and that joint training of both input modes beats separate single-mode models.
**Tools & method (≤3 sentences):** The authors introduce NeuRender-Unreal, a benchmark built from native Unreal Engine output, alongside real-video, game, and synthetic benchmarks for evaluation.
**Limitation (≤3 sentences):** Not explicitly stated in the abstract/available text; (observed, not stated) deriving G-buffer/engine-style supervision from real video via estimation rather than ground truth could introduce label noise that caps achievable fidelity.

# Near-misses
- 2612.37373 · VAgentX: Unifying Video Agent Capabilities and Evaluation · no qualifying industry affiliation found in HTML author block (National University of Singapore only); "Google" match was a Google Scholar link false positive, not a real affiliation
- 2612.37177 · Robust3R: Degradation-Robust Feed-Forward 3D Reconstruction · no qualifying industry affiliation found in HTML author block (The Hong Kong Polytechnic University; Eastern Institute of Technology, Ningbo); "Google" match was a Google Scholar link false positive
- 2612.37032 · Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation · off-topic: centrally a robot tactile-manipulation learning/supervision paper, not centrally 3D reconstruction/generation, world models, character animation, or game engines (has a borderline-qualifying Ant Group affiliation, but dropped on topic grounds)
- 2612.36366 · Code as Memory: Succinct World Modeling for Long-Horizon Video Generation · no qualifying industry affiliation found in HTML author block (University of Science and Technology of China only); "Google" match was a Google Scholar link false positive
- 2612.35197 · View4D: Synchronized Multi-View Video Generation in the Open World · HTML version unavailable (404, retried once); affiliation unverifiable; "Google" match was a Google Scholar link false positive
- 2612.34257 · Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence · no qualifying industry affiliation found in HTML author block (Cirquar Technologies — not a recognized top-tier/comparable industry lab; School of Artificial Intelligence, Nanjing University); "Google" match was a Google Scholar link false positive
- 2612.32275 · AquaStream: Feedforward Streaming 3D Reconstruction in Underwater Environments · HTML version unavailable (404, retried once); affiliation unverifiable; "Google" match was a Google Scholar link false positive
