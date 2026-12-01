## DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes
- **arXiv:** 2611.40556 · https://arxiv.org/abs/2611.40556
- **Submitted:** 2026-11-30
- **Authors:** Jiayi Xu, Zekai Gu, Yingshuang Zou, Jiahao Lu, Ziang Li, Tianyu Liu, Haiping Wang, Wei Wu, Sai-Kit Yeung, Maosheng Ye, Tongyi Cao, Yuan Liu
- **Qualifying affiliation(s):** DeepRoute — Maosheng Ye, Tongyi Cao (listed jointly with The Hong Kong University of Science and Technology in the author block); FLAG: borderline — DeepRoute (autonomous-driving startup, not on the illustrative list and standing relative to it is unclear)
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DriveRender is a geometry-grounded generative rendering framework for novel-view synthesis of driving scenes, conditioning a video diffusion model on point-cloud projections rather than denoising from scratch. It uses coverage-aware warping and a staged distillation pipeline to keep long autoregressive sequences temporally coherent.
**Purpose (≤3 sentences):** 3D Gaussian Splatting needs per-scene fitting and struggles under large viewpoint changes for driving scenes; video diffusion priors are an alternative but are expensive and drift when generated autoregressively.
**Breakthrough (≤3 sentences):** The authors report that conditioning on point-cloud projections lets the model achieve consistent novel-trajectory synthesis in only 1 to 4 denoising steps, far fewer than typical diffusion rendering.
**Tools & method (≤3 sentences):** The method combines geometry-conditioned video diffusion, coverage-aware warping, and staged distillation, evaluated on multiple driving datasets.
**Limitation (≤3 sentences):** The abstract does not state explicit limitations; no code or project page with released artifacts was found (observed, not stated).

## Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction
- **arXiv:** 2611.40544 · https://arxiv.org/abs/2611.40544
- **Submitted:** 2026-11-30
- **Authors:** Longjun Luo, Weilong Yan, Hongbin Xu, Gang Xu, Liangqiong Qu, Yongyong Chen, Ming Li
- **Qualifying affiliation(s):** ByteDance Inc. — Liangqiong Qu
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper tackles intent-driven viewpoint authoring: given a monocular video and a filming instruction, an agent produces a camera trajectory and a new rendered video of the same event. It grounds each stage of the instruction to dynamic targets tracked through the recording and uses a geometric reviewer to detect and correct framing breaks between key moments before synthesis.
**Purpose (≤3 sentences):** Existing video/camera-control systems lack a way to tie high-level filming intent to concrete, geometrically consistent camera choices across a dynamic recorded scene.
**Breakthrough (≤3 sentences):** The authors introduce 4D-FilmIntent, a 160-video benchmark with explicit filming-intent tasks, and report their method fulfills filming intent much better than evaluated baselines while keeping video quality competitive.
**Tools & method (≤3 sentences):** An agent grounds instruction stages to tracked 3D/4D targets, a geometric reviewer corrects camera controls between key moments, and a synthesis backend (referred to as "Meridian") renders the final video.
**Limitation (≤3 sentences):** The abstract does not detail specific failure modes or limitations; no code, weights, or demo release was found (observed, not stated).

