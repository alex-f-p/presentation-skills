# Design and Render Slides

Turn a brief, storyboard, or existing deck into usable, visually verified slides. If the user only wants design advice or copy edits, deliver that and stop.

## Workflow

1. **Fix content before styling.** Resolve unsupported claims, scope errors, or missing prerequisites before touching layout.
2. **Check tool defaults first.** Inspect the authoring tool's default theme, master slides, footers, and player chrome against the brief and editorial rules before accepting them.
3. **Prototype uncertain designs early.** If the visual direction is unproven, build, render, and inspect **one** representative content slide before generating the full deck. Fix structural flaws first. Compare alternatives only to resolve a real doubt.
4. **Build in the requested format.** Preserve requested editability, templates, and slide counts. Never silently swap formats (a PDF, HTML file, or flattened image does not satisfy a request for editable native slides). If a needed capability is unavailable, state the limit and propose a clearly labeled alternative.
5. **Render and inspect visually.** Render all created or modified slides, reveal states, and requested exports. Inspect rendered images at realistic viewing scale (and small remote-window size when relevant).
6. **Audit and iterate.** Check every changed slide against the inline Editorial Rules in `SKILL.md` and the accessibility checklist below. Repair, re-render, and recheck until clean.
7. **Test standalone variants.** Read any reading deck with no narration and confirm recipients can open notes if explanation depends on them.

## Choosing Visual Representations

Pick the form that matches the audience's task (compare, look up, trace, locate, or read):

| Form | Preserve and verify |
| --- | --- |
| Chart | Relevant comparison, units, denominator, baseline, uncertainty, source. Common scales across compared panels. Show missing data as gaps, never zero. Prefer aligned positions/lengths for magnitude comparisons. |
| Table | Exact values or common criteria. Align numbers and units; mark missing data, estimates, and targets. Keep it a table when exact lookup is the point. |
| Diagram | Relationship structure and explicit arrow semantics (flow, dependency, control, time). Tie zoom-ins to the system overview with labels or connectors—not color alone. |
| Screenshot | Target control/result plus enough surrounding UI to orient the viewer, and any state affecting output. Never fabricate or alter UI evidence. |
| Quotation | Exact wording, attribution, and meaning-changing qualifiers. Mark paraphrases. Leave reading time. |
| Code / equation | Only the lines or terms needed for the inference, plus definitions and assumptions. Provide full runnable files separately. |
| Image | Clarify whether documentary evidence, illustration, or generated. One pictured case does not establish typicality. |
| Text | Questions, definitions, exact language, or short reasoning when a graphic adds nothing. |

- Keep compared alternatives on screen together.
- When a component improvement could be misread as a whole-system gain, display the total alongside it.
- Before deleting detail to fit space, ask what becomes less accurate without it. Reorganize first; if essential content stays unreadable, change scale, split into a sequence, or move detail to supporting material.

## Titles, Layout, and Reveals

- **Slide titles by content:** Finding → evidence-backed takeaway (same scope/uncertainty rules as body claims); Open question → the question; Artifact (diagram/screenshot) → precise label.
- **Legibility over aesthetics:** Never shrink essential labels or strokes just to create whitespace. Check rendered readability rather than trusting font-size heuristics.
- **Dual-encode color:** Whenever color conveys meaning, pair it with a label, shape, pattern, or position. Keep terms, units, color meanings, type roles, and notation consistent across the deck.
- **Reveals & motion:** Use plain cuts by default; reserve animation for showing trajectory, timing, change, or mechanism operation at a followable pace. Maintain a stable anchor across steps, and keep or restore comparison items. In static/PDF exports, ensure every page is a complete, coherent state—no half-built slides or overlapping transitions.
- **Player controls:** If a viewer/player overlays conflicting controls or chrome, switch presentation mode or export cleanly, and note any remaining limit.

## Accessibility and Production Hygiene

- **Keep files clean:** Place sources and deliverables in the project folder; keep temporary conversion files separate. Check permissions before uploading source material to any external service. Use original high-fidelity assets where detail matters.
- **Rendered accessibility checks:**
  - Meaning survives without color; sufficient contrast and stroke weight; crisp glyphs and correct reading direction.
  - Nothing essential sits in caption-overlay or player-chrome zones.
  - Proper reading order, alt text, meaningful link text, synchronized video captions (not replaced by transcripts), audio transcripts, and verbal visual descriptions.
  - For formal conformance audits, verify against current WCAG and WAI presentation criteria.

## Practical Rendering and Visual Inspection

Use whatever local rendering tools exist in the environment so slides are visually inspected before delivery:

| Format | Typical local render pipeline |
| --- | --- |
| `.pptx` / `.odp` | Convert to PDF via `soffice --headless --convert-to pdf <deck>`, then rasterize slides to PNG via `pdftoppm -png -r 150 <deck.pdf> /tmp/slide` (or `mutool` / `gs`). |
| HTML / Reveal.js / Marp | Build/serve locally and capture slide screenshots via Playwright, Puppeteer, or headless Chromium at 1280×720 (and a smaller remote viewport if applicable). For Marp CLI: `marp --images png <deck.md>`. |
| `.pdf` | Rasterize pages with `pdftoppm -png -r 150 <file.pdf> /tmp/page` and inspect rendered images. |
| Hosted (Google Slides, Figma, Keynote) | Export PDF/images via the available connector/tool or ask the user to export/share renders if local export is unavailable. |

**Inspection pass:**
1. Scan slide thumbnails/overview for sequence and pacing flow.
2. Inspect each new or edited slide image for text overlap, clipping, awkward line wraps, font substitution, missing assets, and unreadable small labels.
3. Open requested exports (PDF, reading version, notes) to verify values, qualifiers, links, media, and reveal states survived export.
4. After edits, re-render and re-inspect affected slides and exports.

If rendering tools fail after reasonable troubleshooting or are unavailable in the harness, state the blocker clearly, mark the deliverable as an **unverified draft**, and list the exact checks still required.
