# Part A — Raw verification batch 1

Leads verified: 9. Qualifying: 4 (2 flagged borderline on company gate). Near-misses: 5.
Each paper was checked against both `arxiv.org/abs/<id>` (submission date, authors, withdrawal status) and `arxiv.org/html/<id>` (author/affiliation block, full content) where an HTML version exists.

---

## Reconstruct to Recognize: Geometric Pretraining as a Foundation for Visual Disambiguation
- **arXiv:** 2612.25124 · https://arxiv.org/abs/2612.25124
- **Submitted:** 15 December 2026 (v1)
- **Authors:** Kevin Sheridan, Andrea Cohen, True Price, Akash Bapat, Luc Oth
- **Qualifying affiliation(s):** Meta Reality Labs — all listed authors (single shared affiliation line on the HTML page; project page is facebookresearch.github.io/r2r/)
- **Categories:** cs.CV
- **Open release:** none confirmed (project page only: https://facebookresearch.github.io/r2r/; no code or weights statement found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper tackles visual disambiguation — telling apart images of similar-looking structures or places — which is a persistent failure mode in 3D reconstruction from unstructured photo collections. The authors present R2R ("Reconstruct to Recognize"), which extends a feed-forward 3D reconstruction backbone with a same-scene classifier and a multi-view dense-matching head, pretraining on reconstruction before post-training for disambiguation. They introduce a new 148 Scenes benchmark alongside evaluation on VisymScenes and IMC 2025.

**Purpose (≤3 sentences):** The authors argue that disambiguation is bottlenecked by the quality of geometric representations learned during pretraining, so they study how directly geometric (reconstruction) pretraining transfers to the disambiguation task, including out-of-domain generalization and data efficiency.

**Breakthrough (≤3 sentences):** The authors report that disambiguation performance scales predictably with the pretrained backbone's pairwise reconstruction accuracy. They report 0.944 AP for pairwise disambiguation on their 148 Scenes benchmark, multi-view clustering AMI of 0.778 (148 Scenes) and 0.849 (IMC 2025), and a 28% relative gain in pose-estimation AUC at 3° from their multi-view guided matching; for outlier-frame rejection they report R2R is roughly 4x faster than the next-best method and more precise.

**Tools & method (≤3 sentences):** R2R builds on a modified VGGT-Ω feed-forward reconstruction backbone, pretrained on roughly 1.7 million scenes drawn from public sources plus internal Meta data, then post-trained on Structured3D for same-scene classification and multi-view matching. Runtime figures were measured on a single NVIDIA A100 GPU.

**Limitation (≤3 sentences):** The authors state that R2R's results depend on the selection of "frame 0," limiting how many scenes can be reconstructed in one pass, and that the camera-confidence head struggles on multi-view disambiguation in larger scenes. They also note a COLMAP-based variant registers fewer frames than some baselines, and that the internal pretraining data is not public, limiting reproducibility.

---

## HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling
- **arXiv:** 2612.24933 · https://arxiv.org/abs/2612.24933
- **Submitted:** 15 December 2026 (v1)
- **Authors:** Xinjiang Wang, Xia Chen, Zhihao Sun, Taojun Ding, Wenhao Hu, Tingyang Xiao, Wei Feng, Yuhan Guo, Haoyi Jiang, Yu Zhong, Wenkang Hu, Jiawei Li, Yiwei Jin, Sicheng Yu, Mengao Zhao, Ziang Li, Chaodong Huang, Hongyu Xie, Xinjie Wang, Sen Wang, Mengchen Ma, Zihao Chen, Zhengmao Sun, Kun Wu, Haoran Wang, Jinchuan Zhang, Wei Xu, Ruigang Yang, Liu Liu, Zhizhong Su (listed as "Horizon Robotics World Model Team" on the HTML author line; no per-author affiliation breakdown given)
- **Qualifying affiliation(s):** Horizon Robotics — **flagged borderline** (not on the core qualified list; a prominent Chinese AI/robotics-chip company expanding into embodied world models — keeping per "flag if unsure" rule rather than dropping)
- **Categories:** cs.RO
- **Open release:** code (https://github.com/HorizonRobotics/HWM); project page (https://horizonrobotics.github.io/HWM); no explicit statement on released checkpoints/weights
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents HWM-0 ("Horizon World Model"), a unified world model that jointly handles embodied vision-language understanding, future video prediction, and robot action prediction, trained on over 100,000 hours of human, robot, and simulated experience. A single checkpoint is reported to perform competitively across five robot benchmark families without benchmark-specific post-training.

**Purpose (≤3 sentences):** The authors aim to build a scalable foundation for generalist robot learning by combining heterogeneous data sources — human egocentric video, real-robot demonstrations, and simulation — that individually have gaps (human video lacks control signals; simulation differs from reality in appearance and physics).

**Breakthrough (≤3 sentences):** The authors report that scaling egocentric human-video experience improves action prediction and closed-loop execution. Reported success rates include 91.35% on RoboTwin 2.0, 94.5% on LIBERO-Plus, 64.1% on RoboCasa365, and 40.89% (terminal SR) on RoboDojo, with real-world experiments on generalist manipulation, dexterous adaptation, and agent-guided execution.

**Tools & method (≤3 sentences):** The architecture conditions a video-prediction diffusion transformer and an action-prediction transformer on shared vision-language hidden states, using a shared task-space action representation (end-effector pose plus gripper state) with embodiment-specific adapters; training proceeds through vision-language fine-tuning, video pretraining, and unified world-action mid-training stages. The training corpus totals about 108,200 hours across 5.68 million episodes (roughly 98,900 hours egocentric human video, 7,000 hours real-robot data, 2,200 hours simulation), plus about 120 million vision-language QA pairs.

**Limitation (≤3 sentences):** The authors note HWM-0 still trails leading specialist policies on RoboDojo's "Generalization" and "Precision" categories, and that its Mind2Act success rate (17.26%) is low, leaving room to improve combined reasoning and physical execution. They also note their agent-composition approach adds inference cost.

---

## Predicting Semantic Latents for Robust and Efficient World-Action Models
- **arXiv:** 2612.24777 · https://arxiv.org/abs/2612.24777
- **Submitted:** 15 December 2026 (v1)
- **Authors:** Yiming Gong, Peter Schaldenbrand, Sandeep Zachariah, Kaihua Chen, Tarasha Khurana, Deva Ramanan
- **Qualifying affiliation(s):** Bosch — Peter Schaldenbrand — **flagged borderline** (Bosch is not on the core qualified list and is not primarily an AI/3D/gaming research lab; the HTML author block was ambiguous — a footnote referencing CMU could apply to Schaldenbrand's internship, so this affiliation should be treated cautiously). Remaining co-authors are Carnegie Mellon University / Oxford University (academic).
- **Categories:** cs.RO
- **Open release:** none confirmed (project page only: https://nickgong1.github.io/slap-project/; no code or weights statement found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper addresses World-Action Models (WAMs), which adapt pretrained video generators for robot control by jointly predicting future frames and actions. The authors propose SLAP (Semantic Latent Action Post-Training), which post-trains a video model to predict future semantic features (e.g., frozen DINO encodings) instead of raw pixels, alongside actions.

**Purpose (≤3 sentences):** The authors argue pixel-level video generation is a good pretraining objective (it scales and teaches general dynamics) but a poor post-training objective, because it is sensitive to lighting and appearance changes irrelevant to control, and because iterative denoising is slow at deployment.

**Breakthrough (≤3 sentences):** The authors report that with only 30 real-robot demonstrations per task, SLAP outperforms π0.5, especially under out-of-distribution perturbations (95.0% in-distribution and 87.5% out-of-distribution success on a UR5e setup, versus 85.0%/58.8% for π0.5). On LIBERO-Plus they report 80.8% overall, close to Flex-π (joint) at 80.9%, while running about 2.2x faster (279.9 ms vs. 617.0 ms per action chunk) and using roughly 1/50 of the robot training data used by comparable baselines.

**Tools & method (≤3 sentences):** SLAP post-trains a WAN2.2 TI2V-5B video diffusion transformer to regress future DINOv3 features in a single forward pass rather than generating pixels, using flow matching for actions conditioned on cached intermediate attention states; reading features from an intermediate layer (layer 15) rather than the final layer improved both accuracy and speed. Evaluation used LIBERO/LIBERO-Plus, RoboTwin 2.0, and a real UR5e arm, with training on 8x NVIDIA H100 or 8x NVIDIA A6000 GPUs.

**Limitation (≤3 sentences):** The authors state that effectiveness at much larger training scale is unverified because it is beyond their compute and scope, and that their data-scaling analysis covers only LIBERO, not larger robot datasets. They also note the real-robot evaluation is small (four tasks, five rollouts per condition).

---

## Film World Model: Films as Observations of Executable Worlds
- **arXiv:** 2612.24488 · https://arxiv.org/abs/2612.24488
- **Submitted:** 15 December 2026 (v1)
- **Authors:** Jialong Zuo, Haotong Zuo, Yongtai Deng, Akide Liu, Ziyun Dai, Chen Li, Yujie Wei, Quanhao Li, Yuchen Zhong, Jiyuan Xia, Nong Sang, Chenwei Xie, Chaojie Mao, Xiang Wang, Shiwei Zhang, Changxin Gao
- **Qualifying affiliation(s):** Alibaba — the paper's 7th affiliation entry renders verbatim as "HappyWan Team, Alibaba Token Hub" (an HTML-rendering artifact of the Alibaba video-generation ["Wan"/Tongyi] team name); co-authors Chaojie Mao, Xiang Wang, and Shiwei Zhang are the Alibaba-affiliated authors. Remaining co-authors list academic affiliations (Huazhong University of Science and Technology, Monash University, Shanghai University, Fudan University, Cornell University, University of Science and Technology of China).
- **Categories:** cs.CV
- **Open release:** none confirmed for code/weights (project page: https://filmworldmodel.github.io)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes treating novel-to-film video generation as execution of a persistent, simulated story world rather than independent per-shot synthesis. The "Film World Model" builds a dynamic graph of entities and their evolving states/relations from an input novel, compiles it into visual designs and scheduled events run on a single timeline in a 3D simulator (Blender), and renders camera-specific views that a video generator turns into final shots.

**Purpose (≤3 sentences):** The authors target the consistency problem in existing novel-to-film generation methods, which synthesize each shot in isolation and must reconstruct scene state across cuts rather than carrying it forward from a single shared world, causing coherence to degrade over multi-shot sequences.

**Breakthrough (≤3 sentences):** On the authors' own SceneWorldBench (20 multi-shot scripts, 400 evaluation items, scored with Gemini as evaluator averaged over five runs), they report an average score of 88.53 versus 75.83 for the best video-agent baseline (FilmWorld) and 74.40 for the best coding-agent baseline (Codex). On FilmEval-Hard (five narrative-dense novels) they report 89.32 versus 86.36 for FilmWorld, and an ablation removing 3D proxy guidance drops the spatial-maneuvering sub-score by 29.2 points.

**Tools & method (≤3 sentences):** The system builds a dynamic world graph of entity states from the source novel, compiles it into global visual designs and scene schedules, and executes a 3D simulator in Blender to render camera-specific proxy observations that condition a video generator alongside reference images and text prompts. The authors introduce SceneWorldBench to test world persistence across six dimensions in multi-shot scenes.

**Limitation (≤3 sentences):** The limitations section of the paper could not be read in full during verification (content was truncated at the point it appears), so the authors' own stated limitations are not reported here (observed, not stated: this is a gap in this verification pass, not a claim about the paper having no limitations).

---

# Near-misses

- 2612.25140 · Tour the World Using Internet Photos · false regex match: HTML author/affiliation block lists only "University of Maryland College Park" for all four authors (Laith Tahboub, Vinayak Gupta, Hadi Alzayer, Jia-Bin Huang); no Google affiliation found anywhere in the author block.
- 2612.24874 · Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors · affiliation unverifiable: no HTML version exists (arxiv.org/html/2612.24874 returns HTTP 404); the abstract page lists only author names (Carmen Wang, Xin Gao) with no affiliation or comments field, so the "Google" match could not be confirmed or denied.
- 2612.24753 · Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle · off-topic (pure autonomous-driving closed-loop planning/traffic-impact evaluation, no game/animation/3D-world-model framing) and false regex match: authors are affiliated with Tongji University and Hong Kong Polytechnic University only — no ByteDance affiliation found in the author block.
- 2612.24587 · World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation · academic-only, no industry co-author (both authors are at The Hong Kong University of Science and Technology (Guangzhou)); also off-topic in substance — despite "world model" in the title, the paper is a multi-sensor image/video restoration-under-degradation method (thermal/infrared/visible fusion, multi-focus/multi-exposure, medical imaging), not video/world simulation or embodied prediction; false regex match: no Google affiliation found.
- 2612.24126 · NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation · off-topic: Qualcomm AI Research affiliation is confirmed (Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan, Davide Abati, Amirhossein Habibian; Daniel Cremers is TU Munich academic), but the paper is a pure autonomous-driving safety/planning benchmark (pedestrian-collision post-training and closed-loop evaluation for driving planners) with no game/animation/3D-world-model framing, matching the explicit off-topic exclusion for autonomous-driving work even with a qualifying affiliation.

Verification note: every included paper's v1 submission date (all 15 December 2026, within the 2026-11-16–2026-12-16 window), author list, and affiliation block were checked against both the arXiv abstract page and the arXiv HTML page (where available) before inclusion; no withdrawals were found on any of the nine candidates.
