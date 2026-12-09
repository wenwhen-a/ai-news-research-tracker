## MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model
- **arXiv:** 2612.12622 · https://arxiv.org/abs/2612.12622
- **Submitted:** 2026-12-08 (v1)
- **Authors:** Zejian Kang, Mingyu Ma, Zekai Chen, Boyang Shen, Jianjie Zhang, Fan Zhou, Yeqiang Wang, Wentao Yang, Chentao Shen, Xiangbo Wang, Jinxiang Chai, Xiangru Huang
- **Qualifying affiliation(s):** Xmov — Fan Zhou, Jinxiang Chai; Rendora LLC — Jianjie Zhang; FLAG: borderline (neither company is on the explicit qualified list; Xmov is a Chinese digital-human/virtual-avatar company and Rendora LLC appears to be a motion-capture company — comparable standing not independently confirmed beyond the author block)
- **Categories:** cs.RO
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MimicPhys is a video motion-capture pipeline for humanoid robots that uses a differentiable world model to predict how a fixed low-level controller will execute a reference motion, then backpropagates pose and balance losses through the controller and world model into the motion generator. The same losses train RefHead, a plug-and-play adapter applied to the exported Unitree G1 motions of eight external video-to-motion generators. On 451 held-out AIST++ dance clips in MuJoCo Warp with a Unitree G1 humanoid, the authors report 8.438 cm pelvis-local link error, 6.1% below the strongest baseline, and the fewest falls tied with one other method.

**Purpose (≤3 sentences):** Monocular motion capture turns video into reference poses for a humanoid to imitate, but even when inferred poses match the video, the robot's controller can still miss a gesture or fall, because each executed action shifts the state from which the next target pose is tracked. The paper's stated aim is to make the motion-generation step aware of how its outputs will actually execute under a fixed controller, rather than optimizing pose accuracy in isolation.

**Breakthrough (≤3 sentences):** The authors report that comparing world-model-predicted execution against synchronized motion capture, and propagating that signal back to the generator's output layer, lowers pelvis-local link error to 8.438 cm versus 8.988 cm for the best baseline (BeyondRetarget Base) — a 6.1% reduction — while tying InstantHMR for fewest falls (0.44%, 2/451 clips). They further report that the execution-supervised RefHead adapter reduces executed joint-angle and link-position errors for all eight external generators tested, with a mean local-FK-error reduction of 0.195 cm (95% CI 0.168–0.222).

**Tools & method (≤3 sentences):** The method couples a differentiable world model with a frozen low-level tracking controller, propagating losses through both into the video-to-motion generator's output layer; RefHead is trained with the same losses as a generator-agnostic, post-hoc adapter. Evaluation uses MuJoCo Warp as the physics simulator with a Unitree G1 humanoid model, on AIST++ dance clips split 841 train / 70 validation / 451 test across ten genres.

**Limitation (≤3 sentences):** The paper has no separate "Limitations" section; by the authors' own numbers, the fall-rate tie with InstantHMR (0.44% each) shows no reported statistical separation, and the world model's agreement with ground truth on the direction of forward-kinematics change falls to 64.5% over 200 rollout steps without a state refresh, close to a 64.7% baseline. (observed, not stated as a limitation by the authors)

---

