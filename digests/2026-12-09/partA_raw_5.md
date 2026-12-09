## Kinodynamic Motion Diffusion via Temporal-Difference Learning
- **arXiv:** 2612.12040 · https://arxiv.org/abs/2612.12040
- **Submitted:** 2026-12-07
- **Authors:** Firas Al-Hafez, Matteo Pirotta, Jan Peters, Alessandro Lazaric
- **Qualifying affiliation(s):** Meta (FAIR) — Matteo Pirotta ("FAIR at Meta"), Alessandro Lazaric ("FAIR at Meta"); Firas Al-Hafez is listed with both "FAIR at Meta" and "Intelligent Autonomous Systems, TU Darmstadt, Germany" with a "work done at Meta" note (internship); Jan Peters is TU Darmstadt only.
- **Categories:** cs.RO, cs.LG
- **Open release:** none (no code/weights/demo link found on the arXiv abstract page)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper introduces Temporal-Difference Motion Diffusion (TD-MD), which treats an autoregressive kinematic-motion-diffusion world model as the transition function of a goal-conditioned decision problem. A value function is learned via temporal-difference learning on recorded motion and used to steer the diffusion model toward goals that lie beyond its native prediction window, through conditioning and through a value-gradient step on noisy frames the authors call Rolling Value Guidance.

**Purpose (≤3 sentences):** Motion-diffusion world models need to compose motions that never co-occur in a single demonstration, and their generated plans otherwise ignore what a robot can physically execute. The authors target kinodynamically feasible long-horizon humanoid motion planning by putting a whole-body tracker and the robot's physics inside the modeled transition.

**Breakthrough (≤3 sentences):** The authors report their resulting kinematic world model, F²OMO, has about one-fifth the parameters of the baseline planner "Ardy" and 20× lower latency at comparable motion quality. On a simulated Unitree G1 humanoid with starts/goals drawn independently from BONES on flat ground, they report reaching 94.6% of goals within 10 cm/10° (85.7% within 5 cm/5°), versus 85.0%/54.6% for closed-loop Ardy using the same tracker; they state the gain holds across three trackers of differing quality.

**Tools & method (≤3 sentences):** Rolling Value Guidance applies a value-gradient correction directly to the diffusion model's noisy frames at sampling time; because the value function (not the generative model) carries the planning horizon, the authors state the world model itself can be small. The method is evaluated in two furnished simulated rooms for obstacle avoidance and the authors report it "transfers to the real robot."

**Limitation (≤3 sentences):** The abstract does not state explicit limitations or failure modes. The quantitative results given are confined to flat-ground goal reaching in simulation plus an unquantified real-robot transfer claim (observed, not stated).

