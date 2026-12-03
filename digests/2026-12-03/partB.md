# Part B — Research → Product
Window: last 90 days (2026-09-04 to 2026-12-03). Qualifying products: 4 (2 new, 2 updated).

Daily light check (not the weekly full sweep): scope narrowed to ten primary surfaces — NVIDIA developer blog/GeForce news, Unreal Engine news/blog/forums, Unity blog/release notes, Roblox newsroom/devforum, Adobe blog, Tencent Hunyuan, ByteDance Volcano Engine/BytePlus/Seed, Alibaba Cloud Model Studio, Kuaishou Kling, PlayStation Blog — for items dated 2026-11-26 to 2026-12-03.

---
## Tencent Hy3D 3.6
- **Company:** Tencent
- **Status:** GA · **Released:** 2026-11-30 · **New**
- **Surface:** cloud API (Tencent Cloud TokenHub) + studio tools (Tencent Design Miora, LAP, WorkRally) + consumer app (Hunyuan 3D Creation Engine)
- **Primary source:** https://www.prnewswire.com/news-releases/tencent-launches-hy3d-3-6-to-advance-professional-3d-asset-generation-302952420.html
- **Underlying research:** no traceable paper (the release names no paper; the model's earlier generation is documented in "Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation," arXiv:2501.12202, but Tencent does not state this as 3.6's basis, so it is not recorded as the underlying paper)
- **Availability:** API via Tencent Cloud TokenHub (100 free trial credits for new users, no paid pricing stated); integrated into Tencent Design Miora, LAP (Tencent Games' asset platform) and WorkRally; the consumer Hunyuan 3D Creation Engine site offers 5 free generations/day; no open-weights statement for this version.

**What shipped (≤3 sentences):** Tencent released Hy3D 3.6 on November 30, 2026, a 3D-asset generation model upgrade aimed at professional workflows, adding higher-fidelity high-poly geometry with clearer component boundaries and physically-based-rendering (PBR) texture generation for skin, fabric, metal, wood and leather. It ships as an API on Tencent Cloud TokenHub and is built into three internal/partner tools: Miora, LAP, and WorkRally.
**What research it translates (≤3 sentences):** Tencent states the version involved changes to training data, a variational-autoencoder-plus-diffusion-transformer architecture, and post-training via supervised fine-tuning and direct preference optimization, but names no specific paper for this release; the Hy3D line's earlier generations are documented in arXiv:2501.12202 (Hunyuan3D 2.0) and a since-superseded 3.0 system card.
**Practical significance (≤3 sentences):** Tencent states that in blind evaluations with "hundreds" of professional 3D artists and modelers, Hy3D 3.6 "significantly outperformed comparable models" on geometry quality, texture quality and usability, and that the Hy3D family has passed 6.53 million community downloads. These are Tencent's own, unpublished-methodology results.
**Engineering details (≤3 sentences):** Delivered as a self-serve cloud API (TokenHub) with trial credits rather than a standalone desktop tool; embedded into Tencent's own creative/production pipelines (Miora, LAP, WorkRally) rather than released as an open model.
**Limitation / caveats (≤3 sentences):** The press release gives no comparison baselines, scores, or evaluation methodology for its performance claim, and states no paid pricing tier beyond the trial credits (observed, not stated: no benchmark numbers published).

---
## Roblox Studio — Next Generation Physics Solver
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta, opt-in) · **Released:** 2026-12-02 · **New**
- **Surface:** engine / studio tool (Roblox Studio)
- **Primary source:** https://devforum.roblox.com/t/studio-beta-next-generation-physics-solver-a-more-stable-foundation-for-physics/5012672
- **Underlying research:** no traceable paper
- **Availability:** Studio-only opt-in beta (File > Beta Features, then set Workspace.NextGenerationPhysicsSolver = Enabled); not usable in published/live games yet.

**What shipped (≤3 sentences):** Roblox's Physics Team shipped a Studio Beta of a ground-up replacement for its rigid-body physics solver, targeting stability problems in part stacks, high mass-ratio setups, long constraint chains, stiff systems, and aerodynamic mechanisms. Roblox states it works with the same parts, constraints, and APIs developers already use.
**What research it translates (≤3 sentences):** No traceable paper for this specific solver; Roblox's prior (different) solver work was described only in a 2020 engineering blog post on a Projected Gauss-Seidel / hybrid LDL-PGS method, not a formal publication, and that post is not cited here.
**Practical significance (≤3 sentences):** Roblox states the new solver addresses long-standing instability in complex vehicles, machinery and aerodynamic builds; creators can enable it per-place to compare behavior against the existing solver before any live-game rollout.
**Engineering details (≤3 sentences):** Enabled via a new Workspace.NextGenerationPhysicsSolver property after turning on the beta flag; Roblox states the new solver currently runs slower than the existing one pending performance work, and some mechanisms may need re-tuning.
**Limitation / caveats (≤3 sentences):** Roblox states this beta is "for Studio testing only," so publishing a place does not switch a live game to the new solver; an opt-in for live games is planned as a later, undated phase.

