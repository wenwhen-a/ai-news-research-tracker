# Part A — Papers (batch 3 of N)
Window: last 30 days. Categories as screened: cs.CV, cs.GR, cs.LG, cs.AI, cs.RO, math.OC. Retrieval: candidate leads supplied via keyword/company screen, each verified individually against arXiv abstract + HTML pages. Batch size: 15. Qualifying papers in this batch: 12 (3 flagged borderline). Near-misses: 3.

---
## QUADify: Extracting Meshes with Pixel-level Details and Materials from Images
- **arXiv:** 2612.00535 · https://arxiv.org/abs/2612.00535
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Maximilian Frühauf, Hayko Riemenschneider, Markus Gross, Christopher Schroers
- **Qualifying affiliation(s):** DisneyResearch|Studios — Frühauf, Riemenschneider, Gross, Schroers (all also/or ETH Zürich for Frühauf and Gross). **FLAG: borderline** — Disney Research is not on the core tracked list but is a comparable top-tier industry lab.
- **Categories:** cs.CV, cs.GR
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** The paper presents QUADify, a method that extracts quad-dominant meshes with pixel-level displacement detail and decomposed materials/lighting directly from posed images. It optimizes a neural SDF together with a differentiable re-meshing objective so the quad topology is learned end-to-end, then adds Catmull-Clark subdivision and a learned displacement field for fine detail.

**Purpose (≤3 sentences):** The authors target a practical artist-workflow problem: meshes from automatic 3D reconstruction typically have excessive, irregular triangular faces that are hard to use in production pipelines. QUADify aims to produce regular quad meshes usable directly by artists, with materials and lighting separated out.

**Breakthrough (≤3 sentences):** The authors report that quad-dominant meshes use fewer vertices than baselines and that adding subdivision and displacement further lowers Chamfer distance; on the Myles et al. dataset subset, quads largely eliminate aspect-ratio and radius-ratio outliers versus baselines. They build the materials/lighting decomposition on Nvdiffrec with a differentiable renderer.

**Tools & method (≤3 sentences):** The pipeline uses an MLP SDF with a multi-resolution hash grid, differentiable Marching Cubes, self-supervised orientation/position fields for re-meshing, and differentiable Catmull-Clark subdivision. Experiments used a single NVIDIA A6000 (48GB) for inverse rendering and a single RTX 4090 (24GB) for mesh reconstruction, evaluated on NeRF Synthetic, NeRD real scenes, the Myles et al. dataset, and Tanks and Temples (qualitative).

**Limitation (≤3 sentences):** The authors state the SDF can get stuck in local minima in concave regions and struggles with disconnected geometry, underperforming on fine structures such as Ficus leaves. They also note results depend on foreground masks (inaccurate for NeRD), and the sphere-initialized SDF can prevent recovery of holes, causing roughly a 3 dB PSNR loss on their Gold Cape scene.

---
## GRAVITY: Physically Grounded Audio-Visual Object Removal
- **arXiv:** 2612.00215 · https://arxiv.org/abs/2612.00215
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag, Qi Chen, Kuldeep Kulkarni, Yapeng Tian
- **Qualifying affiliation(s):** Adobe Research — Sayan Nag, Kuldeep Kulkarni (listed as equal advisors).
- **Categories:** cs.CV, cs.SD
- **Open release:** dataset released — the authors state they "release the resulting IsaacWave dataset" (11,391 simulated scenes, 49.6 hours of counterfactual audio-video pairs); no stated code/weights release for the GRAVITY model itself.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** GRAVITY addresses physically grounded audio-visual object removal: deleting an object from a video should also change the downstream motion, contacts, and sounds of remaining objects, not just erase pixels. The authors build the IsaacWave dataset by simulating each scene with and without a target object in Isaac Sim, synthesizing audio with modal synthesis and a GPU wave solver, then fine-tune LTX-2.5 with mask-conditioned control branches.

**Purpose (≤3 sentences):** Existing video object-removal methods only delete an object's pixels and sound without updating the physical consequences for the rest of the scene (altered contacts, paths, or sounds of other objects). The paper aims to generate removals that are physically consistent with a hypothetical world without the object.

