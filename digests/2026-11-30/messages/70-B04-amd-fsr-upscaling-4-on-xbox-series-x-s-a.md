**[B04 · Update] AMD FSR Upscaling 4 on Xbox Series X|S (and ROG Xbox Ally)**
- **Company:** AMD (borderline) / Microsoft Xbox
- **Status:** GA · **Released:** 2026-11-04 · **Update**
- **Surface:** Engine/console SDK (Microsoft GDK sample + AMD FSR SDK integration)
- **Primary source:** <https://developer.microsoft.com/en-us/games/articles/2026/11/amd-fsr-upscaling-4-is-now-available-for-xbox/>
- **Underlying research:** no traceable paper
- **Availability:** Shipping now to Xbox developers via the Microsoft GDK sample; targets Xbox Series X|S and ASUS ROG Xbox Ally handhelds. Free to licensed Xbox developers.

**What shipped:** Update since 2026-09-13 (prior first_seen for the tracked "AMD FSR SDK 2.3" line): Microsoft and AMD brought machine-learning-based FSR Upscaling 4 (the GDK sample text calls it "FSR 4.1") natively to Xbox Series X|S and the ROG Xbox Ally, via a GDK sample with "Full" and "Lite" INT8 model variants tuned for the consoles' RDNA 2-based GPUs.
**What research it translates:** FSR Upscaling 4 is AMD's INT8 neural super-resolution model, the same ML upscaling lineage already tracked moving from RDNA 4 to RDNA 3 (FSR SDK 2.3) and RDNA 2 (FSR SDK 2.4) on PC; this item is the same model family's first shipped console (fixed-hardware, GDK) deployment path rather than a new model.
**Practical significance:** Microsoft publishes concrete per-frame GPU-cost tables (e.g., Series X Full model: 1.95ms at 1440p output, 3.86ms at 4K; Series S Full: 2.9–5.2ms), letting Xbox developers budget ML upscaling cost directly against FSR 3 as a fallback.
**Engineering details:** The GDK sample lets developers toggle between Full, Lite, and FSR 3 with on-screen quality/performance metrics; the page is internally inconsistent about naming ("Upscaling 4" in the title vs. "FSR 4.1" in the sample text).
