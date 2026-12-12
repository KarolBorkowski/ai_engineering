---
name: chapter-notes
description: Create or refresh concise, source-backed English Markdown notes for a chapter or completed readings from the Agentic Software Engineering roadmap. Keep ordinary tutoring and individual questions in chat.
---

# Chapter notes

Organize knowledge for later recall. Explain only as much as needed to reconstruct the mechanism, recognize a distinction or apply a concept. Write in English even when the discussion is in Polish. Assume general IT knowledge.

**Coverage takes priority over brevity.** Compress explanations, examples and repetition before cutting concepts. Never drop an important topic to meet a length target. There is no word quota.

## Map the material before writing

- Locate the numbered chapter in `roadmap 3.0.md`. A chapter may span weeks. For partial coverage, state the scope below the heading and include all material actually studied, even when it goes beyond the weekly outline.
- Inspect assigned readings, relevant notes and available discussion. Make a working inventory of essential terms, mechanisms, named patterns and variants, relationships, trade-offs and failure modes. Include distinctions clarified during tutoring. Use the inventory for quality control, not as a second outline in the note.
- Prefer English or original-language sources. Verify supplemental claims. Never attribute a claim to an uninspected source. Distinguish documented behavior, observed results and engineering inference.
- Resolve discrepancies against primary sources for the relevant version. Distinguish conceptual, implementation and version differences. Flag material unresolved conflicts.
- Make the note self-contained. Keep reading links in the roadmap. By default omit inline citations, reading lists and bibliographies from the note. Retain required attribution for borrowed figures and explicit user annotations.

## Organize for retrieval

- Group related concepts by how they fit together. Lead with the organizing distinction. Give each major concept a visible name and a concise meaning. Use recognizable headings, short paragraphs and bold terms so a reader can locate a concept without reading the whole note.
- Use parallel phrasing for related terms. Compare alternatives along the same axes. Keep consequential caveats beside the claim they qualify. Distinguish a pattern from a variant and an implementation from a general principle.
- Add a short example where it clarifies a mechanism or exposes a failure. Keep the example subordinate to the concept. Avoid textbook introductions, quizzes, chronological recaps, generic advice and repeated conclusions.
- Visuals are optional. Use a table for meaningful comparisons, Mermaid for flows or a small code block for an executable idea. Label pseudocode. Skip visuals that duplicate nearby prose. Inspect images before use, verify provenance and credit borrowed illustrations. Store files in `notes/assets/` with relative paths and descriptive alt text.
- End with an agent-specific appendix when implementation differences affect usage. Compare tools on shared dimensions. Keep volatile details out of the general explanation.

## Update and verify

Use the chapter title without its number for the filename and H1. Preserve spaces, capitalization and punctuation. Example: `## 1. Agentic coding` becomes `notes/Agentic coding.md` with `# Agentic coding`.

Integrate findings into the relevant sections of the same note. Replace stale explanations, merge duplicates and preserve user annotations and useful assets. For preview requests, respond in chat only.

Before delivery, match every important item in the inventory to a specific passage. Restore missing concepts and relationships. A bare name or external link is insufficient. Verify that the reader can find each concept quickly and understand it without the readings. Check local assets. Return a link to the note and disclose any material source gaps.
