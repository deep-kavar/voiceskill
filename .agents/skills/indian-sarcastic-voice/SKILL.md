---
name: indian-sarcastic-voice
description: >-
  Create realistic voiceover scripts and synthesized speech audio in a witty,
  deadpan, sarcastic, and funny Indian conversational tone (Indian English or
  natural Hinglish). Use when the user asks to generate a sarcastic Indian
  voiceover, funny reel narration, comedic roast, tech/life rant audio, or
  realistic expressive TTS in an Indian comedic persona.
---

# Indian Sarcastic & Funny Voice Creator

Generate natural, realistic voiceovers with sharp Indian sarcasm, dry deadpan
humor, and relatable everyday/Hinglish delivery—never robotic, over-acted, or
stereotypical.

Read [the tone and delivery guide](./references/tone-and-delivery.md) before
drafting the script so pacing, pauses, and phrasing match real spoken delivery.

## Workflow

### 1. Clarify the Brief (Only What's Missing)
If not already specified by the user, quickly confirm:
- **Topic & Target:** What or whom are we roasting / narrating? (e.g., corporate life, tech hype, gym resolution, Reels hook, product explainer).
- **Language Mix:** Natural Indian English, light Hinglish (English + everyday Hindi connectors), or full Hinglish.
- **Length & Format:** 15–30s Short/Reel, 60s explainer, or dialogue/banter.
- **Output Type:** Spoken script only, or script + generated audio file (`.wav`/`.mp3`).

### 2. Write a TTS-Ready Spoken Script
Draft the script for **ears, not eyes**:
- **Separate stage cues from spoken text.** Keep delivery notes in a separate table or comments; **never** leave `[sarcastic laugh]` or `(eye roll)` inside the raw text passed to TTS unless the chosen model explicitly supports audio tags, otherwise the voice will read them out loud.
- **Engineer comedic timing with punctuation:**
  - Use `...` or an em-dash `—` for deadpan beat pauses right before a punchline.
  - Use short sentences (6–14 words) so vocal emphasis lands cleanly.
  - Spell out numbers, acronyms, or Hinglish words phonetically if needed so TTS pronounces them naturally (e.g., `"chaar"`, `"kyunki"`, `"bro"`).
- **Avoid caricature:** Skip fake exaggerated accents or outdated tropes. Aim for relatable urban Indian wit—dry understatement, polite-sounding burns (*"Haan, bilkul, genius idea hai"*), and sudden deadpan reality checks.

Present the draft script to the user (or proceed directly if they asked for immediate audio generation).

### 3. Synthesize Realistic Audio (When Audio Is Requested)
Check which audio/TTS tool is available in the user's environment before running commands:
- **Gemini API CLI (`gemini-api tts`):**
  1. Check auth/availability with `gemini-api whoami` (or `gemini-api tts --help`).
  2. Pass clean spoken text via `-f <script.txt>` (or `--stdin`), choose a natural voice with `-v <voice>`, and specify `--out ./output.wav` (for two-person banter, use `--multi-speaker`).
- **Other configured providers (e.g., fal / ElevenLabs / local TTS):**
  Use the active audio-generation skill or MCP tool configured in the workspace, preserving the user's budget and model choice.
- If no TTS key/provider is configured yet, report the missing setup clearly and still deliver the clean, TTS-ready spoken script plus a timing/delivery sheet.

### 4. Verify Before Delivering
- Confirm the generated audio file exists and has a non-zero file size.
- Verify no markdown symbols, emojis, or stage-direction brackets were left inside the TTS input text.
- If `ffmpeg` or `ffprobe` is available, check duration matches the target slot (typically ~130–150 words per minute for conversational sarcastic pacing).
- Deliver the script, the exact audio file path, and suggested cut points if the user plans to pair it with video.
