**[B01 · Update] Roblox Web Play — public beta rollout to players (WebGPU + WebAssembly rewrite)**
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-01 · **Update**
- **Surface:** app / player (browser client)
- **Primary source:** <https://about.roblox.com/newsroom/2026/12/how-roblox-made-it-possible-to-load-games-in-browser>
- **Underlying research:** no traceable paper (engineering blog post, not a research publication)
- **Availability:** Rolling out now to real players, not just opted-in creators, on any Chrome desktop or Android browser, no download required; Roblox states this will become available on more browsers over the next few months, with no GA date given.

**What shipped:** Update since 2026-11-19: Roblox's engineering blog states the Web Play public beta "is beginning to roll out" to players on Chrome desktop and Android — a step beyond the Nov 19 Creator Beta, where the WebGPU backend had shipped but early playtesting on the web was temporarily disabled pending browser support at General Availability.
**What research it translates:** No paper; this is a systems/engine-engineering writeup.
**Practical significance:** Roblox states this lets anyone click a link and play a Roblox experience with no client install, on supported Chrome builds, with broader browser support promised "over the next few months" but no committed date.
**Engineering details:** Roblox reports JSPI-based fibers cut context-switch cost from ~2.6 µs to ~0.18 µs, fiber creation from ~5 ms to ~20 µs, and per-fiber memory from ~3.1 MB to ~44 KB versus the thread-backed approach it replaced; it also fixed a Chromium-side ~17 KB-per-fiber leak by trapping dead fibers back to JavaScript so their shadow stacks are released.
**Limitation / caveats:** Only Chrome desktop/Android are supported today, and Roblox gives no firm date for additional browsers or full GA.
