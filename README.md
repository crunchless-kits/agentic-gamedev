# Crunchless (Free edition): a game dev kit for coding agents

Crunchless is a set of plugins for your coding agent. Each plugin holds skills (step-by-step instructions your agent follows), agents (specialists your agent hands work to), commands you type, and scripts that run without a model, so they cost no tokens. Start with the audit command, `/cl-core:cl-audit` in Claude Code, in your game's folder: your agent returns a ranked list of what to fix, with file paths. Install steps are below. It works in Claude Code, Codex, GitHub Copilot, Cursor, and Antigravity, on Unity, web, Roblox, Unreal, Godot, and Cocos.

## What This Edition Holds

- Project audits for Unity, web, Roblox, Unreal, Godot, and Cocos, each with a ranked list of fixes
- Brainstorming, a competitor snapshot, core loop design, and mechanic critique
- A scope guard that stops your agent from building what you didn't ask for
- A code review sized to the change, where every finding names how it fails
- A web game architecture guide
- A release check, `/cl-core:cl-ship`, that marks a build ready or not ready and names the file or log behind each line, plus steps for shipping on itch.io

Builder ($10) and Studio ($100), each a one-time sponsorship, add the skills that build, test, and ship the game. [See every tier](https://crunchless-kits.github.io/agentic-gamedev/#pricing).

## Install in Claude Code

1. Add this repository as a plugin marketplace. It registers under the name `crunchless`: `/plugin marketplace add crunchless-kits/agentic-gamedev`
2. Install the core plugin, which holds the audit and the shared agents: `/plugin install cl-core@crunchless`
3. Install the plugin for your engine, such as `/plugin install cl-unity@crunchless`. The engine plugins are `cl-unity`, `cl-web`, `cl-roblox`, `cl-unreal`, `cl-godot`, and `cl-cocos`.
4. In your game's folder, run the audit: `/cl-core:cl-audit`

Claude Code puts the plugin name in front of each command, so the audit is `/cl-core:cl-audit`. If anything looks off, run `/cl-core:cl-doctor`.

## Install by Role

On a team, each person installs one role bundle in place of steps 2 and 3. The bundle is a single plugin that pulls in the role's plugins, the core included, so your agent lists only the skills your job uses. Install it with `/plugin install <bundle>@crunchless`, such as `/plugin install cl-role-designer@crunchless`. A solo developer can skip this and install the engine plugin as above.

| Role | Bundle | What it covers |
| --- | --- | --- |
| Game Designer | `cl-role-designer` | Core loops, mechanics, balance, difficulty, economy, design docs, quests, playtest findings, UI standards, and gameplay systems such as enemy AI. |
| Narrative Designer and Writer | `cl-role-writer` | Quests, branching dialogue, barks, item and UI text, script fit, text audits, cold reads, and localization. |
| Unity Programmer | `cl-role-programmer-unity` | The Unity harness plus gameplay systems, test hooks, CI builds, and release gates. |
| Web Game Programmer | `cl-role-programmer-web` | The TypeScript web harness plus gameplay systems, test hooks, CI builds, and release gates. |
| Godot Programmer | `cl-role-programmer-godot` | The Godot 4 harness plus gameplay systems, test hooks, CI builds, and release gates. |
| Unreal Programmer | `cl-role-programmer-unreal` | The Unreal harness plus gameplay systems, test hooks, CI builds, and release gates. |
| Roblox Programmer | `cl-role-programmer-roblox` | The Roblox harness plus gameplay systems, test hooks, and release gates. |
| Cocos Programmer | `cl-role-programmer-cocos` | The Cocos Creator harness plus gameplay systems, test hooks, and release gates. |
| Artist and Tech Artist | `cl-role-artist` | Art direction, UI skin and standards, game feel, asset sources and licenses, audio and texture pipelines, localization, and accessibility. |
| QA Tester | `cl-role-qa` | Test hooks an agent can play through, device matrices, bug reports, adversarial review, performance checks, and the ship decision. |
| Build and Release Engineer | `cl-role-release` | CI builds, release tagging, test plans, regression triage, save checks, and store and portal submissions. |

If you install every plugin, your agent's skill list can run past its default size and drop some descriptions. To keep them all, add `"skillListingBudgetFraction": 0.02` to your Claude Code `settings.json`, which doubles the room for that list.

## Install Into One Game's Repository

This copies the kit into the game's `.claude/` folder instead of installing plugins, so anyone who opens Claude Code in that repository gets it, and the shorter `/cl-audit` works. A bundle is the set of plugins for one engine, the core included. Run it from any folder. Files you have edited are reported and left alone, and your CLAUDE.md is backed up before the kit adds its block. You need Git and Node.js 22 or newer.

```
git clone https://github.com/crunchless-kits/agentic-gamedev crunchless
node crunchless/scripts/install.mjs --project /path/to/game --bundle unity
```

## Install in Codex, Copilot, Cursor, or Antigravity

This writes the kit into your game's folder in your agent's own layout: its skills folder, its agents folder, and its instructions file. You need Git and Node.js 22 or newer.

```
git clone https://github.com/crunchless-kits/agentic-gamedev crunchless
node crunchless/scripts/export_agents.mjs --target codex --bundle unity --out /path/to/game
```

Swap `codex` for `copilot`, `cursor`, or `antigravity`. In both install commands, swap `unity` for `web`, `roblox`, `unreal`, `godot`, or `cocos`. Then run the audit: `$cl-audit` in Codex, `/cl-audit` in Cursor and Antigravity, or ask Copilot to "run cl-audit".

## Start Here: Eight Commands

The kit has 356 skills, agents, and commands, and most days need these eight commands you type. All come with `cl-core` except the brainstorm, which comes with `cl-design`. Each one ends by naming the next command to run. In Codex, type `$cl-audit` for `/cl-core:cl-audit`, and the same for the others.

| When | Command | What it does |
| --- | --- | --- |
| Right after installing | `/cl-core:cl-doctor` | Checks Node, the kit version, hooks, and your engine, so setup problems show up before your first real command |
| New to the kit | `/cl-core:cl-start` | Finds your engine and how far along the game is, says which plugins to add, and names your first commands |
| A new idea | `/cl-design:cl-brainstorm` | Turns an idea into ranked options that play differently from each other, before any code |
| A game in progress | `/cl-core:cl-audit` | Ranks the top ten things to fix |
| Plan a change | `/cl-core:cl-plan` | Writes a plan in phases, each with its checks, plus what the plan leaves out. Then it builds one phase at a time and stops for your checks |
| Not sure what's next | `/cl-core:cl-help` | Says what the kit can do for your goal, engine, or store, and which command to run next |
| Before you merge | `/cl-core:cl-review` (Builder) | Checks the change for bugs, for gaps against your spec or plan, and for work outside the plan |
| Before you release | `/cl-core:cl-ship` | Checks saves, performance, packaging, and store rules, then gives one answer: ship or don't ship |

A hub is one entry per plugin, such as `web-harness` for `cl-web`, that points the agent to the right skill inside it. Your agent's skill list holds only the hubs, so it stays short.

## Benchmark

Get a small web game ready for the Poki portal, ten times with the Builder edition and ten times without the kit, in Claude Code. With the kit, 10 of 10 builds passed every automated Poki check and 9 of 10 passed all 24 checks. Without it, none did either. Without the kit no agent ran the game; the kit's preflight runs the same 20 automated checks. The free core wasn't tested. [Rubric](docs/benchmarks/ship-to-poki/RUBRIC.md) and [report](docs/benchmarks/ship-to-poki/REPORT.md).

## Get Builder or Studio

1. Sponsor on [GitHub Sponsors](https://github.com/sponsors/crunchless-kits) with a one-time payment: $10 for Builder or $100 for Studio. The repository invitation goes to the GitHub account you sponsor with, so use the one you'll install from.
2. Accept the invitation to `crunchless-kits/agentic-gamedev-builder` or `crunchless-kits/agentic-gamedev-studio`.
3. Install from that repository. Its README has the same steps, with its own repository and plugin names.

## More

- ROSTER.md lists every skill, agent, and command in this edition.
- FRESHNESS.md shows when the kit last checked each store's rules and each SDK's current version, since those change often.
- CHANGELOG.md holds the release notes.
- docs/benchmarks/ holds the benchmark reports, with every build and score.
- Ask questions in GitHub Discussions on [crunchless-kits/agentic-gamedev](https://github.com/crunchless-kits/agentic-gamedev).
- Suggest a change to the kit with `/cl-core:cl-suggest`. It logs the idea and, on your yes, files it as a GitHub issue.

## License

MIT. See LICENSE.
