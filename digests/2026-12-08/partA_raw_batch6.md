## TeamEgoWAM: A Joint World-Action Model for Egocentric Teams
- **arXiv:** 2612.08637 · https://arxiv.org/abs/2612.08637
- **Submitted:** 2026-12-05
- **Authors:** Junjue Liao, Jiuming Liu, Myron Mo, Yuhu Guo, Lu Chen, Alejandro Sztrajman, Fangcheng Zhong
- **Qualifying affiliation(s):** JD.com — Yuhu Guo (Joy Future Academy, JD.com); FLAG: borderline
- **Categories:** cs.CV, cs.AI, cs.RO
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Coordinated group behavior requires anticipating both teammates' movements and how the shared scene will change, but existing world models usually cover only one agent or only the actions. TeamEgoWAM uses one shared predictor across all egocentric views to forecast the 3D actions of a variable number of people, their future world states, and rendered egocentric video, with a Wan-based video decoder.
**Purpose (≤3 sentences):** To give multi-person egocentric systems a single joint model of "what everyone will do" and "how the shared world will look," rather than treating each agent's action or view in isolation.
**Breakthrough (≤3 sentences):** The authors report a 13.3% reduction in joint position error on Harmony4D and EgoHumans, a 31.6-point gain over the single-agent EgoAgent baseline on world-state prediction, and at least a 10.3% LPIPS reduction versus multi-agent video world models.
**Tools & method (≤3 sentences):** Shared cross-agent predictor forecasts 3D actions, world states, and rendered egocentric video jointly; a Wan-based video decoder renders the predicted states; evaluated on the Harmony4D and EgoHumans multi-person egocentric datasets.
**Limitation (≤3 sentences):** The abstract states only that code is not yet released; no training/inference hardware is specified. (observed, not stated: evaluation is limited to two benchmark datasets, so cross-dataset generalization is untested.)

## PhySpark: Physics-Aligned Post-Training for Video World Models
- **arXiv:** 2612.08573 · https://arxiv.org/abs/2612.08573
- **Submitted:** 2026-12-05
- **Authors:** Deming Li, Shuang Wu, Yuke Zhu, Yilun Du, Hongyuan Yuan
- **Qualifying affiliation(s):** NVIDIA — Hongyuan Yuan (corresponding author, hongyuany@nvidia.com; paper also credits an NVIDIA internship)
- **Categories:** cs.CV
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Video world models often look realistic but mispredict object motion and physical interactions. PhySpark post-trains a video model on simple rigid-body simulations, jointly predicting video and 3D motion through a shared diffusion transformer constrained by kinematics and dynamics.
**Purpose (≤3 sentences):** To close the gap between visually plausible video generation and physically correct motion prediction, without needing large-scale real physical data.
**Breakthrough (≤3 sentences):** The authors report up to a 10.8% relative gain over video-only fine-tuning on Physics-IQ Solid Mechanics, a 14.21-point gain on Cosmos-Predict2.5, and RoboTwin 2.0 mean success rising from 81.6% to 89.9%.
**Tools & method (≤3 sentences):** A shared diffusion transformer is post-trained jointly on video and 3D motion signals under kinematic and dynamic constraints, using 11.29 hours of simulated rigid-body events.
**Limitation (≤3 sentences):** The paper's conclusion states that training data covers only idealized rigid-body events; the abstract does not specify hardware.

## EverWorld: Explore, Interact, and Revisit a Persistent World in Long-Horizon Video Generation
- **arXiv:** 2612.08518 · https://arxiv.org/abs/2612.08518
- **Submitted:** 2026-12-05
- **Authors:** Zongli Ye, Youyu Chen, Mingyuan Zhang, Dave Zhenyu Chen, Xiangyu Yue
- **Qualifying affiliation(s):** Huawei — Mingyuan Zhang, Dave Zhenyu Chen (Huawei Noah Research Institute; work done at Huawei Technologies Ltd.); FLAG: borderline
- **Categories:** cs.CV, cs.AI
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Long video generation with agents needs a shared, evolving world model so that camera routes, revisits, and interaction outcomes stay consistent across a long rollout. EverWorld proposes a hierarchical Meta-agent/Sub-agent system where generation is guided by shared geometric and event memory, including historical keyframes checked for state validity.
**Purpose (≤3 sentences):** To keep long-horizon, agent-driven video generation spatially and causally consistent when a scene is explored, interacted with, and later revisited.
**Breakthrough (≤3 sentences):** On 50 self-made 40–60 second screenplays (using Wan3.0 and GPT-6-sol), EverWorld shows lower cross-clip depth error than baselines and leads on several human-rated traversal and revisit criteria; the abstract itself gives no numeric scores.
**Tools & method (≤3 sentences):** A Meta agent organizes segment-level tasks; Sub agents consult shared geometric and event memory (including validity-checked historical keyframes) to guide each clip's generation, with verification and memory updates after every clip.
**Limitation (≤3 sentences):** Stated limitations include reconstruction and segmentation errors, unreliable extrapolation beyond observed regions, generators that can ignore guidance, verifiers that can miss failures, and added latency; hardware is not specified.

