## Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation
- **arXiv:** 2611.41909 · https://arxiv.org/abs/2611.41909
- **Submitted:** 2026-11-30
- **Authors:** Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu
- **Qualifying affiliation(s):** Kuaishou (KlingAI Research) — Pengfei Wan (paper lists KlingAI Research among author affiliations and notes an author's internship there; the HTML author block does not preserve per-author superscript mapping, so exact individual attribution beyond this is not independently confirmable)
- **Categories:** cs.CV
- **Open release:** none (project page only: https://hjrphoebus.github.io/Semantic-Forcing/; no code/weights/live demo found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes Semantic Forcing, a method for streaming, instruction-driven video generation that adds high-level semantic evolution modeling on top of causal video diffusion. An autoregressive language-model planner predicts spatiotemporally aligned visual semantic tokens via chain-of-thought reasoning, and a causal diffusion transformer renders video chunks from them using semantic-guided memory retrieval for long-range consistency. The authors also introduce EventVid, an event-centric dataset of 2.5M single-event and 245K multi-event videos.
**Purpose (≤3 sentences):** Existing causal video diffusion models struggle to produce plausible transitions between events in streaming, instruction-driven generation and often repeat behaviors within an event.
**Breakthrough (≤3 sentences):** The authors report better semantic coherence, instruction following, and visual quality than existing streaming approaches, attributing the gain to explicit semantic-evolution planning plus semantic-guided memory retrieval.
**Tools & method (≤3 sentences):** Method combines an autoregressive LLM-based semantic planner with a causal diffusion transformer video renderer; trained and evaluated using the newly introduced EventVid dataset (2.5M single-event, 245K multi-event videos).
**Limitation (≤3 sentences):** The abstract/summary available does not state explicit limitations; (observed, not stated) no code, weights, or live demo were found, only a project page with qualitative results.

## Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction
- **arXiv:** 2611.41905 · https://arxiv.org/abs/2611.41905
- **Submitted:** 2026-11-30
- **Authors:** Frano Rajič, Yutong Chen, Haofei Xu, Zador Pataki, Marc Pollefeys, Siyu Tang
- **Qualifying affiliation(s):** Microsoft — Marc Pollefeys (listed with dual ETH Zurich / Microsoft affiliation markers)
- **Categories:** cs.CV
- **Open release:** code + weights (announced) — project page https://ethz-vlg.github.io/scaffold3d; paper states authors will release training/evaluation code, pre-trained checkpoints, and dataset preprocessing scripts (no separate GitHub URL was visible in the fetched HTML text)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Scaffold3D injects structure-from-motion (SfM) point tokens, aligned to image patches, into a pairwise pointmap predictor for feed-forward multi-view 3D reconstruction. It predicts pairwise pointmaps in local frames, then fuses them via global alignment plus an SfM anchoring term.
**Purpose (≤3 sentences):** Fast feed-forward multi-view reconstruction models are fast and robust but their predictions are often locally inaccurate and inconsistent across views.
**Breakthrough (≤3 sentences):** The authors report stronger performance than feed-forward baselines, point-token propagation, depth-completion baselines, and recent geometry-conditioned models on ScanNet++, ETH3D, and Tanks&Temples, with the largest gains over point-token propagation in low- and no-overlap regions.
**Tools & method (≤3 sentences):** Method anchors a pairwise pointmap predictor with SfM point tokens and fuses pairwise predictions via global alignment; evaluated on ScanNet++, ETH3D, Tanks&Temples, with out-of-domain tests on MV-dVRK and 4D-DRESS. The paper is reported as accepted at NeurIPS 2026.
**Limitation (≤3 sentences):** Not stated in the available abstract text; (observed, not stated) the method still depends on an external SfM pipeline to produce the conditioning point tokens.

## FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows
- **arXiv:** 2611.41893 · https://arxiv.org/abs/2611.41893
- **Submitted:** 2026-11-30
- **Authors:** Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or
- **Qualifying affiliation(s):** Google — Dor Verbin (listed affiliation: Google DeepMind)
- **Categories:** cs.CV (primary); cs.GR, cs.LG
- **Open release:** none (no project page, code, weights, or demo found in the fetched HTML)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** FlowSplat is a feed-forward model for 3D Gaussian-splat scene reconstruction that uses normalizing flows to model a scene-conditioned continuous distribution over 3D space, sampling Gaussian primitive positions from it rather than tying placement to pixels or a fixed query budget. The flows are trained end-to-end from rendering losses without 3D supervision, and primitive count is decoupled from the architecture.
**Purpose (≤3 sentences):** Prior feed-forward Gaussian-splatting methods tie primitive placement to pixel grids or fixed query budgets, limiting flexibility and efficiency in sparse-view reconstruction.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art reconstruction quality with fewer primitives than prior methods, and quality that improves with more primitives at inference time without retraining.
**Tools & method (≤3 sentences):** Uses normalizing flows to sample Gaussian primitive positions conditioned on the scene, trained end-to-end purely from rendering losses (no 3D supervision).
**Limitation (≤3 sentences):** Not stated in the available abstract text.

## Reciprocal World Models: Mutual Refinement of Planning and Imagination
- **arXiv:** 2611.41827 · https://arxiv.org/abs/2611.41827
- **Submitted:** 2026-11-30
- **Authors:** Yifei Dong, Fengyi Wu, Yetong Sha, Lingdong Kong, Wei Chow, Qi Dai, Jiachen Li, Karen Leung, Zhi-Qi Cheng
- **Qualifying affiliation(s):** Microsoft — Qi Dai (listed affiliation: Microsoft Research)
- **Categories:** cs.AI (primary); cs.CV
- **Open release:** code — https://github.com/F1y1113/RecWM
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper introduces the Reciprocal World Model (RecWM), in which planning and imagination refine each other within a single rollout step rather than fixing the action before generating its imagined outcome. RecWM jointly generates reasoning, actions, and observations using masked discrete diffusion, trained in two stages, with a "Reciprocal Decoding" inference method that re-masks unsupported predictions for regeneration.
**Purpose (≤3 sentences):** Standard world models predict an action's outcome but keep the action fixed while the outcome unfolds, so new visual evidence generated during imagination cannot revise the action.
**Breakthrough (≤3 sentences):** On grid-based gaming and egocentric navigation tasks, the authors report reciprocal checks raise average planning success from 70.9% to 79.1% and lower final-frame DreamSim from 0.155 to 0.130, with triggered revisions yielding a net gain in action-observation consistency.
**Tools & method (≤3 sentences):** Joint reasoning/action/observation generation via masked discrete diffusion, two-stage training, and a reciprocal decoding scheme at inference; evaluated on grid-based gaming and egocentric navigation tasks.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

## Anchor the Man, Move the Camera
- **arXiv:** 2611.41760 · https://arxiv.org/abs/2611.41760
- **Submitted:** 2026-11-30
- **Authors:** Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang
- **Qualifying affiliation(s):** Adobe — Zhixin Shu (listed affiliation: Adobe Research)
- **Categories:** cs.CV
- **Open release:** none yet — project page https://kytttt.github.io/AnchorMan/; abstract states "We plan to release the model weights and source code" (not yet available)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** AnchorMan is a video-to-video camera-control method that treats the human body as a fixed geometric reference: it fits a body mesh to the first frame and renders it along both source and target camera paths so paired renders capture the viewpoint change relative to the subject. A sequence of posed meshes extends the approach to motion control, and a causal variant accepts new camera commands while generating video in chunks.
**Purpose (≤3 sentences):** Existing camera-controlled video generators often fail when a person is the main subject, producing mismatched camera motion between the figure and background and distorted bodies.
**Breakthrough (≤3 sentences):** The authors report the highest joint success rate on a camera-control benchmark and the lowest body-orientation error on orbit trajectories, framing the core idea as using the human body as a "geometric anchor" for camera control.
**Tools & method (≤3 sentences):** Fits and renders a body mesh along source/target camera paths as a conditioning signal; trained on synthetic and real data, with a causal variant for chunked generation.
**Limitation (≤3 sentences):** Not stated in the available abstract text; (observed, not stated) model weights and code are not yet released, only planned.

## WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation
- **arXiv:** 2611.41757 · https://arxiv.org/abs/2611.41757
- **Submitted:** 2026-11-30
- **Authors:** Chengzhi Wang, Yuke Zhao, Zanyang Huang, Zeyu Zhang, Shiyuan Zhang, Weijie Wang, Akide Liu, Jiasheng Tang, Yinghao Yu, Bohan Zhuang
- **Qualifying affiliation(s):** Alibaba Group — Zeyu Zhang (TRE), Jiasheng Tang (DAMO Academy), Yinghao Yu (TRE), Bohan Zhuang (DAMO Academy, corresponding author)
- **Categories:** cs.RO
- **Open release:** code — https://github.com/alibaba-damo-academy/WorldOlympiad; project page https://alibaba-damo-academy.github.io/WorldOlympiad/
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** WorldOlympiad 2.0 is a framework for evaluating embodied world models, pairing a self-evolving evaluation harness that generates and refines physics-checked reference tasks with Continuous Action Evaluation (CAE), which recovers continuous action trajectories directly from RGB video without action heads or matched frame rates. The harness adapts tasks to different model interfaces, scores rollouts, and improves its own tools and rules over time.
**Purpose (≤3 sentences):** The paper addresses the need for rigorous, self-improving evaluation of embodied world models, including measuring path and velocity fidelity that visual-only ratings can miss.
**Breakthrough (≤3 sentences):** Evaluating five models across 2,500 rollouts, the authors report LingBot-VA leads on a shared dual-arm set, while GR00T scores highly overall but lowest on CAE — which they argue shows visual ratings can hide severe trajectory errors.
**Tools & method (≤3 sentences):** Combines a self-evolving agent harness (physics-checked task generation, interface adaptation, rollout scoring) with Continuous Action Evaluation recovering trajectories from RGB video; tested on 2,500 rollouts (500 cases each from a pool of 1,100) across five models.
**Limitation (≤3 sentences):** Not stated in the available abstract/summary text.

## Stable3R: Streaming 3D Reconstruction with Stable Geometric References
- **arXiv:** 2611.41722 · https://arxiv.org/abs/2611.41722
- **Submitted:** 2026-11-30
- **Authors:** Jincheng Xiong, Jiarong Han, Hang Zhang, Mu Xu, Ming Qian
- **Qualifying affiliation(s):** Alibaba Group — Hang Zhang, Mu Xu (listed affiliation: AMAP, Alibaba); acknowledgments note Jincheng Xiong's work was done during an internship at AMAP, Alibaba
- **Categories:** cs.CV
- **Open release:** none (project page only: https://venite-xjc.github.io/Stable3R-page/; no code or weights found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Stable3R addresses instability in streaming 3D reconstruction, where offline feedforward models adapted with causal attention and KV-caching develop irreversible bias from early frames. It uses lookahead-augmented attention to feed future observations into past caches, plus a frame-equivariant architecture with relative-pose supervision over causal prefixes.
**Purpose (≤3 sentences):** The authors attribute streaming-reconstruction instability to early KV-caches lacking future information and to pose constraints anchored to the first frame.
**Breakthrough (≤3 sentences):** The authors report improved reconstruction quality across multiple benchmarks under a strictly causal inference schedule, compared to prior causal adaptations of offline feedforward models.
**Tools & method (≤3 sentences):** Lookahead-augmented attention plus a frame-equivariant architecture trained with relative-pose supervision over causal prefixes; evaluated across multiple (unspecified in summary) 3D reconstruction benchmarks.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

## HoloMotion-2 Technical Report
- **arXiv:** 2611.41643 · https://arxiv.org/abs/2611.41643
- **Submitted:** 2026-11-30
- **Authors:** Liu Liu, Xihan Ma, Lulu Cao, Xuyuan Miao, Bo Zhang, Zhengchen Wu, Min Du, Kaihui Wang, Yucheng Wang, Zhizhong Su
- **Qualifying affiliation(s):** Horizon Robotics (all authors, "Horizon Robotics HoloMotion Team") — Zhizhong Su (corresponding author) and team; FLAG: borderline — Horizon Robotics
- **Categories:** cs.RO (primary); cs.AI
- **Open release:** none yet — project page horizonrobotics.github.io/robot_lab/holomotion_2, GitHub github.com/HorizonRobotics/HoloMotion, and a Hugging Face link are set up, but the abstract states "Our code and model will be released soon" (not yet available at time of check)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** HoloMotion-2 is a generative behavior foundation model aiming for a single "universal wholebody controller" for humanoid robots, accepting commands from sparse pose targets and task goals to natural language. Training uses behavior cloning with DAgger on a sparse-prior, latent-routed Mixture-of-Experts flow policy, followed by closed-loop reinforcement learning through a differentiable world model.
**Purpose (≤3 sentences):** The paper targets a unified humanoid controller that can follow varied, multi-granularity commands instead of needing separate controllers per task type.
**Breakthrough (≤3 sentences):** The authors report that world-model-optimized RL improves tracking success by over 50% versus supervised imitation alone on the HumanTracker and MotionChallenge benchmarks, outperforming published baselines, with real-world deployment on the Unitree G1 robot.
**Tools & method (≤3 sentences):** Two-stage training: DAgger-based behavior cloning on a latent-routed Mixture-of-Experts flow policy, then closed-loop RL through a differentiable world model; evaluated on HumanTracker, MotionChallenge, and real-world Unitree G1 deployment.
**Limitation (≤3 sentences):** Not stated in the available abstract text; (observed, not stated) code and model weights are not yet released, only announced.

## RealMobility-117K: A Realistic Articulated Object Dataset via Aligning Video Motion with 3D Generation
- **arXiv:** 2611.41540 · https://arxiv.org/abs/2611.41540
- **Submitted:** 2026-11-30
- **Authors:** Puxin Yan, Hui-Ze Tan, Yuanzheng Zhao, Liu Liu, Hongyi Chen, Badi Li, Ruicheng Zhang, Sicheng Yu, Zhizhong Su, Wei Sui, Yi Ma, Yuan Liu, Yizhou Yu, Shenghua Gao
- **Qualifying affiliation(s):** Horizon Robotics / D-Robotics — Puxin Yan, Liu Liu, Sicheng Yu, Zhizhong Su (listed affiliations include D-Robotics and Horizon Robotics alongside Shenzhen Loop Area Institute and HKU); FLAG: borderline — Horizon Robotics / D-Robotics
- **Categories:** cs.CV
- **Open release:** code + data — https://github.com/yypxyypx/RealMobility-117K (dataset of 117,130 assets)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** RealMobility is a training-free framework for producing articulated 3D objects with both correct motion structure and realistic appearance, using a video generator to depict how object parts move and a pixel-aligned 3D generator to reconstruct keyframes as sparse voxels before decoding textured meshes. The authors release RealMobility-117K, a dataset of 117,130 assets across 89 everyday categories with structural, semantic, and physical annotations.
**Purpose (≤3 sentences):** Producing articulated 3D objects useful for games, virtual reality, and robotics typically requires either correct motion structure or realistic appearance, rarely both at once.
**Breakthrough (≤3 sentences):** The authors report RealMobility outperforms single-image methods on the ACD-135 benchmark, wins most user-study votes for input fidelity and texture quality, and that a model trained on ~10K of its assets reaches higher rest-state gIoU on ACD-135 than models trained on PartNet-Mobility or Articraft-10K.
**Tools & method (≤3 sentences):** Combines a video generator (for part motion) with a pixel-aligned 3D generator (reconstructing keyframes as sparse voxels, decoded into textured meshes); evaluated on the ACD-135 benchmark and via user studies.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

## GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation
- **arXiv:** 2611.41524 · https://arxiv.org/abs/2611.41524
- **Submitted:** 2026-11-30
- **Authors:** Tianyu Liu, Kunming Luo, Weitao Xiong, Yingshuang Zou, Jiahao Lu, Jiayi Xu, Zekai Gu, Haiping Wang, Wei Wu, Maosheng Ye, Tongyi Cao, Yuan Liu, Ping Tan
- **Qualifying affiliation(s):** DeepRoute.AI — Tianyu Liu, Jiayi Xu, Wei Wu, Maosheng Ye, Tongyi Cao (listed affiliation: DeepRoute.AI); FLAG: borderline — DeepRoute.AI
- **Categories:** cs.CV
- **Open release:** demo — project page https://lty2226262.github.io/genone/ with video demos, including https://youtu.be/bYqQFN6etOo; no code or weights found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** GenOne replaces separate per-camera video representations used in driving world models with a single compact, unified global scene-token representation. A scene tokenizer consolidates multi-camera videos into shared scene tokens that decode into multiview videos, and a flow-matching model generates these tokens, decoupling generation cost from the number of output cameras.
**Purpose (≤3 sentences):** Multi-camera driving-video generation for world models is costly because shared scene content is typically redundantly represented per camera.
**Breakthrough (≤3 sentences):** The authors report substantially faster multi-view generation with competitive visual quality, attributing the gain to representing shared scene content only once.
**Tools & method (≤3 sentences):** A scene tokenizer compresses multi-camera driving video into shared scene tokens; a flow-matching model generates the tokens, which are then decoded into multiview video.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

## Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds
- **arXiv:** 2611.41277 · https://arxiv.org/abs/2611.41277
- **Submitted:** 2026-11-30
- **Authors:** Anbang Wang, Jiahao Lu, Yongsen Mao, Hongli Xu, Weilong Yan, Chunyu Zou, Siyu Hong, Zhiyuan Zhang, Jingwei Huang, Yuan Liu
- **Qualifying affiliation(s):** Tencent — Hongli Xu, Weilong Yan, Chunyu Zou, Siyu Hong, Zhiyuan Zhang, Jingwei Huang; and Anbang Wang (dual HKUST/Tencent)
- **Categories:** cs.CV
- **Open release:** demo — project page https://aawangas.github.io/ref-renderer/ hosting a demo video with full-resolution playback and asset swaps; no code or weights found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Ref-Renderer targets "code world models," where coding agents or 3D programs build a scene and explore it along a camera path, by combining time-varying structural proxies into a geometry flow paired with a separate bank of cached appearance assets, each anchored to its proxy in a single frame. This decouples appearance tokens from clip length, enabling asset editing and adjustable token budgets.
**Purpose (≤3 sentences):** Existing renderers for such world models use geometric proxies (depth maps, 3D boxes) and assume the opening frame and text fully define appearance, which breaks when exploration reveals new objects that coarse geometry or text cannot uniquely identify, especially multiple instances of the same category.
**Breakthrough (≤3 sentences):** On 266 real clips, the authors report matching a dense per-frame approach in reference fidelity while using 38× fewer appearance tokens, and achieving accurate camera control from coarse geometry alone.
**Tools & method (≤3 sentences):** Combines a geometry-flow representation (time-varying structural proxies) with a cached appearance-asset bank anchored per proxy; evaluated on 266 real clips.
**Limitation (≤3 sentences):** Not stated in the available abstract text.

# Near-misses
- 2611.41797 · RoMA: VLM as Universal Robot Policy via Environment Scaling · off-topic — generic robotics/VLM policy learning (simulation environment scaling, LIBERO-Pro, real-world manipulation trials), not about 3D reconstruction/generation/rendering, world models, character animation/motion, or game engines; HTML version also returned 404 (affiliation unverified, but topic gate already fails)
- 2611.41502 · SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning · off-topic — generic robotics sim-to-real data generation for bimanual manipulation policies; despite apparent NVIDIA-affiliated authors (Linxi Fan, Ajay Mandlekar, Yuke Zhu), the paper's subject (robot manipulation policy learning) does not fall under 3D/world models/character animation/game engines
- 2611.41197 · GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References · off-topic — general multi-person identity-preserving text/video generation benchmark and model, not 3D reconstruction/generation, world models, character animation/motion, or game engines (has Alibaba Group affiliation — Song Wang, Bing Deng, Yiru Zhao — but fails the topic gate)
- 2611.40848 · ClayBench: Evaluating Text-to-Clay-to-Video Generation · academic-only, no qualifying industry affiliation found in HTML author block (affiliations listed: HKUST MMLab and Stanford University only)
