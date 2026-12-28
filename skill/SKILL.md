---
name: x-intel-radar-lite
description: Turn a hand-picked list of X accounts into a 15-minute morning brief with a signal ledger. Free sample skill from X Intel Radar.
---

# X Intel Radar — Lite (free sample)

Use this when the user wants a daily brief from a fixed set of X accounts
instead of scrolling a feed.

## Setup (once)

1. Build a list of ~100 accounts in five buckets: indie makers / money (30),
   AI first-hand sources (25), agent / open-source builders (20),
   your language's leading practitioners (15), freebies / cloud credits (10).
   Prefer accounts with pricing pages, repo links, or hands-on tests.
   No reposters.
2. Decide the fetch route you actually have (public API, RSS, or manual
   export). Never log in as the user to scrape.

## Daily run

1. Fetch the last 24 hours from every account. Record coverage honestly:
   how many accounts returned fresh data, how many failed, by name.
2. Score each post:
   - topic keyword weights (money / freebies / open source / AI first-hand)
   - log(views) + log(bookmarks) x high weight + log(likes)
   - small-account breakout bonus: under 50k followers and
     views / followers >= 3, higher multiple = bigger bonus (capped)
   - long-form bonus, reply penalty, no-link short-post penalty
3. Pick ~15-18 posts across five sections: money opportunities,
   small-account breakouts, freebies, promising open source,
   AI first-hand news. An empty section says so; never pad.
4. Format every pick the same way: author + followers, views / bookmarks /
   likes as fetched, original link, what was fetched vs. not, why it was
   picked, one concrete action. Label self-reported revenue
   "self-reported, unverified."

## Signal ledger (the part that makes it intelligence)

For any pick that implies a judgment, log: date, the call in one sentence
that could be proven wrong, the evidence, and a review date 7 days out.
At review, record hit / miss / partial. Never edit the original call.

## Hard rules

- If it can't be fetched, the brief says so. No fabricated posts or numbers.
- Bookmarks outweigh views: a bookmark means "I want to take this and use
  it," the action closest to paying.
- A big account's views are stock. A small account's views-to-followers
  multiple is a flow signal, and that is what is copyable.

---
This lite skill is the free sample. The full pack adds the actual
100-account list with replacement rules, the running fetch/scoring
scripts, the fault-tolerance playbook (53/100 back to 91/100), brief
templates, and the complete signal ledger:
https://jackstoneai.gumroad.com/l/dmpgz
Free repo: https://github.com/hijackstone/x-intel-radar
