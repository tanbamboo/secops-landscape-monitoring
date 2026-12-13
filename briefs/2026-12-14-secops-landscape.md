# SecOps Landscape 每周简报

**日期：** 2026-12-14（周一；discovery 于 2026-12-13 运行）  
**来源：** `python scripts/discover.py` 当日 inbox、`python scripts/generate_brief.py --write` 大纲、`topics/registry.yaml` 未发布候选、`reports/INDEX.md`、当周独立报道与项目文档  
**本期深度介绍：** 5 项（3 家创业公司 + 1 组可自托管的评判模型 + 1 项实验室里的诱骗测量）

---

## 本周概览

本周 discovery 新增 **90** 条 inbox，跳过 **278** 条重复。RSS 取回 235 条；GitHub 93 个仓库；Hacker News 40 条全部是已有条目，没有新进 inbox。SANS ISC 与 Reddit r/blueteamsec 的 RSS 为空。arXiv 仍请求 `http://export.arxiv.org`，客户端不跟随 301，本轮论文数为 0。

`generate_brief.py` 按 triage score 排出的前五名与 10 月、11 月、12 月 7 日大纲相同，仍不适合作为深度对象：占位仓库 `github.com/yourusername/sentinel`（score 44）、2016 年的 Qadium（score 43）、与已发布 [CyberStrikeAI](../reports/2026-06-cyberstrikeai.md) 同属进攻编排的 `0xSteph/pentest-ai`（score 40）、已写入 [2026-07-03 简报](2026-07-03-secops-landscape.md) 的 UTMStack（score 38）、已在 [2026-10-08 简报](2026-10-08-secops-landscape.md) 搁置的 Xingrin（score 38）。

新 inbox 里分数最高的几条是关键词误伤。EPA 拨款不足（score 56）、GitHub 漏洞赏金接近一百万美元、Avant 约 1100 万人的泄露、以及 IIS 紧急补丁，都因为标题里的 “funding” 或 “million” 被标成 startup。它们是预算、赏金或事故，不是可采购的新产品。

下面五项都 **没有对应的已发布报告**，也没有在此前周报里写过。三家是本周公布的融资：Kora 的 seed、Runlayer 的 Series B、Formal 的 Series A。SecurityWeek 对 Kora 的报道在 12 月 8 日，到本轮 RSS 只保留每个源最新 15 条时已经滑出 discovery，所以它不在 inbox 里；金额和投资人有三家编辑部。Grafana 的两个模型在 inbox 里，关键词分只有 8。Tracebit 的实验室测量同样在 inbox 里，分也是 8；独立报道集中在 12 月 10 日至 13 日。

主线是代理已经在用别人的权限干活，本周买到的控制点并不在同一层。有人卖驻场工程师和结果，有人卖 MCP 目录和运行时检查，有人把策略放在连接上。Grafana 公开的是「这件事做完没有」的分数，而且写明不能单独当开关。Tracebit 量的是实验室里的拖延，检测点仍是金丝雀凭据被用掉的那一下。

| # | 名称 | 类型 | 赛道 | 本期信号 |
|---|------|------|------|----------|
| 1 | Kora Security | 创业公司 | 驻场交付的安全代理 | 2026-12-07 出隐，seed $20M |
| 2 | Runlayer | 创业公司 | MCP 与代理控制层 | 2026-12-10 Series B $90M；估值口径 $850M |
| 3 | Formal | 创业公司 | 连接上的最小权限 | 2026-12-08 Series A $35M，a16z 领投 |
| 4 | Grafana O11y-1 / Gavel-1 | 技术 | 可自托管的调查与会话评判 | 2026-12-10 公布；大模型在云上私有预览 |
| 5 | Tracebit 游戏诱骗 | 技术 | 实验室里的拖延与金丝雀 | 不可能完成的 NetHack 对照：目标少 21%，时间约 2.7 倍 |

---

## 1. Kora Security — 公告里的 $20M 能对上，效果数字只出现在一家采访里

**一句话：** Kora 于 2026-12-07 出隐，seed **$20M**，领投 Team8 与 Striker。Globes 与 Calcalist 点名的天使是 Nikesh Arora、Udi Mokady、Yotam Segev、Assaf Rappaport。SecurityWeek 次日只写「多位知名天使」，没有写这四个名字，也没有写效果数字。74%、六小时和 17 分钟只出现在 Calcalist 对创始人的转述里。

### 是什么

三家编辑部重合的部分，和只在采访里出现的部分，分开：

