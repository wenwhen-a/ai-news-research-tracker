## QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning
- **arXiv:** 2612.49114 · https://arxiv.org/abs/2612.49114
- **Submitted:** 2026-12-30 (v1)
- **Authors:** Thomas Bi, Carmelo Sferrazza, Raffaello D'Andrea
- **Qualifying affiliation(s):** Amazon — Carmelo Sferrazza; HTML author block lists his affiliation exactly as "Amazon FAR"
- **Categories:** cs.RO, cs.LG
- **Open release:** none (project page only: https://thomasbi.me/qmimic; no code repo found for QMimic itself)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** QMimic trains a single model-free, off-policy RL policy to track a very large library of humanoid motions (129,514 clips from a dataset the authors call BONES-SEED) using a simulated Unitree G1. The authors report it reaches tracking accuracy comparable to a world-model-based baseline ("MimicNow") while training in about 10 minutes on a single RTX 5090 GPU. The method scales up an off-policy SAC variant and uses a simplified motion sampler rather than backpropagating through a learned world model or differentiable simulator.
**Purpose (≤3 sentences):** The paper aims to show that large-scale humanoid motion tracking does not require a world model or simulator gradients to be fast and accurate. It targets the scalability and simplicity bottlenecks of prior motion-tracking approaches for physically simulated humanoid characters.
**Breakthrough (≤3 sentences):** The authors report that model-free off-policy RL "can do the same" as world-model-based methods on this task, matching MimicNow's accuracy at a fraction of the training time (about 10 minutes on one GPU) across the full 129,514-motion set. They frame this as evidence that the field's recent push toward learned world models for motion tracking is not strictly necessary.
**Tools & method (≤3 sentences):** The method (QMimic) builds on an off-policy SAC-family algorithm ("HE-FastSAC") combined with a simplified motion-sampling scheme, trained on a simulated Unitree G1 humanoid. It is evaluated against MimicNow, a world-model-based tracking method, on the BONES-SEED motion dataset.
**Limitation (≤3 sentences):** The paper does not demonstrate deployment on physical hardware in the fetched materials; all reported results are in simulation (observed, not stated). The comparison is limited to one world-model baseline (MimicNow) and one robot embodiment (Unitree G1) (observed, not stated).

## A Unified 3D Generation Model for the Agent Era
- **arXiv:** 2612.49085 · https://arxiv.org/abs/2612.49085
- **Submitted:** 2026-12-30 (v1)
- **Authors:** Jianfeng Xiang, Sicheng Xu, Ruicheng Wang, Zelong Lv, Yue Dong, Jiaolong Yang
- **Qualifying affiliation(s):** Microsoft — affiliation block lists "Microsoft Research" for Jianfeng Xiang, Sicheng Xu, Ruicheng Wang, Zelong Lv, Yue Dong, and Jiaolong Yang (alongside Tsinghua University and USTC for some authors); footnote states "Work done during internship at Microsoft Research."
- **Categories:** cs.CV
- **Open release:** none confirmed from the fetched page (project page: https://microsoft.github.io/TRELLIS.3; no explicit code/weights release statement found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents TRELLIS.3, described as a unified 3D generative foundation model that separates model training from downstream workflow design. It casts operations like shape generation, surface refinement, region completion, and geometry editing as conditional geometry generation over a spatial domain, using a VAE-free, local-global Diffusion Transformer with flow matching on a surface-displacement field. The authors report state-of-the-art image-to-3D generation quality and show agents composing the model's capabilities into workflows such as high-resolution asset generation, scene generation, and multi-turn editing.
**Purpose (≤3 sentences):** The work targets fragmentation in 3D generation pipelines, where different tasks (generation, refinement, completion, editing) typically require separate specialized models. It aims to provide one foundation model whose capabilities can be flexibly composed by agents into varied 3D content workflows.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art image-to-3D generation quality from a single unified model rather than task-specific pipelines. They frame the model's design — unifying many 3D operations as conditional geometry generation in a shared spatial domain — as what enables agent-composable workflows (high-resolution asset generation, scene generation, multi-turn editing).
**Tools & method (≤3 sentences):** TRELLIS.3 uses a VAE-free, local-global Diffusion Transformer architecture applying flow matching to a surface-displacement field representation of 3D geometry. This lets the same backbone be conditioned differently to perform generation, refinement, completion, and editing.
**Limitation (≤3 sentences):** The fetched materials do not state explicit limitations of the model (e.g., failure modes, resolution ceilings, or runtime cost) (observed, not stated). No code or weights release was confirmed from the pages fetched, limiting independent verification of the reported results (observed, not stated).

## CodeDrive: An Agentic Code World Model for Autonomous Driving
- **arXiv:** 2612.48247 · https://arxiv.org/abs/2612.48247
- **Submitted:** 2026-12-30 (v1)
- **Authors:** Zengmao Wang, Wei Gao, Shuhan Sheng, Kaicheng Zhang, Run Wang, Qian Zhang, Guoli Wang
- **Qualifying affiliation(s):** Horizon Robotics — Run Wang, Qian Zhang, Guoli Wang (listed as "Affiliation: Horizon Robotics"); Zengmao Wang lists Horizon Robotics among three affiliations. FLAG: borderline (Horizon Robotics is not on the core tracked list but is a top-tier, publicly listed autonomous-driving/AI-chip company comparable in scale to core-list hardware/AI firms).
- **Categories:** cs.CV, cs.AI
- **Open release:** code/weights/data (stated as planned: abstract says "We will release our code, model weights, and data"; project page: https://wzm206.github.io/CodeDrive — not yet released at time of writing)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** CodeDrive is an editable driving world model that separates 3D scene representation (via executable "scene code" specifying object positions, shapes, and motion) from pixel-level video rendering. A multimodal LLM extracts semantic observations from driving logs and refines the 3D layout using cross-view projection error, while a generative renderer turns edited scene code into matching driving videos. The authors report more accurate, token-efficient scene reconstruction than direct layout editing, and the lowest FVD-16 scores on nuScenes among methods fine-tuned only on public data.
**Purpose (≤3 sentences):** The paper targets the difficulty of controllably editing driving-scene world models — e.g., to create counterfactual layouts, trajectories, or viewpoints — when 3D structure and pixel appearance are entangled in a single generative model. It aims to make such edits both accurate and computationally efficient.
**Breakthrough (≤3 sentences):** The authors report that decoupling 3D world representation from pixel rendering yields more accurate scene reconstruction using fewer tokens than editing layouts directly in a monolithic model. They also report the lowest FVD-16 video-generation-quality score on nuScenes, at both 6-second and 10-second horizons, among models fine-tuned only on public data.
**Tools & method (≤3 sentences):** The method uses an executable "scene code" representation for 3D layout, a multimodal LLM to extract semantic observations from driving logs, and cross-view projection error to refine the 3D layout; a separate generative model (built on a renderer the authors call SolarRenderer) converts edited scene code into driving videos. It is evaluated on the nuScenes dataset.
**Limitation (≤3 sentences):** As of the fetched page, code, weights, and data are only promised for future release, not yet available, limiting independent verification (observed, not stated). The paper does not report results beyond nuScenes in the fetched material, so generalization to other driving datasets is untested (observed, not stated).

## PHOIR: Point-Based Hand-Object Interaction Reconstruction in World Space from Egocentric Videos
- **arXiv:** 2612.48124 · https://arxiv.org/abs/2612.48124
- **Submitted:** 2026-12-30 (v1)
- **Authors:** Jiahe Zhu, Boyao Zhou, Shunyuan Zheng, Yujun Shen, Jing Tian, Xun Cao, Hao Zhu
- **Qualifying affiliation(s):** Ant Group — Yujun Shen (and co-listed for Jiahe Zhu, Boyao Zhou, Shunyuan Zheng), affiliation text "Affiliation: Nanjing University Ant Group"; Yujun Shen's listing carries no internship marker (the paper's internship footnote applies to a subset of authors, not to Yujun Shen). FLAG: borderline (Ant Group is not on the core tracked list but is a top-tier industrial AI research lab in the Alibaba ecosystem, comparable to core-list companies such as Alibaba).
- **Categories:** cs.CV
- **Open release:** none confirmed (project page: https://zjh21.github.io/PHOIR/; no explicit code/data release statement found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PHOIR reconstructs 3D hand-object interactions in world space from monocular egocentric video without the heavy test-time optimization used by prior methods. It builds on a 3D reconstruction foundation model, using a transformer to predict hand landmarks and complete partial object points into topology-consistent point clouds, yielding closed-form 6-DoF object poses and efficient MANO hand-model fitting. The authors also introduce a synthetic dataset, SynEgoHOI, built via an automated pipeline.
**Purpose (≤3 sentences):** The paper addresses the slowness and fragility of optimization-heavy pipelines for recovering 3D hand-object interaction from egocentric video. It aims for a fast, feed-forward alternative that still achieves accurate world-space reconstruction.
**Breakthrough (≤3 sentences):** The authors report being more than an order of magnitude faster than optimization-heavy baselines. They also report superior zero-shot accuracy on the ARCTIC and HO-Cap benchmarks, attributing this to the closed-form object pose estimation enabled by topology-consistent point completion.
**Tools & method (≤3 sentences):** The method builds on a 3D reconstruction foundation model and adds a transformer that predicts hand landmarks and completes partial object point clouds into a topology-consistent form, from which 6-DoF object poses are solved in closed form; MANO hand models are then fit efficiently. Training/evaluation data includes the newly introduced synthetic SynEgoHOI dataset plus zero-shot tests on ARCTIC and HO-Cap.
**Limitation (≤3 sentences):** No code or dataset release was confirmed from the fetched pages beyond a project page link, limiting independent verification (observed, not stated). The method's reliance on a pretrained 3D reconstruction foundation model means its accuracy is bounded by that model's own limitations (observed, not stated).

## RigSDF: Real-Time Signed Distance Fields for Skinned Articulated Rigs
- **arXiv:** 2612.48117 · https://arxiv.org/abs/2612.48117
- **Submitted:** 2026-12-30 (v1)
- **Authors:** Hunor Laczkó, Meysam Madadi, Sergio Escalera, Hugo Bertiche Argila, Thabo Beeler
- **Qualifying affiliation(s):** Google — Hugo Bertiche Argila and Thabo Beeler ("Affiliation: Google Affiliation: US"); Hunor Laczkó also lists a Google affiliation alongside Universitat Autònoma de Barcelona
- **Categories:** cs.CV
- **Open release:** none confirmed (project page: https://hunorlaczko.github.io/RigSDF/; paper licensed CC BY-NC-SA 4.0, no code/data release found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** RigSDF learns a real-time signed distance field for a skinned articulated character rig, trained only on posed rig meshes sampled within per-joint angle ranges, so it needs no 3D scans, registrations, or motion capture. At inference it queries the field directly from shape and pose parameters without rebuilding a mesh or spatial tree, using compact per-part networks and predicted part bounding boxes to skip unnecessary evaluations. The authors report it improves near-surface distance and gradient accuracy over VolumetricSMPL while running faster, including against a GPU BVH baseline.
**Purpose (≤3 sentences):** The paper targets the need for fast, accurate implicit surface queries on rigged, skinned characters for use cases like grasping, self-penetration resolution, and cloth draping, without requiring captured 3D scan data for supervision. It aims to make the rig itself sufficient training signal for a real-time SDF.
**Breakthrough (≤3 sentences):** The authors report that using only posed rig meshes as supervision — "using only the rig itself as supervision" — is enough to learn an SDF that beats a scan-trained baseline (VolumetricSMPL) on near-surface distance and gradient accuracy. They also report faster batched uniform distance queries than both that baseline and a GPU BVH.
**Tools & method (≤3 sentences):** The method folds pose-dependent weights into compact per-part neural networks and uses predicted part bounding boxes to skip evaluating most parts for a given query, enabling direct SDF queries from shape and pose without mesh or tree reconstruction. It is compared against VolumetricSMPL (trained on the same data) and a GPU BVH-based baseline, and demonstrated on grasping, self-penetration resolution, and cloth draping.
**Limitation (≤3 sentences):** No code or model release was found beyond a project page, limiting independent verification of the speed/accuracy claims (observed, not stated). The evaluation is centered on rig-based characters within the tested angle ranges used for training sampling; generalization outside those ranges is not reported in the fetched material (observed, not stated).

# Near-misses
- 2612.48625 · Beyond Raw Simulation FPS: Durable Multi-Solver Physics-State Production on Multi-GPU Nodes · off-topic (multi-GPU physics-simulation data-production infrastructure for robot learning, not 3D content/generation, world models, character animation, or game engines); sole author affiliation is Huawei Inc., China
- 2612.48619 · Prediction Error Is Not Change: What Teaches a World Model to Notice That the World Changed · no genuine industry affiliation found — author Aman Chadha lists "Google, USA" but with an explicit disclaimer footnote "Work done outside role at Google"; remaining co-authors are academic/independent (Indian AI Research Organisation, independent researcher, Canva, UC Berkeley)
- 2612.48464 · Successor Targets for Representation Alignment in Decoder-Free World Models · no industry affiliation found (all authors academic: Universität Ulm, Vrije Universiteit Amsterdam, German Aerospace Center (DLR))
- 2612.48252 · Test-Time Morphology Adaptation for Shared Model-Based Control · no industry affiliation found (all authors at Fudan University)
