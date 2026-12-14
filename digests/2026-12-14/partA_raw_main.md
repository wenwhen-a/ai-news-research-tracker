## Dash3R: Learning and Evaluating In-the-wild Dashcam Odometry
- **arXiv:** 2612.18840 · https://arxiv.org/abs/2612.18840
- **Submitted:** 2026-12-11
- **Authors:** Pujith Kachana, Samuel Li, Juan Jose Tarrio, Zhengqing Wang, Flavian Pegado, Jiezhi Yang, Thomas Kollar, Prajwal Chidananda, Saurabh Nair, Yasutaka Furukawa, Matthew Brown
- **Qualifying affiliation(s):** Wayve — the paper's affiliation block lists "Wayve; Simon Fraser University" for the whole author group without a per-author mapping. FLAG: borderline — Wayve is not on the explicit tracked list but is a comparable-standing autonomous-driving/world-model industry lab, kept per the "unsure, comparable-standing" rule.
- **Categories:** cs.CV
- **Open release:** code/data — Dash3R-Bench (clips, ground-truth trajectories, precomputed tracks, evaluation code) at https://dash3r-vo.github.io/; the page does not state whether Dash3R model weights are released.
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Dash3R is a feed-forward metric visual odometry model paired with Dash3R-Bench, a benchmark for pose estimation on dashcam video. It targets the gap between models validated on clean instrumented captures and their accuracy on unlabeled, in-the-wild dashcam footage. The authors also introduce Track Reprojection Error (TRE), a label-free metric for scoring pose accuracy without ground truth.

**Purpose (≤3 sentences):** Pose/odometry models are typically trained and evaluated only on clean, instrumented capture, leaving real-world dashcam accuracy largely unmeasured and prone to silent failure. The paper aims to learn from unlabeled dashcam video and to measure accuracy without requiring ground-truth poses for that data.

**Breakthrough (≤3 sentences):** The authors report Dash3R achieves S-ATE of 0.568m and 0.957m on NVIDIA AV and the Dash3R-Bench GT split respectively — stated as 9.2x and 6.9x lower error than the strongest baseline on each — with scale error under 2%. They also report the lowest zero-shot KITTI S-ATE among compared methods, and that their label-free TRE metric correlates with ground-truth S-ATE at Pearson r=0.926 across eight methods.

**Tools & method (≤3 sentences):** Dash3R uses a ViT-L/16 encoder with a 24-block alternating frame/global aggregator initialized from V-JEPA 2.1, trained on 57.7M labeled driving clips plus 24.0M unlabeled dashcam clips via a latent-action world-model auxiliary loss (predicting frozen DINOv3 features of the next frame) that is discarded after training. Training used 220k steps on 128 NVIDIA H100 GPUs across datasets including KITTI, Waymo Open, Mapillary Metropolis, TartanAir v2 and OpenDV-YouTube.

**Limitation (≤3 sentences):** The authors state the model processes short single-camera clips that must be chained for long trajectories, and that TRE, being a relative consistency measure, cannot certify metric scale and is poorly conditioned when the camera barely translates.