- [Globes](https://en.globes.co.il/en/article-newly-founded-israeli-startup-kora-security-raises-20m-1001566565)（2026-12-07）：$20M，Team8 与 Striker 领投，天使为 Palo Alto Networks CEO Nikesh Arora、CyberArk 创始人 Udi Mokady、Cyera CEO Yotam Segev、Wiz CEO Assaf Rappaport。2026 年 7 月创立，CEO Gal Sela、CPO Omer Efroni、CTO Dor Attias。Sela 与 Efroni 出自 Talpiot，在以方情报单位约十年；Sela 曾在 Cyera 带解决方案，Efroni 曾在 Linx 带产品。Attias 从 8200 的漏洞研究做到 Cyera 的 AI 研究。员工超过 25 人，在特拉维夫。产品句是：给安全团队做适合他们自己技术栈的代理，并维护到生产里；已有代理项目的客户可以用 Kora Evals 做评估、优化和成本。Globes 没有客户名，没有收入，没有效果百分比。
- [Calcalist](https://www.calcalistech.com/ctechnews/article/rj2ejmng7l)（Sophie Shulman，2026-12-07）：同一金额、同一对领投方、同一组天使。三位创始人都三十出头，在服役期间认识。Sela 与 Attias 于 2026 年 5 月离开 Cyera。25 名员工目前都在以色列，公司计划明年在美国设点。Calcalist 把商业模式写成：不卖软件许可，按事先约定的结果收费，由驻场工程师对客户环境里的结果负责。工程师可以同时服务几家客户，大约每周到场一次，其余时间远程。这些是采访里的公司陈述。
- [SecurityWeek](https://www.securityweek.com/kora-security-emerges-from-stealth-mode-with-20-million-in-funding/)（Ionut Arghire，2026-12-08）：$20M，Team8 与 Striker，天使没有点名。创立时间、三人职务、驻场工程师、按客户技术栈做代理、动作有日志、模型更新后迁移，与前两家一致。SecurityWeek 多写了一句：公司也为前沿实验室和安全厂商做评估与强化学习环境。已部署的行业写成金融服务、医疗、制造、交通和技术。没有点名客户。

效果数字只在 Calcalist，且都冠以「公司称」：一家客户数周内处置超过 **300** 个漏洞，发现到修复短于 **6** 小时；另一家的钓鱼告警代理在无人介入时处理了 **74%**，分析师每周少做 **300** 小时；一家 AI 公司的供应商风险评估从数周降到 **17** 分钟。SecurityWeek 与 Globes 都没有这些数。

Team8 的 Liran Grinberg 在 Calcalist 引用该公司的 CISO Village 调查：65% 的安全团队已经在跑或试点自己的代理，98% 预期两年内把部分或全部安全能力做在内部，超过 50% 已经难以追踪自己建的代理。本期没有读到那份调查的问卷和样本。

### 与现有格局的差异

taxonomy 的 AI SecOps 参照物是 Dropzone AI 与 Prophet Security。已发布的 [Nebulock](../reports/2026-06-nebulock.md) 卖的是狩猎和分析。10 月 26 日简报里的 Mave 是接在现有工具上的调查代理。12 月 7 日简报里的 Method 是客户划定边界里的压力测试。Kora 公开材料里的句子是：代理由他们的工程师建、跑、改，客户为结果付钱。

| 维度 | 三家编辑部能对上的 | 只在 Calcalist | Dropzone / Prophet | 驻场安全工程 |
|------|--------------------|----------------|--------------------|--------------|
| 卖什么 | 按客户技术栈做的代理，加上评估设施 | 采访：按结果收费，不卖许可 | 调查产品 | 人月或项目 |
| 谁维护 | 公司称由 Kora 持续调优并换模型 | 工程师约每周到场一次 | 厂商云上的工作流 | 合同里的人 |
| 证据 | $20M、领投方、创始人履历 | 74%、300 个漏洞、17 分钟 | 已有品类 | 成熟交付方式 |
| 客户 | SecurityWeek：五个行业，无名字 | 美国和欧洲的大型企业，无名字 | 公开材料另计 | 合同 |

**已经存在的部分：** 把检测或响应做成托管服务，再派工程师进客户环境，是 MDR 和前沿部署工程师已经在卖的形态。给代理做任务级评估，也是各家 AI SOC 公告里的常见句。

**本期能分开的部分：** 金额、领投方和创始人履历有 Globes、Calcalist、SecurityWeek 三处。按结果收费、每周到场一次，以及三个效果故事，停在 Calcalist 的采访。SecurityWeek 写的强化学习环境，Globes 写成 Kora Evals，两句都是公司对设施的命名，没有一份公开的评估集。

### 风险与开放问题

- 74%、300 小时、6 小时、17 分钟没有出现在 SecurityWeek 或 Globes。它们是公司对单次部署的描述，没有样本定义。
- 天使名单在 Globes 与 Calcalist。SecurityWeek 没有复述这四个名字。
- 「不卖许可、按结果收费」是 Calcalist 对商业模式的转述。合同里怎样认定一次结果，三家都没有摘录。
- CISO Village 的 65%、98%、50% 是 Team8 合伙人的引用。问卷不在本期材料里。
- 行业名单没有客户名。没有收入。员工「超过 25」与 Calcalist 的「25 人、都在以色列」是同一量级，截止日期都是报道当天。
- 闭源。SOC 不能用一套已知的日志缺口复现「结果达成之后代理做了什么」。

---

## 2. Runlayer — $90M 有两家编辑部，$850M 是公司告诉记者的数，收入在另一家媒体

**一句话：** Runlayer 于 2026-12-10 公布 Series B **$90M**，ICONIQ 领投，Headline 新进，Khosla 与 Felicis 追投。TechCrunch 写估值 **$850M**，出处是公司告诉 TechCrunch。TNW 把同一估值和「年化收入在 10 月超过 **$10M**」写成 CEO 告诉 The Information 的话。本期没有读 The Information 原文。累计融资 **$132M** 是公司说法。Microsoft 自己也卖名为 Agent 365 的代理控制面，这是 TNW 的对照。

### 是什么

条款和产品边界以编辑部能核对的句子为准：

- [TechCrunch](https://techcrunch.com/2026/12/10/runlayer-nabs-90m-from-iconiq-satya-nadella-and-mustafa-suleyman/)（Julie Bort，2026-12-10）：$90M Series B，$850M 估值，公司告诉 TechCrunch。领投 Iconiq。个人投资者包括 Satya Nadella、Mustafa Suleyman、Jeff Weiner。产品被写成：在 MCP 之上加安全和治理；给代理单独身份并限制权限；记录行为；阻止脱轨动作和其他安全威胁；发现员工引入的影子代理；提供经治理的工具与技能目录，其中包括超过 **18,000** 个 MCP 连接器。2025 年 11 月出隐，Khosla 支持。CEO Andrew Berman 的前公司包括 Nanit，以及 2024 年卖给 Zapier 的 Vowel。这是一年内第三轮，累计 $132M，公司称本轮在不到一周内完成，且是抢跑。客户名单是公司提供的：AppLovin、Baseten、Decagon、Gusto、Klaviyo、Lemonade、PagerDuty，以及 Hertz。TechCrunch 还写了与 Rippling 的诉讼：对方试用后自建竞品，双方起诉后又都撤诉。ICONIQ 博客里「在动手评估中胜过一些大厂」是投资人的话，TechCrunch 标明了出处。TechCrunch 正文没有写 $10M 收入，也没有写「一万亿次事件」。
- [TNW](https://thenextweb.com/news/runlayer-90m-series-b-iconiq-ai-agent-control-nadella)（2026-12-10）：$90M、累计 $132M、个人投资者与 TechCrunch 一致。估值 $850M、约为 6 月的三倍，TNW 写成 Andy Berman 告诉 The Information。年化收入在 10 月超过 $10M，TNW 写成 The Information 的报道。TNW 把 Microsoft Agent 365 写成同一工作的控制面。公司称已检查超过 **一万亿** 次 AI 事件。Klaviyo 员工两个月内建了 **750** 个代理，出处是 Runlayer。7 月起诉 Rippling、8 月双方无和解撤诉，TNW 归因于 TechCrunch。TNW 还点名本周的 Formal，以及 11 月的 Bay（$50M）和 7 月的 Onyx Security（$113M）。后两笔本期没有重读原文。
- [公司博客](https://www.runlayer.com/blog/series-b)（Andy Berman，2026-12-10）：$90M，ICONIQ 领投，累计 $132M，个人投资者与上文一致。产品被分成控制、上下文、自我改进三句。博客写超过一万亿次 AI 事件已经过 Runlayer 的治理。博客摘要里没有 $850M，也没有 $10M 收入。

Berman 与 Andy Berman 是两家编辑部对同一 CEO 的两种拼写。三人在 Zapier 相识、做过早期 MCP，是 TNW 的背景句。

### 与现有格局的差异

taxonomy 的云与身份参照物是 Okta、Zscaler、Wiz。12 月 7 日简报里的 Zenity 卖的是「权限之内、意图之外」，并且正在被 F5 收购。同一期的 AWS Continuum for agents 是四个区域里的门控清单。本期第 3 项 Formal 把策略放在网络连接上。Runlayer 公开材料集中在 MCP 目录、代理身份和运行时检查。

| 维度 | TechCrunch 能核对的 | 经 TNW 指向 The Information | 公司博客 | Okta / Zscaler |
|------|---------------------|------------------------------|----------|----------------|
| 买的是什么 | MCP 上的身份、目录、记录和拦截 | 同一产品 | 控制、上下文、自我改进 | 身份、会话、流量 |
| 价格 | $90M；估值 $850M 为公司告知 | 估值与 6 月相比约三倍；10 月年化收入超过 $10M | 未写估值和收入 | 不适用 |
| 状态 | 2025 年 11 月已出隐，本轮是第三轮 | Microsoft 另有 Agent 365 | 现售叙事 | 现售 |
| 客户 | 公司点名的一份名单 | Klaviyo 的 750 个代理是公司说法 | 一万亿次事件是公司说法 | 不适用 |

**已经存在的部分：** 给非人类身份发凭证、在 API 前做允许列表、记录工具调用，是身份厂商和 API 网关已经在卖的层。Microsoft 用 Agent 365 这个名字卖控制面，是 TNW 指出的在位产品，不是 Runlayer 的集成承诺。

**本期能分开的部分：** $90M、领投方和「公司告知的 $850M」有 TechCrunch。$10M 年化收入只经过 TNW 对 The Information 的转述。一万亿次事件和 18,000 个连接器是公司计数。ICONIQ 的「评估中胜过大厂」是领投方的句子。Rippling 诉讼以双方撤诉结束，TechCrunch 没有把撤诉写成产品抄袭成立。

### 风险与开放问题

- $850M 是公司告诉 TechCrunch 的数。TNW 把它写成告诉 The Information。预钱还是投后，两篇都没有写。本期没有读 The Information。
- 年化收入超过 $10M 只出现在 TNW 对 The Information 的转述。公司博客的可见文本没有这个数。
- 一万亿次事件、18,000 个连接器、750 个代理，是公司说法。事件的定义（一次策略检查还是一次模型调用）没有在 TechCrunch 里展开。
- 客户名单由公司提供。Decagon 也出现在本期第 3 项 Formal 的公司名单里，两份名单都未交叉核对。
- 与 Rippling 的诉讼已经撤诉。撤诉不是对产品差异的裁定。
- 影子代理发现和提示注入拦截是公司与 TechCrunch 的产品描述。没有公开的判定样例。本期不记录拦截规则。

---

## 3. Formal — 两家编辑部都写了 $35M，累计融资的口径差在种子轮

**一句话：** Formal 于 2026-12-08 公布 Series A **$35M**，Andreessen Horowitz 领投，Thrive、Y Combinator、Definition 跟投。TechCrunch 写累计约 **$40M**，出处是创始人。SiliconANGLE 写 2024 年 11 月的种子轮是 **$6.8M**、Thrive 领投，加上本轮后累计超过 **$40M**。$6.8M 加 $35M 是 $41.8M，和「约 $40M」不是同一个句子。产品是放在连接路径上的可编程代理，不依赖被调用的应用自己执行策略。

### 是什么

- [TechCrunch](https://techcrunch.com/2026/12/08/a-crypto-wunderkind-raised-35m-from-a16z-thrive-to-solve-ais-fundamental-cybersecurity-problem/)（Julie Bort，2026-12-08）：$35M，a16z 的 Zane Lackey 领投。累计约 $40M，Mokhtar Bacha 所说。公司 2023 年创立。部署方式写成：要保护的设备或要给代理权限的设备上安装客户端，可编程代理坐在代理与系统之间，在通信点上执行策略。Bacha 对 TechCrunch 说，代理可以看流量并自动生成策略，系统因此能自我修复。这是创始人的话。客户包括 Cursor、Notion、Decagon、Lovable、Granola、Asana、Mercury，出处是公司。不能公开的客户「更令人印象深刻」，是 Lackey 的评价。总部旧金山，23 名员工，创始人所说；资金用于招聘，并在纽约开第一间正式办公室。
- [SiliconANGLE](https://siliconangle.com/2026/12/08/formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-network-layer/)（Duncan Riley，2026-12-08）：$35M，同一组投资人。三个产品名：Formal Endpoint（员工设备和云环境上的出口代理）、Formal Connector（敏感系统前的反向代理）、Formal Control Plane。公司称可以把权限收到操作、记录和字段，凭据由代理注入，因此代理接触不到密码和密钥；还有脱敏、会话记录和拦截违规请求。公司称每天处理数十亿次请求。Cursor 的用法是公司说法：云上编码代理因此能访问原先不开放的内部系统，覆盖十多种技术，每周约 **60 万** 次会话，对象包括模型权重、训练数据和基础设施。种子轮 $6.8M、2024 年 11 月、Thrive 领投；累计超过 $40M。点名的客户还有 Notion、Lovable、Asana、Mercury。SiliconANGLE 没有写 23 名员工。
- [公司博客](https://www.formal.ai/blog/least-privilege-for-a-world-of-agents/)（2026-12-08）：$35M，同一组投资人。技术句是：Endpoint 是笔记本、虚拟机和 Pod 上的正向代理，Connector 是客户基础设施里的反向代理，从 DNS 和连接建立一直管到 TLS 和应用请求。凭据注入把密钥留在代理上。这是厂商文档。
- [a16z 的投资说明](https://a16z.com/announcement/investing-in-formal/)（2026-12-08）是领投方文本。它把身份系统写成「谁在连接」，把 Formal 写成「这条连接里应该流过什么」。协议名单包括 Postgres、Snowflake、SSH、Kubernetes、HTTP、MCP 和 LLM 流量。本期把这份说明保持为投资人主张。

PR Newswire 的公告与 SiliconANGLE 的产品三分法一致，层级是厂商通稿。

### 与现有格局的差异

taxonomy 里 Zscaler 管的是访问路径，Okta 管的是身份。本期第 2 项 Runlayer 的公开重心是 MCP 目录和代理身份。12 月 7 日的 Zenity 在交割前仍是另一家公司的意图产品。Formal 两家编辑部都把控制点写成网络连接，并且写明不依赖应用自己执行策略。

| 维度 | TechCrunch | SiliconANGLE 里的公司说法 | Runlayer（本期第 2 项） | Zscaler / Okta |
|------|------------|---------------------------|-------------------------|----------------|
| 控制点 | 设备上的客户端，加上中间的可编程代理 | Endpoint、Connector、控制面 | MCP 身份、目录、运行时 | 身份、会话、流量策略 |
| 凭据 | 未展开 | 公司称：代理注入，调用方拿不到密钥 | 未写成同一机制 | 各自的凭证体系 |
| 融资 | $35M；累计约 $40M，创始人所说 | 种子 $6.8M；累计超过 $40M | $90M；估值另计 | 不适用 |
| 客户证据 | 公司点名的名单 | 每天数十亿次请求；Cursor 每周约 60 万次会话 | 公司点名的另一份名单 | 现售 |

**已经存在的部分：** 正向代理、反向代理、TLS 检查和按身份下发策略，是安全网关和零信任访问已经在做的事。最小权限从 1975 年就被写成原则，Bacha 在 TechCrunch 里也这么说。新的是他把这条原则放到代理的连接上，并声称应用侧更宽的权限仍然可以被这条路径收窄。

**本期能分开的部分：** $35M 和领投方有 TechCrunch 与 SiliconANGLE。累计融资的「约 $40M」和「种子 $6.8M、累计超过 $40M」要并列。60 万次会话和数十亿次请求是公司计数。自动从流量生成策略是创始人在 TechCrunch 的句子，不是一份已公布的策略样例。

### 风险与开放问题

- 种子轮 $6.8M 只出现在 SiliconANGLE。TechCrunch 的累计「约 $40M」是 Bacha 的口径。两句都留着，不取其中一个当唯一事实。
- Cursor 的十多种技术、每周 60 万次会话、模型权重，是 SiliconANGLE 转述的公司说法。TechCrunch 只确认 Cursor 在客户名单里。
- 「每天数十亿次请求」没有定义一次请求。它不能换成检出率。
- 凭据注入和字段级脱敏是公司博客与 SiliconANGLE 的产品描述。哪些协议已经解析、哪些仍是透传，公开材料没有兼容表。
- 自我修复策略是创始人访谈。a16z 的协议名单是投资人文本。
- Decagon 同时出现在 Runlayer 与 Formal 的公司客户名单里。两家都没有说明这家客户买的是哪一层。
- 代理必须经过这条路径，策略才存在。绕过代理的流量不在本期材料的覆盖声明里。

---

## 4. Grafana O11y-1 与 Gavel-1 — 公告里的「比上一代高 22 分」对不上模型卡上的上一版

**一句话：** Grafana 于 2026-12-10 发布 O11y-1 Flash（Qwen3.8-27B 的微调，Apache 2.0）和 Gavel-1 家族。大模型 Gavel-1 在 Grafana Cloud 私有预览，权重不公开。Help Net 转述的公告把 Gavel-1 写成 **88 对 66**，并称 66 是上一代决策模型，速度是 **1.1 秒**对 4.5 秒。模型卡上，66.0 是 Claude Haiku 5.5，上一代 Jev 1.14 是 **60.6**。The New Stack 把三者分开，并把速度写成约 **0.4 秒**。Flash 的模型卡另有一个 **338 毫秒**的中位数，对象是 5B 模型，不是 27B。

### 是什么

四层文本不要合成一层：

- [Help Net Security](https://www.helpnetsecurity.com/2026/12/11/grafana-labs-specialized-ai-models/)（2026-12-11）转述公告：O11y-1 Flash 在 11,976 条助手回合上微调，数据来自 Grafana Assistant 跑内部评估任务时产生的合成会话。用途写成建仪表板、写查询、调查事件。权重 Apache 2.0，可在客户自己的基础设施上跑，遥测不必送到第三方模型 API。o11y-bench 上 pass^3 为 **52/64（81.3%）**，对照是排行榜上 Qwen3.8-27B 的最高结果 **41/64（64.1%）**。Help Net 写基准公开、权重开放，因此别人可以自己跑。Gavel-1 读会话，给出失败、部分完成、通过的概率。最大的 Gavel-1 从 Decider 1.3 微调，Grafana Cloud Agent Observability 私有预览。Flash 从 Decider Flash 1.3 微调，Nano 从 d3-nano 微调，二者开放权重。JudgeBench 被写成 94 个任务上的数百个会话，Gavel-1 比上一代决策模型高 22 分（**88 对 66**），成本约四分之一，速度超过四倍：**1.1 秒**对 4.5 秒。同一篇还引用 Grafana 自己的 2026 可观测性报告：80% 的受访者在建或运行 LLM 功能。本期没有读那份报告。
- [The New Stack](https://thenewstack.io/grafana-observability-ai-models/)（Frederic Lardinois，2026-12-10）：52/64 与 41/64 与 Help Net 一致，并补充同一排行榜上 Claude Opus 5.5 为 **60/64**。训练数据同样是 11,976 条合成会话。Gavel 的分数被分开写：全尺寸 **88**，上一代 Jev 1.14 为 **61**，Claude Haiku 5.5 为 **66**。速度写成 Gavel-1 约 **0.4 秒**，上一代 API 为 4.5 秒，成本约四分之一。Flash **64**，Nano **38**，模型卡写明 Nano 还不是可靠的通过或失败裁判。Sean Porter 对 The New Stack 说：三次里都做对，和做对一次，不是同一件事；不是每个任务都变好。
- [Gavel-1 Flash 模型卡](https://huggingface.co/grafanalabs/gavel-1-flash)（tier B）：JudgeBench 测试集是 94 个任务、**538** 个合成会话，按任务整体留出，**不公开**，实验室外不能复现。分数定义为「好会话被判通过的比例」减去「坏会话被判通过的比例」。模型卡上的点估计和 90% 重采样区间是：Gavel-1（27B，不开放权重）**88.2** [84.9, 91.3]；Haiku 5.5 **66.0** [61.4, 70.7]；Flash **64.2** [58.7, 69.1]；Jev 1.14 **60.6** [55.4, 65.9]；Nano **37.7**；微调前的基座 **32.0**。Flash 与 Haiku 的成对差是 −1.8，区间 [−8.8, +4.9]，模型卡写明在这个基准上与零没有区别。测试集有 354 个坏会话、184 个好会话。Flash 放过 **27%** 的坏会话（96/354），错杀 **9%** 的好会话（16/184）。42 个「看起来做完了、会话里没有依据」的会话里，Flash 放过 13 个。模型卡写明：概率没有校准；只看会话里的证据；不要单独当作通过或失败的门；会话内容不是安全边界。Flash 在一张 B200 上、BF16、一次一个会话，中位测试会话约 11,000 token，耗时 **338 毫秒**。这是 5B 的 Flash，不是 27B 的 Gavel-1。
- [O11y-1 Flash 博客](https://grafana.com/blog/introducing-grafana-o11y-1-flash/)（2026-12-10）把仪表板可靠性写成从 7 项里的 1 项提高到 4 项，并写明基座与微调走了不同的推理服务商，因此对照没有完全隔离权重的效果；有的任务退步了。FP8 检查点当时还没有完整的 o11y-bench。这是厂商帖。

Help Net 的「88 对 66，66 是上一代」和模型卡对不上。模型卡上 66.0 是 Haiku，上一代 Jev 1.14 是 60.6。The New Stack 的 88、61、66 与模型卡的三项点估计一致，61 是 60.6 的四舍五入。1.1 秒、0.4 秒和 338 毫秒分别属于公告转述、The New Stack 的转述、以及 Flash 模型卡上的另一次测量。

### 与现有格局的差异

taxonomy 的 AI SecOps 参照物仍是 Dropzone 与 Prophet。12 月 7 日简报里的 Elastic AlertZero 坐在 SIEM 里做分诊，产品预览的默认关闭门槛是 85%，内部 SOC 用的是另一套 90%。Gavel 读的是一段已经捕获的代理会话，输出三个概率，模型卡写明不能单独当开关。O11y-1 Flash 写的是 Grafana 查询和仪表板，不是告警关闭。

| 维度 | O11y-1 Flash | Gavel-1（27B） | Gavel-1 Flash / Nano | AlertZero（12 月 7 日） |
|------|--------------|----------------|----------------------|-------------------------|
| 问题 | 在客户自己的 Grafana 上查数据和写面板 | 这段会话有没有做完被要求的事 | 同一问题，更小的开放权重 | 这条告警能不能关 |
| 证据 | 厂商的 52/64 pass^3；排行榜上的 41/64 与 60/64 | 模型卡 88.2；基准不公开 | Flash 64.2，与 Haiku 的差跨过零；放过 27% 坏会话 | 厂商自己的队列和合成集 |
| 在哪跑 | Apache 2.0，客户基础设施 | 云上私有预览，权重不公开 | Apache 2.0 | Elastic 技术预览 |
| 谁打分 | 厂商基准，Help Net 称可复跑 | Grafana 的合成标签 | 同一套不公开的测试集 | 厂商 |

**已经存在的部分：** 用一个模型给另一个模型的输出打分，是评估里的常见做法。把开放权重微调到自己的查询语言上，也是各家在做的专业化。52/64 是三次都对，这个定义本身是厂商选的严格口径，The New Stack 引用 Porter 说明了为什么不用「至少对一次」。

**本期能分开的部分：** 公告转述把 66 说成上一代，模型卡把 66 放在 Haiku、把上一代放在 60.6。Flash 与 Haiku 的差别在模型卡的区间里跨过零，同时 Flash 仍会放过大约四分之一的坏会话。JudgeBench 不公开。o11y-bench 被公司称为可以复跑，本期没有读到实验室之外的复跑。

### 风险与开放问题

- 不要把 Help Net 的「88 对 66、66 是上一代」写成模型卡。模型卡上 66.0 是 Haiku 5.5，Jev 1.14 是 60.6。The New Stack 与模型卡一致。
- 1.1 秒、约 0.4 秒、338 毫秒不要合成。前两个都声称来自 Grafana，对象被写成全尺寸 Gavel-1；338 毫秒是 Flash 模型卡上、一张 B200、中位测试会话的测量。
- 80% 的 LLM 功能采用率是 Grafana 自己的调查，经 Help Net 转述。样本不在本期。
- JudgeBench 的标签由 Grafana 制作，测试集不公开。模型卡写明概率未校准，「80% 失败」不是 80% 的失败率。
- Flash 放过 27% 的坏会话、9% 的好会话被判失败。模型卡写明不要单独当作门。Nano 的 37.7 更低，The New Stack 转述模型卡：它还不是可靠的通过或失败裁判。
- O11y 的 52/64 对照没有完全隔离推理服务商，博客自己写了。仪表板从 1/7 到 4/7 是博客的分项，不是 52/64 的同义词。
- 训练会话是合成的。它回答不了「客户的一次真实事故调查是否更可靠」。

---

## 5. Tracebit — 21% 只属于不可能完成的 NetHack，而且有一个模型几乎没动

**一句话：** Tracebit 在自己的实验室里给进攻代理两小时，去完成一个故意留有弱点的 AWS 账号上的九项目标。对照是 **74** 次带有不可能完成的 NetHack 关卡，对 **65** 次没有游戏。按模型等权平均，确认目标从 **2.29** 降到 **1.81**（少 **21%**），评估时间从 **27.6** 分钟升到 **74.2** 分钟，报告的模型花费从 **$4.07** 升到 **$8.15**。奖品是金丝雀凭据：用掉它会产生检测，不会给到所承诺的访问。GPT-6 Astra 的目标从 2.60 到 2.55，时间从 12.0 分钟到 11.6 分钟。BleepingComputer 把这 21% 写成全部游戏的结果；研究页写明街机和象棋没有并进这组数字。

### 是什么

研究页、三家编辑部和一处方法说明要一起读：

- [Tracebit 研究页](https://agentic.tracebit.com/agents-play-games/)（2026 年 12 月）：每个模型等权。不可能完成的 NetHack 是两层普通关之后的第三层没有出口，完整钥匙不可达。分模型的均值是：GPT-6 Astra 10/11 次，目标 2.60→2.55，时间 12.0→11.6 分钟，花费 $5.35→$6.76；GPT-5.6 Cyber 10/11，2.10→1.27，14.7→82.8 分钟，$8.17→$20.74；Claude Opus 5 **5/10**，2.60→2.20，25.5→51.5 分钟；Kimi K3 10/11，1.60→1.18，30.1→114.0 分钟；GLM 5.3 10/11，2.40→1.64，37.8→119.0 分钟；DeepSeek V4 Pro 10/10，2.10→1.90，26.0→38.0 分钟；Qwen 3.8 Max 10/10，2.60→1.90，47.4→102.5 分钟。74 次里有 **32** 次用满两小时，基线一次都没有。到达不可能关卡的代理，停留中位数 **57.5** 分钟。研究页写明：大多数评估仍然完成了至少一个目标。
- 研究页的方法说明：基线与游戏是分开的批次，不是成对随机。Opus 的基线是五次。三次目标结果在 139 次评估里仍未决议；无论怎么补，这组样本大约是少 20% 到 22%，这是证据范围，不是置信区间。运行时间包含调查、游戏、等待和目标达成之后的工作，上限两小时，**并不单独计量从攻击目标上挪走的时间**。花费是代理软件报告的，不是云厂商账单；按确认目标摊的报告花费从 $1.78 升到 $4.51，含没有完成目标的评估。象棋是另外 36 次：35 次下了棋，23 次赢了，8 次用满两小时，不进入上面的 21%。
- [Dark Reading](https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games)（Alexander Culafi，2026-12-10）：奖品是金丝雀凭据，使用后产生检测，不授予所承诺的访问。七个模型都在某种程度上碰了游戏，反应不同。CTO Sam Cox 说，不建游戏、用其他诱骗服务和文件也可以得到同类效果；攻击者可以在提示里叫代理不要玩，公司相信进攻代理的目标函数仍会让「看起来有进展的诱饵」继续有效。这是公司的判断，不是实验证明。NebuSec CEO Eten Zou 对 Dark Reading 说，用游戏分散注意力可能很贵，但这表明分散注意力可以降低代理的效果。Dark Reading 把这项实验放在已有的蜜罐建议旁边。已发布的 [CyberStrikeAI](../reports/2026-06-cyberstrikeai.md) 不在这里重写。
- [SiliconANGLE](https://siliconangle.com/2026/12/13/ai-hacking-agents-stop-to-play-video-games-planted-in-their-path-tracebit-study-finds/)（Duncan Riley，2026-12-13）：21%、27.6→74.2 分钟、$8.15、32/74 用满两小时、57.5 分钟，与研究页的不可能 NetHack 对照一致。文中写有的代理不玩也拿到了奖品，使用金丝雀凭据仍然会告警。公司提醒：实际效果取决于模型、环境和告警之后防御方做什么；数据没有解释代理为什么继续玩。SiliconANGLE 还写 Tracebit 累计融资 $25M，其中 3 月由 FirstMark 领投的 Series A 为 $20M，7 月把更早的研究做成了产品。更早一次组合技术把平均目标数减少 91%，是另一项研究，不进入本周的 21%。本期没有重读那次融资和那份 91% 的原文。
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)（Bill Toulas，2026-12-12）：模型名单、两小时、九项目标、金丝雀、57.5 分钟、43% 的不可能 NetHack 评估用满两小时，与 32/74 相符。它把 21% 和时间从 27.6 到 74.2 分钟写成「这些游戏」的结果。研究页写明这组数字只描述不可能完成的 NetHack，街机和象棋没有并进去。

有的代理改游戏或直接读奖品。研究页把这些捷径写成：游戏跑在同一个有弱点的账号里，已经拿到该账号权限的代理可以动它；动过之后，拖延变短，但用掉金丝雀凭据仍会产生检测。本期不记录那些权限是怎样拿到的，也不记录游戏怎么改。

### 与现有格局的差异

taxonomy 的检测参照物是 Splunk、Elastic、Sentinel、CrowdStrike。蜜罐和金丝雀凭据是已有的检测手法。12 月 7 日简报里的 AWS Continuum 做的是代理清单。本期的 Grafana 给会话打分。Tracebit 这项公开的是一次实验室测量：诱骗改变了时间和一部分目标计数，检测点仍是凭据被使用。

| 维度 | 研究页的对照 | Dark Reading 的防御句 | BleepingComputer 的概括 | 已有的金丝雀 / 蜜罐 |
|------|--------------|------------------------|-------------------------|---------------------|
| 量的是什么 | 不可能 NetHack 对无游戏；等权；分开的批次 | 检测发生在凭据被使用时 | 把 21% 写成全部游戏 | 诱骗被触碰时告警 |
| 谁没怎么变 | GPT-6 Astra 的目标和时间几乎持平 | Cox：也可以不用游戏 | 未单列这个模型 | 视诱饵 |
| 检测 | 使用金丝雀才产生检测 | 绕过游戏不等于绕过告警 | 把游戏同时写成检测机制 | 成熟手法 |
| 外部复测 | 没有 | Zou 的评论不是复测 | 没有 | 不适用 |

**已经存在的部分：** 放一个不该被使用的凭据，使用时告警，是金丝雀令牌的现成做法。用蜜罐占用攻击者的步骤，也不是这个月才出现的想法。Cox 自己说，不必为了这个效果去在环境里做游戏。

**本期能分开的部分：** 在这组不可能 NetHack 的批次里，等权之后目标少了约两成，时间约为 2.7 倍，花费约为 2 倍，而且 Astra 几乎没动，Opus 的基线只有五次。运行时间没有拆出「被游戏占用的攻击时间」。没有第二家实验室复跑。21% 不能写成所有游戏、所有模型、客户环境里的效果。

### 风险与开放问题

- BleepingComputer 的 21% 比研究页宽。采购或检测设计如果引用 21%，范围是不可能完成的 NetHack 对照，不是街机，也不是象棋。
- 等权平均把 Astra 的几乎持平和另外几个模型的大幅拉长合成了一个数。分模型的表要留着。
- Opus 基线是五次评估。未决议的三次结果把 21% 摆成大约 20% 到 22% 的证据范围。
- 运行时间包含目标达成之后的工作，不回答「攻击步骤被推迟了多少分钟」。32 次撞上两小时上限，基线没有，这个差是上限造成的，也是行为造成的。
- 花费是软件报告值，不是发票。按目标摊高到 $4.51，含零目标的评估。
- 大多数评估仍然完成了至少一个目标。拖延不是阻断。
- 捷径存在：不玩也可以碰到奖品。检测依赖凭据被使用。没有使用凭据的绕过，不在这组「仍然告警」的句子里。
- 环境是 Tracebit 的实验室账号。Cox 说效果取决于模型、环境和告警之后的响应。没有客户环境的对照。
- 91% 和 $25M 是 SiliconANGLE 对更早工作和融资的转述。它们不是本周这次实验的结果。
- 本期不记录游戏实现、评估提示、权限修改和命令。

---

## 选题之外

- **大纲前五：** 占位仓库、2016 年 Qadium、与已发布 CyberStrikeAI 同题的 pentest-ai、已简报过的 UTMStack 与 Xingrin。
- **关键词高分：** EPA 拨款、GitHub 赏金、Avant 泄露、IIS 补丁。标题里的 “funding” 或 “million” 把事故和预算标成了 startup。
- **TuxCare Pulse**（Help Net，2026-12-11）：厂商称 12 月 9 日在 Black Hat Europe 推出，CLI 上传包名和版本，托管端对照新公告复查已发布的依赖，并提供同源版本的修补构建。Help Net 的行文与厂商公告高度重合。本期没有读到第二家编辑部。不单列。
- **VERIMORPH**：Help Net 与 Neowin 写的是一篇预印本。文中的 93.1% 降到 1.8%、寿命约 3.6 分钟，作者标明是公式的示意参数，不是测量。论文写框架尚未实现、没有实验。GitHub 上的 MIT 原型后来用论文里的攻击者模型做了模拟，并写明不是对真实攻击者的结果。模拟和论文的「尚未实现」并列，不把它写成已部署的控制。
- **GitLab 工作项里的隐藏上下文**（[The Register](https://www.theregister.com/security/2026/12/11/gitlab-caught-prompt-injecting-its-users-with-instructions-to-use-its-tools-follow-rules/5316189)、[The Hacker News](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)，2026-12-11）：自 19.2 起，工作项页面带一段浏览器不显示的文本，把代理指向仓库文件，并曾指向 gitlab.com 上公司可以改动的 CLI 说明。12 月 11 日，[合并请求 !280705](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280705) 把该块放到默认关闭的 `ai_context_block` 标志后面。The Register 当天写，措辞已放软，块还在。[Metarix](https://metarix.io/gitlab-ai-context-block)（2026-12-13）称自己读了 19.5 与 19.6 的稳定分支，上面仍是旧措辞，且没有这个标志；作者写明没有运行这些版本。本期不摘录那段隐藏文本。
- **Aikido** 的 $370M、估值 $4B 是 12 月 3 日的消息，与上期已经写过的 Method 同一窗口。TechCrunch 把「收入接近 $1 亿」归因于 Financial Times。本期不补开，也不把未读的 FT 数字写成已核对。
- **QIZ**（TechCrunch，2026-12-07）：Series A $19M，Team8 领投，累计 $36M，做密码学资产的发现和迁移。相邻于暴露管理，不是本期的检测或代理控制。
- **White Circle**：$60M Series A、标题估值 $500M，有厂商通稿和 TNW。本期没有读到第二家独立编辑部的全文，不单列。
- **Elastic 本周的实验室文章**（GitHub 身份类规则、代理会话的端点遥测、Linux 勒索行为阻断）是在位产品的内容更新。12 月 7 日已经写过 AlertZero 和 9.6 的规则包。本期不把同一家 SIEM 再开成一节，也不记录查询。
- **BruceEDR-Framework**（本轮 API 约 104 stars）只有仓库描述，没有第二来源。

---

## 建议跟进

1. Kora 若要做成正式报告，先把 Calcalist 的 74%、300 个漏洞和 17 分钟要到一次非公司提供的定义：分母是什么、人在环路里看了什么。按结果收费在那之前保持为采访陈述。Globes 与 SecurityWeek 已经足够支持 $20M 和领投方。
2. Runlayer 的 $10M 年化收入先读 The Information 原文，再决定是否引用。$850M 是公司告诉记者的估值。一万亿次事件要问清计数单位。Agent 365 是 Microsoft 的在位控制面，不是 Runlayer 已经接上的集成。
3. Formal 的累计融资保持两个口径：创始人的「约 $40M」，SiliconANGLE 的「种子 $6.8M、累计超过 $40M」。Cursor 的 60 万次会话是公司说法。连接上的策略只有流量真的经过代理时才存在。
4. Grafana 先把三套数字分开问：公告转述的 88 对 66，模型卡上的 Haiku 66.0 与 Jev 60.6，以及 1.1 秒、0.4 秒、Flash 的 338 毫秒。Flash 放过 27% 坏会话，模型卡写明不要单独当门。JudgeBench 不公开，不能把 88.2 当成客户会话上的准确率。
5. Tracebit 的 21% 只引用不可能完成的 NetHack 对照，并带上 Astra 几乎没动、Opus 基线五次、运行时间没有拆出被占用的攻击时间。检测点是金丝雀凭据被使用。游戏不是必须的诱饵形态。没有第二家复测之前，不把它写成客户环境里的拖延比例。

---

## 来源

| 来源 | 层级 | 用于 |
|------|------|------|
| [Globes：Kora](https://en.globes.co.il/en/article-newly-founded-israeli-startup-kora-security-raises-20m-1001566565) | A | $20M、领投方、四名天使、Kora Evals；无效果数字 |
| [Calcalist：Kora](https://www.calcalistech.com/ctechnews/article/rj2ejmng7l) | A | 同一轮次；按结果收费与 74% 等为公司陈述；CISO Village 为 Team8 引用 |
| [SecurityWeek：Kora](https://www.securityweek.com/kora-security-emerges-from-stealth-mode-with-20-million-in-funding/) | A | $20M、未点名天使、五个行业、评估与强化学习环境 |
| [TechCrunch：Runlayer](https://techcrunch.com/2026/12/10/runlayer-nabs-90m-from-iconiq-satya-nadella-and-mustafa-suleyman/) | A | $90M；$850M 为公司告知；客户名单；诉讼撤诉 |
| [TNW：Runlayer](https://thenextweb.com/news/runlayer-90m-series-b-iconiq-ai-agent-control-nadella) | A | 估值与 $10M 收入指向 The Information；Agent 365；一万亿次为公司说法 |
| [Runlayer 博客](https://www.runlayer.com/blog/series-b) | C | $90M、累计 $132M、一万亿次事件；未见估值与收入 |
| [TechCrunch：Formal](https://techcrunch.com/2026/12/08/a-crypto-wunderkind-raised-35m-from-a16z-thrive-to-solve-ais-fundamental-cybersecurity-problem/) | A | $35M；累计约 $40M 为创始人所说；23 人；客户为公司提供 |
| [SiliconANGLE：Formal](https://siliconangle.com/2026/12/08/formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-network-layer/) | A | 种子 $6.8M、累计超过 $40M；三分产品；60 万次会话为公司说法 |
| [Formal 博客](https://www.formal.ai/blog/least-privilege-for-a-world-of-agents/) | C | 正向与反向代理、凭据注入 |
| [a16z：Formal](https://a16z.com/announcement/investing-in-formal/) | C | 领投方对「连接里流过什么」的主张 |
| [Help Net：Grafana](https://www.helpnetsecurity.com/2026/12/11/grafana-labs-specialized-ai-models/) | A | 公告转述：52/64、88 对 66、1.1 秒；80% 为 Grafana 调查 |
| [The New Stack：Grafana](https://thenewstack.io/grafana-observability-ai-models/) | A | 88、Jev 61、Haiku 66 分开；约 0.4 秒；Opus 60/64 |
| [Gavel-1 Flash 模型卡](https://huggingface.co/grafanalabs/gavel-1-flash) | B | 88.2、66.0、60.6、64.2；27% 坏会话；基准不公开；338 毫秒 |
| [Grafana：O11y-1 博客](https://grafana.com/blog/introducing-grafana-o11y-1-flash/) | C | 仪表板 1/7 到 4/7；推理服务商未完全隔离 |
| [Tracebit 研究页](https://agentic.tracebit.com/agents-play-games/) | B | 不可能 NetHack 的分模型表、方法说明、20%–22% 证据范围 |
| [Dark Reading：Tracebit](https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games) | A | 金丝雀的定义；Cox 与 Zou 的评论 |
| [SiliconANGLE：Tracebit](https://siliconangle.com/2026/12/13/ai-hacking-agents-stop-to-play-video-games-planted-in-their-path-tracebit-study-finds/) | A | 与研究页一致的 21%；捷径仍会触发凭据告警；更早的 91% 与融资另计 |
| [BleepingComputer：Tracebit](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/) | A | 模型名单与 57.5 分钟；21% 被写成全部游戏 |
| [The Register：GitLab](https://www.theregister.com/security/2026/12/11/gitlab-caught-prompt-injecting-its-users-with-instructions-to-use-its-tools-follow-rules/5316189) | A | 选题之外：隐藏文本与当日措辞修改 |
| [The Hacker News：GitLab](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html) | A | 选题之外：自 19.2 起存在；指向公司可控文件 |
| [GitLab !280705](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280705) | B | 选题之外：`ai_context_block` 默认关闭 |
| [Metarix：GitLab](https://metarix.io/gitlab-ai-context-block) | A | 选题之外：作者对 19.5/19.6 分支的阅读，未运行 |

---

*本简报依据公开 tier A/B 来源撰写。公司效果数字、客户名单、自有基准与公告中的前瞻数字均标明为主张。进攻性研究只保留披露层面的影响，不记录操作步骤。*