## WoRld As a Program: Programmable Spatial Reasoning for Multimodal LLMs
- **arXiv:** 2611.40532 · https://arxiv.org/abs/2611.40532
- **Submitted:** 2026-11-30
- **Authors:** Wenbin Wang, Xianlong Liu, Liang Ding, Mengya Han, Han Hu, Yong Luo, Bo Du, Pan Zhou
- **Qualifying affiliation(s):** Alibaba Group — Liang Ding
- **Categories:** cs.CV
- **Open release:** none (project page states "Code Coming Soon": https://dreammr.github.io/WoRld-As-a-Program/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** WRAP (WoRld As a Program) turns ordinary video into an executable 3D scene state for multimodal LLMs by building candidate object point clouds and exposing them as "Grounded Variables" with persistent visual identifiers. The MLLM selects query-relevant variables and generates programs that operate on their geometry to answer spatial questions.
**Purpose (≤3 sentences):** The authors state that spatial reasoning in MLLMs "remains limited by implicit, geometrically unconstrained representations," motivating an explicit, programmable 3D scene representation.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art accuracy on ReVSI (up to 5.2% improvement) and up to 35.3% higher IoU than prior methods on EditRoom-DB.
**Tools & method (≤3 sentences):** The method builds object point clouds from video, represents them as persistent Grounded Variables, and has the MLLM write programs over this geometric state; evaluated on ReVSI and EditRoom-DB benchmarks.
**Limitation (≤3 sentences):** The abstract does not state explicit limitations; code is announced as "Coming Soon" on the project page, i.e. not yet released (observed, not stated).

## VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer
- **arXiv:** 2611.40463 · https://arxiv.org/abs/2611.40463
- **Submitted:** 2026-11-30
- **Authors:** Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao
- **Qualifying affiliation(s):** Tencent Video Solar System — Ran Zhang, Jinxu Xiang, Alan Zhao
- **Categories:** cs.CV, cs.AI, cs.GR
- **Open release:** none (project page: https://szy-young.github.io/vmedit — no code/weights/demo)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** VMEdit is a zero-shot video motion editing framework that changes human actions in a video according to a text instruction, without paired real-video training data or a cascaded pipeline. It trains on coarse visual proxies rendered from 3D motion pairs, bridges proxy and real-video domains with an auxiliary motion-guided video generation task, and uses a self-improving annotation agent combining MLLM visual reasoning with 3D kinematic analysis.
**Purpose (≤3 sentences):** Instruction-based video motion editing is hard because paired real-video editing data (same scene/appearance, different action) is scarce.
**Breakthrough (≤3 sentences):** The authors report substantially higher motion editing accuracy than existing methods on their new VMEBench benchmark, with competitive appearance preservation and unaffected motion elsewhere in the video.
**Tools & method (≤3 sentences):** Method combines 3D-motion-rendered visual proxies, an auxiliary motion-guided video generation objective, and a self-improving MLLM+3D-kinematics annotation agent; evaluated on the authors' new VMEBench.
**Limitation (≤3 sentences):** The abstract does not state explicit limitations; no code or weights release was found on the project page (observed, not stated).

## Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking
- **arXiv:** 2611.40248 · https://arxiv.org/abs/2611.40248
- **Submitted:** 2026-11-30
- **Authors:** Jinkun Cao, Shibo Zhao, Adam Setapen, Guanya Shi, Karen Liu, Pieter Abbeel, Rocky Duan, Carmelo Sferrazza
- **Qualifying affiliation(s):** Amazon FAR (Frontier AI & Robotics) — Rocky Duan, Carmelo Sferrazza (and affiliated co-authors per the author block)
- **Categories:** cs.RO, cs.AI, cs.GR, cs.LG
- **Open release:** code — https://github.com/amazon-far/holosoma (abstract also states checkpoints and an evaluation protocol are released)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Holosoma-Tracker is a whole-body motion tracker that converts human motion into commands for the Unitree G1 humanoid, trained only on public motion data (about 850 hours from five datasets) and released with code, checkpoints, and an evaluation protocol. It is compared against nine baselines under one fixed protocol, tested on the real robot under motion capture and in a teleoperation study.
**Purpose (≤3 sentences):** Whole-body motion trackers are a core tool for humanoid teleoperation and data collection, but the authors note a lack of open, reproducible, and standardly evaluated trackers.
**Breakthrough (≤3 sentences):** The authors report two variants — Holosoma-Local for high-throughput teleoperation and Holosoma-Global, which observes the robot's world pose and reduces root drift about tenfold with motion capture and fivefold with lidar-inertial odometry — and state the recipe works with PPO, off-policy FastSAC, and world-model-based SuperMimic.
**Tools & method (≤3 sentences):** Training uses ~850 hours of public motion data across five datasets; evaluation spans nine baseline trackers under one protocol plus real Unitree G1 hardware tests (motion capture and teleoperation).
**Limitation (≤3 sentences):** The abstract does not state explicit limitations beyond the comparisons described (observed, not stated: reliance on existing public motion datasets may limit motion diversity).

## DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training
- **arXiv:** 2611.39651 · https://arxiv.org/abs/2611.39651
- **Submitted:** 2026-11-29
- **Authors:** Yitian Liu, Yuhao Wu, Weijie Shen, Zhixuan Liang, Congsheng Xu, Haotian Liang, Wenjie Xu, Sheng Zhang, Zhongshan Liu, Yinan Mao, Lei Xu, Xinping Guan, Ru Ying, Ran Zheng, Xiaokang Yang, Wenbo Ding, Yao Mu
- **Qualifying affiliation(s):** Baidu AI Cloud — Wenjie Xu, Sheng Zhang, Zhongshan Liu, Yinan Mao, Ran Zheng
- **Categories:** cs.RO
- **Open release:** none found (GitHub links in the paper point to the third-party AgiBot-World dataset used as a baseline, not to the authors' own code)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DFM-WAM is a 2.3B-parameter World-Action Model pairing a 1.7B discrete flow matching video expert with a 0.6B action expert, trained jointly with cross-entropy loss, spanning pretraining through post-training. The authors derive exact path-level importance sampling ratios for multi-step discrete denoising to enable online reinforcement learning on top of the model.
**Purpose (≤3 sentences):** The paper investigates whether generic discrete video (world-model) priors can transfer to robot action generation and how to post-train such discrete-flow-matching world-action models with RL.
**Breakthrough (≤3 sentences):** The authors report 95.35% on LIBERO without embodied pretraining, 91.47%/54.74% on RoboTwin 2.0 (Full/Clean-to-Random) with embodied pretraining, and that their derived importance-sampling-based online RL raises LIBERO to 99.7% and RoboTwin eight-task success from 83.25% to 92.97%, reaching 93.75% when combining dense visual-change rewards with sparse task rewards in one PPO objective.
**Tools & method (≤3 sentences):** Method combines a discrete flow matching video expert and an action expert trained jointly, with exact path-level importance sampling for multi-step discrete denoising during online RL; evaluated on LIBERO and the 50-task/8-task RoboTwin 2.0 benchmarks.
**Limitation (≤3 sentences):** The abstract does not state explicit limitations (observed, not stated).

## ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video
- **arXiv:** 2611.39194 · https://arxiv.org/abs/2611.39194
- **Submitted:** 2026-11-29
- **Authors:** Junli Ren, Kaixiang Yao, Junfeng Long, Tao Huang, Huayi Wang, Yuxiao Chen, Wenhao Ding, Yan Wang, Wenjie Luo, Boris Ivanovic, Ping Luo, Masayoshi Tomizuka, Pieter Abbeel, Marco Pavone, Yuxin Chen, Ran Tian
- **Qualifying affiliation(s):** NVIDIA (Autonomous System & Physical AI Research Group, ASPIRE) — Yuxiao Chen, Wenhao Ding, Yan Wang, Wenjie Luo, Boris Ivanovic, Marco Pavone, Ran Tian
- **Categories:** cs.RO, cs.AI, cs.LG
- **Open release:** none (project page https://atlas-humanoid.github.io has a paper link and a YouTube video, but no code, weights, or interactive demo)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** ATLAS is an agentic system that adapts one human video demonstration plus one text prompt into humanoid loco-manipulation behavior, splitting the motion into navigation and interaction phases and aligning interactions with target objects via affordances and scene geometry. A frozen whole-body tracker executes the edited motion while online model-based RL corrects tracking errors during real-robot execution.
**Purpose (≤3 sentences):** The authors aim to transfer skills to humanoid robots across objects and scenes without task-specific robot demonstrations or VLA/world-action-model training, using only a single human video and prompt.
**Breakthrough (≤3 sentences):** The authors report real-robot tests including stair traversal combined with object manipulation, a force-estimation loop for contact-rich control, floor-pick success improving from 25% to 63% with online correction, and competitive performance on three SIMPLE benchmark pick tasks against policies trained on 100 robot demonstrations per task.
**Tools & method (≤3 sentences):** The method plans navigation and interaction phases from one human video + text prompt, uses affordance- and geometry-based alignment, a frozen whole-body tracker for execution, and online model-based RL for real-time tracking-error correction; tested on real hardware with onboard sensing.
**Limitation (≤3 sentences):** The abstract does not state explicit limitations (observed, not stated: results are reported on a limited task set — stair traversal/manipulation and three SIMPLE pick tasks).

# Near-misses
- 2611.40827 · KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control · off-topic (diffusion-model quantization/inference-efficiency method; not genuinely about 3D, world models, character animation, or game engines)
- 2611.40705 · VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model · off-topic (robotic manipulation VLA model; 3D geometric reconstruction is an auxiliary training objective, not the paper's subject)
- 2611.40670 · SGG: Semantically Grounded Generation for Referring Video Object Segmentation · off-topic (referring video object segmentation, not 3D/world-model/animation/game-engine)
- 2611.40667 · Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution · off-topic (general survey of diffusion/flow-matching inference acceleration spanning image/video/audio/3D/text domains; not specifically about the tracked topics)
- 2611.40607 · Understanding the Impact of Tolerance Threshold in Automated GPU Kernel Optimization · off-topic (GPU kernel correctness/optimization study, unrelated to 3D/world models/animation/game engines)
- 2611.40543 · LiND-JEPA: Structured Linear-Nonlinear Dynamics for Latent World Models · affiliation unverifiable (no HTML version at arxiv.org/html/2611.40543; abs page lists only academic authors — Hongxu Shen, Xiaoyu Liu, Yuyang Jiang, Yongqi Zhang, Jian Sun, Huaxin Pei, Yiqin Yang, Qinghua Tao — with no qualifying industry affiliation confirmed)
- 2611.39573 · RigRecast: Large-Baseline Re-observation of Dynamic Driving Scenes · academic-only (all 8 authors affiliated solely with Nanjing University; no industry co-author found in the HTML author block)
- 2611.39514 · ReACE: Revisiting Local Descriptors for Accelerated Coordinate Encoding · academic-only (both authors affiliated solely with Bar-Ilan University; no industry co-author found in the HTML author block)
