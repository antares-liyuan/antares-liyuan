<p align="center"><img src="assets/banner.jpg" alt="历元 Antares · AI 投研，每个结论都可对账" width="100%"></p>

<h2 align="center">历元 Antares · AI 投研，每个结论都可对账 | AI research, every call on the record.</h2>

<p align="center">A股 · 港股 · 美股 &nbsp;|&nbsp; 量化 × 基本面多因子研究 &nbsp;|&nbsp; Quant × fundamental multi-factor research</p>

---

### 在做什么

- **[历元多因子研究系统](https://www.stock888.app)**（英文名 Antares）：自研的量化 × 基本面研究框架，覆盖 A 股、港股、美股，短线、中线、长线三个周期；以私有化部署的方式提供，只做研究工具，不提供投资信号。
- **[规则模拟盘前向记录](https://github.com/antares-liyuan/forward-record)**：两个规则组合按真实交易规则纸面记账；每次调仓在成交前锁定决策指纹，约一个月后公开原文，任何人都能复算。
- **方法论审计**：每个被引用的回测结论都按九条清单（前视、幸存者、成本、样本量、持有期重叠、极端值、样本外、多重检验、基准）判定能不能信；审计组件已开源为 [backtest-audit](https://github.com/antares-liyuan/backtest-audit)，方法见[技术报告 No.1](https://github.com/antares-liyuan/research-notes/blob/main/articles/2026-11-27-backtest-credibility-tech-report-01.md)。

### 研究原则

- **只用当时看得到的数据**：回测里的财报只用当时已经公告的版本，不偷看未来（point-in-time）。
- **结论写下证伪条件**：每个判断都写清楚什么情况下算错了。
- **失败的模型也复盘**：比如美股长线模型回测无效，照样公开记录。
- **结果在规则之后**：模拟盘每次调仓先锁定决策指纹、再成交，事后公开供复算，杜绝事后挑选（见 forward-record）。
- **数据对两遍**：关键数字双源复核，取不到的明确写「信息不足」。

### 不做什么

不提供投资建议、个股推荐、目标价或买卖时机；不做收益承诺。公开内容只讨论研究方法和公开数据的历史统计。

### 仓库

**研究**

| 仓库 | 内容 |
|---|---|
| [research-notes](https://github.com/antares-liyuan/research-notes) | 研究专栏方法论文章：只讲方法，不涉及个股 |
| [forward-record](https://github.com/antares-liyuan/forward-record) | 规则模拟盘前向记录：每次调仓在成交前加盐哈希锁定、哈希链账本，约一个月后公开原文，任何人可用 `verify.py` 复算（纸面记账，非投资建议） |

**技术笔记**

| 仓库 | 内容 |
|---|---|
| [tech-notes](https://github.com/antares-liyuan/tech-notes) | 技术与科技观察：AI 工具、微信小程序、开发实践（首篇：微信「做个小工具」安装包观察） |

**开源小工具**（都是研究系统日常在用的部件，单文件、尽量零依赖）

| 仓库 | 内容 |
|---|---|
| [backtest-audit](https://github.com/antares-liyuan/backtest-audit) | 回测结论方法论审计：九条清单（前视/幸存者/成本/样本量/持有期重叠/极端值/样本外/多重检验/基准）+ 引用一致 + 文稿核对，可放进 CI（Python 标准库） |
| [tg-markdown](https://github.com/antares-liyuan/tg-markdown) | Markdown → Telegram 消息格式；表格自动转卡片，适配手机端（Python） |
| [multi-notify](https://github.com/antares-liyuan/multi-notify) | 一个函数同时推送到 Telegram / 邮件 / 企业微信 / Server酱 / PushPlus / Bark / Webhook（Python 标准库） |
| [wechat-mp-format](https://github.com/antares-liyuan/wechat-mp-format) | Markdown → 微信公众号编辑器可直接粘贴的排版（Python） |
| [shared-ratelimit](https://github.com/antares-liyuan/shared-ratelimit) | 多个程序共用一个 API 账号时的共享限频器 + 调用计数（Python 标准库） |
| [wx-cloud-relay](https://github.com/antares-liyuan/wx-cloud-relay) | 小程序云开发中转模板：境外 API 免备案接入，白名单 + 缓存 + 兜底（Node.js） |

### 关注

| 平台 | 入口 |
|---|---|
| 官网 | [www.stock888.app](https://www.stock888.app) |
| 雪球 | [历元Antares](https://xueqiu.com/antares) |
| 微信公众号 / 视频号 | 搜索「历元智能投研」 |
| 抖音 | 搜索「历元智能投研」 |
| X | [@antares_liyuan](https://x.com/antares_liyuan) |
| YouTube | [@antares_liyuan](https://www.youtube.com/@antares_liyuan) |
| 今日头条 | [历元研究笔记](https://www.toutiao.com/c/user/token/CizyrzxVwDMgkrKObknmW6UUL-UGfQGtvSOrlmAuqtKIpMucpwSEEacoxZ-YihpJCjwAAAAAAAAAAAAAUR-UMQgb09VeBc1jw5Jn0JRSidB677TES4l4qqprdtH5nl_mNn-sKamrsKnN7ufQqXoQt6GhDhjDxYPqBCIBAy6E_-w=/) |
| 小红书 | [历元研究笔记](https://xhslink.cn/o/LMI0PdxBeI) |

<sub>研究方法讨论与公开数据的历史统计，不构成投资建议；模拟盘为纸面记账。Not financial advice.</sub>
