## InstanceRecon: Instance-Decomposed Scene Reconstruction from Sparse Views
- **arXiv:** 2611.37891 · https://arxiv.org/abs/2611.37891
- **Submitted:** 2026-11-27
- **Authors:** Katharina Schmid, Nicolas von Lützow, Jozef Hladký, Angela Dai, Matthias Nießner
- **Qualifying affiliation(s):** Huawei Technologies (Computing Systems Lab, Switzerland) — Jozef Hladký; other authors are TU Munich. FLAG: borderline — Huawei
- **Categories:** cs.CV
- **Open release:** none (no code/weights link found; only the arXiv entry)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** InstanceRecon reconstructs indoor 3D scenes from sparse posed RGB images as a set of individually complete, editable, high-fidelity objects rather than independently reconstructed-then-composed objects. It formulates scene reconstruction as joint generation of N volumes in a shared coordinate frame, distributing object instances across volumes via proximity-weighted graph coloring so touching objects land in different volumes. A single scene-level model, built on an object-level 3D generative prior, jointly infers geometry and spatial arrangement per volume.

**Purpose (≤3 sentences):** The authors aim to produce scene reconstructions whose individual objects are complete and editable 3D entities, while keeping the number of generation volumes small and independent of scene complexity (unlike per-object compositional pipelines).

**Breakthrough (≤3 sentences):** The authors report that this joint, volume-based formulation improves reconstruction quality over compositional (reconstruct-then-compose) approaches, while scaling to scenes with an arbitrarily large number of objects using a fixed, small number of volumes.

**Tools & method (≤3 sentences):** The model lifts an object-level 3D generative prior (TRELLIS.2-based) into a multi-volume joint-generation scheme with per-volume geometry conditioning. It is trained on ~10k synthetic indoor scenes from SAGE-10k, Infinigen Indoors, and Physicl, and evaluated on 20 synthetic SceneSmith scenes and 20 real ScanNet++ captures.

**Limitation (≤3 sentences):** The authors state that volume assignment depends on multi-view-consistent instance masks, and the mask predictor is "the main source of errors on real data." With only four volumes, very cluttered scenes can force touching objects to share a volume and merge into one instance, and TRELLIS.2's voxel resolution at chunk scale makes small, thin objects hard to reconstruct accurately.

---

