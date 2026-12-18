# First-Minute Beat Table

**Role: REFERENCE.** A template for writing the first sixty seconds beat by beat, a worked example, and the common loop failures at each time scale. Verified 2026-12-19.

A beat is one moment where the screen, the player's action, or the player's understanding changes. Write the beats before building, review them, then build them in order.

## Template

| Window | Beat | On screen | Player does | Player learns | Tunable |
| --- | --- | --- | --- | --- | --- |
| 0 to 10 s | 1 | | | | |
| 0 to 10 s | 2 | | | | |
| 10 to 30 s | 3 | | | | |
| 10 to 30 s | 4 | | | | |
| 30 to 60 s | 5 | | | | |
| 30 to 60 s | 6 | | | | |

Rules for filling it in:

- Beat 1 is the first input the game accepts. If there is a menu, a logo, or a cutscene first, write it as beat 0 with its length in seconds.
- Every beat names one thing the player learns. A beat that teaches two things gets split.
- The "player does" column holds verbs. If a row says "reads" or "watches," the clock is running with no play.
- The last beat of the 30 to 60 s window is a decision with two or more options that lead somewhere different.

## Worked Example: A Match-3 Opening

| Window | Beat | On screen | Player does | Player learns | Tunable |
| --- | --- | --- | --- | --- | --- |
| 0 to 10 s | 1 | Board of 5 by 5, one pair pulsing, a goal icon: "Clear 10 red" | Swaps the pulsing pair | Swapping makes a match | `hint.delay` 0 s on the first move |
| 0 to 10 s | 2 | Red tiles fly to the goal counter, counter ticks down | Watches 0.5 s, then swaps again | Matches feed the goal | `fx.collect.duration` 0.5 s |
| 10 to 30 s | 3 | A four-in-a-row is available; no hint | Finds it | Bigger matches make a special tile | `board.seed` fixed for level 1 |
| 10 to 30 s | 4 | Special tile clears a row, goal completes | Fires the special | Specials are worth saving | `goal.red` 10 (range 6 to 15) |
| 30 to 60 s | 5 | Reward: coins and one booster, then a map with two next levels | Reads one line | Coins are earned per level | `reward.level1.coins` |
| 30 to 60 s | 6 | Choice: play level 2 or use the booster on a harder side level | Picks one | Choices have different payoffs | `map.branch.unlock` level 1 |

## Common Loop Failures by Scale

| Scale | Failure | What it looks like | First fix |
| --- | --- | --- | --- |
| Seconds | Dead input | Nothing visible happens for a frame or more after a press | Respond on the same frame; hand feel to `game-juice` |
| Seconds | Solved cycle | Every cycle has one right answer | Add one changing variable per cycle |
| Minutes | Reward without choice | Coins pile up with nothing to spend them on | Add a spend option inside the first goal |
| Minutes | Invisible goal | Testers can't say what they are working toward | Put the goal and its progress on the play screen |
| Sessions | Clean exit | The session ends with nothing pending | End on a goal in progress or a tease |
| Days | Same return | A returning player sees the same screen as yesterday | Show what changed: new goal, new content, or growth |

## Checking the Table

Play the beats with three to five cold testers and time each one. Small rounds of about five testers find most of the problems a round can find, so fix what they found and run another small round.

- Verified 2026-12-19: https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/
