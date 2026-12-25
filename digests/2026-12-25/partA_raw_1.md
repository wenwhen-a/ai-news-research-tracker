## Spatial World Model: Spatially Structured Latent Dynamics and Planning
- **arXiv:** 2612.41156 · https://arxiv.org/abs/2612.41156
- **Submitted:** 2026-12-24
- **Authors:** Chi-Yao Huang, Xiangrui Liu, Sangmin Jung, Aayush Atul Verma, Shlok Mohanty, Duo Lu, Yezhou Yang
- **Qualifying affiliation(s):** Amazon — Sangmin Jung, Yezhou Yang (both also listed with Arizona State University; confirmed via PDF author/affiliation block, superscript 3 = Amazon)
- **Categories:** cs.LG (primary), cs.AI
- **Open release:** none (paper states authors "plan to release the code and experiment configurations in a subsequent version")
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper introduces Spatial World Model (SWM), a latent world model that enforces two geometric properties — orthogonal latent directions and directional ordering matching state transitions — so the latent space spatially mirrors the environment. On top of this structure, the authors build Spatial-Aware Latent Planning (SLP), which uses a goal-directed latent heuristic to search a latent roadmap and chain local world-model predictions into long-horizon plans.
**Purpose (≤3 sentences):** Standard JEPA-style latent world models predict future representations accurately but leave the latent geometry entangled and unstructured, which limits interpretability and makes long-horizon planning harder. SWM aims to give the latent space explicit spatial structure so planners can directly exploit it.
**Breakthrough (≤3 sentences):** The authors report that SLP outperforms comparison planning methods at larger goal offsets and longer execution horizons on the OGBench PointMaze benchmark, and that the learned latent space exhibits the intended spatial/orthogonal structure.
**Tools & method (≤3 sentences):** Built on a JEPA-style predictive latent world model, with orthogonality and directional-ordering constraints on latent transitions; SLP performs goal-directed search over a latent roadmap. Evaluated on OGBench PointMaze.
**Limitation (≤3 sentences):** Evaluation is limited to the PointMaze navigation benchmark, a relatively simple 2D domain, so scalability to higher-dimensional or visually complex environments is untested (observed, not stated). Code and experiment configs are not yet released.

