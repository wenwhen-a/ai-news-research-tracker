# Part A — Papers
Window: last 30 days (2026-11-03 to 2026-12-03). Categories: cs.GR, cs.CV, cs.LG, cs.AI, cs.RO. Retrieval: arXiv API fetch succeeded (674 raw candidates, 30-day window); affiliation screen used a locally-patched copy of arxiv_affil_screen.py with a generic User-Agent (see final report) instead of the pipeline script, which embeds a personal email in its User-Agent header and was blocked by a privacy safeguard; Part B ran as a Thursday light check (10 primary surfaces, not the Monday full sweep).. Qualifying papers: 173 (42 new, 131 previously reported, 13 flagged).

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

---
## Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models
- **arXiv:** 2612.01206 · https://arxiv.org/abs/2612.01206
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Xijun Wang, Yizhen Zhang, Zanwei Zhou, Yuchi Xu, Liangyu Yuan, Yicheng Ji, Wenbo Su, Xin Li, Zhibo Chen, Bo Zheng
- **Qualifying affiliation(s):** Alibaba Group — Xijun Wang, Yizhen Zhang, Zanwei Zhou, Yuchi Xu, Wenbo Su, Xin Li, Zhibo Chen, Bo Zheng (jointly with University of Science and Technology of China); Liangyu Yuan and Yicheng Ji list Shanghai Jiao Tong University and Zhejiang University
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Video-PiD is a streaming video renderer, built for video world models, that converts generative latents directly into high-resolution, temporally coherent pixel video in a single forward pass per chunk — combining decoding, upsampling, and detail synthesis that are normally separate stages.

**Purpose (≤3 sentences):** The authors target interactive video world models' need for high-fidelity, temporally coherent visual feedback under tight latency, noting that low-resolution latents and accelerated sampling otherwise degrade quality, producing "synthesis blur, visual hallucinations, and autoregressive flicker."

**Breakthrough (≤3 sentences):** At 2560×1440 on the authors' GenRender-300 benchmark, the authors report Video-PiD improves four perceptual quality metrics across five video generators, with a 2.06–2.09x speedup and 8.1–11.2% lower peak GPU memory versus a baseline of native VAE decoding followed by FlashVSR Plus Turbo.

**Tools & method (≤3 sentences):** The renderer uses a visual transformer for spatiotemporal context plus a parallel causal pixel branch (block-causal attention, bounded state) for fine detail, with lightweight conditioning so it can serve different upstream generators; it is trained from scratch with a progressive curriculum, adapted to generated outputs via pseudo high-quality targets, and adversarially post-trained for one-step rendering.

**Limitation (≤3 sentences):** No explicit limitations section was found on the retrieved page; named perceptual metrics and hardware/compute setup were not specified in the available abstract-page content.

