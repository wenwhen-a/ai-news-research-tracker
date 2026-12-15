## ReGen: Agentic Video World Modeling with Synergized Reasoning and Generation
- **arXiv:** 2612.21024 · https://arxiv.org/abs/2612.21024
- **Submitted:** 2026-12-13
- **Authors:** Chenguo Lin, Yu Tang, Weiqiao Zheng, Enhua Jiang, Zhiguang Liu, Maomao Li, Muxi Chen, Xiaojia Chen, Shisheng Huang, Jianhuan Zhuo, Zilin Yang, Jiarong Ou, Rui Chen, Yadong Mu
- **Qualifying affiliation(s):** Tencent (Hunyuan) — Yu Tang, Weiqiao Zheng, Enhua Jiang, Zhiguang Liu, Maomao Li, Muxi Chen, Xiaojia Chen, Shisheng Huang, Jianhuan Zhuo, Zilin Yang, Jiarong Ou, Rui Chen (listed as "Tencent Hy" in the HTML affiliation block, read as Tencent Hunyuan; other co-authors are Peking University)
- **Categories:** cs.CV
- **Open release:** demo (project page https://chenguolin.github.io/projects/regen; no explicit statement of code/weights/dataset release found in the text available)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper reframes video world modeling as an agentic loop rather than a single model that both reasons about state transitions and generates pixels. ReGen pairs a streaming vision-language planner (which infers a structured action-state specification from history) with a causal diffusion generator that renders that specification as the next video segment, and the planner then verifies and decides whether to continue, stop, or regenerate. The authors built a 2M-segment action-grounded video dataset and trained with reward alignment to curb semantic drift.
**Purpose (≤3 sentences):** The authors target long-horizon narrative incoherence in existing video world models, which they attribute to entangling transition reasoning with pixel generation in one network. They aim for autonomous, multi-step video rollouts without per-step user prompting.
**Breakthrough (≤3 sentences):** The authors report improved long-horizon narrative coherence over prior baselines such as Infinity-RoPE, Rolling Sink, Krea, LongCat-Video and Helios. They also report a "Failure Attribution" analysis that decomposes failures across the planner, generator, and verifier components. The paper claims the agentic reasoning+generation split lets the system run autonomously for extended rollouts.
**Tools & method (≤3 sentences):** Built on Wan2.1-T2V-14B as the generator backbone and Qwen3-VL-2B-Instruct as the planner/verifier backbone, with Qwen3.5-397B-A17B and a Gemini model used for data annotation. Training uses LoRA, GRPO, DiffusionNFT, SigLIP and T5 embeddings, with BF16, gradient checkpointing, FSDP and Ulysses-style sequence parallelism; evaluation uses ViCLIP similarity, the VBench predictor, and VideoAlign/HPSv3 reward models. The authors curated an action-grounded dataset by filtering ~11.9M raw videos down to ~700K for annotation, yielding ~400K videos / 2M segments.
**Limitation (≤3 sentences):** The paper references a "Limitations and Future Work" appendix (Appendix D) whose full content was not retrievable from the fetched text. (not stated beyond this in the retrievable portion)

## DuplexWAM: Memory Deserves Its Own Expert in World Action Models
- **arXiv:** 2612.20826 · https://arxiv.org/abs/2612.20826
- **Submitted:** 2026-12-13
- **Authors:** Xinyu Wang, Yuzhuo Chen, Huafeng Shi, Yucheng Wang, Ruicheng Zhang, Zexuan Yan, Yinhan Zhang, Jiahang Tu, Yikun Miao, Songlin Tang, Yulong Xu, Teng Xi, Guoxin Zhang, Pengfei Wan, Yue Ma
- **Qualifying affiliation(s):** Kuaishou (KlingAI Research) — Songlin Tang, Yulong Xu, Teng Xi, Guoxin Zhang, Pengfei Wan; FLAG: borderline (KlingAI Research is Kuaishou's Kling video-model team; stated as "KlingAI Research" rather than the parent company name on the page, and the paper notes some work was done during an internship at KlingAI)
- **Categories:** cs.RO
- **Open release:** demo (project page https://duplex-wam.github.io/; no explicit statement of code/weights/dataset release found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DuplexWAM is a world-action-model approach to long-horizon robot manipulation, where video-generation-prior-based policies otherwise fail once goal cues leave the visible window or a completed subtask visually resembles the start state. Instead of storing history inside the same diffusion backbone used for current-window prediction, the authors add a separate MemoryDiT expert, initialized from the video expert but with independent weights, that encodes full-resolution anchor frames, pooled keyframes, and text descriptors. Its keys/values are computed once per replanning step and reused across denoising steps for efficiency.
**Purpose (≤3 sentences):** The authors aim to fix long-horizon memory failures in "world action models" (video-generation-based robot policies), arguing that anchoring goal locations and tracking task progress have conflicting representational needs that a single backbone cannot satisfy well. They want a model that keeps a clean, structured memory, separate from the noisy generative process.
**Breakthrough (≤3 sentences):** The authors report a single co-trained policy reaching 72.6% average success (Avg-9) on the RMBench benchmark, ranking first on eight of nine tasks against several baselines (including Fast-WAM-J, LingBot-VA, π0.5, Mem-0). They also report 85.0% success on real-robot trials with a 14-DoF bimanual AgileX Piper. The authors attribute these gains to decoupling memory computation from the denoising process via the separate MemoryDiT expert.
**Tools & method (≤3 sentences):** Built on a Wan2.2-5B video transformer/VAE and a frozen T5 text encoder, with a Qwen3.8-27B model used for head-view captioning; trained with 8 GPUs, bf16, DeepSpeed ZeRO-1 and AdamW. Evaluated on RMBench (built on RoboTwin 2.0 with a simulated bimanual ALOHA-AgileX robot, 50 demos/task) and on a real 14-DoF bimanual AgileX Piper robot with 21 teleoperated demonstrations per task.
**Limitation (≤3 sentences):** The authors state in a "Limitations and Future Work" appendix that tasks requiring counting over hundreds of steps, or precise grasping of a remembered object, remain challenging, and that MemoryDiT adds the parameter cost of a second video expert while keyframe descriptors rely on a VLM at test time. They also note DuplexWAM trails on the Press-Button task, possibly because transient presses fall between fixed keyframe sampling intervals.

## Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models
- **arXiv:** 2612.20272 · https://arxiv.org/abs/2612.20272
- **Submitted:** 2026-12-12
- **Authors:** Dan Haramati, Chandradithya S Jonnalagadda, Akhil Bagaria, George Konidaris
- **Qualifying affiliation(s):** Amazon — Akhil Bagaria; other co-authors are Brown University
- **Categories:** cs.LG
- **Open release:** code (https://github.com/DanHrmti/TeLAWM, stated to "contain code to reproduce all of the experiments in this work")
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper addresses compounding prediction errors that limit world models' usefulness for long-horizon planning. It introduces Te-LAWM, a Temporally-extended Latent Action World Model that learns multi-step action abstractions, a dynamics model conditioned on them, and a prior policy over those abstractions. A hierarchical goal-conditioned RL framework then rolls out prior-policy subgoals from the world model to guide a model-free, value-based low-level policy.
**Purpose (≤3 sentences):** The authors aim to make world-model-based planning more robust over long horizons by abstracting action sequences into temporally-extended latent actions rather than single-step actions. This is intended to reduce rollout error accumulation and support goal "stitching" across subgoals unseen together during training.
**Breakthrough (≤3 sentences):** The authors report that Te-LAWM matches or beats baselines on standard navigation and manipulation tasks and shows large gains specifically on long-horizon tasks that require stitching together subgoals. Their ablations attribute the stitching capability to autoregressive subgoal generation, and find temporal action abstraction necessary for long horizons and large action spaces.
**Tools & method (≤3 sentences):** Evaluated on the OGBench benchmark's navigation and manipulation environments (pointmaze, antmaze, humanoidmaze, antsoccer, cube, scene), trained for 1M gradient steps with batch size 1024 and the Adam optimizer. Built in PyTorch on official baseline implementations and LeanRL; visual navigation experiments use a simple pretrained latent image representation rather than learned visual representations.
**Limitation (≤3 sentences):** The authors state that "Te-LAWM inherits the limitations of LAMs, including the inability to distinguish state dynamics induced by the agent" from other causes. They also note their study isolates method capability from visual representation learning (leaving better compact image representations to future work) and leaves extensions such as factored structure and high-level value functions for future work.

## TokCap: All-in-Tokens Real-Time World-Grounded Video Motion Capture
- **arXiv:** 2612.19271 · https://arxiv.org/abs/2612.19271
- **Submitted:** 2026-12-11
- **Authors:** Jun Dong, Zhongyuan Hu, Ronghui Li, Jiazhi Shu, Yunqi Zhao, Yifei Zhu, Linchao Bao, Di Kang, Taku Komura, Xiu Li
- **Qualifying affiliation(s):** Tencent — Linchao Bao, Di Kang; other co-authors are Tsinghua University, HKUST, Tohoku University, and University of Hong Kong
- **Categories:** cs.CV
- **Open release:** demo (project page https://jundong-dev.github.io/TokCap-project-page/; no explicit statement of code/weights/dataset release found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** TokCap is a streaming, monocular motion-capture method that predicts body articulation, root motion, and body shape through a shared categorical (discrete-token) interface. Hard token indices carry motion state across time windows, while distribution-based decoding reconstructs continuous motion, and a frame-aligned masked predictor recovers target frames in parallel within bounded windows. Causal metric visual odometry plus image-alignment and foot-contact updates place the recovered body in world coordinates in real time.
**Purpose (≤3 sentences):** The authors aim to produce accurate, temporally smooth, and world-space-consistent human motion capture from a single streaming camera, fast enough for real-time use. They frame this around a "homogeneous discrete supervision paradigm" meant to unify pose, root motion, and shape prediction under one token-based interface.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art local pose accuracy, temporal smoothness, and world-space trajectory fidelity among streaming methods on the 3DPW and EMDB benchmarks. They report the full system running at an estimated 52.11 FPS end-to-end on an RTX 4090, with the core token generator alone reaching 1,350 FPS (0.74 ms/frame). The authors also position the discrete token representation as a basis for downstream reinforcement learning, though this is not demonstrated as a full result.
**Tools & method (≤3 sentences):** Trained on BEDLAM-1, BEDLAM-2, 3DPW (train split), MPI-INF-3DHP, COCO and RICH, with motion-only priors from MIB80h, AMASS and Human3.6M; evaluated on 3DPW-test and EMDB. Uses YOLOv8x and ViTPose-H for detection/pose, CameraHMR, DPVO (Deep Patch Visual Odometry) and MoGe-2 for geometry/odometry, SMPL/SMPL-X body models, finite scalar quantization (FSQ), AdamW, RoPE and BF16 scaled dot-product attention.
**Limitation (≤3 sentences):** The authors state in their Discussion that overall system latency "remains governed by separate visual perception and external odometry modules," which they plan to unify into a shared backbone in future work. They also note that reaching high accuracy "still benefits from chunk buffering," which adds delay, and that multi-person support is only an initial, zero-retraining inference-time extension rather than a validated full result.

# Near-misses
- 2612.20963 · Dust: Small Open Models That Write 3D Assets as Code · no qualifying industry affiliation (sole affiliation "Sandflow," not a listed/qualifying top-tier industry lab)
- 2612.20643 · TanPPO: 4-Bit Reinforcement Learning for Diffusion Models · no qualifying industry affiliation (Tsinghua University and Peking University only); also off-topic: a generic RL/quantization efficiency method for diffusion models with no world-model, 3D, animation, or game-engine framing
- 2612.20292 · Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR · no qualifying industry affiliation (Duke University and MIT only)
- 2612.20225 · Deletion Tuning for JEPA World Models: Subtractive Adaptation for Robot Control · no qualifying industry affiliation (sole author, University of Waterloo)
- 2612.19990 · Can Video Generation Models Really Learn to Reason? · no qualifying industry affiliation (Fudan University, Shanghai Innovation Institute, OpenMOSS Team, CMU, CUHK, ZJU only)
- 2612.19717 · KeyTree: Efficient RL Post-Training for Interactive Robot World Models with Adaptive Prefix Trees · no qualifying industry affiliation (UT Arlington, Temple University, Argonne National Laboratory only — Argonne is a government lab, not an industry lab)
- 2612.19314 · Robotic Reward-R1: RL-Based Reward Model Training for World-Model-Driven VLA Policy · no qualifying industry affiliation (Amazon affiliation is explicitly disclaimed in the paper's own footnote as "work done outside of and independent of Amazon"; remaining affiliations are Iowa State University and Tulane University)
- 2612.19132 · LightningHead: Audio-Driven DiT with Motion-Appearance Warping for Real-Time One-Shot Portrait Animation · no qualifying industry affiliation (CMU, Shandong Jianzhu University, "North Model Labs" — not a recognized qualifying/top-tier industry lab, University of Waterloo, Zhejiang University, and a Chongqing Municipal Education Commission key lab)

<!-- double-verified: yes -->
