## AlignDeformer: Learning Aligned Deformation Spaces for 3D Shapes
- **arXiv:** 2612.26059 · https://arxiv.org/abs/2612.26059
- **Submitted:** 2026-12-16
- **Authors:** Dale Decatur, Honglin Chen, Karran Pandey, Anna Frühstück, Rana Hanocka, Niloy Mitra, Paul Guerrero
- **Qualifying affiliation(s):** Adobe — Dale Decatur (also U. Chicago), Anna Frühstück, Niloy Mitra (also UCL), Paul Guerrero (all listed with Adobe Research)
- **Categories:** cs.CV, cs.GR
- **Open release:** none (project page only, no code/weights stated: https://threedle.github.io/aligndeformer/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** AlignDeformer is a feed-forward model that learns per-shape deformation spaces whose coordinates are shared/aligned across different 3D shapes, so a single deformation code produces analogous deformations on new shapes both within and across categories. It encodes a shape's deformation relative to a base shape and decodes it with a decoder conditioned on the target shape, outputting either a Neural Jacobian Field (smooth non-rigid deformation) or a 3D displacement field (articulated shapes). Training uses no correspondences, rigs, skeletons, or semantic labels.

**Purpose (≤3 sentences):** The paper addresses the lack of a shared, interpretable deformation space across 3D shapes, so that a deformation learned on or applied to one shape transfers meaningfully to a different shape of similar or different category.

**Breakthrough (≤3 sentences):** The authors report that human and vision-language-model evaluators prefer AlignDeformer's cross-shape alignment roughly 2–3x as often as baselines (NeuROK, ViPS, TripoSG) within a shape category, and about 10x as often across categories, while maintaining reconstruction accuracy.

**Tools & method (≤3 sentences):** The base shape representation concatenates pretrained TripoSG latent tokens (2048 tokens, dim 64) with PCA-projected MeshFM triplane features sampled at 2048 farthest-point-sampled surface points; a Perceiver-style, order-invariant transformer encoder produces a 64-d deformation code, decoded by an MLP/cross-attention decoder, trained jointly with a per-vertex displacement reconstruction loss plus a cross-sample consistency term. Training data covers animal, character, and articulated-object motions; demonstrated applications include motion transfer, variation exploration, text-driven sliders, and drag-based editing.

**Limitation (≤3 sentences):** The retrieved portion of the HTML paper (truncated at ~100k of 262k characters) contains no explicit "Limitations" section; sections titled "Additional Method Details," "Dataset Construction Details," and "Evaluation Setup Details" were listed in the table of contents but their text was not retrieved. (observed, not stated: no acknowledged limitation could be confirmed from the portion read.)

## Comet: Growing Full-Body Motion from Egocentric Observations
- **arXiv:** 2612.25656 · https://arxiv.org/abs/2612.25656
- **Submitted:** 2026-12-16
- **Authors:** Chaitanya Patel, Mathis Petrovich, Davis Rempe, Yufei Ye, Kevin Xie, Ehsan Adeli, Umar Iqbal, Jiefeng Li
- **Qualifying affiliation(s):** NVIDIA — Chaitanya Patel (also Stanford), Mathis Petrovich, Davis Rempe, Yufei Ye, Kevin Xie, Umar Iqbal, Jiefeng Li
- **Categories:** cs.CV (primary), cs.GR, cs.RO
- **Open release:** none (project page only: https://research.nvidia.com/labs/dair/comet/; no code repository mentioned)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Comet is a motion diffusion model that reconstructs a head-mounted-device wearer's full-body motion by treating the problem as generative motion inpainting, combining camera trajectory, wrist observations, and 2D body keypoints. Noise-aware conditioning handles unreliable per-observation detections by assigning each observation its own diffusion noise level based on expected error.

**Purpose (≤3 sentences):** The method targets full-body egocentric motion reconstruction from real, noisy head-mounted sensor signals rather than only clean simulated inputs, and extends to annotating egocentric video with human and humanoid-robot skeletons.

**Breakthrough (≤3 sentences):** The authors report better accuracy and quality than prior methods on simulated benchmarks (200 Bones Seed and 250 AMASS test segments) and on real-world benchmarks (250 Ego-Exo4D segments across seven scenarios using EE4D-Motion pseudo ground truth; 42 OmniEgoDB recordings using Xsens ground truth, 33 with video).

**Tools & method (≤3 sentences):** Comet uses a camera-rooted skeleton representation (unit ray + metric depth per joint) and a two-stage transformer adapted from Kimodo (Comet-B: 58M params/8 layers/width 512; Comet-L: 286M params/16 layers/width 1024), trained in stages — text-to-motion pretraining, inpainting fine-tuning, noisy-observation training — on AMASS/HumanML3D (SMPL) and Rigplay-1 retargeted to SOMA, using 8 A100s (Comet-B) or 16 A100s (Comet-L); inference uses 100 DDIM steps with classifier-free guidance.

**Limitation (≤3 sentences):** The authors state that because Comet "sees the detections but not the images," it cannot correct systematic errors that remain consistent with plausible motion, such as biased wrist depth. They also note the fixed-shape SOMA models cannot follow a wearer much taller than themselves, and that on AMASS the SOMA variant has higher MPJPE than baselines because a single body shape cannot match every subject.

## Inferred Shading: GPU-Guided Neural Rendering
- **arXiv:** 2612.25612 · https://arxiv.org/abs/2612.25612
- **Submitted:** 2026-12-15
- **Authors:** Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra
- **Qualifying affiliation(s):** Intel — all four authors (Intel Labs, Hillsboro, Oregon, and Intel Labs, Bengaluru, India)
- **Categories:** cs.GR
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Inferred Shading is a neural rendering method that learns scene texturing and dynamic (single-direction) lighting, feeding the GPU's fixed-function rasterizer output — object ID, primitive ID, and world-space position — into a neural network that produces shaded views at a fixed compute cost. It is paired with a described workflow for moving scenes between authoring tools and real-time engines and for acquiring training data.

**Purpose (≤3 sentences):** The work aims to replace costly ray tracing for shading/lighting with a neural network driven by buffers already produced by existing GPU rasterization, at ray-traced-quality output.

**Breakthrough (≤3 sentences):** The authors report over 200x speedup versus traditional ray tracing; on their test scenes (Bunny, Bunny-Buddha, Primitive Objects, Cornell Box, Spray Can) the method scored higher PSNR/SSIM/MSE than a pix2pixHD baseline on every scene. Measured per-frame timing on a Titan RTX GPU was ~69ms (67ms inference + 2ms visibility buffer) versus 4,200–27,000ms for Blender Cycles path tracing at 1024 samples (speedups of 61x–391x across scenes).

**Tools & method (≤3 sentences):** A U-Net-style encoder-decoder (conv+batchnorm+ReLU+pooling encoder; transposed-conv decoder with sigmoid output) takes object/primitive ID, world-space position, camera position, and 2D light direction (passed through linear+Tanh layers) as input, trained with a weighted SSIM+L1+VGG16-perceptual loss (Adam, lr 0.0005, PyTorch). Scenes are authored in Blender, exported as FBX, and rendered in Unity3D to generate the ID/depth training buffers, with ground truth from Blender's Cycles path tracer (1024 samples).

**Limitation (≤3 sentences):** The authors state: "A limitation of our work is that we do not consider global illumination or different types of lights," and the network currently handles only a single directional light. They also note reflections/refractions from dynamic objects are not yet learned (stated as future work), and the effect of triangle tessellation density was observed in one scene but not systematically studied.

## Agentic Programming of Articulated Motion for Video Authoring and Editing
- **arXiv:** 2612.25288 · https://arxiv.org/abs/2612.25288
- **Submitted:** 2026-12-15
- **Authors:** Maxwell Jones, Ashley Hu, Ruslan Salakhutdinov, Jun-Yan Zhu, Fabian Caba Heilbron, Josef Sivic, Cusuh Ham, Bryan Russell
- **Qualifying affiliation(s):** Adobe — Fabian Caba Heilbron, Josef Sivic (also Czech Technical University in Prague), Cusuh Ham, Bryan Russell
- **Categories:** cs.CV
- **Open release:** none (project page only: http://maxwelljon.es/agentic-motion; an interactive editor is described in Appendix B but not stated as publicly released)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper represents a scene and its articulated motion as a persistent, executable 3D program: a vision-tool-equipped LLM agent builds the scene and authors actor motion in Blender, and a video model renders the final video from that program. Follow-up instructions revise the same program for localized edits, and retrieved procedural motion code guides contact and timing.

**Purpose (≤3 sentences):** The goal is controllable, editable video authoring of articulated motion in which edits preserve previously generated content instead of regenerating the whole video.

**Breakthrough (≤3 sentences):** On their new ComplexMotionIndoors benchmark (42 generation tasks, 126 planned edits, over 5,000 human responses from 100+ Prolific participants), the authors report prompt-following rising from 81.9% to 91.5% and edit success rising from 21.0% to 78.1% versus a compared method, with better geometric adherence than bounding-box control and better motion naturalness than neural motion authoring.

**Tools & method (≤3 sentences):** A GPT-6-Astra agent (OpenAI Responses API, medium reasoning effort) writes Python for headless Blender 4.2 (Cycles) to construct the scene/actor/motion program, drawing on a library of 114 procedural motion-code entries across 14 body plans; UniDepthV2, GroundingDINO, and SAM supply depth, detection, and segmentation. The Blender render plus a Gemini-3.1-Flash-Image composite first frame condition a video model (Seedance 2.0 by default; MiniMax-H3 used in an ablation).

**Limitation (≤3 sentences):** The authors' Limitations section states that depth/segmentation/geometric-reasoning errors can misplace scene dimensions or actors, and that the kinematic programs do not guarantee physical validity or contact consistency ("execution success does not guarantee physical validity"). They also note direct video generation still produces more natural motion in human evaluation, the video model can alter appearance in regions the motion program leaves unchanged, and the pipeline adds LLM and rendering cost.

# Near-misses
- 2612.26194 · InfraGen: Metric-Anchored and Morphology-Consistent Generative 3D Reconstruction of Roadside Infrastructure from Sparse Street-view Images · no qualifying industry affiliation found — all five authors are academic (Wuhan University/LIESMARS, Sichuan Highway Planning Survey Design & Research Institute, Liaoning Technical University), no NetEase author; also off-topic (autonomous driving/urban mapping application — roadside infrastructure reconstruction for highway surveying — not games/3D-asset-relevant)
- 2612.25931 · Characterizing Responsiveness in Interactive World Model Serving · academic only, no industry co-author — all four authors are at KAIST; the "NVIDIA" lead match refers to the H100 GPUs used for benchmarking, not an author affiliation
- 2612.25832 · WorldMax: Agentic Long Video Generation from a Code World · academic only, no industry co-author — authors affiliated with Huazhong University of Science and Technology, Tsinghua University, and Xidian University; the "borderline" lead match (MiniMax, Doubao, Qwen, Google DeepMind) refers to models/baselines used or cited in the paper, not author affiliations
- 2612.25794 · Emergent Effective Physics Inside Frozen Neural World Models · academic only, no industry co-author — no HTML version existed, so affiliations were confirmed via the PDF title page: TU Darmstadt, hessian.AI, DFKI, and Centre for Cognitive Science (TU Darmstadt); no Google/DeepMind author. The "Google" lead match appears to stem from DreamerV3/Genie (Google DeepMind) being cited as baseline models, not an author affiliation.

Verification: each qualifying paper's v1 date, author/affiliation block, and extracted claims were checked directly against its arXiv abstract and HTML (or, for 2612.25794, PDF) page in this pass; no claims were taken from the abstract alone without affiliation confirmation.
