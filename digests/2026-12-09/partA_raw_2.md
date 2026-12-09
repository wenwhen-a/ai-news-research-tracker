## ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models
- **arXiv:** 2612.13170 · https://arxiv.org/abs/2612.13170
- **Submitted:** 2026-12-08
- **Authors:** Changhao Ju, Donghai Hong, Yangbo Bian, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen
- **Qualifying affiliation(s):** Physis AI — Juntao Dai, Jiaming Ji, Boyuan Chen; FLAG: borderline (Beijing world-model startup, reported >$100M seed round backed by Ant Group and others; not on the explicit company list but comparable in standing to examples like StepFun/MiniMax)
- **Categories:** cs.CV, cs.AI
- **Open release:** demo (project page, no weights/code found) — https://actrefiner.github.io/
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** ActRefiner is a plug-and-play module added to pretrained action-conditioned video world models to make their predicted futures follow the input action more faithfully. The authors also introduce ActBench, a trajectory-based benchmark that measures action-following fidelity by comparing generated and simulator keypoint trajectories, without relying on VLM judges.

**Purpose (≤3 sentences):** Existing world models can generate visually plausible video continuations that do not actually obey the given action, which the authors say limits their use in robotic data generation, motion planning, and policy evaluation. ActRefiner is designed to close this gap without retraining the base world model.

**Breakthrough (≤3 sentences):** The authors report that across 9 world models, ActBench found average errors of 69.8% in direction and 108.8% in magnitude for action-following. Adding ActRefiner — a Transformer of at most 200M parameters trained once — improved the aggregate action-following score by 21.0% while preserving video quality, increased downstream VLA-outcome-prediction F1 by 9.8%, and reduced false-success predictions in policy evaluation by 28.7% on average.

**Tools & method (≤3 sentences):** ActRefiner spatially reweights a world model's existing action-conditioning signals to concentrate them in action-relevant regions, using SAM 3 for arm segmentation and CoTracker/RAFT for point-tracking and optical-flow supervision. It is trained on 6,000 13-frame clips drawn from AgiBot World, BridgeData, DROID, GR1, Kinetics-700 and Something-Something V2, and evaluated across nine backbones including Cosmos 2.5/3, IRASim, OSCAR, DreamDojo, EnerVerse and GE-Sim.

**Limitation (≤3 sentences):** The authors report that gains are uneven across backbones (near-zero relative improvement on Cosmos 3), that the support signal is anchored to SAM 3 arm masks without an analysis of mask-error sensitivity, and that a backbone-specific modulation parameter must be calibrated on a held-out validation set for each world model.

---

## WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models
- **arXiv:** 2612.13168 · https://arxiv.org/abs/2612.13168
- **Submitted:** 2026-12-08
- **Authors:** Yangbo Bian, Donghai Hong, Jiayi Zhou, Yaodong Yang, Juntao Dai, Jiaming Ji, Boyuan Chen
- **Qualifying affiliation(s):** Physis AI — Juntao Dai, Jiaming Ji, Boyuan Chen; FLAG: borderline (same startup as above)
- **Categories:** cs.CV
- **Open release:** demo (project page, no weights/code found) — https://worldrehearsal.github.io/
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** WorldRehearsal is a training-free agent system that separates world reasoning and memory from visual generation in video world models. A system harness interprets instructions, plans motion, and maintains a persistent world state, while a frozen pretrained video model does only the visual rendering.

**Purpose (≤3 sentences):** The authors state that pretrained video world models trade off visual fidelity against reliably following instructions and staying consistent over long interactions. WorldRehearsal aims to improve control and memory without training a new video model.

**Breakthrough (≤3 sentences):** The authors report average improvements of 31.84 points in navigation and 36.92 points in scene-revisit consistency across five backbones, while largely preserving image quality (full reference exposure lowered the aesthetic score from 65.38 to 63.72). They state this demonstrates the harness can enhance control and memory across diverse pretrained world models without additional training.

**Tools & method (≤3 sentences):** The harness feeds visual references and prompts that encode its plans and memory to the frozen video generator, whose outputs inform later interactions; inference ran on A100 and RTX 5090 workers with persistent model residency. Evaluation used the authors' WBench and WorldMark benchmarks, with MegaSaM trajectories, MUSIQ image quality, a LAION aesthetic predictor, and a Qwen3.8-27B evaluator for scene adherence.

