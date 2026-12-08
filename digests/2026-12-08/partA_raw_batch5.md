## OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling
- **arXiv:** 2612.09231 · https://arxiv.org/abs/2612.09231
- **Submitted:** 2026-12-05
- **Authors:** Jason Toskov, Oriol Barbany, Rishubh Singh, Jinya Sakurai, Efe Tarhan, Amir Zamir, Carme Torras, Oğuzhan Fatih Kar, Roman Bachmann, Jesse Allardice, Afshin Dehghan, Amir Zadeh, Chuan Li
- **Qualifying affiliation(s):** Apple — Oğuzhan Fatih Kar, Roman Bachmann, Jesse Allardice, Afshin Dehghan; FLAG: borderline (Lambda AI — Amir Zadeh, Chuan Li, not on the tracked list)
- **Categories:** cs.CV, cs.LG
- **Open release:** none (authors state they are "committed to open-sourcing" models, code and data, but no project page/repo/weights link appears in the paper)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** OmniDiMM is an any-to-any foundation model that jointly models 1D text, 2D images, and multiple 3D representations (meshes, Gaussian splats, voxels, NeRFs) through discrete tokenizers and joint masked-modeling training. It was scaled to a 1B-parameter model trained on roughly 900B tokens across the ~972k-object Objaverse-XL dataset (with a 500k-object 3DGS subset). It matches or beats specialized baselines on novel-view synthesis, image-to-3D generation, classification, pose prediction and grasping.

**Purpose (≤3 sentences):** Most large multimodal models are built around 1D/2D/2.5D data even though the physical world is 3D; the authors aim to bring 3D representations (meshes, Gaussian splats, voxels, NeRFs) into the same any-to-any token space as text and images. The goal is a single model that converts between 3D representations and generates 3D outputs from 2D inputs, rather than relying on task-specific specialist models.

**Breakthrough (≤3 sentences):** The authors report OmniDiMM reaches 0.932 (2D/3D semantic) and 0.927 (3D-only) accuracy on ModelNet40 classification versus 0.847 for zero-shot ULIP-2, and improves object-pose IoU to 99.6/95.7/53.2 (@25/@50/@75) with ground-truth boxes versus the NOCS baseline's 84.9/80.5 at the first two thresholds. On grasping with physics-guided sampling, OmniDiMM reports an 83.3% success rate versus 54.8% for the DGA baseline and 4.4% for a DINOv2 standard-diffusion baseline. The authors attribute these gains to joint training across 3D modalities improving transfer to downstream tasks.

**Tools & method (≤3 sentences):** The model uses dedicated tokenizers (e.g., UDF, voxel, NeRF grid, ULIP-2, PartField, 3DGS, NeRF-weight) that convert each 3D representation into discrete tokens for joint masked-modeling training with text and image tokens. Training used 64 nodes of 4×H200 (120GB) GPUs for 7 days on the 1B model (ablations used 500B-token runs over 3.5 days on the same hardware); individual tokenizers were trained separately, from 24 hours on 8 A100s up to 2 days on 6×4×H200 nodes. Evaluation datasets include ModelNet40, LVIS, NOCS-Real275, Objectron, KITTI, ARKitScenes and MultiDex.

**Limitation (≤3 sentences):** Quantizing 3D bounding boxes causes tokenization information loss (up to ~0.002 units of error, as stated), and depth predictions on novel instances remain biased toward lower values while 4M-scale depth fine-tuning over-smoothed foregrounds. Under standard DDPM sampling (without the physics-guided variant), grasping success drops to near zero (3.6%) and per-object NeRF weights did not scale to the full pretraining dataset, forcing use of a re-implemented generalizable model (Instant3D) instead.

## CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt
- **arXiv:** 2612.09374 · https://arxiv.org/abs/2612.09374
- **Submitted:** 2026-12-06
- **Authors:** Xinhao Liu, Kan Chen, Yuan Zhong, Pengchong Jin, Yan Xu, Zhuoyuan Chen, Ting Yu
- **Qualifying affiliation(s):** Google — Xinhao Liu, Kan Chen, Yuan Zhong, Pengchong Jin, Yan Xu, Zhuoyuan Chen, Ting Yu (work done at Google; footnotes note some authors have since moved to SpaceX/Apple/Microsoft)
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** CamPrompt is a video-to-video generation model that re-shoots a source video from a new camera trajectory specified only by a source video, its caption, and a plain-language camera instruction (e.g., "turn the camera right"). The authors built a synthetic multi-camera dynamic-scene training set (~20,000 sampled pairs, LLM-labeled with dense camera prompts) and introduce a dense prompt conditioning strategy plus a text-camera alignment module. They report a 6.7% FVD reduction versus the prior state of the art, with accurate camera control and generalization to complex instructions.

**Purpose (≤3 sentences):** The goal is natural-language camera control for re-rendering an existing video from a different viewpoint, without requiring users to specify exact numerical camera trajectories. This targets a gap in prior video-to-video camera-control methods that need precise pose/trajectory inputs rather than plain-language instructions.

