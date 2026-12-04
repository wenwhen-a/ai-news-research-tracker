## Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation
- **arXiv:** 2612.05610 · https://arxiv.org/abs/2612.05610
- **Submitted:** 2026-12-03
- **Authors:** Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel
- **Qualifying affiliation(s):** NVIDIA — Noam Rotstein (affiliation block also lists Hila Chefer at Black Forest Labs, "FLAG: borderline" comparable lab, as an additional co-author)
- **Categories:** cs.CV
- **Open release:** code repo at https://github.com/royvelich/gtm exists but its README says "Code coming soon" (not yet released); project page with qualitative results at https://royvelich.github.io/gtm; no weights found.

**Summary (≤3 sentences):** The paper repurposes the spatiotemporal prior of a pretrained video generation model for dense correspondence between non-rigid 3D shapes. It introduces GTM (Generate, Track, Match), a zero-shot framework that generates transitions between multiview renderings of two coarsely aligned shapes, tracks projected source points through the generated videos, and unprojects their final pixel locations onto the target geometry. Correspondence is obtained by aggregating results across views and generation seeds.

**Purpose (≤3 sentences):** Dense correspondence between non-rigid 3D shapes is challenging under large pose/geometry changes, irregular sampling, and topological noise. The authors aim to solve this without correspondence-specific training or category-specific templates, and without an intermediate 3D reconstruction or deformation-fitting step.

**Breakthrough (≤3 sentences):** The authors report that GTM matches or surpasses the state of the art on the TOPKIDS, DT4Dr-intra, and SMALr benchmarks, and outperforms the comparable point-cloud baseline on FAUSTr and SCAPEr. They also introduce Objaverse-Animatch, a new benchmark of complex animated assets, on which they report GTM "substantially outperforms all evaluated baselines." GTM supports both meshes and point clouds.

