# Part B — Research → Product
Window: Monday full sweep, last 90 days (2026-09-08 to 2026-12-07). Checked `references/product-sources.md` for all tracked companies plus a revisit of every item in `state/product_seen.json` first_seen within the window, split across three groups (Western big tech & publishers; NVIDIA/Adobe/engines; Chinese tech). Products: 0 new, 3 updated.

---
## Roblox Web Play — public beta rollout to players (WebGPU + WebAssembly rewrite)
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-01 · **Update**
- **Surface:** app / player (browser client)
- **Primary source:** https://about.roblox.com/newsroom/2026/12/how-roblox-made-it-possible-to-load-games-in-browser
- **Underlying research:** no traceable paper (engineering blog post, not a research publication)
- **Availability:** Rolling out now to real players, not just opted-in creators, on any Chrome desktop or Android browser, no download required; Roblox states this will become available on more browsers over the next few months, with no GA date given.

**What shipped (≤3 sentences):** Update since 2026-11-19: Roblox's engineering blog states the Web Play public beta "is beginning to roll out" to players on Chrome desktop and Android — a step beyond the Nov 19 Creator Beta, where the WebGPU backend had shipped but early playtesting on the web was temporarily disabled pending browser support at General Availability. This is the first point in the tracked window where ordinary players, not just opted-in creators/testers, can load a Roblox game in-browser.
**What research it translates (≤3 sentences):** No paper; this is a systems/engine-engineering writeup. Roblox describes compiling its C++ engine to WebAssembly and solving a startup deadlock (the Wasm run-to-completion model blocking on a browser HTTP request) using Chrome's JavaScript Promise Integration (JSPI) to build lightweight user-space "fibers."
**Practical significance (≤3 sentences):** Roblox states this lets anyone click a link and play a Roblox experience with no client install, on supported Chrome builds, with broader browser support promised "over the next few months" but no committed date. Still explicitly a beta, not full GA.
**Engineering details (≤3 sentences):** Roblox reports JSPI-based fibers cut context-switch cost from ~2.6 µs to ~0.18 µs, fiber creation from ~5 ms to ~20 µs, and per-fiber memory from ~3.1 MB to ~44 KB versus the thread-backed approach it replaced; it also fixed a Chromium-side ~17 KB-per-fiber leak by trapping dead fibers back to JavaScript so their shadow stacks are released.
**Limitation / caveats (≤3 sentences):** Only Chrome desktop/Android are supported today, and Roblox gives no firm date for additional browsers or full GA.

---
## Roblox Build — mobile AI creation tool expands to Canada
- **Company:** Roblox
- **Status:** Public beta/preview (public alpha) · **Released:** 2026-11-13 · **Update**
- **Surface:** app (Roblox Build, mobile AI game-creation tool)
- **Primary source:** https://about.roblox.com/newsroom/2026/11/building-the-next-era-of-creation-on-roblox
- **Underlying research:** no traceable paper
- **Availability:** Roblox states Build is now available to eligible users in Canada and will launch in the U.S. later this year and worldwide early next year, up from the New Zealand-only public alpha logged on 2026-07-28.

**What shipped (≤3 sentences):** Update since 2026-07-28: Roblox's Nov 13 "Building the Next Era of Creation on Roblox" post states Build's public alpha has expanded from its original New Zealand-only launch to eligible users in Canada, with a stated U.S. launch "later this year" and worldwide availability "early next year" — a new-region expansion of an already-tracked product.
**What research it translates (≤3 sentences):** No specific paper cited; Build is a mobile, prompt-driven game-creation surface that Roblox ties to its broader AI-creation push (alongside Studio Assistant, the Cube 3D-family generation tools, and the Studio MCP server) rather than one named model.
**Practical significance (≤3 sentences):** Roblox states this moves Build from a single-country alpha toward a near-term multi-country and eventually global rollout, widening who can use AI-assisted mobile game creation without waiting for an invite.
**Engineering details (≤3 sentences):** The same Nov 13 post states Roblox has shipped a Codex plug-in to extend Studio MCP Server access to more AI coding clients and is exploring an AI-based import capability, though neither is dated or detailed further.
**Limitation / caveats (≤3 sentences):** Still a public alpha, age-gated per the original terms; no exact date is given for the U.S. or worldwide launch beyond "later this year" / "early next year."

---
## ABot-World 0.5
- **Company:** Alibaba (AMAP/高德地图 CV Lab, subsidiary — borderline unit, flagged)
- **Status:** Public beta/preview · **Released:** 2026-11-24 · **Update**
- **Surface:** consumer web app (abot-world.amap.com)
- **Primary source:** https://abot-world.amap.com
- **Underlying research:** no traceable paper
- **Availability:** Self-serve web portal; upload one reference photo to generate an explorable interactive world; account login required, usage appears points-based with no published pricing table; no invitation/waitlist language on the page.

