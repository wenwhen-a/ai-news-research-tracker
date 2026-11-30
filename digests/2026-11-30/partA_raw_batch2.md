## Apollo World: Building Driveable Worlds at Scale
- **arXiv:** 2611.36445 · https://arxiv.org/abs/2611.36445
- **Submitted:** 2026-11-26
- **Authors:** Chao Ban, Yangyang Chang, Kai Cheng, Yu Guo, Baicheng Li, Jixuan Li, Nengjia Li, Shuyuan Li, Shurui Liu, Ruilin Lu, Zhongchang Luo, Linwei Song, Mai Su, Hao Sun, Rihui Sun, Xiaolin Sun, Yufan Sun, Aoze Wang, Xingshuo Wang, Dong Wu, Huaxing Yang, Jing Yang, Weifeng Yao, Jin Yu, Jingni Yuan, Qishi Zhang, Baozhu Zhao, Mingze Zhao, Liang Wang, Ze Yang
- **Qualifying affiliation(s):** Baidu — "World Model Team" (whole author group credited to Baidu in the HTML header)
- **Categories:** cs.CV (primary), cs.AI, cs.RO
- **Open release:** none found in the abstract (a project page link is listed under arXiv Comments, but no weights/code/demo stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Introduces Apollo World, an agentic multimodal world model for autonomous driving that models traffic participants as interacting AI-driven agents while a separate generative module produces matching multi-view camera and LiDAR observations in causal order.
**Purpose (≤3 sentences):** Addresses the fact that recorded driving logs capture only one realization of a scene, aiming to let autonomy stacks explore how different driving decisions change interactions and outcomes beyond recorded experience.
**Breakthrough (≤3 sentences):** The authors report that Apollo World supports both short, scenario-level closed-loop interactions for focused exploration and long, trip-level continuous "virtual rides" analogous to complete robotaxi trips, with agents adapting to the ego vehicle and each other.
**Tools & method (≤3 sentences):** Combines an "Agentic World" of goal-driven interacting agents with a "Generative World" causal video/LiDAR generator, conditioned on predicted agent states via layouts or Gaussian renderings of reconstructed scenes that supply captured geometry and appearance.
**Limitation (≤3 sentences):** The abstract describes system capabilities without stating quantitative evaluation metrics, benchmark numbers, or known failure modes.

## HandQuery: Dense Vertex Queries for Multi-View 4D Hand Reconstruction
- **arXiv:** 2611.36369 · https://arxiv.org/abs/2611.36369
- **Submitted:** 2026-11-26
- **Authors:** Yi Gu, Xuanhua Chen, Yupei Zeng, Hanyang Cao, Mingxi Xu, Yukang Gao, Yangchen Zhou, Fanghai Zhang, Weiming Zhang, Jiaxu Wang, Kang Du, Zhengyang Shen, Renjing Xu
- **Qualifying affiliation(s):** Google — Zhengyang Shen (listed "Affiliation: Google" in the HTML author block); remaining co-authors are HKUST(GZ)
- **Categories:** cs.CV
- **Open release:** code — "Code and models: https://reconworldlab.github.io/handquery/" (stated in abstract)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Presents HandQuery, a dense 4D hand reconstruction framework for synchronized, calibrated multi-view video that fuses views via a spatial/temporal/geometry-aware cross-view encoder, then predicts dense MANO-vertex-level 2D landmarks with visibility and uncertainty.
**Purpose (≤3 sentences):** Targets markerless, bare-hand motion capture for uses like visual imitation learning and hand-object interaction analysis, where marker-based optical systems or instrumented gloves are impractical.
**Breakthrough (≤3 sentences):** The authors report a roughly 39% reduction in mean per-vertex error relative to the strongest baseline in zero-shot evaluation on a newly captured studio dataset, along with robustness to fewer cameras.
**Tools & method (≤3 sentences):** Uses independent MANO vertex queries for flexible dense landmark prediction and uncertainty-aware multi-view MANO fitting to produce 4D meshes, trained in part on constructed synthetic multi-view hand videos with varied appearances and camera configurations.
**Limitation (≤3 sentences):** The abstract reports strong results on five real-world benchmarks but does not discuss specific failure cases or conditions where the method underperforms.

## BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving
- **arXiv:** 2611.36334 · https://arxiv.org/abs/2611.36334
- **Submitted:** 2026-11-26
- **Authors:** Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang
- **Qualifying affiliation(s):** FLAG: borderline — Robert Bosch GmbH ("Bosch XC World Model Team" in the HTML header; Bosch is not on the named qualifying-company list but is a major industrial/automotive R&D lab)
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Presents BoschDreams-7V, a controllable seven-camera surround-view video world model for autonomous driving that decouples an explicit 3D traffic simulator from a causal Diffusion Transformer that renders photorealistic sensor video.
**Purpose (≤3 sentences):** Aims to provide closed-loop autonomous-driving validation with surround-camera streams that stay 3D-geometrically coherent, remain visually stable over multi-minute rollouts, respond to counterfactual maneuvers, and run at real-time sensor rates.
**Breakthrough (≤3 sentences):** The authors report two operating points on a 600-scene surround benchmark: a real-time 480p one-step tier streaming at 10.85 FPS per camera (above the 10 Hz camera clock) and a high-fidelity 720p four-step tier, plus gains when used as a fixer for degraded 3D Gaussian Splatting renders (+1.26 dB mean PSNR, up to +2.12 dB).
**Tools & method (≤3 sentences):** Uses a 28-block causal Diffusion Transformer conditioned on HDMap vectors and 3D bounding boxes projected over a sparse 7-edge rig adjacency graph, trained via a four-stage curriculum culminating in "Antiphon Forcing" (a Layout-Aware Kernel Score with role-decoupled low-rank adapters), plus exact rotary position rebasing and compiled FP8 kernels.
**Limitation (≤3 sentences):** The abstract reports a trade-off between the real-time tier (lower FVD/ADE at lower compute) and the high-fidelity tier, but does not describe qualitative failure modes or out-of-distribution behavior.

## Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models
- **arXiv:** 2611.36153 · https://arxiv.org/abs/2611.36153
- **Submitted:** 2026-11-26
- **Authors:** Po-Heng Chen, Maks Ovsjanikov, Leonidas Guibas, Chi-Que Pan, Ming-Hsuan Yang
- **Qualifying affiliation(s):** Google / Google DeepMind — affiliation block lists "Google / Google DeepMind" for the author group (exact per-author mapping not recoverable from the HTML text, but the affiliation is explicitly present)
- **Categories:** cs.AI
- **Open release:** none yet — "We plan to release the model weights and source code" (stated as a future intent, not yet live)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Introduces MatNWM, a navigation world model whose feed-forward layers nest four granularities, trained alongside an identically trained monolithic baseline to probe whether planning (ranking candidate plans) needs the same sampling capacity as realistic video generation.
**Purpose (≤3 sentences):** Investigates whether cheaper, fewer-step sampling can support reliable planning even though full multi-step sampling remains necessary for visually realistic future-frame generation.
**Breakthrough (≤3 sentences):** The authors report that few-step Euler integration alone makes 49-NFE planning 11.6x faster with no loss in accuracy, rising to a 15.4x speedup using MatNWM's smallest granularity, while full-granularity MatNWM still generates realistic predictions.
**Tools & method (≤3 sentences):** Traces the planning/generation asymmetry to the "optimizer's curse" (picking the best of many noisy single-rollout scores rewards favorable noise), showing that averaging two 2-NFE rollouts balances both effects and that coarse Euler integration gives stable cost estimates without retraining.
**Limitation (≤3 sentences):** The authors state model weights and code are only planned for release, not yet public; the abstract reports relative speedups and accuracy parity but no absolute task success rates.

## LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction
- **arXiv:** 2611.36088 · https://arxiv.org/abs/2611.36088
- **Submitted:** 2026-11-26
- **Authors:** Jiaming Wang, Yufei Chen, Jiangtao Wu, Zhiqi Bai, Ziming Pan, Yanghai Wang, Fangqi Zhu, Chengting Yu, Liangyu Yuan, Qinghe Wang, Jiaxin Xie, Wenbo Su, Zhaoxiang Zhang, Jiaheng Liu
- **Qualifying affiliation(s):** Alibaba — "Alibaba ATH" is listed as one of four numbered institutions (NJU, Alibaba ATH, CASIA, HKUST) in the HTML affiliation block; exact per-author mapping could not be recovered from the extracted text
- **Categories:** cs.CV
- **Open release:** none found in the abstract
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Introduces LongWM-Bench, a 300-task benchmark with target rollout durations of 60-180 seconds that evaluates whether interactive world models remain reliable during extended use, via two task suites covering sustained control and revisit memory.
**Purpose (≤3 sentences):** Addresses the gap that short-term visual quality and action-following metrics provide limited evidence about a world model's reliability over long, extended interaction.
**Breakthrough (≤3 sentences):** The authors report that evaluating 12 interactive world models reveals distinct capability profiles — models with similar appearance consistency differ substantially in revisit retention, and accurate camera response can coexist with weak physical and causal validity.
**Tools & method (≤3 sentences):** Combines automatic visual and motion measurements with scene-tailored checklists assessing visual quality, temporal consistency, revisit retention, physical/causal validity, and camera responsiveness, across six families of trajectories with delayed and repeated revisits.
**Limitation (≤3 sentences):** The authors identify coherent scene evolution over time as a common weakness across the evaluated models; the abstract does not name which specific models performed best or worst.

## MaLiang: Painting Playable Game Worlds from Numbers
- **arXiv:** 2611.35782 · https://arxiv.org/abs/2611.35782
- **Submitted:** 2026-11-26
- **Authors:** Zhiyang Deng, Shushan Xu, Yeying Jin
- **Qualifying affiliation(s):** Tencent — footnote states work was "done during internships at Tencent, supervised by Yeying Jin"; HTML affiliation line also lists Tencent among the group's institutions
- **Categories:** cs.CV
- **Open release:** code — "Project page: https://yeyinglab.github.io/MaLiang/, Code: https://github.com/YeyingLab/MaLiang" (stated in abstract)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Presents MaLiang, a playable video generation system that conditions a video diffusion transformer directly on a per-pixel integer map ("Numerical Canvas") representing scene, characters, body parts, and attack effects, instead of on rendered proxy footage.
**Purpose (≤3 sentences):** Aims to remove the need for existing playable-video systems to first render low-poly or color-coded proxy footage in a game engine before a video model can render the final game world.
**Breakthrough (≤3 sentences):** The authors report MaLiang achieves a lower Frechet Video Distance (154 vs. 391) than the strongest off-the-shelf renderer evaluated, a 33-billion-parameter model, with no statistically significant difference in semantic accuracy, and that a distilled causal student streams at 22 FPS on a single GPU.
**Tools & method (≤3 sentences):** Introduces "Native Numerical Conditioning," which encodes the integer map with a 9.4-million-parameter class-pooling encoder so game rules can directly edit a "Numerical Canvas" that the model renders into video, including previously unseen procedurally generated worlds.
**Limitation (≤3 sentences):** The headline comparison is against a much larger (33B-parameter) off-the-shelf renderer rather than models of similar size, and the backbone/training data were held fixed for that comparison, which the authors note when framing the result.

## FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning
- **arXiv:** 2611.35735 · https://arxiv.org/abs/2611.35735
- **Submitted:** 2026-11-26
- **Authors:** Zhiyang Guo, Yanni Zhang, Hanlei Guo, Haolin Lu, Alan Zhao, Ran Zhang
- **Qualifying affiliation(s):** Tencent — Zhiyang Guo and Alan Zhao listed as "Affiliation: Tencent" in the HTML author block (one other author appears affiliated with a University of California campus)
- **Categories:** cs.CV
- **Open release:** none found in the abstract (a project page link exists per arXiv comments, but no weights/code stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Presents FiatLux, an interactive video relighting system built around "Lightgram," a pixel-aligned video of approximate direct-lighting responses rendered with a standardized material on a screen-space proxy, used to drive both real-time shader previews and generative conditioning.
**Purpose (≤3 sentences):** Targets creators who want to reshape the mood and visual emphasis of captured footage, addressing existing methods' lack of real-time feedback, limited editing flexibility, and imprecise spatiotemporal control.
**Breakthrough (≤3 sentences):** The authors report that FiatLux outperforms the evaluated baselines while producing realistic, temporally coherent relighting results across diverse real-world scenes, by formulating relighting as in-context video generation.
**Tools & method (≤3 sentences):** Introduces interleaved RoPE alignment for spatiotemporal consistency and "reciprocal illumination learning," a three-stage curriculum (synthetic illumination grounding, then incremental editing, then real-world adaptation using the model's own lightgram estimates) that jointly optimizes relighting, lightgram extraction, and incremental light addition/subtraction.
**Limitation (≤3 sentences):** The authors note that scarce real-world light-paired data motivated their synthetic-to-real curriculum design; the abstract reports only a qualitative claim of outperforming baselines, without specific quantitative metrics.

## Counterfactual Debugging the World Model Transfer Gap
- **arXiv:** 2611.35226 · https://arxiv.org/abs/2611.35226
- **Submitted:** 2026-11-25
- **Authors:** Mingxuan Li, Kai-Zhan Lee, Michael Dennis, Elias Bareinboim
- **Qualifying affiliation(s):** Google — Michael Dennis, listed as "Affiliation: Google DeepMind" in the HTML author block (co-authors Mingxuan Li and Kai-Zhan Lee appear to share a Columbia University email domain; Elias Bareinboim is listed as Columbia University)
- **Categories:** cs.LG (primary), cs.AI
- **Open release:** none (project page only: mingxuan.me/debugwm.html — no weights/code stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Introduces "counterfactual debugging," a method for attributing a learned world model's sim-to-real transfer gap to the specific time steps whose transition or reward prediction errors are causally responsible for a real-world performance drop.
**Purpose (≤3 sentences):** Addresses the problem that policies performing well in simulators or learned world models can fail on real deployment, and that not all simulator-vs-reality differences are equally responsible for that failure.
**Breakthrough (≤3 sentences):** The authors report a scalable divide-and-conquer attribution algorithm that exploits the sparsity of causal errors to achieve an exponential speedup in computation while maintaining high attribution quality.
**Tools & method (≤3 sentences):** Evaluated across distinct environments with common world-model failure types — observation corruption, reward misprediction, and physics violations — to test whether the method correctly identifies the errors causing the transfer gap.
**Limitation (≤3 sentences):** The abstract reports only a qualitative "exponential speedup" claim rather than specific runtime or accuracy numbers, and the method is tested only against the three named failure categories.

# Near-misses
- 2611.36413 · POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception · off-topic — humanoid-robot sports/control paper (pure robotics perception-to-action for tennis), not 3D/world-model/character-animation/game-engine content despite an internal "world model" component; affiliation hints (ShanghaiTech, NTU, Shanghai University of Sport, possibly Baidu) also unclear per-author.
- 2611.36378 · PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics · purely academic — all authors affiliated with HKUST(GZ)/HKUST per the HTML author block; the "NetEase" company-match hint was a false text-overlap (the matched snippet is actually "The Hong Kong University of Science and Technolo...").
- 2611.36356 · ChangeWAM: Bidirectional Change Guidance for World-Action Models · off-topic and purely academic — a world-action model for robotic manipulation (LIBERO/RoboTwin benchmarks), i.e. pure robotics control rather than 3D/game/character-animation content; all listed affiliations are academic/research institutes (Shanghai AI Laboratory, Tongji University, Zhejiang University, Shanghai Jiao Tong University, Renmin University of China), no qualifying company.
- 2611.36353 · BlenderFaceBench: Evaluating Multimodal Coding Agents on Interactive Fine-Grained 3D Head Reconstruction · off-topic — a benchmark/evaluation paper for multimodal coding-agent capability (explicitly out of scope per instructions), not itself a 3D method paper, despite confirmed Tencent co-authors (Yuanmeng Zhang, Bowen Qin, Yuhao Cheng, Haosheng Zou, Jeff Chen).
- 2611.35609 · SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice · off-topic — a world-action model for robotic manipulation (RoboTwin/LIBERO benchmarks), pure robotics control rather than 3D/game/character-animation content, despite confirmed qualifying affiliations (Tencent Robotics X, Tencent ARC Lab) among the listed institutions.
- 2611.35375 · VideoCoS: When Do Executable World States Help Video Reasoning and Generation? · purely academic — authors affiliated with UNC Chapel Hill per the HTML author block; no industry affiliation found (the "borderline" company-match hint was from an unrelated citation to "MiniMax-H3" in an appendix, not an author affiliation).
