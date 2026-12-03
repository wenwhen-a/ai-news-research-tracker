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

# Near-misses
- 2611.39514 · ReACE: Revisiting Local Descriptors for Accelerated Coordinate Encoding · purely academic, no industry co-author (both authors at Bar-Ilan University); the "ByteDance" lead was a false positive — no such affiliation appears in the paper.
- 2611.38921 · Closed-form Action Projection for Constrained World Model Planning in Robotics · no verifiable qualifying industry affiliation: co-author Xiang Zhou is listed under "XYZ Embodied AI," which the paper does not identify as a real company (the only email domain shown, lamda.nju.edu.cn, points to a university), and all other authors are university-only (Istanbul Technical University, Nanyang Technological University, Singapore Management University); the "ByteDance" lead was a false positive.
- 2611.38492 · Multitask Adaptation of World Model with Capabilities Retention · purely academic, no industry co-author (Johns Hopkins University, Arizona State University); the "Google, Meta" lead was a false positive — neither appears in the paper's stated affiliations.
- 2611.38456 · Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects? · real Amazon co-authors (Kenan Deng, Daniel Blackburn, Linlin Lu, Junbang Liang, Yu Lou, Shan Yang) confirmed, but off-topic: a benchmark/evaluation paper for subject-fidelity metrics in subject-driven video generation, not 3D, world models, character animation, or game engines.
- 2611.38065 · Anisotropic Feature Caching for Training-Free Long Video Generation · purely academic, no industry co-author (CUHK, University of Limerick, Carnegie Mellon University); the "Tencent" lead was a false positive. Also off-topic: a general long-video-generation inference-acceleration technique, not 3D/world-model/animation/game-engine specific.
- 2611.38033 · Watch, Don't Glance: A Procedurally Generated Video Benchmark for Temporal Geometric and Physical Reasoning · real Google co-author confirmed (Aman Chadha, superscript-matched on the PDF title page), but off-topic: a benchmark evaluating vision-language models' temporal/physical/counterfactual video reasoning, not itself a 3D, world-model, character-animation, or game-engine method or system.

**Verification note:** Every paper above was double-checked against its arXiv abstract page (v1 date, authors, categories, no withdrawal notice) and its arXiv HTML version (and, for ambiguous HTML affiliation mapping, the PDF title page) for author affiliations; no claims beyond what each paper states were included.
