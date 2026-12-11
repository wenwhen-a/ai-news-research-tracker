---
## Agentic Video Motion Editing with Point Tracks
- **arXiv:** 2612.17336 · https://arxiv.org/abs/2612.17336
- **Submitted:** 2026-12-10
- **Authors:** Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu
- **Qualifying affiliation(s):** Adobe (Adobe Research) — Jia-Bin Huang (also lists University of Waterloo and University of Maryland, College Park)
- **Categories:** cs.CV, cs.AI
- **Open release:** code — https://github.com/cdfan0627/Agentic-Video-Motion-Editing (project page: https://agentic-video-motion-editing.github.io/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper tackles text-driven "motion editing" of existing videos — changing what happens (actions, interactions, physical events) rather than just appearance — by representing motion as point tracks. A coding agent converts source tracks into target tracks matching the edit prompt, a track-conditioned video-to-video model renders the result, and a review agent can revise the tracks if the output misses the prompt.
**Purpose (≤3 sentences):** Existing video editors mostly handle appearance edits; the authors target harder motion-level edits (e.g., changing how objects move or interact) while preserving everything else in the scene.
**Breakthrough (≤3 sentences):** The authors report better edit accuracy and scene preservation than open video editors and commercial video generation models on a 20-edit evaluation set, judged automatically (Gemini 4 Argon) and via a 40-participant, 800-vote user study against Aurora and MiniMax-H3.
**Tools & method (≤3 sentences):** The pipeline combines a coding agent (track conversion), a track-conditioned video-to-video diffusion model, and an agentic review/revision loop; inference runs on one NVIDIA RTX PRO 6000 GPU (~13 min per 50-step video), with training costing about 133 GPU-hours.
**Limitation (≤3 sentences):** The authors note edge cases such as a bowling example where fallen pins are treated as rigid (no spin/bounce) and occlusions between them are ignored, and that a compared baseline (Seedance 2.5) completed only 16 of 20 edits so its comparison covers a subset.

---
## Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval
- **arXiv:** 2612.17335 · https://arxiv.org/abs/2612.17335
- **Submitted:** 2026-12-10
- **Authors:** Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, Sunghwan Hong, Takuya Narihira, Kazumi Fukuda, Donghwan Shin, Yuki Mitsufuji, Seungryong Kim
- **Qualifying affiliation(s):** Sony (Sony Group Corporation) — Takuya Narihira, Kazumi Fukuda, Yuki Mitsufuji
- **Categories:** cs.CV
- **Open release:** code — https://github.com/cvlab-kaist/ReMemSplat (project page: https://cvlab-kaist.github.io/ReMemSplat)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents ReMemSplat, a feed-forward streaming 3D Gaussian Splatting method that avoids the redundant Gaussians and error accumulation that prior streaming methods produce in overlapping regions across long video sequences. It combines a 3D Gaussian spatial memory (rendering earlier Gaussians into current views so new queries target only unseen/poorly-reconstructed areas) with a token memory retrieval and streaming token refiner that lets the decoder pull and update relevant earlier tokens.
**Purpose (≤3 sentences):** To make streaming feed-forward Gaussian Splatting scale to very long sequences without the representation growing heavy or degrading as new chunks are processed.
**Breakthrough (≤3 sentences):** The authors report outperforming offline and streaming baselines across five novel-view-synthesis benchmarks (DL3DV, TartanAir/TartanAir V2, Oxford-Spires, ScanNet) plus a separate continual-scene-update benchmark (CL-Splats), and claim the method handles sequences long enough to exhaust offline methods' memory.
**Tools & method (≤3 sentences):** Two memory modules (Gaussian spatial memory and token memory retrieval) feed a streaming token refiner in a feed-forward architecture; computational-cost measurements were run on a single NVIDIA H100 GPU.
**Limitation (≤3 sentences):** The authors state the method "does not yet support dynamic scenes in which objects move continuously within the stream," since it assumes a static scene per chunk — a moving object may be repeatedly treated as a change to refine, leaving blur or trace artifacts rather than being tracked; they suggest temporal Gaussian attributes as future work.