**Breakthrough (≤3 sentences):** On their simulated test set the authors report GRAVITY leading every column against baselines including VOID, Object-WIPER, InstructAV2AV, Gemini Omni Flash, and MiniMax H3 (e.g., PSNR 28.00, LSD 0.74). They also report the model, trained only in simulation, is preferred over baselines in 93.3% (human study, 15 real pairs) and 95.4% (VLM-judge, 52 real pairs) of comparisons on real-world recordings.

**Tools & method (≤3 sentences):** IsaacWave uses 276 everyday NVIDIA SimReady/Omniverse objects across ten acoustic materials and seven scene types; sound is generated via FEM-driven vibration modes plus a WaveBlender wave solve. GRAVITY fine-tunes LTX-2.5 (22B parameters) with LoRA (rank 32) in three stages (video, then audio, then joint) using visual and audio "quadmasks."

**Limitation (≤3 sentences):** The authors state the conclusion that GRAVITY relies on instructions that explicitly describe the physical consequences of removal rather than predicting those consequences on its own. They also note the real-world evaluation uses an imperfect pseudo-reference (two real takes of the same scene differ by LSD 0.92, versus 0.07 between simulated twins), and the human study covers only 15 of 52 real pairs.

---
## Large Language and Vision-Language Models as World Models: A Survey
- **arXiv:** 2612.00190 · https://arxiv.org/abs/2612.00190
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Azmine Toushik Wasi, Sadia Tasneem Meem, Riashat Islam, Md Rizwan Parvez
- **Qualifying affiliation(s):** Microsoft AI Frontiers — Riashat Islam.
- **Categories:** cs.LG, cs.CL, cs.CV
- **Open release:** none (review paper, no code/models).
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** This is a survey of large language models (LLMs) and vision-language models (VLMs) treated as world models — predictive systems for state, causality, and dynamics. It proposes a theoretical taxonomy (pixel-space simulators, latent-space predictive architectures, neuro-symbolic/code-coupled models, autoregressive models, hybrids) and an application taxonomy (autonomous driving, embodied robotics, interactive simulation/gaming, social/agentic simulation).

**Purpose (≤3 sentences):** The authors aim to organize a fast-growing, fragmented literature on LLM/VLM-based world modeling into a single conceptual framework, rather than report new experiments. They present a unified mathematical framework (latent state, transition dynamics, optional decoding) as the organizing lens.

**Breakthrough (≤3 sentences):** As a review, the paper reports no original experimental results; its contribution is the taxonomy and synthesis itself. The authors conclude that autoregressive transformers show emergent reasoning about topology and causality but argue that "robust physical world modeling requires moving beyond next-token prediction toward hybrid architectures" combining generative diffusion with symbolic grounding.

**Tools & method (≤3 sentences):** The paper surveys existing benchmarks (e.g., WorldPrediction, WM-ABench, ACT-Bench) without running them, and cites a latency figure from prior work (sub-100ms needed for robotic control vs. 500ms+ for cloud inference) rather than measuring it directly.

**Limitation (≤3 sentences):** The authors state the review "focuses on synthesis and conceptual organization rather than new experiments," explicitly excluding experimental comparisons, quantitative evaluations, and system-level performance analysis from its scope. They also acknowledge it may not capture the newest developments given the pace of the field.

---
## Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation
- **arXiv:** 2611.41909 · https://arxiv.org/abs/2611.41909
- **Submitted:** 2026-11-30 (v1; v2 revised 2026-12-01)
- **Authors:** Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu
- **Qualifying affiliation(s):** KlingAI Research (Kuaishou) — listed among the group affiliations (Tsinghua University, KlingAI Research, Nanjing University, CUHK, UCAS); one footnote states part of the work was done during an internship at KlingAI.
- **Categories:** cs.CV
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** Semantic Forcing adds explicit semantic planning to causal video diffusion for streaming, text-instruction-driven interactive video generation. An autoregressive planner (initialized from Qwen2.5-7B-Instruct) predicts discrete visual-semantic tokens per chunk, which a causal DiT renderer (built on Wan backbones) uses to generate video chunks, with memory retrieval over past chunks by semantic-embedding similarity.

**Purpose (≤3 sentences):** The authors target two failure modes of existing causal video diffusion for streaming interactive generation: implausible transitions between successive narrative events and repetitive behavior within an event. Semantic Forcing is designed to make event transitions and in-event progression more coherent as users issue successive text instructions.

