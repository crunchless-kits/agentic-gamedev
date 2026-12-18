# Genre Blueprints

**Role: REFERENCE.** One entry per genre: the core loop, the first-minute beats, the three systems the genre lives or dies on, the usual scope trap, the other expected systems, the numbers that decide feel, failure points, and the kit skills to run. Verified 2026-12-19 against the kit's own skills; every number is a starting point to tune in playtests, never a rule.

How to read an entry: **Lives or dies on** names the three systems that players judge the genre by in the first session; build and tune those first. **Scope trap** is the piece first attempts overbuild. **First minute** follows the beat rule in `cl-design` `core-loop-design` (`references/first-minute-beats.md`): core verb within 10 seconds, first success within 30, first real decision within 60.

## Platformer
- Loop: move and jump through a space; read a hazard; commit; land; reach a checkpoint.
- First minute: run and jump at once with no text; clear a gap that cannot be failed badly; meet the first hazard with a visible tell; choose between a safe path and a collectible on a riskier one.
- Lives or dies on: the character controller (jump arc, coyote time, buffering), the camera, and hazard readability.
- Scope trap: many movement abilities before one jump feels right; a level editor before ten hand-made rooms.
- Systems: character controller with coyote time and jump buffering, variable jump height, hazards and checkpoints, collectibles, camera follow with look-ahead, level pacing.
- Numbers: coyote time 80 to 150 ms, jump buffer 100 to 200 ms, apex hang, acceleration versus top speed, respawn under three seconds. For a dash, see `cl-design` `game-juice`, `references/dash-feel.md`.
- Failure points: floaty jumps (gravity too low), unfair deaths (hazards without telegraphs), camera losing the player, checkpoints too sparse.
- Run: `core-loop-design`, `mechanic-critique`, `camera-systems`, `level-blockout`, `difficulty-curve`.

## Roguelike or Roguelite
- Loop: explore a generated space; fight; choose rewards; die or clear; carry something forward.
- First minute: into a run in seconds with a starter kit; win the first fight; pick between two or three rewards that change how you play.
- Lives or dies on: the reward choice (items and synergies), the run generator, and the death-to-new-run loop.
- Scope trap: hundreds of items before twenty interact well; a large meta tree before a single run is fun.
- Systems: seeded procedural runs, permadeath with meta progression, item and synergy pool, turn or real-time combat, minimap and fog, run summary.
- Numbers: run length 20 to 45 minutes, item pool size versus pick count, meta unlock cadence every two to three runs, death to new run under ten seconds.
- Failure points: unwinnable seeds, synergies that trivialize, meta progression that gates fun behind grind, first runs with nothing to learn.
- Run: `procedural-generation`, `economy-balance`, `balance-experiment`, `replay-harness`.

## RPG
- Loop: take a quest; travel; fight or talk; gain power; return; unlock the next region.
- First minute: control the hero right away; one short fight or conversation; a first choice that matters (a reply, a path, or a skill).
- Lives or dies on: combat, character growth (stats, gear, skills), and quest structure.
- Scope trap: a large open world, many classes, and full voice before one region plays well.
- Systems: stats and leveling, inventory and equipment, quests and journal, dialogue, save slots, combat (turn or action), party or companions.
- Numbers: time to level 2 in the first ten minutes, encounter frequency, equipment tiers per region, quest length versus session length.
- Failure points: stat bloat with no decisions, inventory as a chore, quests that are fetch lists, combat without telegraphs, saves that lose progress.
- Run: `gdd-author` per system, `economy-balance`, `dialogue-system`, `save-system-check`, `game-ai-behaviors`.

## Tower Defense
- Loop: read the next wave; spend; place or upgrade; watch; adjust.
- First minute: place a tower on a highlighted spot; watch it stop the first enemies; choose where the second tower goes with a wave preview showing.
- Lives or dies on: tower roles and counters, wave design with preview, and the build-and-upgrade economy.
- Scope trap: dozens of towers and maps before four towers counter each other cleanly.
- Systems: lane or open-path waves, tower placement with ranges and targeting rules, economy of build and upgrade, enemy roster with counters, wave preview, speed controls.
- Numbers: wave count and length, income per wave versus tower cost, counter coverage (every enemy has two answers), leak tolerance.
- Failure points: one dominant tower, waves without preview, pathing exploits, economy that snowballs, nothing to do while a wave plays.
- Run: `economy-balance`, `difficulty-curve`, `game-ai-behaviors`, `balance-experiment`.

