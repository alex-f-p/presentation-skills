# Develop Argument, Evidence, and Storyboard

Build the argument, outline, or storyboard at the depth requested—checking logic as plain text before layout can flatter weak reasoning.

## Workflow

1. **Choose structure by job.** Do not force a story arc where another structure serves the audience better:
   - **Decision:** Recommendation and alternatives upfront, followed by tradeoffs and criteria.
   - **Mechanism:** Prerequisites first, then a worked case.
   - **Critique:** Explicit assumptions and competing approaches before verdicts.
   - **Narrative / talk:** Tension, evidence, and resolution when building understanding over time.
2. **Order by audience questions.** Open with why this matters and minimal context to begin—include bios or agendas only if the audience needs them. Every transition should answer why the next point follows. Close by delivering the brief's outcome.
3. **Break into scenes.** One scene = one audience task. A scene may span multiple slides or reveal states, and a comparison may require several objects visible together. Keep visual needs structural (e.g., "system map beside detail view"); leave styling and positioning to slide design.
4. **Match depth to the ask.**
   - **Outline:** Ordered section purposes and key takeaways.
   - **Storyboard:** Expand scenes using the table below.
5. **Audit plain-text logic and timing.** Recompute numbers, verify quotations, define unfamiliar terms before using them, and estimate time for reading, interaction, demos, and recovery. Label timings as estimates until rehearsed.

## Storyboard Scene Fields

Include only fields relevant to the request:

| Field | Contents |
| --- | --- |
| Audience task | What the audience does here (compare, trace, decide, apply). |
| Takeaway / question | Core point in one plain sentence. |
| Evidence | Source location, values, units, and qualifiers. |
| Visible | What appears on screen. |
| Spoken | What the speaker adds without reading the slide verbatim. |
| Reference | Deeper data, methods, or code deferred to supporting material. |
| Transition | Why the next scene follows. |
| Check | A question confirming whether the audience grasped the point. |

## Channel Allocation

| Channel | Carries |
| --- | --- |
| Live slides | Inspectable evidence, relationships, exact labels/quotes, orientation. |
| Speech & presenter notes | Reasoning, interpretation, guided walkthroughs, transitions, visual descriptions. |
| Reference / handout | Full procedures, methods, definitions, derivations, source citations. |
| Reading deck | The rationale and navigation an absent speaker would have supplied. |

- Live slide text earns its space as a label, recurring term, caption, or crisp takeaway—move extended prose to notes or reference material.
- One live deck plus a clear companion reference is enough; do not create a duplicate deck unless requested.
- Test reading decks with zero narration, and confirm recipients can access speaker notes if the explanation lives there.

## Evidence and Scope Traps

For every material claim, track: **source location**, **values + units**, **denominator/baseline/period**, **comparison conditions**, and **uncertainty**. Label whether each item is a measurement, observation, proposal, opinion, or illustrative example. Verify quotations word-for-word and mark paraphrases. Keep qualifiers that change meaning *on screen* with the claim; report source conflicts honestly. When citing research, read the primary source and preserve its limits.

Check explicitly for these recurring math and logic traps:

- **Step gain ≠ whole-process gain.** Example: if drafting drops from 30 to 12 min while approval stays at 60 min, total time drops from 90 to 72 min—a **60% drafting reduction**, a **20% total reduction**, and *"60% faster"* is a third claim about rate. Show both stages and totals together when a component gain could mislead.
- **Unit confusion:** Percent change, percentage points, rate, and elapsed time are distinct quantities.
- **Uncontrolled before/after** does not establish causation.
- **One case** does not prove a typical outcome.
- **Missing data** is not zero.
- **Unbalanced alternatives:** Compare options on common criteria; incomplete evidence supports only a conditional recommendation.

## Technical Explanations and Demos

- **Prerequisites first:** Introduce unfamiliar terms, axes, marks, or notation before asking the audience to interpret them. Give specialists quick orientation and newcomers a schematic or worked case.
- **Mechanisms:** Identify each component and label what arrows mean (data flow, control, dependency, or time). Show how zoomed-in details map back to the whole system.
- **Code & equations:** Show only the lines or terms needed for the inference, with definitions and assumptions intact. Link full runnable code or derivations separately.
- **Live demos:**
  1. Define input, action, expected result, and takeaway.
  2. Explain decisions—do not tour UI menus.
  3. Pre-check auth, data, state, and network dependencies.
  4. Prepare a captured fallback for anything that can fail live, and state plainly when showing prepared output.
  5. Keep recovery cues in presenter notes, not on slides.
  6. Budget load/recovery time; cut demo scope if tight.

*Sanity test:* Can a newcomer trace a fresh case, and can a specialist inspect the underlying assumptions?