**Breakthrough (≤3 sentences):** On their introduced NarraStream-Bench (324 multi-prompt sequences), the authors report their 5B model scoring 80.83 (VLM alignment), 79.63 (cross-event transition), and 83.05 (within-event progression), ahead of baselines on most metrics; on VBench (5s), their models reach 84.44–84.90 total versus 84.13 for Self-Forcing. They also introduce EventVid, a dataset of about 2.5M single-event and 245K multi-event annotated videos, to train the planner.

**Tools & method (≤3 sentences):** Training combines bidirectional adaptation, causal distillation (ODE initialization then DMD), and memory-augmented streaming long-tuning, on 32 A800 GPUs (batch size 64); inference throughput (~19 FPS) was measured on H800 GPUs. A 30-participant user study on 20 multi-event prompt sequences was also run.

**Limitation (≤3 sentences):** The authors state the planner "is bounded by its finite context window" since visual semantic tokens accumulate during generation, and name context compression and memory mechanisms for longer streams as future work.

---
## Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction
- **arXiv:** 2611.41905 · https://arxiv.org/abs/2611.41905
- **Submitted:** 2026-11-30 (v1); accepted at NeurIPS 2026
- **Authors:** Frano Rajič, Yutong Chen, Haofei Xu, Zador Pataki, Marc Pollefeys, Siyu Tang
- **Qualifying affiliation(s):** Microsoft — Marc Pollefeys (listed as ETH Zurich and Microsoft).
- **Categories:** cs.CV
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** Scaffold3D conditions a pairwise pointmap predictor (built on the MASt3R architecture) on a structure-from-motion "scaffold" of camera poses and triangulated points, then fuses pairwise outputs with an SfM-anchored global alignment extending DUSt3R's method. The goal is to fix the local inaccuracy and cross-view inconsistency of fast feed-forward multi-view reconstruction.

**Purpose (≤3 sentences):** Feed-forward reconstruction models are fast and robust but their dense outputs are often locally inaccurate and geometrically inconsistent across views; classical SfM gives accurate but sparse/partial geometry. The paper combines the two, using SfM as a conditioning signal rather than a replacement for feed-forward prediction.

**Breakthrough (≤3 sentences):** The authors report AUC@10 of 69.6 on ScanNet++ (in-domain) and improvements on cross-domain benchmarks, e.g., on ETH3D AUC@M of 40.3 vs. 29.0 for the best GGPT variant, and on Tanks&Temples AUC@M of 26.3 vs. 23.4 for GGPT. A worked example on ETH3D shows AUC@10 rising from 30.3/52.8 (baselines) to 70.4 with their method.

**Tools & method (≤3 sentences):** The SfM pipeline (based on GGPT) matches images with RoMaV2, initializes with VGGT, runs bundle adjustment, and triangulates with DLT; training used a confidence-weighted pointmap loss plus an InfoNCE matching loss with point-token dropout. Training ran on NVIDIA GH200 nodes (8 GPUs, 96GB each), with the final checkpoint taking under 1K GPU-hours.

**Limitation (≤3 sentences):** The authors state the method assumes the SfM scaffold is "reliable but incomplete" with no explicit mechanism for handling incorrect points, and that on textureless surfaces under extreme perspective change, matches can drift and triangulate to wrong depths. They also note the method is not real-time, and on 4D-DRESS the conditioning-free predictor largely failed at camera estimation, requiring Pi3 initialization instead.

---
## FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows
- **arXiv:** 2611.41893 · https://arxiv.org/abs/2611.41893
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or
- **Qualifying affiliation(s):** Google DeepMind — Dor Verbin.
- **Categories:** cs.CV, cs.GR, cs.LG
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** FlowSplat is a feed-forward Gaussian Splatting reconstruction model that samples primitive positions from a scene-conditioned continuous distribution modeled with normalizing flows, trained end-to-end from rendering losses without direct 3D supervision. Because the primitive count is set by the sampling budget rather than the architecture, one trained model can run at many different Gaussian-count budgets.

**Purpose (≤3 sentences):** Standard Gaussian Splatting methods must decide how to allocate a finite set of primitives across a scene, which the authors describe as a challenging global optimization problem; FlowSplat targets this allocation step directly via a learned flow rather than fixed per-pixel or heuristic placement.