## EdenLive: Real-Time Generative Rendering from Any Visual Reference
- **arXiv:** 2612.11880 · https://arxiv.org/abs/2612.11880
- **Submitted:** 2026-12-07
- **Authors:** Zehuan Huang, Tian-Xing Xu, Chunli Peng, Cheng Zhang, Zeyi Zheng, Yifei Song, Zekai Gu, Zhipeng Yu, Peng Wang, Yan-Pei Cao
- **Qualifying affiliation(s):** VAST (VAST AI Research / Tripo) — header affiliation for the author block (some marked "Intern at VAST", Yan-Pei Cao as corresponding author); **FLAG: borderline** — VAST is a 3D-generation industry lab (maker of Tripo/project page at vast-eden.ai) but is not on the illustrative qualified-company list and its standing relative to tracked labs is unconfirmed, so it is kept per the "when unsure, keep and flag" rule.
- **Categories:** cs.CV
- **Open release:** none — a project page exists (https://vast-eden.ai/?p=edenlive, cited in the arXiv comments field) but no weights, code, or public demo link was found.
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** EdenLive is a real-time generative video renderer built for interactive applications in what the authors call the "Project Eden" series. It renders enhanced, stylized video from reference videos spanning different geometric granularities — from simplified proxy renders made by a coding agent or game engine to directly recorded video — conditioned on a target first frame and a text prompt.

**Purpose (≤3 sentences):** The authors aim to decouple an interactive application's world-state evolution from its visual rendering: an upstream code engine or game engine keeps game logic and world state explicit and precise, while EdenLive turns a reference video of that state into the final visual output. This is meant to let world state be inspected, modified, and tested directly, with interaction extending to any quantity the upstream program exposes.

**Breakthrough (≤3 sentences):** The authors report the system generates 720p video in real time at over 24 FPS on a single GPU. They state that experiments on short- and long-horizon generation show "good reference control and visual quality" by their own evaluation, though the abstract gives no third-party baseline comparison numbers.

**Tools & method (≤3 sentences):** A vision encoder maps references of varying geometric granularity and appearance into a shared feature space to condition the video generation model, which the authors say mitigates leakage of reference appearance into the generated video. For streaming use, the generator is distilled into a few-step, chunk-wise autoregressive model deployed in a serving system that pipelines program simulation, reference encoding, and generation with a one-chunk lookahead.

**Limitation (≤3 sentences):** The abstract states no explicit limitations. Reported results come only from the authors' own short- and long-horizon experiments on a single GPU, with no stated failure cases or comparison to alternative renderers (observed, not stated).

# Near-misses
- 2612.11970 · One Touch, Two Futures: Counterfactual Evaluation and Calibration for Contact World Models · affiliation does not qualify — both authors are listed as "Forward Deployed Experts, JPMorgan Chase & Co."; JPMorgan is an industry employer but not a 3D/world-model/gaming lab comparable to the tracked companies.
- 2612.11927 · CoWorld: Expanding World Modeling to Diverse and Realistic Multi-Agent Environments · academic-only — authors affiliated with Shanghai Jiao Tong University, Zhejiang University, and Nanyang Technological University; no industry co-author found.
- 2612.11564 · GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation · off-topic — pure vision-language robot navigation (collision avoidance/goal-reaching), no 3D-generation, world-model, animation, or game-engine substance; also academic-only (e.g. Dinesh Manocha, University of Maryland).
- 2612.11498 · Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World · off-topic — a sim-to-real robotic loco-manipulation benchmark, not 3D/world-model/animation/game-engine research itself; authors are academic (Nanyang Technological University MARS Lab, University of Trento) aside from one author listed under "Sharpa," an unverified entity.
- 2612.11864 · Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots · off-topic and academic-only — wheeled-quadruped robot trajectory optimization/control; authors affiliated with Nanjing University of Science and Technology.
- 2612.10940 · OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination · off-topic and academic-only — humanoid loco-manipulation policy learning; authors affiliated with Sun Yat-sen University, Fudan University, Southeast University, and Shenzhen Loop Area Institute.
- 2612.11851 · WorldTruth: Benchmarking Failure Fidelity in Robotic World Models · affiliation unverifiable — sole listed author is "WorldMind Team," with no institutional affiliation stated anywhere in the paper (abstract, intro, or appendix) or on its project page.
- 2612.08570 · Learning to imagine the engagement: a world model for planning asset defense under partial observability · off-topic — a military asset-defense/interceptor-allocation world model with no 3D-generation, animation, or game-engine substance.
- 2612.08155 · CS:WM: A Coactive Code World Model for Multi-Agent Environments · academic-only — despite being a Counter-Strike 2 game testbed, listed affiliations are KAUST, Institute of Automation (Chinese Academy of Sciences), and Zhongguancun Academy / Zhongguancun Institute of Artificial Intelligence (research institutes, not tracked companies); one author's affiliation (Weiyu Ma) is not stated at all.
- 2612.08153 · SwiftEvGS: Efficient Event-Based Pose-Free Gaussian Splatting · academic-only — authors affiliated with University of Science and Technology of China, Eastern Institute of Technology (China), and University of British Columbia.
- 2612.08116 · SplatSound: Synchronized Audio-Visual Scenes with 3D Gaussian Splatting · affiliation does not qualify — authors affiliated with Stanford University and George Mason University, plus one author listed under "IntelliSky" (McLean, USA), an entity that could not be verified as an existing company or research lab.
- 2612.10725 · InRaST: Accelerating Gaussian-Splatting SLAM with In-Rasteriser Second-Order Tracking · affiliation unverifiable — no HTML version exists for this paper (404), and the PDF was not used per the no-PDF-fallback rule; sole author listed as affiliated with Nanjing University of Science and Technology on the abstract page, i.e. academic-only in any case.