---
## DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation
- **arXiv:** 2612.17071 · https://arxiv.org/abs/2612.17071
- **Submitted:** 2026-12-10
- **Authors:** Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen
- **Qualifying affiliation(s):** NVIDIA — Jun Gao (also lists Sichuan University and University of Michigan). FLAG: borderline — this is an autonomous-driving world model, adjacent to but not a game/general-purpose world model; included on judgment per tracker scope.
- **Categories:** cs.RO (primary), cs.AI
- **Open release:** code + benchmark (promised) — project page https://young-tianyi.github.io/driveverse/, code https://github.com/young-tianyi/driveverse, dataset https://huggingface.co/datasets/Young857/DriveVerse-Final90 (abstract states the pipeline and benchmark "will be publicly released")
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DriveVerse is an agentic driving world model that autonomously constructs high-risk driving scenarios and lets driving policies interact with them in closed loop, combining LLM-based subagents, a traffic execution layer, and a controllable multi-view video generator. An outer loop refines scenarios using reference-based solvability checks and stored experience.
**Purpose (≤3 sentences):** To generate, simulate, and evaluate challenging driving scenarios autonomously, rather than relying on hand-authored or purely data-driven scenario sets, and to stress-test driving policies against them.
**Breakthrough (≤3 sentences):** The authors release a 90-scenario benchmark grounded in Waymo Open Dataset data (DriveVerse Benchmark); across 720 closed-loop rollouts, eight driving-policy configurations succeed only 20–50% of the time overall, with 465 of 720 rollouts (64.58%) failing, which the authors present as evidence of substantial capability gaps in current driving policies.
**Tools & method (≤3 sentences):** The system uses VLM-backed subagents (tested with multiple backbones including GPT-6 variants and DeepSeek-V4.1 Flash), a CARLA-based traffic execution/adversarial-actor layer, and validates its reference policy on the 220-route Bench2Drive closed-loop benchmark; nuScenes and the nuPlan devkit (for comfort-metric thresholds) are also used.
**Limitation (≤3 sentences):** The authors note the reference policy relies on privileged ground-truth information (an oracle setting whose validation is tied to the scenarios it was developed on), that growing the experience memory beyond 40 records lowered scenario discovery (attributed to diluted prompt guidance), and that one tested agent model (Opus 5.5) declined actor-control requests, limiting its evaluation coverage.

---
## Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision
- **arXiv:** 2612.16999 · https://arxiv.org/abs/2612.16999
- **Submitted:** 2026-12-10
- **Authors:** Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay
- **Qualifying affiliation(s):** Samsung (Samsung Research, UK) — Ahmed Bourouis, Savas Ozkan, Andrea Maracani, Mete Ozay. FLAG: borderline
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors argue that video diffusion transformers trained on large-scale video already encode usable 3D spatial knowledge, and expose it for novel view synthesis with two lightweight additions: camera attention adapters (camera-aware positional encoding for relative geometry) and a sparse correspondence loss using epipolar-verified SIFT matches to supervise the adapters' query-key projections. The method generates up to 20 geometrically consistent views at arbitrary camera angles from one or more input images in a single pass.
**Purpose (≤3 sentences):** To unlock latent 3D/geometric knowledge already present in pretrained video DiTs for controllable, multi-view-consistent novel view synthesis, without heavy retraining.
**Breakthrough (≤3 sentences):** With only 2.7% additional trainable parameters (~35.4M adapter params) on a frozen 1.3B-parameter video DiT (Wan 2.1), the authors report up to 28.1 dB PSNR on the SeVA benchmark, outperforming prior methods on two of three splits, and show the generated views can support 3D Gaussian Splatting reconstruction from a single photograph.
**Tools & method (≤3 sentences):** Training used RealEstate10K (~54K sequences) and 8× NVIDIA A40 GPUs; evaluation used the three-split SeVA benchmark (PSNR/SSIM/LPIPS), with inference taking about 67 seconds per scene; the paper is noted as accepted at the OpenSUN3D Workshop, CVPR 2026.
**Limitation (≤3 sentences):** On the diversity split (Split D) the method scores 19.67 dB PSNR, below several baselines (MVSplat 20.42, DepthSplat 20.90, ViewCrafter 20.43), and on the R split it trails regression-based DepthSplat by 0.63 dB; the paper has no dedicated limitations section discussing these gaps.