**Breakthrough (≤3 sentences):** The authors report, on DL3DV-Evaluation interpolation, PSNR 22.09 with 66K Gaussians at 2 views (vs. 20.36 for the best baseline, LocusGS, using 262K Gaussians), and PSNR 26.36 with 262K Gaussians at 12 views. They also report that quality keeps improving up to about 2M primitives at 12 views, and that only 7.2% of primitives fall below the opacity-culling threshold at 262K, versus 76.1% for TokenGS in the four-view setting.

**Tools & method (≤3 sentences):** The flow uses five autoregressive rational-quadratic spline blocks over progressively finer spatial grids, conditioned on frozen VGGT features; an attribute network (point Transformer) predicts opacity, scale, rotation, and spherical-harmonic color using VGGT and a frozen FLUX.2 VAE. Flow gradients come from a score-function estimator adapted from Eulerian Gaussian Splatting, with negative-only opacity gradients and 20% uniformly-sampled exploration; inference was measured on a single NVIDIA B200 GPU.

**Limitation (≤3 sentences):** The authors state FlowSplat is "more computationally expensive than most query-based methods," with runtime higher than TokenGS and LocusGS at equal budgets. They note reward clamping introduces bias (though they argue it reduces gradient noise), and that geometric accuracy/precision were lower than LocusGS and pixel-aligned baselines even though completeness/recall/F1 were best.

---
## Reciprocal World Models: Mutual Refinement of Planning and Imagination
- **arXiv:** 2611.41827 · https://arxiv.org/abs/2611.41827
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Yifei Dong, Fengyi Wu, Yetong Sha, Lingdong Kong, Wei Chow, Qi Dai, Jiachen Li, Karen Leung, Zhi-Qi Cheng
- **Qualifying affiliation(s):** Microsoft Research — Qi Dai.
- **Categories:** cs.AI, cs.CV
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** Reciprocal World Model (RecWM) lets planning and imagination mutually refine each other within a single rollout step, instead of generating an action and then letting its imagined outcome unfold unchanged. It jointly generates reasoning, actions, and observations with masked discrete diffusion, built on the Lumina-DiMOO-8B backbone with a shared token vocabulary for text, actions, and images.

**Purpose (≤3 sentences):** In standard action-then-observation world-model rollouts, the action stays fixed once chosen even as emerging visual evidence reveals it may be wrong; the authors aim to let visual evidence revise a committed action within the same step.

**Breakthrough (≤3 sentences):** The authors report average planning success rising from 70.9% to 79.1% with their reciprocal-decoding checks, and final-frame DreamSim error dropping from 0.155 to 0.130. On their gaming/navigation settings, RecWM reaches 94.9% success on gaming and 63.2% on navigation, versus 85.2% and 56.6% without the checks.

**Tools & method (≤3 sentences):** "Reciprocal Decoding" runs an action check and an imagine check at inference, re-masking and regenerating unsupported predictions; training uses a two-stage scheme (forward/reverse mode pretraining, then joint generation) on four NVIDIA A100 (80GB) GPUs. Evaluation covers grid-based gaming environments (Maze, MiniBehavior, FrozenLake) and egocentric navigation (Go Stanford, ReCon, SCAND, HuRoN), plus the LCVN benchmark.

**Limitation (≤3 sentences):** The authors note that rejecting a prediction does not guarantee correction — regeneration can repeat a rejected action — and that successful alternative routes may look visually different from references, so image-similarity metrics must be read alongside planning/consistency scores. Consistency and reasoning-grounding scores come from an LLM judge, validated against only three human annotators on subsets.

---
## Anchor the Man, Move the Camera
- **arXiv:** 2611.41760 · https://arxiv.org/abs/2611.41760
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang
- **Qualifying affiliation(s):** Adobe Research — Zhixin Shu.
- **Categories:** cs.CV
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** AnchorMan is a video-to-video camera-control method for footage where a person is the main subject, using the reconstructed human body mesh as a geometric anchor so the generated camera motion stays coherent relative to the person. It reconstructs a mesh from the first source frame (via SAM 3D Body), renders canonical normal maps under source and target camera trajectories, and adapts Wan2.2-Fun-5B-Control with LoRA to condition on these maps; the same conditioning is extended to motion control and distilled into a causal, real-time-oriented student.

**Purpose (≤3 sentences):** The authors state that existing camera-controlled video generation methods often fail when a person is the main subject, producing incoherent camera changes between the human and background due to ambiguous implicit camera representations or inaccurate explicit geometry estimation. AnchorMan targets coherent human-centric camera control.

