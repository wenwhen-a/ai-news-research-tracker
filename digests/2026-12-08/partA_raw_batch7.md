## AtlasField: Learning Textured 3D Assets as Continuous Atlases
- **arXiv:** 2612.08203 · https://arxiv.org/abs/2612.08203
- **Submitted:** 2026-12-04
- **Authors:** Slava Elizarov, Alexey Bokhovkin, Konstantinos Tertikas, Mehmet Kerim Yucel
- **Qualifying affiliation(s):** Canva — all authors; FLAG: borderline (Canva not on the core list, but is the authors' sole stated industry affiliation, no academic co-affiliation found)
- **Categories:** cs.CV, cs.GR
- **Open release:** none
- **Shipped counterpart:** none found

**Summary (≤3 sentences):** AtlasField represents the geometry, appearance, and chart support of a 3D asset as continuous fields over a UV atlas, with a boundary transition map that joins atlas cuts and metric-guided meshing that converts the result into a mesh keeping its native UVs. The authors propose surface-structure metrics (false-connection/false-disconnection rates, paired geodesic distortion) because Chamfer distance misses incorrectly joined or split surfaces. An AtlasField-based generator turns images into textured meshes 1.5–5x faster than compared baselines.

**Purpose (≤3 sentences):** AI-generated 3D assets look good but are hard to use in graphics pipelines: 3D-space generators can merge nearby surfaces, UV unwrapping fragments meshes, and prior atlas-based generators store the surface on a lossy pixel grid with unjoined chart boundaries. AtlasField aims to keep atlas-based generation's benefits while fixing its resolution and boundary problems.

**Breakthrough (≤3 sentences):** The authors report the AtlasField-VAE autoencoder wrongly joins under 1% of point pairs that should stay apart, versus over 80% for 3D-space models, and wrongly splits under 1% of pairs that should stay joined, versus over half for raster-atlas methods. Its Chamfer distance is close to the best 3D-space autoencoders while reconstructing texture most faithfully. Outputs include native atlases and separable parts that can be retextured or decomposed without unwrapping or segmentation.

**Tools & method (≤3 sentences):** Geometry, appearance and chart-support are encoded as continuous fields over a UV atlas rather than a fixed pixel grid; a boundary transition map stitches atlas cuts together, and metric-guided meshing produces the final mesh with native UVs preserved.

**Limitation (≤3 sentences):** The paper does not state training data scale, compute budget, or hardware used; the comparison is confined to the authors' own surface-structure metrics and Chamfer distance against named baselines, with no stated failure cases or generalization limits (observed, not stated).

# Near-misses
- 2612.08303 · A Video Diffusion Transformer as a Better Gaussian Atlas Generator Without Rendering Losses · no industry author (sole author at Knox College)
- 2612.08301 · Action-Efficient Planning with Memory-Augmented Latent World Models · off-topic (robot-pushing planning task, no 3D/game framing; authors appear academic)
- 2612.08286 · Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction · no industry author (Sapienza University of Rome, University of St. Gallen)
- 2612.08226 · SlipWM: A Transmission-Aware World Model for Robotic Colonoscopy · off-topic (medical robotics)
- 2612.08199 · AVANT: Agentic Audio-Video Editing with Attention Control · off-topic (general audio-video editing, not 3D/world-model/game)
- 2612.10935 · ManyUp: Multi-View Any Feature Upsampling · no industry author (KAIST AI)
- 2612.10944 · JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control · no industry author (Shanghai Jiao Tong University)
- 2612.08176 · Learning LiDAR-Derived Tree Geometry From RGB-D Toward Leaf Area Estimation · off-topic (forestry/remote sensing)
- 2612.08164 · DAH-GS: Degradation-Aware Hyperspectral Gaussian Splatting from Compressive Spectral Measurements · off-topic (hyperspectral/scientific imaging application, not game/3D content)
- 2612.08160 · Kinematics-Enhanced Global Human Motion Capture with a Moving Monocular Camera and Sparse Inertial Sensors · no industry author (University of Science and Technology Beijing, University of Chinese Academy of Sciences)
- 2612.08128 · Lost in Rotation: Video World Models Cannot Track SO(3) State · no industry author (University of Edinburgh)
- 2612.08121 · BRAID: Band-Gate Routed Attention with Interleaved Detail for Affordable Video Diffusion Transformers · off-topic (general video-diffusion efficiency, not world-model/game specific)
- 2612.08093 · Single-Camera Gait Monitoring After Botulinum Toxin in Hereditary Spastic Paraplegia · off-topic (medical)
