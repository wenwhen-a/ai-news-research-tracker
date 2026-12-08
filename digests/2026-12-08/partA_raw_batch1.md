## WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling
- **arXiv:** 2612.11702 · https://arxiv.org/abs/2612.11702
- **Submitted:** 2026-12-07
- **Authors:** Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang
- **Qualifying affiliation(s):** Tencent — ARC Lab, Tencent IEG (paper's listed affiliations include ARC Lab, Tencent IEG, alongside Shanghai Jiao Tong University and Tsinghua University)
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Existing datasets for proxy-conditioned world models are small, cover few proxy fidelities, and use short trajectories with few loop closures, which limits learning long-term scene consistency. WorldRender introduces 461 scenes pairing RGB video with colored and white-box geometric proxies at three detail levels, plus aligned depth, normals, flow, and material buffers. The authors also propose a geometry-guided memory that uses rendered proxy depth to retrieve historical views as references for revisiting a scene.

**Purpose (≤3 sentences):** To give proxy-conditioned world models a dataset and training signal that spans multiple proxy fidelities and long, loop-closing trajectories, so models can be evaluated and trained on whether they stay consistent when a scene is revisited — something prior, smaller datasets could not support.

**Breakthrough (≤3 sentences):** The authors report that their model outperforms both commercial and open-source baselines on revisit consistency; for example, same-pose PSNR reaches 18.85 dB versus under 12.5 dB for the open-source baselines tested.

**Tools & method (≤3 sentences):** The dataset provides 461 scenes with RGB video aligned to colored/white-box proxies at three fidelity levels plus depth, normals, optical flow, and material buffers. The proposed geometry-guided memory retrieves historical reference views by using the rendered proxy's depth to identify which past views correspond to the current viewpoint.

**Limitation (≤3 sentences):** The paper states (Appendix D) that the model does not achieve the highest scores on generic temporal stability, which the authors attribute to rapid viewpoint changes along the prescribed camera trajectories. They also note their same-pose revisit metric can include frame content that stayed visible between paired frames, so they report it separately from the main 55-event benchmark.

## UniWAVE: Unifying World as Video for Embodied Intelligence
- **arXiv:** 2612.11656 · https://arxiv.org/abs/2612.11656
- **Submitted:** 2026-12-07
- **Authors:** Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo
- **Qualifying affiliation(s):** Kuaishou — KlingAI Research (co-authors including Guoxin Zhang and Pengfei Wan listed under KlingAI Research; other authors are HKUST)
- **Categories:** cs.RO, cs.CV
- **Open release:** none (project page exists at joshmiao.github.io/UniWAVE/, but no code/weights release was stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** World-action models typically need a separate inverse dynamics model or action expert to turn generated video into robot actions, and prior pixel-space approaches depend on slow, camera-specific multi-view generation. UniWAVE instead encodes robot actions as a compact, camera-decoupled "action video," letting one video diffusion backbone jointly handle policy learning, action-conditioned world modeling, and inverse dynamics. It is evaluated on RoboDojo, RoboTwin 2.0, and real-robot tasks.

**Purpose (≤3 sentences):** To unify policy learning, world modeling, and inverse dynamics under a single video-generation backbone by representing actions themselves as video, removing the need for separate action-decoding modules or embodiment-specific multi-view setups.

**Breakthrough (≤3 sentences):** The authors report that, without embodied pretraining, UniWAVE reaches a 21.11% success rate and a score of 27.29 on RoboDojo, with strong results also reported on RoboTwin 2.0 and real-robot tasks.

**Tools & method (≤3 sentences):** The core idea is a camera-decoupled action video encoding that lets a single video diffusion model serve as policy, world model, and inverse-dynamics model at once. It is evaluated across RoboDojo and RoboTwin 2.0 simulation benchmarks plus real-robot trials, comparing decoder variants in the appendix.

**Limitation (≤3 sentences):** The paper's available text does not include an explicit limitations/conclusion statement; the appendix tables do show 0.00% success on several individual RoboDojo tasks under both decoder variants tested (observed, not stated).

## HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation
- **arXiv:** 2612.11499 · https://arxiv.org/abs/2612.11499
- **Submitted:** 2026-12-07
- **Authors:** Hanlin Chen, Chung-Ching Lin, Yuyang Zhao, Dongyue Lu, Zhengyuan Yang, Xiaofei Wang, Kevin Lin, Zhendong Wang, Yu Yang, Lijuan Wang
- **Qualifying affiliation(s):** Microsoft (co-authors affiliated with Microsoft, alongside National University of Singapore)
- **Categories:** cs.CV
- **Open release:** none (project page at holocode3d.github.io, no code/weights release stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Image-to-3D scene generation that places each object independently often produces floating objects, interpenetrations, and incorrect relative scales. HoloCode is a multi-agent framework in which a vision-language model writes editable Blender Python layout code, a "Modeler" agent binds each planned object to retrieved or generated 3D geometry, and a "Refiner" agent renders the scene and corrects the code. It is evaluated on SAGE, 3D-FRONT, and out-of-distribution images.

**Purpose (≤3 sentences):** To generate full 3D scenes from a single image with explicit, editable object layouts and correct physical relationships (scale, contact, non-interpenetration), rather than treating scene layout as an implicit by-product of per-object generation.

**Breakthrough (≤3 sentences):** The authors report better layout accuracy and scene-level metrics than baselines on SAGE, 3D-FRONT, and out-of-distribution inputs; the paper was accepted to NeurIPS 2026.

**Tools & method (≤3 sentences):** A VLM agent plans objects and writes Blender Python code for layout; a Modeler agent retrieves or generates geometry for each planned object; a Refiner agent renders the current scene and iteratively edits the code to fix errors it detects.

**Limitation (≤3 sentences):** The paper's stated limitations (Appendix H) include dependence on asset/mesh quality ("it still depends on the quality of object meshes"), practical object-count limits from VLM context and token budgets that raise the risk of omissions and spatial errors in crowded scenes, limited rotation coverage since its benchmarks "mainly contain upright indoor objects," and that the framework does not establish recovery from arbitrary initializations. It also does not report error bars or statistical significance tests.

## Placing the Bottleneck: Spatial Latent Scene Representations for World Models
- **arXiv:** 2612.11483 · https://arxiv.org/abs/2612.11483
- **Submitted:** 2026-12-07
- **Authors:** Maciej Lewandowski, Michael Pearce, Tsun-Yi Yang, Thomas J. Cashman
- **Qualifying affiliation(s):** Graphcore (Michael Pearce, Tsun-Yi Yang, Thomas J. Cashman); FLAG: borderline (Graphcore is an AI-hardware/research company not on the pre-approved list, included as a comparable industrial research lab)
- **Categories:** cs.CV, cs.LG
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Fixed-bottleneck novel view synthesis models, which compress observations into a compact scene memory, tend to underperform "highway" architectures that keep view-anchored features. The authors argue the problem is where the bottleneck is placed, and propose assigning each latent memory token a fixed 3D cell, with a parameter-free ray-to-cell relation guiding both writing to and reading from that memory. It is tested on the synthetic CLEVR-TR and MultiShapeNet benchmarks.

**Purpose (≤3 sentences):** To show that a spatially-structured latent bottleneck — rather than an unstructured compact memory — can let extra memory capacity actually improve novel view synthesis quality, closing the gap with highway architectures while keeping a compact scene representation.

**Breakthrough (≤3 sentences):** The authors report that spatial placement makes additional memory capacity useful on CLEVR-TR, improving mean-scene PSNR by 3.04–3.65 dB at 500 tokens (reported in two different sections), and gains of 0.70–1.08 dB on MultiShapeNet.

**Tools & method (≤3 sentences):** Each latent token in the scene memory is assigned a fixed location in a 3D grid, and a parameter-free rule relates camera rays to grid cells so the model knows which tokens to write to or read from for a given view. Experiments compare this spatial bottleneck against baseline fixed-bottleneck and highway architectures on CLEVR-TR and MultiShapeNet.

**Limitation (≤3 sentences):** The paper states in its conclusion that the study is "limited to static synthetic scenes and fixed world-aligned layouts," does not recover explicit geometry, visibility, or object-level structure, and does not directly quantify cross-view geometric consistency. The authors also note the MultiShapeNet runs used an older version of the geometric bias, trained on 20% of the data for fewer steps than prior work, with a single seed per configuration.

## Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent's Actions on Other Actors
- **arXiv:** 2612.11367 · https://arxiv.org/abs/2612.11367
- **Submitted:** 2026-12-07
- **Authors:** John Donaghy
- **Qualifying affiliation(s):** Gensyn; FLAG: borderline (Gensyn is an AI-infrastructure company not on the pre-approved list, included as a comparable industrial research lab; sole-author paper)
- **Categories:** cs.LG
- **Open release:** code (the abstract states "Code, simulators and all runs are available at" https://github.com/gensyn-ai/realistic-not-reactive)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Standard realism metrics for learned world models do not measure whether a model correctly predicts how an agent's own action changes the behavior of other actors in the scene (e.g., other drivers, other market traders), as opposed to just the direct effects on the agent itself. The paper proposes replaying simulator runs under shared randomness across three branches — the planned action, a null action, and a version where other actors' decisions are frozen — to decompose the total predicted effect into a direct part and a reaction part. This is evaluated across 1,107 world models from seven model families in three simulated domains.

**Purpose (≤3 sentences):** To test, at scale, whether a world model's general visual/dynamics "realism" score actually predicts how well it captures the reactive effects an agent's actions have on other actors, which matters for using such models in planning or multi-agent settings.

**Breakthrough (≤3 sentences):** The authors report that across 1,107 models in seven families and three domains, overall realism rank was only weakly associated with reaction-error rank, and most model families captured more of the direct effect of an action than the reaction effect on other actors.

**Tools & method (≤3 sentences):** The method replays each simulator rollout three times with shared random noise: once with the real action, once with a null action, and once with other actors' decisions frozen, then differences between these branches isolate the direct and reaction components of the predicted effect. The evaluation spans seven world-model families across three simulated domains, with code and runs released on GitHub.

**Limitation (≤3 sentences):** The paper's Discussion/Limitations section (Section 6) states that randomized ego actions identify only the "average total effect," and that the decomposition requires access to the simulator's decision rules, a choice of mediators, and shared noise across branches, which "a real-world intervention such as randomised trading would identify only the total effect." The authors also note the simulators use hand-written (not learned/adaptive) decision rules, each test state has only one future noise sequence so even a perfectly accurate model can differ from the realized outcome, and the uncertainty estimates do not quantify variation across environments beyond the three fixed simulators tested.

## Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds
- **arXiv:** 2612.11222 · https://arxiv.org/abs/2612.11222
- **Submitted:** 2026-12-07
- **Authors:** Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park, Seungryong Kim, Jin-Hwa Kim, Dongyoon Han, Sangdoo Yun
- **Qualifying affiliation(s):** NAVER (NAVER AI Lab; other listed affiliations are KAIST AI and SNU AIIS); FLAG: borderline (NAVER is a major tech company not on the pre-approved list, included as a comparable industrial research lab)
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Existing world models of real cities can reproduce how streets look but not how traffic actually moves through them. The authors present the Seoul Drive Model, which couples a lane-level traffic simulation of Seoul with a video generator, so that a simulated traffic state can be rendered into realistic street-view video. LLM agents translate natural-language "what-if" requests into executable simulation programs.

**Purpose (≤3 sentences):** To build a driving world model that is genuinely programmable and grounded in real traffic dynamics — not just visually plausible street video — so that specific, natural-language-specified traffic scenarios can be simulated and rendered for a real city.

**Breakthrough (≤3 sentences):** The authors report that their model outperforms prior video-generation baselines on visual quality, controllability, and whether the natural-language-requested events actually occur in the generated video, using a "Consensus Cache" to keep vehicle and scene appearance consistent across independently generated views.

**Tools & method (≤3 sentences):** A lane-level traffic simulator for Seoul is coupled to a video generation model; LLM agents convert natural-language what-if requests into executable simulation programs that drive the traffic simulator, and a Consensus Cache enforces consistent vehicle/scene appearance across views generated independently.

**Limitation (≤3 sentences):** The paper's stated limitations (Appendix F.1) note the model requires city-specific data for both streets and traffic — lane-level maps, signal and traffic measurement data, and nearby street-view imagery — which "is not available for every city," and that a street without nearby street-view images cannot be rendered as the real street. The authors also report that generated vehicles can appear or disappear abruptly because the generator is trained on imperfect 3D vehicle-box detections that miss some vehicles and include spurious boxes, and note more accurate 3D boxes would likely reduce this.

# Near-misses
- 2612.11715 · LoopViM: Looped Visual Memory Transformer · no industry author (Westlake University, University of Tübingen/KE:SAI, Scalabot — none a qualifying or comparable top-tier company)
- 2612.11706 · Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation · no industry author (ETH Zürich, Zhejiang University only)
- 2612.11705 · ContactForge: Amortizing Dexterous Skill Learning via a Shared Contact-Centric World Model · affiliation unverifiable (all authors listed only under "HEC Future Lab," which could not be identified or confirmed as an industry or academic institution from either the HTML or abs page)
- 2612.11606 · Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models · no industry author (Tel Aviv University only)
- 2612.11580 · Inference-Time Self-Aligned Drift for Few-Step Flow Matching · off-topic (general image-generation/flow-matching sampling on ImageNet, not 3D/world-model/animation/game-engine; sole industry affiliation found, MiLM Plus/Xiaomi, is not a qualifying or comparable top-tier company for this tracker)
- 2612.11570 · PartBloom: Structure First, Detail Blooms · no industry author (Tsinghua University, Nanyang Technological University only)
- 2612.11546 · Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy · off-topic (medical imaging application; also no industry author — Vietnam National University and JAIST only)
- 2612.11319 · VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures · affiliation unverifiable (no institutional affiliation found anywhere on the abs or HTML page for any of the 7 authors)
- 2612.11273 · MVC-EM: Adapting Semantic Segmentation for Multi-View Consistency via LiDAR Geometry and Cross-View Self-Training · off-topic (multi-view semantic segmentation/perception task, not 3D generation/reconstruction, world models, animation, or game engines; also no industry author — Beihang University only)
- 2612.11255 · RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations · no industry author (Wayne State University only)
- 2612.11224 · Peekaboo: Visibility-Adaptive World-Action Models for Occlusion-Robust UAV Tracking · no industry author (Chinese Academy of Sciences institutes and Beijing University of Chemical Technology only)
- 2612.11204 · Learn to Drive, Then Drive to Learn: Re-Querying World-Model Experts for One Closed-Loop Policy · no industry author (Tongji University, UNC Chapel Hill only)
- 2612.11135 · AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion · no industry author (Tsinghua University/THUAI only)
- 2612.11069 · RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play · no industry author (Shanghai Jiao Tong, Fudan, Nanjing, Tongji, HKUST, and "Simate" — Simate could not be identified as a qualifying or comparable top-tier industry lab)
