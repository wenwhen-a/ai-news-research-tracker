## AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics
- **arXiv:** 2612.05175 · https://arxiv.org/abs/2612.05175
- **Submitted:** 2026-12-03
- **Authors:** Shuyu Wang, Bin Chen, Jiahao Zhan, Xuanyu Zhang, Shijie Zhao, Jian Zhang
- **Qualifying affiliation(s):** ByteDance Inc. — Jiahao Zhan, Xuanyu Zhang (Xuanyu Zhang also lists Peking University)
- **Categories:** cs.CV
- **Open release:** code — https://github.com/WWWsy03/AwakenWM (linked from project page https://wwwsy03.github.io/AwakenWM/)

**Summary (≤3 sentences):** The paper addresses the cost and limited scene diversity of curating action-labeled video data for training interactive video world models. It proposes AwakenWM, combining a Broad-to-Precise (B2P) training framework with a World-Oriented Agentic Data Engine (W-ADE) that uses coverage-guided exploration to direct general-purpose video models to generate training videos for underexplored scene/action combinations.
**Purpose (≤3 sentences):** To scale video world model training without relying on costly, hand-curated action-labeled video datasets, and to improve generalization to unseen scenes/environments.
**Breakthrough (≤3 sentences):** The authors report that scaling W-ADE-generated data for the Broad Dynamics Learning (BDL) stage consistently improves continuous control in unseen scenes under fixed precise-action supervision. With only 780 hours of training video, AwakenWM is reported to achieve competitive performance on WBench while delivering 2.8x the data efficiency of a prior method the authors call SolarWM.
**Tools & method (≤3 sentences):** The method has two stages: Broad Dynamics Learning (BDL), which learns broad visual-dynamics priors from agentic-data-engine-generated videos, and Precise Action Alignment (PAA), which aligns those priors to input actions using limited precise action supervision. Evaluation uses the authors' WBench benchmark and a comparison baseline referred to as SolarWM.
**Limitation (≤3 sentences):** The abstract does not state explicit failure modes or limitations of AwakenWM itself beyond the stated reliance on general-purpose models to generate the broad training data; no other acknowledged limitation is given in the text reviewed.

---

## ArticuLatent: Grounding Articulation in Generative Latent Space
- **arXiv:** 2612.04937 · https://arxiv.org/abs/2612.04937
- **Submitted:** 2026-12-03
- **Authors:** Jiayi Liu, Bowen Wen, Zixi Liu, Yan Chang, Soha Pouya, Stan Birchfield, Tianwei Shen, Hesam Rabeti
- **Qualifying affiliation(s):** NVIDIA — Jiayi Liu (also Simon Fraser University), Bowen Wen, Zixi Liu, Yan Chang, Soha Pouya, Stan Birchfield, Tianwei Shen, Hesam Rabeti
- **Categories:** cs.CV
- **Open release:** none found

**Summary (≤3 sentences):** Creating articulated 3D assets normally requires precise part geometry modeling and joint estimation under scarce articulation-labeled supervision. The authors repurpose a pretrained static 3D generator as a geometric feature backbone, decoding its spatially structured latents and intermediate flow features through a kinematics-guided architecture (ArticuLatent) to perform part segmentation, label upsampling, and joint estimation.
**Purpose (≤3 sentences):** To decouple geometry modeling from articulation reasoning so articulated 3D assets can be produced with far less articulation-specific training data than prior approaches.
**Breakthrough (≤3 sentences):** The authors report that, trained on just 18K articulation-supervised assets (about 12% of the training assets used by prior work), ArticuLatent achieves superior performance on synthetic benchmarks and transfers to noisy real-world scans. They also report it supports single-image articulated asset creation when paired with an image-to-3D generator.
**Tools & method (≤3 sentences):** Given a single point click per moving part and a kinematic graph supplied by a VLM agent, three lightweight decoders perform part segmentation, label upsampling, and relation-conditioned joint estimation on features taken from a pretrained 3D generator's latents and flow features. The approach is evaluated on synthetic benchmarks and real-world scans, and combined with an image-to-3D generator for single-image input.
**Limitation (≤3 sentences):** The abstract does not state explicit limitations of the method; it frames automating accurate large-scale part decomposition and kinematic specification as an "open challenge" in the field generally, without specifying ArticuLatent's own remaining failure cases.

---

