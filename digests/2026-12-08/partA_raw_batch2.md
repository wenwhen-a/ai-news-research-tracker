## MIRROR: Motion-Internalized Reasoning with Reciprocal On-Policy Reinforcement for Unified Motion Generation and Understanding
- **arXiv:** 2612.11000 · https://arxiv.org/abs/2612.11000
- **Submitted:** 2026-12-07
- **Authors:** Wenhao Shen, Hao Wang, Nanjie Yao, Shanshan Zhao, Qing-Guo Chen, Weihua Luo, Guosheng Lin
- **Qualifying affiliation(s):** Alibaba Group (affiliation listed for the author group alongside Nanyang Technological University, Singapore and HKUST (Guangzhou); the page does not map it to a specific author name)
- **Categories:** cs.CV
- **Open release:** none (only a project page is linked; no code/weights statement found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MIRROR is a unified model that both generates human motion from text and describes motion in text, replacing explicit textual chain-of-thought with latent semantic+kinematic reasoning states, and training the two tasks together with reciprocal on-policy reinforcement learning so each supervises the other.

**Purpose (≤3 sentences):** Prior unified motion generation/understanding models relied on explicit text-based reasoning, which loses fine-grained kinematic detail and adds autoregressive inference overhead, and trained the two tasks with separate task-specific rewards that gave little cross-task feedback.

**Breakthrough (≤3 sentences):** On HumanML3D, the authors report a 4.3% relative Top-1 R-precision gain and 1.9% MM-Dist reduction over MotionGPT3 for text-to-motion, and 32.7%/26.0% gains in BLEU@4/CIDEr over UniMo for motion-to-text; inference is reported at about 4.3x (T2M) and 7.3x (M2T) faster than UniMo.

**Tools & method (≤3 sentences):** Motion-Internalized Reasoning encodes reasoning into latent states so it happens during prompt prefill rather than via generated text; Reciprocal On-Policy Reinforcement trains generation and understanding jointly; trained on HumanML3D (14,616 clips, 44,970 descriptions) and KIT-ML, with CoT annotations built by UniMo using Qwen2.5-VL-72B, on 4 NVIDIA H20 GPUs.

**Limitation (≤3 sentences):** Kinematic supervision uses uniform temporal segments that may not match real action boundaries and can obscure brief movements; the method covers only single-person motion, not objects, scene geometry, or inter-person interaction; the authors note ROR slightly raises FID on HumanML3D.

## Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction
- **arXiv:** 2612.10899 · https://arxiv.org/abs/2612.10899
- **Submitted:** 2026-12-07
- **Authors:** Cheng Wan, Yongsen Mao, Zhiyang Dou, Haiping Wang, Yiheng Zhang, Guanghui Ma, Minhua Xu, Yuanzhi Gan, Yuan Liu, Wenping Wang
- **Qualifying affiliation(s):** Tencent, China (affiliation listed for the author group alongside HKUST, MIT and Texas A&M University; the page does not map it to a specific author name)
- **Categories:** cs.CV
- **Open release:** none stated
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Mathes is a multi-agent harness that lets a coding agent invoke specialized 3D tool pipelines (segmentation, depth, 3D generation) through dedicated 3D subagents, which verify their own output and return reliable 3D evidence to the main agent for single-view 3D scene reconstruction.

**Purpose (≤3 sentences):** Coding agents reasoning mostly from 2D observations produce spatially inconsistent, incomplete, and physically implausible 3D reconstructions, and prior tool-augmented approaches lock agents into a few fixed pipeline stages rather than letting them compose tools flexibly.

**Breakthrough (≤3 sentences):** On the authors' Mathes-Bench (120 method-scene pairs), Mathes is reported to outperform a baseline called "GPT-6 Astra" and other coding harnesses and to generalize across different foundation models; a failure analysis over 15 sampled scenes found 43 confirmed severe errors (24 asset-fidelity, 15 asset-pose, 4 background-structure).

**Tools & method (≤3 sentences):** An "evolving advisor" converts past repair attempts into reusable strategies to guide later refinement; 3D subagents compose standardized tools including Hunyuan3D, TRELLIS, SAM2/SAM3, Depth Anything V2/3, MoGe2, VGGT and SAM3D, with GPT-6.1-Sol as a verifier VLM, evaluated with metrics such as F@2% (0.02x box-diagonal threshold).

**Limitation (≤3 sentences):** Recurring failure modes are "perceptual hallucination" when interpreting the reference image and "ineffective refinement" that fails to fix 3D errors across rounds — examples include a wall-corner angle error and a monitor-orientation error that both persisted through all ten refinement checkpoints. Off-frame extents of partially visible objects are unobservable from a single image, which can distort surface-based scores.

## Structure-from-Motion by Looping a Feedforward Transformer
- **arXiv:** 2612.10865 · https://arxiv.org/abs/2612.10865
- **Submitted:** 2026-12-07
- **Authors:** Linfei Pan, Samuel Rota Bulò, Nikhil Keetha, Duncan Zauss, Yuchen Zhang, Manuel Lopez-Antequera, Peter Hedman, Peter Kontschieder, Johannes Schönberger
- **Qualifying affiliation(s):** Meta Reality Labs — Nikhil Keetha, Yuchen Zhang (also listed with Carnegie Mellon University)
- **Categories:** cs.CV
- **Open release:** weights, code (authors state they release both)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes LoopMap, a test-time looping method that turns a pretrained feedforward 3D reconstruction transformer (VGGT-Ω) into an iterative refiner, reusing the same weights and re-injecting image encodings as an anchor at each pass to improve camera pose and geometry estimates.

**Purpose (≤3 sentences):** Feedforward 3D reconstruction models predict cameras and geometry in a single pass with a fixed depth, so pose information propagates only locally across overlapping views; accuracy therefore degrades on harder problems where the needed propagation distance grows with the view graph's radius.

**Breakthrough (≤3 sentences):** Trained at random depths, the model stays stable and adapts its iteration count beyond its training horizon; across a full 11-dataset collection it reports AUC@1/5/30 of 52.5/83.9/96.8 (best among ranked methods), with the advantage over feedforward and optimization-based baselines growing on hard view graphs and long sequences, and it handles incremental, hierarchical and multi-session reconstruction without being trained for those tasks.

**Tools & method (≤3 sentences):** An architecture-agnostic test-time loop with adaptive stopping (mean 7.5, median 4 iterations) applied to VGGT-Ω; evaluated on 23 datasets (194,127 image sets, 12 with dense ground truth), 9 SLAM benchmarks, novel-view synthesis (Mip-NeRF 360, SMERF) and SfM paradigm benchmarks (TUM RGB-D, VBR, 7-Scenes, Cambridge Landmarks, EuRoC, CroCoDL, ETH3D SLAM, Oxford Spires); post-trained on one node of 8 H200 GPUs for 70K steps (46.4-62.5 hours depending on variant).

**Limitation (≤3 sentences):** Depth accuracy peaks around 4 iterations then drifts on dynamic scenes (15.3% error at K=4 vs. 16.2% at K=32, driven by Sintel and TUM RGB-D dynamic); models trained with only 2-3 iterations fail to extrapolate to more test-time iterations, and LoopMap combined with bundle adjustment degrades on dynamic or fast-motion sequences. On 513-1,024 frame sequences its stage-1 AUC@1 (29.4) trails COLMAP (33.3).

## Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation
- **arXiv:** 2612.10531 · https://arxiv.org/abs/2612.10531
- **Submitted:** 2026-12-07
- **Authors:** Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide
- **Qualifying affiliation(s):** NVIDIA (affiliation listed for the author group alongside Nanjing University, Princeton University and UC San Diego; the page does not map it to a specific author name)
- **Categories:** cs.CV
- **Open release:** none stated for the proposed method (only baseline models' public weights/code are mentioned)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MoPlan is an image-to-video generation framework that first plans per-object motion, then generates video conditioned on that plan, to fix physically incorrect motion that the authors find in current I2V models.

**Purpose (≤3 sentences):** The authors show on their PisaBench benchmark that Wan2.2-I2V-A14B's generated falling objects move far slower than real ones, and identify further failures across five open-source I2V models (ignoring opposite text prompts, inventing objects/body parts, coupling camera and object motion), attributing these to the lack of an explicit stage deciding what moves and where.

**Breakthrough (≤3 sentences):** MoPlan reduces Wan2.2-I2V-A14B's half-fall time from 1.60s to 0.28s, raises its Physics-IQ Verified score from 31.8 to 41.4 and its Morpheus physical-invariance score from 0.659 to 0.781, improves RigidBench results, and raises the "opposite prompt carried out" rate from 3.8% to 19.2% on the authors' MoProbe-H diagnostic set.

**Tools & method (≤3 sentences):** A three-stage pipeline: Stage 1 predicts per-object 4-second displacement from measured real motion, simulated motion and counterfactual text-driven examples (21,572 clips from PhyCo, Physics 101, SSv2); Stage 2 fine-tunes the video generator to follow measured plans (192,000 samples, 8 H100 GPUs per expert); Stage 3 adapts to predicted plans via a trajectory reward (1,024 predicted plans). It adds 584M parameters to Wan2.2-I2V-A14B and is evaluated on PisaBench, RigidBench, Morpheus, VBench-I2V, Physics-IQ, CausalCascade and MoProbe.

**Limitation (≤3 sentences):** Only five open-source I2V models were analyzed, with no closed models tested; the Inertia metric agrees with blind manual labels on 75% of clips; camera motion is approximated with a planar similarity transform; MoPlan is implemented only on Wan2.2-I2V-A14B at 448x256 resolution with plans capped at four seconds.

# Near-misses
- 2612.11034 · VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image · no industry author
- 2612.11015 · W-MoE: Predictive World-Model-Grounded Routing for Residual Flow Skill Experts · no industry author
- 2612.10992 · PhysTune: Closed-Loop Physical Alignment of Autoregressive Motion Diffusion · no industry author
- 2612.10959 · 3DE-Agent: Toward Universal Instruction-Driven Agentic 3D Editing · no industry author
- 2612.10951 · VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting · no industry author
- 2612.10888 · ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies · no industry author
- 2612.10879 · Noise Forcing: Noise-Aware Teacher Supervision for Few-Step Visual Generation · no industry author
- 2612.10864 · DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion · no industry author
- 2612.10827 · NFL-World: A Multimodal World Model for Understanding American Football Plays · off-topic
- 2612.10824 · PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting · no industry author
- 2612.10796 · UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views · no industry author
- 2612.10737 · What Does a Model Learn from a Changing World? · off-topic
- 2612.10702 · EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation · no industry author
- 2612.10655 · SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting · no industry author
- 2612.10628 · StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration · no industry author
- 2612.10559 · LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator · no industry author
