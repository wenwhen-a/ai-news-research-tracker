## Light Shouldn't Distort Geometry in Feed-Forward 3D Reconstruction
- **arXiv:** 2612.10200 · https://arxiv.org/abs/2612.10200
- **Submitted:** 2026-12-07
- **Authors:** Chanyoung Kim, Donghyun Kim, Yilin Xu, Jooyoung Yoo, Shengze Wang, Joon-Seok Kim, Youngjoong Kwon
- **Qualifying affiliation(s):** NVIDIA — Shengze Wang
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Feed-forward multi-view 3D reconstruction models (e.g. VGGT, VGGT-Ω, π³, DA3) are supposed to recover scene geometry independent of lighting, but the authors show their predictions distort badly when illumination varies across input views, even with fixed scenes and camera poses. On their LightCity benchmark, mean AUC@30 pose accuracy under mixed illumination falls to 54–74% of its uniform-lighting level across the four backbones, with ATE at least doubling (nearly tenfold for DA3).

**Purpose (≤3 sentences):** To find why feed-forward 3D reconstructors break under mixed illumination and fix it without retraining the backbone.

**Breakthrough (≤3 sentences):** The authors find specific global attention layers are disproportionately sensitive to lighting changes and shift attention away from corresponding cross-view regions; simply restoring the patch queries/keys/values in one such global attention layer recovers 76–88% of the pose-accuracy gap at its peak. Building on this, lightweight rank-128 adapters trained in those layers (backbones frozen) bring mixed-illumination pose accuracy up to or beyond native uniform-lighting levels across all four backbones on LightCity and SK3D, improve depth and point-map accuracy even where depth isn't directly supervised, and generalize to held-out datasets (WildCity, Aachen Day-Night, CO3Dv2, ETH3D, RealEstate10K).

**Tools & method (≤3 sentences):** Diagnostic analysis of attention layers in four pretrained feed-forward reconstruction backbones, followed by training lightweight adapters (rank-128, 2,500 steps, AdamW lr 1e-4, batch of 8 groups) in the identified layers while keeping backbones frozen. Benchmarked on the authors' new LightCity dataset (2,048 training / 64 testing groups) plus SK3D (85/22 objects) and several held-out datasets, most relit synthetically with IC-Light except Aachen Day-Night which uses real day/night captures.

**Limitation (≤3 sentences):** The paper's provided text has no explicit limitations section. Adapters were trained only on LightCity and SK3D, and most held-out mixed-illumination test inputs are synthetically relit rather than real captures (observed, not stated).

## SemWM: Data-Efficient Streaming World Models with Semantic Action Priors
- **arXiv:** 2612.10366 · https://arxiv.org/abs/2612.10366
- **Submitted:** 2026-12-07
- **Authors:** Yuyao Li, Ziyang Zhang, Yubin Jing, Haofan Wang, Yichen Gong
- **Qualifying affiliation(s):** Lovart AI — Haofan Wang, Yichen Gong; FLAG: borderline
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** SemWM builds interactive, streaming (4-step) action-controllable video world models on top of a frozen MiniMax-H3 backbone using only about 10–12K action-labeled clips per model, far less data than typical from-scratch training. It covers both first-person (game/street footage) and third-person (navigation) settings and reports action-following accuracy and preference-study wins over several named baselines.

**Purpose (≤3 sentences):** To make interactive streaming world models that follow discrete keyboard/action controls reliably while needing far less action-labeled training data than existing approaches.

**Breakthrough (≤3 sentences):** SemWM-FP reaches 84.17% multi-action accuracy versus 76.43% for MiniMax-H3 (50-step), 85.30% for Matrix-Game 2.0, and 59.58% for Yume 1.5; in paired human evaluation it wins 60.7–97.4% of comparisons against those baselines, and SemWM-TP wins 62.3–99.2% against MiniMax-H3, H3-World and ABot-World. Ablations show the learnable semantic action bank is responsible for most of the gain (59.55% accuracy vs. 9.55% for random-init+LoRA, 32.38% for fixed prompts, 55.38% for a frozen bank), and the staged training recipe clearly beats direct sliding-window training (77.74% vs. 67.68% accuracy).

**Tools & method (≤3 sentences):** Maps keyboard actions to learnable embeddings initialized from motion-describing sentences, trained jointly with attention LoRA (rank 32, BF16, AdamW, 736p) on the frozen MiniMax-H3 backbone; converts the offline model into a streaming generator through staged adaptation — full-clip block-causal attention, then a sliding-window KV cache with a first-chunk attention sink, then consistency distillation and distribution-matching distillation. Evaluated on held-out splits of ~12K first-person clips (Sekai gaming/street video plus synthetic Blender renders, 13 action states) and ~10K third-person clips (ABot-World-Explorer plus synthetic data, 33 action states), using VBench and the public WBench navigation subset.

