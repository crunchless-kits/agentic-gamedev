# Brainstorm Lenses and a Worked Example

**Role: REFERENCE.** Generation lenses for `game-brainstorm` and one worked concept-mode run that shows the kill tests, the distinctness check, and the scores in use. Verified 2026-12-19 against the kit's own `game-brainstorm` and `core-loop-design` skills; no outside numbers.

## Lenses

Use a different lens for each idea, so the set spreads out before any scoring.

| Lens | Start from | Prompt to yourself |
| --- | --- | --- |
| Verb first | What the hands do every few seconds | Pick a verb (stack, steer, aim, swap, hold, trace) and ask what goal and pressure make it interesting |
| Fantasy first | What the player gets to be | A street cook, a lighthouse keeper, a heist planner: what would that person do over and over? |
| Rules to moments | A single rule | "Every shot pushes you back." What moments does that rule create, and how do they feel? |
| Player motivation | Why they come back | Mastery, choice, connection, or discovery: build the loop that feeds one of them hardest |
| Pressure source | What pushes against the player | Time, scarce resources, risk of loss, or hidden information: pick one and design around it |
| Swap one part | A familiar genre | Keep a known base and change exactly one rule; name the rule |

Ideas from the same lens often share a verb. Generate from at least three lenses in concept mode.

## Worked Example (Concept Mode)

Constraints: 2 weeks, one programmer and no artist, web portal, mouse and touch, 3-minute sessions, free with ads.

Generated (ten), killed (five):
- "Open-world fishing RPG": fails the prototype-cost test (far over a fifth of two weeks).
- "Twin-stick arena shooter": fails the input test (two sticks on touch).
- "Match-3 with a pirate theme": fails the rule test (only the setting differs from its closest games).
- "Narrative mystery with clues": fails the clip test for a 3-minute ad-funded session (no moment to share in one round).
- "Tower stacker with wind": merged into "Crate Tower" after the distinctness check (same verb, same pressure).

Survivors after the distinctness check, ranked by fit, then distinctness, then the sum of the rest:

| Name | Verb | Pressure | Failure state | Fit | Distinct | Cost | Hook |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Crate Tower | Drop | Wobble physics | Tower falls | 5 | 5 | 5 | 4 |
| Ink Lines | Trace | Ink runs out | Ball misses the cup | 4 | 5 | 4 | 4 |
| Night Market | Swap | Customer patience timer | Customer leaves | 4 | 4 | 3 | 5 |
| Lantern Run | Hold to glide | Fuel | Fall in the dark | 4 | 4 | 4 | 3 |
| Echo Maze | Ping | Hidden information | Bump into a monster | 3 | 5 | 3 | 4 |

Each verb and pressure differs from every other row, so no pair matches on two of the three.

Recommendation: Crate Tower. Switch to Night Market if testers stop before the third round of Crate Tower in a 10-person test.

## Changelog

- 2026-12-19: First version: lenses table and a worked example.
