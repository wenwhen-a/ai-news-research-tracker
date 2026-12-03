---
## Rover: Interaction-Preserving Video Reshooting
- **arXiv:** 2612.04354 · https://arxiv.org/abs/2612.04354
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren
- **Qualifying affiliation(s):** NVIDIA (Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Jiawei Ren; listed as an NVIDIA Technical Report); Chaoyue Song and Guosheng Lin also list Nanyang Technological University, Fayao Liu lists A*STAR
- **Categories:** cs.CV
- **Open release:** none found (project page referenced but no stated code/weights release)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present Rover, a video diffusion model for reshooting videos of object interactions from new camera viewpoints while preserving contact, motion, and object state. They build ObjAlive, a 13.5K-video dataset of interaction dynamics (manipulation, fluid motion, deformation, articulation) generated with an image-to-video model, and fine-tune a video diffusion model on it alongside synchronized multi-view and real single-view footage.

**Purpose (≤3 sentences):** Existing synchronized multi-view video datasets have limited coverage of interaction dynamics across camera trajectories, which the authors say limits reshooting methods that must preserve contact and object state when the viewpoint changes.

**Breakthrough (≤3 sentences):** The authors report that in blinded human evaluations Rover was preferred for interaction fidelity on held-out human-object and robotic-manipulation videos (71.6% and 63.6% of votes), and that it achieved the best source-output consistency (MEt3R) and best hand-pose consistency (PA-MPJPE, on human-object videos) among the methods compared. They also report generalization to robotic manipulation videos without robot-specific fine-tuning.

**Tools & method (≤3 sentences):** The method conditions a video diffusion model on source videos and target-view warps, trained jointly on the ObjAlive dataset, synchronized multi-view video, and real single-view video. Evaluation uses MEt3R (source-output consistency) and PA-MPJPE (hand-pose consistency).

**Limitation (≤3 sentences):** The authors attribute part of the gain to ObjAlive via an ablation, implying the method's interaction fidelity depends on this constructed dataset rather than naturally occurring multi-view interaction footage. No other acknowledged limitations were surfaced in the available text (observed, not stated: full limitations section not retrieved).

---
## ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait
- **arXiv:** 2612.04350 · https://arxiv.org/abs/2612.04350
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Liming Kuang, Yordanka Velikova, Luca Collorone, Arthur Moreau, Eduardo Pérez-Pellitero, Benjamin Busam
- **Qualifying affiliation(s):** FLAG: borderline — Huawei Noah's Ark Lab, London, UK (per paper's affiliation list, alongside Technical University of Munich and the Munich Center for Machine Learning)
- **Categories:** cs.CV (primary), cs.RO
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors introduce ActiveBench, a simulation benchmark for indoor active 3D reconstruction that imposes unknown scene bounds, explicit sensor constraints, moving distractors, and a shared clock so the environment keeps changing while the system computes and moves. They also present RAUM, a reference system using only RGB and IMU input that plans while the drone is still in flight.

**Purpose (≤3 sentences):** The authors argue prior active-reconstruction methods are evaluated under favorable assumptions (static scenes, known bounds, provided poses/depth, no accounting for planning or rotation time) that do not reflect real-world constraints.

**Breakthrough (≤3 sentences):** Across 648 flights under identical compute and time budgets, the authors report RAUM achieves the highest average PSNR and scene coverage even though baseline methods receive ground-truth poses and depth. They also report RAUM's "thinking" (planning) overhead is 7 to 98 times lower than that of the prior methods tested.

**Tools & method (≤3 sentences):** ActiveBench is a simulation benchmark with moving distractors and a shared, non-paused clock; RAUM operates from RGB and IMU only, without ground-truth pose or depth, and plans concurrently with flight.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## SparkStreamer: A unified acceleration framework for streaming audio-visual generation
- **arXiv:** 2612.04263 · https://arxiv.org/abs/2612.04263
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, Baole Ai, Ang Wang, Haoyu Li, Jiamang Wang, Lin Qu, Yixiang Cai, Zekun Zhang, Kun Yuan
- **Qualifying affiliation(s):** Alibaba Group (paper lists "Peking University, Melon Group" and "Alibaba Group" as the two author affiliations)
- **Categories:** cs.CV
- **Open release:** code (authors state the code is open-sourced; no repository link retrieved)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** SparkStreamer adapts MiniMax-H3, a 33B-parameter diffusion model that generates offline video with stereo audio, into a streaming, chunk-by-chunk generator conditioned on a text prompt, first frame, and camera trajectory, for videos up to 20 seconds. The frozen H3 weights are kept, with sparse attention and MXFP8 quantization added as staged training steps.