---
## Roblox AnimatedImage (2D animation system)
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta) · **Released:** 2026-12-02 · **Update**
- **Surface:** engine / studio tool (Roblox Studio)
- **Primary source:** https://devforum.roblox.com/t/early-access-program-build-2d-games-with-animatedimages/4960734
- **Underlying research:** no traceable paper
- **Availability:** Opt-in Studio Beta (File > Beta Features); still cannot publish live games using AnimatedImage.

**What shipped (≤3 sentences):** Update since 2026-10-29: Roblox closed the invitation-gated "AnimatedImages Early Access Program" and relaunched the feature as a self-serve, opt-in Studio Beta — a tier change from Announced-only to Public beta/preview (per https://devforum.roblox.com/t/studio-beta-animatedimage-bring-your-2d-animations-to-roblox/5012654, 2026-12-02). Creators can now import Aseprite files, GIFs, spritesheets or image series as a new AnimatedImage asset type and drive playback with a new AnimationPlayer instance and AnimationClipProvider API. Roblox states clip playback is not yet synced across clients and Creator Hub support is incomplete.
**What research it translates (≤3 sentences):** No traceable paper; this is an engine/tooling feature, not a published research result.
**Practical significance (≤3 sentences):** Any creator can now opt in without an application, versus the prior invite-only program; Roblox still blocks publishing live games with the feature during this beta, so the practical reach remains Studio-only.
**Engineering details (≤3 sentences):** New AnimatedImage asset type stores frames, clips and timing; played on an ImageLabel via AnimationPlayer; custom clips can be built at runtime with AnimationClipProvider.
**Limitation / caveats (≤3 sentences):** Roblox states known gaps include no full Creator Hub support, no clip preloading via ContentProvider:PreloadAsync(), and playback not synced across clients; live-game publishing remains blocked.

---
## Roblox Web Play (browser client)
- **Company:** Roblox
- **Status:** Public beta/preview (Public Beta, gradual global rollout) · **Released:** 2026-12-01 · **Update**
- **Surface:** app (browser-based client)
- **Primary source:** https://devforum.roblox.com/t/sharper-web-play-rendering-with-webgpu/4996719
- **Underlying research:** no traceable paper
- **Availability:** Chrome on macOS, Windows and Android, rolling out gradually to players globally over "a couple of months"; minimum device specs apply (e.g. ~5th-gen Intel Core i5 or Apple Silicon on desktop, mid-range Android phones); no minimum spec enforced for creators testing their own games.

**What shipped (≤3 sentences):** Update since 2026-11-20: Roblox moved Web Play from a creators-only Creator Beta (for testing one's own games) to a Public Beta that lets any player run published Roblox games directly in Chrome, per https://devforum.roblox.com/t/web-play-public-beta-now-rolling-out/5011667 (2026-12-01). Roblox states access is rolling out gradually and "not all players will have access immediately."
**What research it translates (≤3 sentences):** No traceable paper; this is a browser-rendering/engine-delivery change (prior step moved the renderer from WebGL to WebGPU on 2026-11-19).
**Practical significance (≤3 sentences):** Roblox states this expands Web Play from a creator-only testing surface to a route by which ordinary players can access Roblox games without installing the native client, subject to minimum device specs.
**Engineering details (≤3 sentences):** Requires Chrome; desktop needs roughly a 5th-gen Intel Core i5 (2015) or better, or any Apple Silicon Mac; Android needs a phone class around a Redmi A5/Galaxy A15 5G/Galaxy S10/Pixel 6 or better; devices below spec do not see the "Play in browser" button.
**Limitation / caveats (≤3 sentences):** Roblox states the public rollout is gradual (expected to take a couple of months) and is currently limited to Chrome on three OS families; no timeline given for other browsers.

### Announced only (not yet usable)
- Roblox Studio Terrain tools — Signed Distance Fields, Virtual Texturing, Projected Decals · Roblox · 2026-12-02 · https://devforum.roblox.com/t/create-expansive-immersive-worlds-signed-distance-fields-virtual-texturing-and-projected-decals/5012799 (application-gated Terrain Early Access Program; converted terrain cannot be published/Team-Create-shared; Roblox states full launch is targeted for next year)

Near-misses: NVIDIA GeForce Game Ready Driver (2026-12-01) added DLSS Super Resolution/4.5 to Path of Exile 2, Rayman Legends Retold and Assetto Corsa EVO — excluded as routine extra-game adoption of an already-tracked feature, not a new/updated product; similarly excluded: a minor UEFN NPC-dialogue latency tweak (forums.unrealengine.com, ~2026-11-30) and a Roblox "Avatar Joint Upgrade" Feb-18-2027 migration notice (existing feature becoming mandatory, not a new capability). Note: Roblox's Pixelated ResampleMode for meshes/decals/textures (devforum, released 2026-11-24) is not listed above because `product_seen.json` shows it was already captured by an earlier run (first_seen 2026-12-01) and is unchanged since.

Verification: every item above was checked against its own primary source (Tencent's PR Newswire release; the three Roblox devforum threads fetched directly) for release date, releasing organization, on-topic status, and status tier before inclusion; nothing was carried over from trade press without a primary-source link.