**Breakthrough (≤3 sentences):** The authors report 78.62% joint success on camera control versus 75.52% for the closest baseline (GEN3C), and the lowest reported orbit body-orientation error (12.61°, via GVHMR) among compared methods. For motion control they report PSNR 22.53/SSIM 0.792 versus 22.09/0.757 for Wan2.2-Animate-14B, and their distilled causal variant (AnchorMan-DMD) generates an 81-frame clip in 10.7s versus 122s for the bidirectional model on an RTX 6000 Ada.

**Tools & method (≤3 sentences):** The pipeline uses SAM 3D Body for mesh reconstruction, ViPE for camera pose/intrinsics estimation, and Diffusion Forcing plus distribution-matching distillation for the causal student (four-step chunks, bounded attention cache). Training used eight GPUs (model unspecified) on MultiCamVideo, SynCam, MVHumanNet, and DL3DV; evaluation used OpenVid, Vista4D, DAVIS, Redirect4D-Bench, HumanVid, PKU-DyMVHumans, RealisDance-Val, UBC Fashion, TikTok, and X-Dance.

**Limitation (≤3 sentences):** The authors state the body condition does not encode facial expressions, so expressions cannot be controlled, and that training data has no human-object interaction, so held objects do not follow the hands. They also note joint camera-and-motion control fails when the person is heavily occluded or only partly visible, since it depends on a mesh estimated from every driving frame.

---
## WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation
- **arXiv:** 2611.41757 · https://arxiv.org/abs/2611.41757
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Chengzhi Wang, Yuke Zhao, Zanyang Huang, Zeyu Zhang, Shiyuan Zhang, Weijie Wang, Akide Liu, Jiasheng Tang, Yinghao Yu, Bohan Zhuang
- **Qualifying affiliation(s):** Alibaba Group — Zeyu Zhang (TRE, project lead), Jiasheng Tang (DAMO Academy), Yinghao Yu (TRE), Bohan Zhuang (DAMO Academy, corresponding author). Note: the initial company lead for this paper said "Apple," which is incorrect — the verified affiliation is Alibaba.
- **Categories:** cs.RO
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** WorldOlympiad 2.0 pairs a self-evolving evaluation harness with "Continuous Action Evaluation" (CAE) to benchmark embodied world models across a three-track framework (Physical Faithfulness, Geometric Consistency, Interaction Fidelity). The authors evaluated five embodied world models on 500 cases each (2,500 rollouts total) using public manipulation episodes plus 200 constructed simulation references.

**Purpose (≤3 sentences):** The authors aim to catch cases where a world model's visual rollout looks plausible but its underlying trajectory is physically wrong — a gap they say fixed task sets and passive-video judges miss. CAE recovers continuous 3D object trajectories from RGB video (via monocular depth and point tracking) without relying on action heads or matched frame rates.

**Breakthrough (≤3 sentences):** The authors report GR00T scores highest overall among evaluated models but lowest on CAE (0.239 path, 0.146 velocity), which they state shows visual ratings can hide severe trajectory errors; Cosmos3 leads on CAE path/velocity fidelity (0.382/0.183). They also report human-vs-automatic ranking agreement of Spearman ρ = 0.90.

**Tools & method (≤3 sentences):** The self-evolving harness has an agent build physics-checked canonical references, adapt them to each model's native interface, and update its own tools/skills only after regression-tested fixes, while task goals and scoring stay fixed. Evaluation drew on public episodes from RoboDojo, ManiSkill3, RoboCOIN, RoboChallenge/Table30, and RoboMIND, plus Qwen3-VL-8B-Instruct (served via vLLM 0.11.2) for visual judging.

**Limitation (≤3 sentences):** The authors state tasks focus on tabletop manipulation, and that CAE depends on target visibility, segmentation, point tracking, and monocular depth, with camera motion able to affect recovered trajectories since positions are expressed in the initial camera frame. They also note CAE omits orientation and contact forces and may penalize valid alternative paths.

