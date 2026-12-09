## Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models
- **arXiv:** 2612.13701 · https://arxiv.org/abs/2612.13701
- **Submitted:** 2026-12-08 (v1)
- **Authors:** Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo
- **Qualifying affiliation(s):** NVIDIA — Shengze Wang, Alex Trevithick, Shalini De Mello (Hyunsoo Cha also lists NVIDIA alongside Seoul National University)
- **Categories:** cs.CV
- **Open release:** demo (project page with demos: https://twin-in-the-loop.github.io/; no code or weights found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper introduces Twin-in-the-Loop, which couples a video generator with a shared digital twin so that multiple people interacting in a generated virtual world see consistent, persistent object states across views and over time. A geometry interpreter predicts object IDs, NOCS maps, and depth to link generated pixels to the twin's known geometry, letting recovered object poses update the twin and condition later views.
**Purpose (≤3 sentences):** It targets the problem that video generators can synthesize realistic multi-person interactions but cannot keep object state (e.g., an object another participant moved) consistent when it leaves one person's view and is seen later by another.
**Breakthrough (≤3 sentences):** The authors report that updating the digital twin from generated video "makes later views more consistent with object changes made by another participant," and they built a new two-person interaction dataset with synchronized egocentric videos and ground-truth object states for training and evaluation.
**Tools & method (≤3 sentences):** The system pairs a video generator — conditioned on renders of the digital twin and participants' body motions — with a geometry interpreter (object ID, NOCS map, depth prediction) that establishes pixel-to-twin correspondences; poses recovered across views update the shared twin and condition subsequent generation. Evaluation includes demonstrations in rooms reconstructed from real captures.
**Limitation (≤3 sentences):** The abstract states no explicit failure modes or quantitative limitations; (observed, not stated) evaluation is limited to two-person interactions and rooms reconstructed from real captures, so generalization to larger groups or unseen scene types is not demonstrated.

---

## Sample&Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions
- **arXiv:** 2612.13496 · https://arxiv.org/abs/2612.13496
- **Submitted:** 2026-12-08
- **Authors:** Aaron Olender, Roni Itkin, Ishay Be'ery, Ianir Ideses, Sagie Benaim, Eli Alshan
- **Qualifying affiliation(s):** Amazon — Aaron Olender, Roni Itkin, Ishay Be'ery, Ianir Ideses, Sagie Benaim, Eli Alshan (Olender, Itkin, Benaim also list Hebrew University of Jerusalem)
- **Categories:** cs.CV
- **Open release:** none found (project page exists: https://bf2harven.github.io/Sample-and-Fuse/, no code/weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Sample&Fuse is a single-pass, feed-forward enhancer for feed-forward 3D Gaussian Splatting (3DGS) renders. It improves fine detail in novel-view renders by sampling the nearby input views at several depths drawn from each target ray's Gaussian compositing-weight distribution, then learning to fuse the sampled colors with the base render.
**Purpose (≤3 sentences):** It addresses the problem that feed-forward 3DGS reconstructs a scene from a few images in one pass but its novel-view renders often lack fine detail that the nearby input views clearly capture, while existing enhancers either hallucinate (generative priors) or locate detail using unreliable single-depth image matching.
**Breakthrough (≤3 sentences):** The authors report that Sample&Fuse achieves the highest PSNR among evaluated enhancers on the same renders, and that a single network trained on renders from one feed-forward model reduces LPIPS by 38% on average at six input views on unseen backbones without retraining, and transfers zero-shot to new datasets and 4K renders.
**Tools & method (≤3 sentences):** For each target ray, the method samples the input views at several depths drawn from the Gaussians' per-ray compositing-weight distribution (rather than a single depth), then learns per-target-pixel fusion of the sampled colors with the base render. The network is trained once and applied to multiple feed-forward 3DGS backbones without retraining.
**Limitation (≤3 sentences):** The abstract states no explicit failure cases; (observed, not stated) the method's benefit depends on the quality of the per-ray depth distribution produced by the underlying feed-forward 3DGS model, so it may be bounded by that reconstruction's own accuracy.

---

## MotionMontage: Towards Controllable Cinematic Human-Camera Motion Generation
- **arXiv:** 2612.13372 · https://arxiv.org/abs/2612.13372
- **Submitted:** 2026-12-08
- **Authors:** Ruizhang Xu, Yunqi Zhao, Zhongyuan Hu, Jun Dong, Jiazhi Shu, Lijie Guo, Ronghui Li, Jie Guo, Di Kang, Linchao Bao, Xiu Li
- **Qualifying affiliation(s):** Tencent — Di Kang, Linchao Bao
- **Categories:** cs.CV, cs.AI
- **Open release:** none found (project page exists: https://yuchy-zhao.github.io/MotionMontage/, no code/weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents MotionMontage, a 269K-sequence (540-hour) dataset pairing human motion with continuous camera movement, part-level close-ups, and multi-shot transitions, and MontageDiT, a flow-matching diffusion transformer that jointly denoises 3D human motion and multi-shot camera trajectories on a shared time grid.
**Purpose (≤3 sentences):** It targets the gap that existing text-driven methods generate human motion or camera trajectories separately and are restricted to single-shot, full-body framing, whereas cinematic 3D performances require tightly coupling human motion with camera movement, close-ups, and shot cuts.
**Breakthrough (≤3 sentences):** The authors report "marked gains in trajectory realism, framing accuracy, and temporal smoothness" in experiments on joint and motion-conditioned generation, which they attribute to combining subject-centric coordinates, shot-masked attention, and image-space framing supervision.
**Tools & method (≤3 sentences):** The MotionMontage dataset combines procedural synthesis with 3D movie reconstructions and pairs each sequence with geometry-grounded descriptions of both action and cinematographic intent. MontageDiT uses subject-centric coordinates, shot-masked attention, and image-space framing supervision to generate motion, camera trajectories, and shot cuts in a single denoising process.
**Limitation (≤3 sentences):** The abstract states no explicit limitations; (observed, not stated) dataset construction relies partly on procedural synthesis and reconstructed 3D movies, so coverage of real, unscripted cinematography is not established in the abstract.

---

## TAG-Edit3D: Learning Transferable Edit Directions with Adaptive Geometric Guidance for 3D Scene Editing
- **arXiv:** 2612.13320 · https://arxiv.org/abs/2612.13320
- **Submitted:** 2026-12-08
- **Authors:** Guanzhi Ding, Nanjie Yao, Beizhen Zhao, Sicheng Yu, Qingsong Yan, Haofan Ren, Kaiyong Zhao, Hao Wang
- **Qualifying affiliation(s):** XGRIDS (Shenzhen) — Qingsong Yan, Haofan Ren, Kaiyong Zhao; FLAG: borderline — XGRIDS is a 3D-capture hardware/software company not on the illustrative list, standing relative to the listed companies is unclear
- **Categories:** cs.CV, cs.GR
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** TAG-Edit3D is a decoupled framework for single-reference text-guided 3D scene editing: it applies an edit specified by one reference image across novel views while preserving scene geometry and unrelated content.
**Purpose (≤3 sentences):** It addresses two failure modes of existing single-reference 3D editing methods — incomplete edits in regions the reference image doesn't cover, and uncontrolled transfer of reference-specific appearance — which the authors attribute to a conflict between generative edit completion and geometry-consistent reference propagation.
**Breakthrough (≤3 sentences):** The authors report that TAG-Edit3D "improves edit fidelity, structural preservation, and cross-view consistency over the existing methods" on experiments across diverse scenes and editing instructions.
**Tools & method (≤3 sentences):** A Cross-View Edit Direction LoRA learns a transferable edit residual from fused image-text guidance without edited target-view supervision, enabling edit completion in reference-unseen regions. A Geometry-Aware Direction Guidance module then uses geometric support between reference and target views to adaptively modulate that residual, strengthening reliable transfer while limiting unsupported changes.
**Limitation (≤3 sentences):** The abstract states no explicit limitations; (observed, not stated) the two-stage decoupled design has not been shown in the abstract to handle multi-reference edits or highly dynamic scenes.

---

# Near-misses
- 2612.13678 · Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation · off-topic (general controllable video generation / motion-graphics authoring tool trained on motion-graphics templates; not specifically 3D, a world model, character animation, or a game engine — Adobe-affiliated but dropped on topic grounds)
- 2612.13675 · OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents · off-topic (RL auxiliary-prediction method for text/LLM agents on ALFWorld/WebShop/ScienceWorld; no 3D, world-model, animation, or game-engine substance)
- 2612.13611 · VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models · off-topic (robot subtask annotation / VLA training-data pipeline; pure robotics manipulation, no 3D/world-model/animation substance)
- 2612.13504 · What Memory Do World Models Need? · academic-only (National University of Singapore only, no industry co-author)
- 2612.13428 · Improving Hybrid Attention for Efficient Autoregressive Video Generation · academic-only (authors map to HKUST/Fudan/Sun Yat-sen/Nanjing Normal/UCAS/Tsinghua/USTC/CUHK; no industry affiliation found in the author block)
- 2612.13376 · A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games · academic-only (CNR / Sapienza University of Rome / University of Bologna (AlmaAI), no industry co-author)
- 2612.13358 · Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3 · academic-only (Shanghai Jiao Tong University, Soochow University, University of Hong Kong; "Minimax-H3" in the title/abstract is a baseline model name, not an author affiliation)
- 2612.13264 · Height-Aware World Modeling for Continuous Vision-and-Language Navigation · academic-only (Institute of Automation/CAS, UCAS, Beijing Academy of Science and Technology, Peng Cheng Laboratory — all academic/government research institutes, no industry company)
- 2612.13258 · WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis · academic-only (MassLab@SII / Shanghai Innovation Institute, University of Hong Kong — Shanghai Innovation Institute is a government-linked research institute, not an industry company)
- 2612.13205 · JanusWorld: Your World Generator is Also a World Memorizer · academic-only (Nanjing University, ShanghaiTech University, Tsinghua University, University of Science and Technology of China; no industry co-author)
