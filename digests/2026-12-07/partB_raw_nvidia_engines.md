# Part B — Research → Product: NVIDIA, Adobe, Unity, Epic Games, Roblox, Autodesk, AMD, Intel, Qualcomm

Window: Monday full 90-day sweep, 2026-09-08 to 2026-12-07. Checked against `state/product_seen.json` (this group's existing entries: ~24 NVIDIA, 2 Adobe, 3 Unity, 8 Epic Games, ~35 Roblox, 2 Autodesk, 4 AMD, 0 Intel, 1 Qualcomm). Nearly every item named in the revisit list was already present in `product_seen.json` from prior daily light-checks; this sweep focused on (a) verifying no primary-source material changed since each item's last-recorded state, (b) checking the specific graduation candidates called out (Roblox Studio Beta features, Unity Spark, UE5.9), and (c) a fresh walk of each company's primary surfaces for brand-new 90-day items, including a dedicated Intel/XeSS check.

## Updates

---
## Roblox Web Play — public beta rollout to players (WebGPU + WebAssembly rewrite)
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-01 · **Update**
- **Surface:** app / player (browser client)
- **Primary source:** https://about.roblox.com/newsroom/2026/12/how-roblox-made-it-possible-to-load-games-in-browser (supersedes the Nov 19 Creator-Beta devforum post, https://devforum.roblox.com/t/sharper-web-play-rendering-with-webgpu/4996719, already in `product_seen.json`)
- **Underlying research:** no traceable paper (engineering blog post, not a research publication)
- **Availability:** Rolling out now to real players, not just opted-in creators, on "any Chrome desktop or Android browser," no download required; Roblox states "this will become available on more browsers over the next few months," with no GA date given.

**What shipped (≤3 sentences):** Update since 2026-11-19: Roblox's engineering blog states the Web Play public beta "is beginning to roll out" to players on Chrome desktop and Android — a step beyond the Nov 19 Creator Beta, where the WebGPU backend had shipped but Roblox had "temporarily disabled" early playtesting on the web pending "browser support" at General Availability. This is the first point in the tracked window where ordinary players, not just opted-in creators/testers, can load a Roblox game in-browser.
**What research it translates (≤3 sentences):** No paper; this is a systems/engine-engineering writeup. Roblox describes compiling its C++ engine to WebAssembly and solving a startup deadlock (the Wasm run-to-completion model blocking on a browser HTTP request) using Chrome's JavaScript Promise Integration (JSPI) to build lightweight user-space "fibers."
**Practical significance (≤3 sentences):** Roblox states this lets anyone click a link and play a Roblox experience with no client install, on supported Chrome builds, with broader browser support promised "over the next few months" but no committed date. Still explicitly a beta, not full GA.
**Engineering details (≤3 sentences):** Roblox reports JSPI-based fibers cut context-switch cost from ~2.6 µs to ~0.18 µs, fiber creation from ~5 ms to ~20 µs, and per-fiber memory from ~3.1 MB to ~44 KB versus the thread-backed approach it replaced; it also fixed a Chromium-side ~17 KB-per-fiber leak by trapping dead fibers back to JavaScript so their shadow stacks are released.
**Limitation / caveats (≤3 sentences):** Roblox's own post does not mention WebGPU in this update (the rendering-backend change was covered in the separate Nov 19 post); only Chrome desktop/Android are supported today, and Roblox gives no firm date for additional browsers or full GA.

---
## Roblox Build — mobile AI creation tool expands to Canada
- **Company:** Roblox
- **Status:** Public beta/preview (public alpha) · **Released:** 2026-11-13 · **Update**
- **Surface:** app (Roblox Build, mobile AI game-creation tool)
- **Primary source:** https://about.roblox.com/newsroom/2026/11/building-the-next-era-of-creation-on-roblox (citing the original alpha announcement, https://about.roblox.com/newsroom/2026/07/build-without-limits-on-roblox, already in `product_seen.json`)
- **Underlying research:** no traceable paper
- **Availability:** Roblox states Build "is now available to eligible users in Canada and will launch in the U.S. later this year and worldwide early next year," up from the New Zealand-only public alpha logged on 2026-07-28; the original announcement page itself is unchanged and still names only New Zealand.

**What shipped (≤3 sentences):** Update since 2026-07-28: Roblox's Nov 13 "Building the Next Era of Creation on Roblox" post states Build's public alpha has expanded from its original New Zealand-only launch to eligible users in Canada, with a stated U.S. launch "later this year" and worldwide availability "early next year" — a new-region expansion of an already-tracked product.
**What research it translates (≤3 sentences):** No specific paper cited; Build is a mobile, prompt-driven game-creation surface that Roblox's own blog ties to its broader AI-creation push (alongside Studio Assistant, Cube 3D-family generation tools, and the Studio MCP server) rather than one named model.
**Practical significance (≤3 sentences):** Roblox states this moves Build from a single-country alpha toward a near-term multi-country and eventually global rollout, widening who can use AI-assisted mobile game creation without waiting for an invite.
**Engineering details (≤3 sentences):** The same Nov 13 post states Roblox has "shipped a Codex plug-in" to extend Studio MCP Server access to more AI coding clients and is "exploring an AI-based import capability," though neither is dated or detailed further — noted here as a thin, unconfirmed lead rather than logged as its own item.
**Limitation / caveats (≤3 sentences):** Still a public alpha, age-gated (9+ to build, 16+ age-checked to view published games globally per the original terms); no exact date is given for the U.S. or worldwide launch beyond "later this year" / "early next year."

## New
None found. A fresh walk of every company's primary sources in the 90-day window (NVIDIA developer blog/GeForce News/Omniverse-Isaac Sim release notes, Adobe blog, Unity blog/release notes, Epic UE/UEFN news, Roblox devforum/newsroom, Autodesk help pages, AMD GPUOpen, Intel developer/XeSS pages, Qualcomm newsroom) turned up nothing that was both genuinely new (not already in `product_seen.json`) and met the GA/public-beta bar. Specifically for Intel (0 existing entries): Intel's XeSS 3.0 SDK (multi-frame generation, external-memory-heap support) shipped 2026-03-09 — outside the 90-day window. The only in-window Intel/XeSS-adjacent activity is XMX-accelerated XeSS support for Valve's Proton, which as of this check is still open pull requests against Proton/VKD3D-Proton/DXVK (not merged/shipped by Intel or Valve) plus an unrelated third-party community project (xess-xmx-linux, Nov 4 build) — excluded per product-criteria.md's rule against counting third-party wrappers, and the official Intel/Valve integration is not yet usable by a developer without asking for access, so it does not clear the bar.

## Announced only
(No new announced-only items found this window beyond what's already logged in `product_seen.json`, e.g. Unity Spark, RDC2026 roadmap items, Roblox Terrain SDF/Virtual Texturing early-access.)

## Near-misses
- Roblox Studio Beta features flagged for possible graduation (AnimatedImages, Web Play WebGPU rendering backend, Orthographic Camera, CreateSurfaceAppearance, Prompt to Animation, Next Gen Physics Solver, Layered Clothing Fitting Maps, ParticleEmitter Secondary Detail) — checked AnimatedImages and Web Play directly against their devforum primary sources: AnimatedImages moved from invite-only Early Access to public Studio Beta on 2026-11-06 (tier unchanged from what's already logged as Public beta/preview; no further graduation to Full Release found). None of the others showed a "[Full Release]" devforum post as of 2026-12-07; still logged at their existing tiers.
- RDC2026 roadmap items (NPC Dynamic Behavior, New Default Movement, silhouette-preserving Layered Clothing) — Roblox's own RDC26 recap still targets "early 2027" for silhouette-preserving Layered Clothing specifically; no shipping date or devforum release post found for any of the three, so all remain Announced only (unchanged).
- Unity Spark — confirmed still closed/invitation-only beta as of this check (Unity's own "How to use Unity Spark" guide and Spark release notes describe v0.1.0 as "the first closed beta release," invite- or waitlist-gated, regionally limited); no tier change from Announced only.
- Unreal Engine 5.9 — confirmed still a Preview build (MegaJam Preview; Epic's release-notes page itself still displays 5.8 content under a "5.9" title, and secondary coverage states Epic is not targeting full release until 2027); no GA found, tier unchanged from Public beta/preview.
- AMD/Jack Huynh fireside chat at The Game Awards 2026 (reported 2026-12-04 by TechPowerUp) teasing "more Radeon generations" and "neural rendering" — trade-press report of forward-looking comments with no AMD primary-source page or specific product named; not logged per product-criteria.md's primary-source rule.
- AMD FSR Radiance Caching — remains a technical preview (RDNA 4 + Adrenalin 25.12.1 driver) per GPUOpen's own Redstone documentation, with production release still only dated generically to "2026"; this is unchanged from its original (pre-window) preview launch, not a new or updated item this window.

Verification: Every item above was checked directly against its stated primary source (Roblox's own newsroom/devforum posts, Unity's own release notes/Spark guide, Epic's own UE5.9 release-notes page, AMD's GPUOpen Redstone page, Intel's developer/XeSS page and third-party PR tracking for the Proton work) for date, availability wording, and tier, rather than inferred from trade press. Trade press (TechPowerUp, Phoronix, Wccftech, etc.) was used only as a lead back to primary sources, consistent with product-criteria.md.
