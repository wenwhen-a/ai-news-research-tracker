## Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation
- **arXiv:** 2612.45392 · https://arxiv.org/abs/2612.45392
- **Submitted:** 2026-12-28
- **Authors:** Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han
- **Qualifying affiliation(s):** Google DeepMind (work on the paper done during an internship at Google DeepMind, per author footnote; other affiliations: University of Oxford, Shanghai Jiao Tong University)
- **Categories:** cs.CV
- **Open release:** none (project page only: https://jzr99.github.io/Evo4D/)

**Summary (≤3 sentences):** Camera-controlled video generators break down when objects or actions leave the frame because they only cache past observations instead of modeling a persistent world. Evo4D represents the scene explicitly as an executable 4D program in Blender, with a coding agent reconstructing/extending the scene and a critic agent auditing the result. Virtual cameras render the verified scene into proxy videos that an off-the-shelf video model turns into photorealistic footage.
**Purpose (≤3 sentences):** To let camera-controlled video generation remain spatially and physically consistent even for content that temporarily leaves the camera's view (off-screen motion), without training a new video model.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art results on STEVO-Bench and their own new GloMo-Bench (a benchmark for off-screen object motion in single- and multi-view settings), using only off-the-shelf models combined agentically.
**Tools & method (≤3 sentences):** A coding agent builds/evolves a 4D Blender program (scene geometry, motion, physics); a critic agent reviews and sends failures back for revision; verified scenes are rendered by virtual cameras into proxy video and passed to an off-the-shelf video diffusion model for photorealistic output.
**Limitation (≤3 sentences):** The paper does not state whether GloMo-Bench will be publicly released, and only a project page (no code/weights) is currently linked.

## Reelvolve: Recursively Self-Evolving Code-Video Agents
- **arXiv:** 2612.45391 · https://arxiv.org/abs/2612.45391
- **Submitted:** 2026-12-28
- **Authors:** Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- **Qualifying affiliation(s):** Tencent (Online Video BU) — all eight authors
- **Categories:** cs.AI
- **Open release:** none (project page only: https://reelvolve.github.io/)

**Summary (≤3 sentences):** Code-video agents stage scenes as 3D programs and render proxy videos to guide video foundation models, but suffer from "under-following" (ignoring code-specified timing) and "over-following" (copying the proxy's crude appearance) problems. Reelvolve is a framework where the agent uses its own experiments to evolve how control is divided between code and the video model, revising instructions, building reusable tools, and restructuring workflows across generations. It also introduces CVRSI-Bench, a benchmark for recursive self-improvement in code-video agents.
**Purpose (≤3 sentences):** To fix the control-handoff failures between 3D staging code and video diffusion models in code-video agent pipelines, and to let such agents self-improve recursively rather than being hand-tuned.
**Breakthrough (≤3 sentences):** The authors report that Reelvolve improves spatiotemporal control and video quality, with overall scores 7.1% higher than the initial agent when using MiniMax H3 and 6.0% higher when using Seedance 2.5.
**Tools & method (≤3 sentences):** The agent runs recursive self-evolution cycles, revising behavioral instructions, building reusable tools, and restructuring workflows, passing both programs and accumulated knowledge forward across generations; CVRSI-Bench evaluates this recursive self-improvement.
**Limitation (≤3 sentences):** No code, weights, or CVRSI-Bench release is stated; only a project page is linked.

## CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects
- **arXiv:** 2612.44984 · https://arxiv.org/abs/2612.44984
- **Submitted:** 2026-12-28
- **Authors:** Yuxuan Zhang, Dongxia Liu, Jiaming Liu, Liwei Wang
- **Qualifying affiliation(s):** Tencent — Yuxuan Zhang (also CUHK), Dongxia Liu (also Tsinghua), Jiaming Liu
- **Categories:** cs.CV
- **Open release:** none (no project page, code, or demo link found on the abs page)

**Summary (≤3 sentences):** CodeVFX controls and edits video visual effects by encoding an effect's timing, placement, and appearance as an executable program that guides diffusion rendering, keeping creative decisions consistent across revisions. The authors rebuilt Three.js scenes from finished VFX shots and paired rendered proxies with the original videos to build the VFXProxy40K dataset (~40K aligned pairs), used to adapt a MiniMax-H3 renderer to follow proxy dynamics while adding fine detail. A coding agent writes the effect program for new shots from a first frame and text instruction, refined via an "Inference Harness Evolution" step.
**Purpose (≤3 sentences):** To give artists programmable, editable control over VFX generation (timing, placement, appearance) instead of relying on opaque end-to-end video generation that is hard to revise.
**Breakthrough (≤3 sentences):** The authors introduce VFXProxy40K, a ~40K-pair dataset built from rebuilt Three.js scenes of real finished VFX shots, and report that this lets a diffusion renderer (adapted from MiniMax-H3) faithfully follow proxy dynamics while adding photorealistic detail.
**Tools & method (≤3 sentences):** Three.js 3D scene reconstruction of existing VFX shots; a coding agent generates/edits an executable effect program from a first frame and natural-language instruction; "Inference Harness Evolution" refines the agent's programming guidelines using feedback from a few development shots before inference, and artists can edit shots via natural language with the agent touching only the affected program parts.
**Limitation (≤3 sentences):** No release of VFXProxy40K, code, or a demo is stated or linked on the arXiv listing.

## VILM: Voxel-Indexed Latent Memory for Video World Models
- **arXiv:** 2612.43557 · https://arxiv.org/abs/2612.43557
- **Submitted:** 2026-12-27
- **Authors:** Changsong Lei, Sheng Ye, Mengfei Xia, Yuze He, Kairui Wen, Shaocong Wang, Yong-Jin Liu
- **Qualifying affiliation(s):** Ant Group — Changsong Lei (also Tsinghua), Mengfei Xia (FLAG: borderline — Ant Group is not on the primary company list but is named as a comparable top-tier Chinese lab)
- **Categories:** cs.CV
- **Open release:** none (no project page, code, or demo link found on the abs page)

**Summary (≤3 sentences):** Video world models use explicit 3D memory to keep generated views spatially consistent, but RGB-space memories are dense and require re-rendering and re-encoding to condition on a new viewpoint. VILM instead stores observations as sparse voxels in latent form with their source viewing geometry, using target-conditioned attention to retrieve and aggregate visible memory for generation without RGB rendering or VAE re-encoding. The same visibility information also retrieves historical keyframes directly, without a separate rendering pass.
**Purpose (≤3 sentences):** To make long-horizon, viewpoint-consistent video world models more efficient by avoiding the render/re-encode cost of RGB-space 3D memory.
**Breakthrough (≤3 sentences):** On RealEstate10K and DL3DV, the authors report competitive forward generation quality, better viewpoint-revisiting consistency, and lower computational/memory overhead than the evaluated baselines.
**Tools & method (≤3 sentences):** Sparse voxel-indexed latent memory storing observations with source viewing geometry; target-conditioned attention aggregates visible memory entries into latent features for a target camera; newly generated latents are written back to memory with compression to bound memory growth.
**Limitation (≤3 sentences):** The paper does not state a code, weights, or dataset release.

## Hybrid Mesh and Gaussian Representations for Efficient Rendering of Radiance Fields
- **arXiv:** 2612.42598 · https://arxiv.org/abs/2612.42598
- **Submitted:** 2026-12-26
- **Authors:** Victor Rong, Nicholas Milef, Yang Zhou, Frank Yang, Sanchit Garg, Dario Seyb, Todd Keeler, Carl Marshall
- **Qualifying affiliation(s):** Meta — Nicholas Milef, Yang Zhou, Frank Yang, Sanchit Garg, Dario Seyb, Todd Keeler, Carl Marshall (Victor Rong: University of Toronto, work done while interning at Meta)
- **Categories:** cs.GR (primary), cs.CV
- **Open release:** none (no project page, code, or demo link found on the abs page)

**Summary (≤3 sentences):** Gaussian splatting reconstructs 3D scenes well but causes heavy per-pixel overdraw from compositing many splats; textured meshes render opaque surfaces efficiently but are hard to optimize for novel view synthesis and struggle with volumetric effects and thin geometry. The authors propose a hybrid representation using a textured mesh for as much of the scene as possible, adding Gaussian splats to cover the rest, with joint optimization and a differentiable hybrid rendering equation supporting occlusion between the two representation types.
**Purpose (≤3 sentences):** To combine the rendering efficiency of textured meshes with the reconstruction quality of Gaussian splatting for radiance-field rendering, targeting consumer hardware.
**Breakthrough (≤3 sentences):** The authors report up to 0.1 better LPIPS than existing Gaussian splatting methods while rendering at comparable efficiency on consumer hardware.
**Tools & method (≤3 sentences):** A joint optimization pipeline fits a textured mesh to opaque scene regions and Gaussian splats to everything else (volumetric/thin geometry), using a hybrid, differentiable rendering equation that handles occlusion between meshes and Gaussians.
**Limitation (≤3 sentences):** No code, weights, dataset, or demo release is stated on the arXiv listing.

## LiveHuman-Omni: Towards Unified Control of Human Appearance, Motion and Voice in Audiovisual Generation
- **arXiv:** 2612.42025 · https://arxiv.org/abs/2612.42025
- **Submitted:** 2026-12-25
- **Authors:** Tengjie Li, Tao Liu, Xiyang Li, Rong Qin, Ke Lin, Shikui Tu, Youzheng Wu, Xiaodong He
- **Qualifying affiliation(s):** JD.com — Ke Lin (listed as Project Leader/Corresponding Author with a jd.com email address) (FLAG: borderline — JD is named as a comparable top-tier lab rather than on the primary company list; no explicit institutional affiliation block is printed in the paper, so this is inferred from the stated corresponding-author email domain)
- **Categories:** cs.CV (primary), cs.AI
- **Open release:** none (project page only: https://tjielee.github.io/LiveHuman-Omni/)

**Summary (≤3 sentences):** LiveHuman-Omni is a unified audiovisual model letting users independently control a person's face, body motion, and voice, even when sourced from different reference clips, across 56 input configurations spanning seven task families. It is trained on a custom data pipeline pairing target clips with references that separate identity from motion and voice timbre from speech content. Reinforcement learning rewards identity preservation, voice matching, and correct speaking turns to prevent face/voice swapping onto the wrong character, plus adaptive distillation from identity and quality "teacher" models.
**Purpose (≤3 sentences):** To give unified, disentangled control over a generated person's appearance, motion, and voice for audiovisual (talking-character) generation, rather than tying all three to a single reference source.
**Breakthrough (≤3 sentences):** On the authors' HumanCtrl-Bench, the model ranks second among six models (four closed-source), and under joint appearance/motion/voice control, target face similarity rises from 0.336 to 0.636 while timbre similarity holds at 0.577, as reported by the authors.
**Tools & method (≤3 sentences):** A custom data pipeline pairs target clips with references that disentangle identity from motion and voice timbre from speech content across 56 configurations/7 task families; training uses reinforcement learning rewarding identity preservation, voice matching, and correct speaking turns, plus adaptive distillation from identity/quality teacher models.
**Limitation (≤3 sentences):** The model ranks only second on the authors' own benchmark (behind at least one other model); no code or weights release is stated, only a project page.

## FoMo: Generative 4D Morphing for Motion Tracking
- **arXiv:** 2612.42019 · https://arxiv.org/abs/2612.42019
- **Submitted:** 2026-12-25
- **Authors:** Yuzhuo Ao, Minyue Dai, Yumeng Li, Ying-Tian Liu, Yuan-Chen Guo, Yinghao Xu, Yan-Pei Cao
- **Qualifying affiliation(s):** VAST — Minyue Dai, Yumeng Li, Ying-Tian Liu, Yuan-Chen Guo, Yan-Pei Cao (corresponding author) (FLAG: borderline — VAST is not on the primary list; it is a well-funded ($400M+ raised across 2026 rounds per press coverage) Chinese 3D-generation/world-model company behind the Tripo AI product, treated here as a comparable top-tier industry lab; other authors affiliated with HKUST and Fudan University)
- **Categories:** cs.CV
- **Open release:** none (project page only: https://fomo-4d.github.io/)

**Summary (≤3 sentences):** FoMo tracks the motion of a known mesh from monocular video by treating tracking as generative 4D morphing in vertex trajectory space, using flow matching. A dual-geometry architecture addresses the noise-to-vertex transport ambiguity this formulation creates.
**Purpose (≤3 sentences):** To produce more accurate, generalizable mesh/skeletal motion tracking from monocular video than specialized trackers, by reframing tracking as a generative modeling problem.
**Breakthrough (≤3 sentences):** The authors report that FoMo outperforms prior mesh-tracking methods, and when applied to skeletal tracking also surpasses specialized skeletal trackers, generalizing to in-the-wild and synthetic video including cross-identity motion capture and using video generation models as 4D motion generators.
**Tools & method (≤3 sentences):** Generative 4D morphing of mesh vertex trajectories via flow matching, with a dual-geometry architecture designed to resolve the noise-to-vertex transport ambiguity inherent to this formulation.
**Limitation (≤3 sentences):** No code or weights release is stated; only a project page is linked, and the paper does not report standard numeric benchmark scores in the abstract (comparative claims only).

# Near-misses
- 2612.44617 · Parts by Boundaries: Native Part-Aware 3D Generation with Seg-Voxel Representation · No qualifying affiliation verified: authors are at Peking University, University of Adelaide, and "Vertex Lab" (Xibin Song, Senbo Wang). Vertex Lab is an independent Chinese 3D-generation startup (maker of "V2Fun", founded 2025) with no confirmed link to Tencent despite the original "Tencent match" lead (the paper cites but is not affiliated with Tencent's Hunyuan3D); insufficient evidence it is a "clearly top-tier" industry lab comparable to the flagged examples.
- 2612.44258 · Beyond Simplified Scenarios: Diagnosing Commonsense Violations in Production-Oriented Video Generation · Off-topic for Part A: this is a benchmark/critic-model paper for general text-to-video generation quality/commonsense evaluation, not 3D, world models, character animation, or game engines (industry affiliation — Alibaba Group internship per author contributions — was not the deciding factor).
- 2612.43692 · ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation · Off-topic for Part A: a general long-video-generation memory/architecture technique (2D video diffusion), not framed or scoped as 3D, a world model, character animation, or a game engine in the paper itself (authors at NTU S-Lab, SenseTime Research, Peking University).
- 2612.43483 · Ananke-WorldModel via Contractive 4D Lorentz Dynamics · No qualifying affiliation found: single-author paper (Zhongping Ji) with no institutional affiliation stated anywhere in the HTML text, and no occurrence of "Google" in the paper — the "Google match" lead appears to be a false positive (likely from a cited baseline name or unrelated text match).
- 2612.42033 · GlitchGuard: Physics-Grounded Visual Property Testing for Video Games · Affiliation unverifiable: no HTML version exists on arXiv (404), and per verification rules no PDF fallback is used. The listed authors (Giorgi Merabishvili, Mohsen Esfandyari, Andrea Stocco, Marcelo d'Amorim) and the ICST 2027 acceptance note suggest an academic software-engineering paper; the "Google match" lead is likely a false positive from the evaluated VLMs (Gemini 2.5 Pro/Flash) rather than an author affiliation, but this could not be confirmed from the paper text.
