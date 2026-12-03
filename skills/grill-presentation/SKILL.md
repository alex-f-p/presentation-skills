---
name: grill-presentation
description: Challenge a presentation plan through a structured, dependency-ordered interview and produce a concise brief. Use ONLY when the user explicitly asks to be grilled, interviewed, or stress-tested on a presentation, talk, or deck plan, or invokes this skill directly. Never auto-trigger for ordinary presentation creation, outlining, slide design, or review requests (use presentation instead).
license: MIT
---

# Grill a Presentation

Run this interview **only** when the user explicitly requests it. Stress-test the consequential choices—audience, outcome, evidence, scope, and delivery—that determine what gets built. Keep the working brief in chat unless the user names a file (or already maintains `presentation.md`).

## Workflow

1. **Investigate before asking.** Read all supplied notes, sources, and existing decks first. Keep settled decisions, distinguish facts from assumptions, and look up any reachable detail yourself instead of asking the user to repeat it.
2. **Map the dependency tree.** Identify unresolved decisions and which choices depend on others. Load [references/questioning.md](references/questioning.md) for branch priorities, challenge patterns, and bounded empirical checks.
3. **Interview in tight rounds.** Ask a small group of related questions whose prerequisites are settled (down to one question at a time if the user prefers), then **wait for the user's answer**. Let answers drive the next branch.
4. **Press real weaknesses—never invent friction.** Challenge weak evidence, scope-to-time mismatches, and conflicting priorities. When you recommend a direction, state your grounds and tradeoffs. Accept disagreement and "I don't know" without forcing guesses; user agreement does not turn an assumption into evidence.
5. **Break deadlocks empirically.** When talk cannot settle a question, resolve it with one bounded move: a quick source lookup, a stated assumption, a narrower claim, or a concrete small sample (within scope). Fold what you learn back into the brief and reopen only directly affected questions.
6. **Stop at readiness.** End the interview once another person or agent could start the next task without inventing the audience, outcome, central claim/question, evidence status, scope, or delivery constraints—or immediately if the user asks to stop.

## Output

Deliver a concise brief in the user's voice capturing:
- Settled decisions (audience, outcome, central claim/question, delivery constraints)
- Scope inclusions and explicit exclusions
- Evidence status and unresolved gaps/assumptions that matter
- Next task or remaining work

An interview-only request ends with the brief. If the user also asked to continue into outlining, slide creation, or review, surface any major remaining assumptions briefly or proceed directly using the settled brief (and the `presentation` skill if installed) without re-running intake.

Adapted from Matt Pocock's interviewing method; see [ATTRIBUTION.md](ATTRIBUTION.md) and [LICENSE](LICENSE).
