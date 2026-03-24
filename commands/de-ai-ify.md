---
allowed-tools: Read, Write, Edit
description: Remove AI-generated jargon and restore human voice to text
argument-hint: [file_path]
---

# De-AI-ify Text

Remove AI-generated patterns and restore natural human voice to your writing.

## Processing: $ARGUMENTS

I'll create a de-AI-ified version of your text that sounds more human and less
machine-generated.

## What Gets Removed

### 1. Overused Transitions

- "Moreover," "Furthermore," "Additionally," "Nevertheless"
- Excessive "However" usage
- "While X, Y" openings

### 2. AI Clichés

- "In today's fast-paced world"
- "Let's dive deep"
- "Unlock your potential"
- "Harness the power of"

### 3. Hedging Language

- "It's important to note"
- "It's worth mentioning"
- Vague quantifiers: "various," "numerous," "myriad"

### 4. Corporate Buzzwords

- "utilize" → "use"
- "facilitate" → "help"
- "optimize" → "improve"
- "leverage" → "use"

### 5. Robotic Patterns

- Rhetorical questions followed by immediate answers
- Obsessive parallel structures
- Always using exactly three examples
- Announcement of emphasis

### 6. Em Dashes

- Replace all em dashes (—) with alternative punctuation: commas, periods, colons, semicolons, or parentheses depending on context
- An em dash used for an aside or parenthetical → commas or parentheses
- An em dash introducing a conclusion or restatement → colon or period
- An em dash creating a dramatic pause → period and new sentence
- Two em dashes bracketing a clause → commas or parentheses
- LLMs massively overuse em dashes. Most sentences read better without them.

### 7. Thread/Social-Specific Patterns

- **Announcement language** — "Here's why:", "Here's what I learned:", "Let me explain:"
- **Melodrama** — "But something was missing", "Everything changed when..."
- **Credential-citing scaffolding** — "X cited Y who invented Z" (unless lineage is essential)
- **Dismissive framing** — "I tried them all. Cool ideas. But in practice?" → "I love them, but..."
- **Absolute claims** — "basically all of X" → "a lot of X"
- **Repeated personal intros** — Re-establishing context that was already established
- **Stiff parallel structures** — "Not only does it X, but it also Y" → "It does X. And it does Y."

## What Gets Added

### Natural Voice

- Varied sentence lengths
- Conversational tone
- Direct statements
- Specific examples

### Human Rhythm

- Natural transitions
- Confident assertions
- Personal perspective
- Authentic phrasing

### For Threads/Social

- **Personal context first** — "After playing around with X, I was inspired to..." not "X says Y about Z"
- **Genuine appreciation** — "I love them, but..." acknowledges value before critique
- **Humble qualifiers** — "It still feels very early", "will probably seem primitive", "if you squint"
- **Broadening parentheticals** — "(and CLI stuff more generally)" shows awareness beyond one product
- **Short summaries over long quotes** — Distill source material to essence in your words

## Process

1. **Read original file**
2. **Create copy with "-HUMAN" suffix**
3. **Apply de-AI-ification**
4. **Provide change log**

## Output

You'll get:

- A new file with natural human voice
- Change log showing what was fixed
- List of places needing specific examples

## Example Transformations

**Before (AI):** "In today's rapidly evolving digital landscape, it's crucial to
understand that leveraging AI effectively isn't just about utilizing
cutting-edge technology—it's about harnessing its transformative potential to
unlock unprecedented opportunities."

**After (Human):** "AI works best when you use it for specific tasks. Focus on
what it does well: writing code, analyzing data, and answering questions."

Let me de-AI-ify your text!
