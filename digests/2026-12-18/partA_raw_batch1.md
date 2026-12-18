## OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation
- **arXiv:** 2612.29445 · https://arxiv.org/abs/2612.29445
- **Submitted:** 2026-12-17
- **Authors:** Tahira Kazimi, Connor Dunlop, Shubhankar Borse, Munawar Hayat, Fatih Porikli, Pinar Yanardag
- **Qualifying affiliation(s):** Qualcomm — Qualcomm AI Research (co-affiliation; other authors affiliated with Virginia Tech)
- **Categories:** cs.CV
- **Open release:** benchmark (OctoPhysBench) — authors state it "will be released publicly"; code/weights not stated (project page: octophys.github.io)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** OctoPhys is a video-generation method that disentangles multiple concurrent physical events (e.g., smoke from an incense stick vs. a nearby spoon) using an orthogonality objective to reduce cross-event interference and an alignment objective to keep each event's motion plausible. The authors also release OctoPhysBench, a benchmark for judging physical plausibility of videos with multiple concurrent events.
**Purpose (≤3 sentences):** Current video generators often misattribute an event's physical effect to the wrong object when several physical events happen at once; OctoPhys targets this specific failure mode.
**Breakthrough (≤3 sentences):** The authors report beating the strongest baselines by 4.0 points on VideoPhy2 and 12.5 points on their own OctoPhysBench, the best overall Physics-IQ score (13.76 vs. 13.20 for the next-best method), and a human-study overall score of 3.84 vs. 3.12 for base model Wan2.2.
**Tools & method (≤3 sentences):** LoRA fine-tuning (~188.7M trainable params, ~3.8% of the backbone) of Wan2.2-TI2V-5B, with an alignment objective supervised by a frozen V-JEPA 2 Large teacher; trained on WISA and OpenVid-1M filtered for multi-event clips, on 4 NVIDIA L40 GPUs.
**Limitation (≤3 sentences):** The authors note the model is sensitive to ambiguous motion descriptions (e.g., a phrase readable more than one way), which more precise prompting mitigates.

## MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning
- **arXiv:** 2612.29441 · https://arxiv.org/abs/2612.29441
- **Submitted:** 2026-12-17
- **Authors:** Yiwei Lyu, Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Honglak Lee, Todd C. Hollon, Chiao Liu, Barbara De Salvo, Jieyu Lin
- **Qualifying affiliation(s):** Meta (Reality Labs) — Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Chiao Liu, Barbara De Salvo, Jieyu Lin (Yiwei Lyu: work done at Meta, also University of Michigan)
- **Categories:** cs.CV, cs.RO
- **Open release:** none stated (references a third-party eval repo only, no link to authors' own code/weights)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MEO-WM is an action-conditioned, V-JEPA-based world model that predicts future latent representations across multiple camera views at reduced compute, for zero-shot robotic planning. It also introduces Dynamic View Weighting (DVW), which reweights per-view planning error so a robot can execute non-greedy, U-shaped trajectories without explicit subgoals.
**Purpose (≤3 sentences):** Multi-view world models improve robotic planning but naive multi-view extensions are computationally expensive; the authors aim to cut that cost while keeping or improving planning accuracy, including for tasks that require non-greedy motion.
**Breakthrough (≤3 sentences):** The authors report ~6× lower predictor FLOPs than a naive three-view V-JEPA-AC extension and ~2× less compute than the single-view baseline, alongside large task-success gains (e.g., average success across 200 random sim scenes rising from 13% to 61.5%, and DVW raising a simulated grasp-and-move-banana task from 0% to 80%).
**Tools & method (≤3 sentences):** Builds on a frozen V-JEPA 2.1 ViT-L encoder with an action-conditioned predictor over multiple views, planned via CEM (10 iterations, 300 candidate actions); DVW upweights the wrist view 5× via a learned classifier. Trained on ~76K DROID trajectories using 4 nodes × 8 H200 GPUs.
**Limitation (≤3 sentences):** The authors note wrist-view upweighting "may reduce accuracy in ordinary manipulation" (so DVW is applied selectively), that planning without DVW "often results in greedy behavior or oscillation," and that several results rest on small trial counts (e.g., 10 episodes per fixed task).

## CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination
- **arXiv:** 2612.29413 · https://arxiv.org/abs/2612.29413
- **Submitted:** 2026-12-17
- **Authors:** Yiming Huang, Wojciech Zielonka, Siwei Zhang, Alexander Richard, Michael Zollhöfer, Lingjie Liu
- **Qualifying affiliation(s):** Meta — Wojciech Zielonka, Siwei Zhang, Alexander Richard, Michael Zollhöfer
- **Categories:** cs.CV
- **Open release:** project page only (yh2371.github.io/crowddirector); code/weights/demo release not explicitly stated
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** CrowdDirector is a hierarchical framework for multi-person motion generation: a social diffusion transformer (SocialDiT) first generates compact root/head/wrist trajectories for everyone in a scene under text and relational controls (proximity, gaze, orientation), then a body-motion model (BodyDiT) produces full-body motion for each person from those trajectories and social latents.
**Purpose (≤3 sentences):** The authors aim to generate controllable, socially coordinated motion for multiple people at once — including scaling to large crowds — rather than treating each person's motion independently.
**Breakthrough (≤3 sentences):** The authors report state-of-the-art results on Embody3D for text-to-motion, motion forecasting, and relational control, plus 24.4 FPS generation for 32-person scenes on a single NVIDIA A100, which they describe as 6–23× faster than baselines for crowds of 32–128 people.
**Tools & method (≤3 sentences):** Two-stage diffusion transformers — SocialDiT (16 blocks, temporal + social attention) and BodyDiT (11 blocks) — trained on the Embody3D dataset (6,115/1,400/1,636 train/val/test sequences) plus single-person supervision from HumanML3D and AMASS.
**Limitation (≤3 sentences):** The authors state the model captures social interaction mainly through spatial relationships and motion, without explicitly modeling scene geometry or object interactions, which they leave to future work.

## DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies
- **arXiv:** 2612.29367 · https://arxiv.org/abs/2612.29367
- **Submitted:** 2026-12-17
- **Authors:** Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, Yan Wang, Igor Gilitschenski, Boris Ivanovic, Marco Pavone, Xinshuo Weng
- **Qualifying affiliation(s):** NVIDIA — listed in the paper's affiliation block (alongside Johns Hopkins, University of Toronto/Vector Institute, Harvard, Stanford); the paper also notes "work done during an internship at NVIDIA" for one author
- **Categories:** cs.RO (primary), cs.AI, cs.CV, cs.LG
- **Open release:** closed-loop benchmark currently internal, authors say they "plan to open-source it separately"; project page with demo video (zsh2000.github.io/dangerworld/); code/weights not stated
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DangerWorld is a controllable driving world model that generates both safe and unsafe future driving videos, conditioned on visual history, the ego vehicle's meta-action, and a desired safety label, adapting a pretrained model (Cosmos 3) on a small set of real unsafe clips. The generated hazardous continuations are used to build a safety-critical evaluation benchmark and a fine-tuning dataset of safe-recovery trajectories for driving policies.
**Purpose (≤3 sentences):** Existing driving world models are trained mostly on safe footage and so tend to generate only safe futures even from risky input histories, limiting their use for safety evaluation and policy improvement; DangerWorld is built to generate plausible hazardous continuations on demand.
**Breakthrough (≤3 sentences):** The authors report the best general video-quality scores among compared generators (FID 4.97, FVD 51.4) and the best safety-critical danger/plausibility scores, and after fine-tuning six driving policies on the generated recovery data, closed-loop safety scores rise substantially (e.g., Epona 34.9→52.4, WorldDrive 49.0→65.4), which the abstract summarizes as "nearly 80%" fewer unsafe driving behaviors.
**Tools & method (≤3 sentences):** Adapts the Cosmos 3 omnimodal world model on real unsafe clips from the Nexar dashcam collision dataset plus nominal PAI driving data, filtering implausible generations with a VLM judge (GPT-6 Sol-based "DangerJudge"); fine-tunes six driving policies (e.g., Epona, DriveVLA-W0, WorldDrive, DriveWAM) on the resulting safe-recovery trajectories, trained on 48 NVIDIA H100 GPUs.
**Limitation (≤3 sentences):** The authors note unsafe generations can be hallucinated and require VLM filtering, that over-weighting out-of-distribution unsafe data reduces plausibility, and that the closed-loop benchmark remains internal rather than released.

## RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments
- **arXiv:** 2612.29176 · https://arxiv.org/abs/2612.29176
- **Submitted:** 2026-12-17
- **Authors:** David Durst, Yuguang Yue, Alex Ustimenko, Thomas Lane, Bo Deng, John Wu, Daniel Zhang, Anson Chen, Dian Jia, Kevin Logan, Janet Yu Jin, Yongzhen Qiu, Patrick Liu, Ziyu Guo, Chris Green, Karl Rehm, Yunze Zeng, Nameer Hirschkind, Anphu Dong, David O'Sullivan, Qi Wu, Jack Boever, Jesse Delan, Xiao Yu, Kyle Spence, Wenzhe Shi
- **Qualifying affiliation(s):** Roblox — all listed authors
- **Categories:** cs.LG, cs.AI
- **Open release:** none stated (training data is proprietary Roblox gameplay; no code/weights/demo release mentioned)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** RoPlay is a behavior-cloned agent that reads the Roblox game engine's scene-graph state (not pixels), trained on roughly 1 million hours of human gameplay across 16 Roblox games, to study how agent competency and human-likeness scale with data. It also introduces an inference protocol that pipelines predictions with gameplay to stay robust to latency and frame drops.
**Purpose (≤3 sentences):** The authors investigate whether and how scaling imitation-learning data produces more competent and more human-like agents in multiplayer 3D game environments, and how to keep such agents competitive under real-world network latency.
**Breakthrough (≤3 sentences):** The authors report the mean competency score across nine games rising from −0.96 to +1.23 as training data scales from 16k to 1M hours, human-likeness (rate at which annotators mistake the agent for a human) rising from 15% to 28% between 16k and 250k hours, and that their latency-aware inference protocol preserves baseline win rate at 100ms latency versus at most 12% win rate for the same model without it under stress.
**Tools & method (≤3 sentences):** A 1.2B-parameter imitation-learning model trained on scene-graph (not pixel) observations from proprietary Roblox gameplay logs across 16 games, fitting a data-scaling law (L = 0.814 + 3.87·D^−0.35); a 10Hz pipelined inference protocol with six 16.7ms subactions per 100ms interval handles latency and frame drops.
**Limitation (≤3 sentences):** The authors note the approach is restricted to Roblox games because it depends on the Roblox scene graph, does not address long-horizon goals such as completing a storyline, and uses a fixed model size with one training epoch per dataset, so it does not isolate the effects of model size or compute.

## Phy-Judger: Learned Physics Rewards for Joint Prompt and Video RL
- **arXiv:** 2612.28916 · https://arxiv.org/abs/2612.28916
- **Submitted:** 2026-12-17
- **Authors:** Hui Li, Jun Dan, Chaojie Mao, Yiyi Liao, Yu Liu, Siyu Zhu
- **Qualifying affiliation(s):** Alibaba — Jun Dan, Chaojie Mao, Yu Liu (Token Foundry, Alibaba); Hui Li interned at Token Foundry, Alibaba
- **Categories:** cs.CV
- **Open release:** authors state they "will release the code, checkpoints, and datasets" (project page: crystallee-ai.github.io/Phy-judger-pages/); not yet confirmed as released
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Phy-Judger is a vision-language reward model that localizes physical-law violations in generated video in both space and time and scores six physical dimensions, built from a 10,114-pair video preference dataset. It is used to jointly train a prompt rewriter and a video generator through online reinforcement learning.
**Purpose (≤3 sentences):** The authors target the narrowness of hand-crafted physics verifiers used in existing video-generation RL, which cover only limited physical properties, by replacing them with a learned, more general physics reward model.
**Breakthrough (≤3 sentences):** The authors report VBench-2.0 Physics score gains on two base generators (MiniMax-H3: 75.80%→78.83%; Wan2.1-1.3B: 59.76%→64.14%), a PhyWorldBench physical-commonsense improvement on MiniMax-H3 (0.155→0.203), and a 16.0-point win-loss margin in blinded human evaluation.
**Tools & method (≤3 sentences):** Built a 10,114-pair preference dataset spanning 25 sub-scenes across five physical categories, trained Phy-Judger as the reward model, then jointly optimized a prompt rewriter and the video generator (MiniMax-H3, Wan2.1-1.3B) via online RL.
**Limitation (≤3 sentences):** The authors note joint RL was evaluated on only two generators and may not transfer elsewhere, that only MiniMax-H3 received full before/after evaluation on PhyWorldBench and human study, and that the reward model's rationale-based scoring is slower than scalar reward models, increasing RL cost.

## PhyState: From RGB to Physics-Grounded 4D Latent World Models
- **arXiv:** 2612.28870 · https://arxiv.org/abs/2612.28870
- **Submitted:** 2026-12-17
- **Authors:** Yuqun Wu, Vikram Voleti, Mallikarjun Byrasandra Ramalinga Reddy, Henry Che, Wei Cao, Derek Hoiem, Shenlong Wang, Shimon Vainer, Mark Boss
- **Qualifying affiliation(s):** Stability AI — Vikram Voleti, Mallikarjun Byrasandra Ramalinga Reddy, Shimon Vainer, Mark Boss (Yuqun Wu, Wei Cao dual-affiliated with UIUC). FLAG: borderline — Stability AI is not on the core qualified-company list; included here as a notable industry generative-AI lab per the "comparable standing" allowance, flagged for review.
- **Categories:** cs.CV
- **Open release:** project page (phystate.github.io) with 4D visualizations/comparison videos; code/weights not stated
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** PhyState is a world model that forecasts a physics-grounded 4D future — 3D object locations, motion, and collisions — from a single RGB frame, instead of predicting pixels. It builds a compact latent space on top of a pretrained visual encoder, rolls it forward, and decodes 3D point tracks, velocities, and collisions with a 4D perception model.
**Purpose (≤3 sentences):** The authors aim to build a physically grounded latent representation for world-model forecasting that works from ordinary RGB input, rather than requiring 3D or depth sensors, while testing whether strong visual perception translates into strong forecasting.
**Breakthrough (≤3 sentences):** The authors report that, from a single RGB frame, PhyState matches PointWorld-L (which takes RGB-D input) on 3D point prediction (1.30cm overall error for both) and outperforms a video-generation baseline on real-world rope-manipulation control; they also find that good perception from a pretrained encoder does not guarantee good forecasting, and that 4D supervision produces a better latent than RGB reconstruction.
**Tools & method (≤3 sentences):** Compares five pretrained visual encoders feeding a latent rollout model, decoded into 3D point tracks/velocities/collisions via a 4D perception model (314M parameters, vs. 4B for the Cosmos-Edge baseline); trained on 31k synthetic Kubric scenes and DROID/PGND data using 16 NVIDIA H200 GPUs.
**Limitation (≤3 sentences):** The authors acknowledge real-world appearance drift from the sim-to-real gap (trained only on synthetic Kubric data), that velocity/collision predictions are not enabled for robotics due to data scarcity, and a failure case where the model misjudges gripper state when the gripper is occluded.

# Near-misses
- 2612.29444 · Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring · academic only — authors affiliated with MBZUAI and Linköping University; no industry affiliation found in the paper despite the automated "Google" hint (likely a false match, e.g. to an unrelated citation/Scholar link, not present in the actual affiliation block).