## Card Game
- Loop: draw; evaluate; play within resources; resolve; pass.
- First minute: a hand dealt and a card played; one clear win from a play; a choice between two playable cards.
- Lives or dies on: the rules engine (effects as data, priority, a log), the resource curve, and deck building.
- Scope trap: a large card pool and multiplayer before twenty cards make interesting turns.
- Systems: card data and effects as data, zones (deck, hand, board, discard, exile), turn structure with phases, targeting, deck building, rules engine with priority and interrupts.
- Numbers: hand size, resource curve, card pool per set, average game length, draw and discard rates.
- Failure points: effects hard-coded instead of data, rules engine without an undo or log, degenerate combos, deck building with no constraints.
- Run: `gdd-author` for the rules engine, `balance-experiment`, `replay-harness`.

## Puzzle
- Loop: read the board; plan; act; watch resolution; approach the goal.
- First minute: one move with the rule shown by the board itself; a first solved level; a level with two plausible moves.
- Lives or dies on: rule clarity, level design and ramp, and undo and hints.
- Scope trap: a level generator before thirty hand-made levels show what makes a good one.
- Systems: board or grid state, rule resolution, undo and hints, level progression and difficulty ramp, move or time limits, juice on matches.
- Numbers: moves per level, solution count, hint cost, level length 30 seconds to 3 minutes for mobile.
- Failure points: luck disguised as skill, rules without visual explanation, no undo, difficulty curve with cliffs, levels generated without validation.
- Run: `core-loop-design`, `difficulty-curve`, `procedural-generation` (when levels are generated), `game-juice`.

## Visual Novel
- Loop: read; choose; see consequence; reach an ending; replay for others.
- First minute: a voice or character the reader cares about in the first lines; a first choice early, with a visible reaction.
- Lives or dies on: the writing, choices with visible consequences, and reader comfort (skip, auto, backlog, saves).
- Scope trap: many routes and endings before one route is finished and edited.
- Systems: branching script, character and background display, text box with skip and auto, choices with consequences, backlog, gallery and endings, saves anywhere.
- Numbers: words per route, choice frequency, route length versus session, skip speed.
- Failure points: choices without consequence, no skip for read text, unlocalizable text, saves that break on script edits.
- Run: `dialogue-system`, `localization-pipeline`, `save-system-check`.

## Idle or Simulator
- Loop: buy; wait or tap; buy more; reset for a multiplier.
- First minute: tap to earn; buy the first generator; watch numbers grow without input; choose between two upgrades.
- Lives or dies on: the cost and production curves, offline progress, and prestige.
- Scope trap: many currencies and events before one curve paces well for an hour.
- Systems: generators and multipliers, offline progress, prestige or rebirth, big-number formatting, purchase validation on the server when real money is involved, event cadence.
- Numbers: cost growth per purchase, time to first prestige, offline cap, prestige multiplier curve.
- Failure points: inflation without sinks, walls that feel like paywalls, numbers that overflow or display badly, client-trusted purchases.
- Run: `economy-balance`, `monetization-iap-ads`, `remote-config-experiments`, `backend-adapter`.

## Shooter (First or Third Person)
- Loop: read the arena; position; shoot; manage resources; clear; move.
- First minute: move and aim at once; a first kill on a slow, readable enemy; a choice of cover or route under fire.
- Lives or dies on: aim and weapon feel, enemy telegraphs and AI, and encounter design.
- Scope trap: many weapons and an online mode before one gun and three enemy types feel right.
- Systems: controller and camera, weapons as data with feel layers, hit detection (hitscan or projectile), enemy AI with telegraphs, health and cover rules, arenas and encounters.
- Numbers: time to kill, reload and swap times, enemy reaction time, encounter size, ammo economy.
- Failure points: weapons that feel the same, enemies that hit without telegraphs, camera and aim assist mistuned per input device, performance under entity load.
- Run: `mechanic-critique`, `game-juice`, `game-ai-behaviors`, `camera-systems`, the engine profiling skill.

