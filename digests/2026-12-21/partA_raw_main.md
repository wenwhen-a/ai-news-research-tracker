## Delta3R: Delta Memory for Streaming 3D Reconstruction
- **arXiv:** 2612.31363 · https://arxiv.org/abs/2612.31363
- **Submitted:** 2026-12-18
- **Authors:** Yang Liu, Zhenwei Wang, Yijia Guo, Pengfei Wang, Chenjie Cao, Junta Wu, Penghao Zhao, Jinhao Zhang, Junran Peng, Tengfei Wang, Chunchao Guo, Zhaoxiang Zhang
- **Qualifying affiliation(s):** Tencent (Tencent Hunyuan) — the HTML author block lists "Hong Kong Polytechnic University, Tencent, University of Science and Technology Beijing" together after Junran Peng with no exact per-author mapping given; separately, a footnote states one (unnamed) contributor's work was done during an internship at Tencent Hunyuan. Other co-authors are at NLPR/Institute of Automation (Chinese Academy of Sciences), University of Chinese Academy of Sciences, and Peking University (academic).
- **Categories:** cs.CV
- **Open release:** none found on the project page (no code/weights/demo link stated; only supplementary videos are mentioned, with no link provided)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present Delta3R, a streaming 3D reconstruction model that recovers camera poses and scene geometry online from video, built around Frame-wise Delta Attention (FDA), which updates a fixed-size recurrent memory using all tokens in an incoming frame with content-adaptive write strengths. A chunkwise implementation of FDA is reported to cut module-level peak memory by about 40% versus token-wise KDA. The model is initialized from a 1B-parameter VGGT-Ω checkpoint.

**Purpose (≤3 sentences):** The authors state that streaming 3D reconstruction must preserve long- and short-range geometric evidence within bounded memory and per-frame computation while limiting error accumulation over long sequences, and that this is the central challenge their work targets.

**Breakthrough (≤3 sentences):** On the extended SpatialBench Dense benchmark (the authors describe it as 119 scenes from 16 datasets in the abstract, and 109 scenes from 15 datasets plus 10 Oxford Spires sequences in the method section), the authors report Direct Mode improves over the strongest prior method by 2.6 points on AUC@30, 9.7 points on depth accuracy, and 4.6 points on point-cloud F-Score. Against token-wise KDA, they report the chunkwise FDA implementation gives 1.11–1.78× forward and 1.33–1.69× backward speedups with 39.0–41.4% lower peak memory.

**Tools & method (≤3 sentences):** The model combines FDA with anchored sliding-window attention for local correspondence, intermediate camera supervision, and a residual relative pose head refining a pretrained absolute pose decoder. Hardware used for experiments is not stated in the available text.

**Limitation (≤3 sentences):** The authors state global trajectory drift persists, with ATEnorm about 1.1% higher than the strongest comparison method (LingBot-Map); they also note Direct Mode's accumulated prediction errors can limit its effective horizon, and that their VO Mode improves pose accuracy at the cost of lower depth accuracy and point-cloud quality.

---

## Contact Compensates for Occlusion: Adapting Pose Trackers with Contacts
- **arXiv:** 2612.31204 · https://arxiv.org/abs/2612.31204
- **Submitted:** 2026-12-18
- **Authors:** Irmak Guzey, Blake Chang, Matthew Chang, Jitendra Malik, Homanga Bharadhwaj
- **Qualifying affiliation(s):** Amazon (Amazon FAR) — the author block lists "New York University / Amazon FAR / UC Berkeley / Johns Hopkins University" together with no per-author mapping given on the page.
- **Categories:** cs.CV
- **Open release:** none yet — the authors state they "will open-source" code, but no repository link or weights are given
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present Contact CO., a fine-tune of the FoundationPose 6D object-pose tracker that adds 3D hand-object contact points as an extra input channel aligned with its RGB-D crops, plus a contact loss pulling the predicted object surface toward those points, to handle hand-occlusion during manipulation.

**Purpose (≤3 sentences):** The authors state that pose trackers such as FoundationPose often fail when a hand occludes the tracked object during interaction, even though the hand's contact with the object carries a useful 3D cue that existing trackers do not use.

**Breakthrough (≤3 sentences):** The authors report that in strictly occluded windows, Contact CO. reaches 34.3% ADD<0.1d recall versus 17.5% for a vision-only fine-tuned baseline and 3.5% for pretrained FoundationPose; on ADD-S<0.1d recall they report 64.5% versus 41.1% for the vision-only baseline. They report that zeroing the contact input at test time drops recall to 17.8%, showing the contact signal drives the gain.