---
## Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera
- **arXiv:** 2612.16863 · https://arxiv.org/abs/2612.16863
- **Submitted:** 2026-12-10
- **Authors:** Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Yi-Zhe Song, Mete Ozay
- **Qualifying affiliation(s):** Samsung (Samsung R&D Institute UK) — Ahmed Bourouis, Savas Ozkan, Sinan Mutlu, Mete Ozay. FLAG: borderline
- **Categories:** cs.CV
- **Open release:** none found (project page: https://ahmedbourouis.github.io/VideoSRC/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper addresses camera-controlled image-to-video generation, where prior top methods render the first frame using an external depth estimator with unknown scale that treats moving objects as static. The authors propose Video Self-Rendered Conditioning (VideoSRC), where a video diffusion transformer predicts its own depth through its camera-control adapters, uses it to render the first frame along a target trajectory, and feeds those frames back through its inpainting input while masking out moving objects so the model generates their motion.
**Purpose (≤3 sentences):** To get accurate, scale-correct camera control in video generation while still allowing scene objects to move naturally, rather than freezing them as an external-depth pipeline would.
**Breakthrough (≤3 sentences):** The authors report over a 65% reduction in rotation error relative to SCoPE-14B across four benchmarks (RealEstate10K, DL3DV, OmniWorld-Game, PanShot), along with better visual quality and camera-trajectory consistency, and note the model can hold a static camera while objects keep moving.
**Tools & method (≤3 sentences):** Because training videos have known cameras, the depth scale is fixed without inference-time estimation; training used ~79,237 clips across the four datasets, consuming about 1,400 A100 GPU-hours, with inference taking ~16 minutes and 53 GB memory per video on one A100 GPU.
**Limitation (≤3 sentences):** The authors note that for PanShot clips they restricted evaluation to pinhole-camera footage because their renderer assumes a pinhole camera, and that rendering leaves holes the model must generate; the paper has no dedicated limitations section.

---
## Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views
- **arXiv:** 2612.16782 · https://arxiv.org/abs/2612.16782
- **Submitted:** 2026-12-10
- **Authors:** Chinmay Talegaonkar, Roman Shapovalov, Andrea Vedaldi, Tom Monnier
- **Qualifying affiliation(s):** Meta (Reality Labs, Meta) — Roman Shapovalov, Andrea Vedaldi, Tom Monnier
- **Categories:** cs.CV
- **Open release:** none found (project page: https://chinmay0301.github.io/grog3d)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Grog3D reconstructs complete 3D scenes — both visible geometry and inferred hidden geometry — from one or more unposed sparse-view images, by grounding a voxel-based 3D generator in points from a feed-forward reconstructor. It adds a point-to-voxel encoder that preserves fine geometric detail at a cost linear in voxel count, plus reconstructor-aligned data preparation to reduce object-centric bias.
**Purpose (≤3 sentences):** Feed-forward reconstructors capture only visible geometry and leave holes, while image-to-3D generators infer missing geometry but mostly for single objects; Grog3D aims to combine both for complete, textured scene meshes.
**Breakthrough (≤3 sentences):** Trained only on synthetic data, the authors report the method generalizes to real indoor and outdoor captures and achieves the best F1 score on SCRREAM, ScanNet++, and Tanks & Temples for sparse multi-view reconstruction.
**Tools & method (≤3 sentences):** Training data includes SCRREAM, SAGE (SAGE-10K), Infinigen (441 scenes), and an internal collection of artist-made indoor/outdoor scenes; training used 24 GPUs (bfloat16, global batch size 192), and inference runs on a single NVIDIA A100 GPU (110–160 s per multi-chunk run; 20–22 GB peak memory), versus ~30 minutes for an agent baseline. A footnote credits work done during an internship at Meta.
**Limitation (≤3 sentences):** The authors note residual offsets remain visible at outdoor facades and vegetation, that their geometry generator (GenRecon) struggles when input points aren't gravity-aligned (so inputs are gravity-aligned and cameras assumed tilted under 45°), and that resulting textures mainly capture albedo (only sometimes metallicity).

---
## WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors
- **arXiv:** 2612.16406 · https://arxiv.org/abs/2612.16406
- **Submitted:** 2026-12-10
- **Authors:** Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi
- **Qualifying affiliation(s):** VAST — Yan-Pei Cao (also lists Shanghai Jiao Tong University and Xiamen University for other authors). FLAG: borderline — VAST is a 3D/world-generation startup not on the core qualifying list but comparable in tier to listed borderline labs (e.g., World Labs, Decart).
- **Categories:** cs.CV
- **Open release:** none found (project page: https://lynne2k.github.io/WorldWithin/, which hosts 21 pre-generated 3DGS scene results but no code or weights)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** WorldWithin generates 3D scenes natively in world space rather than view space, using learnable "scene registers" alongside video tokens that are decoded into a unified 3D Gaussian scene. This avoids the extra lifting/reconstruction step that conventional camera-conditioned video diffusion models need to produce an explicit 3D asset.
**Purpose (≤3 sentences):** To close the gap between video diffusion models' visual quality and the need for a persistent, renderable 3D scene representation, for both text-to-video and image-to-video conditioning.
**Breakthrough (≤3 sentences):** The authors report strong 3D and photometric consistency on WorldScore-Static (image-to-scene) and on held-out DL3DV-10K/RealEstate10K splits (200 scenes each), producing scenes that can be repeatedly rendered along new camera trajectories after distillation to four sampling steps.
**Tools & method (≤3 sentences):** Training combines structured initialization, depth-regularized novel-view rendering (using Depth Anything 3 pseudo-depth), and distillation guided by a frozen 50-step FlashWorld TI2V scorer; training used 16 A800 GPUs, with inference on a single A800 80GB GPU at batch size one.
**Limitation (≤3 sentences):** The authors state that fixed Gaussian allocation gives predictable latency but "may underrepresent large or intricate scenes," proposing adaptive allocation as future work; ablations show training fails entirely without their first training phase, and a scorer-only variant of phase II trades consistency for lower perceptual quality/text alignment. A compared baseline (FlashWorld) leads on two image-quality metrics in the text-to-scene setting.

---
## ShotFix: Agentic Tree Search for Multi-Shot Video Generation
- **arXiv:** 2612.16083 · https://arxiv.org/abs/2612.16083
- **Submitted:** 2026-12-10
- **Authors:** Hyomin Kim, Seohwan Yun, Ye Rin Kim, Donghwan Chi, Yongjin Kim, Doyup Lee, Sungwoong Kim
- **Qualifying affiliation(s):** Runway — Sungwoong Kim (listed affiliation "Runway"; Doyup Lee's affiliation is ambiguous in the extracted text but is positioned with the same group). FLAG: borderline
- **Categories:** cs.CV
- **Open release:** none found (code promised "with grader prompts" but no link given)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** ShotFix is a training-free, multi-agent tree-search framework that fixes multi-shot video generation outputs after a script is split into shots, addressing cases where single-pass generation omits objects, leaves actions incomplete, or lets characters drift from reference images. It uses four VLM agents — an Evaluator (reports clip failures), a Proposer (suggests fixes), a Selector (chooses which fixes to run), and a Connector (carries new objects/places/state changes into later shots) — searching over possible corrections per shot.
**Purpose (≤3 sentences):** To improve script-following, cross-shot consistency, and character/motion quality in agent-driven multi-shot video generation without retraining the underlying generation models.
**Breakthrough (≤3 sentences):** On 30 multi-shot scripts, the authors report better script following, cross-shot consistency, and motion quality than existing video generation agents; in a 10-script human evaluation, ShotFix was ranked best overall by 9 of 10 participants and was best on 8 of the 10 scripts.
**Tools & method (≤3 sentences):** Based on citation placement, the paper appears to use Gemini-family models for video/image generation and as VLM agents, and compares against open-source alternatives including MiniMax H3 and Qwen-Image-2.1 in an appendix ablation.
**Limitation (≤3 sentences):** The authors' own "Limitations and Future Work" section states ShotFix "corrects only the failures that its Evaluator reports" (missed or falsely-flagged failures hurt results), that the Connector edits only the next shot's prompts (so resized objects reach later shots only as text description), and that evaluation covers only 4-shot scripts and excludes audio/dialogue; they also note the benchmark's VLM grader shares the same model as the Evaluator, a potential scoring bias mitigated only by the separate human evaluation.

# Near-misses
- 2612.17285 · Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators · false positive: "Tencent" match was the benchmarked checkpoint "tencent/HunyuanImage-3.0-Instruct," not an author affiliation; real authors are UC Santa Barbara/UCLA/UC Santa Cruz academics only — no qualifying industry affiliation, and topic is a generic visual-reasoning diagnostic rather than 3D/world models/character animation/game engines.
- 2612.17132 · Real-Time VLAs with World Model Foresight · false positive: "Meta" match was the Meta-World robotics benchmark and "ByteDance" had no actual occurrence ("seed" refers to random evaluation seeds); real affiliations are Tsinghua University, Peking University, and Velabot AI (not a qualifying/comparable company) — no qualifying industry affiliation.
- 2612.16738 · When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models · affiliation unverifiable — the HTML version exists but contains no author/affiliation block at all (goes directly from title to abstract); the word "Google" does not appear anywhere in the text, confirming the raw "Google Scholar" match was spurious, but no company affiliation could be confirmed either way.
- 2612.16687 · Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting · affiliation unverifiable (no HTML version exists for this paper; only PDF/TeX source are offered, and no PDF fallback is allowed).
- 2612.16375 · CareCall-Bench: Do AI Front-Desk Agents Stay Safe and Private When Patients Call in Hinglish? · off-topic (medical/healthcare call-center benchmark); also false positive on company — the real author affiliation is "Surgy Health," not Amazon (Amazon Bedrock is mentioned only as a tool used, not an author's employer).
- 2612.16144 · Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning · affiliation unverifiable (no HTML version exists for this paper; only PDF/TeX source are offered, and no PDF fallback is allowed).
- 2612.15943 · Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles · off-topic — despite a genuine Microsoft Research affiliation (Vibhav Vineet, confirmed via an internship footnote), the paper is about grid-style visual puzzles (Sokoban, sliding-tile, Lights Out, Tower of Hanoi, mazes, memory/card-matching games), not 3D, world models, character animation, or game engines.
