## WorldBind

- **arXiv:** 2612.47186 · https://arxiv.org/abs/2612.47186
- **Submitted:** 2026-12-29
- **Authors:** Zijie Wu, Wenbo Hu, Wangbo Yu, Kunhao Liu, Menghan Xia, Ying Shan, Xiang Bai
- **Qualifying affiliation(s):** Tencent IEG (ARC Lab) — Zijie Wu, Wangbo Yu, Kunhao Liu, Ying Shan (listed affiliation: "Huazhong University of Science and Technology; ARC Lab, Tencent IEG")
- **Categories:** cs.CV
- **Open release:** demo (project page https://jarrentwu1031.github.io/WorldBind)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** WorldBind is a memory mechanism for video world models that pairs surfel-based explicit 3D geometry with textures from historical keyframes. It tracks surface correspondences in 2D, updates 3D geometry only when multi-view rays agree, and warps trusted earlier keyframes through surfel depth to build aligned conditioning views for generation.
**Purpose (≤3 sentences):** Existing explicit 3D memories for video world models associate surfaces by noisy 3D proximity, causing false splits/merges and overwriting; retrieval-based memories lack consistent 3D alignment across novel views and accumulate drifted revisit frames. WorldBind aims to keep long-horizon generated scenes consistent across revisits without this degradation.
**Breakthrough (≤3 sentences):** The authors report closed-loop drift of 0.33 px after 7 revisit cycles (961 frames) with 24.82 dB self-PSNR, memory growth of only 1.01× from revisit 1 to 7 (versus 2.66×–5.47× for baselines), and the top overall score (82.64) on the ORBIA long-horizon roaming benchmark versus 81.29 for the next-best baseline (WorldCrafter).
**Tools & method (≤3 sentences):** Built on the Helios-base video model at 640×384 resolution, fine-tuned on 6,011 DL3DV videos for 10,000 steps across 32 GPUs. Evaluated on memory-corruption tests, multi-cycle revisits, long-horizon roaming benchmarks, and controlled backend tests on DL3DV streams.
**Limitation (≤3 sentences):** The method targets static scenes and does not explicitly model dynamic objects. It relies on off-the-shelf depth estimation and 2D matching, which the authors say can degrade on sub-grid thin structures, featureless or specular surfaces, and extreme viewpoint changes.

## PixelWorld

- **arXiv:** 2612.47147 · https://arxiv.org/abs/2612.47147
- **Submitted:** 2026-12-29
- **Authors:** Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi, Wenqian Zhang, Feiyang Liu, Cheng Ye, Yixuan Ye, Yatian Pang, Siyuan Wang, Zhen Liu, Yandong Wen, Weiyang Liu
- **Qualifying affiliation(s):** ByteDance, NVIDIA (the paper's affiliation list contains 10 institutions — CUHK, ByteDance, Westlake University, ZJU, CUHK-SZ, NEU, SCUT, UCSD, CSU, NVIDIA — but the per-author superscript mapping is broken/unrenderable in both the abs and HTML pages, so the exact author↔affiliation pairing could not be confirmed; ByteDance and NVIDIA are confirmed as genuine listed institutions, not Scholar-link artifacts)
- **Categories:** cs.AI (primary), cs.CV (cross-listed)
- **Open release:** code (https://github.com/Sphere-AI-Lab/PixelWorld), demo/project page (https://spherelab.ai/PixelWorld)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PixelWorld is a training-free "pixel programming" framework in which an LLM writes and executes Python code (NumPy, SciPy, OpenCV, Pillow) to compute scene dynamics and output raw RGB frames directly, without physics engines, 3D renderers, or diffusion models. It is evaluated across nine benchmarks spanning physical video, embodied video, and image tasks, testing 14 multimodal LLM backbones.
**Purpose (≤3 sentences):** Video generators remain visually realistic but struggle with physical consistency; hybrid approaches that decouple LLM-driven 3D scene construction from diffusion rendering can distort geometry/materials, and the diffusion step can still alter prescribed motion. PixelWorld aims to model physical dynamics directly in pixel space to avoid these failure modes.
**Breakthrough (≤3 sentences):** The authors report that PixelWorld with GPT-6.3-Astra outperforms all compared diffusion and hybrid baselines on primary metrics across the nine benchmarks (e.g., 60.46 vs. 42.68 on Physics-IQ, 73.54 vs. 42.46 on World Models' Last Exam for the best standalone generators shown), that many LLM backbones broadly surpass existing video generators on physical video tasks, and that some configurations cost less per video than commercial video APIs.
**Tools & method (≤3 sentences):** The sandbox blocks network access and pretrained vision models, restricting the LLM to numerical/image-processing libraries. Benchmarks used include Physics-IQ, World Models' Last Exam, PhyGenBench, PCVE, RBench, RoboJudge, WorldArena2, OmniPhys, and PhyEditBench; controlled comparisons were also run against Blender and Blender-plus-diffusion using GPT-6.2-Sol.
**Limitation (≤3 sentences):** The authors state single-frame parameter ambiguity limits forward prediction, and that moving cameras, large disocclusions, and execution latency remain open challenges. They also note that synthesizing high-frequency natural textures from scratch requires substantial procedural rendering code and is weaker on visual realism, and that post-draft visual revision adds API cost for only marginal accuracy gains.

## MixWorld

- **arXiv:** 2612.47093 · https://arxiv.org/abs/2612.47093
- **Submitted:** 2026-12-29
- **Authors:** Lei Huang, Abhay Deshpande, Samuel M. Bateman, Edison Zhu, Muhammad Zubair Irshad, Sergey Zakharov, Zhengbo Zou, Dhruv Shah
- **Qualifying affiliation(s):** Toyota Research Institute (listed as one of the paper's three affiliations, alongside Princeton University and Columbia University; per-author mapping not resolvable from the HTML author block) — FLAG: borderline
- **Categories:** cs.RO
- **Open release:** demo (project page https://mixworldmodel.github.io/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MixWorld is a family of robotic world models jointly trained on real-world (DROID, ~95k trajectories) and simulated (MolmoBot-Data, ~550k episodes) robot trajectories, built on the Ctrl-World checkpoint (Stable Video Diffusion backbone). The authors test naïve data mixing (full fine-tuning) and LoRA fine-tuning with a latent dynamics consistency loss.
**Purpose (≤3 sentences):** Action-conditioned robotic world models need training data spanning diverse interactions and camera viewpoints, but large real-world robot datasets are mostly successful demonstrations and collecting more off-nominal real data (missed grasps, inter-object contacts) is costly. MixWorld investigates whether large-scale simulation data can complement limited real data for this purpose.
**Breakthrough (≤3 sentences):** The authors report Spearman rank correlation for policy evaluation rising from 0.196 to 0.475 relative to Ctrl-World, Best-of-N test-time search success rising to 52.5% (vs. 33.3% base policy, 35.8% Ctrl-World — a 16.7-point gain), and WorldArena overall score rising from 60.76 to 63.41 for naïve mixing.
**Tools & method (≤3 sentences):** Hardware: a Franka Research 3 arm with a Robotiq 2F-85 gripper, two ZED 2i exocentric cameras, and a ZED Mini wrist camera; training used eight NVIDIA H200 GPUs for 2–3 days. Evaluated across three real-world datasets against the Ctrl-World baseline.
**Limitation (≤3 sentences):** The authors state the simulation data mostly covers rigid-object pick-and-place, so benefits for deformable objects and complex contact are untested. They explored only a limited range of simulation-to-real mixing ratios, and leave systematic generation of counterfactual interactions in simulation to future work.

## PwP: Panoramas without Panoramas

- **arXiv:** 2612.46997 · https://arxiv.org/abs/2612.46997
- **Submitted:** 2026-12-29
- **Authors:** Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren
- **Qualifying affiliation(s):** Bosch Research — Xinyu Huang, Wenbin He, Hengyuan Zhang, Liu Ren — FLAG: borderline (not on the main tracked-company list)
- **Categories:** cs.CV
- **Open release:** demo (project page https://pwp-360.github.io/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PwP is a two-stage camera-controlled 360° (equirectangular) video diffusion framework. Stage I learns a general panoramic prior from curated 360° videos (360-1M) with point-cloud-rendered camera-path control; Stage II adapts that prior to a target domain (e.g. driving) using only calibrated perspective multi-view videos, with seam/vehicle masks excluding unreliable pixels during supervision.
**Purpose (≤3 sentences):** Diffusion models can generate 360° video, but adapting them to specialized domains like driving is difficult because full panoramic video for those domains is scarce, while calibrated perspective multi-camera video is common. PwP aims to adapt 360° generation to such domains without needing domain-specific panoramic training data.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art results on target-domain and general-domain evaluations, with gains on nearly all metrics; on Waymo+Argoverse 2, PwP with multi-view input reaches 19.67 PSNR / 256.02 FVD versus 11.61 PSNR / 585.30 FVD for the best external baseline (Argus, single-view).
**Tools & method (≤3 sentences):** Built on Cosmos-Transfer2.5-2B, generating 93-frame ERP videos at 1024×512; trained with eight GPUs, one clip per GPU, global batch size 8, bfloat16. Evaluated on four 50-sequence test sets (Waymo+Argoverse 2, nuScenes cross-dataset, two 360-1M sets); a fine-tuned STCDiT upscaler to 4K is described but not applied to the reported results.
**Limitation (≤3 sentences):** The authors note driving camera rigs leave some spherical regions without direct target-domain supervision, so those regions depend mainly on the Stage I general-domain prior. Generation may be less reliable when target-domain content differs substantially from the general-domain panoramas used for pretraining.

## FlashMimic

- **arXiv:** 2612.45543 · https://arxiv.org/abs/2612.45543
- **Submitted:** 2026-12-28
- **Authors:** Zhanxiang Cao, Simiao Wang, Mingrui Yu, Jiaxi Huang, Liangyu Qin, Xiaofan Li, Tianyue Zhan, Haoyang Li, Liyun Yan, Yang Zhang, Keqi Zhu, Yizhi Chen, Shengcheng Fu, Chuxuan Huang, Jiangwei Zhong, Qiao Sun, Chen Zhang, Hanqing Cui, Yufei Jia, Yue Gao
- **Qualifying affiliation(s):** Lenovo Research — Jiangwei Zhong, Qiao Sun, Chen Zhang — FLAG: borderline (not on the main tracked-company list)
- **Categories:** cs.RO (primary), cs.LG (cross-listed)
- **Open release:** demo (project page https://flashmimic.github.io); datasets used include public Hugging Face sets (CMRobot/MotionDecode, bones-studio/seed) but no FlashMimic-specific code/weights repo was found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** FlashMimic is a model-free reinforcement-learning method for generalist humanoid whole-body motion tracking, trained directly in rigid-body physics (not a learned world model). It combines a residual policy with distributional value decomposition, normalization for non-stationary replay, dual-scale tracking kernels, and systems optimizations (dual-stream CUDA graphs, host-pinned zero-copy motion storage, GPU prioritized replay).
**Purpose (≤3 sentences):** The paper asks whether model-free RL trained directly in physics can match the single-GPU training speed of differentiable world-model methods for humanoid motion tracking, while avoiding the closed-loop drift that world-model approaches can accumulate.
**Breakthrough (≤3 sentences):** The authors report 99.97% fall-free completion (95.12% strict completion, 8.34 mm local error) on a 129,430-clip motion library after 1.5 hours of training on one H200 GPU, with mean root drift of 56.0 mm versus 136.3 mm for an equal-budget world-model baseline (PartyMimic) — about 58.9% lower. It also generalizes to 52 held-out actors (94.13% strict completion), LAFAN1 (62.45% strict completion), and MotionDecode-228, and was deployed hardware-randomized on a physical Unitree G1 without real-world fine-tuning.
**Tools & method (≤3 sentences):** Evaluated against a world-model baseline (PartyMimic) on a 129k-clip motion library, held-out actors, LAFAN1, and MotionDecode-228; also tested on a second humanoid morphology (EngineAI T800) and deployed on a physical Unitree G1.
**Limitation (≤3 sentences):** The authors state world models retain higher survival on floor-recovery tasks (e.g. 33.9% vs. 85.6% for PartyMimic on MotionDecode ground recovery), and FlashMimic trails under compound stress conditions. They also note cross-simulator/actuator-torque differences confound some comparisons, and one of two training seeds destabilized in a 6-hour run.

# Near-misses

- 2612.46967 · Mackey-SE(3)-RoPE · no qualifying industry author — real affiliations are Qiuzhen College/Tsinghua University, Institute of Artificial Intelligence (China Telecom/TeleAI); no Google/DeepMind author found in the HTML author block (the "Google" association is not a genuine affiliation).
- 2612.46412 · BlockFit · purely academic — authors are from Nanjing University of Science and Technology only; no Google/DeepMind or other tracked-industry affiliation found.
- 2612.46247 · PASAR-3D · affiliation unverifiable (no HTML version; both https://arxiv.org/html/2612.46247 and the v1-suffixed URL return 404, so the affiliation block could not be checked; per rules the PDF was not used).
- 2612.45978 · Auditing world models with limited controller access · off-topic (generic statistical auditing/evaluation methodology for learned predictive simulators, not a video/3D/game/character world model) and no qualifying industry author (ALLOS AI LIMITED and University of Oxford only; no Google/DeepMind affiliation found).
