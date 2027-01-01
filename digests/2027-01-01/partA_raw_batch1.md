## WorldRW: Consistent Long-Range World Generation by Learning to Read and Write an Online 3D Gaussian Scene
- **arXiv:** 2612.51197 · https://arxiv.org/abs/2612.51197
- **Submitted:** 2026-12-31
- **Authors:** Jiahua Dong, Shuai Tang, Yu-Xiong Wang
- **Qualifying affiliation(s):** Google — Shuai Tang (listed affiliation); Jiahua Dong (UIUC, work done during a Google internship per footnote)
- **Categories:** cs.CV
- **Open release:** demo (project page https://worldrw.github.io/; no explicit code/weights release statement found in the visible text)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Video world models can extend a single image into a long, camera-controlled exploration, but keeping the generated scene consistent over long ranges is hard because existing memories either lack an explicit 3D scene or accumulate early errors that are rarely corrected. WorldRW addresses this by maintaining one consolidated 3D Gaussian scene as memory, with a feed-forward "writer" that inserts each new generated segment and revises overlapping earlier content, and a generator that "reads" the scene to correct local errors in a closed training loop.
**Purpose (≤3 sentences):** To produce long-range, camera-controllable world generation that stays visually and geometrically consistent as the explored scene grows, rather than drifting or duplicating content.
**Breakthrough (≤3 sentences):** The authors report better consistency and realism than recent world models on DL3DV and RealEstate10K, with gains carrying over to out-of-domain scenes from Mip-NeRF 360 and Tanks and Temples. They also report that the "writer" module alone outperforms existing online feed-forward 3D Gaussian reconstruction methods on real video, and that a distilled four-step version of the generator runs at 7 fps.
**Tools & method (≤3 sentences):** The core components are a feed-forward scene-updater that writes/overwrites regions of a shared 3D Gaussian scene and a video generator trained in closed loop to read that scene and fix local errors; evaluation uses DL3DV, RealEstate10K, Mip-NeRF 360, and Tanks and Temples. A distillation step reduces the generator to four sampling steps for near-real-time (7 fps) operation.
**Limitation (≤3 sentences):** The paper does not state explicit failure modes or limitations in the portion reviewed; the supplementary/limitations section was not fully retrievable from the fetched HTML. No code/weights release is confirmed, only a project page.

## DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models
- **arXiv:** 2612.51192 · https://arxiv.org/abs/2612.51192
- **Submitted:** 2026-12-31
- **Authors:** Junyu Zhang, Mingtong Zhang, Runpei Dong, Xialin He, Edison Zhu, Yuchen Zhou, Saurabh Gupta, C. Karen Liu, Dhruv Shah, Huan Zhang, Jiayuan Mao
- **Qualifying affiliation(s):** Amazon — "Amazon FAR" listed among the affiliations for Runpei Dong / Xialin He / Jiayuan Mao (per-author superscript mapping was lost in HTML extraction, but "Amazon FAR" appears as one of the stated author affiliations)
- **Categories:** cs.RO
- **Open release:** demo (project page https://projects.thelabone.org/dreamone/; no code/weights release statement found in the visible text)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper targets getting world-action models to transfer their video-based knowledge of physical interactions and language to robot actions, especially on unseen tasks, without new action demonstrations. DreamOne is a test-time self-improvement framework built on the idea that imagining successful video futures improves action prediction, and that imagined videos are easier to judge for success than raw actions.
**Purpose (≤3 sentences):** To let a unified world-action model improve its own generalization to novel manipulation tasks at test time, using only video imagination and video-based judging rather than action-labeled data or physical trial-and-error.
**Breakthrough (≤3 sentences):** The authors report that DreamOne improves generalization to unseen tasks in both simulation and real-world Franka manipulation experiments while preserving previously learned capabilities, with further gains from iterating the self-improvement loop. They also report that video-only training shows "favorable scaling behavior" and adapts without action labels.
**Tools & method (≤3 sentences):** DreamOne generates imagined video trajectories for unseen tasks, uses a video-understanding component to select successful rollouts, and fine-tunes the unified model on those selected rollouts without action demonstrations or physical execution. Evaluation combines simulated tasks with real-world Franka arm manipulation.
**Limitation (≤3 sentences):** The visible text does not state explicit limitations; the full appendix was not retrievable from the fetched HTML. Per-author affiliation mapping in the available HTML was ambiguous, though Amazon FAR is clearly listed as one of the paper's affiliations.

## The Next Step in 3D Generation Post-Training
- **arXiv:** 2612.50153 · https://arxiv.org/abs/2612.50153
- **Submitted:** 2026-12-31
- **Authors:** Cao Duy, Hong-Phuc Lai, Anh Tran, Phong Nguyen
- **Qualifying affiliation(s):** Qualcomm — all four authors listed as Qualcomm AI Research (an initiative of Qualcomm Technologies, Inc., per footnote)
- **Categories:** cs.CV (primary), cs.GR, cs.RO
- **Open release:** demo (project page https://caoduycp03.github.io/projects/Next3DGen; no explicit code/weights release statement found in the visible text)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Post-training alignment (with human preferences/task goals) is widely used in language and image models but underexplored for 3D generation, where existing methods mostly target text-to-3D only, are architecture-specific, and use weakly justified reward/rendering designs. The paper introduces "Next3DGen," a post-training framework meant to generalize across text- and image-conditioned 3D generation and across single-stage and multi-stage generative architectures.
**Purpose (≤3 sentences):** To build a more general and better-justified post-training recipe for 3D generative models that improves visual quality, condition alignment, and 3D plausibility without the narrow assumptions of prior post-training methods.
**Breakthrough (≤3 sentences):** For image-to-3D, the authors apply complementary rewards to the reference-aligned view and its opposite view simultaneously, which they report improves unseen regions while preserving alignment to the input view. For multi-stage models, tree-structured rollouts with stage-specific credit assignment jointly optimize geometry and texture; the authors report gains over both pretrained baselines and existing post-training methods at comparable training efficiency.
**Tools & method (≤3 sentences):** The framework includes an explicit 3D-quality-criteria reward pipeline, paired/opposite-view rewards for image-to-3D, and tree-structured rollout search with stage-specific credit assignment for multi-stage pipelines. It is evaluated across both text-conditioned and image-conditioned 3D generation settings.
**Limitation (≤3 sentences):** The visible text does not enumerate explicit limitations; the appendix was not fully retrievable. Release is currently limited to a project page, with no stated code or weights availability.

## One Objective Is Not Enough: Benchmarking Complementary Learning Objectives for Robust World Models
- **arXiv:** 2612.49893 · https://arxiv.org/abs/2612.49893
- **Submitted:** 2026-12-31
- **Authors:** Shubh Garg, Divyansh Pandey, Kapil Wanaskar, Aman Chadha, Vinija Jain, Gaytri Jena, Amit Sheth
- **Qualifying affiliation(s):** Meta — Vinija Jain (footnote: "Work done outside role at Meta"); Apple — Aman Chadha (footnote: "Work done outside role at Apple"). Note: both carry an explicit disclaimer that the work was done outside their company role, so treat as a borderline qualification — **FLAG: borderline**
- **Categories:** cs.CV (primary), cs.RO; ACM classes I.2.6, I.2.10, I.2.9
- **Open release:** none (authors state "Pair lists and scoring code will be released at camera-ready," no link yet)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper is a diagnostic benchmark plus a controlled multi-objective training framework for studying whether world models can ignore nuisance scene changes (e.g., lighting) while still detecting real changes. The authors report that a large pretrained video world model, Meta's V-JEPA 2, ranks lighting changes above moved-object changes after camera rotation, and that prediction-only objectives reach at most 0.55 AUC on their revisit task.
**Purpose (≤3 sentences):** To show empirically and theoretically that a single prediction-based training objective cannot reliably separate genuine world state changes from nuisance variation, and to test whether adding a second, complementary objective fixes this.
**Breakthrough (≤3 sentences):** The authors report that adding a second objective they call "interaction contrast" (which needs no manual change annotations) raises revisit AUC from 0.54 to 0.77 and improves discrimination under darkness. They support this with an identifiability argument and a simulation sweep, and note the normal-light difference from DINOv3 was not statistically significant.
**Tools & method (≤3 sentences):** The benchmark has six test sets totaling 9,311 pairs, used to probe objects such as V-JEPA 2 and DINOv3 alongside their own multi-objective training setup. Claude and ChatGPT are disclosed as having assisted with code/editing, with authors stating they verified all reported numbers.
**Limitation (≤3 sentences):** Code and pair lists are not yet released (promised at camera-ready only). The authors' own qualifying affiliations (Meta, Apple) are explicitly disclaimed as "work done outside role," so the corporate link is weaker than a standard affiliation.

## ScoutNVS: Learning Where to Look for Long-Context Real-Time View Synthesis
- **arXiv:** 2612.49472 · https://arxiv.org/abs/2612.49472
- **Submitted:** 2026-12-30
- **Authors:** Youngrae Kim, Srinivas Kaza, Stephen Lombardi, Tiancheng Sun, Kathryn Heal, C.-C. Jay Kuo, Peter Anthony Beerel, Xuan Luo
- **Qualifying affiliation(s):** Google — Srinivas Kaza, Stephen Lombardi, Tiancheng Sun, Kathryn Heal, Xuan Luo (all listed with Google affiliation); Youngrae Kim jointly USC/Google
- **Categories:** cs.CV (primary), cs.GR, cs.LG
- **Open release:** demo (project page https://scoutnvs.github.io/; no explicit code/weights release statement found in the visible text)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper tackles online novel view synthesis, where a scene must be rendered from new viewpoints using only the frames a moving camera has seen so far, and where growing context typically causes existing methods to lose detail or slow down. ScoutNVS is a streaming model that uses a low-resolution "scout" network, run on every frame, whose attention pattern selects which stored-frame regions a high-resolution renderer should use for the target view.
**Purpose (≤3 sentences):** To allow real-time view synthesis whose quality keeps improving as the camera explores longer, without rendering cost growing with the length of the accumulated context.
**Breakthrough (≤3 sentences):** The authors report that performance keeps improving as context grows, that the model can recover content it observed hundreds of frames earlier, and that it runs at 25–30 FPS at 512² resolution. They summarize their core claim as: long context helps view synthesis "if the model knows where to look."
**Tools & method (≤3 sentences):** The architecture splits work between a cheap low-resolution "scout" that scans every frame and selects relevant stored regions, and a high-resolution model that renders only from those selected regions, decoupling render cost from total context length. Training reportedly used 64 H100 GPUs, per the paper, though the acknowledgments do not say who supplied them.
**Limitation (≤3 sentences):** The visible text does not state explicit failure modes; the full paper body (beyond ~100k characters of the HTML) was not fully reviewed. Only a project page is confirmed; no code/weights release statement was found.

## MatDuet: Agentic Procedural Material Extraction from Generative Video Models
- **arXiv:** 2612.49288 · https://arxiv.org/abs/2612.49288
- **Submitted:** 2026-12-30
- **Authors:** Chong Zeng, Xuanda Yang, Lvmin Zhang, Miloš Hašan, Maneesh Agrawala
- **Qualifying affiliation(s):** NVIDIA — Miloš Hašan
- **Categories:** cs.CV (primary), cs.AI, cs.GR
- **Open release:** code (project page https://matduet-agent.github.io/ hosts code, data, and additional results; reproducibility statement says the full implementation, including the differentiable renderer, is released as open source). Model weights for MatDuet itself are not released — it reuses frozen third-party checkpoints (VideoNeuMat, VLMaterial).
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MatDuet turns an image of a material, a text prompt, or both into an executable procedural shader program rather than a flat texture. A finetuned video generator first produces an 81-frame sequence of the material under varied lighting/viewpoints, from which six frontal relightings and six oblique views are selected as supervision targets.
**Purpose (≤3 sentences):** To recover resolution-independent, editable procedural materials (as Blender shader code) from generative video priors, instead of producing fixed-resolution texture maps.
**Breakthrough (≤3 sentences):** The authors report a 9.3–26.1% LPIPS reduction relative to the strongest baseline across their test datasets. They support this with ablations isolating the contributions of input augmentation, agentic search, differentiable refinement, and test-time scaling.
**Tools & method (≤3 sentences):** A coding agent writes a Blender shader program and declares its continuous parameters; a differentiable renderer fits those parameters to the six frontal and six oblique views selected from the generated video; the agent then revises the program using the fitting results and a visual critique step. The method depends on a finetuned video generator plus frozen checkpoints from prior work (VideoNeuMat for the video model, VLMaterial).
**Limitation (≤3 sentences):** MatDuet's own model weights are not released; it builds on frozen third-party checkpoints rather than training its own generative backbone end-to-end. The paper does not state further limitations in the portion reviewed.

# Near-misses
- 2612.51096 · Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer · sole author is an independent researcher (no company affiliation at all); also off-topic — the paper is about LLM reasoning/token compression via reinforcement learning, not 3D/world models/character animation/game engines. "Google"/"Amazon" flags not found as a company affiliation anywhere in the text (false-positive regex hit, likely on "Google Gemini" used as a drafting tool).
- 2612.51054 · PrefixSplat: Shared Level of Detail for Multi-Camera Gaussian Splatting · sole author (Cosmin Bararu) with no institutional or company affiliation listed at all in the HTML (not even a university). "Google"/"NVIDIA" flags are false positives — they refer to OpenAI Codex/Google Gemini and Apple M5/NVIDIA L40S being used merely as tools/hardware in the experiments, not as author affiliations.
- 2612.50274 · TwinRecon: Unposed Generative Reconstruction via Coupled Shape-Pointmap Diffusion · authors affiliated only with The Chinese University of Hong Kong (Shenzhen) and VAST (Beijing) — VAST is a 3D-generation startup, not on the qualifying or borderline company list. No tracked-company affiliation found.
- 2612.50024 · STGSD: Street Gaussians with DIFIX for High-Quality Novel View Synthesis · academic-only authors, all affiliated solely with Chongqing University; no company affiliation found anywhere in the text.
- 2612.49567 · StageDraft: A Stage-Wise Planning-Guided 2D Drafting Framework for Physical Video Generation · affiliation unverifiable — no HTML version exists at arxiv.org/html/2612.49567 (404, tried with and without v1 suffix); per instructions, treated as near-miss without PDF fallback.
- 2612.49493 · Physics Shaped by Loss: Learning and Using Physical Representations under Flow Matching and Noise Prediction · authors affiliated only with University of Toronto, McGill University, University of Waterloo, and "The Intelligent Search Company (TISC)" — none on the qualifying/borderline company list. The "ByteDance" flag is not found anywhere in the author/affiliation block — false positive.
- 2612.49308 · OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control · affiliation unverifiable — no HTML version exists at arxiv.org/html/2612.49308 (404, tried with and without v1 suffix); per instructions, treated as near-miss without PDF fallback. (27-author paper with many academic-looking names; the "Google" flag could not be independently verified.)
