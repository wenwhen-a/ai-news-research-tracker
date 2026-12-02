## DominoPlanner: Making Physical Dynamics Programmable in Video Generation
- **arXiv:** 2612.02403 · https://arxiv.org/abs/2612.02403
- **Submitted:** 2026-12-01
- **Authors:** Jinfa Huang, Yusheng Xie, Yipeng Gao, Junzhe Sun, Tianyi Xiong, Chenxi Liu, Tan Wang, Quanzeng You, Mubarak Shah, Ali Thabet, Jiebo Luo
- **Qualifying affiliation(s):** Meta / Meta Superintelligence Labs — Jinfa Huang, Yusheng Xie, Junzhe Sun, Tan Wang, Quanzeng You, Mubarak Shah, Ali Thabet
- **Categories:** cs.CV
- **Open release:** none confirmed (project page https://infaaa.github.io/DominoPlanner; no code/weights link found in the paper text)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DominoPlanner trains a planner that composes code tools into executable plans to drive physically grounded video generation, with a "PhyHarness" component that executes each plan and checks it against event specifications before routing controls into frozen video generators. The authors also release a dataset, DominoPlanner-100K, of verified tool trajectories, and introduce DominoChainBench, a benchmark for multistage causal event chains.
**Purpose (≤3 sentences):** The authors aim to move causal/physical dynamics in video generation away from implicit pixel-level prediction and toward verifiable, programmatic/code-based execution, so that generated videos follow physically consistent event chains rather than plausible-looking but incorrect dynamics.
**Breakthrough (≤3 sentences):** The authors report gains on PhyGenBench, VideoPhy-2, and the VBench-2.0 physics suite from training the planner with supervised fine-tuning followed by reinforcement learning. They describe the core idea as "shifting causal dynamics from implicit pixel prediction to verifiable code execution."
**Tools & method (≤3 sentences):** The system is trained with SFT followed by RL on the DominoPlanner-100K dataset of verified tool trajectories, with PhyHarness executing and verifying plans against event specifications before conditioning a frozen (pretrained) video generator. Evaluation uses PhyGenBench, VideoPhy-2, VBench-2.0's physics suite, and the authors' own DominoChainBench.
**Limitation (≤3 sentences):** The paper's HTML text available for this review does not state explicit acknowledged limitations; this entry omits them rather than inferring any.

## PhysGenHOI: Physics-Conditioned Hand-Object Interaction Video Generation
- **arXiv:** 2612.02329 · https://arxiv.org/abs/2612.02329
- **Submitted:** 2026-12-01
- **Authors:** Binzhu Xie, Sicheng Zhang, Hao Xu, Donghao Zhou, Muzammal Naseer, Pheng-Ann Heng, Shi Qiu
- **Qualifying affiliation(s):** Adobe Research — Hao Xu (secondary affiliation alongside Khalifa University)
- **Categories:** cs.CV
- **Open release:** project page only (https://binzhuxie.github.io/PhysGenHOI/); no code repository or demo link found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PhysGenHOI generates hand-object interaction videos that are physically valid rather than merely plausible-looking, by first producing a physics program checked in simulation, then retrieving and fitting a hand motion to the object, and combining the simulated object response with that hand motion as a conditioning signal for a pretrained video model. A physics-reward optimization step further aligns the generated motion to this state while keeping the background consistent.
**Purpose (≤3 sentences):** The authors address the gap between visual plausibility and physical correctness in generated hand-object interactions, where an object's response depends jointly on its physical properties (mass, friction, etc.) and how the hand acts on it.
**Breakthrough (≤3 sentences):** The authors report, on 300 test configurations spanning mass, mass distribution, friction, restitution, torque, and fragility, improved physical consistency and visual realism over prior baselines. They also report that the method produces frame-aligned human and robot video pairs for a pick-and-place task, which they suggest is useful for scalable robot learning.
**Tools & method (≤3 sentences):** The pipeline combines a physics-program/simulation stage, a motion-retrieval-and-fitting stage for hand motion, and conditioning of a pretrained video generation model, followed by physics-reward optimization of the generated motion.
**Limitation (≤3 sentences):** No explicit acknowledged limitations were found in the portions of the paper reviewed; this entry omits them rather than inferring any.

## Recovering Humans in Context: Joint 4D Scene and Human Body Reconstruction from Monocular Video
- **arXiv:** 2612.02040 · https://arxiv.org/abs/2612.02040
- **Submitted:** 2026-12-01
- **Authors:** Dror Moran, Uri Patish, Itai Druker, Wojciech Zielonka, Egor Zakharov
- **Qualifying affiliation(s):** Meta Reality Labs — Dror Moran, Uri Patish, Itai Druker, Wojciech Zielonka, Egor Zakharov (all authors)
- **Categories:** cs.CV
- **Open release:** none found (no project page, code, or demo link on the paper)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents an online framework that jointly recovers SMPL-X human bodies, camera trajectories, and dense scene point clouds in a shared world coordinate system from monocular video, refining a dense 4D tracking backbone built on spatiotemporal features from a pretrained video model. It operates in fixed-latency sliding windows, with cross-window stitching to keep the full sequence temporally consistent.
**Purpose (≤3 sentences):** The authors aim to jointly solve human body reconstruction and 4D scene reconstruction from a single monocular video, rather than treating human recovery and scene reconstruction as separate problems, while resolving the scale ambiguity inherent to monocular depth.
**Breakthrough (≤3 sentences):** The authors report using detected humans as metric anchors to resolve monocular scale ambiguity, and state-of-the-art accuracy and better temporal stability across multiple datasets compared to prior methods.
**Tools & method (≤3 sentences):** The method fine-tunes a dense 4D tracking backbone that uses spatiotemporal features from a pretrained video model, running online in fixed-latency sliding windows with cross-window stitching for temporal consistency.
**Limitation (≤3 sentences):** No explicit acknowledged limitations were identified in the reviewed text; this entry omits them rather than inferring any.

## One 4RROW, Every Target: Unified 4D Reconstruction and Recognition
- **arXiv:** 2612.01686 · https://arxiv.org/abs/2612.01686
- **Submitted:** 2026-12-01
- **Authors:** Jasper Uijlings, Stefano Pellegrini, Anthony Sherbondy, Victor Barberteguy, Guillaume Le Moing, Sebastian Koch, Cordelia Schmid, Mehdi S. M. Sajjadi
- **Qualifying affiliation(s):** Google DeepMind — all listed authors
- **Categories:** cs.CV
- **Open release:** project page (https://google-deepmind.github.io/arrow); no separate code release found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** 4RROW is a single feedforward model that jointly performs 4D reconstruction, 3D point tracking, and video instance segmentation from one monocular video, linking dense point trajectories with instance masks to isolate dynamic objects and aggregate their observations into multi-view 3D reconstructions at any chosen timestamp.
**Purpose (≤3 sentences):** The authors aim to unify several tasks that are normally handled by separate specialized systems — 4D reconstruction, 3D point tracking, and video instance segmentation — into one feedforward architecture.
**Breakthrough (≤3 sentences):** The authors report more than doubling the performance of a prior joint architecture on a dynamic Waymo Open benchmark, improved 3D mIoU on static ScanNet++, and surpassing prior state-of-the-art 3D point tracking on TAPVid-3D, while staying competitive on 4D reconstruction and rivaling specialized 2D video instance segmentation systems on OVIS and YouTube-VIS.
**Tools & method (≤3 sentences):** The model links dense point trajectories with instance segmentation masks in a single feedforward pass, combining per-object observations over time into multi-view 3D reconstructions queryable at any timestamp. Evaluation uses Waymo Open, ScanNet++, TAPVid-3D, OVIS, and YouTube-VIS.
**Limitation (≤3 sentences):** No explicit acknowledged limitations were found in the reviewed text; this entry omits them rather than inferring any.

## ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models
- **arXiv:** 2612.01530 · https://arxiv.org/abs/2612.01530
- **Submitted:** 2026-12-01
- **Authors:** Guo An, Yuhao Yan, Zijing Wu, Honghua Dong, Yurong Ling
- **Qualifying affiliation(s):** Huawei — Guo An, Honghua Dong (Yuhao Yan and Zijing Wu did internships at Huawei); FLAG: borderline
- **Categories:** cs.LG
- **Open release:** none found (no project page, code, or demo link; references a Hugging Face dataset collection used as input, not an original release)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** ContextWorld is a benchmark checking whether action-conditioned latent world models adapt their predictions to interaction history without weight updates, using counterfactual evaluations that vary the history while holding the current observation and future actions fixed. It spans nine tasks across four environments.
**Purpose (≤3 sentences):** The authors aim to test whether latent world models genuinely use interaction history to adapt their dynamics predictions in-context, rather than simply achieving low prediction error through other means.
**Breakthrough (≤3 sentences):** The authors report that models trained on fixed dynamics (LeWM, PLDM, DINO-WM) mostly ignore interaction history, that training on multiple dynamics can help but results vary by task, and that training loss can keep falling while models still fail to capture dynamics from history, even on training data. They conclude that "low prediction error does not necessarily indicate that models have learned to adapt from interaction history."
**Tools & method (≤3 sentences):** The benchmark uses counterfactual history-swap evaluations across nine tasks in four environments, and evaluates three existing latent world models (LeWM, PLDM, DINO-WM).
**Limitation (≤3 sentences):** The authors themselves report the central limitation as the finding: existing latent world models largely fail to use interaction history for in-context dynamics adaptation, and low training/prediction loss does not guarantee this capability.

## Redraft, Don't Resample: When Test-Time Compute Scales in Generative 3D Reconstruction
- **arXiv:** 2612.01457 · https://arxiv.org/abs/2612.01457
- **Submitted:** 2026-12-01
- **Authors:** Xinrun Li, Jianyun Xu, Xingliang Liu, Xianming Zeng, Su Wang, Varun Ojha, Yang Long
- **Qualifying affiliation(s):** NVIDIA (listed among the paper's affiliations — Durham University, Hello TransTech, NVIDIA, Newcastle University; the HTML markup does not cleanly map individual authors to institutions, but NVIDIA appears in the paper's own affiliation block)
- **Categories:** cs.CV (primary), cs.AI (cross-listed)
- **Open release:** project/demo page (https://xr-lee.github.io/redraft-demo/); code not yet released ("protocol and code of all compared methods will be released," no URL given)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies whether generative 3D reconstruction benefits from more test-time inference compute, comparing resampling, selection, noise search, test-time alignment, and VLM judges at matched generator calls. It finds that naive resampling/selection plateaus quickly and VLM judges perform near chance because samples differ mainly in small surface errors, then proposes Redraft, which has a VLM edit the generator's sparse structure and review the result before keeping or rolling back the change.
**Purpose (≤3 sentences):** The authors aim to determine whether test-time-compute scaling strategies that work for language models (checking and revising answers) can meaningfully improve generative 3D reconstruction quality, and to design a method that actually realizes such gains.
**Breakthrough (≤3 sentences):** On 100 SAGE objects at 16 generator calls, the authors report Redraft raises full-surface F-score at 5 cm from 60.8 to 73.0, outperforming the strongest non-VLM method by 5.6 points, and that on 30 test rooms (including six real scans), Redraft is the only method that significantly improves on the room generator's output.
**Tools & method (≤3 sentences):** Redraft uses a VLM to edit a generator's sparse structure, decodes each edit with a frozen second-stage decoder, and reviews the result against the input image to decide whether to keep or roll back the edit. Evaluation benchmarks include SAM 3D baselines, 100 SAGE objects, and 30 test rooms including six real scans.
**Limitation (≤3 sentences):** The authors report that naive resampling/selection among samples stops improving after only a few draws, and that VLM judges alone perform near chance at distinguishing sample quality because differences are concentrated in small surface errors — motivating but also bounding the gains available from this class of method.

# Near-misses
- 2612.02450 · RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions · no verifiable industry affiliation (all five authors affiliated with MBZUAI, an academic institution)
- 2612.02196 · FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation · off-topic: scene/optical flow estimation for autonomous driving, robotics, and human motion — not 3D reconstruction/generation, world models, character animation, or game engines (NVIDIA affiliation is confirmed but topic does not qualify)
- 2612.01998 · GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation · off-topic: generic streaming video-generation training-efficiency technique, not framed as an interactive/video world model, 3D, character animation, or game-engine work (Ant Group affiliation confirmed; would be FLAG: borderline on affiliation alone)
- 2612.01869 · Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning · no verifiable industry affiliation (authors affiliated with TU Dortmund and the Lamarr Institute, both academic)
- 2612.01678 · LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation · off-topic: pure robotics whole-body loco-manipulation benchmark (cs.RO only); 3D Gaussian Splatting is used only as a tool for visual diversity in simulation, not the paper's subject (a Baidu affiliation appears among the author list but author-to-institution mapping could not be confirmed precisely)
- 2612.01465 · Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation · off-topic: generic text-to-video/image-to-video prompt-following quality technique, not framed as 3D, world models, character animation, or game engines (one author's internship affiliation with KlingAI/Kuaishou is noted but does not change the topic call)
- 2612.01380 · OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding · affiliation unverifiable (no HTML version exists; the abs page lists no author affiliations, and the regex "Google" hint traces only to a Google Scholar citation link, not a real affiliation)
