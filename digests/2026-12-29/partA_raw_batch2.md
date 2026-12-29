## Structured Voxel Diffusion for 3D Generation
- **arXiv:** 2612.41992 · https://arxiv.org/abs/2612.41992
- **Submitted:** 2026-12-25
- **Authors:** Yizhao Xu, Hongyuan Zhu, Diedong Feng, Caiyun Liu, Keyu Chen, Tianfu Wang, Zechen Li, Sicheng Xu, Jiaolong Yang, Nicholas Jing Yuan, Shengli Sun, Qi Zhang
- **Qualifying affiliation(s):** Microsoft (Microsoft AI, Microsoft Research — several authors; one author's work "done during an internship at Microsoft"); other affiliations: Peking University, HKUST(GZ), UESTC
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none stated in abstract/intro

**Summary (≤3 sentences):** The paper introduces GRAVER, an image-conditioned 3D generation framework that pairs compact latent modeling of coarse structure with direct generation of fine geometry in an explicit sparse voxel representation. A staged block-UDF pipeline predicts active grid blocks, local surface-support masks, and fine unsigned distance values near the predicted support, then reconstructs meshes with sparse marching cubes.
**Purpose (≤3 sentences):** To generate high-fidelity 3D shapes from a single image while supporting local editing that preserves untouched regions, addressing limits of prior latent-only or fully-explicit 3D generation methods.
**Breakthrough (≤3 sentences):** The authors report (their own claim) competitive image-shape alignment versus baselines and strong preservation of fixed regions during local editing, via the staged block-UDF/sparse-voxel approach. They also show a preliminary adaptation to blockwise PBR (material) prediction.
**Tools & method (≤3 sentences):** Structured voxel diffusion over a global grid predicts active blocks, surface-support masks, and fine unsigned distance fields; sparse marching cubes converts the voxel output to a mesh.
**Limitation (≤3 sentences):** The PBR-prediction extension is described as preliminary; no quantitative benchmark numbers were given in the abstract/intro beyond qualitative claims of "competitive" alignment and "strong" region preservation.

## Materialist: From Baked Appearance to Editable 3D Assets
- **arXiv:** 2612.41872 · https://arxiv.org/abs/2612.41872
- **Submitted:** 2026-12-25
- **Authors:** Xin Yang, Yixin Zhu, Xin Huang, Jiawei Lu, Yifei Feng, Jinglin Liang, Chunchao Guo
- **Qualifying affiliation(s):** Tencent Hunyuan — Xin Yang, Yixin Zhu, Xin Huang, Jiawei Lu, Yifei Feng, Jinglin Liang, Chunchao Guo (Yixin Zhu also lists Nanjing University)
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none stated in abstract/intro

**Summary (≤3 sentences):** The paper addresses the problem that native 3D generators produce textured meshes with baked-in appearance lacking the material-region structure needed for local editing. Materialist is an agent workflow that delegates segmentation and multi-view geometry to specialized tools while leaving semantic decisions to a vision-language model (VLM).
**Purpose (≤3 sentences):** To convert baked-appearance 3D assets into editable 3D assets with clean, mutually exclusive material regions, enabling downstream local material edits.
**Breakthrough (≤3 sentences):** The authors report (their own claim) a fine-tuned SAM 3.1 with a dense competition head that turns point-text prompts from one rendered view into mutually exclusive material masks, achieving higher oracle mIoU than the strongest 3D part-segmentation baseline on 99 artist-authored TexVerse assets while producing fewer than half as many regions. With open-source VLMs, the agent reportedly matches general coding agents built on closed-source VLMs while using 4.7x less time and 6.8x fewer tokens than stock Codex with the same open-source models.
**Tools & method (≤3 sentences):** A fine-tuned SAM 3.1 segmenter with a dense competition head for material masking, combined with an agentic workflow that hands geometry/segmentation to specialized tools and semantic decisions to a VLM. Evaluated on the TexVerse dataset (99 artist-authored assets).
**Limitation (≤3 sentences):** Not stated beyond what is implied by the comparison setup (open-source vs. closed-source VLM agents); no further limitations given in the abstract/intro.

## SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion
- **arXiv:** 2612.41851 · https://arxiv.org/abs/2612.41851
- **Submitted:** 2026-12-25
- **Authors:** Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang, Xiuyuan Ma, Bing Wang, Guang Chen, Hangjun Ye, Zehua Ma, Weiming Zhang
- **Qualifying affiliation(s):** Xiaomi EV — Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang, Xiuyuan Ma, Bing Wang, Guang Chen, Hangjun Ye (FLAG: borderline — Xiaomi not on the main qualifying list but a comparable top-tier Chinese tech company); other authors list Anhui Province Key Laboratory of Digital Security
- **Categories:** cs.CV
- **Open release:** none stated in abstract/intro

**Summary (≤3 sentences):** The paper targets the slowness of autoregressive video diffusion, which generates frames one at a time with several denoising passes plus a commit pass per frame — described as "the engine of interactive world models" and of driving/robotics simulators. SpecAhead pairs a small Drafter model that proposes upcoming frames with a frozen, larger Target model that maintains memory/world state.
**Purpose (≤3 sentences):** To speed up autoregressive video diffusion (the basis of interactive world models and streaming generation) without materially degrading output quality.
**Breakthrough (≤3 sentences):** The authors report (their own claim) a 1.73x speedup with a 14B Target and 1.3B Drafter when 51% of latent frames are drafted, with aesthetic, imaging, and consistency scores on a VBench subset staying within 0.88 points of Target-only generation.
**Tools & method (≤3 sentences):** A Lookahead Scheduler estimates drafting error and chooses how many frames to draft under a compute budget; Lockstep Speculative Decoding denoises drafts using the Target's features, has the Target commit every drafted frame, and trains the Drafter via trajectory distillation. Experiments use Wan2.1-based models and VBench.
**Limitation (≤3 sentences):** The authors state all experiments are text-to-video only; action-conditioned world models are listed as future work, not yet demonstrated.

## 3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics
- **arXiv:** 2612.41623 · https://arxiv.org/abs/2612.41623
- **Submitted:** 2026-12-25
- **Authors:** Ali Bahri, Hongliang Li, Mehrdad Noori, Mahdi Beitollahi, Sobhan Hemati, Mehdi Setayesh, Jie Chuai, Zhitang Chen
- **Qualifying affiliation(s):** Huawei Noah's Ark Lab (Canada and Hong Kong SAR) — Ali Bahri, Hongliang Li, Mehrdad Noori, Sobhan Hemati, Mehdi Setayesh, Jie Chuai, Zhitang Chen (FLAG: borderline per tracker's own example list); Mahdi Beitollahi lists Queen's University, Canada
- **Categories:** cs.RO (primary), cs.CV
- **Open release:** none stated in abstract/intro

