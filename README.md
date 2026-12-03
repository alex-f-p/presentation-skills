# Presentation Skills

Two portable [Agent Skills](https://agentskills.io/) for creating, designing, and reviewing presentations across any compatible agent harness:

| Skill | Purpose |
| --- | --- |
| [presentation](skills/presentation/SKILL.md) | Brief, structure, storyboard, design/render slides, review decks, and evaluate rehearsals—loading only the stage reference needed for the task. |
| [grill-presentation](skills/grill-presentation/SKILL.md) | Optional, explicitly requested interview companion that stress-tests consequential choices (audience, outcome, evidence, scope) before building. |

Enter at whatever stage matches the work. There is no forced sequence: an existing deck can go straight to review or targeted repair, a brief request stops at the brief, and end-to-end requests move through the needed stages smoothly.

## Installation

Skills follow the open `agentskills.io` layout under `skills/` and use only standard frontmatter fields (`name`, `description`, `license`) for cross-harness compatibility (Claude Code, Codex, Antigravity, Cursor, GitHub Copilot, Gemini CLI, OpenCode, and others).

**Using the Skills CLI:**

```bash
npx skills add alex-f-p/presentation-skills
```

**Manual installation:**

Copy either or both complete folders (`skills/presentation/` and/or `skills/grill-presentation/`, including their `references/` and license files) into your harness's skills directory (for example `.agents/skills/` or `.claude/skills/`). Each skill is self-contained and works independently.

Optional `agents/openai.yaml` sidecars are included for Codex UI metadata and invocation policy; other harnesses safely ignore them.

## Usage

- **Normal presentation work:** Ask for the task you need (brief, outline, storyboard, speaker notes, slide design, reading export, deck critique, or rehearsal review) and include audience, goal, format, or source material when known.
- **Explicit grilling interview:** Invoke `grill-presentation` directly (e.g., `/grill-presentation`, `$grill-presentation`, or explicitly asking to be grilled/interviewed on a presentation plan). It is designed never to auto-trigger on normal presentation requests.

### Optional Working Document

Chat-only requests and small repairs stay in chat. For saved multi-stage projects, keep a single `presentation.md` beside the deck files and include only the sections needed (`Brief`, `Content`, `Outputs`, `Review`), updating settled decisions in place:

```text
presentation-project/
  presentation.md
  [editable deck and exports]
  sources/                  # only when local reference files are needed
```

### Capabilities and Verification

These skills provide communication, editorial, and review workflows using whatever authoring, rendering, and inspection tools exist in your harness. Slide layouts must be judged from rendered output; if rendering tools are unavailable, outputs are explicitly labeled as unverified drafts.

The grilling method is adapted from Matt Pocock's skills, with [attribution](skills/grill-presentation/ATTRIBUTION.md) and his [MIT notice](skills/grill-presentation/LICENSE) preserved inside that package.

Maintainers testing changes to the skills can use [EVALUATION.md](EVALUATION.md).

## License

MIT — see [LICENSE](LICENSE) and the per-skill license notices inside each skill folder.

---

Shared by [Signal Eight](https://www.signaleight.ai/).