---
## Stable3R: Streaming 3D Reconstruction with Stable Geometric References
- **arXiv:** 2611.41722 · https://arxiv.org/abs/2611.41722
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Jincheng Xiong, Jiarong Han, Hang Zhang, Mu Xu, Ming Qian
- **Qualifying affiliation(s):** AMAP, Alibaba — Hang Zhang, Mu Xu.
- **Categories:** cs.CV
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** Stable3R targets instability in streaming 3D reconstruction methods built on causal attention and KV-caching, which the authors attribute to an "irreversible bias" from early frames having little information and pose constraints anchored to the first frame. It introduces lookahead-augmented attention (future frames refine historical key-side representations via a combined "QU-KV cache") and prefix-anchored pose supervision across all causal frame pairs, while staying strictly causal.

**Purpose (≤3 sentences):** Recent streaming 3D reconstruction work adapts offline feed-forward models (e.g., VGGT-style) into causal, KV-cached streaming architectures, but the authors find this introduces instability that grows as a sequence progresses. Stable3R aims to fix this while preserving causality for real-time use.

**Breakthrough (≤3 sentences):** The authors report large accuracy gains over StreamVGGT on sparse reconstruction, e.g., mean accuracy/completeness 0.035/0.041 vs. 0.085/0.079 on NRGBD, and mean accuracy 0.052 vs. 0.132 on 7-Scenes. On long sequences (300-frame), they report mean accuracy 0.013 on 7-Scenes versus 0.019 for LingBot-Map, the strongest baseline shown; an ablation shows each of their three components (frame-equivariant backbone, prefix-relative loss, lookahead) improves over the prior configuration.

**Tools & method (≤3 sentences):** The backbone is frame-equivariant, built on π³ so every frame shares the same token layout; training used custom Triton kernels for block-wise lookahead computation, on 32 NVIDIA H20 GPUs for about 2 days (24k steps, encoder frozen, initialized from π³ weights). Training data spans 16 named datasets (CO3Dv2, WildRGBD, ARKitScenes, ScanNet++, ScanNet, HyperSim, BlendedMVS, MegaDepth, Waymo, VirtualKITTI2, TartanAir, DL3DV, OmniObject3D, Spring, PointOdyssey, UASOL, Matterport3D).

**Limitation (≤3 sentences):** The paper's appendix is titled "Limitations and Future Work" but its body text was not retrievable from the fetched page, so specific stated limitations cannot be confirmed here beyond what is implied by the method (dependence on a reliable-but-possibly-incomplete scaffold). (Observed, not stated: the Stable3R abstract text does not itself enumerate limitations.)

---
## HoloMotion-2 Technical Report
- **arXiv:** 2611.41643 · https://arxiv.org/abs/2611.41643
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Liu Liu, Xihan Ma, Lulu Cao, Xuyuan Miao, Bo Zhang, Zhengchen Wu, Min Du, Kaihui Wang, Yucheng Wang, Zhizhong Su
- **Qualifying affiliation(s):** Horizon Robotics (HoloMotion Team) — all listed authors. **FLAG: borderline** — Horizon Robotics is a Chinese robotics/AI chip company, not on the core tracked list, but is a comparable top-tier industry lab for humanoid/embodied AI research.
- **Categories:** cs.RO, cs.AI
- **Open release:** code and model "will be released soon" per the authors; not yet available at time of writing.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** HoloMotion-2 is a generative whole-body humanoid controller designed to accept multiple command types — dense motion references, sparse pose targets, and eventually natural language. It is trained in two stages: behavior cloning/DAgger distillation of dense demonstrations into a sparse-command, Mixture-of-Experts flow-matching decoder, followed by closed-loop reinforcement learning against a differentiable learned world model that backpropagates reward gradients through the dynamics and flow solver.

**Purpose (≤3 sentences):** The authors aim to move humanoid whole-body control beyond rigid, single-format tracking interfaces toward a universal controller that can serve diverse upstream systems (teleoperators, motion planners, high-level embodied agents) under sparse or varied commands.

**Breakthrough (≤3 sentences):** The authors report over 50% tracking-success gains from the world-model RL stage over supervised imitation alone, with average success rate on HumanTracker rising from 48.94% to 76.78% and MPJPE dropping from 0.2073 to 0.0580 rad. They also report state results on MotionChallenge (99.27% overall success rate) and real-world Unitree G1 tests, including 80–85% success on household retrieval/delivery tasks and simulated table-tennis rallies of up to 18 returns.

