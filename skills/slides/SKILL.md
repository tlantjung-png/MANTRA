---
name: slides
description: Build a coherent presentation with one message per slide, speaker notes, consistent visual hierarchy, and a final audience-oriented inspection.
version: 1.0.0
user-invocable: true
---

# Slides

## Use When

Use for presentations, proposals, pitches, teaching decks, or speaker-note deliverables.

## Procedure

1. Clarify audience, purpose, length, decision, and native terminology.
2. Outline one message per slide with a clear story arc.
3. Build consistent layouts, visual hierarchy, charts, and speaker notes.
4. Check overflow, readability, alignment, and transitions.
5. Inspect the deck as an audience member and revise weak or overloaded slides.

## Output Modes

Two output modes are supported; use the one the operator asks for.

- Presentation output (default): a deck of slides with speaker notes.
- Standalone document output (optional): a single self-contained markup file
  (for example, one portable document with embedded styling and no external
  assets or network dependencies) presenting the same slide-by-slide content.
  Use this when the operator wants one portable file rather than a deck.

The same one-message-per-slide rule applies in both modes. The document mode
splits content into the same slide-sized sections, in the same order, with the
same story arc; do not dump all content into one continuous section. Keep any
speaker notes attached to their corresponding section when notes were requested.

## Verification

Reopen the artifact and confirm slide count, notes, shapes, text, layout, and absence of clipping. For document output, also confirm section count, one message per section, and no clipping or overflow within each section.

## Boundaries

Do not create a raw data dump, hide essential context in notes, or invent metrics and claims.
