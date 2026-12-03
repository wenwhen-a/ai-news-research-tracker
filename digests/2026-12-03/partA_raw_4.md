---
## Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds
- **arXiv:** 2611.41277 · https://arxiv.org/abs/2611.41277
- **Submitted:** 2026-11-30
- **Authors:** Anbang Wang, Jiahao Lu, Yongsen Mao, Hongli Xu, Weilong Yan, Chunyu Zou, Siyu Hong, Zhiyuan Zhang, Jingwei Huang, Yuan Liu
- **Qualifying affiliation(s):** Tencent — Anbang Wang (joint w/ HKUST), Hongli Xu, Weilong Yan, Chunyu Zou, Siyu Hong, Zhiyuan Zhang, Jingwei Huang
- **Categories:** cs.CV
- **Open release:** demo — project page with demo video at https://aawangas.github.io/ref-renderer/ (no code/weights release stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper addresses "code world models," where a coding agent or 3D program builds a scene and a camera explores it, and asks how to keep object appearance consistent once exploration reveals regions outside the opening frame. It proposes Ref-Renderer, which separates scene structure (a continuous geometry flow) from a cached bank of appearance assets anchored to that geometry. On 266 real video clips, the authors report it matches a dense per-frame appearance canvas in reference fidelity while using 38x fewer appearance tokens.

**Purpose (≤3 sentences):** Existing renderers for these "video worlds" guide layout and camera motion with geometric proxies (depth maps, 3D boxes, coarse meshes) and assume the opening frame plus a text prompt fully specify appearance. The authors state this assumption breaks when exploration uncovers new objects not visible in the first frame, and when coarse geometry or text cannot distinguish multiple instances of the same category. Ref-Renderer targets this appearance-consistency gap in code-driven video world generation.

**Breakthrough (≤3 sentences):** The authors report that attaching each appearance asset to its proxy via a single-frame anchor, then mapping it into the renderer's native 3D positional encoding through standard joint self-attention, avoids warping reference images onto a per-frame canvas — a prior approach they say ties encoding to one trajectory and grows token count with clip length. Because appearance tokens are decoupled from clip length in their design, assets can be edited modularly and token count adjusted at inference. The authors report accurate camera control from coarse geometry alone, with no explicit camera parameters needed.

**Tools & method (≤3 sentences):** The method combines time-varying structural proxies into a continuous geometry flow and pairs it with a separate cached bank of appearance assets, evaluated on 266 real video clips spanning categories such as pottery, clocks, vases, and lamps. Metrics reported include reference fidelity (e.g., a "Ref-DINO-Tracked" score) and token-count comparisons against a dense per-frame canvas baseline.

**Limitation (≤3 sentences):** The authors' own Appendix D lists two limitations: detail attenuation at reduced asset level-of-detail (downsampling cached asset latents trades fine texture/color saturation for shorter sequences — their Ref-DINO-Tracked score drops from 0.759 at 100% to 0.731 at 50% and 0.736 at 25%), and implicit camera control from sparse geometry flows, where trajectory accuracy is less precise than explicit camera-controlled or dense-depth conditioning when proxies are sparse or camera motion is rapid.

---
## Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction
- **arXiv:** 2611.40544 · https://arxiv.org/abs/2611.40544
- **Submitted:** 2026-11-30
- **Authors:** Longjun Luo, Weilong Yan, Hongbin Xu, Gang Xu, Liangqiong Qu, Yongyong Chen, Ming Li
- **Qualifying affiliation(s):** ByteDance Inc. — Hongbin Xu, Gang Xu, Liangqiong Qu (also list Guangming Laboratory and University of Hong Kong)
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies "intent-driven viewpoint authoring": given a monocular recording and a filming instruction, an agent must choose a camera trajectory and synthesize a new view of the same event using a 4D world model. The authors' agent grounds each stage of the instruction to dynamic targets tracked through the recording, selects compositions via visual inspection, and reviews the compiled trajectory before synthesis. They also introduce a 160-video benchmark, 4D-FilmIntent, to evaluate this task.

