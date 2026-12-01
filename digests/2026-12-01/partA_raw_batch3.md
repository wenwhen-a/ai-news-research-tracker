## Bootstrap Once, Then Update Conservatively: Simplifying State-based Online 3D Reconstruction
- **arXiv:** 2611.39108 · https://arxiv.org/abs/2611.39108
- **Submitted:** 2026-11-28
- **Authors:** Lei Zhou, Haoyu Wu, Akshat Dave, Dimitris Samaras
- **Qualifying affiliation(s):** Amazon — Haoyu Wu
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies state-based online 3D reconstruction models that keep a persistent memory combining multi-view information from past frames to predict the current one. It proposes BootCon ("Bootstrap Once, Then Update Conservatively"), which applies a full-weight update only once to initialize a scene-conditioned memory, then uses one small constant weight for all later updates. A heuristic sets that constant weight to the ratio of training context length to inference context length.
**Purpose (≤3 sentences):** Recent methods adapt the memory-update weight at test time, but they change both the average weight and how it varies across frames/components at once, so the authors ask how much of the reported gain actually comes from the adaptive modulation itself.
**Breakthrough (≤3 sentences):** The authors report that setting the constant weight to the average weight of prior adaptive methods recovers most of those methods' improvement, and that with the training/inference context-length heuristic, BootCon outperforms the adaptive methods on all tested tasks by primary metrics, without any adaptive modulation.
**Tools & method (≤3 sentences):** The method builds on pretrained online-reconstruction backbones, using released checkpoints from CUT3R and ZipMap and scoring routines released with FILT3R as points of comparison.
**Limitation (≤3 sentences):** The paper excerpt available does not state explicit limitations beyond the ablation's own scope; (observed, not stated) the constant-weight heuristic was validated against a specific set of adaptive baselines and backbones, so its generality beyond those is unconfirmed from the abstract alone.

