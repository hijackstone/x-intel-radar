# X Intel Radar — Free Version

> An AI watches 100 hand-picked X accounts for me every morning and turns the last 24 hours into a 15-minute brief.

This is the free, open-source version: the account mix, the scoring formula, a copy-paste prompt, and a signal-ledger template. The brief covers money opportunities, small-account breakouts, freebies, promising open source, and AI first-hand news.

**Full pack ($19):** the actual 100-account list with replacement rules, the running fetch/scoring scripts, the fault-tolerance playbook, brief templates, and the complete signal ledger with reviews → https://jackstoneai.gumroad.com/l/dmpgz

Prefer reading the result? The Daily X Intel Brief — Founding Edition ($49, archive + 90 days of update files): https://jackstoneai.gumroad.com/l/confno

## Real run record

| Date | Coverage | Posts scored | Picks |
|---|---|---|---|
| 2026-12-23 | 91/100 | 441 | 18 |
| 2026-12-24 | 90/100 | 357 | 16 |
| 2026-12-25 | 53/100 (upstream failure, labeled as such) | 225 | 16 |
| 2026-12-26 | 90/100 | 316 | 16 |
| 2026-12-27 | 91/100 | 288 | 17 |
| 2026-12-28 | 91/100 | 294 | 18 |
| 2026-12-29 | 100/100 | 440 | 17 |
| 2026-12-30 | 100/100 | 459 | 17 |

## See a real brief

[Sample output (2026-12-28 run)](examples/sample-output-2026-12-28.md) — an excerpt with real numbers and original links, showing exactly how each pick is formatted.

Prefer to install it as a skill? [skill/SKILL.md](skill/SKILL.md) is a free lite version: account mix, scoring formula, and ledger rules, ready to drop into your agent.

Rules: if it can't be fetched, the brief says so — no fabricated data. Self-reported revenue numbers are labeled "self-reported, unverified." If a section has nothing worth picking that day, it says so instead of padding.

## The account mix (selection criteria)

| Category | Count | Selection criteria |
|---|---|---|
| Indie makers / money | 30 | Real products with pricing pages; revenue claims that can be cross-checked; playbooks, not just screenshots |
| AI first-hand | 24 | Labs, founders, core researchers — sources only, no reposters |
| Agent / open source | 23 | People building tools; posts include repo links and hands-on tests |
| Chinese AI / trends | 18 | Leading Chinese-language practitioners; what actually gets bookmarked in that scene |
| Free tools / credits / perks | 5 | Mostly official accounts; free tiers, credits and open-source releases, first |

The full 100-account list with replacement rules is in the full pack ($19): the actual list behind the run record above, the running fetch/scoring scripts, and the signal ledger with reviews. The free version gives you the mix and the criteria to build your own list for your direction.

## Scoring formula (why the small-account multiple beats big-account views)

```
score = topic keyword weights (money / freebies / open source / AI first-hand)
      + log(views) + log(bookmarks) × high weight + log(likes)
      + small-account breakout bonus: under 50k followers and views ÷ followers ≥ 3,
        higher multiple = bigger bonus (capped)
      + long-form bonus − reply penalty − no-link short-post penalty
      × account weight × category weight
```

The key insight: a big account's views are stock. A small account's views-to-followers multiple is a flow signal — the topic or format itself is breaking out, and that's copyable. Bookmarks get the highest weight because a bookmark means "I want to take this and use it" — the action closest to paying.

## A copy-paste prompt

See [prompt.md](prompt.md). Swap in your own direction, hand it to any AI agent, and you'll get a first version of the brief.

## Signal ledger (the difference between a brief and intelligence)

News is forgotten; a ledger forces a judgment and a review date. Template: [templates/信号台账模板.md](templates/信号台账模板.md). Real example: [examples/台账示例-Day1.md](examples/台账示例-Day1.md).

Three rules only: log judgments that can be proven wrong; label self-reported numbers as unverified; at review time, record the outcome — never edit the original call.

## What's in the full pack

- The 100-account list + replacement rules for each category (what to do when an account dies or goes stale)
- Fetch + fault tolerance, end to end: primary/backup sources, retry spacing, cache fallback, coverage-labeling discipline
- The full scoring-weight table + how to retune weekly from feedback
- Brief templates for all five sections (money opportunities / small-account breakouts / freebies / promising open source / AI first-hand)
- The complete signal ledger: every signal logged so far + every review, hits and misses
- From brief to content: turning one signal into a post
- Pitfalls: reply impressions don't count toward revenue share, the visibility cost of link comments, index coverage ≠ full coverage

Full pack: https://jackstoneai.gumroad.com/l/dmpgz ($19, pay what you want above that)

---

Author: Jackstone — publicly documenting the path from ordinary person to sovereign individual with AI agents.

## 中文附注

免费版公开账号配比、评分公式、可抄提示词与信号台账模板；完整版（100 账号名单 + 在跑脚本 + 台账全套）$19：https://jackstoneai.gumroad.com/l/dmpgz 。真实运行记录见上表，抓不到如实标注、禁止虚构。
