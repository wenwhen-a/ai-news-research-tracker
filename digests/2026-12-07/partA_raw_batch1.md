## Re-Aim: Correcting Trajectory Drift in Frozen Video World Models
- **arXiv:** 2612.07976 · https://arxiv.org/abs/2612.07976
- **Submitted:** 2026-12-04 (v1)
- **Authors:** Alican Karaomer, Yordanka Velikova, Liming Kuang, Luca Collorone, Sarah Parisot, Mert Kiray, Weihang Li, HyunJun Jung, Benjamin Busam, and others (16 authors total; TU Munich / MCML, with LG and Microsoft co-authors)
- **Qualifying affiliation(s):** Microsoft, UK — Sarah Parisot
- **Categories:** cs.CV
- **Open release:** none found (no project page, GitHub, or code link listed on the arXiv page)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper shows that camera-controlled video world models frequently drift from their commanded camera paths, and that standard trajectory-alignment evaluation hides 75–95% of this position error across six released models. It introduces Re-Aim, a training-free closed-loop controller that re-estimates the realized camera pose after each generated chunk and corrects subsequent commands toward the intended trajectory, using an online motion-response gain to compensate for generators that overshoot.

**Purpose (≤3 sentences):** Frozen video world models are increasingly used for long-horizon scene exploration, but their camera control is unreliable, and existing benchmarks mask the drift rather than exposing it. The authors aim to make camera control measurably and practically more accurate without retraining the underlying generator.

**Breakthrough (≤3 sentences):** The authors report that Re-Aim reduces camera-position error on all eight tested world models, by factors of 3–18x on five of them, while generally improving viewpoint agreement with reference views, using an independent pose estimator for evaluation. They describe closed-loop camera feedback as "an effective and broadly applicable approach" for improving controllability of frozen generators.

**Tools & method (≤3 sentences):** Re-Aim is plug-and-play and training-free: it wraps a frozen video world model, estimates realized pose per generated chunk, and feeds a corrective command back into the next generation step. Evaluation spans eight released camera-controlled world models and an independent pose-estimation pipeline rather than the generator's own self-reported trajectory.

**Limitation (≤3 sentences):** The method is a post-hoc corrective wrapper rather than a fix to the underlying generator, so it is bounded by what each frozen model is physically capable of producing. The paper itself notes that standard trajectory-alignment metrics can mask real drift, implying remaining uncertainty in how well any metric captures true controllability.

## Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds
- **arXiv:** 2612.07009 · https://arxiv.org/abs/2612.07009
- **Submitted:** 2026-12-04 (v1)
- **Authors:** Yi-Hua Huang, Peter Hedman, Tuotuo Li, Ziyi Yang, Jan-Michael Frahm, Johannes Kopf, Xiaojuan Qi
- **Qualifying affiliation(s):** Meta — Peter Hedman, Tuotuo Li, Jan-Michael Frahm, Johannes Kopf (Yi-Hua Huang also affiliated with University of Hong Kong)
- **Categories:** cs.CV
- **Open release:** project page only — https://yihua7.github.io/OnTo-website/ (no GitHub/code or weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents "Onto," a system that builds a 3D geometric scaffold before rendering, then conditions a causal, few-step video renderer on that scaffold to produce persistent, navigable video worlds. Generated appearance is stored in memory attached to the scene and to moving objects, and retrieved when the camera revisits a location, so the world stays consistent rather than being regenerated from scratch.

**Purpose (≤3 sentences):** Interactive video worlds for self-driving, embodied AI, and entertainment need controllable navigation, persistent appearance, and dynamic environments, but existing camera-conditioned video models drift from commanded paths (especially on turns) and render inconsistent results on revisits. The paper aims to fix both the controllability and persistence problems at once by generating "being before seeing" — building geometry first.

**Breakthrough (≤3 sentences):** The authors report more precise camera tracking and more consistent scene revisits than both causal video-model baselines and other scaffold-based baselines. The scaffold doubles as a shared interface for user actions, physics, and game logic, and the system supports dynamic elements like fluids, fire, and smoke. They also introduce "Scene Harness," an outdoor authoring tool that can build a 500m scaffold tile in under five minutes on average.

**Tools & method (≤3 sentences):** Scaffolds can be instantiated from a single photo, a text prompt, real-world captures, or existing game engines, then rendered with a causal few-step video diffusion model conditioned on the scaffold and a persistent memory store. The memory records RGB appearance tied to scene/object geometry and is retrieved on revisit rather than regenerated.