## WorldPrism: 3D Consistency for Video World Models via Bidirectional Cross-Space Verification
- **arXiv:** 2612.04777 · https://arxiv.org/abs/2612.04777
- **Submitted:** 2026-12-03
- **Authors:** Hengyu Liu, Jiahao Lu, Ruijie Zhu, Sixiao Zheng, Yuan Liu, Wenbo Hu, Ying Shan
- **Qualifying affiliation(s):** Tencent (ARC Lab, Tencent IEG) — Ying Shan, Yuan Liu, Wenbo Hu (these three authors' HTML affiliation block lists both HKUST and ARC Lab, Tencent IEG)
- **Categories:** cs.CV
- **Open release:** none found (project page lists a "Code" button marked "coming soon") — https://liuhengyu321.github.io/WorldPrism.github.io/

**Summary (≤3 sentences):** Video world models that generate action-conditioned visual observations often suffer 3D geometric inconsistencies — spatial drift, object deformation, perspective violations — that limit their reliability for downstream tasks. The authors propose WorldPrism, a post-training reinforcement-learning framework that improves 3D consistency without modifying the base model's architecture, using a new reward signal called Bidirectional Geometry-Flow Verification.
**Purpose (≤3 sentences):** To fix 3D geometric inconsistency in video world models (used for planning, navigation, manipulation) through better reward design for RL post-training, rather than architectural changes.
**Breakthrough (≤3 sentences):** The authors report that WorldPrism "achieves state-of-the-art 3D consistency while preserving visual quality and generative diversity" on experiments across diverse datasets; no specific numeric metric values are given in the abstract text reviewed.
**Tools & method (≤3 sentences):** Bidirectional Geometry-Flow Verification evaluates consistency via two complementary paths: lifting 2D optical flow into 3D to measure position-space agreement, and projecting reconstructed 3D geometry to match point correspondence. The framework also incorporates hierarchical temporal evaluation to capture local and long-range geometric consistency, applied via reinforcement learning post-training.
**Limitation (≤3 sentences):** The abstract does not state explicit limitations of WorldPrism itself; it motivates the work by noting that unilateral (2D-only) evaluation has "blind spots," which the bidirectional design is intended to address, but does not describe WorldPrism's own remaining weaknesses.

---

## HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space
- **arXiv:** 2612.04834 · https://arxiv.org/abs/2612.04834
- **Submitted:** 2026-12-03
- **Authors:** Mirlan Karimov, Boyang Zheng, Julian Wiederer, Marc Pollefeys
- **Qualifying affiliation(s):** Microsoft — Marc Pollefeys (also lists ETH Zurich). Mirlan Karimov also lists Mercedes-Benz AG; Julian Wiederer lists Mercedes-Benz AG; Boyang Zheng lists New York University.
- **Categories:** cs.CV
- **Open release:** none found (authors state "Code and model weights will be released"; no live link found at the time of checking)

**Summary (≤3 sentences):** Driving world models typically operate in heavily compressed latent spaces to make long-horizon generation tractable, trading away the semantic structure available in high-dimensional foundation-model features. The authors introduce HiDi, which they describe as the first world model to autoregressively generate long-horizon driving video directly in the uncompressed 768-dimensional feature space of a frozen DINOv2-B encoder, using a single flow matching transformer with no feature compression.
**Purpose (≤3 sentences):** To test and overturn the assumption that high-dimensional, semantically rich feature spaces are unsuited to long-horizon autoregressive video generation, and to build a more semantically grounded driving world model.
**Breakthrough (≤3 sentences):** The authors report that predicting chunks of frames jointly lowers FVD at 16 seconds about eightfold versus single-frame targets, and that self-rollout fine-tuning reduces remaining exposure bias. On four driving evaluation sets they report HiDi matches the strongest prior model (referred to as "Orbis 2") and surpasses it after self-rollout fine-tuning, using a single predictor, 2.4x fewer parameters, about 40% less training data, and 2.1x faster generation, while reaching 61.6 mIoU on Cityscapes and 3.67 RMSE on KITTI depth (outperforming Orbis 2 on these readouts).
**Tools & method (≤3 sentences):** HiDi predicts future frames autoregressively in the uncompressed 768-dim feature space of a frozen DINOv2-B encoder using a single flow matching transformer; an RAE (ViT) decoder renders RGB from predicted features, and lightweight linear probe heads read out segmentation and depth. Evaluation datasets include BDD, nuPlan, nuPlan-turns, nuScenes, Cityscapes, and KITTI.
**Limitation (≤3 sentences):** The authors state that short-chunk rollouts deteriorate in both the 768-dimensional and a lower 16-dimensional space, i.e., chunked prediction is necessary to avoid degradation; this is reported as a finding rather than a remaining weakness, and no further explicit limitation is stated in the abstract reviewed.

# Near-misses
- 2612.05223 · Reflex: Serving Interactive World Models in Real Time · no qualifying industry author (HTML affiliation block lists only Hong Kong University of Science and Technology for all three authors)
- 2612.04994 · In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments · off-topic: 4D scene graph generation for embodied/robotic perception of human-object events, not 3D generation/reconstruction/rendering, world models, character animation, or game engines as tracked
- 2612.04946 · Predict the Product, Not the Observation: Product-Level World Models for Coding Agents · off-topic: "world model" here means a model of software/code product state for LLM coding agents, not a visual/game world model within the tracker's scope
- 2612.04886 · Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules · off-topic: robotics continual imitation learning / catastrophic forgetting in robot "World Action Models," primary focus is robot policy learning (cs.RO), not core 3D/world-model/animation/engine research
- 2612.04851 · MOTSR: Learning Multi-Order Temporal Dynamics with Spatial Residuals for Generalizable AI-Generated Video Detection · off-topic: AI-generated video forensic detection/authenticity verification, not 3D, world models, character animation, or game engines
- 2612.04833 · A Generalist World Model of Human Anatomy from Sparse Medical Observations · off-topic: medical imaging/anatomy "world model" (VESALIUS), not within the tracked 3D/world-model(visual-generative)/animation/engine scope
- 2612.04619 · Automated 3D Damage Mapping of Historical Covered Timber Bridges Using Multi-View UAV Imagery · off-topic: civil-engineering structural inspection application of photogrammetric 3D reconstruction, not general 3D generation/rendering research; authors appear academic only
- 2612.04135 · Behavioral Hijacking of World Models · affiliation unverifiable (no HTML version; arxiv.org/html/2612.04135 returns 404)
- 2612.03074 · SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain · off-topic: pure robotics humanoid-locomotion sim2real research (3D Gaussian Splatting used only as a supporting tool); also no qualifying industry author (abs page lists University of Virginia only)

Verification pass: all four passing papers were double-checked — v1 submission dates and categories read from arxiv.org/abs/<id>, qualifying affiliations read directly from each paper's arxiv.org/html/<id> author/affiliation block (not from the abs-page regex screen), on-topic status confirmed from the abstract text, and none show a withdrawal notice on the abs page. All numeric claims above are quoted/paraphrased directly from each paper's abstract and attributed as the authors' reported results.
