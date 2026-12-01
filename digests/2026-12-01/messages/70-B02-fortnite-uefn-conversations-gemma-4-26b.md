**[B02 · Update] Fortnite / UEFN Conversations — Gemma 4 26B NPC-tuned language model**
- **Company:** Epic Games
- **Status:** GA · **Released:** 2026-11-30 · **Update**
- **Surface:** Engine / creator tool (UEFN Conversations AI-NPC dialogue system)
- **Primary source:** <https://forums.unrealengine.com/t/introducing-a-new-language-model-for-conversations-that-reduces-latency-and-makes-npc-dialogue-more-natural/2875206>
- **Underlying research:** arXiv:2607.02770, "Gemma 4 Technical Report" (Google DeepMind) — the base model Epic fine-tuned; Epic has not published a separate paper for its own NPC-specific fine-tune.
- **Availability:** Opt-in now via the model dropdown on the Persona Modifier in UEFN (free, no separate licensing mentioned); all islands using Conversations switch automatically on 2027-03-01, when the outgoing model (Gemini 3.1 Flash-Lite) retires.

**What shipped:** Update since 2026-10-26 (prior tracked change: Conversations' voice backend moved to ElevenLabs Eleven v4 Turbo).
**What research it translates:** The base model is Google DeepMind's openly published Gemma 4 family (arXiv:2607.02770), a decoder-only transformer line spanning five sizes (E2B through 31B) with a "thinking mode." Epic's post describes its own NPC-dialogue fine-tune but does not cite or publish a paper for that fine-tuning work specifically.
**Practical significance:** Epic reports a median voice-to-reply latency of 1 second versus 1.8 seconds for the outgoing model in its internal tests, plus higher internal scores for staying in-character and fewer repetitive replies — Epic's own, independently unverified benchmarks.
**Engineering details:** The new model is selected per-NPC from a dropdown on the Persona Modifier in UEFN's Conversations tool; existing personas, prompts, Verse code, and struct definitions carry over unchanged, though Epic warns that prompts tuned for Gemini may need revision.
