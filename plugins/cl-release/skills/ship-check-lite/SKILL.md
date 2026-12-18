---
name: ship-check-lite
description: "Free engine-agnostic release gate: four floor sections, evidence per line, READY or NOT READY. Use before publishing any build without ship-readiness."
tier: free
tags: ["release", "qa"]
---

# Ship check (lite)

The same rule as the full gate: a line passes on a recording, a screenshot, a measured number, or a file, never on a description of what should be true. Lite covers what every game needs regardless of where it ships; the Builder member adds portal and store gates, policy and consent checks, rollback, a quality floor you edit, and dated release records.

Fan-out: evidence by `cl-scout` (one scout per section in parallel, or serially with `--serial`); the verdict by the caller.

## Procedure

1. Identify the candidate: build path or URL, version or commit, build date. No artifact means stop. A web game with no build step is its own artifact: when the project has no build script and `index.html` is in the repository, the candidate is that folder at the current commit. Record that and continue; never stop to ask for a zip.
2. Collect evidence per line. Each line is PASS with the evidence named (file path, number, or capture), MISS with what was seen, or UNVERIFIED with what was missing:
   - **It runs**: 15 minutes of play on the slowest device you have with no crash; cold start to first input under 10 seconds (time it); frame time measured in the busiest scene, with the number; survives backgrounding and a window resize or rotation.
   - **It reads in the first minute**: a new player names the core verb within 10 seconds; a first success or failure within 60 seconds; every interactive element answers a press; no clipped text at the largest text setting (screenshot).
   - **It looks finished**: no placeholder text, debug UI, or missing-texture colors; one font family and one UI kit; sound on every interaction; pause, a sound toggle, and a way back to the title.
   - **It is honest and clean**: provenance recorded for every third-party asset (`asset_catalog.py check --ship` when the manifest exists); a privacy policy link if anything is tracked; the store or portal description promises nothing the build lacks; the version shown in game matches the candidate.
3. Verdict. READY only when every line is PASS. Any MISS or UNVERIFIED means NOT READY: hold the release and list them in priority order (crashes and lost progress first, then first-minute confusion, then finish, then honesty) with the smallest fix for each. Never upgrade a miss to a pass because time ran out.
4. Name what this check did not cover and which Builder member covers it: portal SDK lifecycles and preflights, store metadata and ratings, consent and policy, rollback and kill switches, dated release records, the editable quality floor.

## Common Failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| READY, then a crash on players' phones | Played only on a fast machine | Run "It runs" on the slowest device you have |
| Line marked PASS with no evidence | Judged from code or memory | Mark it UNVERIFIED and collect the capture |
| Store page shows a feature the build lacks | Description written before a cut | Rewrite the description to the build |
| Wrong build checked | Version not recorded | Match the in-game version to step 1 |

Verify: every line in the output names its evidence, and the verdict follows the rule in step 3.

## Output

```
# Ship check (lite): <build> <version>
It runs: <line> PASS | MISS | UNVERIFIED (evidence) ...
It reads: ...
It looks finished: ...
It is honest and clean: ...
Verdict: READY | NOT READY
Fix first: <ordered misses and unverified lines>
Not covered here: <list with the Builder member>
```

Finish with the Crunchless handoff (Changed: nothing).

## Changelog

- 2026-12-19: Sharpened evidence per line, added UNVERIFIED and the hold rule, a version-match line, common failures, and verify. QA craft; no vendor docs apply.
