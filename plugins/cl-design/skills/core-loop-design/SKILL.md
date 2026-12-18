---
name: core-loop-design
description: "Define or repair a core loop: verb, goals, rewards, session shape, first minute, return hooks. Use when a prototype isn't fun or retention is weak."
tier: free
tags: ["design"]
---

# Core loop design

The core loop is the smallest cycle of action, feedback, and reward the player repeats. Everything else (progression, economy, meta) exists to make that cycle worth repeating. This is the core layer of the design hub: fix it before touching systems or content.

Run profile: router.

## The Loop at Three Time Scales

| Scale | Typical length | It must deliver | It fails when |
| --- | --- | --- | --- |
| Seconds (core cycle) | 3 to 30 s | One verb with an instant, readable response and a small outcome | The player waits, or the outcome is the same every time |
| Minutes (short-term goal) | 1 to 5 min | A goal the player can name, a visible reward, and a choice about what to do next | Rewards arrive with no choice attached, or the goal is hidden |
| Sessions and days (long-term) | One 3 to 15 min session, then the next day | Something unfinished at the end, something new on return, and growth the player can see | A session ends with nothing pending, or a return shows nothing new |

## Procedure

1. Observe the current loop. Play the build or read the code and write the loop as it actually is: verb, challenge, feedback, reward, next decision, and cycle length in seconds (time it with a stopwatch or a timestamped log). Note every point where the player waits, is confused, or has nothing to decide.
2. Name the core verb and the fantasy. One verb (jump, match, aim, build, dodge) and the feeling it should give. When two verbs compete, pick one for the first session and move the other later. For whether the verb itself is interesting, hand off to `mechanic-critique`; for how it feels to press, hand off to `game-juice`.
3. Write all three scales from the table above. Each scale ends in a visible reward and a choice. The minutes scale feeds the seconds scale (a goal changes what the player does next), and the session scale feeds the minutes scale (an unlock changes which goals exist).
4. Design the first sixty seconds as a beat table: the player performs the core verb within 10 seconds, succeeds once within 30, and faces a real decision within 60. For each window, list what is on screen, what the player does, and what they learn. The template and a worked example are in `references/first-minute-beats.md`.
5. Define the return hooks: what is unfinished when a session ends (a goal in progress, a timer, a reveal) and what is new next time. Every hook must work without punishing a missed day unless the design says so.
6. Parameterize. Every timing, count, and reward is a named tunable in config with a default, a range, and the feeling it controls. Economy numbers go to `economy-balance`; pacing across levels goes to `difficulty-curve`.
7. Define success measures with a current value and a target (table below). Say which number should move and by how much. To check the loop against the other pillars, run `design-pillars`; to write it into a spec, run `gdd-author`.

## Numbers to Start From

Starting points from common mobile and PC practice. They vary by genre and platform, so tune them against your own playtests.

| Measure | Start with | Range | What it controls |
| --- | --- | --- | --- |
| Time to first core action | 5 s | 3 to 10 s | Whether the player is playing or reading |
| Core cycle length | 10 s | 3 to 30 s | Rhythm: short feels snappy, long feels deliberate |
| First visible reward | 30 s | 15 to 60 s | Whether the first session earns a second minute |
| Short-term goal length | 2 min | 1 to 5 min | How often the player gets a "done" moment |
| Session length | 8 min | 3 to 15 min mobile, 20 to 60 min PC | Where the natural stopping point sits |
| First-goal completion in playtests | 90 percent | 80 to 100 percent | Whether the opening teaches enough |

## Symptoms and Causes

| Symptom | Likely cause | Fix | Confirm by |
| --- | --- | --- | --- |
| "I don't know what to do" in the first minute | No goal on screen, or the verb is taught by text | Show the goal in the world; let the first input succeed | Time to first core action under 10 s in 4 of 5 testers |
| Testers play once, then stop | Core cycle has no variation or no outcome to read | Add one variable per cycle (position, type, timing) and a visible result | Testers repeat the action unprompted |
| Fun for a minute, bored at five | Minutes scale missing: rewards with no choice | Add a goal that changes what the player does next | Testers name their next goal when asked |
| Rewards feel meaningless | Reward unrelated to the verb or never spent | Tie each reward to a better version of the verb or a new option | Rewards are spent within the session |
| Sessions end abruptly with no return | Nothing unfinished at session end | Add one hook: a goal in progress, a timer, or a teased unlock | Day-1 return rises in the next cohort (`cl-analytics:cohort-review`) |
| Players skip the core loop to grind a side activity | The side activity pays better per minute | Rebalance with `economy-balance` | Time split between activities matches intent |
| Long waits between actions | Animations, transitions, or loading block input | Allow input during transitions; shorten non-interactive time | Cycle length drops; no idle stretch over 3 s |
| The first minute is a tutorial wall | Teaching before playing | Teach each rule at the moment it is needed | Text on screen in the first 30 s fits one line |

## Verify

- Time the first sixty seconds with a timestamped log of the first core action, first success, and first decision. Use the engine's test hooks skill (`unity-test-hooks`, `godot-test-hooks`, or `web-test-hooks`) to emit those events, or time a screen recording by hand.
- Watch three to five cold testers through `playtest-synthesis`. The loop holds when most of them describe it back in their own words after one session.
- Once live, read first-session drop-off and day-1 return through `cl-analytics:cohort-review`.

## Output

```
# Core loop: <game>
Verb and fantasy:
Loop (seconds): action -> challenge -> feedback -> reward -> decision
Layers: core <s>, short-term <min>, session <min>
First 60 seconds: 0-10s | 10-30s | 30-60s
Return hooks:
Tunables: name, default, range, feeling it controls
Measures: metric, current, target
```

Finish with the Crunchless handoff (router).

## Changelog

- 2026-12-19: Added the three time scales, first-minute beat table reference, starting numbers, symptoms table, and verify steps, verified against Nielsen Norman Group usability-testing guidance.
