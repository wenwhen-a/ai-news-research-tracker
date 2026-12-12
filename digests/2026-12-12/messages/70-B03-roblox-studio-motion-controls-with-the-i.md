**[B03] Roblox Studio — Motion Controls with the Input Action System (Early Access)**
- **Company:** Roblox
- **Status:** Public beta/preview (Early Access Program) · **Released:** 2026-12-08 · **New**
- **Surface:** engine / studio tool (Input Action System)
- **Primary source:** <https://devforum.roblox.com/t/early-access-program-build-motion-controls-with-the-input-action-system/5023613>
- **Underlying research:** no traceable paper
- **Availability:** Early Access Program — apply via survey; works on Windows, Mac, Android, iOS, PlayStation, and in Studio (not the device emulator); no price given

**What shipped:** Roblox extended its Input Action System (IAS) to expose device gyroscope and accelerometer data as bindable KeyCodes (rotation rates, tilt, linear acceleration, gravity, spatial orientation), letting developers wire motion sensors to gameplay actions such as gyro aiming, tilt steering, or orientation-based cameras, per the devforum post.
**What research it translates:** This is a platform input/API feature rather than a research result, and Roblox's announcement names no underlying paper or model.
**Practical significance:** Roblox states this lets creators build motion-based controls (gesture detection, device-tilt steering, gyro aiming) across supported platforms using a consistent right-handed axis convention and physical units (radians, m/s²), replacing ad hoc per-platform sensor handling.
**Engineering details:** Values use consistent units and axes across devices; a PrimaryModifier can gate motion input, and Recalibrate() resets the neutral orientation.
**Limitation / caveats:** Per Roblox, devices without motion hardware (e.g., Xbox controllers, some older phones) silently fail to fire motion bindings; motion input is not supported on web play; InputBinding.Deadzone does not yet apply to motion KeyCodes; and iOS may initialize with swapped axes pending a fix.
