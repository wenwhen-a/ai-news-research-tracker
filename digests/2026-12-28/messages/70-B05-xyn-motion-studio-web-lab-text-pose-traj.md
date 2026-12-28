**[B05] XYN Motion Studio (Web) Lab — text/pose/trajectory-driven motion generation**
- **Company:** Sony (XYN brand, Sony Electronics)
- **Status:** Public beta/preview (labeled "Lab") · **Released:** 2026-11-12 · **New**
- **Surface:** Studio tool (web app, character-animation pipeline) for existing XYN Motion Studio (mocopi) users
- **Primary source:** <https://xyn.sony.net/en/news/xyn-motion-studio-web-lab-app-release>
- **Underlying research:** Plausibly related to Sony's own "MoLA: Motion Generation and Editing with Latent Diffusion Enhanced by Adversarial Training" (arXiv 2406.01867, code at github.com/sony/MoLA) — matches the shipped feature set, but not explicitly cited by the product page, so treat as plausible, not confirmed.
- **Availability:** Web browser, for existing XYN Motion Studio users signed in with an XYN Account + Motion Studio User ID (an open tutorial mode is available to anyone). No price disclosed; feature set explicitly unstable ("Lab").

**What shipped:** A browser-based "Lab" companion to XYN Motion Studio that generates new motion clips from a text prompt, from a specified pose, or along a drawn movement trajectory.
**What research it translates:** The feature set (text-conditioned motion generation plus Tween-style editing) matches the capabilities Sony's own MoLA paper describes; the product page does not name MoLA or any model, so this is an inferred link via capability match, not a confirmed citation.
**Practical significance:** Sony positions this as a way for existing mocopi/Motion Studio customers to generate and clean up motion data without a mocap shoot — e.g., drafting locomotion or filling in transitions from a text description or trajectory sketch.
**Engineering details:** Runs entirely in-browser against a cloud backend (cs.xyn.sony.net); retargeting and foot-sliding correction operate on generated or imported motion against a chosen avatar skeleton.