**Limitation (≤3 sentences):** The authors state the system builds only "a partial spatial hypothesis built from observed surfaces" that does not complete hidden object geometry, and that carried-object representations are coarse rather than physically rigid. They also note that a geometrically consistent video "need not execute the task or preserve the subject," and that longer reference exposure, while helping navigation, lowers aesthetic scores.

---

## MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling
- **arXiv:** 2612.13011 · https://arxiv.org/abs/2612.13011
- **Submitted:** 2026-12-08
- **Authors:** Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao
- **Qualifying affiliation(s):** Kuaishou / KlingAI Research — Pengfei Wan, Xiaoqiang Liu, Yan Zhou (the paper's affiliation block lists "Cardiff University; KlingAI Research" for this group without a clean per-author split; Pengfei Wan is publicly reported as heading KLING AI's Visual Generation and Interactivity Center at Kuaishou)
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MoBridge is a latent-action world model that transfers manipulation motion between human hands and robot arms. It uses a pretrained video model directly as its decoder and jointly learns a latent action interface through video, action, and camera-trajectory reconstruction.

**Purpose (≤3 sentences):** The authors state that transferring motion across embodiments and scenes while keeping the movement but adapting appearance and articulation is difficult because plain video self-reconstruction entangles body motion with source appearance, object dynamics, and camera change. MoBridge is designed to disentangle these factors through a dedicated latent interface.

**Breakthrough (≤3 sentences):** The authors report that MoBridge supports composing source body motion, camera motion, and target appearance for cross-scene and cross-embodiment video generation, trained via cross-pair supervision that needs no recorded cross-embodiment video pairs. The conclusion states planned future work applying the latent interface to policy models and to real-time interactive world modeling.

**Tools & method (≤3 sentences):** A Mixture-of-Transformers combines grouped latents, dual-mask feature conditioning, and restricted attention to separate body-motion and camera-conditioning paths from appearance conditioning, with a target-conditioned latent expert interpreting source motion using the target's initial image, state, and embodiment. Training used 400 hours of data from AgiBot World, RealSource, Galaxea Open-World (R1 Lite), Ego4D, and EgoDex, evaluated on MotionPairBench, MotionPairBench-Sim (RoboTwin), Human2Robot, and LARYBench with EWMBench, HaWoR, Depth Anything 3, and WiLoR as metric tools.

**Limitation (≤3 sentences):** The authors note that cross-pair supervision screens source/target labels and masks rejected targets out of training, so some candidate pairs are excluded. They also report zero-shot robot-transfer results separately from RoboTwin-fine-tuned results, and caution that low drift scores in independent-control tests can arise from a control being ignored rather than correctly followed.

---

## MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion
- **arXiv:** 2612.13005 · https://arxiv.org/abs/2612.13005
- **Submitted:** 2026-12-08
- **Authors:** Minkyung Kwon, Youngjin Shin, Jooho Son, Sangoh Kim, Seungryong Kim, Jin-Hwa Kim
- **Qualifying affiliation(s):** NAVER AI Lab (combined affiliation line lists KAIST AI, NAVER AI Lab, SNU AIIS without a per-author split); FLAG: borderline (NAVER is Korea's largest internet/AI company, not on the explicit list but comparable in standing to listed big-tech firms)
- **Categories:** cs.CV
- **Open release:** demo (project page, no weights/code found) — https://metro-mesh.github.io/
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MetroMesh generates complete, metrically-scaled city meshes from sparse aerial images by combining a 3D generative prior with geometry-anchored masked voxel completion. It builds a city in overlapping chunks and assembles them into one mesh.

**Purpose (≤3 sentences):** The authors state that prior city-mesh reconstruction needs dense observations and per-scene optimization repeated for every new city, while plain 3D generative priors complete unobserved regions but lack metric scale. MetroMesh brings a generative completion prior to real-world, metrically-scaled city generation from sparse views.

**Breakthrough (≤3 sentences):** The authors report that on three cities unseen during training, MetroMesh reduces Chamfer distance by 26-66% over the best per-city baseline in the extremely sparse setting. They also report that a distilled variant runs 1.2-2.0x faster than 2DGS.

**Tools & method (≤3 sentences):** The method first generates voxel occupancy from input views, then a textured mesh within occupied voxels, and assembles chunks into a complete mesh, using a geometry-anchored shortcut and point-cloud/image-feature conditioning per chunk. Training used 116,374 real South Korean aerial photographs paired with manually-edited photogrammetry meshes, plus synthetic CARLA/Open3Dhk renderings, on 8 NVIDIA H100 GPUs (one H100 for timing), evaluated on CARLA Town10HD, the authors' own Bexco data, and WHU-OMVS as an out-of-distribution benchmark.

**Limitation (≤3 sentences):** The authors state that MetroMesh "relies on camera poses and estimated metric depth," so errors in either shift the generated geometry, and that unobserved facades and courtyards admit multiple plausible geometries that vary across samples. They also report lower PSNR/SSIM than most reconstruction baselines (despite better Chamfer/Hausdorff distances) on the out-of-distribution Guizhou benchmark without texture post-processing, and suggest future work could estimate camera poses jointly with geometry.

---

## GG4D: Geometry-Guided Dynamic Novel-View Synthesis
- **arXiv:** 2612.12890 · https://arxiv.org/abs/2612.12890
- **Submitted:** 2026-12-08
- **Authors:** Daeyeon Kim, Jinhyeok Kim, Jungeon Kim, Kyuwon Kim, Sunghyun Cho
- **Qualifying affiliation(s):** Samsung Electronics — Jungeon Kim, Kyuwon Kim
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** GG4D is a feedforward framework for dynamic novel-view synthesis that combines explicit 3D scene geometry with an implicit renderer in a single forward pass, with no per-scene optimization. It targets free-viewpoint video and VR/AR applications.

**Purpose (≤3 sentences):** The authors state that explicit methods (e.g., 3D Gaussians) are limited in fidelity by geometry errors and a fixed rendering process, while implicit renderers without shared 3D geometry struggle to stay multi-view consistent. GG4D is designed to combine both for consistency and fidelity together.

**Breakthrough (≤3 sentences):** The authors report state-of-the-art quality and multi-view consistency on both monocular and multi-view dynamic-scene benchmarks. This is enabled by a segmentation module that separates static and dynamic regions without off-the-shelf optical-flow or segmentation models, and by "Large Chunk Attentive Test-Time Training," which encodes an input video once into a compact scene memory for real-time novel-view synthesis.

**Tools & method (≤3 sentences):** A 4D point cloud is built from the frame-wise static/dynamic separation to provide explicit geometric guidance, and the implicit renderer reuses a single encoding of the input video to synthesize new views in real time. Evaluation ran on a single NVIDIA H200 GPU, using DyCheck, NVIDIA, Neural3D and REON for novel-view synthesis and DAVIS16-M/DAVIS17-M for the segmentation module.

**Limitation (≤3 sentences):** The authors state in their conclusion that, like prior deterministic dynamic NVS methods, GG4D "produces blurry artifacts in unseen regions," and that its quality "depends on the accuracy of the geometric foundation model" it relies on. Further limitations are deferred to an appendix not available in the fetched text.

---

## Truth from Dreams: Reconciling Generated and Real Views for Monocular Dynamic Gaussian Splatting
- **arXiv:** 2612.12859 · https://arxiv.org/abs/2612.12859
- **Submitted:** 2026-12-08
- **Authors:** Zijia Dai, Yongqi Mao, Zhishuo Liu, Wei Xu, Qifeng Chen, Laurent Kneip, Guotao Meng
- **Qualifying affiliation(s):** Manifold Tech — Wei Xu, Guotao Meng; FLAG: borderline (a Hong Kong 3D-scanning/robotics company originating from HKU Mechanical Engineering; standing relative to the tracked list is unconfirmed)
- **Categories:** cs.CV
- **Open release:** none (the authors state "the code will be released upon the paper acceptance")
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Truth from Dreams is a framework for monocular dynamic Gaussian Splatting that uses camera-controlled video generation to synthesize pseudo-observations from virtual viewpoints around the dynamic content. These generated views fill in gaps the single real camera never saw.

**Purpose (≤3 sentences):** The authors state that monocular dynamic reconstruction is severely ill-posed because each dynamic region is observed from only one viewpoint per time step, and that trusting generated video directly risks letting its hallucinations corrupt reconstruction. The method is designed to use generated video safely as extra, confidence-weighted supervision.

**Breakthrough (≤3 sentences):** The authors report improved reconstruction quality on DyCheck and N3DV, especially under large viewpoint deviations from the input views. They further report that their approach generalizes across different dynamic Gaussian Splatting frameworks and different video generation backbones, with their Manifold4D variant outperforming a Vista4D baseline on both backbones tested.

**Tools & method (≤3 sentences):** Virtual cameras within a bounded angular deviation (≤60°) of the input views generate novel-view videos sequentially, conditioned on a shared 4D point cloud progressively expanded with generated pixels chosen by geometric confidence and view-level consistency; a learnable real-view visibility term scales each Gaussian's opacity only in input views. Evaluation used one NVIDIA A100 80GB GPU, on DyCheck (7 iPhone scenes) and N3DV (4 scenes).

**Limitation (≤3 sentences):** The authors state that under large viewpoint deviation the point-cloud render used for geometric guidance "becomes increasingly incomplete," so the generator may hallucinate, and that sequential generation "can propagate errors" into later generated views. They also report diminishing returns as more virtual cameras are added (six used by default) and that results depend on the strength of the underlying video generator.

---

## RayMem: Ray-Indexed Memory for Consistent Video World Models
- **arXiv:** 2612.13043 · https://arxiv.org/abs/2612.13043
- **Submitted:** 2026-12-08
- **Authors:** Leyan Chen, Li Ding, Yang Hu, Xuanming Shang, Yuhang Han, Zequn Yang
- **Qualifying affiliation(s):** Shadoweave — Leyan Chen, Li Ding, Xuanming Shang, Yuhang Han, Zequn Yang; FLAG: borderline (listed as a co-affiliation alongside Shanghai Jiao Tong University and other universities, but no independent corporate record for "Shadoweave" could be found in a web search — its status as a qualifying company is unverified)
- **Categories:** cs.AI
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** RayMem is a depth-free addressable memory for video world models that indexes stored content by the camera ray along which it was observed, rather than by an estimated 3D point or a whole-frame camera pose. This lets repeated content merge in memory without estimating depth.

**Purpose (≤3 sentences):** The authors state that video world models need memory to stay consistent over long generated videos, but prior 2D (frame-pose) memories merge too coarsely across differing viewpoints, and prior 3D (point-based) memories bake in depth-estimation error. RayMem is designed to control memory growth without depending on estimated depth.

**Breakthrough (≤3 sentences):** The authors report that on revisit trajectories of equal generation length, RayMem achieves the highest revisit consistency among the memories compared, improving revisit PSNR by 1.1 dB over 2D memories and by 2.6 dB over 3D memories, built on the Wan2.1-1.3B backbone.

**Tools & method (≤3 sentences):** Each observation is addressed as a ray-patch record; at write time a new observation merges into a stored record when their rays nearly coincide and their latents agree, and at read time RayMem retrieves records whose rays enter the target camera's view. Training used 2,400 twenty-second clips from 63 Unreal Engine recordings on eight H100 GPUs, evaluated on 104 held-out test trajectories and the public Orbia benchmark (720 cases).

**Limitation (≤3 sentences):** The authors state in their conclusion that "RayMem assumes a largely static scene; extending it to dynamic content is left for future work." They also report it trails larger models in visual quality and camera control because of its 1.3B backbone, and that its merge-error guarantee holds only under hand-calibrated thresholds (β0, β, δ, θmax, m).

---

# Near-misses
- 2612.13192 · GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling · academic-only (Tsinghua University, Fudan University, Harbin Institute of Technology — no qualifying industry co-author)
- 2612.13049 · ExoRoute: Activity-Aware Exocentric Conditioning for Exocentric-to-Egocentric Video Generation · academic-only (Nanyang Technological University, VinUniversity, University of Electronic Science and Technology of China)
- 2612.13006 · HS-CVR: Test-Time Scaling with World Models for Spatial Reasoning · academic-only (Institute of Automation, Chinese Academy of Sciences; Cardiff University; Wuhan AI Research — all academic/government research institutes, no qualifying company)
- 2612.12968 · Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search · academic-only (University of California, Davis)
- 2612.12818 · RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model · academic-only (Hong Kong University of Science and Technology (Guangzhou), Chinese University of Hong Kong)
- 2612.12812 · Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization (SLING) · academic-only (Sogang University, South Korea)
- 2612.12801 · IGAS: Imagination-Guided Automated Attack Search for World Models · academic-only / off-topic (National University of Defense Technology, Harbin Institute of Technology Shenzhen, Peng Cheng Laboratory, National Key Laboratory of Advanced Communication Networks — all academic/government research institutes, no qualifying company; also primarily adversarial-robustness-of-RL-agents work rather than 3D/world-model/animation/game-engine substance)
