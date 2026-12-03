**[B04 · Update] Roblox Web Play (browser client)**
- **Company:** Roblox
- **Status:** Public beta/preview (Public Beta, gradual global rollout) · **Released:** 2026-12-01 · **Update**
- **Surface:** app (browser-based client)
- **Primary source:** <https://devforum.roblox.com/t/sharper-web-play-rendering-with-webgpu/4996719>
- **Underlying research:** no traceable paper
- **Availability:** Chrome on macOS, Windows and Android, rolling out gradually to players globally over "a couple of months"; minimum device specs apply (e.g. ~5th-gen Intel Core i5 or Apple Silicon on desktop, mid-range Android phones); no minimum spec enforced for creators testing their own games.

**What shipped:** Update since 2026-11-20: Roblox moved Web Play from a creators-only Creator Beta (for testing one's own games) to a Public Beta that lets any player run published Roblox games directly in Chrome, per <https://devforum.roblox.com/t/web-play-public-beta-now-rolling-out/5011667> (2026-12-01).
**What research it translates:** No traceable paper; this is a browser-rendering/engine-delivery change (prior step moved the renderer from WebGL to WebGPU on 2026-11-19).
**Practical significance:** Roblox states this expands Web Play from a creator-only testing surface to a route by which ordinary players can access Roblox games without installing the native client, subject to minimum device specs.
**Engineering details:** Requires Chrome; desktop needs roughly a 5th-gen Intel Core i5 (2015) or better, or any Apple Silicon Mac; Android needs a phone class around a Redmi A5/Galaxy A15 5G/Galaxy S10/Pixel 6 or better; devices below spec do not see the "Play in browser" button.
**Limitation / caveats:** Roblox states the public rollout is gradual (expected to take a couple of months) and is currently limited to Chrome on three OS families; no timeline given for other browsers.
