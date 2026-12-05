**[B02] Roblox Studio — Layered Clothing Fitting Maps (Studio Beta)**
- **Company:** Roblox
- **Status:** Public beta/preview · **Released:** 2026-12-04 · **New**
- **Surface:** studio tool
- **Primary source:** <https://devforum.roblox.com/t/studio-beta-fitting-maps-keep-your-layered-clothings-shape-on-every-body/5014752>
- **Underlying research:** no traceable paper
- **Availability:** Opt-in now via File > Beta Features > Layered Clothing Fitting Maps in Roblox Studio; Roblox states publishing of items/games that use Fitting Maps is not yet supported.

**What shipped:** Roblox added Fitting Maps, a grayscale-map authoring tool for layered clothing letting creators mark which parts of an accessory (e.g. a hat brim, collar, or shoe sole) keep their authored shape versus deform to match the wearer's avatar body, shipped now as an opt-in Studio Beta.
**What research it translates:** no traceable paper.
**Practical significance:** Creators can fix rigid-part warping on layered clothing across Roblox's varied avatar body types without authoring separate meshes per body, though items using the feature cannot yet be published to live games.
**Engineering details:** Three map types handle parts that rotate with the body, parts that keep a fixed orientation, and garments that scale length/width independently of the body; maps are painted directly onto the accessory in Studio.
**Limitation / caveats:** Studio Beta only: Roblox states "you can't publish items or games that use them yet"; publishing support is promised only after the beta ends, with no date given.
