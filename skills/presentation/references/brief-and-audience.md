# Brief and Audience

Produce a concise brief establishing what this audience should understand, decide, or do—and under what real-world constraints.

## Workflow

1. **Preserve settled choices.** Read supplied notes, invites, or existing decks first. Ask only about gaps that change the outcome, audience priority, evidence, format, or feasibility. State explicit assumptions for smaller gaps.
2. **Turn topics into outcomes.** "Introduce the architecture" is a topic; "the team can trace a failed request" or "engineering leads approve the migration" is an outcome. Attach an observable sign of success.
3. **Fit the outcome to the time.** Account for reading, inspecting visuals, discussion, demos, and recovery. If the scope does not fit, narrow the outcome.
4. **Validate evidence before committing.** Check what the supplied sources can support before promising a conclusion. Separate measurements, proposals, and illustrative examples.
5. **Check boundaries.** Confirm another reader could tell what counts as success and what is explicitly out of scope. If audience, outcome, or use changes mid-project, update dependent sections and flag affected downstream work.

## Audience Analysis

Evaluate **subject knowledge**, **graphical literacy**, and **language fluency** independently. Infer them from supplied context and invitations—never from job titles or nationality. State assumptions explicitly.

| Situation | Planning consequence |
| --- | --- |
| Decision-maker + advisers | Name who decides and what advisers need to verify or contribute. |
| Mixed expertise | Establish minimal shared prerequisites; keep verification detail accessible without bogging down the flow. |
| Familiar domain, unfamiliar metric/format | Explain the metric or visual convention directly; skip general domain background. |
| Critique or review requested | Surface assumptions, methods, alternatives, and open questions early. |
| Conflicting audience priorities | Declare which group governs scope, or flag the unresolved conflict. |

## Delivery Mode and Access

Record only conditions that actually shape the deck or talk.

| Delivery mode | Plan for |
| --- | --- |
| Live room | Time to read, compare visuals, and ask questions; viewing distance. |
| Discussion meeting | Jumping back to evidence out of order; clear slide titles/numbers for navigation. |
| Remote / video call | Small viewport scaling; safe margins where live captions or UI controls overlay the slide. |
| Recorded video | Accurate, synchronized captions for meaningful audio, plus spoken descriptions of essential visuals. A transcript is a reading alternative and does not replace captions. |
| Recorded audio | A complete transcript. |
| Independent reading | Self-contained rationale and navigation (annotated slides, readable notes, or companion doc). Confirm recipients can open notes if relying on them. |

**Default accessibility baseline** (apply even when no accommodations are requested): readable essential detail, defined jargon, verbal descriptions of key visuals, processing pauses, verified scripts/reading direction for the audience's language, and persistent labels/stable examples so distracted viewers can rejoin.

## Brief Structure

Return the brief in whatever format fits the ask—a short paragraph can suffice in chat. For saved projects (`presentation.md`), include only the subsections that apply:

```markdown
## Brief

- **Audience:** Who attends, baseline familiarity, primary concerns, and governing priority if mixed.
- **Outcome & success check:** What they should understand, decide, or do, and how you would tell.
- **Use & constraints:** Format, duration (including Q&A/demos), delivery mode, viewing/access needs, branding/template, and voice.
- **Scope & evidence:** What stays in, what is excluded, and source status (measured vs. proposed vs. illustrative).
- **Assumptions & open questions:** Key assumptions taken and unresolved gaps that block later stages.
- **Continuation:** Remaining work within the request (or next logical step).
```
