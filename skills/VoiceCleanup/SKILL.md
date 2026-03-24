---
name: VoiceCleanup
description: Clean up voice-dictated text to read smoothly while preserving the author's exact wording. USE WHEN clean up, clean this up, make this read well, voice cleanup, fix dictation, smooth this out, polish this text.
---

# VoiceCleanup — Voice-to-Text Cleanup

Light editing of dictated or rough text. Preserves the author's exact wording and meaning — this is cleanup, not rewriting.

## Core Principle

Make it read like the author typed it themselves. Don't change what they said — just remove the artifacts of speaking instead of typing.

## What to Fix

### Speech-to-Text Artifacts
- Remove filler words ("um," "uh," "you know," "like" when used as filler)
- Fix repetitive phrases common in speech
- Smooth out incomplete sentences or false starts
- Correct obvious transcription errors
- Fix punctuation and capitalization

### Light Readability Adjustments
- Break run-on sentences where natural pauses occurred
- Add paragraph breaks at topic shifts
- Smooth transitions between thoughts
- Add qualifying language where the author clearly intended it: "I suspect," "in my experience," "tends to"

## What NOT to Do

- Don't change the wording — preserve the author's vocabulary and phrasing
- Don't summarize or compress — keep the full content
- Don't paraphrase — if they said it a specific way, keep that way
- Don't restructure the argument or flow
- Don't add new concepts, frameworks, or examples
- Don't expand — adding sentences where there was one is rewriting, not cleanup
- Don't apply editorial standards — this isn't article editing

## Example

**Dictated input**: "So diversification, you know, it reduces risk in your investment portfolio and, um, that's something that most people should be doing. I think the, the challenge is that people hear diversification and they think it means like buying 20 stocks instead of 5 but that's not really what it means"

**Cleaned output**: "Diversification reduces risk in your investment portfolio, and it's something most people should be doing. I think the challenge is that people hear diversification and they think it means buying 20 stocks instead of 5, but that's not really what it means."

## Workflow

1. Take the dictated text (from $ARGUMENTS, clipboard, or conversation)
2. Apply cleanup edits
3. Output the cleaned text directly — no commentary unless asked for it