## Survival Crafting
- Loop: gather; craft; satisfy needs; expand; survive the night; reach the next tier.
- First minute: gather the first resource by hand; craft a tool that speeds gathering; see a need meter start to fall.
- Lives or dies on: the gather and craft chain, needs pressure, and base building.
- Scope trap: a huge procedural world and multiplayer before one biome loops well for an hour.
- Systems: resource gathering, inventory and stacking, crafting recipes as data, needs (hunger, warmth), base building with placement rules, day and night, saves of a mutable world.
- Numbers: need decay rates, recipe tiers, gather rates versus consumption, night length.
- Failure points: needs as nagging, inventory tedium, recipes with no discovery, world saves that bloat or corrupt.
- Run: `economy-balance`, `procedural-generation`, `save-system-check`, `level-blockout`.

## Survivors-Like (Auto-Attack Horde)
- Loop: move to dodge; weapons fire on their own; collect experience; pick an upgrade; survive the timer.
- First minute: move only, attacks already firing; enemies trickle in and die; the first level-up offers three upgrades.
- Lives or dies on: the upgrade choice and weapon evolutions, the enemy spawn curve, and performance with hundreds of entities.
- Scope trap: many characters and stages before one stage with ten weapons stays interesting for a full run.
- Systems: movement with auto-firing weapons, experience pickups and level-ups, upgrade pool with combinations, timed spawn waves and bosses, pooling for enemies and projectiles, meta unlocks.
- Numbers (starting points to tune): run length 15 to 30 minutes, first level-up in under 30 seconds, upgrade choices per level-up 3 to 4, enemy count the target device holds at frame budget.
- Failure points: one build that wins every run, frame drops when the screen fills, upgrades that change numbers but never behavior, a slow first minute.
- Run: `balance-experiment`, `difficulty-curve`, `game-juice`, the engine profiling skill, `economy-balance` for meta unlocks.

## Metroidvania
- Loop: explore a connected map; hit a barrier; find an ability; return and pass the barrier; open new areas.
- First minute: move and fight in a small room; see a path you cannot take yet; open the map once.
- Lives or dies on: the interconnected map with ability gates, movement and combat feel, and the map screen and backtracking cost.
- Scope trap: a large map before three areas and two ability gates connect well.
- Systems: character controller, abilities that double as keys, a world graph with locks and keys, map screen with markers, save rooms or checkpoints, bosses.
- Numbers (starting points to tune): time between new abilities, walk time back to a gate, save point spacing, boss attempts before a typical clear.
- Failure points: players lost with no map hint, backtracking through emptied rooms, an ability that only opens doors, softlocks from sequence breaks.
- Run: `level-blockout`, `camera-systems`, `game-ai-behaviors`, `difficulty-curve`, `save-system-check`.

## Farming and Life Sim
- Loop: plan the day; tend crops or animals; sell or craft; talk to neighbors; sleep; spend on growth.
- First minute: plant a first seed; meet a neighbor; see the day clock move and choose what to do first.
- Lives or dies on: the day and season clock, the crop and sell economy, and relationships with townsfolk.
- Scope trap: many characters with full dialogue trees and festivals before one season of farming feels rewarding.
- Systems: calendar with days and seasons, energy or time budget, tile-based farming, inventory and shipping, shops and crafting, relationships and gifts, saves at day end.
- Numbers (starting points to tune): real minutes per in-game day, crop growth days versus season length, energy per action, gold per day early and late.
- Failure points: days too short to do anything, money that stops mattering mid-game, neighbors with a handful of lines, save only at day end with no warning.
- Run: `economy-balance`, `dialogue-system`, `difficulty-curve`, `save-system-check`, `quest-design`.

## Changelog

- 2026-12-19: Each genre now names the loop, first-minute beats, the three systems it lives or dies on, and the scope trap; added survivors-like, metroidvania, and farming and life sim.
