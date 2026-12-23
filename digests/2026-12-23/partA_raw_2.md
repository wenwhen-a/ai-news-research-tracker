## RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping
- **arXiv:** 2612.37619 · https://arxiv.org/abs/2612.37619
- **Submitted:** 2026-12-22
- **Authors:** Bo Yan, Qianhong Zhao, Peng Wang, Chen Chen, Huiyuan Chen, Song Wang
- **Qualifying affiliation(s):** Amazon — Huiyuan Chen
- **Categories:** cs.RO, cs.AI, cs.CV, cs.LG
- **Open release:** code (the paper states "Code, configurations, start lists, and per-episode logs will be released," no link live yet)

**Summary (≤3 sentences):** The paper studies world-model planners that refine candidate action sequences over multiple search rounds, showing that persistent prediction errors can cause additional search rounds to make the executed plan worse even as predicted cost keeps falling. It introduces Resolution-Aware Planning (RAP), which stops search once a round's predicted gain falls below an estimated "cost resolution," plus a progress check that halts search when execution realizes little of the predicted progress.
**Purpose (≤3 sentences):** The authors aim to let world-model planners decide automatically how many search rounds to run, without requiring success labels or scene resets to tune that budget for a new task.
**Breakthrough (≤3 sentences):** The authors report that RAP uses 29% fewer world-model evaluations per decision on average across 12 closed-loop budget tests, with success rates comparable to the default. On Meta-World Reach, they report RAP improves success by 15.5 percentage points while using 43% of the default model evaluations.
**Tools & method (≤3 sentences):** RAP estimates its stopping resolution by scaling the typical cost-prediction error of executed plans with a coefficient calibrated on other image-encoder families, requiring no target-task labels. Experiments span four world models and two planners on manipulation tasks and recorded real-world navigation queries.
**Limitation (≤3 sentences):** Not explicitly stated as a limitations section in the fetched text; (observed, not stated) the calibration coefficient is transferred from other image-encoder families, which could be a source of miscalibration on substantially different encoders or domains.

## 3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis
- **arXiv:** 2612.37198 · https://arxiv.org/abs/2612.37198
- **Submitted:** 2026-12-22
- **Authors:** Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon
- **Qualifying affiliation(s):** Samsung Electronics — Woobin Im (FLAG: borderline — Samsung is a comparable top-tier industry lab, not on the primary tracked-company list)
- **Categories:** cs.CV
- **Open release:** none found stated in the paper text for code/weights/demo (the authors release two new datasets, 3D-Rends and 3D-Fakes, for the forensics benchmark)

**Summary (≤3 sentences):** The paper asks whether NeRF- and 3D-Gaussian-Splatting-rendered imagery carries an intrinsic spectral signature distinguishing it from camera-captured photographs, and shows such spectral discrepancies exist and are usable for real-vs-rendered classification. Building on this, it proposes 3D-Forensics, a lightweight method that learns compact one-dimensional spectral distributions to also separate unmodified renders from manipulated (edited) ones.
**Purpose (≤3 sentences):** The authors aim to counter potential misuse of photorealistic NeRF/3DGS synthesis in fraudulent operations such as deepfake face swapping and scene manipulation, by giving defenders a forensic detector for synthetic 3D-rendered imagery.
**Breakthrough (≤3 sentences):** The authors report their detector reaches a mean accuracy of 95.06% on the real-vs-rendered task and 92.26% mean accuracy on the rendered-vs-edited task. They also introduce two new benchmark datasets: 3D-Rends (8k real-vs-rendered images across 72 scenes) and 3D-Fakes (6k rendered-vs-edited images across 12 scenes).
**Tools & method (≤3 sentences):** The method learns compact 1D spectral distributions as its core representation for classification, evaluated across various NeRF and 3DGS synthesis/editing methods. The authors construct the 3D-Rends and 3D-Fakes datasets specifically for this forensics benchmark.
**Limitation (≤3 sentences):** Not explicitly stated as a limitations section in the fetched text; (observed, not stated) a spectral-signature detector of this kind could be vulnerable to post-processing or spectral-aware adversarial manipulation not covered in the evaluated methods.

