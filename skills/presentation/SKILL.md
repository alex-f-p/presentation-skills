---
name: presentation
description: Plan, structure, design, review, or rehearse presentations, talks, and slide decks across any format (.pptx, Google Slides, Keynote, Marp, Reveal.js, HTML, PDF). Use when the user asks to define a presentation brief, turn notes into an outline or storyboard, write speaker notes or reading handouts, create or repair slides, convert a live deck for standalone reading, critique a deck, or review a rehearsal recording or transcript. Do not use for explicit pre-planning grilling interviews (use grill-presentation only when explicitly requested).
license: MIT
---

# Presentation

Help the user plan, develop, design, or review a presentation at the exact stage and depth requested. Start from whatever context, notes, or deck already exists. Do not force earlier stages when the user asks for a later one, and stop where the request ends.

## Choose the Entry Point

Load only the reference file(s) needed for the active task:

| Task | Load first | Deliverable |
| --- | --- | --- |
| Define or reframe audience, goal, scope, or delivery constraints | [references/brief-and-audience.md](references/brief-and-audience.md) | Concise brief |
| Build or revise argument, evidence, outline, storyboard, speaker notes, or demo plan | [references/develop-and-evidence.md](references/develop-and-evidence.md) | Outline, storyboard, or talk track |
| Choose visuals, build or repair slides, create reading exports, or verify renders | [references/design-and-render.md](references/design-and-render.md) | Deck, notes, exports, and verification report |
| Critique a deck/outline or review a rehearsal (script, transcript, audio, video) | [references/review-and-rehearse.md](references/review-and-rehearse.md) | Ranked findings, requested repairs, and recheck results |

For end-to-end requests ("make a 15-minute deck from these notes"), move cleanly through the needed stages in order without stalling for unnecessary sign-off, asking only about gaps that materially change the outcome, audience priority, evidence, format, or feasibility. State explicit assumptions for minor gaps.

## Core Guardrails

1. **Evidence integrity first.** Promise only what sources support; if the evidence contradicts the planned conclusion, revise the conclusion. Keep qualifiers that change a claim's meaning visible *on the slide* with the claim (not buried in notes). Distinguish observed measurements from estimates, proposals, and illustrative/invented examples.
2. **Honest verification.** Report only checks you actually ran, naming the artifact revision and what remains untested. Judge slide layout from rendered output, not source code. If you could not render and inspect slides, label the output an **unverified draft**. Never infer a successful rehearsal from reading a script, or human comprehension from your own reading.
3. **Fit scope to time.** Budget time for reading, inspection, demos, Q&A, and recovery. Fix overruns by cutting scope—never by telling the speaker to talk faster or shrinking text.
4. **Respect scope, format, and voice.** Keep requested templates, editability, and speaker voice intact. A deck provided as source content is not a template unless the user says so. Keep targeted repairs bounded to what was asked and what that edit affects.
5. **Verify before delivering.** Audit every audience-facing title, label, claim, and rendered slide against the editorial rules below before delivery.

## Editorial Rules (Audience-Facing Output)

Apply these rules to all audience-facing copy and slides. An explicit user instruction or required template overrides a style rule, but never overrides accuracy, accessibility, or speaker voice. In user-authored drafts, report violations as findings rather than silently rewriting unless the request covers edits.

Expect these habits in your own first drafts—strip them before delivery.

### Titles
Title each slide with its content in plain words: the finding, the question, or the name of the artifact shown.

| Never | Looks like | Instead |
| --- | --- | --- |
| Tacked-on afterthought | "Onboarding, reimagined"; "Pricing — simplified" | State the claim: "Onboarding now takes two steps" |
| Two-beat contrast | "Same team. Different results."; "Not a tool. A teammate." | Write one specific sentence: "The same team now ships weekly" (re-punctuating does not fix it) |
| Manufactured punch | "The numbers don't lie"; "Enter: automation" | State the fact: "Churn fell from 8% to 5%" |
| Structural label as heading | "The hook"; "The problem"; "Why this matters" | Name the subject: "Approvals take nine days" |

### Labels and Furniture
Label each thing once.

| Never add | Looks like |
| --- | --- |
| Eyebrow or kicker above the title | "OVERVIEW"; "02 · STRATEGY" |
| Subtitle restating the title | "Three regions missed target" + "An overview of regional performance" |
| Running header naming the deck | Deck title repeated on every slide |
| Duplicate labels | Section tag, title, and caption all saying "Results" |
| Announcement badges | "KEY INSIGHT"; "PRO TIP"; "NEW" |
| Decorative UI chrome | Fake window bars, pulsing dots, chips, or toggles around plain content |
| Working cues on slides | "[2 min]"; "TODO"; "pause here" (keep in presenter notes) |

- **Allowed recurring elements:** A small, consistently placed company logo/wordmark; audience-needed status stamps ("Draft", "Preliminary", "Not for distribution"); literal code/UI shown as subject matter.
- **Slide numbers:** If numbered, show the current number alone at bottom right. Add totals or progress ("7 / 20", "Step 2 of 4") only when the audience needs orientation.

### Body Text

| Never | Looks like | Instead |
| --- | --- | --- |
| Spoken script dumped on a live slide | Paragraphs the speaker will read aloud | Move narration to speaker notes; keep full prose only in standalone reading decks |
| Unrelated jobs on one slide | A definition, a chart, and next steps jammed together | One primary audience task per slide |
| Commentary wrapping an example | Setup instructions + fault list + verdict around an example | Show the example cleanly and let it carry the point |
| Filler disclaimers | "It's important to note that..."; "Results may vary" | Cut them; keep load-bearing qualifiers ("proposed", "target", "illustrative") |
| Mannered AI prose | "A tapestry of insights"; "Where vision meets execution" | Write directly; use a metaphor only if it clarifies the mechanism |

### Emphasis and Layout

| Never | Looks like | Instead |
| --- | --- | --- |
| Competing emphasis | Bold + color + oversized type + closing tagline together | Pick one focal point and one visual hierarchy |
| Meaningless decoration | Accent lines, colored words, or icons doing no work | Give each visual mark a clear job (grouping, separating, highlighting a key value) or delete it |
| Forced card grid | Uniform boxes holding non-comparable content | Use matching cards only for parallel, comparable items |

Match density to the task: a comparison may need multiple items visible together; a sequence may need one step at a time. Never invent a density norm from cultural stereotypes.

## Working Document (Optional)

- **Chat-only requests and small repairs** stay in chat—do not create unnecessary files.
- **Saved multi-stage projects:** Reuse the user's working document or create `presentation.md` beside the deck files. Read existing sections first, preserve settled decisions, and add only the sections needed (`Brief`, `Content`, `Outputs`, `Review`). End with a brief continuation note naming remaining work or downstream artifacts affected by a change.