**Purpose (≤3 sentences):** The authors note that 4D world models can already synthesize new views of an event along a specified camera path, but that choosing that path from a filming instruction requires judging what the viewer should see and when, which prior view-synthesis work does not address. They state that keeping a named person visible does not by itself establish that the requested action is readable at the right moment, so errors must be traced to specific subjects, regions, and time intervals.

**Breakthrough (≤3 sentences):** The authors report that their agent "fulfills filming intent much better than the evaluated baselines while keeping video quality competitive," per their own stated experiments. The method's novelty, as described, is linking each instruction stage to dynamic targets, using a geometric reviewer to project targets through the camera path and locate where framing breaks between key moments, then issuing bounded corrections before re-synthesis.

**Tools & method (≤3 sentences):** The pipeline consists of an agent that grounds instruction stages to dynamic targets, a compiler that connects selected views into a continuous camera sequence, and a geometric reviewer/correction loop. Evaluation uses the authors' new 4D-FilmIntent benchmark (160 videos, each with an explicit filming-intent task), scored on task fulfillment and synthesized video quality.

**Limitation (≤3 sentences):** The paper does not contain a dedicated limitations section. (Observed, not stated) The method depends on an underlying 4D view-synthesis/world-model backbone to render new views from a monocular recording, and the paper does not separately quantify how errors in that underlying renderer or in dynamic-target tracking affect final output quality.

---
## World As a Program: Programmable Spatial Reasoning for Multimodal LLMs
- **arXiv:** 2611.40532 · https://arxiv.org/abs/2611.40532
- **Submitted:** 2026-11-30
- **Authors:** Wenbin Wang, Xianlong Liu, Liang Ding, Mengya Han, Han Hu, Yong Luo, Bo Du, Pan Zhou
- **Qualifying affiliation(s):** Alibaba Group — Liang Ding
- **Categories:** cs.CV
- **Open release:** demo — project page at https://dreammr.github.io/WoRld-As-a-Program/ (no code/weights release stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper targets spatial reasoning in multimodal LLMs (MLLMs), which the authors say remains limited because current models rely on implicit, geometrically unconstrained representations, while explicit-geometry alternatives can produce incomplete or inaccurate object shapes. They propose WRAP ("World as a Program"), which builds candidate object point clouds from ordinary video via 3D reconstruction and exposes them as queryable "Grounded Variables" that an MLLM can select and reason over with executable programs. The authors report state-of-the-art accuracy gains on ReVSI (up to 5.2%) and higher IoU on EditRoom-DB (up to 35.3%) versus prior methods.

**Purpose (≤3 sentences):** The authors state that spatial evidence gathered from different views is not necessarily grounded in a single, globally consistent 3D representation in current MLLM pipelines, which they say can cause failures on tasks needing metric estimation, viewpoint-invariant relations, or cross-view consistency. WRAP is proposed to give MLLMs a persistent, addressable 3D scene state built from video, rather than relying on implicit internal representations.

**Breakthrough (≤3 sentences):** The authors report that the MLLM selects query-relevant "Grounded Variables" from tagged video frames (built on top of instance masks from SAM3, with geometry-based instance merging to handle SAM3 identity drift across long videos) and writes executable programs over their associated point-cloud geometry. They attribute their reported gains on ReVSI and EditRoom-DB to this programmable 3D representation for spatial reasoning and scene editing.

**Tools & method (≤3 sentences):** The pipeline reconstructs candidate object point clouds from ordinary video using recent 3D reconstruction techniques, uses SAM3 for instance segmentation with added geometry-based instance merging across frames, and lets the MLLM write programs over the resulting Grounded Variables. Evaluation benchmarks named are ReVSI and EditRoom-DB.

**Limitation (≤3 sentences):** The authors state that SAM3 "may fail to preserve instance identity over long videos, especially under long-term disappearance or multiple same-category instances," which is why they add geometry-based instance merging as a mitigation. In their stated future work, they say they aim to extend WRAP "toward richer 4D world representations," implying the current method is limited to static 3D scene representations.