**Purpose (≤3 sentences):** The authors state MiniMax-H3 produces high-quality video with stereo sound but only renders whole clips offline and does not fit on a consumer GPU, motivating a streaming, hardware-accessible acceleration layer.

**Breakthrough (≤3 sentences):** The authors report a 20-second rollout is 22.0x faster than native H3 on four H200 GPUs, and 23.3x faster (96.62 seconds) than 50-step native H3 on four RTX 5090 GPUs without NVLink, with constant per-chunk latency. They also report a single RTX 5090 can run the full 33B model and complete a 6.6-second request in 126.7 seconds using 29.1 GiB of memory.

**Tools & method (≤3 sentences):** The method freezes MiniMax-H3's weights and adds staged training (sparse attention, MXFP8 quantization) to convert it into a streaming generator conditioned on text, a first frame, and camera trajectory. Hardware tested: H200 and RTX 5090 GPUs.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## Synchro: Learning a Unified Video World Model with View-Time Autoregression
- **arXiv:** 2612.04228 · https://arxiv.org/abs/2612.04228
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal
- **Qualifying affiliation(s):** Adobe Research; Roblox (paper lists UNC Chapel Hill, Adobe Research, and Roblox as the three author affiliations)
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Synchro is a video world model that unifies single-player, multi-player, and source-video world exploration through "view-time autoregression," generating one video chunk for any view at a time conditioned on a shared memory of all given and generated observations. The authors built SyncOpenVid, a dataset of real-world videos re-rendered into synchronized multi-view groups, for training.

**Purpose (≤3 sentences):** The authors state that managing observation context across both views and time is a shared challenge across single-view, multi-view, and source-video-based world exploration settings, which Synchro is designed to unify.

**Breakthrough (≤3 sentences):** With a 1.3B-parameter backbone, the authors report Synchro generates up to four views in real time from open-domain images or videos over long rollouts, and matches or outperforms recent models on memory consistency, cross-view synchronization, and camera control. They also report the model sustains consistent 60-second single-view rollouts despite being trained on clips only up to 20 seconds long.

**Tools & method (≤3 sentences):** The method introduces sparse view-time attention for efficient memory retrieval and a "marginal distribution matching distillation" step that trains a many-view student from a two-view teacher, trained jointly on single- and multi-view data. Applications demonstrated include sparse-view/panorama exploration, joint first- and third-person generation, and out-of-sight dynamics.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## Fast and Adaptive Visual Memory for Video and World Models
- **arXiv:** 2612.04174 · https://arxiv.org/abs/2612.04174
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick
- **Qualifying affiliation(s):** NVIDIA (Liyuan Zhu, Chao Liu, Julius Berner, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Shalini De Mello, Alex Trevithick); other authors list Stanford University / UIUC
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present CodecMem, a motion-compensated "tubelet" codec for compressing long-context memory in video and world models, described as running at over 100 fps. It warps a reconstruction of the previous frame using estimated motion and stores extra multi-scale tubelets only where that warping fails, letting generative models condition on this compressed memory instead of dense attention over all past frames.

**Purpose (≤3 sentences):** The authors motivate CodecMem as addressing the cost of maintaining long-context memory in video and world models, aiming to cover full history without the compute cost of dense attention over every past token.

**Breakthrough (≤3 sentences):** On a benchmark testing retrieval, tracking, and spatial memory with up to 60 seconds of context, the authors report CodecMem ranks first among 12 compressed-memory baselines, uses about 18x fewer inference FLOPs than dense attention, and outperforms dense attention at tracking beyond training length. On RoboMME, they report it learns the best long-context policy among world action models evaluated, and it preserves subject consistency better than dense attention in long video generation at lower cost.