**Summary (≤3 sentences):** The paper proposes 3DProgramWorld, which predicts dense, action-conditioned 3D point motion using "programmatic world models" — executable programs (rather than neural nets) that map 3D observations and robot actions to future point positions. An LLM writes the program, including its learning algorithm, and iteratively refines it by analyzing errors and designing physical experiments.
**Purpose (≤3 sentences):** To learn data-efficient, interpretable world models of dense 3D dynamics by having an LLM author executable programs instead of training large neural world models.
**Breakthrough (≤3 sentences):** The authors report (their own claim) lower mean error than PointWorld on BEHAVIOR-1K while using much less data and running on CPU, and lower moving-point error than UNITAS on RoboTwin while learning from about 1,900 episodes versus roughly 27,000 for the baseline.
**Tools & method (≤3 sentences):** An LLM-authored executable program serves as the world model, refined through iterative error analysis and designed physical experiments; evaluated on BEHAVIOR-1K and RoboTwin benchmarks against PointWorld and UNITAS baselines.
**Limitation (≤3 sentences):** Not stated beyond the benchmark comparisons given in the abstract/intro.

## CounterPhys: Benchmarking Physical Intuition in Multi-Mechanism Counterfactual Video Reasoning
- **arXiv:** 2612.43170 · https://arxiv.org/abs/2612.43170
- **Submitted:** 2026-12-24
- **Authors:** Lijing Luo, Ruizhe Zhou, Kun Xiang, Quanlin Chen, Zijun Wang, Xi Chen, Mengze Yuan, Yuhan Li, Weijie Huang, Haijun Wu, Shunlin Rong, Jingbin Tan, Xiaodan Liang
- **Qualifying affiliation(s):** Tencent, Shenzhen — Weijie Huang, Haijun Wu, Shunlin Rong; other authors are affiliated with Sun Yat-sen University (School of Intelligent Systems Engineering, Dept. of Psychology, Dept. of Philosophy)
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none stated in abstract/intro

