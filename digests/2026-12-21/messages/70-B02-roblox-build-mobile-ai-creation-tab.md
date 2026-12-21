**[B02 · Update] Roblox Build — mobile AI creation tab**
- **Company:** Roblox
- **Status:** Public beta/preview (staged rollout; not stated as GA) · **Released:** 2026-09-13 · **Update**
- **Surface:** Consumer app — Roblox mobile app creation tab
- **Primary source:** <https://about.roblox.com/newsroom/2026/07/build-without-limits-on-roblox>
- **Underlying research:** no traceable paper
- **Availability:** Began rolling out to eligible players in the U.S. on 2026-12-08, expanding from the prior public alpha (Canada, New Zealand, Singapore, Serbia, Thailand). Global rollout still planned for 2027. Published Build games are initially limited to players 16+ and must pass the same review as other Roblox games before appearing to Kids/Select accounts.

**What shipped:** Update since 2026-09-13: on 2026-12-08 Roblox began rolling Build out to eligible U.S. players, moving it beyond the earlier public alpha, per <https://about.roblox.com/newsroom/2026/12/scaling-build-for-the-us-and-beyond>.
**What research it translates:** Multi-agent orchestration for game generation (specialist agents per subsystem rather than one monolithic agent); no paper is cited.
**Practical significance:** Roblox states the multiagent switch cut cost per prompt by about 90% (measured 2026-09-18 to 2026-12-07) while reducing latency and improving quality, which is what let it expand access to a much larger U.S. player base.
**Engineering details:** Specialist agents are split by function: world generation, UI, logic and assets, replacing the earlier single-agent design referenced in the original tracking entry.
**Limitation / caveats:** Still a staged rollout, not full GA; global availability remains slated for "2027." Published games face an initial 16+ age gate and standard review before appearing in Kids/Select-account surfaces.