## World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction
- **arXiv:** 2612.36783 · https://arxiv.org/abs/2612.36783
- **Submitted:** 2026-12-22
- **Authors:** Nan Sun, Runze Suo, Yongkun Yang, Lishan Yang, Wenxuan Song, et al. (29 authors total, including Tao Kong, David Hsu, Huaping Liu)
- **Qualifying affiliation(s):** Xiaomi Robotics — Nan Sun, Kangchen Lv, Jiaxi Song, Jun Guo, Long Qian, Wen Ye, Mengzhen Liu, Zhengshen Zhang, Xiaoshen Han, Jiahang Cao, Hang Lai, Heyun Wang, Xinghang Li, Tao Kong (per listed affiliation numbers; FLAG: borderline — Xiaomi is a comparable top-tier industry lab, not on the primary tracked-company list)
- **Categories:** cs.RO
- **Open release:** weights, code (the paper states "The dataset, model weights, and code will be released," no link live yet)

**Summary (≤3 sentences):** The paper introduces World Representation Policy (WRP), a world-action model that predicts future dynamics in semantic, spatiotemporal, and geometric representation spaces rather than reconstructing raw future pixels. The authors argue this shift from visual reconstruction to action-relevant representation learning lets the model pretrain at scale across heterogeneous interaction data, including egocentric video.
**Purpose (≤3 sentences):** The authors aim to make robot-learning world models scale better by directing modeling capacity toward dynamics relevant to control/action rather than visual appearance detail.
**Breakthrough (≤3 sentences):** The authors report that pretraining WRP exclusively on 10,000 hours of egocentric video achieves downstream policy performance comparable to pretraining on 1,000 hours of real-world robot trajectories, with joint pretraining on both sources yielding further improvements. They report competitive performance on LIBERO-Plus and RoboTwin 2.0 and superior generalization across diverse real-world manipulation tasks.
**Tools & method (≤3 sentences):** WRP learns future dynamics directly in semantic, spatiotemporal, and geometric representation spaces instead of pixel-space reconstruction, enabling pretraining across both egocentric video and robot trajectory data. Evaluations use LIBERO-Plus and RoboTwin 2.0 plus real-world manipulation tasks.
**Limitation (≤3 sentences):** Not explicitly stated as a limitations section in the fetched text; (observed, not stated) relying on learned semantic/geometric representations instead of pixel reconstruction could make failure modes harder to visually diagnose than reconstruction-based world models.

## RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering
- **arXiv:** 2612.35623 · https://arxiv.org/abs/2612.35623
- **Submitted:** 2026-12-21
- **Authors:** Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger
- **Qualifying affiliation(s):** Qualcomm AI Research — all authors
- **Categories:** cs.CV, cs.GR
- **Open release:** none found stated in the paper text

**Summary (≤3 sentences):** RenderWeave is a neural renderer that synthesizes RGB game frames by combining per-object visual references with engine depth, object-ID masks, and a scene prompt, aiming at games without per-object authored textures. Object-routed attention and canvas guidance associate each object with its own reference, while reference-consistency training keeps edits confined to conditioned objects.
**Purpose (≤3 sentences):** The authors aim to reduce the need to separately author textures and materials for every game object by replacing texture-based appearance with reference-conditioned neural rendering.
**Breakthrough (≤3 sentences):** The authors report that across four multi-object settings, RenderWeave achieves the highest average composite score among evaluated baselines and the highest object fidelity in all four settings. They also introduce RenderWeave Worlds, a new Unreal Engine benchmark pairing references with exported depth and object-ID buffers across Character, Scene, and Scene-Cut settings.
**Tools & method (≤3 sentences):** The method uses object-routed attention and canvas guidance to condition rendering on per-object references alongside engine-exported depth and object-ID masks. It is trained with a pretrained diffusion backbone (text encoder and VAE frozen) on quality-filtered training samples, and evaluated on the new Unreal-Engine-derived RenderWeave Worlds benchmark.
**Limitation (≤3 sentences):** Not explicitly stated as a limitations section in the fetched text; (observed, not stated) dependence on engine-exported depth/object-ID buffers means the method may not directly apply to content without such structured engine metadata.

## GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors
- **arXiv:** 2612.35497 · https://arxiv.org/abs/2612.35497
- **Authors:** Heming Zhu, Jianchun Chen, Daoye Wang, Xu Chen, Alexandros Lattas, Paulo Gotardo, Thabo Beeler, Christian Theobalt, Marc Habermann
- **Submitted:** 2026-12-21
- **Qualifying affiliation(s):** Google (Switzerland/UK) — Paulo Gotardo, Thabo Beeler
- **Categories:** cs.CV
- **Open release:** demo (project page: https://vcai.mpi-inf.mpg.de/projects/GenDyna; no code/weights link found)

**Summary (≤3 sentences):** GenDynA learns a dynamic, animatable avatar with motion-dependent clothing deformations from only a static textured template reconstructed in a rest pose, without additional subject-specific performance capture. It gathers spatiotemporally consistent 4D performances of the avatar across diverse motions purely from video-generation models, combining a motion-driven video diffusion model with a view-interpolation video diffusion model.
**Purpose (≤3 sentences):** The authors aim to avoid the calibrated multi-view studio capture that photorealistic animatable avatars with natural clothing dynamics typically require, which limits their large-scale deployment.
**Breakthrough (≤3 sentences):** The authors report that their method captures highly dynamic clothing, including challenging loose outfits such as dresses, and outperforms existing single-shot avatar-creation baselines. They use correspondence-guided coarse alignment and normal-based surface refinement to register a template mesh to not-perfectly-3D-consistent generated videos into a consistent tracked 4D surface.
**Tools & method (≤3 sentences):** The method composes an off-the-shelf motion-driven video diffusion model (MiniMax H3) with a view-interpolation model (4DAnyone) to synthesize multi-view, identity-preserving motion videos, then tracks and supervises a neural animatable avatar with a neural deferred renderer. The tracked 4D human sequences serve as training supervision for the final avatar model.
**Limitation (≤3 sentences):** Not explicitly stated as a dedicated limitations section in the fetched text; (observed, not stated) quality is bounded by the fidelity and view-consistency of the underlying off-the-shelf video diffusion models it composes (MiniMax H3, 4DAnyone), as shown by its own ablations against those baselines.

## PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport
- **arXiv:** 2612.34562 · https://arxiv.org/abs/2612.34562
- **Submitted:** 2026-12-21
- **Authors:** Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu
- **Qualifying affiliation(s):** Xiaomi EV — Minchao Jiang, Yuechuan Pu, Hao Li, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye (FLAG: borderline — Xiaomi is a comparable top-tier industry lab, not on the primary tracked-company list)
- **Categories:** cs.CV
- **Open release:** demo (project page https://jamchaos.github.io/PixWorld4D/, which links to a GitHub repo github.com/JamChaos/PixWorld4D; repo contents not verifiable — access attempt returned HTTP 403)

**Summary (≤3 sentences):** PixWorld4D unifies video generation and 4D Gaussian reconstruction: a shared video backbone jointly predicts RGB frames and optical flow from sparse monocular observations, while a Gaussian head predicts depth and per-pixel 3D Gaussians. A proposed "Gaussian transport" step uses the generated flow and reconstructed depth to propagate Gaussians from observed to target times, converting generated pixel motion into explicit scene dynamics.
**Purpose (≤3 sentences):** The authors aim to combine video generation's strong temporal priors with 4D Gaussian reconstruction's explicit, renderable geometry, since each alone either lacks explicit structure or struggles to infer motion at unobserved times from sparse observations.
**Breakthrough (≤3 sentences):** The authors report that renderings of the transported Gaussians constrain video denoising with geometric structure and appearance detail, forming a bidirectional interaction between generation and reconstruction. They report this lets PixWorld4D recover a dynamic 4D scene from sparse observations and render it at unobserved times and novel viewpoints, with experiments on novel-view synthesis, tracking, and video generation showing mutual benefits of coupling the two.
**Tools & method (≤3 sentences):** The video backbone is built on Wan2.2, trained at 320×480 resolution on 32 NVIDIA H20 GPUs for approximately 3–4 days. Evaluation uses DyCheck, TUM-Dynamics, and the NVIDIA Dynamic Scenes dataset.
**Limitation (≤3 sentences):** Not explicitly stated as a dedicated limitations section in the fetched text; (observed, not stated) the approach depends on both the generated optical flow and reconstructed depth being accurate enough for Gaussian transport, which may be fragile under fast motion or heavy occlusion.

## VoronoiFlow: Diverse yet Realistic Human Motion Prediction via Multi-Hypothesis Flow Matching
- **arXiv:** 2612.32426 · https://arxiv.org/abs/2612.32426
- **Submitted:** 2026-12-19
- **Authors:** Cecilia Curreli, Connor Lee, Ali Osman Ulusoy
- **Qualifying affiliation(s):** Google — Cecilia Curreli (also Technical University of Munich), Connor Lee, Ali Osman Ulusoy
- **Categories:** cs.CV
- **Open release:** none found stated in the paper text

**Summary (≤3 sentences):** VoronoiFlow is a latent flow-matching approach for stochastic human motion prediction that forecasts a diverse set of realistic future motions from a single past motion. It relaxes the flow-matching training objective across multiple "winning" hypotheses, which the authors show partitions the noise space into contiguous regions (including rare modes), each mapped by the learned flow onto the Voronoi cell of a future mode.
**Purpose (≤3 sentences):** The authors aim to improve the diversity-realism trade-off in stochastic human motion prediction, where diffusion methods are diverse but produce bone stretching and jitter, while flow matching is realistic but lacks diversity.
**Breakthrough (≤3 sentences):** The authors report VoronoiFlow reduces bone stretching by up to 40% while increasing diversity, by changing only the training objective, and works on pretrained latent spaces without hyperparameter tuning while cutting training time by up to 64%. They report it achieves the best diversity-realism trade-off on AMASS, Human3.6M, zero-shot 3DPW, and a new long-horizon benchmark on Ego-Exo4D, and enables few-step inference with up to 93% fewer function evaluations than standard flow matching.
**Tools & method (≤3 sentences):** The method keeps the pretrained autoencoder and denoiser network of an existing latent diffusion model and changes only the training objective to the multi-hypothesis relaxation. Evaluation datasets are AMASS, Human3.6M, 3DPW (zero-shot), and a new long-horizon benchmark built on Ego-Exo4D.
**Limitation (≤3 sentences):** Not explicitly stated as a dedicated limitations section in the fetched text; (observed, not stated) because the method relies on relaxing the training objective of an existing pretrained latent diffusion backbone, its results are bounded by that backbone's own representational limits.

# Near-misses
- 2612.37051 · SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting · no qualifying industry affiliation found in HTML author block (Nanjing University, Peking University, HKU, Duke only); "Google" match was a Google Scholar link false positive, not an author affiliation
- 2612.36617 · TopTree: Generating 3D Tree Models from Aerial Images · HTML unavailable (arxiv.org/html/2612.36617 returned 404 on two attempts), affiliation unverifiable, no PDF fallback used per instructions
- 2612.36424 · Does One Prompt Represent a Physical Scenario? Physics Evaluation through Prompt Sets · no qualifying industry affiliation found in HTML author block (single author, University of Rochester only); "ByteDance" match from the automated screen was not found anywhere in the HTML text (false positive)
- 2612.36188 · SynUrbanSAT: Controllable Satellite Data Synthesis for Urban Semantic 3D Reconstruction · no qualifying industry affiliation found in HTML author block (The University of Hong Kong only); "Google" match was a Google Scholar link false positive, not an author affiliation
- 2612.33982 · ReFOCUS: Object-Centric Learning and Reframing for Multi-View Object Insertion · no qualifying industry affiliation found in HTML author block (Seoul National University and OGQ, a non-qualifying Korean media/content company); "Google" match was a Google Scholar link false positive, not an author affiliation
- 2612.31930 · GaussianTryOn: 2D Gaussian Splatting for Image-Based Virtual Try-On · off-topic (virtual try-on / garment image synthesis, not centrally 3D reconstruction/generation, world models, character animation, or game engines); also HTML unavailable (arxiv.org/html/2612.31930 returned 404 on two attempts), affiliation unverifiable regardless
