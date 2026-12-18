---
description: "Audit this game project with parallel scouts and route ranked findings to specialists. Use on an existing or unfamiliar game project."
model: opus
effort: medium
argument-hint: [area or path to focus on]
tier: free
tags: ["qa", "production"]
---

Audit this game project and return at most ten ranked findings, each routed to the member that fixes it. Focus and options: $ARGUMENTS (when empty, audit the whole project).

Fan-out: haiku scouts gather facts, at most 3 in parallel; this command ranks on opus at medium. `--deep` ranks at high effort.

1. Detect the engine: run `node "${CLAUDE_PLUGIN_ROOT}/scripts/detect-engine.mjs" .` and quote its `engine` and `evidence`. Its `audit` field names the matching audit skill. If `all` lists more than one engine, ask which to audit. For a plain JavaScript browser game (no `package.json`), skip the `tsc` and lockfile checks and say so.
2. Open the matching audit skill: `cl-web:web-game-audit`, `cl-unity:unity-project-audit`, `cl-godot:godot-project-audit`, `cl-roblox:roblox-project-audit`, `cl-unreal:unreal-project-audit`, or `cl-cocos:cocos-project-audit`. If it ships `scripts/`, run them first and keep the JSON.
3. Launch the `cl-scout` subagents, one per question group from the skill's procedure (stack and build, code health, serialized or asset health, runtime basics, release signals), each with the script output and the exact checklist items it owns. Batch the question groups into at most 3 scouts in parallel (`maxParallelAgents` in the project profile or `CL_MAX_PARALLEL` overrides the cap; `--serial` runs one at a time). After each scout finishes, record its facts with `node "${CLAUDE_PLUGIN_ROOT}/scripts/checkpoint.mjs" audit <run-id> add <scout> <json>` (keyed by a run id from `checkpoint.mjs audit start`, never by date); `--resume <run-id>` skips the scouts already recorded. Scouts return facts only.
4. Rank the combined facts yourself (with `--deep`, hand them to the engine's game-developer agent with the Agent tool's `effort: high`): at most ten findings, each with severity, evidence, player or release impact, and the member that fixes it (from `cl-router`). A hidden member (`invocable: false` in `kit-index.json`) is run through the hub its `hub` field names. Label that member with its tier from `${CLAUDE_PLUGIN_ROOT}/kit-index.json` (`members`, or `upgrades` for members this edition lacks): Free, Builder, or Studio. Say whether it's installed, and if it isn't, say how to get it in one line. Don't fix anything in this pass.
5. End with the Crunchless handoff and the next command for the top finding: `/cl-plan <finding>` when the fix spans files, or the fixing member's command.