**Limitation (≤3 sentences):** The authors state inference only conditions on an initial frame and discrete keys with no free-form text event prompts, limiting event-triggered dynamics and physical interactions, and that discrete keys "cannot express arbitrary motion magnitudes or continuous velocity changes" (continuous camera control left to future work). They also note the fixed sliding-window cache gives only bounded context, so long rollouts or viewpoint revisits may show gradual appearance or compositional drift.

## T-LRM: Temporal-Aware LRM for Multi-View Dynamic Scene Reconstruction
- **arXiv:** 2612.10215 · https://arxiv.org/abs/2612.10215
- **Submitted:** 2026-12-07
- **Authors:** Jiahao Wu, Jie Liang, Zhipeng Cheng, Rui Peng, Zhanke Wang, Jiayu Yang, Xiang Li, Yuchen Xiong, Chao Wang, Ronggang Wang
- **Qualifying affiliation(s):** Migu — Zhipeng Cheng, Yuchen Xiong; FLAG: borderline
- **Categories:** cs.CV, cs.AI
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** T-LRM is a training-free extension of existing feed-forward 3D reconstruction models (Large Reconstruction Models) to multi-view dynamic video, exploiting the fact that most scene content is static across time. It classifies patches as static or dynamic, reuses static tokens across timestamps via a Global Token Interaction mechanism, and keeps dynamic tokens per-timestamp, cutting per-frame compute with little quality loss.

**Purpose (≤3 sentences):** To make per-frame feed-forward 3D reconstruction of dynamic multi-view video faster without retraining the underlying LRM backbones.

**Breakthrough (≤3 sentences):** Applied to its own TTT-LRM backbone, the method gives up to 3.60x speedup on the static-token-interaction step alone (680ms to 189ms at chunk size 30) and 2.17x end-to-end (1083ms to 500ms/frame) with PSNR dropping only from 29.23 to 29.06 on N3DV; as a plug-in it also speeds up WorldMirror by 2.22x (PSNR 27.81 to 27.69) and TTT-LRM by 2.07x (PSNR 29.23 to 29.10). Averaged over four datasets (ZJU-SelfCap, MeetRoom, ENeRF, N3DV), T-LRM reaches mean PSNR 25.84/SSIM 0.764 versus 24.75/0.760 for WorldMirror and 17.59/0.543 for DepthSplat, processing 20-frame chunks at 0.5s versus the frame-by-frame baselines.

**Tools & method (≤3 sentences):** Training-free, plug-in framework applied to existing feed-forward LRM backbones (TTT-LRM, WorldMirror, DepthSplat): patches are classified static/dynamic via a threshold (τ) on a per-token change measure, static tokens are shared and only cross-interacted once via Global Token Interaction, and dynamic tokens are recomputed per timestamp. Evaluated on N3DV, MeetRoom, ZJU-SelfCap and ENeRF (a large-motion setting) on a single NVIDIA A100 (80GB).

**Limitation (≤3 sentences):** The authors state acceleration depends on static regions and is less pronounced in scenes with large-scale motion where fewer tokens can be reused; the method also assumes a synchronized, fixed camera rig, and camera motion or calibration drift could break the spatial correspondence across timestamps. They further note illumination changes, shadows and specular effects may be misclassified as dynamic (reducing reuse), and that cross-model comparisons use different default resolutions/preprocessing so do not isolate pure architecture effects.

## PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation
- **arXiv:** 2612.10313 · https://arxiv.org/abs/2612.10313
- **Submitted:** 2026-12-07
- **Authors:** Jinpeng Xue, Yanqi Bao, Jing Huo, Zhengqing Chen, Kai Chen, Jieqi Shi, Yang Gao
- **Qualifying affiliation(s):** Horizon Robotics — Yanqi Bao, Zhengqing Chen; FLAG: borderline
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PAGen is a policy-in-the-loop agentic framework for generating 3D indoor training scenes for embodied navigation, aiming to match scene difficulty to a navigation policy's current ability rather than optimizing only for visual/physical realism. It reports higher downstream navigation success rates than prior scene-generation baselines while using far fewer LLM tokens to generate scenes.

**Purpose (≤3 sentences):** To generate 3D indoor scenes for training embodied navigation agents that are both navigable and matched to the policy's current skill level, rather than scenes optimized only for visual realism.

