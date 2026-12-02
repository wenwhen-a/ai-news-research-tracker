**[B01 · Update] Roblox Web Play — Public Beta (player-facing browser play, gradual global rollout)**
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-01 · **Update**
- **Surface:** Roblox browser client ("Play in browser" button on the game detail page), Chrome on Windows, macOS and Android
- **Primary source:** <https://devforum.roblox.com/t/web-play-public-beta-now-rolling-out/5011667>
- **Underlying research:** no traceable paper
- **Availability:** Public beta, gradually rolling out globally over "the next couple of months"; no waitlist/invite to try it once it reaches an account. Minimum device spec is enforced for players (e.g. Redmi A5/Pixel 6 on Android; 5th-gen Intel Core i5 (2015)+ on Windows/Intel Mac; all Apple Silicon Macs qualify) — not enforced when creators test via Creator Hub.

**What shipped:** Update since 2026-11-20: Roblox moved Web Play — the WebGPU-rendered browser client previously limited to a Creator Beta (creators testing their own published game) — into a Public Beta that any player can reach via a "Play in browser" button, rolling out gradually worldwide.
**What research it translates:** This is an engineering/infrastructure milestone (porting the Roblox client's rendering and runtime to a browser via WebGPU) rather than a model release; no paper is cited and none was found.
**Practical significance:** Roblox states this lets any player try a Roblox game in-browser without installing the native app, which previously required the desktop/mobile client; it is explicitly a beta with gradual rollout, not available to every account yet.
**Engineering details:** Builds on the WebGPU rendering backend switch logged 2026-11-20 (replacing WebGL, fixing missing grass/terrain decoration, color-pixel artifacts on Intel Macs, blurry UI/emissive surfaces, distorted avatars/lighting, plus texture streaming and faster instancing).