**Tools & method (≤3 sentences):** Training contacts come from hand and object geometry in existing motion-capture datasets (HOT3D, ARCTIC, OakInk2), so the authors state no tactile data was collected for training; they additionally collected a 40-recording in-the-wild dataset with Wuji tactile gloves and a Meta Quest 3 headset for qualitative evaluation. Training used one NVIDIA L40S GPU for about 12 hours over 100k steps.

**Limitation (≤3 sentences):** The authors state the method requires an object mesh, that performance depends on the accuracy of the contact input (inaccurate contacts can shift the predicted pose), and that contact alone cannot resolve rotations about an object's symmetry axis; estimating reliable contact from vision alone is named as future work.

---

## ReFactor: Reflection-Augmented Agentic Video Generation
- **arXiv:** 2612.30972 · https://arxiv.org/abs/2612.30972
- **Submitted:** 2026-12-18
- **Authors:** Hohei Chan, Mingxuan Zhu, Shiyuan Liu, Xin Wu, Jiexin Wang, Yi Cai, Junying Chen, Mengchen Zhao
- **Qualifying affiliation(s):** Kuaishou (KlingAI Research) — Hohei Chan, Mingxuan Zhu, Shiyuan Liu are listed with KlingAI Research; footnotes note one author contributed during an internship at KlingAI Research (unspecified which). Other co-authors are at South China University of Technology and Shanghai Jiao Tong University (academic).
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none stated — the ethics statement says artifacts will be released "only where license terms permit," with no confirmed code/weights link
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present ReFactor, a multi-turn agent for narrative video generation that treats generation as a Markov decision process, using structured visual memory (the latest artifact as raw input, earlier ones as captions) and post-hoc reflection to diagnose and repair defects across generation steps.

**Purpose (≤3 sentences):** The authors state that narrative video generation needs multiple tools coordinated with later steps adapted to intermediate outputs, and that fixed pipelines or one-shot plans often fail once generated outputs deviate from what was expected.

**Breakthrough (≤3 sentences):** On StoryEval, the authors report their trained 9B agent (built on Qwen3.5-9B) scores 64.8 on average versus 54.5 for a MultimediaAgent baseline, an 18.9% relative gain; a training-free version using Gemini-3-Flash scores 62.8 versus 48.5 for a ReAct baseline (29.5% relative gain). They also report a human-preference evaluation (100 prompts, 3 annotators) favoring ReFactor 63% of the time on narrative coherence.

**Tools & method (≤3 sentences):** Training uses supervised fine-tuning on about 21K reflection-augmented trajectories, followed by GRPO-based reinforcement learning with a reflection-anchored process reward. The pipeline calls FLUX.2 (klein, 4B) for images and HunyuanVideo1.5 for video generation; hardware used for training is not stated in the available text beyond an acknowledgement of the South China University of Technology's High Performance Computing Platform.

**Limitation (≤3 sentences):** The authors state their reported confidence intervals cover prompt-level sampling variability only, not training- or generation-seed variability, and that their ablations are cumulative rather than isolating each component's independent effect. Their ethics statement acknowledges the risk of misleading synthetic videos and of inheriting biases from the underlying generative models.

---

