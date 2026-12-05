# Part B — Research → Product
Window: daily light check (non-Monday), last 7 days (2026-11-28 to 2026-12-05), across 10 primary surfaces (NVIDIA, Unreal Engine, Unity, Roblox, Adobe, Tencent Hunyuan, ByteDance Volcano Engine/Seed, Alibaba Model Studio, Kuaishou Kling, PlayStation Blog). Products: 3 new, 0 updated.

---
## Fortnite / UEFN v44.00 — Unreal Canvas (AI 3D/character generation), Custom Playable Characters, Rig Mapper/CrossRig
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-12-05 · **New**
- **Surface:** engine / studio tool
- **Primary source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes
- **Underlying research:** No Epic-authored paper found. Unreal Canvas's default generation models are third-party — Google's Nano Banana 2 (images) and Tripo/VAST's Tripo3D (3D meshes); no traceable paper for Epic's own integration work.
- **Availability:** Live in UEFN v44.00 worldwide as of 2026-12-05; default Nano Banana 2 / Tripo3D generation comes with a monthly per-creator allowance, or creators can supply their own API keys; applying custom outfits to guard-template NPCs is Experimental and islands using that cannot be published yet.

**What shipped (≤3 sentences):** Epic's v44.00 release notes state Unreal Canvas is a new AI-assisted workspace inside UEFN that generates characters, props and environment assets from text prompts or reference images without leaving the editor, shipping alongside production-ready Custom Playable Characters that let players replace their equipped Fortnite outfit with one fitted to the Fortnite skeleton. Epic states imported custom meshes need no manual modeling or rigging.
**What research it translates (≤3 sentences):** Unreal Canvas packages existing third-party text/image-to-3D and text-to-image generation (Tripo3D; Nano Banana 2) as an in-editor creator tool, rather than a novel Epic-trained model.
**Practical significance (≤3 sentences):** Creators without 3D modeling or rigging skills can generate and ship a playable custom-character outfit directly inside UEFN, with movement tunable via Verse or the character prefab; Epic states islands using custom player characters lose standard Engagement Payout eligibility (with limited temporary-use exceptions) in exchange for in-island transaction monetization.
**Engineering details (≤3 sentences):** Generated meshes are auto-fit and skinned to the Fortnite skeleton; Rig Mapper adds pose-pair capture from live Face Boards and CrossRig mapping between face rigs; skeletal meshes gained native n-gon/polygon support with FBX import/export.
**Limitation / caveats (≤3 sentences):** Custom outfits on guard-template NPCs are Experimental and unpublishable; default-model generation is capped by an undisclosed monthly allowance per creator unless they bring their own API key.

---
## Roblox Studio — Layered Clothing Fitting Maps (Studio Beta)
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-04 · **New**
- **Surface:** studio tool
- **Primary source:** https://devforum.roblox.com/t/studio-beta-fitting-maps-keep-your-layered-clothings-shape-on-every-body/5014752
- **Underlying research:** no traceable paper
- **Availability:** Opt-in now via File > Beta Features > Layered Clothing Fitting Maps in Roblox Studio; Roblox states publishing of items/games that use Fitting Maps is not yet supported.

**What shipped (≤3 sentences):** Roblox added Fitting Maps, a grayscale-map authoring tool for layered clothing letting creators mark which parts of an accessory (e.g. a hat brim, collar, or shoe sole) keep their authored shape versus deform to match the wearer's avatar body, shipped now as an opt-in Studio Beta.
**What research it translates (≤3 sentences):** no traceable paper.
**Practical significance (≤3 sentences):** Creators can fix rigid-part warping on layered clothing across Roblox's varied avatar body types without authoring separate meshes per body, though items using the feature cannot yet be published to live games.
**Engineering details (≤3 sentences):** Three map types handle parts that rotate with the body, parts that keep a fixed orientation, and garments that scale length/width independently of the body; maps are painted directly onto the accessory in Studio.
**Limitation / caveats (≤3 sentences):** Studio Beta only: Roblox states "you can't publish items or games that use them yet"; publishing support is promised only after the beta ends, with no date given.

