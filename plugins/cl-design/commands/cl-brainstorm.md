---
description: "Constraint-first brainstorm returning ranked, mechanically distinct options. Use for a new game idea, a jam, or a stalled prototype."
model: sonnet
effort: high
argument-hint: [constraints or the problem to solve]
tier: free
tags: ["design", "gameplay"]
---

Run the `cl-design:game-brainstorm` skill and save ranked, mechanically distinct options to `design/brainstorm/<YYYY-MM-DD>.md`. Input: $ARGUMENTS (when empty, ask for platform, audience, session length, and whether a game exists yet, in one short question).

Fan-out: comparable-title lookups by one `cl-scout` if references are needed.

1. Follow the skill's procedure: it fills the constraints, picks concept or mechanic mode, and ranks the options with a pick and a switch condition.
2. End with the Crunchless handoff and the next command: `/cl-gdd <system>` for the pick's core system, once `core-loop-design` and `design-blueprint` have run.
