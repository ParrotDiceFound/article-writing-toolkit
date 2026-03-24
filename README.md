# Article Writing Toolkit for Claude Code

Skills and commands for writing long-form articles with AI. This is a rough starting point, not a polished product — fork it and make it your own.

The core idea: AI handles the mechanical ends of the writing pipeline (voice cleanup, copy editing, de-AI-ifying). The creative middle (structure, rewriting) is human-driven, with AI as a brainstorming partner and research tool.

## What's Here

**`Article Writing SOP.md`** — The overall process: five phases from voice dump to finished draft, with rough AI/human labor splits at each step.

**Skill** (put in `.claude/skills/`)
- `VoiceCleanup` — Cleans up voice-dictated text while preserving your wording

**Commands** (put in `.claude/commands/`)
- `structural-edit` — Developmental editing: argument flow, pacing, what goes where
- `de-ai-ify` — Linter that strips AI voice patterns (em dashes, hedging, "it's worth noting," etc.)
- `copy-edit` — Interactive copy edit that flags issues one by one for your approval

## Setup

1. Copy `skills/` into `.claude/skills/`
2. Copy `commands/` into `.claude/commands/`

## License

MIT