---
## Roblox Studio — ParticleEmitter Secondary Detail Texture, Warp, and Alpha Erosion Effects (Studio Beta)
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-04 · **New**
- **Surface:** engine
- **Primary source:** https://devforum.roblox.com/t/studio-beta-particleemitter-secondary-detail-texture-warp-and-alpha-erosion-effects/5016333
- **Underlying research:** no traceable paper
- **Availability:** Opt-in now via File > Beta Features ("Particle Emitter Detail & Warp Effects", plus a separate "UI Particles" toggle for 2D emitters) in Studio; games cannot yet be published live using the new effects.

**What shipped (≤3 sentences):** Roblox's Rendering Team added three new rendering layers to ParticleEmitter and ParticleEmitter2D: a scrolling secondary Detail texture, a UV-distorting Warp layer, and Alpha Erosion that dissolves a particle's alpha over its lifetime, all animatable via NumberSequence curves.
**What research it translates (≤3 sentences):** no traceable paper.
**Practical significance (≤3 sentences):** Gives creators film/VFX-style particle shading (detail overlays, distortion, dissolve) natively in Roblox's rendering engine instead of shader workarounds, though it is not yet usable in published, live experiences.
**Engineering details (≤3 sentences):** Works on both the 3D ParticleEmitter and the UI-facing ParticleEmitter2D, reusing existing NumberSequence/texture API patterns rather than introducing new scripting primitives.
**Limitation / caveats (≤3 sentences):** Studio Beta only; Roblox states particles using the new effects simply display without them if a game is published during the beta, and gives no date for release to live games.

### Announced only (not yet usable)
- Roblox Terrain — Signed Distance Fields, Virtual Texturing & Projected Decals · Roblox · 2026-12-02 · https://devforum.roblox.com/t/create-expansive-immersive-worlds-signed-distance-fields-virtual-texturing-and-projected-decals/5012799 (invite-wave Terrain Early Access Program; a second invite wave added 2026-12-04; invitation-only keeps it Announced-only per product-criteria.md)

Near-misses: Unreal Engine forums "MetaHuman Creator Web Application is being Discontinued" (2026-12-02) is a recap of already-past shutdown milestones, not a new change; Unity blog "How to use Unity Spark" (2026-12-02) confirms Spark remains closed-beta/invitation-only (no tier change from first_seen 2026-10-13); Kling API changelog (2026-12-01) restructured legacy endpoint parameter shapes — minor housekeeping, not a capability/tier/pricing change; PlayStation Blog "Saros: bringing Arjun Devraj to life" (2026-12-04) describes traditional mocap/animation work with no AI/engine-feature angle; Tencent Hunyuan3D 3.6 (released ~2026-11-27/30) is already in product_seen.json and unchanged this week; Fortnite v44.00's Scene Graph camera/health/loot-pool APIs graduating from Experimental are general engine/gameplay changes outside the 3D/world-model/character-animation/rendering scope.
Verification: every new item and the announced-only item were checked against their primary source (dev.epicgames.com release notes; devforum.roblox.com posts). Coverage gaps: 3d.hunyuan.tencent.com and blog.adobe.com's topic pages returned no readable text (likely JS-rendered) — substituted targeted web search (including Chinese-language), which found nothing new in-window; Alibaba Cloud Model Studio's "newly-released-models" catalog page (~158K chars) was read only through entries dated up to 2026-12-02, so late-window additions (2026-12-03 to 12-05) beyond the already-excluded third-party Kling v4 listing could not be fully ruled out; Volcano Engine/BytePlus model catalog showed only third-party listings (Vidu, MiniMax, Qwen, Zhipu, Kling) in-window, no ByteDance-authored release.
