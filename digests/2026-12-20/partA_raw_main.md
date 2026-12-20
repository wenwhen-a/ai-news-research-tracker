## DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language
- **arXiv:** 2612.29442 · https://arxiv.org/abs/2612.29442
- **Submitted:** 2026-12-17
- **Authors:** Xin Zhou, Zongchuang Zhao, Zhibo Yang, Zhaohai Li, Dingkang Liang, Xiang Bai
- **Qualifying affiliation(s):** Alibaba Group (Alibaba Token Hub) — Xin Zhou, Zongchuang Zhao, Zhibo Yang, Zhaohai Li; also Huazhong University of Science and Technology (academic co-authors)
- **Categories:** cs.CV
- **Open release:** none found on the abstract/HTML page (no code/weights/demo link stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors introduce DriveMirror, a benchmark testing whether coding agents can construct dynamic driving scenes as executable Blender (bpy) programs from either a front-camera video or from an image, text description, and future ego trajectory. Agents are scored on fidelity and bird's-eye-view plausibility rubrics plus reference geometry, appearance, and ego-trajectory metrics. The benchmark uses 100 clips per task drawn from NVIDIA's PhysicalAI-Autonomous-Vehicles, NAVSIM, and nuScenes datasets.

**Purpose (≤3 sentences):** The authors state that existing code-based scene-construction benchmarks focus on static objects or rooms and largely skip large-scale outdoor traffic scenes, leaving driving-scene construction by coding agents unevaluated. DriveMirror is meant to fill that gap by requiring agents to separate ego and participant motion, preserve traffic interactions, and keep motion plausible beyond the camera's view.

**Breakthrough (≤3 sentences):** Across 15 frontier agents tested, the authors report the best fidelity-rubric pass rates were 59.4% (video-to-code, Claude Sonnet 5.5) and 71.0% (image+text-to-code, GPT-6 Astra); the best plausibility-rubric pass rates were 40.0% and 53.7%, both by Claude Opus 5.5. The best reported video-to-code ego-trajectory ADE was 0.90m (Claude Opus 5.5), though the authors note most agents exceeded 3m. They also report that fine-tuning a driving policy on agent-edited scenes reduced open-loop planning ADE by 18.1% on an unseen street.

**Tools & method (≤3 sentences):** Each agent runs inside an isolated Linux container with Blender 5.2 LTS and a GPU "when available" (no specific GPU model stated). Evaluation combines fidelity/plausibility rubrics with reference metrics for geometry, appearance, and ego trajectory, benchmarked against clips from PhysicalAI-Autonomous-Vehicles, NAVSIM, and nuScenes (100 clips per task: 60/20/20 split, 8s at 24fps, 1280×720).

**Limitation (≤3 sentences):** The authors state the task is multi-turn and long-horizon: "Each scene can take an agent hours in a sandbox and up to millions of output tokens, making evaluation costly." They state they expect this cost to fall as models improve.

## Bridging Scene Generation and Reconstruction through Anchor-Guided Correspondences
- **arXiv:** 2612.28724 · https://arxiv.org/abs/2612.28724
- **Submitted:** 2026-12-17
- **Authors:** Jinshen Zhang, Tianhao Zhao, Hang Long, Huipeng Guo, Wenbing Li, Qi Zhang, Zikai Song, Kaicheng Yu, Yuteng Ye, Wei Yang
- **Qualifying affiliation(s):** Ant Group (listed alongside Huazhong University of Science and Technology and vivo Mobile Communication Co., Ltd. for Qi Zhang, with no exact per-author mapping given). FLAG: borderline — Ant Group is a comparable top-tier industry lab per the tracker's borderline list, but is a distinct company from Alibaba Group (no Alibaba Group affiliation found on this paper); vivo is not on the tracked/borderline list either. Other co-authors are at Westlake University (academic).
- **Categories:** cs.CV
- **Open release:** none found on the abstract/HTML page (no code/weights/demo link stated)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The authors present PAGE (Perception-Anchored Generation), which recovers a 3D scene from a single image by jointly handling faithful reconstruction of visible surfaces and plausible generation of occluded regions. It addresses a coordinate mismatch between camera-centric reconstruction and the canonical object space used by holistic scene generators, via continuous 3D anchors attached to image patches (Patch Anchoring and Anchor-Field Cross-Attention). It is built on top of TRELLIS.2 as the generator and VGGT for reconstruction.

**Purpose (≤3 sentences):** The authors state that coupling 3D reconstruction with generative completion is hard because feed-forward reconstruction predicts geometry in camera coordinates while scene generators work in a canonical scene frame, and that single-image recovery needs both faithful visible-surface reconstruction and plausible synthesis of occluded regions. PAGE is proposed to bridge these two paradigms.

**Breakthrough (≤3 sentences):** On 3D-FRONT generation, the authors report PAGE improves CD-S to 0.0115 versus the best baseline SAM 3D's 0.0169, and F-Score-S to 64.43 versus 49.80; on real-world scenes it reports best results on all five geometry metrics tested (e.g. CD-S 0.0338 vs. 3D-Fixer's 0.0349). For point-map reconstruction, the authors report Point L2 on 3D-FRONT drops from 0.1034 (VGGT baseline) to 0.0503, with out-of-domain gains on NYUv2 (46.44→40.47) and ARKitScenes (22.84→20.33).

**Tools & method (≤3 sentences):** Training used 8 NVIDIA RTX 4090 GPUs with the AdamW optimizer. Datasets: 3D-FRONT (via 3D-FUTURE, cleaned to 9,390 training / 3,345 test scenes), ScanNet++ and MetaScenes (50 real-world scenes) for generation, and NYUv2, ArKitScenes, and Hypersim for reconstruction evaluation. An ablation reports joint training cuts CD-S by 7% and CD-O by 24%.

**Limitation (≤3 sentences):** The authors state PAGE "still simplifies fine structures, reflecting limitations of the training data and base generator," and state they plan to extend it to multi-view inputs.

# Near-misses
No other leads from this run's affiliation screen matched a tracked or borderline company (10 of 12 new candidates screened showed no company match in the author block and were screened-out as off-topic-or-no-industry-author).