## CODaC: Controlling Objects, Dynamics and Cameras in Video Generation
- **arXiv:** 2612.08504 · https://arxiv.org/abs/2612.08504
- **Submitted:** 2026-12-05
- **Authors:** Mukund Varma T, Alex Trevithick, Liyuan Zhu, Shalini De Mello, Ravi Ramamoorthi
- **Qualifying affiliation(s):** NVIDIA — Alex Trevithick, Liyuan Zhu, Shalini De Mello
- **Categories:** cs.CV, cs.AI
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** CODaC is a video generation/editing framework giving explicit 3D control over camera paths and object trajectories from a single image plus sparse 3D strokes. It extends this to reference-guided object insertion and introduces CODaC-Video, a 100K-video dataset with dense camera and 3D object annotations.
**Purpose (≤3 sentences):** To let users directly specify 3D camera and object motion when generating or editing video, rather than relying on indirect 2D controls.
**Breakthrough (≤3 sentences):** The authors report a 37% relative reduction in 3D object trajectory error versus prior methods, and a user study where 94% of ratings confirmed trajectory adherence and reference fidelity for object insertion.
**Tools & method (≤3 sentences):** Sparse 3D strokes and camera-path inputs condition the generator; CODaC-Video (100K videos with dense camera/3D object annotations) supports training and evaluation.
**Limitation (≤3 sentences):** The conclusion notes generated videos contain artifacts, attributed partly to the pretrained video generator; the abstract does not mention hardware.

## A Twin Knows What Pixels Don't: Video Generators as Physically Grounded Robot World Models
- **arXiv:** 2612.08422 · https://arxiv.org/abs/2612.08422
- **Submitted:** 2026-12-04
- **Authors:** Chen Chen, Chaonan Ji, Hanzhuo Huang, Xiaoqiang Liu, Guoxin Zhang, Pengfei Wan
- **Qualifying affiliation(s):** Kuaishou — Pengfei Wan (publicly known to lead Kuaishou's Kling research team; the paper's own HTML/abs pages do not list institutional affiliations, so this is confirmed via external verification of the author's identity, not a paper-stated affiliation)
- **Categories:** cs.RO
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Action-conditioned video world models learn robot dynamics from pixel reconstruction, but contact during manipulation occupies little of the image and each demonstration shows only one outcome. TwinWM adapts a 33B video-audio generator into a multi-view robot world model that receives joint actions through its audio pathway, using a calibrated digital twin during training to supply counterfactual trajectories and ground-truth contact states.
**Purpose (≤3 sentences):** To give pixel-based video world models access to privileged, simulator-grade contact and counterfactual information during training so they generalize better to unseen manipulation outcomes.
**Breakthrough (≤3 sentences):** On an AgileX Piper workcell, held-out placement recall rose from 48.1% to 64.8%; on a dark Franka FR3 rig with 33 real demonstrations, real-robot agreement rose from 55.0% to 85.0%.
**Tools & method (≤3 sentences):** A 33B video-audio generator is repurposed as a multi-view robot world model, with joint actions injected via the audio pathway and a calibrated digital twin providing counterfactual trajectories and ground-truth contact states for preference optimization.
**Limitation (≤3 sentences):** The abstract does not state limitations explicitly, but the method depends on a calibrated digital twin during training, and the real-robot evaluation uses small, specific hardware setups (33 demonstrations on one rig). (observed, not stated)

# Near-misses
- 2612.08782 · TASC: Trajectory-Aware Spatiotemporally Coherent Scene Evolution in Plan-Conditioned Driving World Models · no industry author (Harbin Institute of Technology only)
- 2612.08770 · TopoDex: Topology-Structured Action Generation for Dexterous Vision-Language-Action Models · off-topic (pure robot action-generation/VLA manipulation without 3D or world-model framing, despite JD.com co-authors)
- 2612.08696 · D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing · no industry author (Nanjing University of Science and Technology, Tsientang Institute for Advanced Study)
- 2612.08693 · Rigging Verified Rigid Units via Latent Motion-Grounded Kinematics for Single-Image Articulated Object Generation · no industry author (KAIST AI only)
- 2612.08628 · RAPID-WAM: Rethinking the World-Action Interface for Compact Action Decoding · no industry author (HKUST, HIT)
- 2612.08611 · Vision-Based Punch Evasion and Rapid Stance Recovery for Humanoid Boxing Defense · no industry author (MIT only)
- 2612.08607 · What-If Weights: Adapting a Frozen World Model to Physical Faults with a Few Dials · no industry author (University of Melbourne only)
- 2612.08581 · EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation · no industry author (Tsinghua University only)
- 2612.08574 · Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV · no industry author (Xi'an Jiaotong, Shandong, Griffith, MBZUAI)
- 2612.08572 · LuBan: Learned-Dynamics Unrolled Backpropagation with Adversarial Natural-Gait Priors for Quadruped Locomotion · no industry author (Beijing University of Civil Engineering and Architecture only)
- 2612.08479 · World-P$^3$: Plan, Place, and Prompt for Entity-Consistent World Video Generation · no industry author (A*STAR Singapore, Shandong University — government research institute, not industry)
- 2612.08438 · GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion · no industry author (University of Maryland; one co-author also lists "Vamana AI," a seed-stage startup, not a top-tier industry lab comparable to the tracked list)
- 2612.08407 · WeLD: Label-Free Distillation of Weak-Form Estimators for Physical World Models · no industry author (McGill University, Mila)
- 2612.08389 · BeyondContact: Function-Aware Retargeting of Human-Object Interactions to Humanoids and New Objects · no industry author (Peking University, BIGAI, ShanghaiTech)
- 2612.08348 · RoomActor: Metric Human Motion from a Single Photograph and a Sentence · no industry author (South Dakota State University, University of Maine)