**Breakthrough (≤3 sentences):** Over 540 evaluation episodes across HM3D V1, HM3D V2 and HSSD, PAGen reaches 100% generation success (30/30) versus 66.7% for the strongest baseline SceneSmith, and an overall navigation success rate of 79.63% versus 76.85% (SceneSmith), 74.81% (Holodeck) and 68.70% (LayoutVLM), while using only 15.65M tokens to generate data versus 153.10M for SceneSmith and 146.08M for regeneration-from-scratch. Across three training rounds, SPL rose from 0.3880 to 0.4122 and SoftSPL from 0.3996 to 0.4311, and gains held with two other navigation policies (CompassNav, OmniNav) and on full (non-subsampled) evaluation sets.

**Tools & method (≤3 sentences):** Three components: task-difficulty-aware scene planning, execution-grounded diagnosis that compares the navigation policy's rollouts with and without oracle assistance, and constrained local scene editing that avoids full scene regeneration. Evaluated with the LongNav-R1 navigation policy (plus CompassNav and OmniNav) in Habitat-Sim on HM3D V1/V2 and HSSD.

**Limitation (≤3 sentences):** The authors state that extending beyond object-goal navigation to sequential-goal and object-interaction tasks "remains future work." They also note their token-cost analysis covers only language-model token consumption during data generation, not end-to-end runtime or total compute cost; some figures differ between the main text and appendix tables (observed, not stated).

# Near-misses
- 2612.10496 · EVFGen: Enhancing E-commerce Visual Effects in Video Generation via Reinforcement Learning · off-topic (e-commerce product-video generation, not 3D/world-model/character-animation/game-engine topic; JD.com-affiliated but out of scope)
- 2612.10465 · 3D Human Motion Differencing · no industry author (University of Trento, LIGM/École des Ponts, Max Planck Institute for Intelligent Systems — all academic)
- 2612.10443 · PIS: Pose-Interpolation Smoothness for Skinning Weight Refinement · no industry author (Peking University only)
- 2612.10383 · RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian · no industry author (Chongqing University; Chongqing Chang'an Technology Co., Ltd. is an automotive-sector firm, not a qualifying/comparable industry lab)
- 2612.10359 · OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling · no industry author (Shanghai Jiao Tong, Beijing Univ. of Chemical Technology, Ningxia Univ., Xinjiang Univ. — all academic)
- 2612.10326 · From Editable Task Rules to Robot Videos: A Spatiotemporal Code World Model · no industry author (Nankai, HIT, USTC, UCAS, Zhejiang, Tsinghua, Eastern Institute of Technology; "Beijing Zhongguancun Academy" is a government-affiliated research institute, not a company)
- 2612.10325 · Source Motion Forcing for Trajectory-Consistent Causal Video Generation · no industry author (Tsinghua University only)
- 2612.10323 · UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification · no industry author (BUPT, HKUST, USTC; Beijing Zhongguancun Academy is a government research institute, not a company)
- 2612.10308 · TianMu-Video: Advancing the Quality-Cost Pareto Frontier in E-Commerce Video Generation · off-topic (e-commerce video generation, not 3D/world-model/character-animation/game-engine topic; also no affiliation stated beyond "TianMu Team")
- 2612.10305 · CrossSeg3D: Segment 3D Instances Online across Embodiments via Nonlinear Spatiotemporal State Estimation · no industry author (Aerospace Information Research Institute, Chinese Academy of Sciences; University of Chinese Academy of Sciences — government/academic)
- 2612.10279 · Temporally Enhanced Global 3D Human Pose Estimation from Radar Point Clouds · no industry author (Seoul National University only)
- 2612.10187 · Acting Without Knowing: Multimodal Models Do Not Yet Understand the Consequences of Their Actions · affiliation unverifiable (paper lists UC Berkeley, TTI-Chicago, UBC for other authors but gives no stated institutional affiliation for co-author Kevin Murphy, only a personal email address)
- 2612.10183 · Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification · no industry author (Chongqing University only)
- 2612.10181 · MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects · off-topic (pure robotics control/manipulation without 3D or world-model framing, despite FieldAI industry affiliation)
- 2612.10177 · SealWM: Structured Visual World Model for Reinforcement Learning · no industry author (Case Western Reserve University only)
- 2612.10137 · The Object Is the State: A Configuration World Model for Procedural Video Understanding · no industry author (Karlsruhe Institute of Technology, Hunan University, independent researcher — no company)