**Tools & method (≤3 sentences):** CodecMem is described as the first motion-compensated tubelet codec built specifically for generative video models, combining per-frame motion warping with sparse multi-scale tubelet storage. It is evaluated on a dedicated long-context benchmark and on RoboMME.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## Inverse VFX: Recovering Executable Effect Trees from Text and Video
- **arXiv:** 2612.03822 · https://arxiv.org/abs/2612.03822
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang
- **Qualifying affiliation(s):** Unity China; Kuaishou Technology (paper's affiliation list includes Peking University, NTU, Northeastern University, SJTU, Institute of Automation CAS, Nanjing University, Unity China, and Kuaishou Technology)
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none found (VFX-Bench introduced but no stated public release)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors frame VFX creation as an inverse problem: given a text description (and optionally reference video frames), recover an "effect tree" — a program in a fixed vocabulary — that a deterministic executor renders as a native effect in Unreal Engine, Unity, or Godot. They fine-tune an open LLM to write these trees under a grammar constraint, using a render-in-the-loop pipeline that recombines a small set of tutorial effects into a larger set of paired trees, videos, and descriptions.

**Purpose (≤3 sentences):** The authors state that video generators produce pixels that cannot be edited, and LLMs writing engine code directly face a large interface where errors can go unnoticed, motivating an approach that recovers editable, executable effect programs instead.

**Breakthrough (≤3 sentences):** The authors report all outputs of their model compiled and rendered successfully in Unreal Engine, and that fine-tuning recovers several times more held-out effect elements than the untuned base model. They also report frontier agents writing effect trees matched or exceeded their native (engine-code) counterparts in about a quarter of the model time while completing every prompt, whereas the fine-tuned small model still lagged well behind the frontier agents.

**Tools & method (≤3 sentences):** The method combines a render-in-the-loop data pipeline, a fixed effect-tree vocabulary, a deterministic executor targeting Unreal Engine/Unity/Godot, and grammar-constrained fine-tuning of an open LLM. The authors introduce VFX-Bench, which scores only the rendered video against per-prompt checklists to compare tree-writing models, coding agents, and retrieval systems.

**Limitation (≤3 sentences):** The authors state the fine-tuned small model still lags well behind frontier coding agents, indicating the approach has not closed the gap with much larger models (observed from the reported comparison). No further limitations were stated in the retrieved text.

---
## Test-Time Self-Supervised Learning for Motion Diffusion from Occluded Videos
- **arXiv:** 2612.03722 · https://arxiv.org/abs/2612.03722
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Zihao Wu, Bohan Zeng, Kuo Wang, Yifan Dai, Yuran Wang, Daili Hua, Chengzhuo Tong, Yuanxing Zhang, Wentao Zhang
- **Qualifying affiliation(s):** KlingAI Research (Kuaishou's generative video research team; paper's affiliation list includes Peking University, KlingAI Research, and Shanghai Jiao Tong University). Note: the batch's company lead "Meta" was not found in the paper's actual affiliations — a false positive, likely from the title's "Meta-" prefix, not the company.
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors propose a test-time training (TTT) framework for motion diffusion that exploits the fact that a limb occluded in one part of a monocular video may be clearly visible elsewhere in the same video. They mask a visible limb, supervise its projected position with 2D keypoints estimated before masking, and train the frozen pretrained denoiser's small, video-specific low-rank "fast weights" to reconstruct it from the remaining visual evidence.

**Purpose (≤3 sentences):** The authors state that occlusions leave monocular 3D human motion underconstrained even when pretrained diffusion models can produce plausible completions, and aim to use same-video visibility as a self-supervised recovery signal at test time.

**Breakthrough (≤3 sentences):** The authors report that on BEDLAM, DuoMo and GENMO with their test-time updates achieve lower mean vertex error in masked regions than their frozen baselines. On EMDB-1 windows with known cameras, they report higher pose accuracy than the frozen baselines.

**Tools & method (≤3 sentences):** The method updates only small low-rank "fast weights" per video while keeping the pretrained denoiser frozen, using a second-order meta-learning step to learn a shared update basis so that self-supervised updates improve 3D motion reconstruction. It is evaluated on BEDLAM, DuoMo, GENMO, and EMDB-1.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision
- **arXiv:** 2612.03543 · https://arxiv.org/abs/2612.03543
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Riku Inoue, Yu Mitsuzumi, Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki, Hideo Saito
- **Qualifying affiliation(s):** FLAG: borderline — NTT, Inc. (Riku Inoue, Yu Mitsuzumi, Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki); Riku Inoue and Hideo Saito also list Keio University. Note: the batch's "Meta" company lead is a false positive — the title's "Meta-Learned" refers to meta-learning, not the company Meta; no Meta affiliation appears in the paper.
- **Categories:** cs.CV (primary), cs.LG, cs.RO
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors study test-time adaptation (TTA) of latent world models used for closed-loop planning, observing that adapting on recently executed transitions reduces prediction error on average but the benefit shrinks (and more predictions worsen) as candidate actions diverge from the executed one and as the prediction horizon grows. They propose MeTAPlan, which meta-learns, per parameter group, how to scale adaptation updates, using "counterfactual supervision" obtained during training via simulator branching.

**Purpose (≤3 sentences):** The authors state that supervising adaptation with the futures candidate actions would actually produce improves task success, but such futures are unavailable at test time; MeTAPlan is designed to approximate that benefit without ground-truth futures.

**Breakthrough (≤3 sentences):** With the AdaJEPA world model, the authors report MeTAPlan improves closed-loop task success over baseline test-time adaptation by 1.1, 3.0, and 5.6 percentage points on unseen object shapes, visual shifts, and unseen maze layouts, respectively.

**Tools & method (≤3 sentences):** MeTAPlan uses simulator branching during training to obtain counterfactual futures for candidate actions, then meta-learns a scaling model that predicts per-parameter-group adaptation factors at test time without needing those ground-truth futures. It is evaluated with the AdaJEPA latent world model on object-shape, visual-shift, and maze-layout generalization tasks.

**Limitation (≤3 sentences):** The authors themselves report that test-time adaptation's benefits shrink and can become negative as candidate actions diverge further from the executed action and as prediction horizons grow, which is the problem motivating their method rather than a limitation of MeTAPlan itself; no explicit limitation of MeTAPlan was stated in the retrieved text (observed, not stated).

---
## VideoSGR: Joint Semantic-Geometric Reinforcement for 3D-Consistent Video Generation
- **arXiv:** 2612.03521 · https://arxiv.org/abs/2612.03521
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Puxin Yan, Hui-Ze Tan, Tianxin Huang, Heiteur Li, Xinjie Wang, Zhizhong Su, Wei Sui, Liu Liu, Shenghua Gao
- **Qualifying affiliation(s):** FLAG: borderline — Horizon Robotics (paper's affiliation list includes The University of Hong Kong, 2D-Robotics, Horizon Robotics, and Sun Yat-sen University)
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** VideoSGR is a post-training framework that uses Group Relative Policy Optimization (GRPO) to improve 3D consistency in video generators, which the authors say otherwise emphasize visual realism at the cost of object deformation, semantic drift, and unstable scene structure. It links corresponding points across frames via 3D reprojection, then checks semantic feature agreement and depth consistency at those points as complementary reward signals.

**Purpose (≤3 sentences):** The authors state current video generators produce visually compelling results without attention to underlying 3D consistency, motivating a post-training reward signal targeting that gap specifically.

**Breakthrough (≤3 sentences):** The authors report that combining the semantic and geometric feedback signals performs better than either alone, since each covers the other's blind spots. Applied to Wan 2.1-1.3B and SANA-Video, they report substantially better 3D consistency than existing baselines without a loss in visual quality.

**Tools & method (≤3 sentences):** The method uses GRPO for post-training, with rewards from 3D-reprojected point correspondences checked for semantic feature agreement and depth consistency. The authors also built a camera-motion-focused prompt dataset for the post-training stage, and tested on the Wan 2.1-1.3B and SANA-Video base models.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis
- **arXiv:** 2612.03356 · https://arxiv.org/abs/2612.03356
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon
- **Qualifying affiliation(s):** FLAG: borderline — Luma AI (paper's affiliation list includes KAIST, Luma AI, and Hanyang University, with a footnote "Work done while at Luma AI")
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** GeoDYN targets dynamic novel view synthesis, which requires geometric consistency with observed video while also synthesizing regions never observed. Rather than rendering a reconstructed 4D prior into the target view as appearance (which the authors say spreads holes and rendering artifacts into the diffusion model's latent features), GeoDYN uses a 4D Gaussian prior to carry source-video features directly to target cameras and scene times at multiple DiT blocks.

**Purpose (≤3 sentences):** The authors argue that how a geometric prior is delivered to a video diffusion model matters as much as backbone scale, motivating a feature-level rather than pixel-level conditioning scheme.

**Breakthrough (≤3 sentences):** Using the same 1.3B backbone, prior, and training data, the authors report GeoDYN reduces LPIPS by 34% and FID by 48% relative to a pixel-rendering baseline on the Cam×Time benchmark, with a PSNR gain in weak-prior regions more than twice its gain in strong-prior regions (2.7 vs. 1.2 dB). With a 14B backbone and 3.4x less training data than a 14B pixel-rendering baseline, they report GeoDYN achieves the lowest FID on two monocular benchmarks.

**Tools & method (≤3 sentences):** Each DiT block refines and adaptively fuses the carried 4D Gaussian features, reducing geometric guidance where the prior covers little of the target view. Evaluation uses the Cam×Time benchmark and two monocular dynamic-view-synthesis benchmarks, at both 1.3B and 14B backbone scales.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models
- **arXiv:** 2612.03058 · https://arxiv.org/abs/2612.03058
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Kensuke Nakamura, Wenhao Ding, Ran Tian, Apoorva Sharma, Karen Leung, Boris Ivanovic, Marco Pavone, Andrea Bajcsy, Sushant Veer
- **Qualifying affiliation(s):** NVIDIA (Wenhao Ding, Ran Tian, Apoorva Sharma, Boris Ivanovic, Marco Pavone, Sushant Veer all list NVIDIA alongside Carnegie Mellon University; Kensuke Nakamura's footnote states "Work done during an internship at NVIDIA")
- **Categories:** cs.RO (primary), cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** CrashTransfer uses unstructured dashcam crash footage to build reusable, safety-critical driving scenarios via a reference-conditioned video world model that transfers unsafe interactions from dashcam footage into counterfactual continuations of initially safe fleet-driving scenes. An agentic reconstruction procedure then recovers trajectories from the generated videos and converts them into simulator-ready logs for closed-loop testing.

**Purpose (≤3 sentences):** The authors state that evaluating autonomous driving policies against crashes and near-misses is impractical to do at scale with production fleets, and that driving world models trained mainly on routine driving often fail to produce such dangerous interactions, motivating a method to transfer real crash dynamics into reusable test scenarios.

**Breakthrough (≤3 sentences):** In closed-loop log-replay tests across 10 driving policies, the authors report that even the safest policies tested collided in 20.9% of the generated scenarios, which they present as a practical path from naturalistic crash footage to reusable closed-loop safety benchmarks.

**Tools & method (≤3 sentences):** The core component is a reference-conditioned video world model that transfers interactions from dashcam footage into counterfactual scene continuations; recovered trajectories from the generated video are then converted into simulator-ready logs so different policies can be replayed against identical surrounding-agent behavior.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

---
## UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory
- **arXiv:** 2612.02942 · https://arxiv.org/abs/2612.02942
- **Submitted:** 2026-12-02 (v1)
- **Authors:** Xiyao Deng, Zhiyang Deng, Xingyi Yang, Yeying Jin
- **Qualifying affiliation(s):** Tencent (paper's affiliation list includes Tencent, National University of Singapore, and The Hong Kong Polytechnic University; footnote states the work was "done during internships at Tencent, supervised by Yeying Jin")
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** UnboundRun is a real-time world model for playable, procedurally generated parkour environments that targets "interactive appearance persistence" — keeping previously rendered surfaces visually consistent when a user revisits them after long gaps during exploration. It combines agent-guided course extension with a two-step causal renderer conditioned on whitebox observations and a style frame, plus a training-free 3D visibility-guided memory that retrieves historical attention entries based on occlusion-aware surface visibility.

**Purpose (≤3 sentences):** The authors state that evaluating long-horizon revisit consistency in interactive generative worlds requires trajectories combining rapid movement with return visits, which existing benchmarks do not provide, motivating their own procedural parkour environment and datasets.

**Breakthrough (≤3 sentences):** The authors built two datasets for this evaluation, Parkour-Revisit (geometry-aligned) and UnboundRun-Pairs (synchronized whitebox-RGB supervision). They report that on Parkour-Revisit, UnboundRun lowers revisit LPIPS from 0.380 (FIFO-19 baseline) to 0.314 at a fixed memory budget, and that the full pipeline runs at 40 FPS at 832x480 resolution on three GPUs.

**Tools & method (≤3 sentences):** The system procedurally generates a parkour environment with controllable layouts/routes, uses agent-guided course extension to drive movement, and renders with a two-step causal renderer conditioned on whitebox observations and a style frame. Its memory mechanism is training-free and retrieves historical attention entries by occlusion-aware surface visibility rather than learned retrieval.

**Limitation (≤3 sentences):** Not stated in the retrieved text (observed, not stated: full limitations section not retrieved).

# Near-misses
- 2612.04244 · Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation · off-topic: video-to-script/narrative-understanding generation task, not 3D, world models, character animation, or game engines (ByteDance affiliation was confirmed, but the paper does not fit the tracked topics)
- 2612.04158 · Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models · on-topic (world models) but no qualifying industry co-author — paper's stated affiliations are Tsinghua University, Peking University, and Shenyuan Robotics (a small robotics company not comparable in standing to the tracked companies); the batch's "ByteDance" lead was a false positive, no ByteDance affiliation appears in the paper
- 2612.03708 · DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation · purely academic, no industry co-author — paper's stated affiliations are Peking University and Huaqiao University only