## One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction
- **arXiv:** 2612.41456 · https://arxiv.org/abs/2612.41456
- **Submitted:** 2026-12-24
- **Authors:** Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, Xiang Bai
- **Qualifying affiliation(s):** SeerRay-Lab, Xiaomi — Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan (confirmed via PDF affiliation block); Guan and Wang are credited as Xiaomi interns. FLAG: borderline (Xiaomi — hardware/consumer-electronics company with an AI lab, not on the core gate list)
- **Categories:** cs.CV
- **Open release:** code (https://github.com/H-EmbodVis/Uspace), project page (https://h-embodvis.github.io/Uspace/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents Uspace, an MLLM ("Uspace") that performs streaming spatial reasoning and 3D reconstruction in a single causal pass over video, with per-frame dense-depth and camera-pose prediction heads decoded directly from the model's hidden states. A new module, StreamLink, links each frame to past frames early in the vision encoder to support this streaming setup.
**Purpose (≤3 sentences):** Prior approaches tend to separate 3D reconstruction from language-based spatial reasoning, or process video non-causally/offline; this work targets a single model that does both online, frame by frame.
**Breakthrough (≤3 sentences):** The authors report pose accuracy comparable to CUT3R on Co3Dv2, better video depth than CUT3R on KITTI, a score of 74.2 on VSI-Bench, 96.1% answer-timing accuracy on Stream3D-Bench, and about 33ms per frame on one GPU.
**Tools & method (≤3 sentences):** A causal MLLM with prediction heads for per-frame depth/pose and a StreamLink early-fusion temporal module; evaluated on Co3Dv2, KITTI, VSI-Bench, and Stream3D-Bench.
**Limitation (≤3 sentences):** (observed, not stated) No explicit limitations section was found in the fetched abstract/paper content; reported gains are measured against prior non-streaming or offline reconstruction baselines, so direct streaming-vs-streaming comparisons are narrower.

## PhysFauna: World-Grounded 3D Quadruped Motion Across Species
- **arXiv:** 2612.39975 · https://arxiv.org/abs/2612.39975
- **Submitted:** 2026-12-23
- **Authors:** Yuhan Wu, Jenmy Zhang
- **Qualifying affiliation(s):** Autodesk Research, Toronto — Yuhan Wu (also The University of Tokyo), Jenmy Zhang. FLAG: borderline (Autodesk — not on the core gate list, listed in the tracker's "genuinely unsure" examples)
- **Categories:** cs.CV (primary), cs.GR, cs.RO
- **Open release:** none (project page only; no code/weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PhysFauna is a two-phase framework for recovering 3D quadruped motion in a gravity-aligned world frame from monocular video. An offline optimizer first estimates camera motion and bone lengths, handles balance/contacts, and refines limbs via inverse kinematics, producing a large set of quality-scored trajectories across many species; a Temporal Transformer is then trained on these trajectories plus existing motion-capture data.
**Purpose (≤3 sentences):** Recovering 3D quadruped motion from monocular video in world space is underconstrained, and public mocap data is scarce beyond dogs and horses, limiting prior single-image methods.
**Breakthrough (≤3 sentences):** The authors report better relative foot configuration than the single-image baselines AniMer and 3D-Fauna on a held-out horse test set, and demonstrate retargeting the recovered motion to skinned meshes and using it as tracking targets for physics-based control.
**Tools & method (≤3 sentences):** Phase one: offline optimization producing 20,906 quality-scored trajectories across 23 species. Phase two: a Temporal Transformer trained on these trajectories combined with motion-capture data.
**Limitation (≤3 sentences):** (observed, not stated) Evaluation against single-image baselines is reported only on a held-out horse set in the available abstract/summary, and the approach depends on an offline optimization pipeline to bootstrap its own training data.

# Near-misses
- 2612.41455 · WorldShop: Training-Free Scene Editing for Interactive World Models · no qualifying industry co-author (all three authors are affiliated solely with Virginia Tech per the PDF author block, purely academic); the "Google" pre-screen hit appears to be a Google Scholar sidebar link, not an affiliation
- 2612.41447 · Strongly Language-Centric Causal World Models · no qualifying industry co-author (Stanford University, MBZUAI, and CUHK — purely academic affiliations)
- 2612.41259 · SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model · no qualifying industry co-author (HKU, Peking University, NUS, Renmin University, Beijing Institute of Mathematical Sciences and Applications, Tsinghua — purely academic) and off-topic (a social-media/cascade forecasting simulation model, not a 3D/environment/game/character-relevant world model)
- 2612.41247 · PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction · no qualifying industry co-author (ELLIS Institute Tübingen, Max Planck Institute for Intelligent Systems, Tübingen AI Center, University of Tübingen — purely academic)
- 2612.41052 · PhysBarrier-WM · no qualifying industry affiliation (sole author listed with "A2O Labs," an entity not on the gate list or recognizable as a qualifying/borderline top-tier lab); the ByteDance pre-screen hit is not substantiated anywhere in the paper
- 2612.40964 · MoRA-World: A World Robots Can Practice In · no verifiable qualifying industry affiliation (authors are credited only via an anonymized "World Model Team" in a Contributors section with no institution listed for any name; MiniMax is named only as the vendor of the base model used (MiniMax H3), not as an author affiliation; the "Google" pre-screen hit is not substantiated)
- 2612.40950 · SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos · no qualifying industry co-author (both authors affiliated solely with HKUST, purely academic); the "Google" pre-screen hit appears to be a Google Scholar link, and OpenAI's ChatGPT is credited only as a writing/coding tool, not an affiliation
- 2612.40879 · Applications of world models in autonomous driving · autonomous-driving-only review paper with no game/3D-content/character-animation tie; author affiliations are Tsinghua, Beihang, Tongji, and Renmin universities plus Li Auto Inc. (an automotive company not on the gate list or its borderline examples)
- 2612.40652 · Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model · affiliation unverifiable (no HTML full-text version exists for this paper; only a PDF is offered, and the abstract page lists no affiliation footnotes) and the topic is autonomous-driving-safety-testing specific with no game/3D-content tie