**What shipped (≤3 sentences):** Update since 2026-09-21 (previous tier: Public preview; AMAP's own history traces the underlying portal back to a 2026-07-16 launch, before this tracker began following it): AMAP's ABot-World interactive-world portal shipped version 0.5, adding new in-world player actions (crouching, sprinting, jumping, attacking, spell-casting), AMAP's first version to generate synchronized audio with the visuals (footstep, engine, and weather sounds tied to the scene), and natural-language real-time world reshaping (changing weather, scenario, or character abilities mid-session via one text instruction).
**What research it translates (≤3 sentences):** No specific arXiv paper cited for 0.5; it is an iteration of AMAP's existing interactive world-model line (previously tracked as ABot-World-0 / ABot-3DWorld-0) — no traceable paper.
**Practical significance (≤3 sentences):** AMAP's own page states usage figures of 120+ generated worlds, 3,800 cumulative roaming hours, and render latency under 1.5 seconds; third-party coverage (QbitAI) reports AMAP's claim that 0.5 ranks first in the physics and overall-score categories of an external world-model benchmark (WBench), with no numeric scores given — these are the company's own reported figures, independently unverified here.
**Engineering details (≤3 sentences):** Per secondary coverage of the release, the stack ships two variants: "Iris" (runs locally on a consumer GPU) and "Halo" (a cloud variant via AMAP's "Reactor" platform API or an online demo) — not confirmed directly on AMAP's own page within this sweep.
**Limitation / caveats (≤3 sentences):** AMAP's own page carries no explicit beta/GA label, pricing table, or stated version lineage connecting "0.5" to the previously tracked ABot-World-0/ABot-3DWorld-0 naming.

### Announced only (not yet usable)

Near-misses: Western group (8) — Sony PlaySR real-time super-resolution research post (research-only, belongs in Part A not B); AWS re:Invent "Agentic Arcade 2.0" (page truncated on fetch, can't confirm customer-usable vs. conference demo); EA × Stability AI 3D-generation partnership (pre-window, still exploratory); Ubisoft NEO NPC/"Teammates" (still prototype/closed playtest, no public surface); Xbox Muse (no update since Feb 2025 launch, remains research/open-weights-oriented); Microsoft ACO Shader Compiler for Xbox (real release but a conventional shader compiler, not AI-research-to-product); Microsoft AniX/PERSIST/WHAM-RT (research papers, no product surface); TRELLIS in Azure AI Foundry catalog (can't confirm Microsoft authorship or in-window listing date). NVIDIA/engines group (6) — Roblox Studio Beta graduation checks (AnimatedImages moved to public Studio Beta 2026-11-06, others unchanged); RDC2026 roadmap items still targeting "early 2027," unchanged; Unity Spark still closed/invite-only beta; Unreal Engine 5.9 still Preview, not GA; unverified AMD Game Awards fireside-chat teaser with no primary source; AMD FSR Radiance Caching still technical preview. Chinese group (2) — Tencent MagicLomix AI-native 3DGS engine (revealed at SIGGRAPH Asia 2026, no Tencent-owned primary source found, only secondary press — tracked as unverified, not a product); Tencent MagicDawn page layout change (inconclusive, no explicit status text, not logged as an Update). Also re-confirmed unchanged and not relisted (already in `state/product_seen.json`, no tier change): Tencent GIGA (still Announced only; Tencent's own coverage now says it is used internally in Peacekeeper Elite/The Finals, but that is not a developer-facing access path) and ByteDance's "Seedream 5.5 Pro will follow" teaser (no release date, pricing, or access path — not its own product surface).
Verification: every Update item above was re-fetched directly from its stated primary source on 2026-12-07 (not secondary coverage) before concluding a material change; all 18 revisited existing-product URLs across the three company groups were checked the same way before concluding "no change." Coverage gaps: miHoYo/HoYoverse and NetEase could not be meaningfully searched for new products this cycle (hoyoverse.com returned an empty JS-shell page; fuxi.163.com showed no Sept–Dec 2026 dated items on topic) after the session's shared web-search budget was exhausted by parallel sweeps — treated as incomplete coverage, not a clean negative result. GitHub Releases API lead generator (`scripts/github_releases.py`) returned 0 results with 27 errors this run (network/rate-limit issue), so engine/SDK/plugin release leads relied solely on the manual `product-sources.md` walk.
