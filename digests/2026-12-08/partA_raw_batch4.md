## MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation
- **arXiv:** 2612.10066 · https://arxiv.org/abs/2612.10066
- **Submitted:** 2026-12-06
- **Authors:** Agneet Chatterjee, Chitta Baral, Yezhou Yang, Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha
- **Qualifying affiliation(s):** Adobe Research — Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha (Agneet Chatterjee also lists Adobe Research, internship)
- **Categories:** cs.CV
- **Open release:** demo (project page https://motif-video.github.io; no stated code/weights release)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** MoTIF is a video generation framework that independently controls each subject's identity, trajectory, and motion in multi-subject scenes, using factorized controls extracted from in-the-wild videos and regional attention to bind each subject to its own controls. It is trained with LoRA adapters (rank 256) on a frozen diffusion transformer using ~19k licensed stock clips with ~64k subjects.

**Purpose (≤3 sentences):** Existing multi-subject video generation methods struggle to keep each subject's identity, motion and trajectory independently controllable, especially as the number of subjects grows or when transferring motion to subjects in different spatial arrangements than the source.

**Breakthrough (≤3 sentences):** The authors report 2.5x the identity accuracy of the best baseline and a 17% reduction in pose error for multi-subject temporal composition; at 90° motion rotation, facing error is 52.7% lower than the best baseline; text-based trajectory control succeeds in 67% of cases versus at most 13% for baselines; scaling from 2 to 6 subjects raises PA-MPJPE by only 2.5mm and lowers ID accuracy by only 3.6%.

**Tools & method (≤3 sentences):** Subjects are segmented with SAM 3 and identity images synthesized with FLUX.2; regional attention binds each subject to its own factorized (motion, trajectory, identity) controls. Training used A100 GPUs in bf16 for ~8k steps with effective batch size 16.

**Limitation (≤3 sentences):** The authors note weaker handling of overlapping subjects, only 2D (not 3D) trajectory control, no explicit facial-expression control, and that motion-transfer accuracy degrades under large rotations (facing error +9.5° from 0° to 90°). Text-based trajectory control only succeeds 67% of the time.

## Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction
- **arXiv:** 2612.09450 · https://arxiv.org/abs/2612.09450
- **Submitted:** 2026-12-06
- **Authors:** Chuyang Ke, Nikhil Vemuri, Kuangxiao Gu, Gabriele Serussi, Kfir Aberman, Noam Malali, Chaim Baskin
- **Qualifying affiliation(s):** Google DeepMind — Kfir Aberman; also Decart.ai (FLAG: borderline) — Chuyang Ke, Kuangxiao Gu, Gabriele Serussi, Noam Malali, Chaim Baskin
- **Categories:** cs.CV, cs.LG
- **Open release:** demo (project page https://chuyangke.github.io/recover-then-reinforce/; no GitHub code or weights release mentioned)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper proposes Recover, Then Reinforce (RTR), a two-stage post-training method for improving long-horizon interaction quality in distilled, real-time video world models. It first transfers a fine-tuning update from the non-distilled teacher model to the distilled generator, then refines the result with a reinforcement-learning method (DAVPO) that credits each video chunk at both short and long horizons.

**Purpose (≤3 sentences):** Distilled real-time video world models (built on the Lucy 2.5 base model) degrade over long interaction horizons, drifting from the intended trajectory during tasks like ball play, pet following, or punching-bag interaction.

**Breakthrough (≤3 sentences):** On the Lucy model, RTR reduces trajectory error relative to baseline by 73.6% (ball interaction, authors' headline number; Table 1 shows 0.421→0.111), 67.8% (cat following, 0.709→0.228) and 21.3% (punching bag, 0.784→0.617). Over the last 20 frames of ball clips specifically, RTR cuts error by 43% versus the recovery-only ablation, and the dual-horizon DAVPO credit assignment improves over training-window-only credit by 20.7%.

**Tools & method (≤3 sentences):** Built on Lucy 2.5 (Decart) with rank-256 LoRA, 600 reinforcement steps, groups of 16 rollouts, an 8-chunk credit window, and AdamW (lr 1e-5); SAM 3 is used for evaluation tracking. Datasets: ~990 ball-interaction videos, ~498 cat-following videos, ~617 punching-bag videos (each at 1280x720, 160 frames), plus qualitative-only garment-zipping clips.

**Limitation (≤3 sentences):** The authors state RTR's reward signals require physical interactions whose progress can be tracked through continuous states; events involving structural changes (e.g., glass breaking) are harder to track and quantify, and extending RTR to such events is left as future work. No GPU type, count, or training wall-clock time is reported.

## From Unified Scene Tokens to Adaptive Gaussians for Compact 3D Reconstruction and Understanding
- **arXiv:** 2612.09495 · https://arxiv.org/abs/2612.09495
- **Submitted:** 2026-12-06
- **Authors:** Renhe Zhang, Jiabao Xu, Jie Sun, Lizhuang Ma, Xin Tan
- **Qualifying affiliation(s):** Huawei Technologies (Theory Lab, 2012 Labs) — FLAG: borderline
- **Categories:** cs.CV
- **Open release:** none (no code, weights or project page found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** USTAG is a feed-forward framework for joint 3D reconstruction and scene understanding that merges spatially close, instance-consistent cross-view tokens into compact unified scene tokens, then adaptively decodes Gaussians based on local visual complexity. On ScanNet it uses about 9K Gaussians, roughly 7% of the count used by the prior pixel-wise joint method SIU3R, while matching or beating its accuracy.

**Purpose (≤3 sentences):** Prior feed-forward joint 3D reconstruction-and-understanding methods allocate one Gaussian per pixel regardless of scene complexity, which wastes memory and compute on simple regions.

**Breakthrough (≤3 sentences):** At 2 views, USTAG's ~9K-Gaussian model reaches PSNR 27.32 / mIoU 67.38 / mAP 33.82 on ScanNet versus SIU3R's 131K Gaussians, 113ms inference and 248 FPS — USTAG runs at 144ms and 490 FPS using 9.6MB of storage versus SIU3R's 120MB. On 3D referring segmentation, USTAG reaches 52.45 mIoU versus SIU3R 49.73, Uni3R 21.16, and LSM 19.03; zero-shot on ScanNet++ it reaches PSNR 29.82 / mIoU 31.54 without fine-tuning.

**Tools & method (≤3 sentences):** Trained and evaluated on ScanNet (following SIU3R's split/preprocessing) with zero-shot testing on ScanNet++; training used 8 GPUs with 48GB memory each, global batch size 16, AdamW with cosine decay, at 256x256 resolution.

**Limitation (≤3 sentences):** Gaussian count scales with view count (about 9K at 2 views, 33K at 4 views, 50K at 8 views), and the lighter ~2K-Gaussian variant loses some detail-preservation gains of the 9K model (PSNR 26.52 vs 27.32). Training/evaluation is limited to 256x256 resolution (observed, not stated).

# Near-misses
- 2612.10133 · Global Time, Local Blocks: Generating Minute-Long Videos from Action Schedules · no industry author
- 2612.10095 · Catching and Repairing Parallax Blindness in Feed-Forward 3D Reconstruction · affiliation unverifiable
- 2612.09913 · HumanWay: Human-Centric Social Reasoning and Trajectory-Guided Planning for Zero-Shot Vision-and-Language Navigation in Dynamic Multi-Human Environments · no industry author
- 2612.09871 · Adaptive Residual Transport for Counterfactual World Models · no industry author
- 2612.09794 · Decoupling Spatial Memory in Navigation World Models · no industry author
- 2612.09748 · ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders · no industry author
- 2612.09739 · CryoSHARP: A Unified Gaussian Splatting Framework for Homogeneous and Heterogeneous Cryo-EM Reconstruction · off-topic
- 2612.09657 · Zero-Shot Control from Latent World Models via Compiled Transition Memory · no industry author
- 2612.09639 · DEWM: Disentangling Physical Dynamics from Sensor Thresholds in Event-Based World Models for Robotic Manipulation · no industry author
- 2612.09618 · Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors · no industry author
- 2612.09601 · Physics-Aware Retargeting and Minute-Scale Motion Tracking on a Real Robot · affiliation unverifiable
- 2612.09524 · ParS3R: Feed-Forward Part-Aware Hierarchical Semantic 3D Scene Reconstruction · no industry author
- 2612.09464 · Learning First-Order Symbolic Visual World Models for Multi-Skill Robot Manipulation · no industry author
- 2612.09444 · SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model · no industry author
- 2612.09437 · Hear the Contact: Retargeting Human Hand Motion and Sound to a Dexterous Robot Hand with an Acoustic World Model · no industry author
- 2612.09386 · EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction · no industry author
- 2612.09378 · Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models · no industry author