---
## VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer
- **arXiv:** 2611.40463 · https://arxiv.org/abs/2611.40463
- **Submitted:** 2026-11-30
- **Authors:** Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao
- **Qualifying affiliation(s):** Tencent — all four authors (affiliation listed as "Tencent Video Solar System")
- **Categories:** cs.CV, cs.AI, cs.GR
- **Open release:** demo — project page at https://szy-young.github.io/vmedit (no code/weights release stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents VMEdit, a zero-shot framework for editing a person's motion in a video from a text instruction (e.g., changing timing, magnitude, or type of an action) while preserving appearance, scene, and unaffected motion. It avoids needing paired real-video editing data or a multi-stage inference pipeline by training on coarse visual proxies rendered from paired 3D motions, then transferring the learned editing to real video at inference via an auxiliary motion-guided video-generation task. The authors introduce a new benchmark, VMEBench, and report significantly better motion-editing accuracy than existing methods with competitive preservation of appearance and unedited motion.

**Purpose (≤3 sentences):** The authors state that instruction-based video motion editing is hard because paired real-video training data (same characters, scene, camera, and most actions, differing only in local motion attributes) is scarce. They note that an alternative — cascading separate feature-steering, 3D-retrieval, or multimodal-LLM-guided edits at inference — struggles with fine-grained human articulation or requires substantial user effort and multiple sequential models.

**Breakthrough (≤3 sentences):** The authors report that training on proxy supervision rendered from 3D motion pairs, bridged to real video via an auxiliary motion-guided generation task, lets the learned editing capability transfer to real videos without a cascaded inference pipeline. Proxy supervision itself is built via a "self-improving annotation agent" combining multimodal-LLM visual reasoning with 3D kinematic analysis. On VMEBench, the authors report VMEdit "significantly outperforms existing methods in motion editing accuracy while maintaining competitive preservation of visual appearance and unaffected motion."

**Tools & method (≤3 sentences):** The method pairs 3D motion data to render coarse visual proxies, an auxiliary motion-guided video-generation task to close the proxy-to-real domain gap, and a self-improving MLLM + 3D-kinematics annotation agent to build proxy supervision. Evaluation uses the authors' new VMEBench benchmark, and qualitative results include successive multi-round edits.

**Limitation (≤3 sentences):** The authors state that even advanced MLLMs "struggle with fine-grained visual motion perception," noting that camera-relative and body-relative reference frames are easily confused and periodic repetitions are hard to count under sparse observation — a constraint on their proxy-annotation process. They also state they leave exploring the proxy-to-real transfer paradigm "on broader tasks for future work."

---
## DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training
- **arXiv:** 2611.39651 · https://arxiv.org/abs/2611.39651
- **Submitted:** 2026-11-29
- **Authors:** Yitian Liu, Yuhao Wu, Weijie Shen, Zhixuan Liang, Congsheng Xu, Haotian Liang, Wenjie Xu, Sheng Zhang, Zhongshan Liu, Yinan Mao, Lei Xu, Xinping Guan, Ru Ying, Ran Zheng, Xiaokang Yang, Wenbo Ding, Yao Mu
- **Qualifying affiliation(s):** Baidu AI Cloud — Wenjie Xu, Sheng Zhang, Zhongshan Liu, Yinan Mao, Ran Zheng; FLAG: generic "borderline" lead on the original screen resolved to a confirmed Baidu affiliation, not borderline
- **Categories:** cs.RO
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents DFM-WAM, a 2.3B-parameter discrete world-action model for robot manipulation that pairs a 1.7B discrete flow-matching video expert with a 0.6B action expert, trained jointly. The authors report 95.35% success on LIBERO without embodied pretraining, and that embodied pretraining on a 557.9M-window corpus raises 50-task RoboTwin 2.0 success to 91.92%/91.02% (Full setting) and matches 5B-8B continuous world-action models while outperforming pi-0.5 on real-world ALOHA trials (82.7% vs. 75.3% average cumulative stage success rate). Online RL with their derived importance-sampling ratios further raises LIBERO success to 99.7%.

