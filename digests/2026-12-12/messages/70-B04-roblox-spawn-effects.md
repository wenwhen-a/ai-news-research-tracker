**[B04] Roblox — Spawn Effects**
- **Company:** Roblox
- **Status:** GA (Plus subscription) · **Released:** 2026-12-08 · **New**
- **Surface:** app (Roblox avatar/marketplace feature)
- **Primary source:** <https://devforum.roblox.com/t/introducing-spawn-effects/5022561>
- **Underlying research:** no traceable paper
- **Availability:** Free and paid Plus subscribers at launch; free-Plus access to equip effects ends 2026-12-09, after which a paid Plus subscription is required; three launch effects (Sunring, Violet Vortex, Rising Phoenix)

**What shipped:** Roblox launched Spawn Effects, short character animations that play when a player's avatar enters or respawns in a game, equippable from Marketplace > Customize > Animations.
**What research it translates:** This is a cosmetic avatar-animation feature built on Roblox's existing character-animation pipeline; the announcement names no underlying research paper or model.
**Practical significance:** Roblox states this gives Plus subscribers a new avatar-personalization option usable across games without per-game opt-in from creators, and the company says it plans to let creators publish and sell their own Spawn Effects on the Marketplace in the future, though no timeline was given.
**Engineering details:** Disabling the feature in a given game only stops the effect from playing there; it does not unequip the effect from the player's avatar globally.
**Limitation / caveats:** The announcement does not address spawn protection, interaction with avatar-loading APIs, or access for UGC creators — questions raised by commenters but left unanswered by Roblox.
