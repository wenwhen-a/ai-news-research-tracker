## Control Delayed, Not Denied: Low-Latency Video World Models with Speculative Camera Conditioning and Late-Arrival Correction
- **arXiv:** 2612.38546 · https://arxiv.org/abs/2612.38546
- **Submitted:** 2026-12-23
- **Authors:** Haolin Lu, Yanni Zhang, Jinxu Xiang, Hanlei Guo, Haodong Li, Alan Zhao, Ran Zhang
- **Qualifying affiliation(s):** Tencent — Yanni Zhang, Jinxu Xiang, Hanlei Guo, Alan Zhao, Ran Zhang (per email-domain evidence in the HTML author block; other co-authors appear affiliated with a university)
- **Categories:** cs.CV
- **Open release:** none (no project page, code, or weights link found in the paper)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Video world models can generate video at real-time throughput, but the authors show this does not guarantee low latency between a user's control input and its effect on screen, because pipelines still wait for the full input before denoising starts. They propose starting denoising with speculated/predicted camera controls and correcting the intermediate latents once the real input arrives. Combined with infinite-homography warping and a modified DMD post-training step, this jointly handles camera correction and denoising.

**Purpose (≤3 sentences):** The paper targets the input-to-output latency gap in interactive, camera-controllable video world models — a bottleneck distinct from frame-generation throughput. It aims to let users steer a generated video's camera in near real time without waiting for full input-processing latency on top of denoising.

**Breakthrough (≤3 sentences):** Applied to Self-Forcing (SF-K4) and Rolling-Forcing (RF-B1) on a single (unnamed) GPU, the authors report input-to-latent latency drops from 1,207→730 ms (1.65×, max) and 920→452 ms (2.04×, mean) for SF-K4, and 1,089→181 ms (6.01×, mean) for RF-B1, with FPS reductions of only 5.6% and 4.9% respectively. They report comparable camera-pose accuracy (ViPE rotation/translation error) and visual quality (FID/FVD) versus a ground-truth-camera baseline.

**Tools & method (≤3 sentences):** The method fine-tuned on 666,551 clips sampled from the SolarWM training aggregate (sources including DL3DV-10k, MiraData, Sekai, SpatialVID, MultiCamVideo, OmniWorld, MIND), with a camera predictor trained on 44,737 trajectories from the same pool, training on 8 GPUs and evaluation on 250 held-out 5–15s clips at 480×864/16FPS. Latency benchmarks were run on a single (unnamed) GPU.

**Limitation (≤3 sentences):** The authors note large camera corrections (e.g. an 18° correction) can duplicate or displace foreground characters, and newly exposed regions may receive insufficient denoising. Larger block sizes reduce camera accuracy and visual quality, creating an efficiency–quality trade-off; the method is scoped to camera conditioning only (other control signals are discussed but untested), and VAE decoding time is excluded from the reported latency numbers.

## EverMem: Online Updating and Evolving World States for Long Video Generation
- **arXiv:** 2612.37775 · https://arxiv.org/abs/2612.37775
- **Submitted:** 2026-12-22
- **Authors:** Yukai Shi, Xiaohang Zhan, Soo Ye Kim, Hyeonho Jeong, Yao-Chih Lee, Yijun Li, Yan Kang, Ding Liu, Zhe Lin, Heung-Yeung Shum, Yuqian Zhou
- **Qualifying affiliation(s):** Adobe Research — author block lists "Tsinghua University / Adobe Research" jointly for both author groups (per-person mapping not separated on the page; one footnote indicates part of the work was done "during internship at Adobe")
- **Categories:** cs.CV
- **Open release:** none (project page at https://shiyukai26.github.io/EverMem_page/ shows "Code" and "Benchmark" buttons both labeled "Open-source approval pending"; demo videos are embedded on the page itself)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** EverMem is an online memory framework for multi-shot long-video generation that keeps track of both on-screen visible changes and off-screen ("out of sight") world evolution across repeated scene revisits. A graph memory stores visual references and textual state descriptions for characters/scenes and their relationships, updated after each generated clip, while agent-guided auxiliary video rollouts advance the unobserved parts of the world so later clips condition on both visible and off-screen state. The authors introduce Revisit-Bench (64 narratives, 768 shots) to evaluate this behavior.

**Purpose (≤3 sentences):** The paper addresses persistence and causal consistency in long-video generation: previously established changes should be preserved, while processes that continue off-screen should still evolve, which prior keyframe- or global-reference-memory schemes fail to do jointly.

**Breakthrough (≤3 sentences):** The authors report, on MiniMax-H3 over the "All" subset of Revisit-Bench, higher scores than StoryEngine and MovieAgent baselines on identity/edit-consistency metrics (e.g. Edit-R 0.905 vs. 0.742/0.474; ID-Loc 0.924 vs. 0.772/0.207; OES-Ctrl 0.901 vs. 0.734/0.328), and higher ID-Avg on the third-party ST-Bench (0.705 vs. 0.488/0.333).

**Tools & method (≤3 sentences):** Experiments used MiniMax-H3 as the main video generator (with Wan2.2 in an appendix), local model deployment on NVIDIA A100 GPUs, and per-shot timing measured on eight NVIDIA A100 80GB GPUs; the authors report a runtime of 679s per shot, about 16% more than StoryEngine's 584s.

**Limitation (≤3 sentences):** The paper has no dedicated "Limitations" section; in the Conclusion's future-work discussion the authors flag a need for more flexible tool orchestration and untextured 3D proxy models to strengthen spatial consistency. In the body they note their Intra-Cons metric can penalize legitimate motion, that image-based state evolution trades off dynamic-process rendering against preserving fine object appearance, and that their memory design has a higher runtime cost than StoryEngine.

# Near-misses
- 2612.38455 · ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS · affiliation unverifiable: no HTML version (abs page gives only author names, no institutions; arxiv.org/html/2612.38455 and /v2 both 404)
- 2612.38337 · KDA: Kernel Design Agents · off-topic: GPU kernel design / code-optimization agents for LLM inference serving, not 3D content, world models, character animation, or game engines (NVIDIA affiliation confirmed but topic excluded)
- 2612.38309 · Seeing through the instrument: Online reconstruction of occluded 3D surgical scenes via tracking-guided multimodal inpainting · off-topic: medical/surgical imaging, and no qualifying industry affiliation found (authors affiliated only with Harbin Institute of Technology)
- 2612.38307 · MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation · no qualifying industry affiliation found (authors affiliated with Academia Sinica and Johns Hopkins University only; AMD is credited only as a compute/university-program acknowledgment, not an author affiliation)
- 2612.38306 · WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model · off-topic: robot-use/manipulation agent control, not games/3D-content/animation; also no qualifying industry affiliation found (Shanghai Jiao Tong University, National University of Singapore, National University of Defense Technology, Shanghai Innovation Institute — all academic)
- 2612.38163 · Litchi: A Multiscale Agentic Simulator for Physical AI · affiliation unverifiable: no HTML version (arxiv.org/html/2612.38163 and /v1 both 404; PDF exists but is not used as a fallback per verification rules)
- 2612.37900 · Spectral Latent World Models for Cadence-Flexible Planning · off-topic: pure robotics planning/control (evaluated on Push-T, Reacher, Two-Room, OGBench-Cube via sampling-based MPC/CEM), not connected to games/3D-world-modeling/animation/video generation, despite confirmed Amazon Web Services affiliation for all authors

Verification: each paper's arXiv abstract page (v1 date, authors, categories, withdrawal status) and HTML page (author affiliations, abstract, numbers) were fetched directly; both qualified papers were double-checked against their HTML full text for the numbers and limitations reported above.