---
## RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures
- **arXiv:** 2612.18343 · https://arxiv.org/abs/2612.18343
- **Submitted:** 2026-12-11
- **Authors:** Fengyi Chen, Zhitao Wang, Ziheng Ji, Feng Qiu, Wenguo Hou, Xiaoran Wang, Ming Yang, Tong Qin
- **Qualifying affiliation(s):** Xiaomi Robotics — listed as affiliation 2 of 3 in the paper's shared affiliation block (alongside Shanghai Jiao Tong University and Beijing Key Laboratory of Intelligent Driving Foundation Models and Simulation); the HTML does not map individual authors to institutions, and corresponding author Tong Qin's contact email is at sjtu.edu.cn. FLAG: borderline — Xiaomi is not on the explicit tracked list, kept per the "unsure, comparable-standing" rule.
- **Categories:** cs.RO
- **Open release:** none yet — the paper states "code, prompts, captures, and scenes will be released" with no repository link given (project page: https://mlpchenxl.github.io/risc-3d/).
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** RISC-3D converts a static 3D Gaussian Splatting capture of real rooms into an interactive, physically simulatable scene, adding separable objects, collision geometry and joints that a plain 3DGS reconstruction lacks. An agentic parser segments and classifies each object as rigid, articulated or built-in before role-specific reconstruction.

**Purpose (≤3 sentences):** 3DGS can photorealistically reconstruct real spaces but yields a single static field with no separable objects or collision geometry — the authors say such a scene "can be rendered, but not simulated." They want a pipeline that preserves a capture's real layout while making it usable for robot-policy training in simulation.

**Breakthrough (≤3 sentences):** On seven self-captured scenes the authors report recovering 83% of annotated objects with 5.29cm mean translation error and 98.1% of objects stable under gravity; results on ten public InteriorGS scenes are similar (4.34cm error, 98.3% stability). They report robot policies fine-tuned in three RISC-3D scenes reached 60% average success zero-shot on a real robot, versus 0/30 successes for the pretrained π0.5 model without that fine-tuning.

**Tools & method (≤3 sentences):** The pipeline predicts room polygons/floors as fixed collision geometry, uses GPT-5.5 with SAM 3 to parse and classify objects, generatively rebuilds rigid objects at measured scale, reconstructs articulated objects part-by-part with preserved joints, and applies a support-aware contact stage before exporting scenes to MJCF and USD. Conversion ran on an RTX 4090 workstation; policy fine-tuning used four A100 80GB GPUs with MuJoCo 3.6.0.

**Limitation (≤3 sentences):** The authors state that unobserved surfaces, interiors, mechanisms and physical parameters rely on generative/VLM priors, that the method requires metric scale and gravity and excludes tilted or toppled objects, that upstream errors propagate, and that it does not handle deformable objects such as curtains, bedding, rugs or foliage.

---
## EdiTok: Learning to Edit 3D Scenes in Token Space
- **arXiv:** 2612.17889 · https://arxiv.org/abs/2612.17889
- **Submitted:** 2026-12-11
- **Authors:** Maria Parelli, Mohammad Asim, Michael Niemeyer, Michael Oechsle, Federico Tombari, Andreas Geiger, Jan Eric Lenssen
- **Qualifying affiliation(s):** Google — the shared affiliation block for Maria Parelli, Mohammad Asim and Jan Eric Lenssen lists "University of Tübingen, Tübingen AI Center, Google Zurich, Max Planck Institute for Informatics, Saarland Informatics Campus"; the HTML does not isolate which specific name maps to Google Zurich (Federico Tombari and Michael Niemeyer appear with no separate affiliation text). Kept as a Google-affiliated paper per the shared block; the exact per-author mapping is unresolved.
- **Categories:** cs.CV
- **Open release:** none stated — only a project page (https://mparelli.github.io/editok); no statement on code/weights/dataset release.
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** EdiTok edits 3D scenes by learning to transform a compact, token-based scene representation from a single edited reference view, instead of relying on per-scene optimization or 2D frame-level edit propagation. It builds on SceneTok, a diffusable token space for 3D scenes with a frozen decoder for novel-view rendering.

**Purpose (≤3 sentences):** Updating an existing 3D scene representation after a new or edited observation is difficult; prior editors require per-instance re-optimization or edit a single 2D view and propagate it, which the authors say causes multi-view inconsistency.

**Breakthrough (≤3 sentences):** The authors report EdiTok scores best on nearly every metric on their AlterScenes-10k benchmark and on reference-free RealEstate10K evaluation (e.g., MEt3R 0.119 and 0.055 respectively), and that a vision-language judge (Gemini 3.1 Pro) preferred EdiTok's edits over four baselines in pairwise comparisons 77–84% of the time. Inference takes about 5 seconds on an H100 to produce edited tokens.

**Tools & method (≤3 sentences):** A Diffusion Transformer trained with a flow-matching objective maps source scene tokens to edited tokens, conditioned on the edited view (encoded with VA-VAE) and a latent difference signal between edited and original views; it is fine-tuned with LoRA (rank 64) from a SceneTok model pretrained on RealEstate10K, DL3DV and ScanNet++. Training data (AlterScenes-10k, >10K source-edit pairs) was built from Matterport3D panoramas using Qwen3-VL, Gemini 3.1 Flash-Image and several 3D reconstruction tools, on two NVIDIA H200 GPUs.

**Limitation (≤3 sentences):** The paper has no dedicated limitations section for EdiTok itself; the authors discuss only the weaknesses of baseline methods, so a stated limitation is omitted here rather than guessed. (observed, not stated)

---
## EgoREACH: A Real-World Egocentric Dataset of Actions, Camera Trajectories, and 3D Hand Poses at Work
- **arXiv:** 2612.17667 · https://arxiv.org/abs/2612.17667
- **Submitted:** 2026-12-10
- **Authors:** Jikai Wang, Tianrui Wang, Justin Yue, Bowen Wen, Ziqian Wang, Kuan Fang, Hang Qiu, Xiaochen Liu, Yu Xiang
- **Qualifying affiliation(s):** NVIDIA — Bowen Wen, per the paper's per-author affiliation list.
- **Categories:** cs.CV (secondary: cs.RO)
- **Open release:** dataset/code — EgoREACH and StereoREACH stated for release at https://irvlutd.github.io/EgoREACH/ (introduction uses future tense "will release").
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** EgoREACH is a large egocentric dataset of real-world workers performing manipulation tasks, pairing camera trajectories, 3D hand poses and time-aligned action descriptions. Annotations come from StereoREACH, an automated pipeline combining stereo depth, camera tracking and IMU data to reconstruct hands and camera in one gravity-aligned metric frame.

**Purpose (≤3 sentences):** Accurate 3D hand-motion annotation at scale is hard in head-mounted video because hand motion is entangled with camera egomotion, and occlusion plus bystanders' hands complicate labeling. The authors aim to produce large-scale, metrically accurate annotations without this entanglement.

**Breakthrough (≤3 sentences):** The authors report 15.7mm mean hand MPJPE against an independent multi-camera reference (versus 21.6mm for EgoHand and 29.3mm for WiLoR) and 4.4mm absolute camera trajectory error, the lowest among compared systems. They also report that adding EgoREACH lowers HaMeR's mean PA-MPJPE by 4.2% relative to baseline, and that a robot policy pretrained on EgoREACH reaches 38.3% average simulated success under unseen distractors versus 30.5% (EgoDex) and 29.6% (VITRA).

**Tools & method (≤3 sentences):** StereoREACH uses stereo depth to set metric scale for camera tracking, associates the wearer's hands via geometry and temporal consistency, estimates per-recording hand shape, and refines hand poses over time, using a head-mounted rig with hardware-synchronized stereo RGB cameras and an IMU. The released dataset spans 433 hours of calibrated stereo video across 49,967 episodes from 129 devices across 37 workplace types and 33 cities in three countries.

**Limitation (≤3 sentences):** The authors state the dataset does not cover the full diversity of real-world manipulation, that annotations can be missing or inaccurate under occlusion/motion blur/tracking errors (especially with bystanders' hands present), that geometric validation covers only tabletop lab tasks, and that the robot experiments are simulation-based.

# Near-misses
- 2612.17804 · From Chatbot to Agent Fleet: A Deployment Pattern Taxonomy for Enterprise LLM Systems · off-topic (enterprise LLM deployment/governance taxonomy; no 3D, world-model, character-animation or game-engine content) — the affiliation screen's "Meta" match was a false hit from the phrase "Meta-Agents" in a cited workshop title, not a company affiliation; authors Rudrendu Kumar Paul and Sourav Nandy show no industry affiliation
- 2612.17775 · Locate, Then Orient: Factorized Supervision for Situated Pose Retrieval in 3D Scenes · academic-only (authors Cheoloh Park and Jongmin Lee show no stated industry affiliation) — the affiliation screen's "ByteDance" match was a false hit from the word "Seed" in experiment section headers ("Seed Evidence", "Random seeds"), not a ByteDance/Seed affiliation