**Summary (≤3 sentences):** The paper introduces CounterPhys, a benchmark of 1,000 counterfactual video instances (5,000 videos total) spanning ten physical scenario categories in everyday settings. Each instance pairs a shared clip with one physically valid continuation and four counterfactual distractors, testing whether models can judge physical plausibility and detect violations in spatiotemporal, rotational, and correspondence dynamics.
**Purpose (≤3 sentences):** To measure physical intuition/reasoning in video-generative and video-understanding systems, explicitly including world models, under counterfactual multi-mechanism scenarios.
**Breakthrough (≤3 sentences):** The authors report (their own claim) that across 22 models and human participants, the strongest reasoning model reaches 68.2% accuracy versus 90.6% for humans, and that most open-weight models and world models perform near chance. They further report models handle basic rigid-body motion well but struggle with fluid drag, 3D ballistics, occlusion depth ordering, damping equilibrium, and rotational consistency.
**Tools & method (≤3 sentences):** A 1,000-instance, 5,000-video counterfactual benchmark across ten physical-mechanism categories, evaluated against 22 models (including world models) plus human participants.
**Limitation (≤3 sentences):** The benchmark itself reveals the limitation under study — most open-weight and world models perform near chance on several specific physical mechanisms (fluid drag, 3D ballistics, occlusion depth ordering, damping equilibrium, rotational consistency).

## Splataverse: A Large Scale Dataset for Gaussian Splats of Objects, Articulations, and Cities
- **arXiv:** 2612.43189 · https://arxiv.org/abs/2612.43189
- **Submitted:** 2026-12-22
- **Authors:** Maximum Wilder-Smith, Mengjiao Ma, Arjun Bhardwaj, Runyi Yang, Petar Lukovic, Danda Pani Paudel, Marc Pollefeys, Marco Hutter, Zuria Bauer, Vaishakh Patil
- **Qualifying affiliation(s):** Microsoft — Marc Pollefeys (second affiliation; primary affiliation ETH Zürich); other authors affiliated with ETH Zürich and INSAIT, Sofia University
- **Categories:** cs.CV
- **Open release:** none stated in abstract/intro

**Summary (≤3 sentences):** The paper introduces Splataverse, a dataset of over 2 million Gaussian splats converted directly from meshes (rather than fitted to multi-view images), covering textured objects, articulated objects with joint information, and city-scale scenes. A single-CPU-pass converter transfers colors, materials, labels, and articulations onto the splats.
**Purpose (≤3 sentences):** To provide a large-scale, ground-truth-accurate Gaussian-splat dataset for objects, articulated objects, and cities, avoiding the noise and cost of image-fitted splat reconstruction pipelines.
**Breakthrough (≤3 sentences):** The authors report (their own claim) demonstrations of relighting, instance-label rendering, and articulated motion directly from the mesh-converted splats. They show applications in foundation-model feature heads, Gaussian pretraining, in-hand reorientation policies, and a multi-session SLAM benchmark.
**Tools & method (≤3 sentences):** A single-CPU-pass mesh-to-Gaussian-splat converter that transfers colors, materials, semantic labels, and articulation data; dataset size exceeds 2 million splats across objects, articulated objects, and cities.
**Limitation (≤3 sentences):** Not stated beyond the application demonstrations given in the abstract/intro.

# Near-misses
- 2612.42000 · ProxyAnything: Scalable Video-to-Proxy Synthesis for Code World Models · no qualifying industry affiliation — authors are affiliated with CUHK, XPeng, SJTU, and NTU; no Google or other tracker-listed company found on the paper (lead's "Google match" appears to be a false positive)
- 2612.41909 · DexWAR: Reliable Dexterous Manipulation via World Model-Guided Action Refinement · no qualifying industry affiliation (Beihang University and LinkerBot, neither on/comparable to the tracker list; lead's "Google match" appears to be a false positive) AND off-topic (robotics manipulation control paper that merely uses a world model as a tool, not a core 3D/world-model/animation/engine contribution)
- 2612.41651 · GaussTrace: Persistent 3D Trajectories for Dynamic Gaussian Reconstruction from Monocular Video · no qualifying industry affiliation — all three authors are affiliated solely with University of Science and Technology of China (academic only; lead's "NVIDIA match" appears to be a false positive)
- 2612.41578 · DrivENVS: Generative Novel View Synthesis from Monocular Driving Videos · affiliation unverifiable — no arXiv HTML version is available for this paper (404), and no PDF fallback is permitted by the verification procedure
- 2612.44575 · PETTS-55K: A Fine-Grained Elite-Gameplay Dataset and Anticipation Framework Towards Professional-Level Robot Table Tennis · topic mismatch (robot table-tennis anticipation/dataset paper — cs.RO/cs.CV — not on the tracker's 4 topics of 3D/world-model/animation/engine; note: actual title concerns robot table tennis, not esports gameplay as the lead description stated)