**Purpose (≤3 sentences):** The authors state that prior World-Action Models (WAMs) use training-time future-visual supervision to learn action-relevant dynamics for robot manipulation, but rely on continuous formulations for both video backbone and action head, even as discrete video generators are "rapidly advancing" — a gap DFM-WAM is built to close with a fully discrete formulation.

**Breakthrough (≤3 sentences):** The authors report three findings they attribute to their design: (1) a generic discrete video prior transfers directly to control (95.35% on LIBERO with no embodied pretraining); (2) formulating multi-step discrete flow-matching inference on a "proposal-augmented path" yields exact importance-sampling ratios via what they call "metric-kernel cancellation," enabling online RL that raises LIBERO success to 99.7% and RoboTwin eight-task success from 83.25% to 92.97%; and (3) combining dense visual-change-consistency rewards with sparse task rewards lets a single PPO objective jointly optimize both video and action experts without explicit future-frame generation, reaching 93.75% on RoboTwin.

**Tools & method (≤3 sentences):** The model combines a 1.7B discrete flow-matching video expert and a 0.6B action expert trained with a shared cross-entropy loss, evaluated on LIBERO, RoboTwin 2.0 (50-task and 8-task subsets), and real-world ALOHA bimanual hardware. The authors acknowledge the Baidu AI Cloud Baige Team and the Baidu AIHC platform for training acceleration and low-latency inference used in the work.

**Limitation (≤3 sentences):** The paper does not contain a dedicated limitations section. (Observed, not stated) The authors' strongest comparative numbers are on simulated benchmarks (LIBERO, RoboTwin); only one real-world comparison against pi-0.5 on ALOHA is reported, and the paper does not discuss failure modes or generalization beyond the tested task sets.

Near-misses dropped from this batch are listed below; a verification pass (arXiv abstract page + HTML author/affiliation block) was completed for all 15 candidates in this batch before inclusion.

# Near-misses
- 2611.41540 · RealMobility-117K: A Realistic Articulated Object Dataset via Aligning Video Motion with 3D Generation · on-topic (3D asset generation) but all author affiliations (Shenzhen Loop Area Institute, University of Hong Kong, D-Robotics, Horizon Robotics, Tsinghua, Sun Yat-sen, HKUST(GZ)) are academic or autonomous-driving/robotics startups not on the tracked list or clearly comparable to it; generic "borderline" lead did not resolve to a qualifying company.
- 2611.41524 · GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation · affiliations are HKUST, Tsinghua, and DeepRoute.AI (an autonomous-driving startup, not a tracked or clearly comparable company); the "Alibaba" lead did not appear in the author/affiliation block (an "NVIDIA" mention in the text was a GPU-hardware reference, not an affiliation).
- 2611.41502 · SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning · off-topic: robotics manipulation data-scaling/sim-to-real benchmark paper with no clear 3D-generation, world-model, character-animation, or game-engine framing.
- 2611.41197 · GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References · off-topic: multi-person identity-preserving video generation benchmark, not framed as 3D, world models, character animation, or game engines.
- 2612.00084 · DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production · off-topic: agentic video-production pipeline for short dramas, not 3D/world-model/character-animation/game-engine content.
- 2611.40848 · ClayBench: Evaluating Text-to-Clay-to-Video Generation · purely academic (HKUST MMLab, Stanford University), no industry co-author; the "Kuaishou" lead did not appear in the author/affiliation block.
- 2611.40827 · KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control · off-topic: model-quantization/systems paper for diffusion models, not 3D/world-model/character-animation/game-engine content.
- 2611.40670 · SGG: Semantically Grounded Generation for Referring Video Object Segmentation · off-topic: referring video object segmentation, not 3D/world-model/character-animation/game-engine content.
- 2611.40556 · DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes · affiliations are HKUST and DeepRoute.AI (autonomous-driving startup, not a tracked or clearly comparable company); the "Alibaba" lead did not appear in the author/affiliation block.
- 2611.40248 · Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking · off-topic: humanoid-robot teleoperation/whole-body motion-tracking paper; despite a cs.GR category tag and a passing compatibility note about the world-model-based SuperMimic training recipe, the paper's core contribution is robot teleoperation control, not 3D/world-model/character-animation/game-engine research.
