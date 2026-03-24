---
name: copy-edit
description: Interactive copy edit + AI pattern check — flags issues one by one for approval
argument-hint: [file_path]
allowed-tools: Read, Edit
---

# Interactive Copy Edit + AI Check

Read the file at `$ARGUMENTS`, scan for AI-generated patterns and copy edit issues, then walk through them one at a time for approval. Apply accepted changes directly to the original file.

## Step 1: Read the File

Read the full contents of `$ARGUMENTS`.

## Step 2: Build the Issue List

Do a single full pass and compile a numbered list of all issues. For each, record:
- Line number(s)
- Category (AI Pattern or Copy Edit)
- The exact problematic text
- Suggested replacement

### AI Pattern Detection

**Transitions and hedges:**
- "However," "Moreover," "Furthermore," "Additionally," "Nevertheless" as sentence starters
- "While X, Y" constructions (restructure as two sentences or use "but")
- "It's important to note," "It's worth noting," "It's worth mentioning"
- "At the risk of being hyperbolic"
- "It's worth starting with"
- "Followed to its logical conclusion"
- "The distinction matters because"
- "It's important for you to understand"

**Announcement language:**
- "Enter stage left:" or theatrical introductions
- "Here's why:", "Here's what I learned:", "Let me explain:"
- Standalone transition sentences that just introduce the next section without adding content (e.g., "That's where X comes in.")

**Corporate buzzwords:**
- "utilize" → "use"
- "leverage" (non-financial context) → "use"
- "facilitate" → "help" or "enable"
- "optimize" → "improve"
- "differentiating factor" → "differentiator" or rephrase

**Structural AI tells:**
- Em-dashes used as inline bullet structures mid-paragraph: `term — definition, term — definition` pattern
- **Bold text** used to emphasize a word or phrase in the middle of running prose (not headers, callouts, or genuinely critical emphasis). AI loves bolding random phrases.
- Exactly three parallel examples or bullet points in a row — classic AI filler pattern
- Rhetorical question immediately answered by the next sentence

**Vague quantifiers:**
- "various," "numerous," "myriad," "a plethora of"

### Copy Edit Detection

**Typos and misspellings:** Scan carefully, including voice-dictation artifacts (e.g., apostrophes in the middle of words, transposed letters, doubled words).

**Grammar:**
- "it's" vs "its" errors
- Missing words (e.g., "how work with" instead of "how to work with")
- Subject-verb agreement errors
- Wrong tense consistency within a paragraph
- Comma splices (two independent clauses joined only by a comma with no conjunction)

**Punctuation:**
- Missing commas after introductory clauses
- Inconsistent quote style within a passage

**Clarity:**
- Sentences where the subject of "it," "they," or "this" is ambiguous
- Run-ons that should be split

**Do NOT flag:**
- Intentional stylistic fragments
- Casual or informal register that's consistent with the author's voice
- Technical terms, proper nouns, or product names
- Parenthetical asides that are clearly intentional

## Step 3: Announce the Count

Before starting the loop, say:

```
Found [N] issues: [X] AI patterns, [Y] copy edits.
Going through them one at a time.
```

## Step 4: Interactive Review Loop

Present all issues one at a time. Do NOT apply any edits yet — just collect accept/skip decisions.

For each issue, present in this format:

```
───────────────────────────────────────
Issue [N] of [total]  ·  [AI Pattern | Copy Edit]
───────────────────────────────────────

Line [line number]:
"[show ~1 sentence of context, with the problem in the middle]"

Issue: [one-line description of the problem]

Suggested fix:
"[replacement text only — not the full sentence unless needed for clarity]"

───────────────────────────────────────
(a) accept  (s) skip  (q) stop
```

Wait for the user's response before moving to the next issue.

- **a / accept / y / yes** → mark as accepted, say "Got it." then show the next issue
- **s / skip / n / no** → mark as skipped, say "Skipped." then show the next issue
- **q / stop / quit** → stop collecting and proceed to Step 5
- If the user types alternative replacement text → store that as the fix instead of the suggestion

## Step 5: Confirm Before Applying

After all issues are reviewed (or user stops), show the full list of accepted changes for confirmation:

```
───────────────────────────────────────
Ready to apply [N] changes:

1. Line [X] — "[original]" → "[fix]"
2. Line [X] — "[original]" → "[fix]"
...

Apply all? (y) yes  (n) cancel
───────────────────────────────────────
```

If the user confirms, apply all accepted edits using the Edit tool on the original file.

## Step 6: Summary

When all edits are applied:

```
───────────────────────────────────────
Done.
Accepted: [N] changes applied
Skipped: [N]
───────────────────────────────────────
```

No further commentary.
