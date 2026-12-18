# Snapshot Fields and Where to Find Them

**Role: REFERENCE.** Where each `competitor-snapshot` field lives per store, what counts toward review scores, and how to label an estimate. Verified 2026-12-19.

## Per Store

| Field | Steam | Google Play | App Store | Web portals |
| --- | --- | --- | --- | --- |
| Release date | Store page | Listing, About section | Listing (version history) | Game page, if shown |
| Last update | Store page news; SteamDB update history | Listing, About section | Version history | Rarely shown; check the developer's posts |
| Price and model | Store page; in-game purchases are listed on the page | Listing; ads and in-app purchases are flagged near the install button | Listing (in-app purchase list) | Usually free to play, funded by ads |
| Review count and score | Store page: a 30-day score and a lifetime score | Listing rating and rating count | Listing rating and rating count | Some portals show a rating or a like count |
| Reach | SteamDB concurrent player peak and follower count | Install band (for example "1M+") | None public | Play count on some portals; a reach signal only |
| Price history | SteamDB | None public | None public | Not applicable |

## What Steam Counts

Steam shows two review scores: one for the past 30 days and one for the game's lifetime. Only reviews from accounts that bought the game on Steam count toward the score; reviews from key activations, free weekends, and family sharing are shown on the page but left out of the score. A score that falls below 40 percent positive is labeled Mostly Negative. Use the recent score and the recent review share together: a lifetime "Very Positive" with a weak recent score means something changed.

## Estimates

- **Steam owners:** review count times a multiplier. Use the band in `competitor-research`'s `references/data-sources.md` (from 20 to 60 in published guides, most often 30 to 40), and report the low-to-high range. The multiplier shifts with genre, price, and age, so treat the range as a starting point with wide error, and say so in the row.
- **Free-to-play games:** the review multiplier does not apply; report the install band or player peak only.
- **Revenue:** leave it out of the snapshot. `competitor-research` covers revenue ranges with a stated method.
- **Recent review share:** recent count divided by lifetime count. It is a direct reading from the store page. Note that a sale or a big update can spike it for a month.

## Reading Layouts From Footage

Store screenshots are staged and often show features out of order. A recent player video or stream shows the real layout: where the action sits on screen, where the thumbs or cursor go, how long until the first input, and when the first ad or offer appears. Note the video link and the timestamp for each observation.

## Reading Reviews by Hand

Read through the store's own pages or official APIs. Never bulk scrape a site that forbids it in its terms. Sort by helpful, then filter negative; on Steam, also filter to recent reviews when the recent score differs from the lifetime one.

## Changelog

- 2026-12-19: First version.

- Verified 2026-12-19: https://partner.steamgames.com/doc/store/reviews
