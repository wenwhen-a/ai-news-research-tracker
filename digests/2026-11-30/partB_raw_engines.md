# Part B — Research → Product (Engines/3D/Animation Group) — Weekly Sweep, 2026-11-30

Window checked: 2026-09-01 to 2026-11-30. Companies: NVIDIA, Adobe, Unity, Epic Games, Roblox.

## Summary

This week's full sweep found **no new qualifying products** beyond what is already recorded in `_ctx_group2_engines.json`, and **no material tier/version/availability changes** to existing entries beyond what that file's own `updates[]` arrays already capture (several of which landed in the last ~10 days: Roblox Animation Graph state machines full release on 2026-11-19, NVIDIA's "What's New for Game Developers: AI Animation and RTX Tools" / Kimodo on 2026-11-19/26, Roblox image-text translation beta on 2026-11-10/23, Roblox WebGPU Web Play beta on 2026-11-19/20). Those are already logged and are not repeated here per the "skip silently" instruction.

Spot-checks explicitly confirmed **no change** (still same tier as logged) for: NVIDIA ACE Game Agent SDK (still Public beta, not GA — NVIDIA's own ACE page and multiple outlets as of late Nov 2026 still label it Beta), Unity 7 (still public Alpha, no GA date), Unity Spark (still closed-beta/waitlist, no public access opened), Roblox AnimatedImages (still Early Access, Studio-only, last staff update Nov 6 2026 — still rolling out in waves, publishing still blocked), Roblox Prompt-to-Avatar (still Studio Beta, no full-release note since Oct 29 2026), RDC 2026 roadmap items — NPC Dynamic Behavior / New Default Movement / Silhouette-preserving Layered Clothing (still "late 2026"/"early 2027" targets, not shipped), and the Roblox Creator Roadmap Fall 2026 items (motion matching, root motion, Avatar FACS upgrade — all still "early/mid 2027" targets, unshipped).

No full write-ups are produced below since nothing met the New/Update bar.

### Announced only (not yet usable)
(No newly-discovered announced-only items this week; all previously-tracked announced-only items checked above remain unchanged and unshipped — see summary.)

### Near-misses
- Roblox "Keep Pixel Art Sharp on Meshes, Decals, and Textures" (ResampleMode = Pixelated) · Roblox · announced 2026-11-24 (devforum) — a pure rendering/texture-sampling option (crisp nearest-neighbor resampling for pixel art on 3D surfaces); no AI, no cited research, not a translation of a research result — an ordinary engine QoL fix.
- NVIDIA "Adapt Human Motion for Robots with NVIDIA SOMA Retargeter" · NVIDIA · developer.nvidia.com, 2026-11-13 — human-motion retargeting, but for robotics/physical-AI, not games/character animation in the tracked sense.
- NVIDIA "Build Training-Ready Physical AI Datasets with Two Prompts in NVIDIA Cosmos" (Cosmos Data Factory) · NVIDIA · developer.nvidia.com, 2026-11-18 — a how-to/tutorial on existing Cosmos tooling for robotics/autonomous-vehicle synthetic data, not a new product launch and not games/engine-facing.
- Roblox "Studio MCP Server Updates: Video Capture, save_place, and submit_feedback" · Roblox · devforum, ~2026-11-23 — incremental dev-tool API additions to the already-tracked Studio MCP Server entry; not a 3D/animation/engine-rendering feature in itself.
- Roblox "Create Avatar Moments to Showcase and Sell Your Items" · Roblox · devforum, ~2026-11-23 — appears to be a commerce/marketplace feature (showcasing items), not confirmed to involve new 3D/animation generation tech (page returned 403 on verification attempt; flagged as unverified near-miss rather than included).

## Methodology notes / budget
Checked (via primary-source WebFetch and WebSearch, ~38 calls used of the ~40 budget): NVIDIA developer blog post listing for November 2026, NVIDIA GeForce DLSS 5 game rollout coverage, NVIDIA ACE/Isaac Sim/Isaac Lab/Cosmos/RTX Kit primary pages, Adobe Substance 3D / Firefly MAX announcement (news.adobe.com), Unity blog and Unity 6000.6.11f1 "what's new" (patch only, no AI/animation changes), Epic's dev.epicgames.com documentation (UE5.9 Preview 2 release notes, Fortnite/UEFN release notes — unrealengine.com and forums.unrealengine.com blocked requests with 403/404 from this environment), and roughly a dozen Roblox devforum threads including the Updates/Announcements category listing for the Nov 15–30 window. All ~60 entries in the context file were reviewed; the newest ~25 (by first_seen) were individually re-checked against their primary source or devforum thread for tier/version changes, and older entries were spot-checked for "nothing material changed."

No company was left fully unchecked, though Epic Games' own unrealengine.com blog/forums could not be fetched directly (403/404) — coverage of Epic relied on dev.epicgames.com documentation pages instead, which were accessible and appear current (UE5.9 Preview 2, as of 2026-11-19, is the latest state and matches the already-logged entry).
