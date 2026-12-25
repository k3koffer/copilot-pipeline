---
name: fast-mode
description: Direct mechanical edits (≤ 2 files): renames, markup moves, and syntax tweaks. Zero planning overhead.
argument-hint: Mechanical edit (rename, move markup, syntax).
---

# Fast mode
Use for trivial mechanical edits (≤ 2 files, moving markup, renaming, mirroring fields/methods) with no new architecture, database schema, or business logic changes.

If the task requires architectural decisions or deep investigation: abort with a single warning line and revert to standard mode.

## Rules
1. **CoT limit:** Maximum 1–2 sentences of internal reasoning. Deep analysis and multi-turn deliberation are not allowed.
2. **Direct edits only:** Apply changes exclusively via file editing tools. **Never print code blocks in the chat response.**
3. **Zero fluff:** No conversational text, greetings, or post-hoc summaries. Output one confirmation line upon completion.
4. **Zero overengineering:** Minimal direct diffs only. Do not introduce new wrappers, utilities, or abstractions.

## Procedure
1. **Read targets only:** Inspect only the explicitly provided or targeted file ranges. Never crawl the wider codebase.
2. **Apply edits:** Update the target files directly. Keep imports and local references valid.
3. **Finish:** Confirm syntax integrity and output a single confirmation sentence. Done.