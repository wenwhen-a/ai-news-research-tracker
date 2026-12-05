**[B01] Fortnite / UEFN v44.00 — Unreal Canvas (AI 3D/character generation), Custom Playable Characters, Rig Mapper/CrossRig**
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-12-05 · **New**
- **Surface:** engine / studio tool
- **Primary source:** <https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes>
- **Underlying research:** No Epic-authored paper found. Unreal Canvas's default generation models are third-party — Google's Nano Banana 2 (images) and Tripo/VAST's Tripo3D (3D meshes); no traceable paper for Epic's own integration work.
- **Availability:** Live in UEFN v44.00 worldwide as of 2026-12-05; default Nano Banana 2 / Tripo3D generation comes with a monthly per-creator allowance, or creators can supply their own API keys; applying custom outfits to guard-template NPCs is Experimental and islands using that cannot be published yet.

**What shipped:** Epic's v44.00 release notes state Unreal Canvas is a new AI-assisted workspace inside UEFN that generates characters, props and environment assets from text prompts or reference images without leaving the editor, shipping alongside production-ready Custom Playable Characters that let players replace their equipped Fortnite outfit with one fitted to the Fortnite skeleton.
**What research it translates:** Unreal Canvas packages existing third-party text/image-to-3D and text-to-image generation (Tripo3D; Nano Banana 2) as an in-editor creator tool, rather than a novel Epic-trained model.
**Practical significance:** Creators without 3D modeling or rigging skills can generate and ship a playable custom-character outfit directly inside UEFN, with movement tunable via Verse or the character prefab; Epic states islands using custom player characters lose standard Engagement Payout eligibility (with limited temporary-use exceptions) in exchange for in-island transaction monetization.
