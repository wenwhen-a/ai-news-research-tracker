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

# Near-misses
- 2612.02624 · Skip Now, Correct Later: Hindsight Integration for Step-Skipping Diffusion Caching · off-topic: general diffusion-sampling caching/acceleration technique for image and video models, no 3D/world-model/character-animation/game-engine framing (NVIDIA affiliation confirmed, topic gate fails)
- 2612.02450 · RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions · purely academic, no industry co-author (all 5 authors list MBZUAI only)
- 2612.02196 · FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation · off-topic: a robotics/autonomous-driving/embodied-agent scene-flow perception benchmark, no clear 3D-content or world-model framing (NVIDIA affiliation confirmed, topic gate fails)
- 2612.01998 · GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation · off-topic: a training-efficiency/systems method for streaming video-generation training, no 3D/world-model/character-animation/game-engine framing (Ant Group affiliation, topic gate fails)
- 2612.01869 · Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning · purely academic, no industry co-author (authors list TU Dortmund and the Lamarr Institute only; "ByteDance" keyword lead was a false positive)
- 2612.01678 · LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation · off-topic: a whole-body humanoid loco-manipulation dataset/benchmark (robotics manipulation + locomotion), no clear 3D-content or world-model framing — 3D Gaussian Splatting scenes are used only for visual-variety data augmentation, not the paper's contribution (a Baidu affiliation appears among the 16 authors but the topic gate fails)
- 2612.01465 · Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation · off-topic: a general test-time prompt-repair method for compositional instruction-following in text/image-to-video generation, no 3D/world-model/character-animation/game-engine framing (one author did an internship at KlingAI/Kuaishou, topic gate fails)

Verification pass: every paper above was checked against its arXiv abstract page (record, v1 date, title, authors, categories, withdrawal status) and its arXiv HTML version (author affiliation block, not citation/Scholar links) before inclusion or exclusion; one paper (2612.01457) required reading the PDF title page directly because the HTML text dropped affiliation superscripts.