**Breakthrough (≤3 sentences):** On a 300-pair held-out multi-camera evaluation, CamPrompt reports FVD of 116.8 (vs. target) / 150.9 (vs. source), beating a ReCamMaster-Rewriter baseline (121.1/152.8) and a zero-shot baseline (318.3/311.5), while trailing a ReCamMaster variant conditioned on ground-truth trajectories (92.0/150.6). On a 1,000-video Shutterstock source-preservation benchmark, CamPrompt scores 91.2 CLIP-V / 84.1 DINO-V / 94.6 DINO-Cons. / 0.34 FlowCorr, statistically tied for the top with the ground-truth-trajectory baseline; the authors argue DINO-V and FlowCorr are more discriminative than the saturated CLIP-V metric.

**Tools & method (≤3 sentences):** The model conditions on dense, per-chunk natural-language camera prompts (generated by an LLM from ground-truth trajectories) rather than raw numeric camera parameters, using a text-camera alignment module; ablations compare this against relative per-chunk poses and classification-vs-regression formulations for Euler angles, though no numbers for those variants are given in the available text. Training used ~20,000 pairs sampled from a synthetic multi-camera dataset (Bai et al.) rendered under many random camera trajectories per scene; evaluation used a 1,000-video Shutterstock test set and 300 held-out camera pairs from the same multi-camera dataset. No hardware/compute details are reported in the paper.

**Limitation (≤3 sentences):** The authors state the training data is biased toward tracking shots (mostly left/right turns and up/down tilts that follow the subject), making it hard for the model to move the camera away from the subject. Camera prompts are not numerically precise, so instructions like "turn right 20 degrees" and "turn right 30 degrees" both produce an unspecified-magnitude rightward turn rather than an exactly controlled rotation.

# Near-misses
- 2612.09260 · Upshot: Measuring and Repairing Action Consequences in Game World Models · no industry author (Chinese University of Hong Kong, UT Dallas only)
- 2612.09221 · TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets · off-topic (generic diffusion-attention speedup technique, not 3D/world-model/character/game-engine framed; sole industry co-author is Netflix, not on the tracked list)
- 2612.09161 · Agent-Controlled Visual Memory for Video Generation · no industry author (UC Irvine only)
- 2612.09138 · THING: Driving Frozen Vision-Based Robot Policies by Active Touch · off-topic (pure tactile/manipulation robotics control, not 3D/world-model/game framed, despite Amazon Robotics co-author)
- 2612.09101 · Draw Once, Tell the Story: Multi-Shot Video Generation from a Single Character Sketch · no industry author (University of Surrey only)
- 2612.09071 · Ensemble World Models for Multi-Agent Reinforcement Learning in Cooperative Robotics · no industry author (Fudan, UPenn, NUS, CMU only)
- 2612.09018 · SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning · no industry author (HKUST, CUHK only)
- 2612.09015 · JELLO: Learning to Loop Diffusion Transformers for Reward Alignment · off-topic (generic diffusion-transformer reward-alignment/efficiency technique, not 3D/world-model/character/game-engine framed; listed affiliation "Vamana AI" is unverifiable as a tracked-type company)
- 2612.08999 · The Idea Gap: Why Open LLM Agents Fail New Environments · no industry author (no affiliations listed; off-topic LLM-agent evaluation work regardless)
- 2612.08949 · SplatStamp: Multi-View Visible Watermarking for Feed-Forward 3D Gaussian Splatting · no industry author (Jilin University, Nanyang Technological University, VinUniversity only)
- 2612.08946 · Δ-Plan: World-Model Planning Before the Next Frame via Differential Solution Tracking · no industry author (Tsinghua University, Johns Hopkins University only)
- 2612.08939 · Learning What Rewards Cannot Teach: A Ball-Conditioned Motion Prior for Humanoid Racket Sports · no industry author (University of Hong Kong only)
- 2612.08901 · Pair2Scene: Training-Free Composition of Diffusion Priors for Multi-Person Motion Synthesis · no industry author (Seoul National University only)
- 2612.08858 · EgoLayout: Towards a Structured Human-Understandable Scene Representation from Egocentric Views · no industry author (Soochow University, Harbin Institute of Technology only)
- 2612.08855 · Information Bottleneck Encoded Bidirectional Latent World Model for Predictive Control · no industry author (Tsinghua University, Johns Hopkins University only)
- 2612.08822 · Recovering Body-Specific Motion in Visual World Models of Cartoon Characters · no industry author (Hubei University, Worcester Polytechnic Institute, Chinese Academy of Sciences / WAYTOUS Inc. only; WAYTOUS not on the tracked list)
- 2612.08809 · PanoPact: Grounding Video World Models with Panoramic Memory · no industry author (TUM, INSAIT/Sofia University, MCML, University of Ulm only)
- 2612.08790 · PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting · no industry author (University of Science and Technology of China only)
