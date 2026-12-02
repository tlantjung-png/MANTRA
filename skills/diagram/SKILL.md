---
name: diagram
description: Produce a truthful self-contained architecture or data-flow diagram after reading the actual system and its ownership boundaries.
version: 1.0.0
user-invocable: true
---

# Diagram

## Use When

Use for architecture, component, dependency, lifecycle, or data-flow visualization.

## Procedure

1. Read the actual modules, inputs, outputs, state, and ownership boundaries.
2. When the goal is to understand a whole repository, use the real primitives - search_code for symbol and definition lookups, list_dir for structure, read_file for entry points - to choose what to read first.
3. Decide the audience and one visual story.
4. Map only verified components and relationships.
5. Produce an offline self-contained artifact with clear direction and labels.
6. Render or inspect the result and correct overlap, clipping, and misleading arrows.

## Diagram Types and Selection

Pick the smallest type that answers the reader's question; do not combine types without a reason.

| Type | Use when | Shows |
|---|---|---|
| Flow | A value or request moves through steps | Nodes are steps, edges are movement or order |
| Sequence | Order matters and participants exchange messages over time | Participants as columns, messages as time-ordered arrows |
| Architecture | Boundaries, ownership, and dependencies matter | Components grouped by owner, edges are allowed dependencies |
| Data model | Entities and their relationships or cardinality matter | Entities, attributes, relationships |
| Timeline | Events are ordered by time or duration | A time axis with milestones |
| Decision tree | A choice has branching conditions and outcomes | Branch nodes are conditions, leaves are outcomes |

Selection rules:

- "What happens next?" -> flow.
- "Who calls whom, and in what order?" -> sequence.
- "What owns what, and what may depend on what?" -> architecture.
- "What data exists, and how is it related?" -> data model.
- "When did or will this happen?" -> timeline.
- "Which branch applies?" -> decision tree.
- Never pick a type because it is familiar; match it to the question actually asked.

## Truthfulness Check

Before delivering, re-read the source and verify that every node exists, every edge is a real relationship, the direction matches actual control or data flow, and labels match the names used in the system. If a relationship cannot be confirmed, omit it or mark it explicitly as unverified rather than drawing it as fact. A proposal must never be drawn as current state.

## Verification

Confirm that every node and edge exists in the source, labels are legible, ownership is clear, and the artifact works without external dependencies.

## Boundaries

Do not invent services, data stores, or ownership. A diagram is documentation of the system, not a proposal disguised as current architecture.