## TESLA: Native 4D Gaussian Splatting Generation with Temporally Structured Latents
- **arXiv:** 2611.37387 · https://arxiv.org/abs/2611.37387
- **Submitted:** 2026-11-27
- **Authors:** Weiqi Zhang, Junsheng Zhou, Juntong Fang, Kanle Shi, Shenkun Xu, Yu-Shen Liu
- **Qualifying affiliation(s):** Kuaishou Technology (Beijing) — Kanle Shi, Shenkun Xu; remaining authors are School of Software, Tsinghua University
- **Categories:** cs.CV
- **Open release:** none (project page only: https://weiqi-zhang.github.io/TESLA; no code/weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** TESLA is a feedforward method for generating native 4D Gaussian Splatting (4DGS) representations, rather than synthesizing multi-view videos and lifting them to 4D. It decouples temporal geometry from appearance dynamics via a temporally structured latent representation, first establishing coarse temporal geometry and then synthesizing fine appearance conditioned on that geometric scaffold. A native 4DGS decoder converts these latents directly into renderable 4DGS, supporting arbitrary viewpoints and timesteps.

**Purpose (≤3 sentences):** The authors aim to generate native, directly-renderable 4D content with better spatio-temporal consistency than prior approaches that synthesize novel-view videos and suffer from cross-view/cross-time inconsistency.

**Breakthrough (≤3 sentences):** The authors report superior performance over existing 4DGS-generation baselines on the Consistent4D protocol, VBench metrics, a 20-participant user study, and Uni3D geometric-accuracy evaluation.

**Tools & method (≤3 sentences):** The core design is a temporally structured latent that separates geometry and appearance generation, paired with a native 4DGS decoder. It is trained on roughly 45,000 animated sequences (~1.08M frames) from Deformthings4D, Objaverse, and Objaverse-XL.

**Limitation (≤3 sentences):** The authors acknowledge quality degrades with larger or more complex motion since each 4D Gaussian has limited temporal extent, fine details are limited by the sparse voxel lattice (thin structures like limbs can flicker, faces can blur due to scarce high-fidelity face training data), and each Gaussian evolves independently without a rigidity/physics prior, so motion may not be physically accurate.

---

## MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory
- **arXiv:** 2611.37359 · https://arxiv.org/abs/2611.37359
- **Submitted:** 2026-11-27
- **Authors:** Ming Lin, Li Yin, Zehuan Huang, Yuzhen Wang, Yang-Tian Sun, Haoran Feng, Jianyi Zhang, Zhenghao Song, Hongxing Fan, Yan-Pei Cao, Lu Sheng
- **Qualifying affiliation(s):** VAST — listed alongside Beihang University / University of Hong Kong for a subset of authors (Zehuan Huang, Yuzhen Wang, Yang-Tian Sun group); Yan-Pei Cao (VAST co-founder) is a co-author but has no affiliation line extractable from the HTML. FLAG: borderline — VAST
- **Categories:** cs.CV
- **Open release:** none (project page only: https://dantargaryen.github.io/memorenderer-project-page/; no code/weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MemoRenderer is a generative world renderer for code-driven world models (where coding agents/engines control world evolution and a video model synthesizes appearance) that adds geometry-aligned visual memory. It uses engine-provided normal and instance maps plus world/canonical coordinate maps to establish surface correspondences across viewpoints and object motion, then retrieves historical patches as memory context via these correspondences. A persistent, instance-based memory bank deduplicates history so later chunks search only a bounded bank instead of an ever-growing history.

**Purpose (≤3 sentences):** The authors aim to give code-driven generative world renderers appearance consistency that extends beyond a streaming renderer's recent context window, which persistent world state alone does not guarantee.

**Breakthrough (≤3 sentences):** The authors report improved contextual appearance consistency over recent generative-renderer baselines on their newly introduced CodeMemBench benchmark, which covers both static scenes and dynamic code-driven worlds.

**Tools & method (≤3 sentences):** Code-driven retrieval uses geometric correspondences (WCMs/CCMs) to select historical patches, with a persistent instance-based memory bank storing key-value entries from completed chunks to reduce retrieval overhead. The model is trained on 20,000 81-frame clips from Unreal Engine and Blender environments (19,000 train / 1,000 validation) plus 4,000 longer sequences for long-memory adaptation, and evaluated on CodeMemBench (27 static scenes, 16 dynamic sequences).

**Limitation (≤3 sentences):** The authors state the system currently operates at a "moderate spatial resolution" of 832×480 (which they say could be scaled with larger training budgets) and that it depends on reliable geometry and tracking from the underlying engine.

---

## Rattan: Growing Meshes with Structured Discrete Flows
- **arXiv:** 2611.36991 · https://arxiv.org/abs/2611.36991
- **Submitted:** 2026-11-27
- **Authors:** Dehao Hao, Kaiyi Zhang, Haohan Weng, Junliang Ye, Xiangjun Gao, Zibo Zhao, Zhuo Chen, Chunchao Guo, Long Quan
- **Qualifying affiliation(s):** Tencent Hunyuan — Haohan Weng, Junliang Ye, Zibo Zhao, Zhuo Chen
- **Categories:** cs.CV, cs.GR
- **Open release:** none (no code/weights link found on the HTML page)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Rattan is a unified continuous-time Markov chain framework that generates unstructured meshes from scratch through progressive discrete structural transitions, avoiding the artificial ordering of autoregressive serialization or the specialized autoencoders of latent diffusion. Octree Flow expands an octree across depths to adaptively resolve variable-cardinality vertices, while Edge Flow progressively inserts edges via vertex-centered proposals to build sparse connectivity. Together they support native, parallelizable mesh generation.

**Purpose (≤3 sentences):** The authors aim to generate variable-cardinality mesh vertex sets and their combinatorial connectivity natively, without transforming meshes into sequences or continuous latents, offering what they call a general recipe for variable-cardinality structures grown through discrete transitions.

**Breakthrough (≤3 sentences):** The authors report Octree Flow and Edge Flow each individually surpass prior state-of-the-art counterparts on point-cloud-conditioned benchmarks, and together Rattan outperforms existing methods by a large margin while converging up to an order of magnitude faster in training; it also generalizes to single-image-to-mesh generation.

**Tools & method (≤3 sentences):** Octree Flow and Edge Flow are trained on roughly 1.17M filtered Objaverse-XL artistic meshes (under 8K vertices) and evaluated on held-out Toys4K and Objaverse data plus a Dense Mesh benchmark for converting generated dense meshes into compact artistic meshes.

**Limitation (≤3 sentences):** The authors note Edge Flow is a pure insertion process and so cannot retract early false-positive edges, and that treating 3-cliques as faces leaves face orientation unspecified and can include non-facial 3-cycles (they suggest a lightweight learned network could address both). Reversible edge deletions and quad-dominant meshes are left as future work.

---

## EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory
- **arXiv:** 2611.36464 · https://arxiv.org/abs/2611.36464
- **Submitted:** 2026-11-26
- **Authors:** Yiyan Ji, Ziteng Feng, Jiayi Tian, Qianqian Xie, Jingbo Wang, Jiaming Wang, Hang Zhang, Fei Wang, Yuting Xu, Tianlin Zhang, Xu Hu, Xiuxian Li, Wei Zhang, Mingyang Yin, Jia Lu, Junran Peng, Zhaoxiang Zhang, Mu Xu, Jiaheng Liu
- **Qualifying affiliation(s):** Alibaba AMAP (affiliation 2 of 3, mapped to a subset of the 19 authors); other affiliations are NJU and CASIA
- **Categories:** cs.AI
- **Open release:** code (https://github.com/NJU-LINK/EmbodiedExploreGym) and dataset (https://huggingface.co/datasets/NJU-LINK/EmbodiedExploreBench)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** EmbodiedExploreGym is a configurable 3D interactive environment, built on UnrealZoo (Unreal-Engine-based), that gives multimodal LLMs first-person observations and a unified tool interface handling spatial computation and path execution so evaluation can focus on task planning. On top of it, the authors build EmbodiedExploreBench: 307 validated tasks covering 12 task types across 11 indoor and outdoor scenes.

**Purpose (≤3 sentences):** The authors aim to evaluate MLLMs acting as "embodied brains" that must connect exploration, information acquisition, and decision-making through a common execution interface over sustained interactions, rather than isolated single-step tasks.

**Breakthrough (≤3 sentences):** Evaluating 12 MLLMs, the authors report the strongest model, Gemini-4-Argon, completes 67.43% of tasks, and that long-term memory is a key factor distinguishing model performance, with subtask-completion and overall-success rankings revealing the importance of coordinating execution across task stages.

**Tools & method (≤3 sentences):** The environment is built on UnrealZoo and uses SAM2 for target segmentation; the benchmark is compared against REVERIE, ALFRED, BEHAVIOR-1K, OpenEQA, and EmbodiedBench.

**Limitation (≤3 sentences):** The authors report that even the strongest model fails nearly a third of tasks, so high-level embodied planning remains unsolved; completing more individual subtasks does not always yield higher task success, and higher visual resolution does not consistently improve outcomes. They find most failures trace back to earlier unresolved errors that propagate through later stages.

---

# Near-misses
- 2611.37898 · AnyStitch: Generative Large Parallax Image Stitching · purely academic (CUHK Multimedia Lab, Shanghai AI Laboratory, CPII under InnoHK — no tracked-company affiliation)
- 2611.37703 · CoT-Factory: Synthesizing the Missing Reasoning in Agent Trajectories · off-topic (LLM agent chain-of-thought training/data synthesis for coding/terminal agents, not 3D/world-models/animation/game-engines; has JD.com affiliation but topic does not qualify)
- 2611.37574 · Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference · off-topic (generic inference-acceleration/caching technique for diffusion/flow image & video generation, not specific to 3D, world models, character animation, or game engines; has ByteDance co-author but topic does not qualify)
- 2611.37459 · PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models · purely academic (University of Freiburg only — no tracked-company affiliation), topic (autonomous-driving occupancy world models) otherwise fits
- 2611.37318 · DoubtBench: Does Self-Doubt Help Language Models—or Just Make Them Check? · off-topic (pure LLM-prompting/NLP benchmark; "ByteDance" hint was a false text match, not a real affiliation)
- 2611.36982 · Which World-Model Errors Matter for Training Language Agents? · off-topic (text-based RL world models for language agents in WebShop/ALFWorld, not visual/3D world models); affiliation unverifiable (no HTML version found; "Google" hint was a Google Scholar citation-link false match)
- 2611.36978 · Hand2Robot: An End-user Friendly Demonstration Collection Framework to Facilitate Home Deployment of Imitation Learning · off-topic (robot imitation-learning/teleoperation data collection, not 3D/world-models/character-animation/game-engines; "Meta" hint is a false match from a Meta Quest 3 hardware comparison, not an affiliation)
- 2611.36927 · CodingVBench: Rethinking Video Quality Evaluation Beyond Generative Models · off-topic (meta-benchmark evaluating video-quality judges/metrics across code-rendered vs. generative videos, not itself a 3D/world-model/animation/game-engine contribution; has a Tencent affiliation among 5 listed institutions, but the paper's subject is evaluation methodology)
- 2611.36613 · Structural recovery of multiaxis inertial signals during short-term saturation · off-topic (IMU/inertial-sensor signal-processing paper, unrelated to 3D/world-models/animation/game-engines) and purely academic; "Google" hint was a Google Scholar citation-link false match
- 2611.36567 · Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals · off-topic (general looped-transformer pretraining/scaling study; 3D reconstruction is only one of several evaluation tasks, not the paper's subject) and no tracked-company affiliation found; "Google" hint was a Google Scholar citation-link false match
