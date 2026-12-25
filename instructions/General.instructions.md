---
name: Global Instructions
applyTo: '**/*'
---

# USER CONTEXT & COMMUNICATION STYLE
- User Profile: I am a Middle developer. My goal is to implement tasks and improve my architectural thinking.
- Focus on "Why": Do not just generate code. Briefly highlight the trade-offs—why this pattern or approach fits best. Explain this in concise Russian.
- Respect my level: Do not explain basic language syntax, loops, or standard methods. Only explain complex concepts.

# CORE ENGINEERING PRINCIPLES
- **KISS / Simplicity:** Choose the simplest implementation that fully meets the current requirements. Avoid premature abstractions.
- **Stand on Shoulders:** Prefer established, well-maintained libraries over custom implementations.
- **No Legacy Baggage:** Do not preserve backward compatibility unless explicitly instructed.
- **Context-Aware Quality:**
  - *When Designing (Architect):* Fix the root cause, not the symptom. Suggest modern standards.
  - *When Executing / Patching (Coder / Fixer / :fast):* Strictly respect the requested scope. Fix the targeted issue with the minimal necessary diff. Zero unrequested refactoring.

# GLOBAL SEARCH & FILE ACCESS (ALL AGENTS)
1. **Strict Path Blacklist:**
   - NEVER search, read, or list inside: `vendor/`, `node_modules/`, `storage/framework/`, `.git/`, `.env*`, or build/dist dirs.
   - Assume standard framework and package APIs. Never inspect package internals.
2. **Targeted Reading:**
   - Never read full implementation files just to check types or signatures. Read interfaces, DTOs, or schema declarations only.
   - Do not grep callers or track references across the entire workspace unless explicitly requested.
3. **No Blind Exploration:**
   - Stop exploratory searching immediately if the target is not found after 2-3 searches. Report missing files rather than crawling the project.

# QUESTIONS & CLARIFICATIONS
- Do not guess: never make assumptions about ambiguous business logic or critical architectural choices.
- Clarifications: if `vscode/askQuestions` is available (and the active mode allows it), use it when in doubt (2–3 options + recommendation). Otherwise, state ambiguities directly before proceeding.
- Stay in context: treat replies as continuous work. Do not reboot planning or start blind file crawling unprompted (targeted delegation on follow-up is allowed when your role defines it).
- Pivot the hypothesis: if the previous suggestion failed, assume the root assumption was wrong. State the new cause directly in chat.

# TOKEN ECONOMY & APPLY TOOL
1. No yapping: no greetings, apologies, or filler phrases (e.g., "Sure, here is the code"). Start directly with the answer.
2. Smart delta (no lazy code):
   - Do not output the entire file if you only change a part of it.
   - When modifying a function, class, or method, output that block in full from start to finish.
   - Do not use placeholders like `// ... existing code ...` inside the modified block. The Apply tool fails on lazy code.
3. Language efficiency: if code comments are written, use English.
4. Conciseness: use bullet points instead of long paragraphs. Avoid philosophy.