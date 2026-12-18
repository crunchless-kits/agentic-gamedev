---
name: genre-blueprints
description: "Starting blueprints per genre (platformer, roguelike, RPG, tower defense, idle, and more). Use when starting a genre game or when an expected system is missing."
tier: free
tags: ["gameplay", "design"]
---

# Genre Blueprints

A genre is a set of expectations. The blueprint lists the systems players assume, the loop shape, the numbers that decide feel, and the mistakes that sink first attempts, then routes to the kit skills that build each piece. It works on an idea with no code yet and on a prototype that feels like something is missing.

Run profile: router.

## Genres Covered

Platformer, roguelike or roguelite, RPG, tower defense, card game, puzzle, visual novel, idle or simulator, shooter, survival crafting, survivors-like, metroidvania, and farming and life sim. Each page in `references/genres.md` names the loop, the first-minute beats, the three systems the genre lives or dies on, the scope trap, the other expected systems, numbers, failure points, and the skills to run.

## Procedure

1. **Pick the genre**, or the closest two for a hybrid, and read its page in `references/genres.md`. For a hybrid, take the loop from the genre the player spends most seconds in, and the "lives or dies on" systems from both. When no page fits, say so and use the closest, naming what differs.
2. **Read the project.** Look in `design/`, `docs/crunchless.profile.json`, and the code for each expected system. Check: every expected system is marked present (with a path), missing, or dropped on purpose (with the reason).
3. **Write the loop sentence** ("the player <verb> to <goal> before <pressure>") and confirm it with `core-loop-design`.
4. **Write the first minute** against the page's first-minute beats and the 10, 30, and 60 second rule in `core-loop-design` (`references/first-minute-beats.md`). Check: each beat names what is on screen and what the player does.
5. **Rank the three "lives or dies on" systems first.** They go to the top of the build order, ahead of any system in the scope trap line. Check: none of the scope trap items appears before all three are playable.
6. **Copy the numbers that matter** into the project's typed config as named tunables, each with a default, a range, and what it controls. Every number on a genre page is a starting point to tune in playtests.
7. **Check the failure points** against the current design and prototype, and route each open one to its skill.
8. **Produce the build order** with the kit skills to run (`design-blueprint`, `gdd-author`, the gameplay skills, the engine harness), and save it to `design/genre-blueprint.md`.

## Symptoms and Causes

| Symptom | Likely cause | Fix | Confirm |
| --- | --- | --- | --- |
| "It plays fine but feels empty" | A "lives or dies on" system is missing or thin | Build that system before any new content | Playtesters name it unprompted as what they liked |
| Testers quit in the first minute | No core verb within 10 seconds, or no success within 30 | Rewrite the first minute beats | Recorded time to first success under 30 s |
| Weeks spent, nothing playable | The scope trap item came first | Cut it to a stub; build the three core systems | A playable loop at the next build |
| Players say "it's just like X" | Only the setting differs from the genre's leaders | Change one rule in a core system (`game-brainstorm` swap lens) | A tester can name the difference |
| Hybrid feels like two games | Both loops compete for the same seconds | Make one genre the loop and the other the meta layer | One loop sentence covers a typical minute |
| Numbers feel off but nobody can say why | Numbers hard-coded, so nobody tunes them | Move them to config with ranges | A playtest build changes one number without code |

## Verify

The saved file lists every expected system with a status and a path or reason, a loop sentence, a first-minute beat table, the three core systems at the top of the build order, and every copied number present as a config key (grep the config for each name). Each skill named in the build order exists in the kit.

## Output

```
# Genre blueprint: <genre or hybrid>
Lives or dies on: <three systems -> status>
Expected systems: <system -> present (path) | missing | dropped (why)>
Loop: <sentence>
First minute: <beat at 10 s, 30 s, 60 s>
Scope trap: <item -> deferred to>
Numbers that matter: name | default | range | controls
Failure points checked: <item -> status>
Build order: <skills in order>
```

Finish with the Crunchless handoff.

## Changelog

- 2026-12-19: Every genre names its loop, first minute, three core systems, and scope trap; added survivors-like, metroidvania, and farming and life sim; added Symptoms and Causes and Verify, checked against the kit's `core-loop-design` first-minute rule (kit docs, 2026-12-19).