---
## Redraft, Don't Resample: When Test-Time Compute Scales in Generative 3D Reconstruction
- **arXiv:** 2612.01457 · https://arxiv.org/abs/2612.01457
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Xinrun Li, Jianyun Xu, Xingliang Liu, Xianming Zeng, Su Wang, Varun Ojha, Yang Long
- **Qualifying affiliation(s):** NVIDIA — Su Wang; other co-authors list Durham University, Hello TransTech, and Newcastle University, UK (confirmed from the paper's PDF title page)
- **Categories:** cs.CV, cs.AI
- **Open release:** code (planned release — "the protocol and code of all compared methods will be released," per the abstract) and a project page / demo at xr-lee.github.io/redraft-demo with interactive results and session replays
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies test-time compute scaling for generative 3D reconstruction, comparing resampling, selection, noise search, test-time alignment, and VLM judges under matched generator calls against ground-truth geometry. It finds that on SAM 3D (single-object generation), selecting among samples saturates after a few samples, and proposes Redraft, which spends compute on edits rather than new samples.

**Purpose (≤3 sentences):** The authors motivate the work by noting that generative 3D reconstruction fills in geometry the input never shows and makes structural errors (e.g., a missing leg, a misplaced slab) that "look plausible until the output is laid over the images," and that test-time scaling for this setting had not been studied systematically.

**Breakthrough (≤3 sentences):** On 100 SAGE objects with 16 generator calls, the authors report Redraft (using gpt-6-astra as the VLM) raises full-surface F-score at 5 cm from 60.8 to 73.0, 5.6 points above the strongest non-VLM method; the same VLM used only to choose among resampled candidates scores 10.5 points lower. On 30 test rooms (including six real scans, using GenRecon), the authors report Redraft is the only method that significantly improves on the room generator's output.

**Tools & method (≤3 sentences):** Redraft has a VLM edit the generator's sparse structure, a frozen decoder render each edit, and the same VLM review the result against the input image to keep or roll back the change — spending test-time compute on edits rather than on drawing and selecting new full samples.

**Limitation (≤3 sentences):** The authors state that a VLM judge choosing among resampled candidates performs "near chance" between samples that differ mostly in small errors, and that plain resampling/selection saturates after a few samples regardless of method. No hardware/compute details beyond generator-call counts are given.

---

---
## Recovering Humans in Context: Joint 4D Scene and Human Body Reconstruction from Monocular Video
- **arXiv:** 2612.02040 · https://arxiv.org/abs/2612.02040
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Dror Moran, Uri Patish, Itai Druker, Wojciech Zielonka, Egor Zakharov
- **Qualifying affiliation(s):** Meta Reality Labs — all five authors (Dror Moran also lists the Weizmann Institute of Science)
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents an online framework that jointly recovers global SMPL-X human body meshes, camera trajectories, and dense scene point clouds from monocular video, in a single consistent world coordinate frame. It runs in a sliding-window fashion with fixed per-window latency, using detected humans as metric anchors to resolve monocular depth scale ambiguity.

**Purpose (≤3 sentences):** The authors motivate the work as a step toward realistic digital twins, immersive AR/VR, and context-aware robotics, arguing that human trajectories and poses are grounded by scene geometry and should not be reconstructed in isolation.

**Breakthrough (≤3 sentences):** The authors report "state-of-the-art accuracy and superior temporal stability" versus prior methods across multiple (unnamed, in the available text) datasets; specific metrics are not given in the abstract-page content retrieved.

**Tools & method (≤3 sentences):** The system refines a dense 4D tracking backbone and uses spatiotemporal representations from a pretrained video model to guide geometry recovery, with cross-window stitching to enforce temporal consistency across the full sequence.

**Limitation (≤3 sentences):** No explicit limitations section or hardware details were available on the retrieved page content.

---

---
## PhysGenHOI: Physics-Conditioned Hand–Object Interaction Video Generation
- **arXiv:** 2612.02329 · https://arxiv.org/abs/2612.02329
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Binzhu Xie, Sicheng Zhang, Hao Xu, Donghao Zhou, Muzammal Naseer, Pheng-Ann Heng, Shi Qiu
- **Qualifying affiliation(s):** Adobe Research — Hao Xu (also lists Khalifa University); other co-authors list The Chinese University of Hong Kong
- **Categories:** cs.CV
- **Open release:** none confirmed (project page linked — binzhuxie.github.io/PhysGenHOI/ — no stated code/weights release)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PhysGenHOI generates hand–object interaction videos that are conditioned on simulated physics rather than appearance alone, arguing that "visual plausibility does not imply physical validity." It converts physical reasoning into a physics program checked in simulation, then retrieves and fits a matching hand motion to the simulated object response. The combined signal conditions a pretrained video model, with a physics-based reward applied during optimization.

**Purpose (≤3 sentences):** The paper addresses the gap between visually plausible and physically valid hand–object interactions in video generation, where the same hand action can produce different outcomes depending on an object's physical properties.

**Breakthrough (≤3 sentences):** The authors report testing across 300 configurations varying mass, mass distribution, friction, restitution, torque, and fragility, with reported gains in physical consistency and visual realism over baselines the authors call state-of-the-art. They also demonstrate a pick-and-place case producing paired human and robot videos.

**Tools & method (≤3 sentences):** The method combines physics-program generation, physics simulation, motion retrieval/fitting, and conditioning of a pretrained (unnamed) video model, with a physics-based reward during optimization to keep generated motion consistent with the simulated signal while preserving background.

**Limitation (≤3 sentences):** The arXiv abstract page states no explicit limitations section and does not name the base video model being conditioned. No hardware details are given.

---

---
## One 4RROW, Every Target: Unified 4D Reconstruction and Recognition
- **arXiv:** 2612.01686 · https://arxiv.org/abs/2612.01686
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Jasper Uijlings, Stefano Pellegrini, Anthony Sherbondy, Victor Barberteguy, Guillaume Le Moing, Sebastian Koch, Cordelia Schmid, Mehdi S. M. Sajjadi
- **Qualifying affiliation(s):** Google DeepMind — all eight authors
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** 4RROW is a single feedforward model that jointly performs 4D reconstruction, 3D point tracking, and video instance segmentation from one monocular video, unifying tasks the authors say prior work addressed separately.

**Purpose (≤3 sentences):** The authors state that unifying dynamic geometry, tracking, and object recognition within one feedforward network "remains unaddressed" by prior work, which has advanced dynamic 4D reconstruction and static-scene semantics as separate lines of work.

**Breakthrough (≤3 sentences):** The authors report more than doubling the performance of a prior joint architecture on Waymo Open (dynamic geometry + instance recognition), improved 3D mIoU on ScanNet++ (static), and improvements on TAPVid-3D 3D point tracking; they describe 4D reconstruction results as competitive and 2D instance segmentation on OVIS/YouTube-VIS as rivaling specialized 2D systems. Exact numeric values were not available in the retrieved abstract-page content.

**Tools & method (≤3 sentences):** The model links dense point trajectories with sequence-level instance masks to isolate dynamic objects, and aggregates their visible observations into multi-view 3D reconstructions that can be frozen at any timestamp. It is evaluated on Waymo Open, ScanNet++, TAPVid-3D, OVIS, and YouTube-VIS.

**Limitation (≤3 sentences):** No explicit limitations section or hardware details were available on the retrieved page content.

---

---
## DominoPlanner: Making Physical Dynamics Programmable in Video Generation
- **arXiv:** 2612.02403 · https://arxiv.org/abs/2612.02403
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Jinfa Huang, Yusheng Xie, Yipeng Gao, Junzhe Sun, Tianyi Xiong, Chenxi Liu, Tan Wang, Quanzeng You, Mubarak Shah, Ali Thabet, Jiebo Luo
- **Qualifying affiliation(s):** Meta / Meta Superintelligence Labs — Jinfa Huang, Yusheng Xie, Junzhe Sun, Tan Wang, Quanzeng You, Ali Thabet (Mubarak Shah also lists Meta); other co-authors list University of Rochester, USC, and University of Maryland
- **Categories:** cs.CV
- **Open release:** none confirmed (a project page is linked — infaaa.github.io/DominoPlanner — but the paper does not state the DominoPlanner-100K dataset or code is public)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DominoPlanner is a framework that plans physical interactions before handing control signals to a frozen video generator, rather than letting the generator predict physics implicitly from pixels. A planner composes code tools into executable plans, which a component called PhyHarness runs and checks against event specifications. The authors report gains on PhyGenBench, VideoPhy-2, and the VBench-2.0 physics suite, and introduce a new benchmark, DominoChainBench, for multistage causal event chains.

**Purpose (≤3 sentences):** The authors target physically grounded video generation, where current approaches "struggle to model complex physical interactions and their underlying causal dependencies" per the abstract. The goal is to make physical dynamics "programmable" rather than left to implicit pixel prediction.

**Breakthrough (≤3 sentences):** The authors' central claim is that physical reasoning can be handled as a policy over executable code controls, verified in a harness, rather than through implicit generation. They train the planner with supervised finetuning on a curated dataset (DominoPlanner-100K), then refine it with reinforcement learning.

**Tools & method (≤3 sentences):** The pipeline is: a planner composes code tools into a plan; PhyHarness executes the plan and checks it against event specifications; the resulting controls condition frozen, pretrained video generators. Training uses supervised finetuning followed by RL refinement on the authors' own dataset and benchmark.

**Limitation (≤3 sentences):** The arXiv page provides no explicit limitations section; the abstract's description of prior methods' shortcomings is about earlier work, not the authors' own method. No hardware or compute details are given in the abstract.

---

---
## ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models
- **arXiv:** 2612.01530 · https://arxiv.org/abs/2612.01530
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Guo An, Yuhao Yan, Zijing Wu, Honghua Dong, Yurong Ling
- **Qualifying affiliation(s):** Huawei — Guo An, Honghua Dong; FLAG: borderline (Huawei is not on the main tracked list but is a comparable top-tier industry lab). Other co-authors list Zhejiang University, University of Science and Technology of China (internships at Huawei), and the Guangdong Laboratory of Artificial Intelligence and Digital Economy (SZ).
- **Categories:** cs.LG
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** ContextWorld is a benchmark testing whether action-conditioned latent world models actually adapt predictions to interaction history, rather than just achieving low prediction error. It uses paired counterfactual evaluations that vary history while holding the current observation and future actions fixed, across nine tasks in four environments.

**Purpose (≤3 sentences):** The authors argue that "low prediction error does not necessarily indicate that models have learned to adapt from interaction history," and that prediction loss and in-context adaptation are distinct goals that should be evaluated separately.

**Breakthrough (≤3 sentences):** Evaluating LeWM, PLDM, and DINO-WM, the authors report that models trained on fixed dynamics mostly ignore interaction history, that training on multiple dynamics can help but gains from data scaling and training strategy vary widely by task, and that training loss can fall while models still fail to capture dynamics from history, even on training data.

**Tools & method (≤3 sentences):** The benchmark design pairs counterfactual histories at matched current observations and action sequences, applied across nine tasks spanning four environments, to isolate whether a model uses history versus merely minimizing prediction error.

**Limitation (≤3 sentences):** The findings are framed by the authors as a "gap" between prediction loss and in-context adaptation rather than as stated limitations of their own method; no hardware or dataset-release details were found on the retrieved page.

---

---
## 4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution
- **arXiv:** 2612.01299 · https://arxiv.org/abs/2612.01299
- **Submitted:** 2026-12-01 (v1)
- **Authors:** Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu
- **Qualifying affiliation(s):** Huawei (2012 Laboratories, Huawei Technologies Co., Ltd.) — Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu; FLAG: borderline (Huawei is not on the main tracked list but is a comparable top-tier industry lab). Remaining co-authors' affiliation (possibly Hong Kong University of Science and Technology) could not be mapped precisely from the retrieved page.
- **Categories:** cs.CV
- **Open release:** none confirmed (a project page is linked — weiyixue999.github.io/4K4World.github.io/ — no stated code/weights release)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** 4K4World is a feed-forward 3D Gaussian Splatting framework that reconstructs a 4K-renderable 3D Gaussian scene from fewer than 10 forward-facing 4K images in about 2 seconds. It merges multi-view observations into a sparse voxel grid with non-uniform frustum cells (finer near the camera, coarser farther away) to reduce cross-view redundancy, then adds 2K/4K image features to refine Gaussian predictions.

**Purpose (≤3 sentences):** The paper targets the cost of scaling feed-forward 3D Gaussian Splatting to high resolutions such as 4K or 2K, which the authors say "remains costly in memory and computation" for existing methods.

**Breakthrough (≤3 sentences):** The authors report that, trained only on the DL3DV dataset, their method outperforms feed-forward and per-scene optimization baselines on novel-view quality across six real and synthetic indoor/outdoor datasets; a learned refiner compares renderings against input images to correct the Gaussians.

**Tools & method (≤3 sentences):** The pipeline merges multi-view inputs into a non-uniform sparse voxel grid, augments it with 2K/4K image features, and uses a learned refiner that compares renderings to inputs to update voxel features and correct Gaussian predictions.

**Limitation (≤3 sentences):** No explicit limitations section was found on the retrieved page; the baselines, named evaluation datasets, and hardware used were not specified in the available abstract-page content.

---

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

---
## World As a Program: Programmable Spatial Reasoning for Multimodal LLMs
- **arXiv:** 2611.40532 · https://arxiv.org/abs/2611.40532
- **Submitted:** 2026-11-30
- **Authors:** Wenbin Wang, Xianlong Liu, Liang Ding, Mengya Han, Han Hu, Yong Luo, Bo Du, Pan Zhou
- **Qualifying affiliation(s):** Alibaba Group — Liang Ding
- **Categories:** cs.CV
- **Open release:** demo — project page at https://dreammr.github.io/WoRld-As-a-Program/ (no code/weights release stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper targets spatial reasoning in multimodal LLMs (MLLMs), which the authors say remains limited because current models rely on implicit, geometrically unconstrained representations, while explicit-geometry alternatives can produce incomplete or inaccurate object shapes. They propose WRAP ("World as a Program"), which builds candidate object point clouds from ordinary video via 3D reconstruction and exposes them as queryable "Grounded Variables" that an MLLM can select and reason over with executable programs. The authors report state-of-the-art accuracy gains on ReVSI (up to 5.2%) and higher IoU on EditRoom-DB (up to 35.3%) versus prior methods.

**Purpose (≤3 sentences):** The authors state that spatial evidence gathered from different views is not necessarily grounded in a single, globally consistent 3D representation in current MLLM pipelines, which they say can cause failures on tasks needing metric estimation, viewpoint-invariant relations, or cross-view consistency. WRAP is proposed to give MLLMs a persistent, addressable 3D scene state built from video, rather than relying on implicit internal representations.

**Breakthrough (≤3 sentences):** The authors report that the MLLM selects query-relevant "Grounded Variables" from tagged video frames (built on top of instance masks from SAM3, with geometry-based instance merging to handle SAM3 identity drift across long videos) and writes executable programs over their associated point-cloud geometry. They attribute their reported gains on ReVSI and EditRoom-DB to this programmable 3D representation for spatial reasoning and scene editing.

**Tools & method (≤3 sentences):** The pipeline reconstructs candidate object point clouds from ordinary video using recent 3D reconstruction techniques, uses SAM3 for instance segmentation with added geometry-based instance merging across frames, and lets the MLLM write programs over the resulting Grounded Variables. Evaluation benchmarks named are ReVSI and EditRoom-DB.

**Limitation (≤3 sentences):** The authors state that SAM3 "may fail to preserve instance identity over long videos, especially under long-term disappearance or multiple same-category instances," which is why they add geometry-based instance merging as a mitigation. In their stated future work, they say they aim to extend WRAP "toward richer 4D world representations," implying the current method is limited to static 3D scene representations.

---

---
## VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer
- **arXiv:** 2611.40463 · https://arxiv.org/abs/2611.40463
- **Submitted:** 2026-11-30
- **Authors:** Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao
- **Qualifying affiliation(s):** Tencent — all four authors (affiliation listed as "Tencent Video Solar System")
- **Categories:** cs.CV, cs.AI, cs.GR
- **Open release:** demo — project page at https://szy-young.github.io/vmedit (no code/weights release stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents VMEdit, a zero-shot framework for editing a person's motion in a video from a text instruction (e.g., changing timing, magnitude, or type of an action) while preserving appearance, scene, and unaffected motion. It avoids needing paired real-video editing data or a multi-stage inference pipeline by training on coarse visual proxies rendered from paired 3D motions, then transferring the learned editing to real video at inference via an auxiliary motion-guided video-generation task. The authors introduce a new benchmark, VMEBench, and report significantly better motion-editing accuracy than existing methods with competitive preservation of appearance and unedited motion.

**Purpose (≤3 sentences):** The authors state that instruction-based video motion editing is hard because paired real-video training data (same characters, scene, camera, and most actions, differing only in local motion attributes) is scarce. They note that an alternative — cascading separate feature-steering, 3D-retrieval, or multimodal-LLM-guided edits at inference — struggles with fine-grained human articulation or requires substantial user effort and multiple sequential models.

**Breakthrough (≤3 sentences):** The authors report that training on proxy supervision rendered from 3D motion pairs, bridged to real video via an auxiliary motion-guided generation task, lets the learned editing capability transfer to real videos without a cascaded inference pipeline. Proxy supervision itself is built via a "self-improving annotation agent" combining multimodal-LLM visual reasoning with 3D kinematic analysis. On VMEBench, the authors report VMEdit "significantly outperforms existing methods in motion editing accuracy while maintaining competitive preservation of visual appearance and unaffected motion."

**Tools & method (≤3 sentences):** The method pairs 3D motion data to render coarse visual proxies, an auxiliary motion-guided video-generation task to close the proxy-to-real domain gap, and a self-improving MLLM + 3D-kinematics annotation agent to build proxy supervision. Evaluation uses the authors' new VMEBench benchmark, and qualitative results include successive multi-round edits.

**Limitation (≤3 sentences):** The authors state that even advanced MLLMs "struggle with fine-grained visual motion perception," noting that camera-relative and body-relative reference frames are easily confused and periodic repetitions are hard to count under sparse observation — a constraint on their proxy-annotation process. They also state they leave exploring the proxy-to-real transfer paradigm "on broader tasks for future work."

---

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

---
## Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds
- **arXiv:** 2611.41277 · https://arxiv.org/abs/2611.41277
- **Submitted:** 2026-11-30
- **Authors:** Anbang Wang, Jiahao Lu, Yongsen Mao, Hongli Xu, Weilong Yan, Chunyu Zou, Siyu Hong, Zhiyuan Zhang, Jingwei Huang, Yuan Liu
- **Qualifying affiliation(s):** Tencent — Anbang Wang (joint w/ HKUST), Hongli Xu, Weilong Yan, Chunyu Zou, Siyu Hong, Zhiyuan Zhang, Jingwei Huang
- **Categories:** cs.CV
- **Open release:** demo — project page with demo video at https://aawangas.github.io/ref-renderer/ (no code/weights release stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper addresses "code world models," where a coding agent or 3D program builds a scene and a camera explores it, and asks how to keep object appearance consistent once exploration reveals regions outside the opening frame. It proposes Ref-Renderer, which separates scene structure (a continuous geometry flow) from a cached bank of appearance assets anchored to that geometry. On 266 real video clips, the authors report it matches a dense per-frame appearance canvas in reference fidelity while using 38x fewer appearance tokens.

**Purpose (≤3 sentences):** Existing renderers for these "video worlds" guide layout and camera motion with geometric proxies (depth maps, 3D boxes, coarse meshes) and assume the opening frame plus a text prompt fully specify appearance. The authors state this assumption breaks when exploration uncovers new objects not visible in the first frame, and when coarse geometry or text cannot distinguish multiple instances of the same category. Ref-Renderer targets this appearance-consistency gap in code-driven video world generation.

**Breakthrough (≤3 sentences):** The authors report that attaching each appearance asset to its proxy via a single-frame anchor, then mapping it into the renderer's native 3D positional encoding through standard joint self-attention, avoids warping reference images onto a per-frame canvas — a prior approach they say ties encoding to one trajectory and grows token count with clip length. Because appearance tokens are decoupled from clip length in their design, assets can be edited modularly and token count adjusted at inference. The authors report accurate camera control from coarse geometry alone, with no explicit camera parameters needed.

**Tools & method (≤3 sentences):** The method combines time-varying structural proxies into a continuous geometry flow and pairs it with a separate cached bank of appearance assets, evaluated on 266 real video clips spanning categories such as pottery, clocks, vases, and lamps. Metrics reported include reference fidelity (e.g., a "Ref-DINO-Tracked" score) and token-count comparisons against a dense per-frame canvas baseline.

**Limitation (≤3 sentences):** The authors' own Appendix D lists two limitations: detail attenuation at reduced asset level-of-detail (downsampling cached asset latents trades fine texture/color saturation for shorter sequences — their Ref-DINO-Tracked score drops from 0.759 at 100% to 0.731 at 50% and 0.736 at 25%), and implicit camera control from sparse geometry flows, where trajectory accuracy is less precise than explicit camera-controlled or dense-depth conditioning when proxies are sparse or camera motion is rapid.

---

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

---
## Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction
- **arXiv:** 2611.40544 · https://arxiv.org/abs/2611.40544
- **Submitted:** 2026-11-30
- **Authors:** Longjun Luo, Weilong Yan, Hongbin Xu, Gang Xu, Liangqiong Qu, Yongyong Chen, Ming Li
- **Qualifying affiliation(s):** ByteDance Inc. — Hongbin Xu, Gang Xu, Liangqiong Qu (also list Guangming Laboratory and University of Hong Kong)
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies "intent-driven viewpoint authoring": given a monocular recording and a filming instruction, an agent must choose a camera trajectory and synthesize a new view of the same event using a 4D world model. The authors' agent grounds each stage of the instruction to dynamic targets tracked through the recording, selects compositions via visual inspection, and reviews the compiled trajectory before synthesis. They also introduce a 160-video benchmark, 4D-FilmIntent, to evaluate this task.

**Purpose (≤3 sentences):** The authors note that 4D world models can already synthesize new views of an event along a specified camera path, but that choosing that path from a filming instruction requires judging what the viewer should see and when, which prior view-synthesis work does not address. They state that keeping a named person visible does not by itself establish that the requested action is readable at the right moment, so errors must be traced to specific subjects, regions, and time intervals.

**Breakthrough (≤3 sentences):** The authors report that their agent "fulfills filming intent much better than the evaluated baselines while keeping video quality competitive," per their own stated experiments. The method's novelty, as described, is linking each instruction stage to dynamic targets, using a geometric reviewer to project targets through the camera path and locate where framing breaks between key moments, then issuing bounded corrections before re-synthesis.

**Tools & method (≤3 sentences):** The pipeline consists of an agent that grounds instruction stages to dynamic targets, a compiler that connects selected views into a continuous camera sequence, and a geometric reviewer/correction loop. Evaluation uses the authors' new 4D-FilmIntent benchmark (160 videos, each with an explicit filming-intent task), scored on task fulfillment and synthesized video quality.

**Limitation (≤3 sentences):** The paper does not contain a dedicated limitations section. (Observed, not stated) The method depends on an underlying 4D view-synthesis/world-model backbone to render new views from a monocular recording, and the paper does not separately quantify how errors in that underlying renderer or in dynamic-target tracking affect final output quality.

---

---
## DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training
- **arXiv:** 2611.39651 · https://arxiv.org/abs/2611.39651
- **Submitted:** 2026-11-29
- **Authors:** Yitian Liu, Yuhao Wu, Weijie Shen, Zhixuan Liang, Congsheng Xu, Haotian Liang, Wenjie Xu, Sheng Zhang, Zhongshan Liu, Yinan Mao, Lei Xu, Xinping Guan, Ru Ying, Ran Zheng, Xiaokang Yang, Wenbo Ding, Yao Mu
- **Qualifying affiliation(s):** Baidu AI Cloud — Wenjie Xu, Sheng Zhang, Zhongshan Liu, Yinan Mao, Ran Zheng; FLAG: generic "borderline" lead on the original screen resolved to a confirmed Baidu affiliation, not borderline
- **Categories:** cs.RO
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents DFM-WAM, a 2.3B-parameter discrete world-action model for robot manipulation that pairs a 1.7B discrete flow-matching video expert with a 0.6B action expert, trained jointly. The authors report 95.35% success on LIBERO without embodied pretraining, and that embodied pretraining on a 557.9M-window corpus raises 50-task RoboTwin 2.0 success to 91.92%/91.02% (Full setting) and matches 5B-8B continuous world-action models while outperforming pi-0.5 on real-world ALOHA trials (82.7% vs. 75.3% average cumulative stage success rate). Online RL with their derived importance-sampling ratios further raises LIBERO success to 99.7%.

**Purpose (≤3 sentences):** The authors state that prior World-Action Models (WAMs) use training-time future-visual supervision to learn action-relevant dynamics for robot manipulation, but rely on continuous formulations for both video backbone and action head, even as discrete video generators are "rapidly advancing" — a gap DFM-WAM is built to close with a fully discrete formulation.

**Breakthrough (≤3 sentences):** The authors report three findings they attribute to their design: (1) a generic discrete video prior transfers directly to control (95.35% on LIBERO with no embodied pretraining); (2) formulating multi-step discrete flow-matching inference on a "proposal-augmented path" yields exact importance-sampling ratios via what they call "metric-kernel cancellation," enabling online RL that raises LIBERO success to 99.7% and RoboTwin eight-task success from 83.25% to 92.97%; and (3) combining dense visual-change-consistency rewards with sparse task rewards lets a single PPO objective jointly optimize both video and action experts without explicit future-frame generation, reaching 93.75% on RoboTwin.

**Tools & method (≤3 sentences):** The model combines a 1.7B discrete flow-matching video expert and a 0.6B action expert trained with a shared cross-entropy loss, evaluated on LIBERO, RoboTwin 2.0 (50-task and 8-task subsets), and real-world ALOHA bimanual hardware. The authors acknowledge the Baidu AI Cloud Baige Team and the Baidu AIHC platform for training acceleration and low-latency inference used in the work.

**Limitation (≤3 sentences):** The paper does not contain a dedicated limitations section. (Observed, not stated) The authors' strongest comparative numbers are on simulated benchmarks (LIBERO, RoboTwin); only one real-world comparison against pi-0.5 on ALOHA is reported, and the paper does not discuss failure modes or generalization beyond the tested task sets.

Near-misses dropped from this batch are listed below; a verification pass (arXiv abstract page + HTML author/affiliation block) was completed for all 15 candidates in this batch before inclusion.

---
## Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models
- **arXiv:** 2611.38657 · https://arxiv.org/abs/2611.38657
- **Submitted:** 2026-11-28
- **Authors:** Yuhao Yan, Honghua Dong, Guo An, Zijing Wu, Qi Tian
- **Qualifying affiliation(s):** Huawei — Honghua Dong, Guo An, Qi Tian. FLAG: borderline (Huawei is not on the main tracked list; comparable top-tier lab). Note: first author Yuhao Yan (Zhejiang University) did the work during an internship at Huawei.
- **Categories:** cs.AI
- **Open release:** code (github.com/yuhaoyan04/scaling-to-adapt)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies whether a frozen, pretrained visual world model can adapt to unseen deployment dynamics purely from a small set of observed transitions given as context ("amortized in-context adaptation"), extending the LeWM latent world model with a transition encoder and cross-attention.

**Purpose (≤3 sentences):** Visual world models can mispredict action outcomes when deployment dynamics differ from training in ways not visible from the current observation; the authors investigate how more predictive pretraining changes a frozen model's ability to use in-context transitions to adapt to such changes.

**Breakthrough (≤3 sentences):** In their MechanismGrid environment, the authors report that unseen-dynamics-pair prediction accuracy rises from 31.6% (no context) to 69.3% (with 256 context transitions) under frozen weights, and that the accuracy gain attributable to context grows with pretraining compute (34.5 points in MechanismGrid, 75.7 points in KeyDoor, from the smallest to largest compute budget tested), following an approximate power-law fit.

**Tools & method (≤3 sentences):** The authors pretrain across environments with varied dynamics (MechanismGrid, KeyDoor, plus Continuous2D/PointMass/Reacher for separate transfer studies) and test compositional transfer by training on atomic mechanisms and evaluating on unseen combinations; downstream control uses cross-entropy-method planning with a learned goal-distance head, compared against a privileged-decoding oracle.

**Limitation (≤3 sentences):** The authors state their compute-scaling evidence is confined to controlled discrete environments, and they observe "compositional overfitting," where more training can raise held-out latent prediction error despite a positive context benefit. They also report that lower prediction loss does not reliably translate into higher navigation success — in one environment the success gain from context peaked and then fell at the largest compute budget tested.

---

---
## GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars
- **arXiv:** 2611.38753 · https://arxiv.org/abs/2611.38753
- **Submitted:** 2026-11-28
- **Authors:** Shuling Zhao, Andrew Hung, Boyao Zhou, Dan Xu
- **Qualifying affiliation(s):** Ant Group — Shuling Zhao (dual-affiliated with HKUST), Boyao Zhou. FLAG: borderline (Ant Group is not on the main tracked list; comparable top-tier lab).
- **Categories:** cs.CV
- **Open release:** code (github.com/ShaelynZ/gaublend); project page (shaelynz.github.io/gaublend_project)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** GauBlend reconstructs an animatable 3D Gaussian head avatar from a single image, using a one-step diffusion model paired with a dynamic "Gaussian blending basis" that produces expression-dependent appearance such as wrinkles and shadows in a single inference step.

**Purpose (≤3 sentences):** The authors state that existing one-shot feed-forward avatar methods are fast but render stiff, expression-independent appearance because they don't model expression-dependent detail, while methods that do model such detail tend to be slow.

**Breakthrough (≤3 sentences):** The authors report 114.47 FPS animation speed versus 18.86–59.50 FPS for three compared baselines (Portrait4D-v2, GAGAvatar, FlexAvatar), and the best self-reenactment reconstruction scores in their comparison table on HDTF (PSNR 23.70, LPIPS 0.1816, CSIM 0.9557).

**Tools & method (≤3 sentences):** A canonical-avatar diffusion model predicts a 3D Gaussian avatar at each denoising step and is supervised by rendering animated 2D video frames; a dynamic blending basis is linearly combined with a FLAME expression code and decoded by a lightweight MLP into expression-dependent colors and opacities. Training used VFHQ, NeRSemble-v2, and Ava-256 on an NVIDIA H20 GPU; animation speed was measured on an NVIDIA RTX 3090.

**Limitation (≤3 sentences):** On cross-identity reenactment, the authors report slightly worse AED/APD scores than some baselines despite the best CSIM, which they attribute partly to head-tracking accuracy limits.

---

---
## Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation
- **arXiv:** 2611.38678 · https://arxiv.org/abs/2611.38678
- **Submitted:** 2026-11-28
- **Authors:** Jingyang Ou, Ziheng Chen, Hongzhou Zhu, Liangyu Yuan, Yicheng Ji, Wenbo Su, Bo Zheng, Chongxuan Li
- **Qualifying affiliation(s):** Alibaba Group — Ziheng Chen, Wenbo Su, Bo Zheng (per the author-affiliation superscripts on the paper's first page). Jingyang Ou's contribution was done during an internship at Alibaba Group.
- **Categories:** cs.CV (cross-list cs.AI, cs.LG)
- **Open release:** none found (a GitHub link to "Infinite-Forcing" elsewhere in the paper is a citation to a different, prior work, not this paper's own code)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes Causal Self Forcing (CSF), a distillation method for few-step autoregressive/interactive video world models, built on Wan2.2-5B, which the authors report outperforms matched distillation baselines that use either bidirectional or causal teachers.

**Purpose (≤3 sentences):** Standard Distribution Matching Distillation scores a causal, few-step student against a bidirectional teacher, which the authors say is architecturally mismatched with the student; using a causal teacher instead has previously produced weaker students, a gap commonly attributed to the causal teacher's own sampling errors.

**Breakthrough (≤3 sentences):** The authors show that in DMD the teacher only scores (never generates) student rollouts, and that sampling errors can be mitigated by having the teacher score under a heavily noised history context; CSF raises the WBench overall score from 72.8 (standard Self-Forcing practice) to 75.7, with the largest gains on consistency (81.7 vs. 78.1) and physics compliance (58.6 vs. 54.8). On the 60-second SANA-WM benchmark it attains the highest VBench score among all compared methods, including the larger HY-WorldPlay (8B) and LingBot-World-Fast (14B) models.

**Tools & method (≤3 sentences):** CSF lets a Diffusion-Forcing teacher score on-policy student rollouts under a noised context; training used the SolarWM-5B dataset on H800 GPUs, and evaluation used WBench (navigation split) and the SANA-WM benchmark with VBench, camera-control error, and PSNR/SSIM/LPIPS metrics, plus a 10-participant human preference study.

**Limitation (≤3 sentences):** The authors state the student's quality remains bounded by the teacher's quality, that performance varies substantially with the teacher's pretraining steps, and that a teacher trained on lower-quality (e.g. model-generated) data yields a clearly worse student. They also report CSF still trails one baseline (HY-WorldPlay) on "revisit consistency," attributed to that baseline's explicit memory mechanism, which CSF lacks.

---

---
## Bootstrap Once, Then Update Conservatively: Simplifying State-based Online 3D Reconstruction
- **arXiv:** 2611.39108 · https://arxiv.org/abs/2611.39108
- **Submitted:** 2026-11-28
- **Authors:** Lei Zhou, Haoyu Wu, Akshat Dave, Dimitris Samaras
- **Qualifying affiliation(s):** Amazon — Haoyu Wu
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes BootCon, a simple fixed-weight memory-update rule for state-based online 3D reconstruction models, and shows it matches or exceeds the reported gains of more complex adaptive update methods (TTT3R, FILT3R) on six benchmarks without any retraining.

**Purpose (≤3 sentences):** The authors ask how much of the improvement that adaptive memory-update methods report actually comes from their adaptive modulation itself, as opposed to simply lowering the average update weight applied each frame.

**Breakthrough (≤3 sentences):** The authors report that setting a single constant update weight matched to an adaptive method's average weight recovers 94%–124% of that method's improvement over a vanilla backbone, and that a context-ratio heuristic (training context length ÷ inference length) gives comparable gains, e.g. a 71% reduction in TUM absolute trajectory error relative to vanilla CUT3R and a 43% reduction in Bonn scale-aligned Abs Rel relative to vanilla ZipMap.

**Tools & method (≤3 sentences):** BootCon applies the first memory update in full to initialize scene memory, then every later update with one small constant weight; it is tested, with no retraining, on the CUT3R (scene-token) and streaming ZipMap backbones across the TUM, ScanNet, Bonn, KITTI, 7-Scenes, and NRGBD benchmarks.

**Limitation (≤3 sentences):** The authors state the method is "not claimed to be optimal" and that the context-ratio heuristic is "a useful starting point, not a universal optimum," since the best coefficient depends on backbone, dataset, and task. They also report that global accuracy gains can coexist with worse local motion: CUT3R-based BootCon worsens RPE-R on TUM and ScanNet.

---

---
## BFA-WAM: Bridging Future Motion and Robot Action Generation
- **arXiv:** 2611.38496 · https://arxiv.org/abs/2611.38496
- **Submitted:** 2026-11-28
- **Authors:** Fengyuan Liu, Fu Rong, Shaoyu Chen, Hui Sun, Qian Zhang, Lefei Zhang
- **Qualifying affiliation(s):** Horizon Robotics — Shaoyu Chen, Hui Sun, Qian Zhang. FLAG: borderline (Horizon Robotics is not on the main tracked list; comparable top-tier robotics lab).
- **Categories:** cs.CV, cs.RO
- **Open release:** demo (project page bfa-wam.github.io, qualitative video results); code listed on that page as "coming soon"
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes BFA-WAM, a world action model for robot manipulation that fuses current RGB observations with predicted future optical flow via action-query attention, and reuses world-model features as layer-wise modulation shared across action-generation layers.

**Purpose (≤3 sentences):** The authors argue that existing world action models supervise motion only indirectly through appearance-oriented future-frame prediction, and that token-wise attention alone does not explicitly turn predicted world information into shared modulation of action-layer updates.

**Breakthrough (≤3 sentences):** The authors report 99.0% average success on LIBERO (highest in their comparison table), 93.5% average on RoboTwin 2.0's 50 bimanual tasks, and 81.1% overall on the seven-distribution-shift LIBERO-Plus benchmark, versus 73.6% for a "Faster-WAM" baseline and 49.5% for a "Fast-WAM" baseline. Ablations show removing their one-step flow-reconstruction loss drops LIBERO-Plus performance to 69.6%.

**Tools & method (≤3 sentences):** An RGB-flow fusion module lets action queries attend to current RGB and future-flow features, which are supervised with offline RAFT optical flow; a world-conditioned-modulation module turns RGB/flow summaries into layer-wise shifts, scales, and gates for the action-generation layers. Training used 8 NVIDIA H20 GPUs for LIBERO and 64 H20 GPUs for RoboTwin in bfloat16, with inference latency measured on a single H20.

**Limitation (≤3 sentences):** The authors note the full model's inference latency (524.9 ms) is higher than their faster baseline's (299.3 ms for Fast-WAM), stating the design "prioritizes task success" over speed. The LIBERO-Plus distribution-shift results use policies trained only on the original LIBERO data, without additional distribution-shift training.

---

### Previously reported papers (still in window)
- RealMobility-117K: A Realistic Articulated Object Dataset via Aligning Video Motion with 3D Generation · Horizon Robotics / D-Robotics — Puxin Yan, Liu Liu, Sicheng Yu, Zhizhong Su (listed affiliations include D-Robotics and Horizon Robotics alongside Shenzhen Loop Area Institute and HKU); FLAG: borderline — Horizon Robotics / D-Robotics · 2026-11-30 · RealMobility is a training-free framework for producing articulated 3D objects with both correct motion structure and realistic appearance, using a video generator to depict how object parts move and a pixel-aligned 3D generator to reconstruct keyframes as sparse voxels before decoding textured mesh · https://arxiv.org/abs/2611.41540
- Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking · Amazon FAR (Frontier AI & Robotics) — Rocky Duan, Carmelo Sferrazza (and affiliated co-authors per the author block) · 2026-11-30 · Holosoma-Tracker is a whole-body motion tracker that converts human motion into commands for the Unitree G1 humanoid, trained only on public motion data (about 850 hours from five datasets) and released with code, checkpoints, and an evaluation protocol. · https://arxiv.org/abs/2611.40248
- GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation · DeepRoute.AI — Tianyu Liu, Jiayi Xu, Wei Wu, Maosheng Ye, Tongyi Cao (listed affiliation: DeepRoute.AI); FLAG: borderline — DeepRoute.AI · 2026-11-30 · GenOne replaces separate per-camera video representations used in driving world models with a single compact, unified global scene-token representation. · https://arxiv.org/abs/2611.41524
- DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes · DeepRoute — Maosheng Ye, Tongyi Cao (listed jointly with The Hong Kong University of Science and Technology in the author block); FLAG: borderline — DeepRoute (autonomous-driving startup, not on the illustrative list and standing relative to it is unclear) · 2026-11-30 · DriveRender is a geometry-grounded generative rendering framework for novel-view synthesis of driving scenes, conditioning a video diffusion model on point-cloud projections rather than denoising from scratch. · https://arxiv.org/abs/2611.40556
- ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video · NVIDIA (Autonomous System & Physical AI Research Group, ASPIRE) — Yuxiao Chen, Wenhao Ding, Yan Wang, Wenjie Luo, Boris Ivanovic, Marco Pavone, Ran Tian · 2026-11-29 · ATLAS is an agentic system that adapts one human video demonstration plus one text prompt into humanoid loco-manipulation behavior, splitting the motion into navigation and interaction phases and aligning interactions with target objects via affordances and scene geometry. · https://arxiv.org/abs/2611.39194
- MultiControl: A Geometry-Aware Multi-Agent Egocentric Video World Model with 3D Full-Body Pose Control · NVIDIA — Umar Iqbal (affiliation block lists University of Bonn, Lamarr Institute, and NVIDIA) · 2026-11-28 · The paper introduces MultiControl, described by the authors as the first multi-agent egocentric video world model with 3D full-body pose control. · https://arxiv.org/abs/2611.38893
- TESLA: Native 4D Gaussian Splatting Generation with Temporally Structured Latents · Kuaishou Technology (Beijing) — Kanle Shi, Shenkun Xu; remaining authors are School of Software, Tsinghua University · 2026-11-27 · TESLA is a feedforward method for generating native 4D Gaussian Splatting (4DGS) representations, rather than synthesizing multi-view videos and lifting them to 4D. · https://arxiv.org/abs/2611.37387
- Rattan: Growing Meshes with Structured Discrete Flows · Tencent Hunyuan — Haohan Weng, Junliang Ye, Zibo Zhao, Zhuo Chen · 2026-11-27 · Rattan is a unified continuous-time Markov chain framework that generates unstructured meshes from scratch through progressive discrete structural transitions, avoiding the artificial ordering of autoregressive serialization or the specialized autoencoders of latent diffusion. · https://arxiv.org/abs/2611.36991
- MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory · VAST — listed alongside Beihang University / University of Hong Kong for a subset of authors (Zehuan Huang, Yuzhen Wang, Yang-Tian Sun group); Yan-Pei Cao (VAST co-founder) is a co-author but has no affiliation line extractable from the HTML. FLAG: borderline — VAST · 2026-11-27 · MemoRenderer is a generative world renderer for code-driven world models (where coding agents/engines control world evolution and a video model synthesizes appearance) that adds geometry-aligned visual memory. · https://arxiv.org/abs/2611.37359
- InstanceRecon: Instance-Decomposed Scene Reconstruction from Sparse Views · Huawei Technologies (Computing Systems Lab, Switzerland) — Jozef Hladký; other authors are TU Munich. FLAG: borderline — Huawei · 2026-11-27 · InstanceRecon reconstructs indoor 3D scenes from sparse posed RGB images as a set of individually complete, editable, high-fidelity objects rather than independently reconstructed-then-composed objects. · https://arxiv.org/abs/2611.37891
- MaLiang: Painting Playable Game Worlds from Numbers · Tencent — footnote states work was "done during internships at Tencent, supervised by Yeying Jin"; HTML affiliation line also lists Tencent among the group's institutions · 2026-11-26 · Presents MaLiang, a playable video generation system that conditions a video diffusion transformer directly on a per-pixel integer map ("Numerical Canvas") representing scene, characters, body parts, and attack effects, instead of on rendered proxy footage. · https://arxiv.org/abs/2611.35782
- LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction · Alibaba — "Alibaba ATH" is listed as one of four numbered institutions (NJU, Alibaba ATH, CASIA, HKUST) in the HTML affiliation block; exact per-author mapping could not be recovered from the extracted text · 2026-11-26 · Introduces LongWM-Bench, a 300-task benchmark with target rollout durations of 60-180 seconds that evaluates whether interactive world models remain reliable during extended use, via two task suites covering sustained control and revisit memory. · https://arxiv.org/abs/2611.36088
- HandQuery: Dense Vertex Queries for Multi-View 4D Hand Reconstruction · Google — Zhengyang Shen (listed "Affiliation: Google" in the HTML author block); remaining co-authors are HKUST(GZ) · 2026-11-26 · Presents HandQuery, a dense 4D hand reconstruction framework for synchronized, calibrated multi-view video that fuses views via a spatial/temporal/geometry-aware cross-view encoder, then predicts dense MANO-vertex-level 2D landmarks with visibility and uncertainty. · https://arxiv.org/abs/2611.36369
- FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning · Tencent — Zhiyang Guo and Alan Zhao listed as "Affiliation: Tencent" in the HTML author block (one other author appears affiliated with a University of California campus) · 2026-11-26 · Presents FiatLux, an interactive video relighting system built around "Lightgram," a pixel-aligned video of approximate direct-lighting responses rendered with a standardized material on a screen-space proxy, used to drive both real-time shader previews and generative conditioning. · https://arxiv.org/abs/2611.35735
- Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models · Google / Google DeepMind — affiliation block lists "Google / Google DeepMind" for the author group (exact per-author mapping not recoverable from the HTML text, but the affiliation is explicitly present) · 2026-11-26 · Introduces MatNWM, a navigation world model whose feed-forward layers nest four granularities, trained alongside an identically trained monolithic baseline to probe whether planning (ranking candidate plans) needs the same sampling capacity as realistic video generation. · https://arxiv.org/abs/2611.36153
- EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory · Alibaba AMAP (affiliation 2 of 3, mapped to a subset of the 19 authors); other affiliations are NJU and CASIA · 2026-11-26 · EmbodiedExploreGym is a configurable 3D interactive environment, built on UnrealZoo (Unreal-Engine-based), that gives multimodal LLMs first-person observations and a unified tool interface handling spatial computation and path execution so evaluation can focus on task planning. · https://arxiv.org/abs/2611.36464
- BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving · FLAG: borderline — Robert Bosch GmbH ("Bosch XC World Model Team" in the HTML header; Bosch is not on the named qualifying-company list but is a major industrial/automotive R&D lab) · 2026-11-26 · Presents BoschDreams-7V, a controllable seven-camera surround-view video world model for autonomous driving that decouples an explicit 3D traffic simulator from a causal Diffusion Transformer that renders photorealistic sensor video. · https://arxiv.org/abs/2611.36334
- Apollo World: Building Driveable Worlds at Scale · Baidu — "World Model Team" (whole author group credited to Baidu in the HTML header) · 2026-11-26 · Introduces Apollo World, an agentic multimodal world model for autonomous driving that models traffic participants as interacting AI-driven agents while a separate generative module produces matching multi-view camera and LiDAR observations in causal order. · https://arxiv.org/abs/2611.36445
- AnyCam: Anything Can Represent Camera for Video Generation · Adobe Research — Zhixin Shu (co-authors: Weijie Lyu and Ming-Hsuan Yang, UC Merced; Yuntian Ke, University of Pennsylvania) · 2026-11-25T18:59:59Z · AnyCam is a camera-controlled video generation method that represents the target camera trajectory with a reconstructed 3D anchor object rendered along that trajectory, rather than conditioning directly on camera parameters or explicit scene geometry. · https://arxiv.org/abs/2611.34944
- Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation · NVIDIA — Shuai Yang, Wei Huang, Luozhou Wang, Song Han, Yukang Chen (Song Han also lists MIT; Shaoteng Liu lists CUHK) · 2026-11-25T18:54:03Z · The paper presents Agentic LongLive, an asynchronous memory system for real-time autoregressive video generators that keeps persistent text/image state for people, objects, and scenes across long generations. · https://arxiv.org/abs/2611.34907
- WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion · Tencent Hunyuan — all authors are listed under joint affiliation with Beijing Jiaotong University and Tencent Hunyuan in the paper's author block · 2026-11-25T17:58:06Z · WorldExpand builds complete 3D worlds from a single panorama by generating a sparse set of complementary, high-resolution panoramas instead of a dense sequential video. · https://arxiv.org/abs/2611.34810
- Neural Rendering Compiler: Generative Video Models as Programmable Renderers · Tencent (listed as one of three institutional affiliations — Peking University, University of Chinese Academy of Sciences, Tencent — in the paper's affiliation block; the arXiv HTML rendering did not preserve which individual authors map to which numbered affiliation, so exact author-to-Tencent mapping could not be confirmed, only that Tencent is a genuine listed affiliation for the author group) · 2026-11-25T16:44:16Z · The paper introduces the Neural Rendering Compiler (NeurCo), which probes frozen video generation models to learn which semantic requirements each model can reliably satisfy, then compiles a model-agnostic user intent (objects, constraints, events, cameras) into model-specific execution strategies. · https://arxiv.org/abs/2611.34680
- ProxyGenBench: Benchmarking Proxy-Guided Video Generation · Tencent — Xiaotong Zhao, Ran Zhang, Shuai Li, Haotian Fan, Haobin Zhong, Yanni Zhang, Songlian Li, Ning Zhang, Xun Gao, Alan Zhao (affiliation #4 in the paper's institution list) · 2026-11-25T14:31:23Z · ProxyGenBench is a benchmark for proxy-guided video generation, where structural proxies such as animated 3D blockouts guide a video generator's layout, motion, camera behavior, and event order. · https://arxiv.org/abs/2611.34457
- Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model · Horizon Robotics — Xia Chen, Liu Liu, Tingyang Xiao, Zhizhong Su (also Zanyi Wang, UC San Diego/Horizon Robotics); FLAG: borderline (Horizon Robotics is a Chinese autonomous-driving/robotics chip and AI company; comparability to the core qualified-company list is a judgment call) · 2026-11-25T14:19:27Z · The paper presents Dianjing, which adapts a strong pretrained video foundation model (MiniMax H3, 33B parameters) into an action-conditioned world model for robotics with minimal added training. · https://arxiv.org/abs/2611.34435
- PostMesh: Self-Rewarded Preference Post-Training for Flow-Based Artist Mesh Generation · Amazon — Gihyun Kwon (note: the paper's author-notes footnote states "Work done outside Amazon," so this may not represent Amazon-sponsored research; included per the listed affiliation but flagged for this caveat) · 2026-11-25T13:05:42Z · PostMesh is presented as the first post-training method for diffusion/flow-based artist mesh generators, which are much faster than autoregressive mesh generators but previously produced lower artist-quality output. · https://arxiv.org/abs/2611.34319
- Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models · Huawei Technologies Ltd. (listed among three affiliations — Tongji University, Huawei Technologies Ltd., Zhejiang University — exact per-author mapping not resolved in the HTML render); FLAG: borderline (Huawei's comparability to the core qualified-company list is a judgment call per the tracker's borderline-company guidance) · 2026-11-25T12:41:56Z · The paper introduces RehearsalWorld, an editable robot world model built on "3D Interaction Rehearsal": a pretrained 3D point-flow motion prior is refined to preserve scene stability, object structure, and grasp attachments, then projected into geometric conditioning for a fine-tuned video generator · https://arxiv.org/abs/2611.34288
- LiveRelight: Sub-Second Global Illumination Editing for Gaussian Interiors · Google DeepMind — Dor Verbin (other authors: University of Copenhagen) · 2026-11-25T11:51:37Z · LiveRelight is a hybrid relighting method for 3D-Gaussian-splatting reconstructions of indoor scenes that supports sub-second edits to direct and indirect illumination, including changes to emission and surface reflectance, without re-running per-edit optimization. · https://arxiv.org/abs/2611.34226
- DeltaRAE: Derivative Tokenization for Long Video Generation · Google — Mingzhuo Yu, Di Jiang; Google DeepMind — Shengcao Cao, Yong Cheng, Lijun Yu (Chengzhi Mao: Rutgers University) · 2026-11-25T07:00:59Z · DeltaRAE is a causal video "representation autoencoder" that fully encodes periodic anchor frames and represents all other frames with only a handful of tokens each via derivative ("delta") tokenization, leaning on a frozen pretrained image encoder. · https://arxiv.org/abs/2611.33886
- VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors · NVIDIA — all authors · 2026-11-25T01:00:43Z · VivaWorld generates long, geometry- and view-consistent videos from a single input image with accurate camera control, aimed at long-horizon world exploration. · https://arxiv.org/abs/2611.33591
- Counterfactual Debugging the World Model Transfer Gap · Google — Michael Dennis, listed as "Affiliation: Google DeepMind" in the HTML author block (co-authors Mingxuan Li and Kai-Zhan Lee appear to share a Columbia University email domain; Elias Bareinboim is listed as Columbia University) · 2026-11-25 · Introduces "counterfactual debugging," a method for attributing a learned world model's sim-to-real transfer gap to the specific time steps whose transition or reward prediction errors are causally responsible for a real-world performance drop. · https://arxiv.org/abs/2611.35226
- DreamTour: Layout Steering for Training-Free World Exploration · Amazon — Srikumar Sastry, Allen Tu (paper states the work was completed during an internship at Amazon) · 2026-11-24T20:05:52Z · DreamTour is a training-free method that turns a single image into a long, camera-controllable video "tour" of the implied 3D scene. · https://arxiv.org/abs/2611.33378
- RFW-W: Scaling Physical Asset Universes for Generative Embodied Simulation · Alibaba — Alibaba Group (one of six listed affiliations, alongside Tsinghua, NTU, Peking University, Nanjing University, HKUST; per-author mapping not shown in the extracted HTML) · 2026-11-24 · The paper presents RFW-W, a unified 3D asset platform spanning rigid, articulated, and deformable objects for embodied simulation, reporting roughly one million asset records across the three types. · https://arxiv.org/abs/2611.33013
- PointX: Multi-View Consistent Intrinsics by Querying Surface Points · Adobe — Adobe Research (paper lists Adobe Research and University of Oxford as the two affiliations; a footnote notes one author's work was done during an Adobe Research internship) · 2026-11-24 · Per-pixel intrinsic-decomposition methods (albedo, roughness, metallicity, normals, irradiance) give the same 3D surface point different answers in different views. · https://arxiv.org/abs/2611.33157
- PhysMend: Verification-Guided Program Refinement for Physics-Aware Video Generation · Amazon — one author (paper's own footnote: "work done during the internship at Amazon"; affiliations listed are Stony Brook University, Amazon, Northeastern University, with no exact per-author mapping shown in the extracted HTML) · 2026-11-24 · PhysMend is a training-free framework that makes generated videos better follow physical laws by representing a target event as an editable "physical program," then verifying and repairing that program against a simulated rollout and the depth video conditioning the generator — not against the gener · https://arxiv.org/abs/2611.32821
- MAGPIE: Agentic Multi-Reference Image Generation via Executable Scene Construction · Kuaishou — KlingAI Research (3 of 18 authors) · 2026-11-24 · MAGPIE represents an intended multi-reference image composition as a simplified, executable 3D scene built from a Blender program. · https://arxiv.org/abs/2611.32462
- HiGS: A Hierarchical Architecture for Fast Differentiable 3D Gaussian Splatting · NVIDIA (all four authors) · 2026-11-24 · Standard 3D Gaussian Splatting (3DGS) partitions, rasterizes, and schedules work by screen tile, so the densest tiles set the frame time for the whole image. · https://arxiv.org/abs/2611.31918
- DraftKV: Protecting Persistent Worlds through Hierarchical Streaming Retrieval · NVIDIA Research (affiliation listed in the author block; the HTML render does not cleanly map it to one specific name among Yu Li/Jun Lin/Enze Xie, but NVIDIA Research is explicitly listed as one of the paper's institutions) · 2026-11-24 · Interactive video world models that respond to actions and camera movement tend to lose spatial and appearance consistency when a user revisits earlier locations. · https://arxiv.org/abs/2611.31944
- COHERE4D: Training-Free Dense Surface Alignment for Coherent Metric 4D Human-Scene Reconstruction · FLAG: borderline — Xiang An, MiniMax (other authors are Beijing Institute of Technology / BIGAI academics) · 2026-11-24 · Human-mesh-recovery models produce metric-scale body meshes but no scene grounding, while scene-reconstruction models give globally consistent geometry/camera motion without reliable metric scale. · https://arxiv.org/abs/2611.32482
- A Mesh to Remember: Persistent Appearance for Interactive Video Worlds · NVIDIA — Alex Trevithick, Katarína Tóthová, Liyuan Zhu, Shengyu Huang, Shalini De Mello, Laura Leal-Taixé (6 of 10 authors; Jaesik Park is Seoul National University, Haithem Turki is Stanford, Joonghyuk Shin's contribution was done during an NVIDIA internship) · 2026-11-24 · M2R ("A Mesh to Remember") is a few-step, causal video renderer for interactive video-world models, which otherwise tend to lose visual consistency over long user interactions. · https://arxiv.org/abs/2611.32445
- WildAnySplat: Feed-Forward 3D Gaussian Splatting in the Wild · Huawei Noah's Ark Lab — all six authors. FLAG: borderline (Huawei — not on the core list; kept per instructions) · 2026-11-23 · WildAnySplat is a feed-forward 3D Gaussian Splatting method for novel-view synthesis from photos captured in uncontrolled, "in the wild" settings. · https://arxiv.org/abs/2611.31023
- Lyris: Layout-Guided Long Video Generation with Persistent 3D Memory · NVIDIA — Haithem Turki (paper's affiliation block also lists University of Pennsylvania for other authors; a footnote notes work partly done during an NVIDIA internship) · 2026-11-23 · Lyris generates long, camera-controlled video walkthroughs from a single photo by pairing a persistent point-cloud memory of already-observed/generated regions with a 3D layout — one labeled 3D box per object — authored by a vision-language model for areas not yet seen. · https://arxiv.org/abs/2611.31239
- Head Anything: Correspondence-Guided Joint Generation of 3D Heads from Few Images · Huawei Noah's Ark Lab — Richard Shaw, Eduardo Pérez-Pellitero (also Technical University of Munich for other authors). FLAG: borderline (Huawei — not on the core list; kept per instructions) · 2026-11-23 · Head Anything jointly generates detailed 3D head meshes from several images of the same person showing different expressions and viewpoints, rather than processing each photo independently. · https://arxiv.org/abs/2611.31143
- CineAct: Interaction-State Agents for Playable, Branching Film Generation · Tencent — listed in the paper's affiliation block for the author group containing Hanxin Zhu (also Hong Kong Polytechnic University, Xiamen University Malaysia, USTC in that group); exact per-author superscript mapping was not recoverable from the rendered HTML, but Tencent is explicitly one of the stated institutions for this paper's authors · 2026-11-23 · CineAct is a state-first agentic framework for playable, branching film generation, where language-model agents handle narrative/state reasoning while frozen pretrained image and video generators act purely as renderers. · https://arxiv.org/abs/2611.30613
- CaLA: Causal Latent Adjustment for World Models under Adaptive Policies · Microsoft Research (Robert Ness); King AI Labs, Microsoft Gaming (Sofiane Ennadir, Oleg Smirnov) · 2026-11-23 · The authors study how adaptive game-balancing policies — using Match-3 difficulty adjustment as the testbed — create confounding in world-model rollouts, since a player's latent skill affects both the difficulty they are assigned and whether they churn. · https://arxiv.org/abs/2611.31431
- Analyzing and Improving FlowMap Distillation of Autoregressive Video Models · Roblox — Guande He, Xun Huang (per paper's affiliation block; a footnote also notes the lead author's work was partly done during a Roblox internship) · 2026-11-23 · The paper analyzes why standalone FlowMap distillation underperforms for autoregressive (AR) video generation and proposes two guidance methods, anti-drifting guidance and motion-aware guidance, to fix it. · https://arxiv.org/abs/2611.31164
- 3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets · Tencent Hunyuan — listed in the paper's affiliation block for the author groups containing Huanyao Zhang / Jinhang Liu / Tianqi Xiao / Jinhao Zhang / Tianyi Bai / Zhixiong Zeng and Penghao Zhao / Yuanbo Peng / Key Zhang / Wentao Zhang (alongside Institute of Automation, Chinese Academy of Sciences); per-author superscript mapping was not recoverable from rendered HTML but Tencent Hunyuan is explicitly a stated institution for this paper · 2026-11-23 · The paper introduces DivDynBench, a benchmark for rigging and motion generation across six morphology categories requiring multi-phase part coordination and explicit timing/angle/repetition/trajectory constraints, and proposes an Agentic Motion Framework for diverse 3D assets. · https://arxiv.org/abs/2611.30013
- GravHMR: Coupling SLAM and Human Mesh Recovery in a Shared Gravity Frame · Tencent D-Live — Hanglei Jin (dual-affiliated with Tsinghua SIGS), Chenglu Sun, Yuchao Wang · 2026-11-22 · The paper addresses recovering globally consistent 3D human motion from monocular video captured by a moving camera, where SLAM and human mesh recovery (HMR) are usually run independently and can disagree on orientation and scale. · https://arxiv.org/abs/2611.29614
- SANA-Robot: Efficient World Action Model with Hybrid Memory · NVIDIA — listed among the paper's affiliations (NVIDIA, UCSD, THU, MIT, HKU, Inco AI); per-author mapping not shown in the HTML text · 2026-11-21 · The paper presents SANA-Robot, a 4.5B-parameter "world action model" that combines action generation with video-model world knowledge, aimed at real-time edge deployment and long-term memory, two things the authors say existing models lack. · https://arxiv.org/abs/2611.28943
- RecallWorld: Episodic Memory for Persistent Embodied Video World Models · Amazon — listed first among affiliations; acknowledgements state the work was completed during an internship at Amazon · 2026-11-21 · The paper argues that video world models can generate plausible new views but often fail to keep a place's geometry and appearance consistent when an embodied agent returns to it. · https://arxiv.org/abs/2611.28666
- Zing-1.0: A Playable World System Built on Controllable Rendering · SeedLeap.ai (Zing Team); FLAG: borderline — not on the tracked company list and its scale/standing could not be independently verified from the paper · 2026-11-20 · Zing-1.0 is presented as a "Playable World System built on Controllable Rendering," where an executable engine (WorldKit) resolves player actions and produces a proxy video from updated world state, and a streaming video model (adapted from MiniMax-H3) renders the player's actual view from that prox · https://arxiv.org/abs/2611.27336
- Where Structure Enters a World Model: From Predictive Fit to Physical Rollout · Oracle — Parijat Dube; FLAG: borderline — Oracle is a major tech company but not typically associated with 3D/world-model/graphics research, so its standing in this specific domain is unclear · 2026-11-20 · This study examines how incorporating physical structure (conserved-quantity supervision, symmetry-aware representations, temporal consistency, learned structured dynamics) affects the accuracy and physical coherence of world models, using token-based models of planetary motion and JEPA-style visual · https://arxiv.org/abs/2611.27149
- ViewDreamer: A Robot World Model beyond Fixed Camera Setups · Meta AI — Jinhui Xiong, Egor Larionov, Shiyang Lu, Wei Ye (Ye Mao: work done at Meta, dual-affiliated with Imperial College London) · 2026-11-20 · ViewDreamer is a single robot world model that handles variable sets of synchronized cameras (one to four) by disentangling per-view generation from cross-view interaction, instead of generating each view separately or tiling views in a fixed layout. · https://arxiv.org/abs/2611.26981
- Two Actions from One State: Fork Futures Teach JEPA World Models to Compare · Meta AI — Qifan Wang · 2026-11-20 · The paper observes that JEPA world models are trained on logged transitions containing only one action per state, so under a local linear analysis the action's effect on outcomes is unidentifiable along directions the logging policy never varied. · https://arxiv.org/abs/2611.28350
- ReactDrive: Self-Reactive Driving World Model · Bosch Research North America / Bosch Center for Artificial Intelligence (BCAI) — Xiaoqi Wang, Cho-Ying Wu, Wenbin He, Liu Ren; FLAG: borderline — Bosch is not on the tracked list but is a large multinational with a dedicated AI research arm · 2026-11-20 · ReactDrive is a driving world model that jointly learns agent dynamics and visual generation through a shared agent-state representation, aiming to model how other traffic agents react to a specified ego action rather than only generating plausible-looking future video. · https://arxiv.org/abs/2611.27024
- Looking Right Is Not Being Right: Evaluating the Geometry of Agent-Built 3D Scenes · Amazon — Yen-Liang Lin, Meher Gitika Karumuri · 2026-11-20 · The paper introduces a scan-referenced evaluation for vision-language agents that reconstruct rooms from video as editable 3D scenes, scoring geometric accuracy (surface, depth, furniture placement) against laser scans of 30 real rooms on a 0–100 scale, rather than relying on render realism. · https://arxiv.org/abs/2611.26937
- Ego2Ego: Generative Visual Perspective Taking Across Collaborators · Toyota Research Institute — John Gideon, Anshul Gupta, Guy Rosman; FLAG: borderline (TRI is not on the tracked company list; kept as a comparable-standing corporate robotics/AI lab) · 2026-11-20 · Ego2Ego introduces generative visual perspective taking: given an ego person's egocentric video, a scene point cloud, and a collaborator's camera trajectory, it generates the continuous egocentric video from the collaborator's viewpoint. · https://arxiv.org/abs/2611.27459
- Beyond Visual Fidelity: Comparing Categorical and Continuous World Models · Microsoft — Sergio Valcarcel Macua, Katja Hofmann · 2026-11-20 · The paper compares categorical (next-token) and continuous (whole-frame/flow-matching) prediction schemes for learning the dynamics of visual world models, testing both in controlled 2D (Pixel Pac-Man) and 3D (maze) environments. · https://arxiv.org/abs/2611.27870
- Beyond Future Views: Exploring Future-State World Models for Vision-Language Navigation · Horizon Robotics — Yucheng Wang (Project Leader), Xihan Ma, Zhizhong Su; FLAG: borderline (Horizon Robotics is not on the tracked list; kept as a comparable-standing robotics/AI company) · 2026-11-20 · FS-Nav proposes a future-state world modeling framework for Vision-Language Navigation that represents the navigation-relevant future as goal-directed spatial states rather than predicted pixel/latent future views. · https://arxiv.org/abs/2611.27418
- VideoRNG: Relightable Neural Gaussians from Generative Video Models · NVIDIA — Bowen Xue, Saeed Hadadan, Fabrice Rousselle, Miloš Hašan. Ravi Ramamoorthi is also at University of California, San Diego; Zahra Montazeri is also at University of Manchester. · 2026-11-19 · VideoRNG generates complete, relightable 3D assets from a text prompt or single image, without prescribing a mesh or analytic material model, using a video generator (fine-tuned from a pretrained video-diffusion backbone) that produces a structured RGBA turntable sequence, followed by a feed-forward · https://arxiv.org/abs/2611.25338
- ViDecide: Teaching Video Diffusion Models to Reason and Plan Step by Step · Kuaishou — KlingAI Research (Yiming Gao, Pengfei Wan, Kun Gai). Remaining authors are at NTU S-Lab and CUHK. · 2026-11-19 · ViDecide is a decision-centric framework that trains video diffusion models to predict state transitions causally and decide when to stop, using a decision-focused training schedule instead of treating a generation as one fixed-length clip. · https://arxiv.org/abs/2611.26389
- Streaming-AAA: Streaming AAA Game Video Generation at High Resolution, High Frame Rate, and Low Latency · Tencent — Tencent AIPD (listed as the affiliation for the full author group on the paper). Note: "NVIDIA" in the lead's company-match is a false positive — it refers only to the NVIDIA A800 GPUs used as hardware, not an author affiliation. · 2026-11-19 · Streaming-AAA is a paradigm for controllable, infinite generation of AAA-quality game video, built on a redesigned VAE for efficient high-resolution decoding, diffusion-forcing pretraining with an extended temporal training horizon, and post-training distillation plus memory compression for inferenc · https://arxiv.org/abs/2611.26040
- SpecWM: Turning Verification into Refinement for Streaming World Models · Tencent (Xiaotong Zhao, Songlian Li, Toyota Li, Alan Zhao, Haobin Zhong; Jiaming Li also lists Tencent alongside Huazhong University of Science and Technology). Other authors are at HUST, Peking University, and HKUST. · 2026-11-19 · SpecWM (Speculative World Model) is a training-free inference framework for streaming world models that verifies draft chunks from a fast model against the target model's latent velocity field, then applies two thresholds to Accept, Refine, or Reject each draft. · https://arxiv.org/abs/2611.26211
- SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video · NVIDIA — Bowen Xue, Saeed Hadadan, Fabrice Rousselle, Ravi Ramamoorthi (also University of California, San Diego), Milos Hasan. Zahra Montazeri is at University of Manchester. · 2026-11-19 · SceneAnything is an automated system that reconstructs editable mesh scenes from real and generated video, coordinating agents, pretrained vision models, and graphics tools through an explicit reconstruction protocol; a scene-owner agent plans the environment and briefs author agents who write param · https://arxiv.org/abs/2611.25340
- Plan4D: Generative Plannable 4D Worlds · Alibaba — AMAP, Alibaba Group (all six authors, per the paper's author block) · 2026-11-19 · Plan4D is a generative plannable 4D world model that predicts future RGB video together with dense 4D geometry (depth, cameras, point clouds, scene flow) from an observed scene and text-specified actions. · https://arxiv.org/abs/2611.26516
- PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds · NVIDIA — Donglai Xiang. Remaining authors are at University of British Columbia, University of Toronto, Stanford University, and Yonsei University. · 2026-11-19 · PRIO is a pre-trained representation for interactive objects that, given static geometry, predicts an object-specific configuration space in a single forward pass, providing generalized coordinates for Lagrangian mechanics so physical laws and user actions govern motion. · https://arxiv.org/abs/2611.25500
- One Prior, Two Dynamics: Repurposing Video Diffusion Transformers for Self-Supervised Latent Action Learning · Tencent — listed as one of the affiliations for the first-five-author group (alongside Show Lab/NUS, A*STAR, and Stanford); the paper's HTML does not expose the superscript mapping from each name to its specific affiliation, but Tencent is explicitly one of the stated affiliations · 2026-11-19 · O²LaF ("one prior, two dynamics") repurposes a single pretrained video diffusion transformer to initialize both an inverse-dynamics model (a feed-forward transition encoder with learnable action queries) and a forward-dynamics model (a causal, action-conditioned video generator), training both end-t · https://arxiv.org/abs/2611.26617
- Latent Space Planning with Sequential Monte Carlo · Adobe Systems — Uttaran Bhattacharya · 2026-11-19 · The paper formulates latent-space planning with learned world models as optimization guided by Sequential Monte Carlo (SMC), moving a population of action sequences while a gradient-based optimizer updates the plan, and introduces a PDE-derived "cost-to-go" that uses the structure of the latent stat · https://arxiv.org/abs/2611.26706
- Coda-DaVinci: Reimagining Video Generation with Code2Video · Kuaishou — KlingAI Research (Qixun Wang, Yang Shi, Yushuo Guan, Zihao Wang, Yuanxing Zhang, Pengfei Wan); KlingAI Research is Kuaishou's generative-video research group. Remaining authors are at Nanjing University, Peking University, HKUST, University of Hong Kong, Tsinghua University. · 2026-11-19 · Code2Video uses agent-authored 3D proxies to guide video generation; this paper studies how proxy granularity, physics simulation, and prompting affect downstream quality via controlled experiments and blinded human evaluation, then introduces Coda-DaVinci, a task-adaptive agentic framework that sel · https://arxiv.org/abs/2611.26595
- WEVO: World Model-Enabled VLA Optimization for Whole-Body Loco-Manipulation · Amazon — listed in the paper's affiliation block alongside Stanford University and University of Texas at Austin; the HTML does not map individual authors to institutions, but a footnote confirms "work done during an internship at Amazon." · 2026-11-18 · WEVO is a teleoperation-free framework for post-training a whole-body humanoid VLA policy inside an action-conditioned video world model. · https://arxiv.org/abs/2611.25251
- Recursive Self-Improvement of Video Evaluators for Judging Temporal Quality (EVA-RSI) · Roblox — Yu Yuan (Roblox internship + Purdue), Ruizhou Ding (Roblox), Shaoheng Fang (Roblox internship + UT Austin), Zhuo Chen (Roblox) · 2026-11-18 · EVA-RSI is a multi-agent recursive self-improvement (RSI) framework for training video evaluators that judge the temporal quality (physics, smoothness, dynamics) of generated video. · https://arxiv.org/abs/2611.23890
- Infer3D: Inverse Generative Modeling Enables Robust 3D Reconstruction · Google DeepMind — Mark Hamilton (other authors: Harvard, MIT, Cambridge) · 2026-11-18 · Infer3D is an inverse generative modeling framework for monocular 3D reconstruction that recovers the latent variables of a generative model to best match a single input image, rather than using feedforward amortized inference. · https://arxiv.org/abs/2611.25061
- EyeDiT: Anatomy-Grounded Multi-Modal Eye Generation and Simulation · Meta Reality Labs — Zachary Willms, Kun Liu, Pushkar Anand, Ali Behrooz, Dmitri Model, Yatong An (corresponding author); other authors: University of Maryland, College Park · 2026-11-18 · EyeDiT is an anatomy-grounded, multi-modal 3D eye generation and simulation model trained on optical coherence tomography (OCT), labeled anatomy point clouds, and near-eye images, for synthesizing eye-tracking (ET) data for AR/VR. · https://arxiv.org/abs/2611.23670
- Efficient World-Model Planning via Physics-Guided Search Distillation (PGSD) · Xiaomi Corporation — Xiaoshuai Hao. **FLAG: borderline** — Xiaomi is not on the SKILL.md tracked-company list; kept per the "unsure, comparable-standing" rule since Xiaomi runs large in-house AI/robotics research comparable to other flagged companies (e.g. Huawei, Samsung). Other authors: Yanshan University, KAIST, Tsinghua University, Beijing Automotive Technology Center Co., Ltd. · 2026-11-18 · PGSD is a single-view world-model planning framework for autonomous driving that combines future-scene representations with execution feedback to repair trajectories that would otherwise violate road boundaries. · https://arxiv.org/abs/2611.24171
- Towards Data-Efficient, Real-Time World Models · Microsoft (Sarah Parisot — Microsoft, Cambridge, UK; the paper's acknowledgments state "This work was carried out at Microsoft"; Katja Hofmann, the arXiv submitter, is also Microsoft Research Cambridge) · 2026-11-17 · This paper targets real-time, data-efficient gameplay world models by replacing next-token prediction with a two-stage discrete-diffusion approach built on top of an existing autoregressive world model (citing Kanervisto et al., 2025). · https://arxiv.org/abs/2611.22497
- RFW-S: Everyday Deformable Objects with Independent Simulation Verification · Alibaba Group — Zenan Meng (confirmed via corresponding author email at @alibaba-inc.com, matched to the paper's listed "Alibaba Group" affiliation); other listed affiliations: Tsinghua University, Nanyang Technological University, Nanjing University, HKUST · 2026-11-17 · RFW-S is a large-scale dataset of 83,365 simulation-verified deformable-object assets spanning 485 everyday categories across five structural families (soft solids, cloth sheets, shells, garments, bags), built for robotic simulation. · https://arxiv.org/abs/2611.23056
- FastFrames: Video Generation at Interactive Latency · Apple — the paper's affiliation list names Apple and Cornell University, and a footnote states "This work was completed during Gene's internship at Apple"; the HTML extraction did not preserve which superscript ties each remaining author to which institution, so the full per-author mapping is unresolved beyond this. · 2026-11-17 · FastFrames is a family of fast autoregressive video diffusion models aimed at interactive latency for applications such as camera-conditioned and physics-conditioned video generation. · https://arxiv.org/abs/2611.23226
- FailureGen: Scalable Robot Failure Data Generation with World Models · NVIDIA (all three authors, per the paper's HTML author block) · 2026-11-17 · FailureGen generates synthetic robot failure videos with temporal event annotations by reusing action trajectories from previously recorded failures and transferring them into new, compatible contexts. · https://arxiv.org/abs/2611.22367
- FVScore: Specification-Driven Neuro-Symbolic Video Evaluation · Google Cloud AI Research — Long T. Le, Yiwen Song, Tomas Pfister, Yale Song · 2026-11-17 · FVScore is a neuro-symbolic framework for evaluating specification-driven video generation. · https://arxiv.org/abs/2611.22673
- Evolve in Panorama, Render in View: Panoramic World State Evolution for Video World Models · Kuaishou Technology (co-author(s); the HTML author block lists "Mohamed bin Zayed University of Artificial Intelligence" and "Kuaishou Technology" as the paper's two affiliations but does not map each name to a specific one) · 2026-11-17 · PanoEvo is a video world model that keeps content outside the camera's current view evolving by maintaining world state in the latent space of a panoramic video diffusion model, where every direction is represented at every time step. · https://arxiv.org/abs/2611.22733
- Decoding Without a Decoder: Direct Pixel Prediction from Diffusion Transformers · FLAG: borderline — Luma AI (Hansheng Chen and Xinchen Yan are listed with "Affiliation: Luma AI" in the HTML author block; other authors are listed with Stanford University / Caltech) · 2026-11-17 · Latent diffusion models normally need a separate decoder to turn denoised latents into pixels, adding complexity and inference cost. · https://arxiv.org/abs/2611.22287
- DOOM-GS: Dynamic Out-of-core Optimization for Massive Gaussian Splatting · Baidu Research — Jialin Zhu; other authors: University College London · 2026-11-17 · DOOM-GS is, per the authors, the first out-of-core optimization method designed specifically for massive-scale dynamic 3D Gaussian Splatting, handling scenes whose primitives exceed GPU memory. · https://arxiv.org/abs/2611.22805
- WinDEX: Metric 3D Hand Motion Reconstruction in the Wild for Dexterous Teleoperation and Policy Learning · FLAG: borderline — CyberOrigin (Xin You); other co-authors are at City University of Hong Kong · 2026-11-16 · Collecting large-scale, metrically accurate 3D hand-motion data in the wild is hard, limiting data for training dexterous robot hands. · https://arxiv.org/abs/2611.21143
- UNITE: Consolidating Embodied VLM Specialists via Shared-Anchor One-Bit Factorization · ACE Robotics, Shanghai — Tao Tao, Zhi Hou, Xiaogang Wang. FLAG: borderline — ACE Robotics (not on the explicit qualified-company list; standing unclear, kept per borderline rule). Other authors: Sichuan University, Nanyang Technological University, Sun Yat-sen University (Shenzhen). · 2026-11-16 · UNITE consolidates multiple fine-tuned vision-language-model (VLM) "specialists" — for visual grounding, spatial reasoning, navigation, and driving understanding — into a single compact mixture-of-experts model instead of deploying them separately or merging them into one conflict-prone dense model. · https://arxiv.org/abs/2611.20767
- Reference Forcing: Long Video Generation with Region-Guided Drift Correction · Adobe — Haitian Zheng (co-authors otherwise at University of Rochester) · 2026-11-16 · Long autoregressive video generators drift in subject/background appearance over time because they are distilled over short windows and KV-cache history can itself have drifted. · https://arxiv.org/abs/2611.21559
- MovieRoll: A Systematic Framework for Rolling Out Long-Form Videos · Tencent Hunyuan (one of three affiliations listed on the paper, alongside Peking University and HKUST; exact per-author mapping was not extractable from the HTML, but a footnote notes some authors' work was "done during an internship at Tencent Hunyuan," indicating Tencent Hunyuan staff co-authorship) · 2026-11-16 · Streaming video generators must sustain quality beyond their training horizon while managing growing self-generated history and KV-cache costs. · https://arxiv.org/abs/2611.21339
- FaceRiff: Data-Efficient Unified Text-to-3D Face Asset Synthesis via Geometric Conditioning · Electronic Arts (all five authors, per the paper's HTML author block: EA Vancouver, EA Montréal, EA Toronto) · 2026-11-16 · FaceRiff generates complete 3D face assets — mesh, albedo, and displacement — directly from text prompts in a shared UV space, by adapting a pretrained SDXL image diffusion backbone with task-specific LoRA adapters. · https://arxiv.org/abs/2611.21867
- DuoFlow: Towards Synchronized Speech and Motion Generation with Fine-Grained Control · Tencent — Di Kang, Linchao Bao (other co-authors at Tsinghua University) · 2026-11-16 · Existing joint speech-motion generation models only implicitly condition on transcript semantics or speech features, giving little explicit control over motion hierarchy, body parts, or vocal style. · https://arxiv.org/abs/2611.21530
- DreamFAR: Real-Time and Long-Horizon Interaction with Diverse Objects · Amazon FAR (the paper's HTML author block lists "Amazon FAR" alongside Cornell University, University of Maryland College Park, and University of Pennsylvania as the paper's affiliations, without a stated author-to-institution mapping) · 2026-11-16 · DreamFAR is a world model for robot manipulation whose dynamics model is trained from scratch on a large robot-native teleoperation dataset, with no internet-video pretraining. · https://arxiv.org/abs/2611.22001
- Conflict-Aware Multi-Teacher On-Policy Distillation in Aligned Action Spaces for Cross-Game Generalization · FLAG: borderline — LIGHTSPEED (Jing Yi, Haitao Li; likely Tencent's Lightspeed Studios, not independently confirmed beyond the paper's own "LIGHTSPEED" affiliation label); other co-authors at HKUST(GZ)/HKUST · 2026-11-16 · The authors target zero-shot cross-game generalization: consolidating several single-game vision-language-model (VLM) experts into one model that can control unseen games from raw pixels with no target-game training. · https://arxiv.org/abs/2611.21094
- BlockAlign: Preference Optimization for Trajectory-Distilled Video Generation · Alibaba Group — all eight authors (contact emails on alibaba-inc.com domain). · 2026-11-16 · BlockAlign is a preference-optimization framework for aligning few-step, "trajectory-distilled" video generators (e.g., Parallel Decoding Distillation and Parametric Trajectory Distillation models) without teacher fine-tuning or re-distillation. · https://arxiv.org/abs/2611.20351
- The Flip Test: Video World Models Fail to Learn the World State · Google DeepMind — Lijun Yu, Adams Wei Yu, Ang Cao, Baochen Sun, Ming-Hsuan Yang, Nan Hua, Yuan Hao, Ya Xu, Ed H. Chi, Xuezhi Wang, Yinxiao Liu (Mi Luo: UT Austin, work done as a Google DeepMind intern; Alex Dimakis: UC Berkeley) · 2026-11-15 · The authors introduce FlipTest, a counterfactual benchmark that probes whether video world models actually track physical world state rather than just drawing plausible pixels. · https://arxiv.org/abs/2611.19822
- WA-JEPA: Goal-Aware Predictive Feedback Action Refinement for a World-Action Model · Hikvision Research Institute — Wenming Tan, Kai Zhang, Haibo Lei; FLAG: borderline — Hikvision (not on explicit company list; other co-authors are Harbin Institute of Technology and Anhui Polytechnic University) · 2026-11-14 · WA-JEPA is a JEPA-based "world-action" model that generates robot action proposals and then iteratively refines them using the model's own latent predictions of future scenes, instead of searching over candidate action sequences. · https://arxiv.org/abs/2611.19183
- ResWAM: Learning What Changes, Not What Stays, for World-Action Models · FLAG: borderline — Cisco and IBM Research are listed among the paper's affiliations (alongside Michigan State University and University of Michigan); exact per-author mapping to Cisco/IBM was not clearly resolvable from the rendered HTML, but both corporate affiliations appear on the author block. · 2026-11-14 · The paper addresses world-action models (WAMs) — vision-language-action policies augmented with future prediction — which the authors argue waste capacity supervising mostly-static full future observations instead of task-relevant motion. · https://arxiv.org/abs/2611.19559
- Prepare Lighter and Faster for Open-Vocabulary Queries: A Query-Wise 3D Segmenter for Gaussian Splatting · Qualcomm (Qualcomm AI Research) — Khoi Nguyen; Nhat-Quynh Le-Pham (work done while at Qualcomm) · 2026-11-14 · The paper presents a training-free, query-driven framework for open-vocabulary 3D instance segmentation directly on pretrained 3D Gaussian Splatting scenes, avoiding the expensive preprocessing and per-scene training of prior methods. · https://arxiv.org/abs/2611.19429
- GameWM: Toward Next-Generation Video Games with Interaction-Centric World Models · Tencent (Lightspeed Studios) — all authors · 2026-11-14 · The authors propose GameWM, a design for next-generation video games that splits responsibilities between a lightweight "engine" that keeps exact rules/state/camera/world-layout and a generative video model ("VM") that renders the look of the world and the detail of player interactions. · https://arxiv.org/abs/2611.19247
- TelePhysica: Agentic Reconstruction of Physically Interactive Scenes · China Telecom — Institute of Artificial Intelligence (TeleAI), all authors (Shu and Zhan completed the work as TeleAI interns; Li is corresponding author); FLAG: borderline · 2026-11-13 · TelePhysica is a closed-loop, agentic pipeline that reconstructs a physically simulatable 3D scene from a single photo and uses the resulting physics rollouts to condition video diffusion models. · https://arxiv.org/abs/2611.18078
- SceneAgent: A Multi-Agent Framework for Portable Game Scene Generation · Tencent — Xingyi Li, Yiqin Zhu, Jingwen Ye, Yang Sun, Weidong Zhang (Jiahao Yang is affiliated with Fudan University) · 2026-11-13 · SceneAgent is a multi-agent framework for generating 3D game scenes that can be ported across different game-engine backends without rebuilding the generation pipeline from scratch. · https://arxiv.org/abs/2611.17821
- LongCat-Video-Avatar 1.6 Technical Report · Meituan — authorship credited directly to "Meituan LongCat Team" on the paper itself; FLAG: borderline — Meituan (not on the explicit company list; no arXiv HTML version exists to independently verify affiliations, so this relies on the author-field attribution rather than an HTML affiliation block) · 2026-11-13 · This is a technical report on LongCat-Video-Avatar 1.6, an audio-driven avatar video generation model that builds on the team's prior 1.5 version, aiming to improve lip-audio synchronization, natural head/body motion, and visual consistency over long generated sequences. · https://arxiv.org/abs/2611.18822
- Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agents · miHoYo (Honkai AI R&D Team) — all authors listed under this team affiliation · 2026-11-13 · Gamer is a generalist vision-language-action agent framework built by miHoYo's Honkai AI R&D Team for long-horizon, real-time play across both 2D interfaces and 3D open-world games, including miHoYo's own title Honkai: Star Rail (HSR). · https://arxiv.org/abs/2611.18397
- Découpage: Directorial Audio-Visual Control for Long Multi-Shot Video Generation · Ant Group (affiliation listed for the author group alongside HKUST and Zhejiang University; the HTML rendering lost the footnote markers linking individual names to institutions, so the specific Ant Group author(s) could not be individually confirmed); FLAG: borderline — Ant Group · 2026-11-13 · DECOUPAGE is a screenplay-driven framework for generating long, multi-shot, multi-character videos with synchronized but independently-timed audio and visual tracks, addressing cinematic effects like dialogue that bridges across cuts (J-/L-cuts) and deliberate silences. · https://arxiv.org/abs/2611.18866
- Split-and-scale Latent 3D Representations · Apple — all five authors; paper states all funding came from Apple · 2026-11-12 · Apple researchers propose "split-and-scale," a way to boost the effective capacity of latent 3D representations at inference time without retraining a larger tokenizer. · https://arxiv.org/abs/2611.16126
- Rethinking Actions: Continuity-Aware Priors for World-Model Planning · Alibaba Group — Qian Yang; (other authors are at Beijing University of Posts and Telecommunications; Bin Fang's affiliation is ambiguous in the HTML, with an Ant Group email domain visible — FLAG: borderline on that one author only, but Qian Yang/Alibaba alone satisfies the gate) · 2026-11-12 · The paper studies whether action proposals that better respect the temporal continuity of expert action sequences improve goal-directed planning with learned visual world models. · https://arxiv.org/abs/2611.16645
- PhysLoop: Harnessing LLMs' Physics Awareness for Self-Improving Video Generation Models · ByteDance Seed (listed among the paper's affiliations; exact per-author mapping not recoverable from the HTML, affiliation fields were blank — other listed affiliations: Peking University, UC Santa Barbara, MIT, Universität Hamburg, Hangzhou Normal University) · 2026-11-12 · PhysLoop is a harness in which an LLM agent writes a physics task/scene program that Unreal Engine (with Taichi/Genesis support) simulates, a verifier checks the simulated result, and a video model (Seedance 2.5 by default) renders appearance on top — building a training/repair pipeline for physical · https://arxiv.org/abs/2611.16748
- Neural Render Proxies for Interactive and Differentiable Lighting · Disney Research|Studios — Sergio Sancho, Alexander Rath, Marco Manzi, Pascal Chang, Amit H. Bermano, Markus Gross, Marios Papas (all list affiliation 2); FLAG: borderline (Disney not on the explicit qualifying list but is a comparable top-tier entertainment/graphics industry lab) · 2026-11-12 · The paper introduces a method for interactive, differentiable relighting of static scenes (fixed camera, fixed materials) by decoupling path sampling from emission computation. · https://arxiv.org/abs/2611.17185
- Back to Pixels: Lifting Latent Video Diffusion into Pixel Space · Roblox (listed affiliation block; other listed affiliations are UC Merced, UPenn, UT Austin) · 2026-11-12 · The paper presents PixVid, which adapts a pretrained latent video diffusion model (Wan2.1-14B) to generate video directly in pixel space instead of a compressed VAE latent space. · https://arxiv.org/abs/2611.17336
- VibePrevisBench: Evaluating Agentic Coding for 4D Scene Generation in Blender · Kuaishou (Kling AI) — paper lists "Kling AI" as one of five author affiliations, with Yuzhe Chen's work explicitly "conducted during the author's internship at Kling AI." FLAG: borderline — the HTML extraction could not cleanly map every author to a numbered affiliation (no visible superscripts), so the full author↔institution mapping beyond Yuzhe Chen's internship footnote is inferred, not directly confirmed from the text. · 2026-11-11 · The paper introduces VibePrevisBench, a 242-task benchmark that asks coding agents to turn a text/photo/video brief into an executable 4D scene in Blender and render a proxy ("previs") video. · https://arxiv.org/abs/2611.15789
- Topology-Aware 4D Gaussian Splatting for Egocentric Videos · Google — Federico Tombari (listed as Technical University of Munich; Google) · 2026-11-11 · The paper introduces TopoEgo, a benchmark of egocentric video clips with topology-changing object interactions (cutting, assembly, opening, closing), and Topo-4DGS, a 4D Gaussian Splatting method built to handle those topology changes. · https://arxiv.org/abs/2611.16012
- MatrixSplat: Matrix-Parallel and Feature-Scalable 3D Gaussian Splatting Rendering on GPUs · Snap Inc. — Jian Wang. FLAG: borderline (Snap is not on the illustrative list but is a comparable industry research lab; other co-authors are from UT Arlington, UT Dallas, University of Georgia, and Argonne National Laboratory) · 2026-11-11 · MatrixSplat re-engineers 3D Gaussian Splatting (3DGS) rendering to better use GPU Tensor Cores, replacing the standard sequential depth-sorted alpha-compositing with an order-independent weighted accumulation expressible as matrix operations. · https://arxiv.org/abs/2611.15153
- RF3DGS: Reflection-Free 3D Gaussian Splatting with Self-Priors · Huawei Research — Chenyang Lei (other authors: Hong Kong University of Science and Technology); **FLAG: borderline** (Huawei is not on the core tracked list — per product-criteria.md, kept and flagged as a comparable top-tier lab) · 2026-11-10 · RF3DGS removes reflections from 3D Gaussian Splatting reconstructions by exploiting the fact that, across multiple views of the same 3D point, the darkest pixel is usually reflection-free. · https://arxiv.org/abs/2611.13772
- FlashMotion: Ultra-Fast Long-Term 3D Motion Generation · Tencent — Mingshuang Luo, Zijiao Zeng ("This work was conducted at Tencent IEG Motus Group") · 2026-11-10 · FlashMotion is a framework for generating long 3D human motion sequences — text-to-motion, music-to-dance, and speech-to-gesture — under a tight inference budget. · https://arxiv.org/abs/2611.13626
- Camera3R: Feed-Forward 3D Reconstruction from Heterogeneous Camera Models · Google — Yunwen Zhou, Erin Hong, Dongxu Zhao, Eric Turner, Federico Tombari (affiliation block lists "@google.com"; Ruxiao Duan and Alex Wong are dual-affiliated with Yale University) · 2026-11-10 · Camera3R is a low-rank adaptation (LoRA) framework that extends feed-forward 3D reconstruction networks pretrained on perspective images to other camera models (fisheye, panoramic) without full retraining. · https://arxiv.org/abs/2611.13453
- BirdDreams: Joint Perspective and BEV Video Generation for a Plausible, Reactive Driving World Model · NVIDIA — Jaewoo Seo, Laura Leal-Taixé (project page hosted at research.nvidia.com/labs/sil); Seungryong Kim is listed with KAIST · 2026-11-10 · BirdDreams is an autoregressive driving world model that generates a perspective (camera-view) video and a schematic bird's-eye-view (BEV) video jointly, so scene layout is part of the prediction rather than inferred implicitly. · https://arxiv.org/abs/2611.14815
- Spaghetti Splatting: Differentiating Curvilinear Dirac Masses via Convolution · Wayve Labs — Shrisudhan Govindarajan, Daniel Rebain, Andrea Tagliasacchi (FLAG: borderline — Wayve is a well-funded autonomous-driving AI company, not on the main tracked list) · 2026-11-09 · The paper introduces "Spaghetti Splatting," a method for learning curve-like (curvilinear) 3D primitives directly from images via differentiable volume rendering, extending the convolution-based formulation used in EWA splatting and 3D Gaussian Splatting to one-dimensional, infinitely-thin geometry. · https://arxiv.org/abs/2611.12716
- PhysOPSD: Code as Privilege for Physically Plausible Video Generation · Alibaba — Zilong Dong et al. (affiliation block lists "HKUST & Alibaba Token Hub" and "Alibaba Group"; footnote states the work was done at ATH@Alibaba Group) · 2026-11-09 · PhysOPSD is a framework for making video-generation models physically plausible by using executable simulation code as a "privileged" physical context during on-policy distillation, rather than relying on supervised fine-tuning or sparse physics-based RL rewards. · https://arxiv.org/abs/2611.12411
- HIST3R: Decomposing and Rectifying State Updates with History for Streaming 3D Reconstruction · NVIDIA — Yu-Chiang Frank Wang (listed as National Taiwan University and NVIDIA) · 2026-11-09 · HIST3R is a training-free framework for streaming 3D reconstruction that decomposes CUT3R-style recurrent state updates into a magnitude (how strongly a new observation is written into the scene state) and a direction (where the update moves the state), then rectifies the direction using locally con · https://arxiv.org/abs/2611.12011
- Budget-aware Correspondence-driven View Selection for Real-time 3D Perception of Mobile Robots · Amazon — Sanjeev J. Koppal (FLAG: borderline — footnote states a concurrent appointment as "Associate Professor at ECE-UF and a Scholar at Amazon Robotics," not a primary industry affiliation) · 2026-11-09 · The paper introduces BCVS, a pose-free, correspondence-driven view-selection algorithm that runs at over 22 FPS on CPU to filter redundant frames from image sequences for real-time 3D perception on mobile robots. · https://arxiv.org/abs/2611.11809
- From Game Generation to Game Playing: Fully Automated Ability Training for Vision-Language-Action Models · Roblox — Changran Liu, Qi Wu, Haomiao Jiang · 2026-11-08 · The paper presents a framework that uses an LLM-powered coding agent to automatically build game environments, tasks, and scripted expert players from natural-language skill descriptions, which then generate keyboard-and-mouse demonstrations without any human gameplay data. · https://arxiv.org/abs/2611.11136
- Tiresias: Towards Language-Conditioned World Models · Microsoft Research — Qi Dai · 2026-11-07 · The paper argues that language-conditioned world modeling is fragmented across domains with different action spaces, datasets, and evaluation protocols. · https://arxiv.org/abs/2611.10392
- Dynamics-Informed Action Learning for Goal-Conditioned Latent Planning · Tencent ARC Lab — Yiran Wang, Cheng Cheng, Ying Shan (Ying Shan is Tencent ARC Lab's well-known lead; author-to-footnote mapping was partly garbled in the HTML but the Tencent ARC Lab affiliation is clearly listed) · 2026-11-07 · The paper introduces Dynamics-Informed Action Learning (DIAL), a method for latent world models used in visual control planning. · https://arxiv.org/abs/2611.10660
- BlenderFORGE: Framework for Optimizing Reactive 3D-Graphics Editing Ability of MLLMs · SenseTime Research — Yichen Liu, Yuxin Guo, Jingcheng Ni, Lewei Lu, Zehuan Wu (FLAG: borderline — SenseTime is not on the primary company list but is a comparable top-tier industrial AI lab) · 2026-11-07 · BlenderFORGE is a training framework for open-weight multimodal LLM agents that edit 3D scenes in Blender by generating Blender Python (bpy) code. · https://arxiv.org/abs/2611.10768
- Video-Coder: Reinforcing Agentic Coding for Video Generation · Microsoft — Junan Hu (Microsoft Research); other co-authors are University of Central Florida, University of Würzburg, Tsinghua University, UNC-Chapel Hill, UW–Madison · 2026-11-06 · The authors introduce Video-Coder, a video-generation agent that writes and executes code to construct a dynamic 3D scene ("Draft Video") providing structure and motion signals to downstream video generators, rather than generating pixels directly. · https://arxiv.org/abs/2611.09894
- Left-Right-Consistent Iterative Stereo Matching via Cross-Injection · Meta — all four authors listed under Meta Reality Labs · 2026-11-06 · The paper proposes cross-injection (CI), a lightweight add-on for iterative refinement-based stereo-matching models that produces mutually consistent left- and right-view disparity maps from a single pass, rather than two independent passes that often disagree. · https://arxiv.org/abs/2611.09458
- PlayGen2: Learning Real-Time Playable Worlds with Explicit 3D State · Tencent — Junyou Li, Deheng Ye (Jihai Zhang's internship was at Tencent; other authors: Chinese University of Hong Kong, Wellington College, Nanyang Technological University) · 2026-11-05 · PlayGen2 is a real-time interactive world model that separates learned 3D state evolution from neural rendering, keeping a persistent world memory (a volumetric occupancy grid for static geometry plus identity-indexed 3D states for the player and other entities) and a separate neural renderer that t · https://arxiv.org/abs/2611.07867
- Householder Motion Embedding: Noise Modulation for Motion-Controllable Video Generation · Amazon — Hongdong Li (Amazon Scholar, part-time; his full-time appointment is at the Australian National University); other authors are at ANU and Vertex Lab Technology Limited. **FLAG: borderline** — the Amazon affiliation is a part-time "Amazon Scholar" appointment, not the author's primary institution. · 2026-11-05 · The paper proposes Householder Motion Embedding (HME), a training-free way to encode motion control into the initial noise of a video diffusion model using a sequence of Householder reflections that form an orthogonal transform on each spatial location's channel vector. · https://arxiv.org/abs/2611.07294
- EgoGeneralist: Unifying Egocentric Action-Video Tasks through Video-Native Modeling · Ant Group (Ant Digital Technologies) — among Yanlin Jin / Bowen Yang / Cheng Zhang / Yifan Yang (other affiliations: Monash University, Institute of Automation, Chinese Academy of Sciences); **FLAG: borderline** — Ant Group is a separate entity from Alibaba Group and is treated here as a comparable top-tier industry lab per the tracker's borderline rule, not as "Alibaba" itself · 2026-11-05 · EgoGeneralist adapts pretrained video generators to jointly handle action-conditioned egocentric video generation, 3D hand/body pose estimation, and joint action-video generation, using a "role-adaptive action renderer" that represents metric 3D motion as both a controllable signal and a recoverable · https://arxiv.org/abs/2611.08477
- Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB · NVIDIA — Francis Williams, Christopher Horvath, Rohan Sawhney, Mark Harris, Jonathan Swartz, Ken Museth (six of seven authors); Eftychios Sifakis is also affiliated with University of Wisconsin-Madison · 2026-11-05 · The paper extends NanoVDB, NVIDIA's GPU sparse-volume data structure, with dynamic topology operators (morphological dilation, grid merging, pruning, cross-resolution coarsening/refinement) that rebuild grids of hundreds of millions of voxels in milliseconds using bit-parallel algorithms, removing N · https://arxiv.org/abs/2611.08665
- Bri3D: Bridging the Object-Scene Gap in Single-Image 3D Generation via Scene-Anchor · Alibaba — one of Hongye Hou / Shuai Zhang / Hongjie Li at Taobao & Tmall Group of Alibaba (the paper lists Hong Kong University of Science and Technology (Guangzhou), Taobao & Tmall Group of Alibaba, and Hong Kong University of Science and Technology as the three affiliations but the author-to-affiliation mapping was lost in page extraction) · 2026-11-05 · Bri3D generates compositional 3D scenes from a single image by first predicting a color-coded scene scaffold of coarse object geometry and layout, extracting each object as a voxel "scene anchor," refining it into a pose-preserving support, and then using a frozen object generator to synthesize deta · https://arxiv.org/abs/2611.07961
- ReactWorld: Structuring Interaction Responses for Embodied Video Generation · Huawei Technologies Co., Ltd. — Hanwei Liu, Huijia Zhang, Hanzhang Wang, Linjie Hu, Bin Xiao, Xuan Zhou, Dong Zhang (remaining authors: Tongji University / Zhejiang University, per paper's author block) · 2026-11-04 · Embodied video world models can predict scene changes from robot actions, but the paper argues generated object responses may not match task intent or contact dynamics. · https://arxiv.org/abs/2611.06120
- RDT-3D: Resolution-Decoupled Training for High-Fidelity 3D Geometry Generation · JD.com, Beijing, China — all listed authors (single affiliation block for the whole author group) · 2026-11-04 · The paper targets high-fidelity 3D geometry generation, which needs both global structural coherence and fine surface detail. · https://arxiv.org/abs/2611.06141
- Motion-guided Contrastive Regularization For Latent World Models · Qualcomm AI Research — Qiqi Hou, Jisoo Jeong, Yinhao Zhu, Amir Said (Yiwen Chen and Huaizu Jiang are at Northeastern University; a footnote states the work was done during an internship at Qualcomm) · 2026-11-04 · The paper studies JEPA-style latent world models, which learn action-conditioned dynamics without reconstructing observations, and identifies a failure mode it calls "static collapse," where the encoder keeps episode-specific background content and drops manipulation-relevant state changes. · https://arxiv.org/abs/2611.06901
- Möbius: A Unified Motion-Language Model Bridging Understanding and Generation · Tencent Games Motus — Jinyi Wang (project lead), Ronghui Li, Yu Lu, Xinwei Jiang, Zijiao Zeng (corresponding author), and co-affiliation for Jiazhi Shu and Yubo Zhao (other co-authors are HKUST and MIT) · 2026-11-03 · Möbius is a unified motion-language model that understands, generates, and edits human motion within a single framework, rather than pairing a separate language model (for understanding) with a separate diffusion module (for generation). · https://arxiv.org/abs/2611.05279

Near-misses (on-topic candidates excluded, with reason):
- 2612.04244 · Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation · off-topic: video-to-script/narrative-understanding generation task, not 3D, world models, character animation, or game engines (ByteDance affiliation was confirmed, but the paper does not fit the tracked topics)
- 2612.04158 · Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models · on-topic (world models) but no qualifying industry co-author — paper's stated affiliations are Tsinghua University, Peking University, and Shenyuan Robotics (a small robotics company not comparable in standing to the tracked companies); the batch's "ByteDance" lead was a false positive, no ByteDance affiliation appears in the paper
- 2612.03708 · DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation · purely academic, no industry co-author — paper's stated affiliations are Peking University and Huaqiao University only
- 2612.02624 · Skip Now, Correct Later: Hindsight Integration for Step-Skipping Diffusion Caching · off-topic: general diffusion-sampling caching/acceleration technique for image and video models, no 3D/world-model/character-animation/game-engine framing (NVIDIA affiliation confirmed, topic gate fails)
- 2612.02450 · RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions · purely academic, no industry co-author (all 5 authors list MBZUAI only)
- 2612.02196 · FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation · off-topic: a robotics/autonomous-driving/embodied-agent scene-flow perception benchmark, no clear 3D-content or world-model framing (NVIDIA affiliation confirmed, topic gate fails)
- 2612.01998 · GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation · off-topic: a training-efficiency/systems method for streaming video-generation training, no 3D/world-model/character-animation/game-engine framing (Ant Group affiliation, topic gate fails)
- 2612.01869 · Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning · purely academic, no industry co-author (authors list TU Dortmund and the Lamarr Institute only; "ByteDance" keyword lead was a false positive)
- 2612.01678 · LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation · off-topic: a whole-body humanoid loco-manipulation dataset/benchmark (robotics manipulation + locomotion), no clear 3D-content or world-model framing — 3D Gaussian Splatting scenes are used only for visual-variety data augmentation, not the paper's contribution (a Baidu affiliation appears among the 16 authors but the topic gate fails)
- 2612.01465 · Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation · off-topic: a general test-time prompt-repair method for compositional instruction-following in text/image-to-video generation, no 3D/world-model/character-animation/game-engine framing (one author did an internship at KlingAI/Kuaishou, topic gate fails)
- 2612.00753 · Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views · purely academic (Oregon State University only, no industry co-author); the "NetEase" company lead was a false positive not found in the author affiliations.
- 2612.00552 · Linearize the World: A Linear-Quadratic Control Framework for World Models · purely academic (UC Berkeley, IEOR, only, no industry co-author); the "borderline" company lead was a false positive — no company affiliation appears in the paper.
- 2612.00289 · Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene · off-topic: a robot-manipulation demonstration-synthesis paper (single-image proxy scene + video-model rendering to generate robot training data); despite one co-author at Samsung Robotics eXperience, the paper's contribution is robot policy data generation, not a 3D reconstruction or world-model research contribution in itself.
- 2611.41540 · RealMobility-117K: A Realistic Articulated Object Dataset via Aligning Video Motion with 3D Generation · on-topic (3D asset generation) but all author affiliations (Shenzhen Loop Area Institute, University of Hong Kong, D-Robotics, Horizon Robotics, Tsinghua, Sun Yat-sen, HKUST(GZ)) are academic or autonomous-driving/robotics startups not on the tracked list or clearly comparable to it; generic "borderline" lead did not resolve to a qualifying company.
- 2611.41524 · GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation · affiliations are HKUST, Tsinghua, and DeepRoute.AI (an autonomous-driving startup, not a tracked or clearly comparable company); the "Alibaba" lead did not appear in the author/affiliation block (an "NVIDIA" mention in the text was a GPU-hardware reference, not an affiliation).
- 2611.41502 · SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning · off-topic: robotics manipulation data-scaling/sim-to-real benchmark paper with no clear 3D-generation, world-model, character-animation, or game-engine framing.
- 2611.41197 · GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References · off-topic: multi-person identity-preserving video generation benchmark, not framed as 3D, world models, character animation, or game engines.
- 2612.00084 · DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production · off-topic: agentic video-production pipeline for short dramas, not 3D/world-model/character-animation/game-engine content.
- 2611.40848 · ClayBench: Evaluating Text-to-Clay-to-Video Generation · purely academic (HKUST MMLab, Stanford University), no industry co-author; the "Kuaishou" lead did not appear in the author/affiliation block.
- 2611.40827 · KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control · off-topic: model-quantization/systems paper for diffusion models, not 3D/world-model/character-animation/game-engine content.
- 2611.40670 · SGG: Semantically Grounded Generation for Referring Video Object Segmentation · off-topic: referring video object segmentation, not 3D/world-model/character-animation/game-engine content.
- 2611.40556 · DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes · affiliations are HKUST and DeepRoute.AI (autonomous-driving startup, not a tracked or clearly comparable company); the "Alibaba" lead did not appear in the author/affiliation block.
- 2611.40248 · Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking · off-topic: humanoid-robot teleoperation/whole-body motion-tracking paper; despite a cs.GR category tag and a passing compatibility note about the world-model-based SuperMimic training recipe, the paper's core contribution is robot teleoperation control, not 3D/world-model/character-animation/game-engine research.
- 2611.39514 · ReACE: Revisiting Local Descriptors for Accelerated Coordinate Encoding · purely academic, no industry co-author (both authors at Bar-Ilan University); the "ByteDance" lead was a false positive — no such affiliation appears in the paper.
- 2611.38921 · Closed-form Action Projection for Constrained World Model Planning in Robotics · no verifiable qualifying industry affiliation: co-author Xiang Zhou is listed under "XYZ Embodied AI," which the paper does not identify as a real company (the only email domain shown, lamda.nju.edu.cn, points to a university), and all other authors are university-only (Istanbul Technical University, Nanyang Technological University, Singapore Management University); the "ByteDance" lead was a false positive.
- 2611.38492 · Multitask Adaptation of World Model with Capabilities Retention · purely academic, no industry co-author (Johns Hopkins University, Arizona State University); the "Google, Meta" lead was a false positive — neither appears in the paper's stated affiliations.
- 2611.38456 · Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects? · real Amazon co-authors (Kenan Deng, Daniel Blackburn, Linlin Lu, Junbang Liang, Yu Lou, Shan Yang) confirmed, but off-topic: a benchmark/evaluation paper for subject-fidelity metrics in subject-driven video generation, not 3D, world models, character animation, or game engines.
- 2611.38065 · Anisotropic Feature Caching for Training-Free Long Video Generation · purely academic, no industry co-author (CUHK, University of Limerick, Carnegie Mellon University); the "Tencent" lead was a false positive. Also off-topic: a general long-video-generation inference-acceleration technique, not 3D/world-model/animation/game-engine specific.
- 2611.38033 · Watch, Don't Glance: A Procedurally Generated Video Benchmark for Temporal Geometric and Physical Reasoning · real Google co-author confirmed (Aman Chadha, superscript-matched on the PDF title page), but off-topic: a benchmark evaluating vision-language models' temporal/physical/counterfactual video reasoning, not itself a 3D, world-model, character-animation, or game-engine method or system.
Verification: every listed paper was checked twice against arXiv (v1 date and title on the abstract page; affiliations read from the paper's HTML or PDF author block; topic confirmed from the abstract) before inclusion. 10 papers list an open release (weights, code or demo).

# Part B — Research → Product
Window: last 90 days (2026-09-04 to 2026-12-03). Qualifying products: 4 (2 new, 2 updated).

Daily light check (not the weekly full sweep): scope narrowed to ten primary surfaces — NVIDIA developer blog/GeForce news, Unreal Engine news/blog/forums, Unity blog/release notes, Roblox newsroom/devforum, Adobe blog, Tencent Hunyuan, ByteDance Volcano Engine/BytePlus/Seed, Alibaba Cloud Model Studio, Kuaishou Kling, PlayStation Blog — for items dated 2026-11-26 to 2026-12-03.

---
## Tencent Hy3D 3.6
- **Company:** Tencent
- **Status:** GA · **Released:** 2026-11-30 · **New**
- **Surface:** cloud API (Tencent Cloud TokenHub) + studio tools (Tencent Design Miora, LAP, WorkRally) + consumer app (Hunyuan 3D Creation Engine)
- **Primary source:** https://www.prnewswire.com/news-releases/tencent-launches-hy3d-3-6-to-advance-professional-3d-asset-generation-302952420.html
- **Underlying research:** no traceable paper (the release names no paper; the model's earlier generation is documented in "Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation," arXiv:2501.12202, but Tencent does not state this as 3.6's basis, so it is not recorded as the underlying paper)
- **Availability:** API via Tencent Cloud TokenHub (100 free trial credits for new users, no paid pricing stated); integrated into Tencent Design Miora, LAP (Tencent Games' asset platform) and WorkRally; the consumer Hunyuan 3D Creation Engine site offers 5 free generations/day; no open-weights statement for this version.

**What shipped (≤3 sentences):** Tencent released Hy3D 3.6 on November 30, 2026, a 3D-asset generation model upgrade aimed at professional workflows, adding higher-fidelity high-poly geometry with clearer component boundaries and physically-based-rendering (PBR) texture generation for skin, fabric, metal, wood and leather. It ships as an API on Tencent Cloud TokenHub and is built into three internal/partner tools: Miora, LAP, and WorkRally.
**What research it translates (≤3 sentences):** Tencent states the version involved changes to training data, a variational-autoencoder-plus-diffusion-transformer architecture, and post-training via supervised fine-tuning and direct preference optimization, but names no specific paper for this release; the Hy3D line's earlier generations are documented in arXiv:2501.12202 (Hunyuan3D 2.0) and a since-superseded 3.0 system card.
**Practical significance (≤3 sentences):** Tencent states that in blind evaluations with "hundreds" of professional 3D artists and modelers, Hy3D 3.6 "significantly outperformed comparable models" on geometry quality, texture quality and usability, and that the Hy3D family has passed 6.53 million community downloads. These are Tencent's own, unpublished-methodology results.
**Engineering details (≤3 sentences):** Delivered as a self-serve cloud API (TokenHub) with trial credits rather than a standalone desktop tool; embedded into Tencent's own creative/production pipelines (Miora, LAP, WorkRally) rather than released as an open model.
**Limitation / caveats (≤3 sentences):** The press release gives no comparison baselines, scores, or evaluation methodology for its performance claim, and states no paid pricing tier beyond the trial credits (observed, not stated: no benchmark numbers published).

---
## Roblox Studio — Next Generation Physics Solver
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta, opt-in) · **Released:** 2026-12-02 · **New**
- **Surface:** engine / studio tool (Roblox Studio)
- **Primary source:** https://devforum.roblox.com/t/studio-beta-next-generation-physics-solver-a-more-stable-foundation-for-physics/5012672
- **Underlying research:** no traceable paper
- **Availability:** Studio-only opt-in beta (File > Beta Features, then set Workspace.NextGenerationPhysicsSolver = Enabled); not usable in published/live games yet.

**What shipped (≤3 sentences):** Roblox's Physics Team shipped a Studio Beta of a ground-up replacement for its rigid-body physics solver, targeting stability problems in part stacks, high mass-ratio setups, long constraint chains, stiff systems, and aerodynamic mechanisms. Roblox states it works with the same parts, constraints, and APIs developers already use.
**What research it translates (≤3 sentences):** No traceable paper for this specific solver; Roblox's prior (different) solver work was described only in a 2020 engineering blog post on a Projected Gauss-Seidel / hybrid LDL-PGS method, not a formal publication, and that post is not cited here.
**Practical significance (≤3 sentences):** Roblox states the new solver addresses long-standing instability in complex vehicles, machinery and aerodynamic builds; creators can enable it per-place to compare behavior against the existing solver before any live-game rollout.
**Engineering details (≤3 sentences):** Enabled via a new Workspace.NextGenerationPhysicsSolver property after turning on the beta flag; Roblox states the new solver currently runs slower than the existing one pending performance work, and some mechanisms may need re-tuning.
**Limitation / caveats (≤3 sentences):** Roblox states this beta is "for Studio testing only," so publishing a place does not switch a live game to the new solver; an opt-in for live games is planned as a later, undated phase.

---
## Roblox AnimatedImage (2D animation system)
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta) · **Released:** 2026-12-02 · **Update**
- **Surface:** engine / studio tool (Roblox Studio)
- **Primary source:** https://devforum.roblox.com/t/early-access-program-build-2d-games-with-animatedimages/4960734
- **Underlying research:** no traceable paper
- **Availability:** Opt-in Studio Beta (File > Beta Features); still cannot publish live games using AnimatedImage.

**What shipped (≤3 sentences):** Update since 2026-10-29: Roblox closed the invitation-gated "AnimatedImages Early Access Program" and relaunched the feature as a self-serve, opt-in Studio Beta — a tier change from Announced-only to Public beta/preview (per https://devforum.roblox.com/t/studio-beta-animatedimage-bring-your-2d-animations-to-roblox/5012654, 2026-12-02). Creators can now import Aseprite files, GIFs, spritesheets or image series as a new AnimatedImage asset type and drive playback with a new AnimationPlayer instance and AnimationClipProvider API. Roblox states clip playback is not yet synced across clients and Creator Hub support is incomplete.
**What research it translates (≤3 sentences):** No traceable paper; this is an engine/tooling feature, not a published research result.
**Practical significance (≤3 sentences):** Any creator can now opt in without an application, versus the prior invite-only program; Roblox still blocks publishing live games with the feature during this beta, so the practical reach remains Studio-only.
**Engineering details (≤3 sentences):** New AnimatedImage asset type stores frames, clips and timing; played on an ImageLabel via AnimationPlayer; custom clips can be built at runtime with AnimationClipProvider.
**Limitation / caveats (≤3 sentences):** Roblox states known gaps include no full Creator Hub support, no clip preloading via ContentProvider:PreloadAsync(), and playback not synced across clients; live-game publishing remains blocked.

---
## Roblox Web Play (browser client)
- **Company:** Roblox
- **Status:** Public beta/preview (Public Beta, gradual global rollout) · **Released:** 2026-12-01 · **Update**
- **Surface:** app (browser-based client)
- **Primary source:** https://devforum.roblox.com/t/sharper-web-play-rendering-with-webgpu/4996719
- **Underlying research:** no traceable paper
- **Availability:** Chrome on macOS, Windows and Android, rolling out gradually to players globally over "a couple of months"; minimum device specs apply (e.g. ~5th-gen Intel Core i5 or Apple Silicon on desktop, mid-range Android phones); no minimum spec enforced for creators testing their own games.

**What shipped (≤3 sentences):** Update since 2026-11-20: Roblox moved Web Play from a creators-only Creator Beta (for testing one's own games) to a Public Beta that lets any player run published Roblox games directly in Chrome, per https://devforum.roblox.com/t/web-play-public-beta-now-rolling-out/5011667 (2026-12-01). Roblox states access is rolling out gradually and "not all players will have access immediately."
**What research it translates (≤3 sentences):** No traceable paper; this is a browser-rendering/engine-delivery change (prior step moved the renderer from WebGL to WebGPU on 2026-11-19).
**Practical significance (≤3 sentences):** Roblox states this expands Web Play from a creator-only testing surface to a route by which ordinary players can access Roblox games without installing the native client, subject to minimum device specs.
**Engineering details (≤3 sentences):** Requires Chrome; desktop needs roughly a 5th-gen Intel Core i5 (2015) or better, or any Apple Silicon Mac; Android needs a phone class around a Redmi A5/Galaxy A15 5G/Galaxy S10/Pixel 6 or better; devices below spec do not see the "Play in browser" button.
**Limitation / caveats (≤3 sentences):** Roblox states the public rollout is gradual (expected to take a couple of months) and is currently limited to Chrome on three OS families; no timeline given for other browsers.

### Announced only (not yet usable)
- Roblox Studio Terrain tools — Signed Distance Fields, Virtual Texturing, Projected Decals · Roblox · 2026-12-02 · https://devforum.roblox.com/t/create-expansive-immersive-worlds-signed-distance-fields-virtual-texturing-and-projected-decals/5012799 (application-gated Terrain Early Access Program; converted terrain cannot be published/Team-Create-shared; Roblox states full launch is targeted for next year)

Near-misses: NVIDIA GeForce Game Ready Driver (2026-12-01) added DLSS Super Resolution/4.5 to Path of Exile 2, Rayman Legends Retold and Assetto Corsa EVO — excluded as routine extra-game adoption of an already-tracked feature, not a new/updated product; similarly excluded: a minor UEFN NPC-dialogue latency tweak (forums.unrealengine.com, ~2026-11-30) and a Roblox "Avatar Joint Upgrade" Feb-18-2027 migration notice (existing feature becoming mandatory, not a new capability). Note: Roblox's Pixelated ResampleMode for meshes/decals/textures (devforum, released 2026-11-24) is not listed above because `product_seen.json` shows it was already captured by an earlier run (first_seen 2026-12-01) and is unchanged since.

Verification: every item above was checked against its own primary source (Tencent's PR Newswire release; the three Roblox devforum threads fetched directly) for release date, releasing organization, on-topic status, and status tier before inclusion; nothing was carried over from trade press without a primary-source link.
