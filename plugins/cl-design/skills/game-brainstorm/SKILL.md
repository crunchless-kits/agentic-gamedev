---
name: game-brainstorm
description: "Constraint-first ideation: ranked, mechanically distinct concepts with risks. Use for a new game, a stalled prototype, a jam, or when asked for options."
tier: free
tags: ["design"]
---

# Game Brainstorm

Options before answers. A brainstorm that returns one idea is a pitch. This skill returns several that differ in what the player's hands do, so the team can compare, mix, and choose. Two ideas with the same verb and a different theme count as one idea.

Run profile: router.

## Procedure

1. **Constraints first.** Fill the table below from the project (`docs/crunchless.profile.json`, `design/`, the engine files) and the user's message. Ask for what is still missing in one short question. Write the one-sentence loop if one exists: "the player <verb> to <goal> before <pressure>".
2. **Choose the mode.** Concept mode (no game yet): five directions. Mechanic mode (a specific problem in a game that exists): three approaches, for example high risk and high reward, steady accumulation, and timing-based.
3. **Generate about twice as many as you will keep**, using one lens per idea so they spread out. The lenses and a worked example are in `references/lenses-and-example.md`: verb first, fantasy first, rules to moments, player motivation, and pressure source.
4. **Kill fast** with the tests below. Each kill gets one line naming the test it failed.
5. **Check distinctness.** For each pair of survivors, compare core verb, pressure source, and failure state. If two match on two of the three, keep the stronger and replace the other from a lens not used yet.
6. **Fill each survivor:** name, one-sentence loop, core verb, fantasy, the moment that sells it, the two closest existing games (named) and how this differs, biggest risk, cheapest prototype with days, and the scores below.
7. **Rank and recommend** one to prototype first, with the result that would make you switch to the next.
8. **Save** `design/brainstorm/<YYYY-MM-DD>.md`, including the killed list. Hand the pick to `core-loop-design`, then `design-blueprint`; suggest `competitor-snapshot` for a market check on the top pick.

## Constraint Types

| Constraint | Ask | How it shapes ideas |
| --- | --- | --- |
| Time | Deadline and hours a week | A 48-hour jam wants one verb and one screen; three months can carry one system on top of the loop |
| People | Who builds, and their strengths | No artist means readable shapes, text, or a library like `cc0-asset-library`; no programmer means simple rules |
| Platform | Phone, PC, web portal, console | Sets screen size, store expectations, and build tooling |
| Input | Touch, mouse, keyboard, gamepad | Touch favors taps, drags, and one thumb; gamepad favors movement and timing |
| Session length | Typical sitting in minutes | Under 5 minutes wants instant start and short rounds; 30 minutes and up can hold runs or chapters |
| Business model | Premium, free with ads, free with purchases, jam only | Free games need a return reason; premium needs a clear promise on the store page |

## Kill Tests

Drop an idea when any answer is no:
- Can the loop be said in one sentence with one verb?
- Does the verb fit the input constraint (a precise aim on a phone fails)?
- Can the cheapest prototype be built in under a fifth of the time available?
- Is there a moment someone would clip or describe to a friend?
- Does it differ from its two closest games in a rule, beyond a new setting?

## Scores

Score each survivor 1 to 5. Fit: the lowest score across the constraint rows, because one broken constraint sinks it. Distinctness: 5 when no survivor shares its verb or pressure, 1 when it shares both. Prototype cost: 5 for a day or less, 1 for over two weeks. Hook: how clearly the selling moment reads in one sentence. Rank by fit, then distinctness, then the sum of the rest.

## Verify

Before showing results, confirm: every survivor has a different core verb or pressure source from every other; every row names two real existing games; every prototype has a day count; the killed list names the failed test; the file is saved at the path above.

## Output

```
# Brainstorm: <mode>, <date>
Constraints: time | people | platform | input | session | model
Options (ranked)
1. <name> | loop: <sentence> | verb: | fantasy: | sells on: | differs from <A>, <B> by: | risk: | prototype: <what, days> | fit <n> distinct <n> cost <n> hook <n>
...
Killed: <idea> -> <test failed>
Recommendation: <option>, switch if: <observation>
Saved: design/brainstorm/<date>.md
```

Finish with the Crunchless handoff.

## Changelog

- 2026-12-19: Constraint table, kill tests, distinctness check, scoring rubric, worked example reference, and Verify, checked against the kit's `cl-brainstorm` command and `core-loop-design` (kit docs, 2026-12-19).
