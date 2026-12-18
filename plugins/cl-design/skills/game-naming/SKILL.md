---
name: game-naming
description: "Name a game, studio, or feature: brief, rubric, collision and trademark checks, handles. Use when asked for a name or to check one before registering."
tier: free
tags: ["design", "production"]
---

# Game Naming

Good names come from structure: a few ways of building a word, tried on purpose, then screened hard. The skill produces a shortlist with reasons and risk notes, and it never claims a name is free. Registries change by the hour, so the user runs the checks in `references/verification-checklist.md` before falling in love with anything.

Fan-out: brief and shortlist by the caller; comparable and collision searches by `cl-scout` in parallel (one scout per finalist); nothing to build.

## Procedure

1. **Brief first.** Capture what is being named (game, studio, feature, kit), genre and platform, audience, the one-sentence promise, the vibe in three adjectives, associations to avoid, the languages the audience speaks, and any constraint such as a command prefix or a fixed suffix. Read `references/naming-categories.md`. Check: every brief field is filled or marked unknown.
2. **Generate 15 to 25 candidates** across the methods below, three to five per method, each with a one-line rationale. Use at least four methods, so the list does not collapse into one sound.
3. **Kill the anti-patterns** listed in `references/naming-categories.md` before scoring. Each kill gets one line naming the anti-pattern.
4. **Score each survivor** on the rubric in `references/naming-categories.md` (distinct, sayable, spellable, meaning, fit, room), weighted to the brief. Keep the top eight.
5. **Screen the top eight** with the table below. This is a first screen from public search results only. Record what was searched, where, and the date.
6. **Shortlist five to eight** with the screen results, a domain strategy (exact, or a modifier such as `get` or `play`, or an ending such as `.gg` or `.games`), and a trademark risk note: crowded word, a similar mark nearby, or nothing found so far.
7. **Trademark step.** Point the user to the trademark search tools in `references/verification-checklist.md` for each market they will sell in. Say plainly: a search is a first screen that can catch an obvious conflict; whether a name is clear to use and register is a question for a trademark lawyer, before money is spent on the name.
8. **Save** `design/naming/<YYYY-MM-DD>.md` with the shortlist, the killed list, and the screen log.

## Generation Methods

| Method | How | Example shape |
| --- | --- | --- |
| Invented word | Fuse syllables or morph a root | Two soft syllables, easy to say |
| Compound | Two real words joined, together carrying the promise | Verb plus object, or object plus place |
| Repurposed word | A real word lifted from another field | A craft, sailing, or kitchen term used for a game |
| Altered spelling | One letter dropped or swapped, still readable | Use sparingly; it needs spelling out aloud |
| Character or place | Named after who or where the game is | Works when the setting is the hook |
| Verb phrase | What the player does, short | Two or three words, imperative |

## Screening Table

| Check | Pass when | How |
| --- | --- | --- |
| Pronounceable | Three people read it aloud the same way, first try | Ask, or read it to someone who has not seen it |
| Spellable | Three people type it right after hearing it once | Say it, have them type it |
| Searchable | The name plus "game" returns results you could outrank in a year | Web search the name plus "game" |
| Existing titles | No released game with the same or near-same name on the target stores | Search Steam, Google Play, the App Store, itch.io, and the portals by name |
| Store availability | The exact title is not taken on the store you ship to | Store search by title |
| Domain | A usable domain exists under the chosen strategy | A registrar's search; note price if it is held for resale |
| Handles | The handle is open, or a consistent short suffix is open, on the networks the audience uses | Check each network's own signup or profile URL |
| Languages | No unfortunate meaning in the audience's main languages | Ask native speakers |

## Verify

Every shortlist row shows each screen result with the date checked, or "not checked". No row says "available" or "clear" for a trademark; it says what the search found. The trademark sentence from step 7 appears in the saved file and in the reply.

## Output

```
# Naming: <what>
Brief: promise | vibe | audience | languages | constraints
Shortlist (ranked)
1. <Name> | <method> | why: <one line> | say/spell: <ok or risk> | existing titles: <none found or list> | store: <ok or taken> | domain: <strategy> | handles: <ok or suffix> | trademark search: <what was found, date> | prefix: <xx->
...
Killed: <names and the anti-pattern that killed them>
Trademark: a search is a first screen only; ask a trademark lawyer before registering or spending on the name.
Verify next: references/verification-checklist.md (registrar, trademark, handles)
```

Finish with the Crunchless handoff.

## Changelog

- 2026-12-19: Generation methods, screening table, an explicit trademark step that routes clearance to a lawyer, and Verify; verified against the USPTO trademark search and clearance pages and the WIPO Global Brand Database page (read 2026-12-19).