**Tools & method (≤3 sentences):** Training used 1,313,050 motion clips (2,970.8 hours) from sources including MotionMillion, AMASS, LAFAN1, OMOMO, and in-house captures, retargeted to the Unitree G1; the flow decoder uses top-2 routing over 1,024 experts with 5 Euler steps. Training ran on eight NVIDIA RTX 5090 GPUs (979 GPU-hours), with deployment inference latency of roughly 4–6 ms measured on a Jetson Orin NX.

**Limitation (≤3 sentences):** The authors state the system does not yet support universal "any-command" conditioning across arbitrary task specifications, and that contact-aware interaction with objects/environments remains future work. They also note joint jerk is higher than a comparison method (ScaleBFM-M), which they attribute to independent per-step sampling in the flow decoder.

---
## AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation
- **arXiv:** 2612.00517 · https://arxiv.org/abs/2612.00517
- **Submitted:** 2026-11-30 (v1)
- **Authors:** Pingchuan Ma, Yifan Li, Zhi Tu, Mayank Darbari, Zhen Tan, Liang Wu
- **Qualifying affiliation(s):** Nokia — Mayank Darbari, Liang Wu (Sunnyvale, CA); Pingchuan Ma is affiliated with Arizona State University but the paper notes the work was done during an internship at Nokia. **FLAG: borderline** — Nokia is not on the core tracked list and is not primarily known for 3D/game/animation research, but is a large, comparable-stature industrial research organization.
- **Categories:** cs.RO
- **Open release:** none stated in the fetched text.
- **Shipped counterpart:** none found.

**Summary (≤3 sentences):** AdjointMimic is a hybrid physics-neural method for training motion-imitation policies on musculoskeletal humanoids, where many muscles drive far fewer joints, making control high-dimensional and underdetermined. It keeps the physics simulator's exact forward rollout and known analytical muscle/rigid-body derivatives, but replaces the expensive, configuration-dependent residual of the position Jacobian with a learned neural correction trained online via an adjoint-weighted loss.

**Purpose (≤3 sentences):** The authors note that learned world models allow fast first-order policy optimization but can produce inaccurate gradients that generalize poorly, while fully differentiable simulators give better gradients but are too expensive to backpropagate through. AdjointMimic is designed to combine exact simulation with a cheaper learned correction to get accurate, affordable gradients for motion imitation.

**Breakthrough (≤3 sentences):** The abstract reports a 159% average improvement in motion generalization success over baselines; on MyoLegs the method reaches 99.09% training success rate at 4.98 GPU-hours (vs. 98.98% at 11.58 GPU-hours for the differentiable-simulation baseline, NablaMimic), and on MyoFullBody, 84.83% training success at 46.40 GPU-hours (vs. 84.44% at 72.50 GPU-hours). The authors note the introduction gives different headline figures (127.1% and 190.7%) than the abstract's 159%, so the exact reported improvement is inconsistent across sections of the paper.

**Tools & method (≤3 sentences):** Evaluation used MyoLegs (KINESIS; 80 muscles, 14 joint DoFs, 1,054 motion clips) and MyoFullBody (354 muscle actuators, 953 motion clips), with held-out running and left-turning motions testing gait and directional generalization. Training used NVIDIA H100 GPUs, over three seeds per benchmark.

**Limitation (≤3 sentences):** The paper has no dedicated limitations section; the authors do note that on held-out running motions, AdjointMimic's success rate is slightly below the differentiable-simulation baseline (NablaMimic) on both benchmarks. They also note the residual model introduces a loss-weight hyperparameter where larger values reduce generalization.

---

# Near-misses
- 2612.00753 · Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views · purely academic (Oregon State University only, no industry co-author); the "NetEase" company lead was a false positive not found in the author affiliations.
- 2612.00552 · Linearize the World: A Linear-Quadratic Control Framework for World Models · purely academic (UC Berkeley, IEOR, only, no industry co-author); the "borderline" company lead was a false positive — no company affiliation appears in the paper.
- 2612.00289 · Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene · off-topic: a robot-manipulation demonstration-synthesis paper (single-image proxy scene + video-model rendering to generate robot training data); despite one co-author at Samsung Robotics eXperience, the paper's contribution is robot policy data generation, not a 3D reconstruction or world-model research contribution in itself.

Verification note: every paper above was checked against its arXiv abstract page (v1 date, title, authors, categories, no withdrawal notice) and its arXiv HTML page (author affiliation block, not citation-section links), and each qualifying paper's affiliation, topic fit, and extracted claims were re-checked a second time before inclusion in this file.
