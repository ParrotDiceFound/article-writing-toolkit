# Article Writing SOP — From Voice Dump to Finished Draft

How articles go from raw ideas to a publishable draft.

---

## The Pipeline

### Phase 1: Voice Cleanup (`/VoiceCleanup`)
**Who does the work: AI (90%) / You (10%)**

Start with a raw voice dump — dictated notes, rambling thoughts, stream of consciousness. The VoiceCleanup skill cleans it up to read smoothly while preserving your exact wording. No rewriting, no AI voice — just making dictation readable.

Review the output for anything the cleanup mangled or misunderstood.

### Phase 2: Structural Edit (`/structural-edit`)
**Who does the work: You (70%) / AI (30%)**

This is the most collaborative phase. The goal is getting the argument and narrative into the right order — what's the throughline, what sections exist, what goes where.

AI is useful here for moving big blocks around and proposing structures, but you drive the ideas. AI tends to converge on too-narrow or too-obvious framings if left to its own devices. This phase requires heavy back-and-forth: you push the ideas, AI helps organize them.

AI is also useful as a brainstorming buddy here — when you're stuck on how to frame something or where a section should go, having something to react to is faster than staring at a blank page.

**Key opportunity: Search your notes here.** During structural editing, pull in relevant notes from your knowledge base — prior writing, research notes, book highlights, examples from your work. This is where a second brain / personal knowledge base pays off. AI doesn't know what's in your files unless you search for it, and the pieces that work best are the ones where you pull in prior thinking rather than letting the AI fill gaps with generic material.

### Phase 3: De-AI-ify Pass (`/de-ai-ify`)
**Who does the work: AI (80%) / You (20%)**

Essentially a linter for AI voice. Strips out the worst patterns — "delve into," "it's worth noting," "landscape," unnecessary hedging, false enthusiasm, hollow transitions. The goal is removing the AI residue that crept in during structural editing.

Review the flagged changes and approve/reject.

### Phase 4: Rewrite and Research
**Who does the work: You (80%) / AI (20%)**

The real writing happens here. Rewrite the piece in your own voice, section by section. Back-and-forth with AI to flesh out specific claims, find supporting evidence, get precise numbers, and fill gaps.

AI is useful as a brainstorming partner when stuck — generate something to react to rather than writing from scratch. But the prose and argument are yours.

This is iterative — a section might go through several rounds of writing, researching, rewriting.

### Phase 5: Copy Edit (`/copy-edit`)
**Who does the work: AI (80%) / You (20%)**

Interactive copy editing pass. Flags issues one by one for your approval — grammar, consistency, clarity, word choice. The AI is good at catching mechanical issues; you have final say on voice and style choices.

---

## Division of Labor

AI is strong at:
- **Mechanical cleanup** — voice-to-text smoothing, copy editing, de-AI-ifying
- **Moving big pieces around** — restructuring sections, proposing outlines
- **Brainstorming buddy** — generating something to react to when stuck, during structural editing and rewriting
- **Research retrieval** — finding sources, pulling notes, synthesizing evidence

You must drive:
- **The ideas** — AI will converge on conventional/obvious framings without pushback
- **The argument structure** — what the piece is actually *about*, what makes it interesting
- **Voice and style** — the rewrite phase is where the piece becomes yours, not a collaboration
- **Your knowledge** — knowing what prior thinking, examples, or research to pull in (search tools help surface it, but you decide what's relevant)

The general pattern: AI handles the mechanical/labor-intensive ends of the pipeline (cleanup at the start, copy edit at the end). The creative middle — structural editing and rewriting — is human-driven with AI as a tool and brainstorming partner.

---

## Tools Reference

| Phase | Primary Tool | Trigger |
|-------|-------------|---------|
| Voice Cleanup | `VoiceCleanup` skill | `/VoiceCleanup` |
| Structural Edit | `structural-edit` command | `/structural-edit` |
| De-AI-ify | `de-ai-ify` command | `/de-ai-ify` |
| Copy Edit | `copy-edit` command | `/copy-edit` |