**Limitation (≤3 sentences):** The paper does not claim fully photorealistic unbounded worlds; it is explicitly scaffold-dependent, so quality is tied to how well the geometric scaffold represents the target scene. (Specific quantitative failure cases were not surfaced in the fetched abstract/summary.)

## CodeV: Taming Video Generation via Agentic Coding
- **arXiv:** 2612.07890 · https://arxiv.org/abs/2612.07890
- **Submitted:** 2026-12-04 (v1)
- **Authors:** Longbin Ji, Wenxue Li, Kaifei Wang, Yujia Zhang, Jiaqi Xu, Songlian Li, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- **Qualifying affiliation(s):** Tencent — Online Video BU (listed as the paper's institutional affiliation for the author group)
- **Categories:** cs.CV
- **Open release:** none found (no project page/GitHub link surfaced on the arXiv page)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** CodeV combines code-driven spatiotemporal proxy generation with diffusion-based video synthesis: an agentic system writes code to construct accurate 3D/scene proxies (via hierarchical agent orchestration and constraint-aware iterative refinement), which a generalized proxy renderer then converts into realistic video. The authors also introduce CodeVid-Bench, a benchmark combining action, camera, and scene-state constraints to test fine-grained directorial control.

**Purpose (≤3 sentences):** Current video generation models struggle to satisfy precise, simultaneous constraints on action, camera movement, and scene state — the kind of fine-grained directorial control needed for controllable video/3D content creation. CodeV aims to give generation agentic, programmatic control over the underlying scene structure before rendering.

**Breakthrough (≤3 sentences):** The authors report that CodeV outperforms state-of-the-art open-source video generation models and approaches leading closed-source models on constraint satisfaction, motion quality, and scene-state consistency, as measured on their new CodeVid-Bench.

**Tools & method (≤3 sentences):** The pipeline uses hierarchical agent orchestration to generate code that builds spatiotemporal proxies of varying geometric complexity, plus a generalized proxy renderer trained across those proxies, and constraint-aware iterative refinement to correct the proxy before final video synthesis. Evaluation uses the newly introduced CodeVid-Bench.

**Limitation (≤3 sentences):** The paper's own framing concedes CodeV still trails the best closed-source systems rather than surpassing them outright ("approaches" rather than exceeds). No further acknowledged limitations were available from the fetched abstract.

## FOCUS: Fixation from Omnidirectional Capture of Unconstrained Subjects
- **arXiv:** 2612.06670 · https://arxiv.org/abs/2612.06670
- **Submitted:** 2026-12-04 (v1)
- **Authors:** Moneish Kumar, Andrew Saba, Angelina Mitchell, Casey Fitzgerald, Claire McLean, Makenzie Meendering, Tristan Neil Rowdy Swartz, Miles Levrio, Jacob Sandakly, Steven Krenn, Vasu Agrawal, Michael Zollhoefer (12 authors)
- **Qualifying affiliation(s):** Meta Reality Labs — all 12 authors
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** FOCUS is a method for adding per-eye 3D gaze labels to existing multi-view capture datasets of people (such as Meta's AVA-256 codec-avatar dataset) without requiring subject-specific calibration against a known target. It triangulates iris keypoints from modern iris detectors into 3D gaze rays, then calibrates per-subject offsets using "fixation anchors" (known 3D points such as camera centers) without knowing in advance which anchor was fixated.

**Purpose (≤3 sentences):** Large multi-view human-capture datasets used for digital-human/avatar work have detailed eye footage but no ground-truth gaze labels, limiting their use for training gaze-aware avatar and animation models. FOCUS aims to retrofit accurate 3D gaze annotations onto such datasets cheaply, without a dedicated calibration session per subject.

**Breakthrough (≤3 sentences):** The authors report the lowest mean angular gaze error among the geometric and pretrained appearance-based baselines they evaluated, with a learned refinement model (pretrained on VR eye-tracker data, fine-tuned on 36 labeled AVA-256 subjects) giving the largest gains at extreme gaze angles.

**Tools & method (≤3 sentences):** The pipeline matches observed fixations to nearby known 3D anchors, fits a per-subject offset between the optical and visual axes, and refines the resulting rays with a model pretrained on VR eye-tracker data and fine-tuned on 36 AVA-256 subjects. Evaluation is against geometric and pretrained appearance-based gaze baselines.

**Limitation (≤3 sentences):** The refinement model's fine-tuning set is small (36 labeled subjects), and the method depends on the presence of known fixation anchors (e.g., calibrated camera rigs) in the capture setup. No further acknowledged limitations were available from the fetched summary.

## Efficient Latent Planning with Pretrained Encoders
- **arXiv:** 2612.06637 · https://arxiv.org/abs/2612.06637
- **Submitted:** 2026-12-03 (v1)
- **Authors:** Yuchen Fang, Roger Hsiao, James Demmel, Javad Lavaei
- **Qualifying affiliation(s):** NVIDIA — Roger Hsiao (other authors UC Berkeley)
- **Categories:** cs.CV (primary); cs.AI, cs.LG, cs.RO
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper introduces "Frozen Eyes," which compresses dense patch features from a frozen pretrained visual encoder (e.g., DINOv2, V-JEPA 2) into a single 192-dimensional state, then trains only a lightweight task-specific adapter and action-conditioned predictor on reward-free interaction data for latent planning. The backbone itself is never fine-tuned.

**Purpose (≤3 sentences):** Latent planning for robot manipulation and navigation typically requires propagating dense patch-level features or fine-tuning large pretrained encoders, which is slow and compute-heavy. The authors aim to show a much cheaper alternative — a compact frozen-encoder state — still supports effective planning.

**Breakthrough (≤3 sentences):** On Push-T with a DINOv2 ViT-S backbone, the authors report a 90.0% success rate with sub-second planning latency and much faster training than compared baselines, and they report good performance on long-horizon navigation using V-JEPA 2 states.

**Tools & method (≤3 sentences):** The method freezes the visual backbone and trains only a small adapter plus an action-conditioned latent predictor on reward-free interaction data, tested against DINOv2 and V-JEPA 2 encoders on Push-T and long-horizon navigation tasks.

**Limitation (≤3 sentences):** The authors acknowledge the method still struggles with precise spatial tasks like cube manipulation, though they report that adapter choice and offline color augmentation narrow (but do not close) this gap.

# Near-misses
- 2612.07966 · A Simple World Action Model · off-topic/borderline — Adobe affiliation is real (author interned at Adobe; paper lists "UCSD Adobe"), but the paper's actual content is a robot-action-regression method (predicting manipulation actions from frozen visual features, tested on LIBERO/RoboTwin/real-robot grasping) that explicitly removes video/future-frame generation; it is a robotics policy-learning paper using "world action model" terminology rather than a 3D/world-model-generation, character-animation, or game-engine paper.
- 2612.07941 · Denoising Predictive Coding: End-to-End Generative World Models · academic-only — authors are from KAIST, POSTECH, and NYU only; "Waymo" in the regex hit is just the dataset name used for driving experiments, not an author affiliation. No qualifying industry co-author found.
- 2612.06916 · SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration · off-topic — Samsung Research America affiliation is real (3 of 4 authors, FLAG: borderline-qualifying company), but the paper's subject is zero-shot video restoration/enhancement (low-light, super-resolution) that merely uses novel-view synthesis internally; it is not a 3D-generation, world-model, character-animation, or game-engine paper.
- 2612.07585 · UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes · false positive / academic-only — all seven authors are from Nanyang Technological University, Zhejiang University, and Monash University; the "Google" regex hit was not an affiliation (no Google Scholar or company link found tied to authors). On-topic (3D) but no qualifying industry co-author.
- 2612.07166 · 3D gaussian splatting in construction - fundamentals and applications · off-topic + academic-only / false positive — a PRISMA systematic literature review of 3DGS use in construction/BIM/cultural-heritage; authors appear to be university-affiliated (e.g., TUM/Cologne-area institutions) with no qualifying industry co-author found, and "Google" was not a real affiliation hit. Also off-topic relative to the tracker's 3D/world-model/character-animation/game-engine scope (construction-industry survey).
- 2612.06623 · FAR-1: a robotics-native omni-model · affiliation unverifiable + off-topic — no HTML version exists (404); the arXiv abs page lists only "FAR Technical Staff" with no individual author affiliations, and "FAR" does not correspond to any of the tracked qualifying companies. Content is a robotics perception/VLA omni-model (world-modeling visuals mentioned only as one capability among many), not primarily a 3D/world-model/character-animation/game-engine paper.
- 2612.06631 · Ithaca: Geometry-Aware 3D Memory for Revisiting Generated Worlds · false positive / academic-only — the "NetEase" regex hit was actually author name "Li Fuxin" (University of Arizona / Oregon State University), not NetEase's Fuxi AI Lab. All seven authors are academic (University of Arizona, Oregon State University); on-topic (3D world-model memory) but no qualifying industry co-author found.
- 2612.07818 · Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking · off-topic — bacterial genomics/stress-response benchmarking paper; unrelated to 3D, world models, character animation, or game engines. "Google" regex hit was not a real affiliation.
