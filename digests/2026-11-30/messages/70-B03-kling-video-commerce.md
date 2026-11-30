**[B03] Kling Video Commerce**
- **Company:** Kuaishou (Kling)
- **Status:** GA · **Released:** 2026-09-07 · **New**
- **Surface:** Cloud API + Agent workflow
- **Primary source:** <https://kling.ai/document-api/updates/api.md>
- **Underlying research:** no traceable paper
- **Availability:** Callable via API and via Kling's "Agent" workflow per Kling's own changelog; no invite/whitelist language in the entry.

**What shipped:** Kuaishou added "Video Commerce" to the Kling API: a talking-head generator that turns a character/presenter image plus a voiceover script into a spokesperson-style video, with an added product-promotion workflow when product images/assets are supplied.
**What research it translates:** This is an applied, commerce-targeted extension of Kling's audio/text-driven character and facial-animation video-generation stack (the same underlying line as Kling's Omni Reference and AI Avatar features) rather than a new model; Kling's changelog cites no underlying paper.
**Practical significance:** Kuaishou positions this as letting a merchant generate a talking spokesperson/product video without filming, reachable by direct API call or an automated "Agent" workflow — this is Kuaishou's own framing, not independently verified.
**Engineering details:** Per the changelog, billing is based on total generated video duration (input + output), and the feature is exposed within Kling's existing character-driven video API family alongside AI Avatar and Omni Reference rather than as a standalone model line.
**Limitation / caveats:** The public changelog entry is a single terse paragraph with no parameter reference, resolution/duration limits, or standalone pricing table found; a deeper endpoint-level doc page could not be located within this sweep's research budget.