**Tools & method (≤3 sentences):** The method combines a pretrained video generation model with a point tracker, multi-view observations, camera geometry, and tracker-confidence weighting across multiple generation seeds (the paper's ablations vary video length from 5 to 65 frames and tracker seed count from 1–6 across 525 pairs on six benchmarks). It requires no 3D-specific training data.

**Limitation (≤3 sentences):** The authors state that GTM relies on the video model generating a transition that preserves semantic part identity; a visually plausible transition does not guarantee a semantically correct correspondence (parts can disappear, merge, or change roles), and accurate point tracking cannot resolve such errors. They note this makes unusual orientations and complex cross-category matching particularly difficult.

---

## TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation
- **arXiv:** 2612.05606 · https://arxiv.org/abs/2612.05606
- **Submitted:** 2026-12-03
- **Authors:** Dongfang Sun, Xianze Fang, Jingnan Gao, Qiyuan Feng, Jiayin Zhu, Yunuo Chen, Jiangjing Lyu, Yichao Yan
- **Qualifying affiliation(s):** Alibaba Group — Dongfang Sun, Xianze Fang, Qiyuan Feng, Jiayin Zhu, Jiangjing Lyu (other authors also/instead list Shanghai Jiao Tong University, Tsinghua University, and National University of Singapore)
- **Categories:** cs.GR, cs.CV
- **Open release:** demo — an interactive in-browser 3D viewer comparing flawed vs. refined meshes at https://seven7sun.github.io/TopoRefine/; the same page states "Code Coming Soon," so no code/weights are released yet.

**Summary (≤3 sentences):** Direct mesh-generation methods (explicit vertices and faces) can leave fine details missing or unintended surface gaps, caused by misplaced or insufficient local vertices. TopoRefine is a geometry-guided mesh refinement framework that jointly refines vertex positions and local vertex counts before reconstructing mesh connectivity. It encodes input vertices into a shared latent shape representation to predict local vertex allocation and guide coordinate reconstruction, then reconstructs faces from the refined vertices with a vertex-to-face module.

**Purpose (≤3 sentences):** The paper targets defects in native 3D mesh generation outputs — missing fine details and surface gaps — that can persist even after connectivity changes because the underlying vertex placement/count was wrong. It aims to correct vertex positions and counts jointly, rather than only adjusting connectivity.

**Breakthrough (≤3 sentences):** The authors report TopoRefine leads on all four geometric metrics (Chamfer distance, Hausdorff distance, normal consistency, edge Chamfer distance, Euler error) for outputs from two mesh generators, including MeshFlow, which was unseen during adaptation. Relative to unrefined inputs, they report Hausdorff distance decreases by 18.7% on TaoFlowForge outputs, and Euler error decreases by 29.3% (TaoFlowForge) and 3.9% (MeshFlow), outperforming the MeshFix and PyMeshLab "Close Holes" baselines on geometric fidelity.

**Tools & method (≤3 sentences):** Training uses roughly 900k curated meshes from in-house collections plus the public Objaverse and TexVerse datasets for reconstruction, and about 400k generated–GT pairs built with an internal generator named "TaoFlowForge" for adaptation. Test sets are 300 generated meshes each from TaoFlowForge and MeshFlow, with reference assets excluded from training.

**Limitation (≤3 sentences):** The authors state TopoRefine works best when the generated mesh already preserves the target's overall structure, since the model corrects vertex positions/counts from candidate coarse cells determined by the input vertices rather than proposing new coarse cells for entirely missing components. They report that when inputs have severe structural distortions or lack major components, local vertex refinement has limited ability to recover the target shape.

---

## AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression
- **arXiv:** 2612.05524 · https://arxiv.org/abs/2612.05524
- **Submitted:** 2026-12-03
- **Authors:** Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai
- **Qualifying affiliation(s):** NVIDIA — Song Han, Han Cai (corresponding author, hcai@nvidia.com)
- **Categories:** cs.CV
- **Open release:** code at https://github.com/NVlabs/AnyFlow/tree/main/AnyFlow2.0 and weights ("LoRA Collections") at https://huggingface.co/guyuchao/AnyFlow2-LoRA-Collections, both linked from the project page https://nvlabs.github.io/AnyFlow/2.0.

**Summary (≤3 sentences):** AnyFlow 2.0 is a single-stage diffusion distillation framework for few-step generation, built on a new training objective called distributional trajectory regression (DTR). DTR applies trajectory and distribution supervision to the same on-policy student states, which the authors say narrows the gap between student and teacher state distributions and yields more stable generation than pure velocity regression. The method also adds a parameterized fake score to reduce distribution mixing in standard fake-score estimation.

**Purpose (≤3 sentences):** Prior joint trajectory-and-distribution distillation methods, including the original AnyFlow, still suffer diversity loss in few-step diffusion models, which the authors attribute to insufficient guidance within large transitions and to applying trajectory/distribution supervision to different states. AnyFlow 2.0 aims to preserve teacher dynamics and diversity while correcting this distributional drift.

**Breakthrough (≤3 sentences):** The authors report state-of-the-art data-free distillation results across text-to-image, text-to-video, and omnimodal diffusion models ranging from 5.6B to 33B parameters, outperforming pure trajectory-based, pure distribution-based, and prior joint-distillation baselines. They further report that, when extended to autoregressive video diffusion post-training, AnyFlow 2.0 gives "superior trajectory initialization in video world models and streaming generative rendering."

**Tools & method (≤3 sentences):** The method is evaluated as a data-free distillation technique on diffusion backbones spanning 5.6B–33B parameters, including text-to-image, text-to-video, and omnimodal models. Experiments primarily use a 4-NFE (number of function evaluations) generation setting.

**Limitation (≤3 sentences):** The authors state DTR incurs higher training cost than pure velocity regression because of online training of an auxiliary fake-score model. They also note their experiments primarily evaluate 4-NFE generation and have not systematically studied quality, diversity, and trajectory preservation at more restrictive budgets of 1–2 NFEs, leaving that for future work.

---

## WBench-Long: Benchmarking Interactive World Models from Minute to Hour
- **arXiv:** 2612.05396 · https://arxiv.org/abs/2612.05396
- **Submitted:** 2026-12-03
- **Authors:** Kaining Ying, Hengrui Hu, Siyu Ren, Fengjiao Chen, Xuezhi Cao, Henghui Ding
- **Qualifying affiliation(s):** Meituan — Siyu Ren, Fengjiao Chen (Meituan LongCat Team); FLAG: borderline (Meituan is not on the core tracked list but is a major Chinese tech company with its own large AI research team, comparable in standing)
- **Categories:** cs.CV
- **Open release:** code + dataset — benchmark code at https://github.com/meituan-longcat/WBench (also mirrored on Hugging Face/ModelScope as datasets, including WBench-Long and a "WBench-weights" release for baseline model adapters); project page https://meituan-longcat.github.io/WBench/long/.

**Summary (≤3 sentences):** The paper introduces WBench-Long, a benchmark for evaluating interactive world models over long first-person navigation sessions, covering 840 sessions across 120 environments with durations from one minute to one hour. It uses shared equal-duration inverse-action scripts, local motion estimation to limit accumulated pose-estimation drift, and gated revisit verification to exclude stationary or collapsed rollouts, validated through controlled failure tests and human studies.

**Purpose (≤3 sentences):** Existing benchmarks for interactive world models rarely evaluate interactions beyond several minutes, even though such models must follow navigation commands and preserve spatial memory over long interactions. WBench-Long is built to expose failure modes that only appear over longer horizons.

**Breakthrough (≤3 sentences):** The authors report evaluating 17 open-weight world models and finding three failure modes missed by short-session benchmarks: nearly half of the models reach their native generation limits within minutes and rarely recover earlier places after restarts; of the 9 models that generate continuously for an hour, 6 show a statistically significant rise in rotation error on identical commands (confirmed by optical flow showing loss of turn direction in 3 of them); and revisit success declines with the interval between visits across all architectures, with even the strongest model passing 82.52% of revisits within 2 minutes but only 19.39% beyond 10 minutes.

**Tools & method (≤3 sentences):** The benchmark comprises 840 first-person navigation sessions across 120 environments, scored with equal-duration inverse-action scripts, local-motion-based drift limiting, and gated revisit verification; metrics are validated via controlled failure tests and human studies. The released repository organizes code, dataset, and model adapters per benchmark variant (WBench vs. WBench-Long).

**Limitation (≤3 sentences):** The authors state WBench-Long focuses on camera navigation in synthesized static scenes, excluding dynamic environments and object interactions. They note appearance-based revisit metrics primarily measure place recovery rather than exact viewpoint or content preservation, that geometric closure checks remain sensitive to accumulated camera-motion estimation errors, and that learned visual judges introduce additional uncertainty.

# Near-misses
- 2612.06310 · Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing · off-topic: generic video-editing compute acceleration (feature caching/token reduction for diffusion-based video editors), not 3D/world-model/character-animation/game-engine; affiliations verified as Cornell University (3 authors) and Decart (Kfir Aberman), a startup not on the core tracked-company list.
- 2612.06297 · RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos · off-topic: pure robot social navigation / human-robot interaction (not 3D/world-model/character-animation/game-engine), despite a verified NVIDIA affiliation (Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang, Claudia D'Arpino, Christian Jacobsen, Yashraj Narang, Shalini De Mello, Koki Nagano; Mingfei Chen interned at NVIDIA from University of Washington).
- 2612.06207 · Diffusion-Based View Synthesis Revisited · affiliation unverifiable (no HTML version): the HTML render lists 7 numbered institutions including Texas A&M, 2077AI, Wisconsin–Madison, Google DeepMind, Amazon, Adobe, and Stanford, but the per-author affiliation markers were stripped in conversion (each author's "Affiliation: [" field is empty), so no specific author can be mapped to Google DeepMind/Amazon/Adobe from the HTML; per protocol this was not resolved via the PDF. Otherwise genuinely on-topic (3D novel view synthesis).
- 2612.06153 · Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models · affiliation unverifiable (no HTML version): https://arxiv.org/html/2612.06153 returns 404; the "Google" regex hit on the abs page was a "Google Scholar" chrome link, not an affiliation.
- 2612.05986 · ABot-World-0.5: Reliable Physical Intelligence via Scaling · affiliation unverifiable (no HTML version): the HTML page renders only "ABot-World Team" with no individual author names or institutional affiliations (the 31-author list from arXiv metadata is not reflected in the rendered paper); the "Google" regex hit on the abs page was a "Google Scholar" chrome link, and the only "Alibaba" mentions found in the HTML are a bibliography citation to an Alibaba Cloud blog post, not an author affiliation.
- 2612.05906 · More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions · off-topic: controllable egocentric human-action video generation (not 3D/world-model/character-animation/game-engine in the tracked sense), despite a verified Adobe Research affiliation (Simon Jenni, Fabian Caba Heilbron; Prajwal Gatti and Dima Damen are University of Bristol).
- 2612.05803 · Cosmos as a Few-Shot Robot Learner · off-topic: pure robot-manipulation evaluation (probing a frozen pretrained world model, NVIDIA's Cosmos, as a feature extractor for robot behavior cloning on MetaWorld/Franka Kitchen/Adroit) rather than world-model research itself; no qualifying industry co-author — affiliations are HKU, Shanghai AI Lab (FLAG: borderline), and UPenn, with no NVIDIA co-author on the paper.
- 2612.05695 · ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics · no qualifying industry author: all four authors (Šimon Tibenský, Marek Vančo, Gregor Rozinaj, Radoslav Vargic) are explicitly affiliated with the Slovak University of Technology in Bratislava; the "Meta" regex hit was a false positive on a "Meta Training" subsection heading, not the company.
- 2612.05608 · PRProducer: Automated Video Creation with a Human-Like Creative Workflow · off-topic: general-purpose automated video-editing/production agent system (not 3D/world-model/character-animation/game-engine); affiliations verified as Fudan University and StepFun (FLAG: borderline, a Chinese AI lab), plus Shanghai Jiao Tong University for other co-authors.
- 2612.05511 · ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control · no qualifying industry author: all authors are academic (Nankai University, Computer Vision Center, Macao Polytechnic University, City University of Hong Kong (Dongguan), Jilin University); the "Tencent" regex hit was a false positive from the paper citing Tencent's Hunyuan3D model as a baseline, not an author affiliation.

Verification pass: all 14 ids were checked against their arXiv abstract page (v1 date, withdrawal status, author list, categories) and, where available, the arXiv HTML rendering for the author/affiliation block; company matches from the initial regex screen were independently confirmed or rejected against that affiliation block rather than trusted at face value. Four papers passed with a verified qualifying-company co-author and genuine on-topic match; the rest are listed above as near-misses with the specific reason each was excluded.