## ViSPaC: Visual Spatial Pose Codec for Camera-Controlled Video Generation
- **arXiv:** 2612.30852 · https://arxiv.org/abs/2612.30852
- **Submitted:** 2026-12-18
- **Authors:** Jiawei Zhang, Yu Liu, Luyang Tang, Jiaqi Chen, Yongchang Zhang, Mingchao Sun, Hongyu Pan, Mu Xu
- **Qualifying affiliation(s):** Alibaba (Amap, Alibaba Group) — the affiliation "Amap, Alibaba Group" appears in the author block following the last-listed author (Mu Xu); the page does not give an explicit per-author mapping for the remaining names.
- **Categories:** cs.CV
- **Open release:** none confirmed — only a project page is given (https://amap-cvlab.github.io/ViSPaC/), with no explicit code/weights statement
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present ViSPaC, which represents camera trajectories for camera-controlled video generation as projections of colored landmarks placed in a synthetic 3D reference structure, where color encodes landmark identity and a spatial codebook sets scale and layout; a shared video diffusion transformer built on Wan2.2-TI2V-5B jointly models video and this visual pose representation.

**Purpose (≤3 sentences):** The authors frame camera control in video generation as a representation problem, aiming to more directly link geometric camera motion to visual dynamics than prior camera-conditioning schemes.

**Breakthrough (≤3 sentences):** The authors report relative translation and rotation errors reduced by an average of 24.7% and 31.7% respectively over the prior state of the art on DL3DV and Tanks and Temples. On DL3DV (81-frame clips) they report ViSPaC reaches 15.90 dB PSNR and 0.00926 m ATE versus 14.67 dB and 0.00986 m for the strongest baseline (Lyra-2); on out-of-domain Tanks and Temples clips they report 0.03653 m ATE versus 0.04791 m for Lyra-2.

**Tools & method (≤3 sentences):** The same model supports both camera-controlled generation and recovering camera pose from video via PnP with known intrinsics. Training used about 121K clips drawn from DL3DV, RealEstate10K, ScanNet++, MatrixCity, TartanAir v1/v2, TartanGround, PointOdyssey and Stereo4D, over 30K steps with a global batch size of 128 and learning rate 4×10⁻⁵; hardware is not stated in the available text.

**Limitation (≤3 sentences):** The authors state that video VAE compression limits how many distinct landmark identities the representation can reliably carry, and that the codebook's spatial distribution determines view coverage; the paper's full limitations appendix was not available to read in full.

---

## C4RT: Complete 4D Reconstruction and Tracking, No Surface Left Behind
- **arXiv:** 2612.29812 · https://arxiv.org/abs/2612.29812
- **Submitted:** 2026-12-18
- **Authors:** Tuan Duc Ngo, Ahan Shabanov, Adam W. Harley, Jonathon Luiten, Peter Hedman, You Xie, Tuotuo Li, Lei Luo, Chuang Gan, Evangelos Kalogerakis, Bo Zhu, Numair Khan
- **Qualifying affiliation(s):** Meta (Meta Reality Labs) — Tuan Duc Ngo, Ahan Shabanov, Adam W. Harley, Jonathon Luiten, Peter Hedman, You Xie, Tuotuo Li, Lei Luo, Bo Zhu, Numair Khan. Other co-authors are at UMass Amherst, Simon Fraser University, and TU Crete (academic).
- **Categories:** cs.CV
- **Open release:** none confirmed — only a project page is given (c4rt-project.github.io), with no explicit code/weights statement
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present C4RT, which generates complete, pixel-aligned 4D geometry and motion — including hidden surfaces — from video, using a diffusion transformer trained with flow matching that samples a camera-space 3D latent per frame, read out by a Ray decoder (per-pixel ray surface intersections) and a Motion decoder (point displacements between frames).

**Purpose (≤3 sentences):** The authors state that existing depth/pointmap estimators recover only visible surfaces, point trackers do not track hidden points, and 3D generators are not pixel-aligned, leaving no existing method that recovers complete, pixel-aligned 4D geometry and motion together.

**Breakthrough (≤3 sentences):** The authors report a 4D Chamfer Distance of 2.25 on Objaverse-Anim versus 3.80 for the next-best method (SS4D), and 5.01 on ActionBench versus 5.94 for the next best; on 2D tracking (BADJA) they report the highest δavg (50.21%) among compared methods while remaining competitive with dedicated 2D trackers elsewhere.

**Tools & method (≤3 sentences):** Training used about 690K static and 49K animated assets from Objaverse, TexVerse, ABO and HSSD, plus synthetic scenes from 3D-FRONT/SAGE-10k and real scans from ScanNet++, run on 40 NVIDIA H200 GPUs; inference timing was measured on one H200 at about 44 seconds for a 16-frame clip using 50 sampling steps.

**Limitation (≤3 sentences):** The authors state the method is data-driven without explicit physical constraints, so it may predict physically implausible geometry or motion in ambiguous hidden regions, and that the flow-matching encoder requires 50 denoising steps; the full limitations appendix was not available to read in full.

---

## ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation
- **arXiv:** 2612.29558 · https://arxiv.org/abs/2612.29558
- **Submitted:** 2026-12-17
- **Authors:** Remy Sabathier, David Novotny, Niloy J. Mitra, Tom Monnier
- **Qualifying affiliation(s):** Meta — Remy Sabathier (also UCL), Tom Monnier. David Novotny is listed at "SpAItial" (not a tracked company) and Niloy J. Mitra at University College London (academic).
- **Categories:** cs.CV
- **Open release:** none confirmed — only a project page is given (https://actionmeshv2.rsabathier.com), with no code/weights release stated
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present ActionMeshV2, which animates a given 3D asset (mesh or 3D Gaussians) to follow a driving video without changing the asset's identity, by factorizing a frozen VecSet latent into a fixed identity plus a compact per-frame pose made of 128 deformation nodes.

**Purpose (≤3 sentences):** The authors state existing video-to-4D methods either regenerate a 3D latent per frame — which is costly and lets shape drift — or animate only mesh vertices or Gaussians, and that their goal is motion generation for a fixed identity that works for both mesh and Gaussian representations.

**Breakthrough (≤3 sentences):** On ActionBench the authors report improvements over their prior ActionMesh of 2% (CD-3D), 4% (CD-4D) and 11% (CD-M), with end-to-end generation in 8 seconds versus 91 seconds (about 11× faster); on a new long-sequence benchmark (ActionBench-Long, 91 frames, 48 objects) they report gains of 23%, 17% and 23% on the same three metrics. For 3D Gaussians they report LPIPS 0.139 versus 0.164 for the best prior method (SS4D).

**Tools & method (≤3 sentences):** The model uses a decoupler to extract a frozen shape identity and a coupler to recombine it with newly generated per-frame node poses, with long videos generated in 16-frame windows sharing one identity; training used an internal corpus of 34.1K animated assets, run on 64 NVIDIA H100 GPUs (about 1 day for the decoupler/coupler, 5 days for the motion diffusion model), with 1-object inference timed on a single H100.

**Limitation (≤3 sentences):** The authors state that because ActionMeshV2 animates a single reference shape, it cannot model topology changes or emerging parts, and suggest occasional identity updates as future work.

---

## FLiTo: Fast High-Fidelity 3D Generation via Image Supervision
- **arXiv:** 2612.29504 · https://arxiv.org/abs/2612.29504
- **Submitted:** 2026-12-17
- **Authors:** Dorian Chan, Niki Nezakati, Muhammed Kocabas, Vishwanath Saragadam, Oncel Tuzel, Jen-Hao Rick Chang
- **Qualifying affiliation(s):** Apple — Dorian Chan, Muhammed Kocabas, Oncel Tuzel, Jen-Hao Rick Chang; Niki Nezakati is also listed at Apple, with a footnote stating the work was done while interning at Apple. Vishwanath Saragadam is at University of California, Riverside (academic).
- **Categories:** cs.CV
- **Open release:** code — https://github.com/apple-aiml-research/ml-flito
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present FLiTo, a distillation method for single- and few-step latent 3D generation from images, derived from a variational objective combining conditioning-image reconstruction (L1 + LPIPS) with a KL regularizer, implemented via distribution matching distillation (DMD) against a multi-step "LiTo" teacher model.

**Purpose (≤3 sentences):** The authors state that single- and few-step latent 3D generation loses quality as sampling steps shrink, and that existing distilled models degrade sharply in the one-step regime, motivating a distillation approach aimed specifically at preserving quality at one step.

**Breakthrough (≤3 sentences):** The authors report 1-step novel-view FID of 13.14 for FLiTo versus 24.92 and 28.35 for two compared distilled baselines (MDT-dist, SAM3D-Distill) — reductions the abstract states as 47% and 53–54%; they report 1-step runtime of 67.5 ms on an NVIDIA B200 GPU versus 150.3 ms and 312.3 ms for those baselines, and about 70× speedup over the multi-step LiTo teacher.

**Tools & method (≤3 sentences):** The method adds 2D rewards during distillation — Fréchet feature-distribution matching (using MAE, SigLIP2, and CLIP features), HPSv3 human-preference supervision, and CLIP-based semantic consistency — on top of the base DMD objective. Evaluation used 1,000 held-out Objaverse-XL test objects, with runtime also measured on an Apple M5 Max via MLX (2.4 s for 1-step generation).

**Limitation (≤3 sentences):** The authors state distillation adds extra training cost from decoding, rendering and computing the 2D rewards (which they say is mitigable with gradient checkpointing), and that a quality gap remains between the 1-step FLiTo model and its multi-step teacher.

# Near-misses
- 2612.29952 · EnactPhys: Executing Evolving Physical Processes in Video Diffusion · the affiliation screen's "ByteDance" match came from unrelated body text (a metrics/calibration discussion), not the author block; the paper's authors are listed at Peking University and an unlisted "Physis Lab," with no industry co-author found — screened out as no qualifying affiliation.
- 2612.31328, 2612.31082, 2612.30622, 2612.30257, 2612.29741, 2612.29520, 2612.29789 · seven further candidates matched the affiliation screen's company regex only on arXiv-abstract-page boilerplate (the "Google Scholar" citation-export link) or, for 2612.29789, on the benchmark name "OpenAI Gym" rather than any author's actual affiliation — all screened out as no verified industry co-author; 40 further same-day candidates showed no company match in the author block at all.
