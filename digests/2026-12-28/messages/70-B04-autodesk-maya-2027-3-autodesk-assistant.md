**[B04] Autodesk Maya 2027.3 — Autodesk Assistant "Do work for me" (Maya MCP server tools, Tech Preview)**
- **Company:** Autodesk (borderline — keep and flag per sources list)
- **Status:** Public beta/preview (Tech Preview, opt-in, off by default) · **Released:** ~2026-11-20 (exact day not stated by Autodesk's own help page) · **New**
- **Surface:** Maya 2027.3 in-app AI assistant / Model Context Protocol (MCP) server
- **Primary source:** <https://help.autodesk.com/cloudhelp/2027/ENU/Maya-Assistant/files/MAYA_ASSISTANT.html>
- **Underlying research:** no traceable paper (wraps third-party LLM clients via MCP; Autodesk cites no internal model or paper)
- **Availability:** Included with Maya 2027.3 and later (and Maya Creative 2027.3) for existing subscribers; no separate purchase mentioned. Requires a Maya restart to enable Level 3; admins can lock/disable the feature.

**What shipped:** Autodesk Assistant gained a third, read-write access level in Maya 2027.3: "Do work for me," which plans a task, shows the MEL/Python script it intends to run, and executes it after user approval, powered by new "Maya MCP server tools" (Tech Preview, off by default).
**What research it translates:** An engineering/product integration of the Model Context Protocol (an open agent-tooling standard) into Maya's scripting layer, not a result from an Autodesk research paper; Autodesk's documentation cites no model or research source, being client-agnostic.
**Practical significance:** For the first time, any Maya 2027.3 subscriber can opt into having an AI agent directly edit a Maya scene (fixing textures, modifying rigs, etc.) via approved script execution, rather than only querying documentation.
