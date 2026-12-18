---
name: competitor-snapshot
description: "Free first market look: the closest game, its public numbers, review likes and dislikes, one gap. Use right after brainstorming, before committing to an idea."
tier: free
tags: ["design", "market-research", "steam", "google-play", "app-store", "web-portals"]
---

# Competitor Snapshot

A quick, honest look at the one game closest to yours, so you can tell whether your idea has room before you build it. It takes about half an hour of reading and ends in one table and one gap.

## When to use

- You just picked an idea from `/cl-brainstorm` and want a reality check.
- You're about to start a prototype and don't know what already exists.
- You want to know what players already complain about in your genre.

## Procedure

1. **Your game in one line:** genre, the main thing the player does, platform, and audience. Read `design/brainstorm/` first, then ask the user for whatever is still missing.
2. **Find the single closest game.** Same platform, same audience, the same core verb, and released or updated in the last few years. Search the store's tags, its "more like this" rows, and portal categories. Write one sentence on why it is the closest. Name up to two runners-up in one line each; they get no numbers.
3. **Collect the fields** in the table below for the closest game. Where each field lives on Steam, Google Play, the App Store, and web portals is in `references/fields-and-sources.md`. Record the date you read each page. Write `TODO(verify)` for anything you can't find, and never guess a number.
4. **Estimate only where the method is public, and label it.** On Steam, an owner estimate is the review count times a multiplier; give the band from the low to the high multiplier in the reference, never one figure, and write "estimate" next to it. Skip the estimate for free-to-play games, and say why.
5. **Read the game in motion.** Watch about two minutes of recent gameplay footage from a player's video or stream, skipping the trailer. Note the screen layout (where the main action and the controls sit), how fast the first action arrives, and any ad or purchase prompt. Store screenshots are marketing, so take layouts from play.
6. **Read reviews:** about 10 helpful positive and 10 helpful negative ones, newest first where the store allows. Give three themes players praise and three they complain about, each with a count ("4 of 10 negative reviews mention ads") and one short quote of 15 words or fewer with its link.
7. **Name the gap:** one thing players ask for that this game does not do, tied to a complaint theme, and one sentence on how your game could own it.
8. **Save** `design/competitors/snapshot-<YYYY-MM-DD>.md`.

## What to Collect

| Field | Where | Notes |
| --- | --- | --- |
| Release date and last update | Store page; SteamDB for Steam update history | Last update older than a year often means the game is finished or abandoned |
| Price and business model | Store page | Premium, free with ads, free with purchases; note any current discount |
| Review count and score | Store page | On Steam, read both the recent (30-day) and all-time scores |
| Recent review share | Store page | Recent review count divided by all-time count: a rough sign of how alive the game is now |
| Install band or player peak | Google Play install band; SteamDB concurrent peak | Bands and peaks are public; anything finer is an estimate |
| Update cadence | Patch notes, store news, SteamDB | Count updates in the last six months |
| Price history | SteamDB price history for Steam games | Skip on stores with no public history and say so |
| Platforms | Store page | List each one |

## Checks

- Every number has a source link and a read date, or is marked `TODO(verify)`.
- Every estimate says "estimate", shows its method, and gives a range.
- Quotes are short and linked, and themes carry counts.
- The gap ties back to a counted review theme.

## Verify

Open each source link once more and confirm the number in the table matches the page on the read date. Confirm the file exists at the saved path and the table has no blank cells (blank becomes `TODO(verify)`).

## Output

A one-page snapshot with one table, then this line:

```
| Game | Platform | Released / last update | Model, price | Reviews: count, score (recent share) | Installs or peak | Owner estimate (method, range) | Updates in 6 months | Link |
Why closest: <sentence>; runners-up: <names>
Layout from footage: <one line, video link>
Praised (count): <3 themes>; Disliked (count): <3 themes>
Gap: <ask from reviews> -> <how we own it>
```

```
Next: the full picture compares 5 games, estimates revenue ranges, and picks a business model from the numbers: `competitor-research` and `business-model` (Studio).
```

Finish with the Crunchless handoff.

## Changelog

- 2026-12-19: Field table with sources, labeled estimates with ranges, recent review share, footage-based layout read, counted themes, and Verify; verified against the Steamworks user reviews documentation (partner.steamgames.com, read 2026-12-19).
