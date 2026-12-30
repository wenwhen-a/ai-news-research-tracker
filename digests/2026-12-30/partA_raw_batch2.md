## CompWorld: Compositional Action Control for Interactive Video World Models
- **arXiv:** 2612.46951 · https://arxiv.org/abs/2612.46951
- **Submitted:** 2026-12-29
- **Authors:** Xuyuan Xiong, Jiwen Yu, Yao Lai, Xintao Wang, Pengfei Wan, Xihui Liu
- **Qualifying affiliation(s):** Kuaishou/KlingAI Research — Xuyuan Xiong (internship at KlingAI Research), Xintao Wang, Pengfei Wan
- **Categories:** cs.CV
- **Open release:** none found (no project page/code link to the authors' own repo identified)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** CompWorld maps heterogeneous action inputs (keyboard, mouse, camera pose, robot-arm trajectories) into a unified, text-aligned action space, using the pretrained text space of a video generator as the shared conditioning interface while still passing raw actions as precise inputs. Type-specific encoders convert available controls into action tokens, with learned placeholders standing in for missing control types, and an Action-to-Text Fusion step lets text tokens attend to action tokens before conditioning the generator via frozen cross-attention.
**Purpose (≤3 sentences):** Existing interactive world models train separate modules per action type in isolated representations, making it hard to compose action types (e.g. keyboard + camera, or robot arm + camera) without paired training data covering those combinations. CompWorld aims to support novel action-type compositions at inference without requiring such paired data.
**Breakthrough (≤3 sentences):** The authors report that CompWorld improves compositional action-following and video quality over FrameInject, TokenConcat, and GameFactory baselines on two compositional benchmarks (keyboard+camera-pose, and robot-arm+camera-pose) where those action pairs never co-occur in training.
**Tools & method (≤3 sentences):** Evaluated on single-action-control subsets using an internal 1B model and Wan2.1-1.3B as base video generators, plus two held-out compositional benchmarks. Method relies on a frozen cross-attention conditioning pathway borrowed from the video generator's pretrained text-conditioning interface.
**Limitation (≤3 sentences):** (observed, not stated) The WebFetch-derived summary did not surface explicit stated limitations; this should be checked against the full PDF/HTML text if more detail is needed.

## FlashLVSM: Towards Real-Time View Synthesis with Scalable Transformers
- **arXiv:** 2612.46632 · https://arxiv.org/abs/2612.46632
- **Submitted:** 2026-12-29
- **Authors:** Younggeun Lee, Byeonghyeon Lee, Seungtae Nam, Seungryong Lee, Jungwoo Kim, Woonho Ko, Solgil Oh, Jiaolong Yang, Eunbyung Park
- **Qualifying affiliation(s):** Microsoft Research — Jiaolong Yang (also listed with CJ 4DPLEX)
- **Categories:** cs.CV
- **Open release:** demo/project page — https://younggeun-l.github.io/flashlvsm/
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** FlashLVSM is a view-synthesis transformer whose rendering cost stays constant as the number of source views grows, achieved via a richer latent representation enabling a lightweight decoder, independent encoding of source-view groups with per-target-view retrieval of the most relevant group, target-conditioned source-token pruning, and mixed-precision inference.
**Purpose (≤3 sentences):** Prior large view-synthesis transformers scale poorly in rendering cost as the number of input source views increases, limiting real-time use.
**Breakthrough (≤3 sentences):** The authors report 188 FPS at 256×256 resolution on a consumer GPU, with speed held constant from 32 to 256 input views — over 100× faster than LagerNVS at 256 views — while achieving up to 7.84 dB higher PSNR.
**Tools & method (≤3 sentences):** Method combines grouped independent source-view encoding, target-relevant group retrieval, token pruning, and mixed-precision inference; benchmarked against LagerNVS across varying numbers of input views.
**Limitation (≤3 sentences):** (observed, not stated) Specific stated limitations were not surfaced in the fetched summary.

## StrokeForm: Language-Guided, Kinematics-Grounded Co-Speech Gesture Generation
- **arXiv:** 2612.46211 · https://arxiv.org/abs/2612.46211
- **Submitted:** 2026-12-29
- **Authors:** Jingchuan Hu, Hongyun Yu, Gaige Wang, Jianchuan Chen, Zhiwen Chen, Chengfei Lv
- **Qualifying affiliation(s):** Alibaba Group — all authors (Taobao3D Team, Alibaba Group)
- **Categories:** cs.GR
- **Open release:** project page — https://pixelai-team.github.io/TaoGesture
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** StrokeForm connects language-based gesture-form planning to kinematics-grounded motion generation via a fixed set of motion tokens representing arm positions, palm orientations, and handshapes. An adapted language model links a gesture form to a word/phrase in speech and schedules the gesture's stroke peak within that span (or users can specify gesture events directly), and a speech-conditioned masked infiller fills in the surrounding motion around these anchors, with phase conditioning guiding motion at the scheduled peak.
**Purpose (≤3 sentences):** The paper targets controllable co-speech gesture generation for character animation, allowing explicit specification and editing of gesture form while keeping speech and timing fixed.
**Breakthrough (≤3 sentences):** The authors report that the planner-guided StrokeForm-VQ variant achieves the highest mean semantic matching score among evaluated generators on the BEAT2 dataset.
**Tools & method (≤3 sentences):** Evaluated on the BEAT2 co-speech gesture dataset; method uses a tokenizer mapping arm/palm/handshape configurations to stroke tokens plus a masked motion infiller conditioned on speech and phase.
**Limitation (≤3 sentences):** (observed, not stated) Specific stated limitations were not surfaced in the fetched summary.

## Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft
- **arXiv:** 2612.46165 · https://arxiv.org/abs/2612.46165
- **Submitted:** 2026-12-29
- **Authors:** Hang Yin, Zongwei Huo, Junfu Pu, Guangzhi Wang, Xiaodong Cun, Xin Li, Ying Shan, Junchi Yan
- **Qualifying affiliation(s):** Tencent (ARC Lab) — Xiaodong Cun (affiliation note lists Shanghai Jiao Tong University, SII, Tencent ARC Lab, Great Bay University)
- **Categories:** cs.CV (primary), cs.AI (cross-list)
- **Open release:** none found (no distinct project/code page identified beyond a citation to an unrelated oasis-model.github.io)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes a shared set of discrete tokens for both visual frames and controls in Minecraft game agents, built on a pretrained visual tokenizer that modulates image features with action information before quantization so both the frame and its controls can be recovered from the same tokens. Compression uses a convolutional branch producing a smaller spatial grid, followed by a frozen branch plus a Q-Former branch adding global context via residual correction, supporting 2× and 4× compression.
**Purpose (≤3 sentences):** Existing discrete autoregressive world models for Minecraft produce long token sequences that slow generation and keep image/action tokens separate, complicating parallel decoding and limiting real-time use.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art visual prediction quality at 2× compression with comparable action accuracy among evaluated methods, and with spatiotemporal diagonal decoding reach 14.5 FPS (2× compression) and 18.6 FPS (4× compression), approaching a 20 FPS real-time streaming target.
**Tools & method (≤3 sentences):** Evaluated on Minecraft gameplay data; method combines action-conditioned feature modulation, a compressing convolutional branch, and a Q-Former residual-correction branch on top of a pretrained visual tokenizer.
**Limitation (≤3 sentences):** (observed, not stated) The method still falls short of the stated 20 FPS real-time target at the higher-quality 2× compression setting.

## Compile, Don't Render: Direct Video Generation from 3D Scene Code
- **arXiv:** 2612.45812 · https://arxiv.org/abs/2612.45812
- **Submitted:** 2026-12-29
- **Authors:** Yanwei Huang, Mingxuan Zhu, Minghui Guo, Xinyu Liu, Shujie Li, Shiyuan Liu, Arpit Narechania, Yuanxing Zhang
- **Qualifying affiliation(s):** Kuaishou/KlingAI Research — Yanwei Huang, Mingxuan Zhu, Minghui Guo, Xinyu Liu, Shujie Li, Shiyuan Liu, Yuanxing Zhang
- **Categories:** cs.CV
- **Open release:** project page — https://code-video-model.github.io/ (tech report link found; no separate code/weights repo identified)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper introduces a method (referred to in the abstract page as PROFIT) that generates video directly from executable 3D scene code (e.g. Blender/Three.js scripts) without rendering an intermediate proxy video, instead compiling the code into per-frame geometry, scene attributes, and a 3D floor grid, then using a 3D encoder to map these into the video backbone's reference latent space. The video DiT backbone stays frozen, with fine-tuning on real videos adjusting predicted latents for trajectory accuracy, scene structure, and visual quality.
**Purpose (≤3 sentences):** Standard 3D-conditioned video generation pipelines render a textureless 3D proxy video and encode it with a video VAE, which adds computational overhead and creates a visual mismatch with real footage; this work avoids that intermediate rendering step.
**Breakthrough (≤3 sentences):** The authors report that conditioning is 42–240× faster than using rendered textureless 3D proxies, end-to-end generation is 1.11–1.57× faster (with further gains from early-step injection), and across two backbones the method outperforms native generation on compositional, physics, trajectory, and multi-shot benchmarks while matching or exceeding rendered-3D-proxy approaches in motion alignment and visual quality.
**Tools & method (≤3 sentences):** Method takes executable 3D scene code (Blender/Three.js) as input, compiles it to geometry/attributes/floor-grid, and injects via a 3D encoder into a frozen video DiT's latent space, fine-tuned on real video data; evaluated across two video-generation backbones on compositional, physics, trajectory, and multi-shot benchmarks.
**Limitation (≤3 sentences):** (observed, not stated) Specific stated limitations were not surfaced in the fetched summary.

## Open-World Video World Models: A Benchmark for Novel Object Identity Consistency
- **arXiv:** 2612.45474 · https://arxiv.org/abs/2612.45474
- **Submitted:** 2026-12-28
- **Authors:** Amol Harsh, Jean Lahoud, Rao Muhammad Anwer, Hisham Cholakkal, Vineeth N Balasubramanian, Salman Khan, Fahad Shahbaz Khan
- **Qualifying affiliation(s):** Microsoft Research India — Vineeth N Balasubramanian
- **Categories:** cs.CV
- **Open release:** code + dataset — https://github.com/AmolHarsh/open-world-wm, dataset on Hugging Face (amolharsh/OpenWorldWM_Dataset); project page https://amolharsh.github.io/open-world-wm/
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper builds a benchmark pairing familiar and unfamiliar objects, where video world models must orbit 360° around an object from a single image and caption while preserving object identity as the camera moves. Two metrics are introduced — Reference-View Fidelity (vs. ground truth) and Expected-View Fidelity (vs. predefined expectations) — and a training-free 3D guidance method is proposed that synthesizes unseen views, lifts them to a 3D asset, and uses that asset to condition the model.
**Purpose (≤3 sentences):** Video world models used as simulators for robotics, driving, and content creation must keep object identity consistent under camera motion, which the authors show is especially hard for objects unlike the training distribution ("unfamiliar" objects).
**Breakthrough (≤3 sentences):** Across five open-weight models, the authors report a "familiarity gap": background is preserved in 90% of reached views but the object only in 38%. Their training-free 3D-guidance method raises Reference-View Fidelity from 26.3 to 59.2 and Expected-View Fidelity from 29.9 to 76.4 on over 100 failure cases.
**Tools & method (≤3 sentences):** Evaluates five open-weight video world models on a new benchmark of familiar vs. unfamiliar objects under 360° camera orbits; proposed fix uses novel-view synthesis plus 3D asset lifting for conditioning. Benchmark, code, and dataset are released publicly.
**Limitation (≤3 sentences):** (observed, not stated) Specific stated limitations were not surfaced in the fetched summary.

## YiMu: Real-Time Interactive Audiovisual Avatar Generation
- **arXiv:** 2612.45409 · https://arxiv.org/abs/2612.45409
- **Submitted:** 2026-12-28
- **Authors:** Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen
- **Qualifying affiliation(s):** Huawei Research — Rui Liu (Project Sponsor), Yuhao Liu (Project Leader), Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang. **FLAG: borderline** (Huawei is on the borderline/flag list). Note: "MiniMax-H3" is used only as the backbone model being adapted, not an author affiliation.
- **Categories:** cs.CV (primary), cs.AI, cs.HC, cs.MM
- **Open release:** none found (no distinct own code/weights/demo repo identified; links found were to third-party model cards: MiniMax-H3, SenseNova-Realita, aesthetic-predictor)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** YiMu v1 is a real-time audiovisual avatar model that, from a reference image, a voice sample, and streamed text instructions, generates speech and video together, letting users choose the avatar's voice, direct speech/body movement, define object interactions, and edit the scene mid-generation. The team converts the MiniMax-H3 backbone from bidirectional to causal autoregressive generation via two teacher-forcing stages (general videos, then avatar videos with time-aligned speech/action/edit labels), then applies causal ODE distillation plus windowed distribution-matching distillation over long rollouts.
**Purpose (≤3 sentences):** The paper targets real-time, streaming interactive video generation for audiovisual avatars that must respond to a continuous stream of control signals while remaining temporally consistent over long rollouts.
**Breakthrough (≤3 sentences):** The authors report competitive visual quality, audio-video sync, and instruction following on minute-long interactive scenarios, and streaming of 768p video at 24 fps with a 900 ms time-to-first-token using parallel execution and low-precision inference.
**Tools & method (≤3 sentences):** Built on the MiniMax-H3 video backbone; uses two-stage teacher forcing, causal ODE distillation for few-step sampling, and windowed distribution-matching distillation to limit error buildup over long rollouts.
**Limitation (≤3 sentences):** The authors state they plan to extend the YiMu family to camera- and action-controlled streaming video, implying the current v1 does not yet support those controls.

# Near-misses

- 2612.46056 · Can Embodied Agents Proactively Take Socially Appropriate Actions? · off-topic: paper is about VLM-controlled humanoid agents' social responsiveness in household scenarios (EmbSocialBench), not 3D/world-models/character-animation/game-engines. Industry affiliation is real (NVIDIA — Ryo Hachiuma, Liwei Jiang, Yu-Chiang Frank Wang, Yusuke Hirota), but topic does not qualify.
- 2612.45857 · ActRehearse · no qualifying industry affiliation — author affiliations are Zhejiang University and Li Auto Inc. (an automotive company not on the qualified or borderline/flag lists); "MiniMax H3" is used only as one of two video generators evaluated against, not an author affiliation.
- 2612.45446 · Sol-Attn2 · industry affiliation is real (NVIDIA — all authors incl. Zhiyu Cheng, Zeke Xie, Song Han, Enze Xie), but judged off-topic: the paper is a generic attention-sparsification + 4-bit-quantization kernel/systems optimization for Diffusion Transformer inference speed (video/image generation acceleration), not itself a 3D/world-model/character-animation/game-engine research contribution; "MiniMax H3" appears only as a workload used to report speedup numbers.
