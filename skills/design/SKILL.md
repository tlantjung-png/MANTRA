---
name: design
description: Design accessible responsive web interfaces with distinct visual directions, a coherent system, and checked interaction states rather than generic layouts.
version: 1.0.0
user-invocable: true
---

# Design

## Use When

Use for websites, dashboards, landing pages, interface redesigns, or frontend visual direction.

## Procedure

1. Read the existing stack, design system, content, brand, and user goals.
2. Present distinct visual directions before committing to one.
3. Define typography, color, spacing, shape, interaction, and responsive tokens.
4. Build the selected direction within the existing architecture.
5. Check desktop and mobile layouts, contrast, semantics, keyboard access, focus, reduced motion, loading, empty, error, and success states.

## Not-Generic Checklist

A result counts as "not generic" only when each item can be pointed to in the artifact. Treat these as pass/fail checks, not aspirations.

- [ ] Hierarchy: one clear primary action or focal point per view; heading levels are ordered and not skipped; there is an obvious first, second, and third stop. Verify by naming the focal point and the next two elements.
- [ ] Spacing rhythm: spacing uses a small fixed scale, with consistent gaps between sibling groups and larger gaps between sections. Verify by listing the scale and one measurement that follows it.
- [ ] Purposeful color: every color has a stated job (state, category, emphasis, or action); color is not the only carrier of meaning; accents are sparse. Verify by listing each color and its job.
- [ ] Real content: headings, labels, and body text describe the actual subject; no placeholder text, filler, or invented metrics remain. Verify by reading every visible string.
- [ ] Distinct states: default, hover/focus, active/selected, disabled, loading, empty, error, and success are visually and textually distinct. Verify by exercising each state and naming what changes.
- [ ] Accessible contrast: text and meaningful icons meet the applicable contrast threshold against their background in every state; focus is visible; keyboard access and reduced-motion behavior are intact. Verify with a contrast check and a keyboard-only pass.

Do not treat a static screenshot as evidence for the states row; exercise the interactions.

## Verification

Report the selected direction, token decisions, changed files, responsive checks, and accessibility checks. Confirm each not-generic checklist item with a specific observation, and report interaction-state checks actually performed rather than screens captured.

## Boundaries

Preserve an existing design system when one exists. Do not invent a stack or brand, copy a reference wholesale, or accept inaccessible defaults.
