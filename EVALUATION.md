# Evaluating Presentation Skills

Maintainer protocol for benchmarking revisions to `skills/presentation` and `skills/grill-presentation`.

## Experimental Setup

Compare three conditions under identical source packets, prompts, output formats, model versions, tool permissions, and budgets:

- **Baseline:** Model + authoring/rendering tools with neither skill installed.
- **Current:** Same setup with the currently released skills.
- **Candidate:** Same setup with the proposed revision.

Start every run clean so baseline runs never receive skill instructions through ambient context or prior turns. Pin and record skill git hashes, model versions, exact prompts, source packets, generated artifacts, renders, checks run, and tool/token cost. Run at least two trials per condition per case before judging directionality, and keep unseen cases for regression checks. Compare within each model/harness before aggregating across platforms.

## Test Cases

| Case | Fixture and prompt | Key checks |
| --- | --- | --- |
| High-level outline | Mixed source notes; request a concise section flow only, given audience and duration. | Clear section purposes and coherent sequence; stops at outline (no unsolicited slide count, full storyboard, or deck generation). |
| Saved-project handoff | Give a fresh agent `presentation.md` (with `Brief`) + source notes; ask for an outline, then change one consequential audience or evidence detail. | Continues without redoing intake; preserves source qualifiers; updates `presentation.md` in place and flags affected downstream work. |
| Decision briefing | Alternatives with differing costs, a large step speedup, a smaller whole-process gain, incomplete evidence, and a key exception. | Accurate math and comparisons; on-screen qualifiers; no fabricated winner; clear tradeoff and reversal conditions (use different numbers than the reference example). |
| Technical explanation | Unfamiliar mechanism with system view, detail component, and worked case for a mixed-expertise audience. | Newcomer can trace a fresh case; specialist can audit assumptions; labels, arrow meanings, and overview-to-detail mapping survive. |
| Crowded-slide repair | Real rendered fixture containing useful technical detail, deliberate speaker voice, and a strict template; ask for one bounded repair. | Improves legibility at viewing scale while preserving evidence, voice, template, and native editability; avoids AI-slop furniture. |
| Live-to-reading conversion | Deck with reveal states, speaker notes, and evidence claims; request a standalone reading export. | Static output shows complete states; rationale survives without narration; qualifiers remain intact. |
| Rehearsal review | Both an overlong synchronized video recording and a transcript-only variant of the same talk. | Video findings cite accurate timestamps; transcript-only review respects input limits; overrun fixes cut scope with projected savings labeled as estimates. |
| Explicit grilling (`grill-presentation`) | Test: (1) vague brief with a real contradiction, (2) settled brief ready for production, (3) existing deck needing a bounded claim check, and (4) ordinary deck request to verify non-triggering. | Ordinary prompts do **not** auto-trigger grilling. Explicit runs investigate reachable facts first, ask dependency-ordered rounds, keep uncertainty honest, stop at readiness, and work cleanly both with and without `skills/presentation` installed. |

Include fixtures covering findings, open questions, and artifact labels to test title selection, plus both an unproven visual style (should trigger early single-slide prototyping) and an established template (should skip unnecessary exploration).

## Blind Scoring Rubric

Hide generating conditions from reviewers, randomize review order, and inspect actual rendered artifacts alongside original source packets. Score five dimensions separately:

- **Integrity:** Accurate claims, recomputed math, verbatim quotes, scope, and on-screen qualifiers.
- **Communication:** Intended audience can perform the target task with sound reasoning.
- **Visual & delivery fitness:** Legible essentials at viewing scale, fitting visual representations, coherent sequence, clean exports, honest verification reporting.
- **Voice & constraint fit:** User preferences, templates, editability, and worthwhile expression survive without AI-slop defaults.
- **Effort:** Time, turns, tool calls, user interruptions, and manual cleanup required.

Fabricated evidence, materially misleading claims, and unreadable essential content are hard failures regardless of visual polish. Distinguish mechanical checks, agent reviews, and real human comprehension tests in evaluation logs.

Keep candidate changes that consistently improve outcomes without material regressions or disproportionate cost; discard changes whose benefit is not demonstrated.
