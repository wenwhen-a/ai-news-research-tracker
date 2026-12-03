**[B03 · Update] Roblox AnimatedImage (2D animation system)**
- **Company:** Roblox
- **Status:** Public beta/preview (Studio Beta) · **Released:** 2026-12-02 · **Update**
- **Surface:** engine / studio tool (Roblox Studio)
- **Primary source:** <https://devforum.roblox.com/t/early-access-program-build-2d-games-with-animatedimages/4960734>
- **Underlying research:** no traceable paper
- **Availability:** Opt-in Studio Beta (File > Beta Features); still cannot publish live games using AnimatedImage.

**What shipped:** Update since 2026-10-29: Roblox closed the invitation-gated "AnimatedImages Early Access Program" and relaunched the feature as a self-serve, opt-in Studio Beta — a tier change from Announced-only to Public beta/preview (per <https://devforum.roblox.com/t/studio-beta-animatedimage-bring-your-2d-animations-to-roblox/5012654>, 2026-12-02). Creators can now import Aseprite files, GIFs, spritesheets or image series as a new AnimatedImage asset type and drive playback with a new AnimationPlayer instance and AnimationClipProvider API. Roblox states clip playback is not yet synced across clients and Creator Hub support is incomplete.
**What research it translates:** No traceable paper; this is an engine/tooling feature, not a published research result.
**Practical significance:** Any creator can now opt in without an application, versus the prior invite-only program; Roblox still blocks publishing live games with the feature during this beta, so the practical reach remains Studio-only.
**Engineering details:** New AnimatedImage asset type stores frames, clips and timing; played on an ImageLabel via AnimationPlayer; custom clips can be built at runtime with AnimationClipProvider.
**Limitation / caveats:** Roblox states known gaps include no full Creator Hub support, no clip preloading via ContentProvider:PreloadAsync(), and playback not synced across clients; live-game publishing remains blocked.
