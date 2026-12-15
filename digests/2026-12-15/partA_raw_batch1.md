## Just-in-Time Worlds: An Agentic World Model That Grows Where You Go
- **arXiv:** 2612.22951 · https://arxiv.org/abs/2612.22951
- **Submitted:** 2026-12-14
- **Authors:** Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen
- **Qualifying affiliation(s):** Tencent — Ying Shan (Tencent ARC Lab); footnote states "Work done during Canyu Zhao's internship at Tencent ARC Lab." Other authors list Zhejiang University / Nanjing University.
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** code (https://github.com/volcverse/JiT-World) and demo/project page (https://volcverse.github.io/JiT-World)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes JiT-World, an "agentic world model" that builds a virtual world on demand as the user explores it, rather than being fully authored in advance. It connects coding agents (which specify object-level 3D boxes and NPC programs) with a streaming video model (which renders detailed geometry, appearance, and motion from those boxes). The system keeps the world persistent and evolving even outside the user's current view.

**Purpose (≤3 sentences):** The authors target a gap where video models generate realistic detail but keep no explicit world state, while coding agents can maintain explicit world state but cannot model every surface and motion in real time. They want new regions ready before the user arrives, interactions that persist, and dynamics that continue off-screen, without the slow, costly proxies (e.g., coarse meshes) that prior approaches need.

**Breakthrough (≤3 sentences):** The authors report that JiT-World is the first system to combine on-demand world construction, persistent user/NPC interaction, and out-of-sight dynamics within one continuously explorable world, which they state neither video models nor coding agents achieve alone. They also claim the video model can be trained on in-the-wild videos using tracked 2D box projections, avoiding expensive 3D annotation or scene reconstruction.

**Tools & method (≤3 sentences):** Coding agents build 3D boxes and scripts for NPCs on demand; a "world engine" executes these and projects the boxes into 2D under the user's current camera. A streaming video model then generates each video clip conditioned on the current 2D boxes plus past clips retrieved by camera pose. Because 2D box projections can be tracked in ordinary videos, training avoids needing paired 3D-annotated data.

**Limitation (≤3 sentences):** The authors state that limited compute resources constrained the scale of their video model training, which they say contributes to imperfections in appearance and fine-grained motion. They also note that fine interactions depend on how well agents specify object-level intent, so the generated video inherits limitations from agent-built geometry.

## Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning
- **arXiv:** 2612.22924 · https://arxiv.org/abs/2612.22924
- **Submitted:** 2026-12-14
- **Authors:** Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman
- **Qualifying affiliation(s):** Meta — Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Peter Kontschieder, Peter Hedman (Meta Reality Labs); Khiem Vuong and Nikhil Keetha are listed with both Carnegie Mellon University and Meta Reality Labs.
- **Categories:** cs.CV
- **Open release:** demo/project page (https://facebookresearch.github.io/surround/); no code or weights link found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents Surround, a method that generates camera-controllable 360° video from a variable number of unordered perspective photos by fine-tuning a pretrained video diffusion model. It conditions on point-cloud renders (rather than ray encodings) for more accurate camera control, and also uses the input images directly as appearance context. The authors further distill the model into a few-step autoregressive generator for long, streaming 360° video.

**Purpose (≤3 sentences):** The authors address the limitation that existing novel-view synthesis methods combine 3D reconstruction with video diffusion but only produce narrow-field-of-view perspective video, while current 360° generators either only do panoramic outpainting or require a panorama as input (so they can't take multiple unordered perspective photos). They want immersive, camera-controllable 360° exploration of real-world scenes from sparse, unordered input views.

**Breakthrough (≤3 sentences):** The authors report that Surround outperforms both perspective novel-view-synthesis methods and existing 360° generative methods in video quality and camera control, and that it produces temporally consistent video because it generates the whole scene at once. They also report that videos generated by Surround yield better 3D Gaussian Splatting reconstructions than those from perspective methods, and that the distilled version streams 360° video at up to 6.8 FPS with a small, fixed-size cache.

**Tools & method (≤3 sentences):** Surround fine-tunes a pretrained video diffusion model, conditioning on point-cloud renders from 3D reconstruction (which stay populated even as the camera leaves the original input field of view, unlike perspective renders) plus the original input images for appearance detail. It is then distilled into a few-step autoregressive generator for long streaming video. Generated videos can also be reconstructed into 3D Gaussian Splatting scenes when an explicit 3D representation is needed.

**Limitation (≤3 sentences):** The authors state that Surround relies on reconstructed 3D geometry, so reconstruction errors can propagate into the generated video, and that generating 360° video is much more expensive than perspective video, especially at high resolution. They also note their fixed-size cache may fail to preserve regions that stay occluded for a long time, which they suggest could be addressed by feeding generated video back into the 3D representation.

## Reshaping RoPE Phase of Sink Frames for Consistent Autoregressive Video Generation
- **arXiv:** 2612.21777 · https://arxiv.org/abs/2612.21777
- **Submitted:** 2026-12-14
- **Authors:** Shuai Ma, Lei Tu, Nanxing Hu, Hongyu Li, Zhuoliang Kang, Xiaoming Wei, Guoliang Kang
- **Qualifying affiliation(s):** Meituan — Hongyu Li, Zhuoliang Kang, Xiaoming Wei (all listed as corresponding authors). FLAG: borderline (Meituan is a large Chinese tech company doing AI research but is not on the primary tracked-company list). Other authors are affiliated with Beihang University.
- **Categories:** cs.CV
- **Open release:** none found
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies "sink collapse," a failure mode in autoregressive video generation where sink frames (added to preserve long-horizon consistency) cause generated content to abruptly revert to the sink content at certain times. The authors trace this to attention heads collectively over-attending to sink frames as temporal RoPE (rotary position embedding) phases evolve, and formulate mitigation as a minimax optimization over head-aggregated query-sink attention. They propose "RePhase RoPE," which reshapes high-frequency RoPE phases per head and repeats the lowest frequency across remaining components.

**Purpose (≤3 sentences):** The authors aim to fix a specific quality/consistency failure in long-horizon autoregressive video generation that prior heuristic RoPE adjustments only partially solved, either leaving collapse incomplete or degrading generation quality/consistency. They want a principled, training-free way to eliminate sink collapse while preserving or improving video quality and long-horizon consistency.

**Breakthrough (≤3 sentences):** The authors report that two empirical observations (sink-frame query/key angles staying consistent across heads and time without RoPE, and query norms varying little over time) make their minimax objective tractable to solve in closed form. They claim their resulting method, RePhase RoPE, eliminates sink collapse entirely while improving generation quality and consistency, outperforming previous state-of-the-art mitigation methods.

**Tools & method (≤3 sentences):** The method is training-free and applies only to RoPE encoding at inference: for high-frequency temporal RoPE components, it constructs head-specific phase offsets to reshape sink-frame key phases to the derived optimum of the minimax objective; for low-frequency components, it repeats the lowest temporal frequency. The authors evaluate it against prior state-of-the-art autoregressive video generation consistency methods, including comparisons noted against a method called "LongLive" in the appendix.

**Limitation (≤3 sentences):** (not stated by the authors) — the abstract, conclusion, and available HTML text contain no explicit statement of limitations for this method.

# Near-misses
- 2612.22953 · Provenance Tracing for World Models: Was This Agent Trained in My World Model? · no qualifying industry affiliation (authors affiliated with CISPA Helmholtz Center, TU Munich, Fraunhofer AISEC, Munich Center for Machine Learning — all academic/research institutes, no tracked company)
- 2612.22742 · HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining · off-topic: the paper is about single-image deraining (image restoration); it borrows 2D Gaussian splatting as a rendering technique for rain streaks but is not a 3D reconstruction/generation, world-model, character-animation, or game-engine paper
- 2612.22592 · ShinySDF: Neural Surface Rendering for Anisotropic Reflectance · no qualifying industry affiliation (authors affiliated with Eurecat research center, Universitat Pompeu Fabra, Serra Húnter programme, University of Vic — all academic/non-profit research institutes, no tracked company)
- 2612.22378 · MRAS-WM: Test-Time Adaptation of Frozen World Models for Predictive Action Selection · no qualifying industry affiliation (both authors affiliated solely with Keio University)
- 2612.22347 · Code-as-VAE: Executable Program Latents for Video Reconstruction · off-topic: the paper's core contribution is a video codec/compression method (executable program latents as a substitute for codecs/VAEs), not 3D, world models, character animation, or game engines
- 2612.22103 · VGGM-Nexus: Unified Visual Geometry-Grounded Model · no qualifying industry affiliation (five of six authors are University of Oxford Visual Geometry Group; the sixth, Eldar Insafutdinov, is listed with a current affiliation of "FAR, Amazon" but a footnote states the work was done while at Oxford, so Amazon is not a research-performing affiliation for this paper)
- 2612.21869 · RACE: Refresh-Anchored Cache for Diffusion Acceleration · off-topic: a general diffusion-sampling acceleration/caching technique (tested on FLUX.1-dev, Wan 2.1, HunyuanVideo, MiniMax-H3), not specific to 3D, world models, character animation, or game engines
- 2612.21739 · STREAM-Nav: Two-Stage Route-Guided Generation of Whole-Body Motion for Humanoid Navigation in Dynamic Crowds · no qualifying industry affiliation (authors affiliated with Beijing Institute of Technology, Shenzhen Loop Area Institute, Shenzhen University, and Sun Yat-sen University — all academic)
- 2612.21736 · RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination · no qualifying industry affiliation (authors affiliated with University of Chinese Academy of Sciences, Shenyang Institute of Automation (CAS), Nanyang Technological University, and Zhongguancun Laboratory — all academic/national-lab institutions, no tracked company)
- 2612.21682 · Hot-Swapping On-Screen Content in Streaming Video Generation · no qualifying industry affiliation (authors affiliated with Zhejiang University and Fudan University — all academic)

<!-- double-verified: yes -->