## MultiControl: A Geometry-Aware Multi-Agent Egocentric Video World Model with 3D Full-Body Pose Control
- **arXiv:** 2611.38893 · https://arxiv.org/abs/2611.38893
- **Submitted:** 2026-11-28
- **Authors:** Sina Mokhtarzadeh Azar, Enrico Pallotta, Sina Raoufi, Lars Doorenbos, Serdar Ozsoy, Umar Iqbal, Juergen Gall
- **Qualifying affiliation(s):** NVIDIA — Umar Iqbal (affiliation block lists University of Bonn, Lamarr Institute, and NVIDIA)
- **Categories:** cs.CV
- **Open release:** none (project page with result videos only: https://cvg-bonn.github.io/MultiControl — no code/weights/interactive demo stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper introduces MultiControl, described by the authors as the first multi-agent egocentric video world model with 3D full-body pose control. It uses cross-view attention blocks with URoPE geometric positional embeddings to keep multiple agents' views consistent, plus a "Body-Ray" branch that conditions each view on the 3D joints of the other agents.
**Purpose (≤3 sentences):** Existing video world models generate and explore new environments from a single agent's perspective and do not account for other agents sharing the same space.
**Breakthrough (≤3 sentences):** The authors report that MultiControl outperforms compared multi-agent baselines in visual quality and in reproducing other agents' poses across views, measured with a new counterfactual pose-edit evaluation they propose.
**Tools & method (≤3 sentences):** The training recipe lets one model handle a variable number of agents, any available number of context views, and work with or without a given full-body pose; the paper cites Project Aria and Nymeria as data sources.
**Limitation (≤3 sentences):** No explicit limitations section was visible in the fetched excerpt; (observed, not stated) the approach depends on multi-view egocentric capture data with 3D pose annotations (e.g. Project Aria/Nymeria-style data), which may constrain generalization to other capture setups.

## GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars
- **arXiv:** 2611.38753 · https://arxiv.org/abs/2611.38753
- **Submitted:** 2026-11-28
- **Authors:** Shuling Zhao, Andrew Hung, Boyao Zhou, Dan Xu
- **Qualifying affiliation(s):** Ant Group — Shuling Zhao, Boyao Zhou; FLAG: borderline — Ant Group
- **Categories:** cs.CV
- **Open release:** none (project page with video results: https://shaelynz.github.io/gaublend_project/ — no code/weights stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper addresses reconstructing an animatable 3D head avatar from a single image. It proposes GauBlend, a one-step diffusion model that generates a canonical Gaussian avatar together with a dynamic appearance-blending basis, which is blended with a driving expression code to capture expression-dependent detail.
**Purpose (≤3 sentences):** Existing feed-forward one-shot methods struggle to model detailed, expression-dependent appearance, which the authors say leads to stiff expressions and slow animation.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art results on one-shot feed-forward animatable head reconstruction and animation, rendering at 114 FPS.
**Tools & method (≤3 sentences):** The method places a 3D Gaussian avatar representation inside a 2D diffusion pipeline so it can be generated, animated, and rendered during training (allowing 2D supervision with 3D consistency), adds pixel-aligned Gaussian regularization, and uses a two-stage training strategy.
**Limitation (≤3 sentences):** No explicit limitations were visible in the fetched excerpt; (observed, not stated) the method is evaluated in the one-shot, single-image setting, so fidelity relative to multi-view or video-driven reconstruction approaches is not addressed in the abstract.

## Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation
- **arXiv:** 2611.38678 · https://arxiv.org/abs/2611.38678
- **Submitted:** 2026-11-28
- **Authors:** Jingyang Ou, Ziheng Chen, Hongzhou Zhu, Liangyu Yuan, Yicheng Ji, Wenbo Su, Bo Zheng, Chongxuan Li
- **Qualifying affiliation(s):** Alibaba Group — Jingyang Ou (internship at Alibaba Group), Bo Zheng and co-authors per the paper's "Alibaba Group" affiliation listing
- **Categories:** cs.CV, cs.AI, cs.LG
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper addresses distillation of few-step autoregressive (causal) video world models, which are usually distilled via Distribution Matching Distillation (DMD) from bidirectional teachers that don't match the causal student's generation order. It proposes Causal Self Forcing (CSF), where a Diffusion-Forcing causal teacher scores on-policy student rollouts under a heavily noised history instead of a clean, drifted context.
**Purpose (≤3 sentences):** Causal teachers avoid the bidirectional/causal mismatch but have historically produced weaker distilled students, a gap usually attributed to the teacher's own sampling errors accumulating during generation; the authors argue this is avoidable because in DMD the teacher only scores, it never generates.
**Breakthrough (≤3 sentences):** Built on Wan2.2-5B, the authors report that the few-step CSF student outperforms matched baselines using either bidirectional or causal teachers, surpasses its own multi-step teacher, and that its advantage grows for minute-long generation, where it matches or exceeds much larger world models.
**Tools & method (≤3 sentences):** The method masks rather than propagates rollout errors by scoring student rollouts under heavily noised history with a Diffusion-Forcing teacher, built on the Wan2.2-5B backbone within a DMD-style distillation framework.
**Limitation (≤3 sentences):** No explicit limitations section was visible in the fetched excerpt; (observed, not stated) results are reported specifically on the Wan2.2-5B backbone, so transfer to other base models is not confirmed from the abstract.

## Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models
- **arXiv:** 2611.38657 · https://arxiv.org/abs/2611.38657
- **Submitted:** 2026-11-28
- **Authors:** Yuhao Yan, Honghua Dong, Guo An, Zijing Wu, Qi Tian
- **Qualifying affiliation(s):** Huawei — Honghua Dong, Guo An, Qi Tian (Yuhao Yan's internship was at Huawei); FLAG: borderline — Huawei
- **Categories:** cs.AI (ACM classes I.2.6, I.2.10, I.2.8)
- **Open release:** code — https://github.com/yuhaoyan04/scaling-to-adapt
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies how visual world models can adapt when deployment dynamics differ from training, since changed dynamics can alter an action's outcome without being visible in the current observation. It frames adaptation as "amortized": pretraining teaches the model to use a set of observed transitions as in-context evidence to infer dynamics, and deployment reuses this ability with frozen weights.
**Purpose (≤3 sentences):** The authors investigate whether more pretraining compute and more in-context transitions actually improve a frozen model's ability to adapt to unseen combinations of familiar dynamics mechanisms.
**Breakthrough (≤3 sentences):** The authors report that, across the smallest to largest compute budgets tested, the advantage of using 256 context transitions over no context grows by 34.5 to 75.7 percentage points in prediction accuracy, with minimum training loss following a decreasing power law over the compute range tested.
**Tools & method (≤3 sentences):** Two controlled environments were used, with model sizes and data amounts chosen by training loss at fixed compute budgets, then evaluated on unseen combinations of familiar mechanisms; code and reproduction instructions are released on GitHub.
**Limitation (≤3 sentences):** The authors state that lower prediction loss does not guarantee higher navigation success, and suggest compositional overfitting and limitations in decoding and goal scoring as contributing factors to this gap.

## BFA-WAM: Bridging Future Motion and Robot Action Generation
- **arXiv:** 2611.38496 · https://arxiv.org/abs/2611.38496
- **Submitted:** 2026-11-28
- **Authors:** Fengyuan Liu, Fu Rong, Shaoyu Chen, Hui Sun, Qian Zhang, Lefei Zhang
- **Qualifying affiliation(s):** Horizon Robotics — Shaoyu Chen, Hui Sun, Qian Zhang; FLAG: borderline — Horizon Robotics
- **Categories:** cs.CV, cs.RO
- **Open release:** code — https://bfa-wam.github.io/
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes BFA-WAM, a world-action model (WAM) for robot action generation that adds explicit future-motion supervision and world-conditioned action refinement on top of standard appearance-focused world-model prediction. Action queries jointly attend to current RGB features and future features supervised by optical flow ("RGB-flow fusion"), and a "world-conditioned modulation" branch turns summarized current/future features into layer-wise shifts, scales, and gates shared across action positions.
**Purpose (≤3 sentences):** The authors argue that appearance-focused future-frame prediction supervises motion only indirectly, and that standard token-wise attention does not explicitly convert world information into shared modulation of action updates.
**Breakthrough (≤3 sentences):** The authors report that a single world-model forward pass at inference provides both the attention cache and the modulation residuals reused throughout action denoising, avoiding the need to decode future frames or estimate optical flow online, and report strong performance across multiple robot-manipulation benchmarks.
**Tools & method (≤3 sentences):** The world model jointly predicts future RGB frames and optical flow, with an added one-step flow-reconstruction objective; code is released at the project's GitHub Pages site.
**Limitation (≤3 sentences):** No explicit limitations were stated in the fetched excerpt; (observed, not stated) the future-motion branch's benefit is tied to the quality of the optical-flow supervision used during training.

# Near-misses
- 2611.38921 · Closed-form Action Projection for Constrained World Model Planning in Robotics · affiliation unverifiable — paper is marked "Anonymous Authors, paper under double-blind review" on its own project page, and the HTML author list shows a placeholder-looking "XYZ Embodied AI" affiliation with no confirmable real company; other listed affiliations (Istanbul Technical University, Nanyang Technological University, Singapore Management University) are academic.
- 2611.38492 · Multitask Adaptation of World Model with Capabilities Retention · academic-only — authors affiliated with Johns Hopkins University and Arizona State University; no industry co-author found.
- 2611.38456 · Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects? · off-topic — the paper is an evaluation methodology for subject fidelity in general subject-driven video generation, not genuinely a 3D/world-model/character-animation/game-engine paper.
- 2611.38266 · Escaping the One-Step Trap: Temporal Shortcuts and Stopped-Option Semigroups for Jumpy World Models · no qualifying affiliation — authors affiliated with University of Cambridge, HKUST, and "Models2 AI Lab," none of which is a recognized top-tier industry lab on the qualifying list.
- 2611.38246 · Less Noise, More Motion: Revisiting Human Motion Diffusion · affiliation unverifiable (no HTML version) — https://arxiv.org/html/2611.38246 returns 404.
- 2611.38206 · WIS3R: Watermarking Images with Zero-Shot Survival across 3D Reconstructors · academic-only — authors affiliated with Technical University of Crete and CYENS Centre of Excellence; no industry co-author found.
- 2611.38065 · Anisotropic Feature Caching for Training-Free Long Video Generation · off-topic — a training-free acceleration/caching technique for general long-video diffusion generation, not specific to 3D, world models, character animation, or game engines.
- 2611.38033 · Watch, Don't Glance: A Procedurally Generated Video Benchmark for Temporal Geometric and Physical Reasoning · off-topic — a VLM benchmark for general temporal/physical/geometric reasoning aimed at robotics perception, not itself a 3D/world-model/character-animation/game-engine paper.
- 2611.38023 · When Do Composition Errors Change Decisions? Order Effects in Frozen Representations and World Models · affiliation unverifiable (no HTML version) — https://arxiv.org/html/2611.38023 returns 404; single-author paper with no stated industry affiliation found.
