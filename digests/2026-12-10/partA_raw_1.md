## DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion
- **arXiv:** 2612.15485 · https://arxiv.org/abs/2612.15485
- **Submitted:** 2026-12-09
- **Authors:** Yeji Choi, Paul Hyunbin Cho, Claire Kim, Jaewon Min, Jin Hyeon Kim, Jihye Park, Hyunhee Park, Park Min Kyu, Hyungju Chun, Jeany Son, Seungryong Kim
- **Qualifying affiliation(s):** Samsung — Jihye Park, Hyunhee Park, Park Min Kyu, Hyungju Chun (affiliation confirmed in the paper's author/affiliation block, alongside KAIST and POSTECH for the other authors). FLAG: borderline — Samsung is not on the core qualified list but is a comparable top-tier industry research lab.
- **Categories:** cs.CV
- **Open release:** none (project page only, no weights/code release mentioned: https://cvlab-kaist.github.io/DiFF3R)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** DiFF3R is a feed-forward method for reconstructing static 3D scenes from casually captured images that contain transient "distractor" objects. Instead of masking out distractor regions (leaving holes) or requiring dense captures, it completes the hidden static content directly within a 3D foundation model's feature space. The authors also release Distract3D, a paired clean-vs-distractor dataset for training and evaluating this setting.

**Purpose (≤3 sentences):** Prior distractor-robust 3D reconstruction methods either discard occluded regions, producing incomplete geometry, or need dense multi-view captures to disambiguate distractors from static content. The paper targets sparse, casual captures where distractors must be identified and their occlusion filled in without ground-truth distractor masks at inference time.

**Breakthrough (≤3 sentences):** The authors report that framing distractor removal as feature completion (via a flow-matching model that moves each view's features toward a distractor-free version) lets the model work without inference-time distractor masks. They add a novel-view synthesis branch, a distractor-aware contrastive loss, and adaptive token-wise inference to support this. The authors report the method is effective on real-world distractor reconstruction benchmarks, though specific benchmark numbers were not extracted from the abstract alone.

**Tools & method (≤3 sentences):** The method builds on a 3D foundation model's representation space and uses flow matching for cross-view feature completion, combined with a distractor-aware contrastive loss and adaptive token-wise inference. The authors introduce the Distract3D dataset, which pairs clean and distractor-inserted scenes (transient and static distractors) to train models to use cross-view consistency to tell them apart.

**Limitation (≤3 sentences):** Not independently verified beyond the abstract text fetched for this review; a full-paper read would be needed to confirm specific acknowledged limitations (observed, not stated).

---

## Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast
- **arXiv:** 2612.15464 · https://arxiv.org/abs/2612.15464
- **Submitted:** 2026-12-09
- **Authors:** Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar, Roni Sengupta, Xue Bai
- **Qualifying affiliation(s):** Adobe — listed as one of the paper's three institutional affiliations (UNC Chapel Hill, Adobe, University of Maryland) in the HTML author block; a footnote also reads "Work done during an internship at Adobe." The extracted HTML stripped the superscript markers linking specific author names to each affiliation, so the exact author(s) tied to Adobe could not be confirmed from the text alone. Note: the screening lead's flag of a ByteDance/TikTok affiliation does NOT hold up — the only mention of "TikTok" in the fetched text is as a test-video source ("test motion copying on TikTok"), not an author affiliation; no ByteDance affiliation appears anywhere in the author/affiliation block.
- **Categories:** cs.CV
- **Open release:** none (project page only, no weights/code release mentioned: https://editanimate.github.io)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents EditAnimate, which animates a still character image using motion from a reference video while applying a text-instructed edit (e.g., change movement direction or a limb's pose). It identifies a "reference shortcut" failure mode where naive fine-tuning causes the model to copy reference motion verbatim and ignore the instruction.

**Purpose (≤3 sentences):** Existing instruction-guided animation approaches tend to copy the reference motion rather than following the requested edit, because the training signal gives the model an easy shortcut. The paper aims to make the model attend to the fine-grained motion differences the instruction specifies, rather than just reproducing the reference.

**Breakthrough (≤3 sentences):** The authors add an "instruction contrast" term to the flow-matching training objective, which the authors report pushes the model to focus on instruction-caused motion differences instead of shortcutting to reference-copying. Although trained only on rendered video data, the authors report that EditAnimate generalizes to real people, filmed motion, and cartoon/animal characters. On in-the-wild videos, the authors report outperforming all compared methods, including commercial systems, at making the requested edit while preserving the rest of the reference motion.

**Tools & method (≤3 sentences):** The core method modifies a flow-matching generative objective with an instruction-contrast term, trained on rendered video data covering character motion edits. Evaluation uses in-the-wild video tests, including comparisons against commercial animation systems and testing on TikTok-sourced motion clips.

**Limitation (≤3 sentences):** Training data is restricted to rendered (synthetic) videos; generalization to real footage is claimed but represents a train/test domain gap (observed, not stated as a limitation by the authors in the fetched abstract). No further acknowledged limitations could be confirmed without a full-text read.

---

## Conformal Uncertainty Calibration for 3D Gaussian Splatting
- **arXiv:** 2612.15426 · https://arxiv.org/abs/2612.15426
- **Submitted:** 2026-12-09
- **Authors:** Melis Öcal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoğlu, Theo Gevers
- **Qualifying affiliation(s):** Bosch — via the UvA-Bosch Delta Lab, listed as the affiliation for Melis Öcal, Alexander Timans, Christian A. Naesseth, Sezer Karaoğlu, and Theo Gevers (alongside University of Amsterdam); the acknowledgments separately state the project "was generously supported by the Bosch Center for Artificial Intelligence." FLAG: borderline — Bosch is not on the core qualified list but is a comparable top-tier industry research lab, and the UvA-Bosch Delta Lab is a joint academic/industry lab rather than a pure funding credit.
- **Categories:** cs.CV, cs.LG, stat.ML
- **Open release:** code (public GitHub repository: https://github.com/basakmelisocal/conformal-3dgs)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper applies conformal prediction to calibrate uncertainty estimates for 3D Gaussian Splatting reconstructions. It produces pixel-wise prediction sets for novel views with finite-sample, distribution-free coverage guarantees, calibrated in image space where ground-truth views are available.

**Purpose (≤3 sentences):** 3D reconstruction from images is inherently ambiguous (sparse views, occlusions, optimization error) and ground-truth 3D is rarely available to validate uncertainty estimates directly. Existing uncertainty methods are often narrow, targeting one error source or application; the paper seeks a general, statistically guaranteed calibration framework.

**Breakthrough (≤3 sentences):** The authors report that conformal prediction can calibrate a wide range of existing uncertainty scores by working in image space, where held-out ground-truth views exist, rather than in 3D space where ground truth is scarce. Applied to 3D Gaussian Splatting, this yields calibrated uncertainty maps with finite-sample coverage guarantees. The authors report the calibrated uncertainty supports downstream tasks such as active view selection, free-space assertion, and risk-controlled pruning.

**Tools & method (≤3 sentences):** The method wraps conformal prediction around 3D Gaussian Splatting's rendered novel views, producing pixel-wise prediction sets rather than modifying the underlying splatting representation. Code is publicly released on GitHub. The paper spans cs.CV, cs.LG, and stat.ML, reflecting its statistical-calibration framing.

**Limitation (≤3 sentences):** Not independently verified beyond the abstract text fetched for this review; a full-text read would be needed to state the authors' own acknowledged limitations (observed, not stated).

---

## DAGR-WAM: Delayed Action-Gradient Release for World Action Models
- **arXiv:** 2612.14879 · https://arxiv.org/abs/2612.14879
- **Submitted:** 2026-12-09
- **Authors:** Enrique Sanchez, Brais Martinez, Isma Hadji, Georgios Tzimiropoulos
- **Qualifying affiliation(s):** Samsung AI Center – Cambridge — all four authors share this single stated affiliation. FLAG: borderline — Samsung is not on the core qualified list but is a comparable top-tier industry research lab.
- **Categories:** cs.CV, cs.RO
- **Open release:** none (no project page, code, or weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper studies World Action Models, which jointly train a video/image-editing backbone with an action policy. It identifies that letting the action-prediction loss reach the backbone early in training damages the backbone's representations in a way that persists through training.

**Purpose (≤3 sentences):** The authors aim to show why naively joint-training the action policy and visual backbone underperforms, and to fix it without architectural changes. They test simpler fixes (freeze-then-tune, gradient scaling, linear gradient ramps) and report these do not solve the problem.

**Breakthrough (≤3 sentences):** The authors propose Delayed Action-Gradient Release (DAGR): the action loss gradient is fully blocked from reaching the backbone for a set number of iterations, then released all at once, letting the policy learn from visual features while the backbone first adapts to the environment. The authors report that on LIBERO-Plus, DAGR raises a reproduced "ImageWAM" baseline from 81.8 to 87.8 using FLUX.2-4B, and from 84.8 to 88.3 using FLUX.2-9B, under matched training configurations. The authors attribute the original weak performance mainly to backbone adaptation rather than policy capacity.

**Tools & method (≤3 sentences):** The method is evaluated on the LIBERO-Plus benchmark using FLUX.2-4B and FLUX.2-9B as the image-editing/video backbone, reproducing an "ImageWAM" baseline for comparison. Ablations compare DAGR against freeze-then-tune, gradient scaling, and linear gradient-ramp schedules.

**Limitation (≤3 sentences):** Not independently verified beyond the abstract text fetched for this review; the authors' own stated limitations were not confirmed without a full-text read (observed, not stated).

---

## NaviCraft: Scaling Generalizable 3D Scene Editing in Native 3D Latent Space
- **arXiv:** 2612.14469 · https://arxiv.org/abs/2612.14469
- **Submitted:** 2026-12-09
- **Authors:** Yecong Wan, Fan Li, Mingwen Shao, Wangmeng Zuo
- **Qualifying affiliation(s):** Huawei Noah's Ark Lab — listed as one of the paper's three institutional affiliations (Harbin Institute of Technology, Huawei Noah's Ark Lab, Shenzhen University of Advanced Technology) in the HTML author block; the extracted text did not preserve which specific author(s) map to which affiliation. FLAG: borderline — Huawei is not on the core qualified list but is a comparable top-tier industry AI research lab.
- **Categories:** cs.CV
- **Open release:** none (project page only, no weights/code release mentioned: https://yecongwan.github.io/NaviCraft/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** NaviCraft edits 3D scenes directly in a native 3D latent space, rather than through intermediate 2D images or videos, to avoid the multi-view inconsistency that image/video-mediated editing tends to introduce. It combines a dedicated 3D VAE with an adapted pretrained diffusion transformer for text-guided editing.

**Purpose (≤3 sentences):** Editing 3D scenes via 2D image or video proxies makes it hard to keep edits consistent across views. The paper aims to perform text-guided 3D editing that generalizes across scenes while preserving cross-view consistency, by operating natively in 3D latent space.

**Breakthrough (≤3 sentences):** The authors introduce NaviVAE, which encodes unposed views into a compact 3D latent with semantic feature distillation to support generative modeling, and adapt a pretrained diffusion transformer with mapping modules plus flow matching to edit in that latent space. Training uses a four-stage process that first aligns text with 3D representations, then refines editing via reinforcement learning. The authors report gains in edit precision, cross-view consistency, and generalization across scenes, though specific numeric results were not extracted from the abstract alone.

**Tools & method (≤3 sentences):** The authors release NaviEdit-1M, a dataset of about one million cross-view-consistent editing samples, and NaviEdit-Bench, a benchmark for scalable 3D scene editing. The pipeline combines a 3D VAE (NaviVAE), a pretrained diffusion transformer adapted via mapping modules, flow matching, and a reinforcement-learning refinement stage.

**Limitation (≤3 sentences):** Not independently verified beyond the abstract text fetched for this review; the authors' own stated limitations were not confirmed without a full-text read (observed, not stated).

---

## Anymotion: A Dataset, Benchmark, and Baseline for Controllable Human Motion Editing
- **arXiv:** 2612.14282 · https://arxiv.org/abs/2612.14282
- **Submitted:** 2026-12-09
- **Authors:** Haiyang Yan, Jianxin Sun, Yuhan Wu, Libin Wang, Zhiwei Li, Man Zhang, Jingdong Chen, DanDan Zheng
- **Qualifying affiliation(s):** Ant Group — listed as one of the paper's four institutional affiliations (Institute of Automation CAS, School of Future Technology UCAS, Ant Group, Beijing University of Posts and Telecommunications) in the HTML author block. Jingdong Chen is a researcher publicly associated with Ant Group; the extracted HTML did not preserve the numbered superscripts tying each of the 8 authors to a specific affiliation, so the exact Ant Group author(s) could not be fully confirmed from the text alone. FLAG: borderline — Ant Group is not on the core qualified list but is a comparable top-tier industry lab (as instructed, comparable in standing to Alibaba).
- **Categories:** cs.AI
- **Open release:** none (no project page, code, or weights link found)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** The paper presents AnyMotion, a system for editing human motion across arbitrary scenes and actions while keeping the person's identity consistent. It builds a hierarchical taxonomy of motion-edit categories (6 major, 527 fine-grained classes) and a large paired dataset for training and evaluation.

**Purpose (≤3 sentences):** The authors aim for an "open-world paradigm" for controllable, identity-consistent human motion editing, rather than narrow, scene- or action-specific editing. This requires both a sufficiently broad labeled dataset and a method that generalizes across the taxonomy's categories.

**Breakthrough (≤3 sentences):** The authors introduce HME-1M, a dataset of about 1.04 million editing quadruplets built from their taxonomy, and a two-stage "Skeleton Chain-of-Thought" pipeline: a multimodal LLM first plans target skeletal keypoints and "MetaQueries," and a diffusion transformer then generates the motion. They also introduce Human Motion-Bench, a motion-centric benchmark with fine-grained, multi-category metrics, and the authors report state-of-the-art results across diverse editing scenarios (specific numeric comparisons were not extracted from the abstract alone).

**Tools & method (≤3 sentences):** The pipeline separates high-level planning (multimodal LLM producing target skeletal keypoints/MetaQueries) from low-level generation (a diffusion transformer), trained and evaluated on the authors' HME-1M dataset and Human Motion-Bench benchmark.

**Limitation (≤3 sentences):** Not independently verified beyond the abstract text fetched for this review; the authors' own stated limitations were not confirmed without a full-text read (observed, not stated).

---

## Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering
- **arXiv:** 2612.14084 · https://arxiv.org/abs/2612.14084
- **Submitted:** 2026-12-08
- **Authors:** Peiyu Xu, Lifan Wu, Bowen Xue, Milos Hasan, Shuang Zhao
- **Qualifying affiliation(s):** NVIDIA Research — Lifan Wu, Bowen Xue, Miloš Hašan (affiliation confirmed in the HTML author block, with NVIDIA email addresses {lifanw, bowenx, mhasan}@nvidia.com listed for these three authors).
- **Categories:** cs.CV
- **Open release:** none (project page only, no weights/code release mentioned: https://xupaya.github.io/dragent/)
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** Dr.Agent reconstructs real scenes into an editable, re-renderable form (explicit shapes, materials, lights, cameras) for uses such as simulation, AR, and training 3D generative models. It splits the work between vision-language agents, which write and revise a scene program, and a differentiable path tracer, which fits continuous parameters.

**Purpose (≤3 sentences):** Editable scene reconstruction requires both discrete structural decisions (object representation, material model choice) and continuous parameter fitting (poses, material values), and prior methods often need manual per-scene tuning of initialization/optimization settings. The paper aims to automate both the structural and tuning decisions.

**Breakthrough (≤3 sentences):** The vision-language agents write and iteratively revise a scene program (shapes, materials, lights, cameras), while the differentiable path tracer fits continuous parameters and reports back which parts of the program need revision; the agents also choose initialization and optimization settings per scene rather than relying on manual tuning. On phone-video indoor tours and public DSLR captures, the authors report their reconstructions match held-out photos more closely than other editable-scene methods and achieve the lowest Chamfer distance to laser scans where available. The authors report the resulting scenes can be relit and edited like any path-traced scene.

**Tools & method (≤3 sentences):** The system combines vision-language agents for program synthesis/revision with a differentiable path tracer (built on the Falcor2 renderer per the paper's references) for continuous parameter fitting. Evaluation data includes phone-captured indoor video tours and public DSLR image captures, with laser-scan ground truth used for Chamfer-distance comparisons where available.

**Limitation (≤3 sentences):** Not independently verified beyond the abstract text fetched for this review; the authors' own stated limitations were not confirmed without a full-text read (observed, not stated).

# Near-misses
(none — all 7 leads verified as qualifying papers)
