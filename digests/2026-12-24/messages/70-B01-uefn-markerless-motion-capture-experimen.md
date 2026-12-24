**[B01] UEFN Markerless Motion Capture (Experimental) — full-body MetaHuman Animator capture in UEFN**
- **Company:** Epic Games
- **Status:** Public beta/preview (Experimental) · **Released:** 2026-12-17 · **New**
- **Surface:** Creator/developer tool — UEFN (Unreal Editor for Fortnite) / Fortnite Ecosystem v44.10
- **Primary source:** <https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes>
- **Underlying research:** no traceable paper
- **Availability:** Available today to any UEFN creator via the built-in MetaHuman Animator capture/animation tools inside the UEFN editor; captures from a single consumer camera (webcam or supported smartphone); no invitation or waitlist, but labeled Experimental.

**What shipped:** A markerless motion-capture pipeline built into UEFN that generates body-only animation, or combined face+body animation, from a single-camera performance recording of one actor, without an optical mocap stage.
**What research it translates:** Markerless/monocular human performance (body+face) capture, extending the existing facial-only MetaHuman Animator capture pipeline to full body.
**Practical significance:** Epic states the feature "expands MetaHuman Animator beyond facial capture" to full-body, letting UEFN creators produce NPC and cinematic animation using a webcam or phone instead of a marker suit or dedicated optical-mocap volume, directly inside the UEFN editor.
**Engineering details:** Single actor, single camera, with optional simultaneous face capture; animation is solved offline (not real-time) for fidelity, and all processing happens locally; integrated into MetaHuman Animator's existing capture/animation tools in UEFN, with an accompanying "Animation from Mono Video Capture" guide.
