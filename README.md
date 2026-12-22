# Indian Sarcastic Voice Skill

An agent skill for writing witty, natural-sounding Indian English and Hinglish
voiceovers, with dry humor and delivery guidance that helps scripts sound
spoken rather than robotic.

## What it helps with

- TTS-ready scripts for reels, explainers, comedy, and everyday topics.
- Indian English, light Hinglish, or conversational Hinglish.
- Natural pacing, pauses, punchlines, and pronunciation.
- Separate delivery notes so stage directions are not accidentally read aloud.
- Guidance for using an available text-to-speech provider when audio is wanted.

This repository contains the skill instructions, not a TTS engine or API
credentials. Audio generation depends on a provider configured in your
environment.

## Install

To install it in another project, copy the skill folder from this repository
into that project's `.agents/skills/` directory. The final path should be:

```text
.agents/skills/indian-sarcastic-voice/
```

For example, from this repository's root:

**Windows (PowerShell):**

```powershell
$target = "C:\path\to\your-project\.agents\skills"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Recurse .\.agents\skills\indian-sarcastic-voice $target
```

**macOS / Linux:**

```bash
mkdir -p /path/to/your-project/.agents/skills
cp -R .agents/skills/indian-sarcastic-voice /path/to/your-project/.agents/skills/
```

To install it globally, copy that same folder into your agent's global skills
directory. The exact location depends on the agent you use; for Antigravity,
the documented location is `~/.gemini/config/skills/` (on Windows,
`%USERPROFILE%\.gemini\config\skills\`).

## Try it

Ask your agent for something like:

> Write a 20-second Hinglish voiceover about Monday morning standups. Keep it
> dry and relatable, and give me clean text for TTS.

The skill asks for missing details such as topic, language, length, and whether
you want a script or generated audio. It includes a
[tone and delivery guide](.agents/skills/indian-sarcastic-voice/references/tone-and-delivery.md)
with examples and pronunciation tips.

## License

This project is released under the [MIT License](LICENSE).
