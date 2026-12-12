---
name: chapter-notes
description: Create or refresh concise, source-backed English Markdown notes for a chapter or completed readings from the Agentic Software Engineering roadmap. Keep ordinary tutoring and individual questions in chat.
---

# Chapter notes

Write in English, even when the discussion is in Polish. Assume general IT knowledge. Briefly explain specialized concepts on first use when they matter to the argument. For example, skip the definition of a cache but explain why prompt caching depends on a shared prefix. Use as much space as the subject needs. There is no word target.

**Editorial test** — Keep a point if it explains a mechanism, changes an engineering decision, exposes a failure mode or resolves a subtle distinction. Cut common IT knowledge, generic advice, filler and repeated conclusions. Preserve qualifications that affect correctness.

## Scope and evidence

- Identify the numbered chapter in `roadmap 3.0.md`. A chapter may span several weeks. For partial coverage, state the scope below the heading, e.g. *Week 1*. Extend the same note as the chapter progresses.
- Review relevant material in `notes/`, the available discussion and the assigned readings. Never attribute a claim to a source you could not inspect. Prefer English or original-language sources and link the relevant section near the claim.
- Synthesize shared mechanisms across readings. Verify supplementary facts. Distinguish documented behavior, independently verified observations and engineering inferences. Turn misconceptions from the discussion into useful counterexamples without recounting the conversation.
- When sources disagree, check whether the difference concerns concepts, implementations or versions. Consult primary sources for the relevant version. Explain any unresolved conflict that affects understanding or an engineering decision.

## Structure

Lead with the most useful technical insight and its consequence. Prioritize durable concepts. Include version-specific behavior only when it has practical consequences. Use descriptive headings, short paragraphs and selective emphasis. Skip formal introductions, quizzes and obligatory recaps.

- **Mechanism** — Show how data, state or control moves. Inspect existing images in `notes/assets/` before using them. Credit and link source illustrations when provenance is confirmed. Use an original Mermaid or ASCII diagram when it explains the mechanism more clearly.
- **Example** — Trace a concrete case through code, labeled pseudocode or a decision table. Show where the design breaks and what changes the outcome. For example, two code review loops can look identical until you identify who chooses the next test.
- **Agent-specific appendix** — End with implementation differences that affect usage. Give the behavior, consequence and documentation link for each. Omit the appendix when there is no meaningful difference.

Adapt headings to the material. Remove any section that merely repeats a diagram or example. The main explanation should stand on its own without the appendix.

## Delivery

Use the exact chapter title without its number for both the Markdown filename and the H1. Preserve spaces, capitalization and punctuation. For example, `## 1. Agentic coding` becomes `notes/Agentic coding.md` with the heading `# Agentic coding`.

Visuals are optional. Apply the editorial test to each one. Include a visual beside the relevant text only when it makes a relationship, process or trade-off clearer than prose alone. Skip it when a short explanation suffices. Use a fenced Mermaid diagram for flow, a Markdown table for comparisons or an illustration for spatial relationships. Store image files in `notes/assets/` and embed them with relative paths and descriptive alt text, e.g. `![Agent loop showing tool calls and observations](assets/loop.png)`.

When updating a note, integrate findings into the relevant sections. Reorganize as needed, merge duplicates and replace outdated explanations. Preserve the user's annotations, images and links. Avoid chronological recaps.

For preview-only requests, respond in chat. Check local links. Return a link to the note and flag any material gaps in source coverage.