## AutoLight: Automating Scene Lighting from a Single Target Image
- **arXiv:** 2612.12511 · https://arxiv.org/abs/2612.12511
- **Submitted:** 2026-12-08 (v1)
- **Authors:** Yunfan Zeng, Luyan Cao, Yiting Lin, Tuo Chen, Kai Yan, Pedro V. Sander, Kui Wu
- **Qualifying affiliation(s):** LIGHTSPEED — Luyan Cao, Kai Yan, Kui Wu; FLAG: borderline (author block lists the affiliation only as "LIGHTSPEED, China" / "LIGHTSPEED, USA", not "Tencent"; treated here as the Tencent-owned Lightspeed game studio by name recognition, not confirmed from the paper's own text)
- **Categories:** cs.GR
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** AutoLight is a differentiable lighting optimizer that recovers a 3D scene's local and global lights, expressed in the renderer's own light types so artists can keep editing them, by fitting them to a single AI-relit image of the unlit scene from the same viewpoint. Tested on eight views across four scenes from a game in production, the recovered lights closely match ground-truth lighting and reproduce AI-generated targets in roughly one to three minutes per view.

**Purpose (≤3 sentences):** Lighting a 3D scene is described as slow, iterative work requiring expertise and artistic judgment; the authors aim to get a usable, editable light setup automatically from a single relit reference image rather than through manual placement and tuning.

**Breakthrough (≤3 sentences):** Because the renderer itself is not differentiable, the authors build a differentiable proxy in display space by capturing the scene's response to a set of basis lights and interpolating with polyharmonic splines, then run gradient descent on light parameters interleaved with inserting lights where the target is brighter than the render and removing or merging redundant ones. The authors report mean light agreement of 0.915 with ground truth, per-view runtimes of 56–152 seconds, and that this is 20–25x faster than a tested LLM-agent baseline (GPT-6 Astra), which reached 0.692 agreement at roughly 6.2 million tokens (~$9) per run.

**Tools & method (≤3 sentences):** Experiments run in a game engine built on Unity 2022.3, with Unreal Engine results also shown; the authors state the approach ports to other renderers by replacing the lighting-response formulas. Evaluation covers eight camera views across four in-production game scenes, each with a hand-lit ground-truth target and a separate AI-generated target.

**Limitation (≤3 sentences):** The authors state that local-light shadows are disabled in the experiments (only the main light casts shadows), that AI-generated targets can contain edges or reflections — e.g. sharp reflections on polished floors — that no scene lighting can reproduce, and that results are fit to a single fixed view with the optimizer tied to that view's shading points. They also note the LLM-agent comparison is only a single run per target.

---

## Looped Foundation Transformer for Video Geometry
- **arXiv:** 2612.12494 · https://arxiv.org/abs/2612.12494
- **Submitted:** 2026-12-08 (v1)
- **Authors:** Zequn Chen, Zhengyu Zou, Xiangyu Sun, Liu Liu, Dingwen Zhang, Zhizhong Su
- **Qualifying affiliation(s):** Horizon Robotics — Zequn Chen, Zhengyu Zou, Xiangyu Sun, Liu Liu, Zhizhong Su; FLAG: borderline (Horizon Robotics is not on the explicit company list; treated as a comparable top-tier industry lab given its scale, confirmed further by the project page being hosted at horizonrobotics.github.io)
- **Categories:** cs.CV
- **Open release:** project page only — https://horizonrobotics.github.io/robot_lab/loft; no code or weights release stated
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** LoFT (Looped Foundation Transformer) is a two-loop transformer for video-based 3D reconstruction that jointly predicts per-frame depth, camera pose, and field of view. One loop aggregates visual features over progressively wider temporal windows interleaved with full-clip attention; the other predicts and feeds back per-frame camera state, and each loop reuses its own weights across iterations so one model can run at different refinement depths. The authors report strong depth, pose, and trajectory results across three benchmarks: SpatialBench, and two curated benchmarks, ClassicBench and VRBench.

**Purpose (≤3 sentences):** The authors target video, rather than unordered image collections, for 3D reconstruction because they state most real-world visual data — especially of dynamic scenes — takes the form of continuous video, and aim to exploit temporal continuity for depth, pose, and trajectory estimation.

**Breakthrough (≤3 sentences):** The authors report that scaling the initial local-window radius with clip length at inference suppresses long-horizon trajectory drift; their adaptive-radius variant achieves the lowest reported Absolute Trajectory Error (ATE) among compared methods on SpatialBench Continuous (0.1927) and VRBench (0.2107), and is roughly on par with the DVLT baseline on ClassicBench (0.3387 vs. 0.3381).

**Tools & method (≤3 sentences):** Training data comprises 80 public real and synthetic sources (about 30 real / 50 synthetic, 40 static / 40 dynamic scenes; roughly 2.97M sequences and 961.8M images), spanning indoor/outdoor scenes, autonomous driving, robotic manipulation, egocentric video, and object-centric multi-view images, including synthetic data from Infinigen and RoboTwin. Training used 32 NVIDIA B300 GPUs in phase 1 and 48 in phase 2.

**Limitation (≤3 sentences):** The authors state that when foreground motion fills nearly the whole frame with little visible background, visual cues alone cannot separate object motion from camera motion. They also note the camera-prediction loop uses a fixed damping schedule and decodes depth only once at the end (limiting geometric coupling), and that a large window radius on very long sequences increases activation memory, with training on longer clips using randomized radii left as future work.

# Near-misses
- 2612.12794 · Unifying Trajectory and Distribution Supervision for Efficient Two-Step Diffusion Generation (StepBridge) · off-topic (generic two-step video-diffusion distillation; not 3D, world-model, character-animation, or game-engine specific, despite Xiaomi MiLM Plus co-authors)
- 2612.12775 · SDForcer: Cell-Local Surface-Distance Forcing for O-Voxel Shape Autoencoding · affiliation unverifiable (no institution found for any of the five authors in the HTML author block or elsewhere in the text; on-topic for 3D but affiliation could not be confirmed)
- 2612.12714 · Journey Dataset: Connecting Scenes and Motion Along a 400km Walk · academic-only (INSAIT/Sofia University "St. Kliment Ohridski", Ulm University, TU Munich / Munich Center for Machine Learning)
- 2612.12698 · OctGrow: Efficient 3D Generation via Sparse Octree Growth · academic-only (Shanghai Jiao Tong University, East China Normal University)
- 2612.12680 · GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting · academic-only (Nanjing University)
- 2612.12666 · Compressing the Compression: Byte-Compressible Feature Grids for Neural Texture Compression · academic-only (Nanjing University; one independent researcher)
- 2612.12662 · Vibrics: Evaluating, Diagnosing, and Refining Video Generation Pipelines · off-topic (a video-generation evaluation/benchmarking framework, not itself 3D/world-model/animation/game-engine work, despite Alibaba Token Foundry co-authors)
- 2612.12609 · HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning · off-topic (pure locomotion/navigation reinforcement learning, no 3D/world-model/animation/game-engine substance)
- 2612.12569 · Toward Accurate and Generalized Multi-View 3D Object Removal with Diffusion · academic-only (Duke Kunshan University, University of Liverpool, Xi'an Jiaotong-Liverpool University)
- 2612.12549 · WaDi: Weight Direction-aware Distillation for Few-step Visual Generation · off-topic (generic image/video diffusion distillation; not 3D/world-model/animation/game-engine specific, despite Baidu Inc. co-authors)
- 2612.12538 · DCGS: Diffusion-Prior-Guided Controllable Style Transfer for 3D Gaussian Splatting · academic-only (National University of Defense Technology, Hunan University, Lushan Laboratory / Yuelushan Center for Industrial Innovation)
