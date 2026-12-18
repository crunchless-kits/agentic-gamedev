---
description: "Check the first-run environment: Node, Claude Code, hooks, kit version, description load, engine. Use after install or when the kit misbehaves."
model: haiku
effort: low
argument-hint: [project root]
tier: free
tags: ["production", "docs"]
---

Run the doctor and report blockers, warnings, and facts for: $ARGUMENTS (when empty, the current project).

Run profile: router. No subagents; one script, then read its JSON.

1. Run `node "${CLAUDE_PLUGIN_ROOT}/scripts/doctor.mjs" <root>` and read the JSON.
2. Report, in order: anything that blocks a first run (Node under 22, an override variable set, duplicate hook registrations, no engine detected), then warnings, then the facts (versions, vendored kit version, detected engine, tracked agent files).
   - Description load: compare `descriptionLoad.skillsAndCommands.characters` with `budgetCharacters`. Say the budget is an estimate (about 1% of a 200K-token context window, roughly 8,000 characters). When `overBudget` is true, warn that Claude Code will cut the descriptions of the least-used skills, so routing gets worse, and give both fixes from the note: install one role bundle (`cl-role-designer`, `cl-role-writer`, `cl-role-programmer-<engine>`, `cl-role-artist`, `cl-role-qa`, `cl-role-release`, `cl-role-producer`, `cl-role-marketer`, or `cl-role-live-ops`) or one engine bundle in place of every plugin, or add the `skillListingBudgetFraction` value the note names to the user's Claude Code `settings.json`. Never edit that settings file without the user's yes. Other installed plugins share the same list, so the real load is higher than this count.
3. For each blocker, give the one command that fixes it.
4. If `forkAndPaths` matters to the user, quote its note and offer to run the re-test it names.
5. End with the next command: the first blocker's fix, or `/cl-start` when nothing blocks.
