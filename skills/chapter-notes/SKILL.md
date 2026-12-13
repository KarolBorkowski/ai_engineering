---
name: chapter-notes
description: Create or refresh concise, source-backed English Markdown study notes for a completed roadmap chapter or week. Keep ordinary tutoring and individual questions in chat.
---

# Chapter notes

Write a self-contained English technical reference for a reader with general IT knowledge. Before drafting, read the [Week 1 note](../../notes/Agentic%20coding.md) at `notes/Agentic coding.md` in the project root. Use its hierarchy, density and diagrams as a style benchmark. Derive coverage, examples and structure from the current material. Edit the reference note only when it is itself the requested target.

## Select and rank

Locate the scope in `roadmap 3.0.md`. Inspect the assigned readings, relevant notes and available discussion. Include material actually studied beyond the weekly outline. For each essential reading, identify its main concepts, named variants and relationships. Merge overlaps across sources.

| Rank | Treatment |
|---|---|
| Foundations | Give each core abstraction or family a prominent heading. Establish purpose, normal operation and when to choose it. |
| Supporting mechanisms | Group under the concept they enable. Explain the effect on a decision. |
| Implementation details | Keep consequential exceptions close to the claim. Compare agent-specific behavior on shared dimensions in a final appendix when useful. |

Importance determines space. Discussion length, source length and the roadmap’s running example carry no extra weight. Keep exercises and diagnostic procedures in the roadmap.

## Compose

- Use compact definitions and informative headings. Give related patterns comparable treatment. When control flow distinguishes them, show each flow in consistent miniature diagrams. Use labeled pseudocode for loops whose execution order matters. Skip visuals that add no information.
- Use examples only to clarify a distinction. Give the mechanism more space than its example. Explain limitations after normal behavior. Compress prose before sacrificing concepts. No word quota.
- Verify supplementary facts. Distinguish documented behavior from inference. Check primary sources for differences in terminology, implementation and version. Flag consequential unresolved disagreements. Never attribute claims to uninspected sources.
- Keep reading links out of the note. For borrowed illustrations verify provenance and credit as required. Inspect assets, use descriptive alt text and relative paths under `notes/assets/`.

## Deliver

Use the chapter title without its number for both H1 and `notes/<Chapter title>.md`. For partial coverage, show the week below the title. Integrate updates by concept, removing duplication and preserving user annotations and assets. For preview requests use chat only.

Review twice before saving:
1. **Coverage** — Match each essential concept and variant to a passage that explains it. Restore missing links between concepts.
2. **Proportion** — Scan headings alone. Promote buried foundations. Trim repeated explanations, anecdotes and troubleshooting that overshadow them. Verify local assets.

Return the note link and disclose material gaps in source coverage.
