# Part B — Research → Product
Window: last 90 days (2026-09-03 to 2026-12-02). Daily light check (not the Monday full sweep). Products: 0 new, 1 updated.

---
## Roblox Web Play — Public Beta (player-facing browser play, gradual global rollout)
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-01 · **Update**
- **Surface:** Roblox browser client ("Play in browser" button on the game detail page), Chrome on Windows, macOS and Android
- **Primary source:** https://devforum.roblox.com/t/web-play-public-beta-now-rolling-out/5011667
- **Underlying research:** no traceable paper
- **Availability:** Public beta, gradually rolling out globally over "the next couple of months"; no waitlist/invite to try it once it reaches an account. Minimum device spec is enforced for players (e.g. Redmi A5/Pixel 6 on Android; 5th-gen Intel Core i5 (2015)+ on Windows/Intel Mac; all Apple Silicon Macs qualify) — not enforced when creators test via Creator Hub.

**What shipped (≤3 sentences):** Update since 2026-11-20: Roblox moved Web Play — the WebGPU-rendered browser client previously limited to a Creator Beta (creators testing their own published game) — into a Public Beta that any player can reach via a "Play in browser" button, rolling out gradually worldwide. This widens the audience from creators-only testing to real players on Chrome across Windows, macOS and Android, with a minimum hardware bar enforced only for players (not creators).
**What research it translates (≤3 sentences):** This is an engineering/infrastructure milestone (porting the Roblox client's rendering and runtime to a browser via WebGPU) rather than a model release; no paper is cited and none was found.
**Practical significance (≤3 sentences):** Roblox states this lets any player try a Roblox game in-browser without installing the native app, which previously required the desktop/mobile client; it is explicitly a beta with gradual rollout, not available to every account yet. Known issues Roblox discloses: hitching on entering new areas, higher memory use than the native client, blurry/incorrectly-sized UI, and Chrome defaulting to the integrated GPU on dual-GPU Windows PCs.
**Engineering details (≤3 sentences):** Builds on the WebGPU rendering backend switch logged 2026-11-20 (replacing WebGL, fixing missing grass/terrain decoration, color-pixel artifacts on Intel Macs, blurry UI/emissive surfaces, distorted avatars/lighting, plus texture streaming and faster instancing). Bug reports route to a new "Roblox Application & Web / Web-Play" forum category.
**Limitation / caveats (≤3 sentences):** Not GA — gradual, account-by-account rollout over months, and gated behind a minimum device spec for players. The announcement does not describe any new 3D/rendering capability beyond what was already logged for the WebGPU switch; the material change here is availability (creator-only → public player beta), which is why this is logged as an update rather than a new product.

### Announced only (not yet usable)
(none newly found in this window)

Near-misses: Roblox "[Action Required] Avatar Joint Upgrade on February 18" (2026-12-01, devforum) — mandatory-migration deadline notice for an existing avatar-rigging system, not a new capability, dropped. Roblox "[Studio Beta] UI Particles" / ParticleEmitter2D (devforum, posted 2026-11-19) — 2D UI particle system, off-topic (not 3D/world/engine), dropped. Epic "MetaHuman Creator Web Application is being Discontinued" (forums.unrealengine.com, 2026-12-02) — deprecation notice, not a shipped product, dropped. NVIDIA "Path of Exile 2 GeForce and RTX Spark Game Ready Driver" (2026-12-01) — DLSS 4.5 added to three more games, "one more game adopting an existing feature" per the skill's rule, dropped. Unity 6000.6.11f1 (2026-11-26) — routine point release, dropped as minor patch. Kling API changelog entry (2026-11-25) extending an existing simpler-API style to older Kling Image versions — developer-ergonomics change, not a new capability, dropped. Alibaba Model Studio additions in window (Zhipu GLM-5.4, a generic decision-model) — untracked company or off-topic, dropped.

Verification: double-checked each item's URL, date, company and tier against its primary source (devforum.roblox.com, forums.unrealengine.com, developer.nvidia.com/blog, nvidia.com/en-us/geforce/news, unity.com, blog.playstation.com, blog.adobe.com, help.aliyun.com, klingai.com, ai.meta.com, machinelearning.apple.com, ea.com/news, news.ubisoft.com fetched directly for this run); the Roblox Web Play Public Beta item was confirmed via its own devforum thread (canonical topic ID 5011667).
