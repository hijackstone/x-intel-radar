# X 情报雷达 · 免费版

> 我让 AI 替我盯 100 个 X 账号，每天 8 点给我一份 15 分钟读完的中文简报。
> 这是免费版：账号配比、评分公式、可抄提示词、信号台账模板，全部公开。

不是卖账号名单，是卖一套普通人能抄的雷达：每天看清海外赚钱机会、小号爆款、免费福利、潜力开源和 AI 一手信号，并用台账验证自己的判断对不对。

## English summary

**X Intel Radar** — an AI watches 100 hand-picked X accounts every morning and turns the last 24 hours into a 15-minute brief: money opportunities, small-account breakouts, freebies, promising open source, and AI first-hand news.

- **Account mix (free):** 30 indie/money makers, 25 AI sources, 20 agent/open-source builders, 15 Chinese AI accounts, 10 free-tier/cloud accounts — selection criteria below.
- **Scoring insight:** a small account's views-to-followers multiple (≥3x, under 50k followers) signals a copyable format breaking out; a big account's raw views are just stock. Bookmarks get the highest weight — a bookmark means "I want to take this and use it."
- **Signal ledger:** every day, 3–5 falsifiable judgments from the brief are logged and reviewed 7 days later, misses included. Template and a real Day-1 example are in this repo.
- **Real run record:** Dec 23 coverage 91/100 accounts, 441 posts scored; Dec 25 an upstream failure dropped coverage to 53/100 and the brief said so instead of padding; back to 91/100 on Dec 27 (288 posts, 17 picks). Full table below.
- **Free here:** account mix, scoring formula, a copy-paste prompt ([prompt.md](prompt.md)), ledger template.
- **Full pack ($19):** the actual 100-account list with replacement rules, running fetch/scoring scripts, fault-tolerance playbook, brief templates, complete signal ledger with reviews → https://jackstoneai.gumroad.com/l/dmpgz

## 真实运行记录（不吹）

| 日期 | 覆盖账号 | 进入评分帖子 | 精选 |
|---|---|---|---|
| 2026-12-23 | 91/100 | 441 | 18 |
| 2026-12-24 | 90/100 | 357 | 16 |
| 2026-12-25 | 53/100（上游故障，如实标注） | 225 | 16 |
| 2026-12-26 | 90/100 | 316 | 16 |
| 2026-12-27 | 91/100 | 288 | 17 |

纪律：抓不到就写抓不到，禁止虚构数据；收入数字一律标注“自述未核实”；某板块当天无合格内容就写“今日无”，不凑数。

## 五类账号配比（选号标准）

| 类别 | 数量 | 选号标准 |
|---|---|---|
| 海外赚钱 / 一人公司 | 30 | 有真实产品和定价页，晒收入但能交叉验证，讲打法不只晒截图 |
| AI 一手 | 25 | 实验室、创始人、核心研究者本人，只收源头不收搬运 |
| Agent / 开源 | 20 | 在做工具的人，帖子里有仓库链接和实测 |
| 中文 AI / 趋势 | 15 | 中文区头部实践者，看中文语境下什么真被收藏 |
| 免费福利 / 云算力 | 10 | 官方账号为主，免费额度、开源发布第一时间知道 |

完整 100 账号名单与替换规则在完整版里。免费版给的是配比和标准，你按自己的方向填名单，效果不差。

## 评分公式（为什么小号倍数比大 V 浏览值钱）

```
得分 = 方向关键词权重（赚钱/免费/开源/AI一手）
     + log(浏览) + log(收藏)×高权重 + log(点赞)
     + 小号爆款加分：粉丝<5万 且 浏览÷粉丝 ≥3，倍数越高加分越多（封顶）
     + 长文加分 − 回复惩罚 − 无链接短帖惩罚
     × 账号权重 × 类别权重
```

关键洞察：大 V 浏览高是存量，小号帖子浏览÷粉丝倍数高才是增量信号——说明这个选题/公式本身在破圈，普通人抄得动。收藏权重给最高，因为收藏=“我想拿走用”，是离付费最近的动作。

## 一条可抄提示词

见 [prompt.md](prompt.md)。把兴趣方向换成你自己的，丢给任意 AI Agent 就能跑出第一版简报。

## 信号台账（简报和情报的区别）

资讯看完就忘，台账逼你下判断、到期复盘。模板见 [templates/信号台账模板.md](templates/信号台账模板.md)，真实示例见 [examples/台账示例-Day1.md](examples/台账示例-Day1.md)。

规则只有三条：只记能被证伪的判断；自述数字标注未核实；复查时写结果，不改原判断。

## 完整版有什么

- 100 账号完整名单 + 每类替换规则（账号失效、变味时怎么换）
- 抓取与容错全套：主源/备源、间隔重试、缓存兜底、覆盖率标注纪律
- 评分权重全表 + 按反馈每周调权的方法
- 简报五板块模板（赚钱机会 / 小号爆款 / 免费福利 / 潜力开源 / AI 一手）
- 信号台账全套：全部已记信号 + 每次复盘结果（命中翻车都晒）
- 从简报到选题：一条信号怎么变成中文长帖
- 常见坑：回复曝光不计入分成、带链接评论的可见性代价、索引覆盖≠全量

完整版链接：https://jackstoneai.gumroad.com/l/dmpgz （$19，可自愿多付）

---

作者：Jackstone（趋势猎手）· 公开记录普通人用 AI Agent 走向主权个体的过程
