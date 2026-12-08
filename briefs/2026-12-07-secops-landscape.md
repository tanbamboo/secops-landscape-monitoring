# SecOps Landscape 每周简报

**日期：** 2026-12-07（周一；discovery 于 2026-12-06 23:04 UTC 运行）  
**来源：** `python scripts/discover.py` 当日 inbox、`python scripts/generate_brief.py --write` 大纲、`topics/registry.yaml` 未发布候选、`reports/INDEX.md`、当周独立报道与项目文档  
**本期深度介绍：** 5 项（2 家创业公司或创业公司交易 + 1 个开源检测内容库 + 2 项在位平台的代理安全发布）

---

## 本周概览

本周 discovery 新增 **116** 条 inbox，跳过 **261** 条重复。RSS 取回 245 条；GitHub 92 个仓库；Hacker News 40 条全部是已有条目，没有新进 inbox。Reddit r/blueteamsec 的 RSS 为空。arXiv 仍请求 `http://export.arxiv.org`，客户端不跟随 301，本轮论文数为 0。

`generate_brief.py` 按 triage score 排出的前五名与 10 月、11 月大纲相同，仍不适合作为深度对象：占位仓库 `github.com/yourusername/sentinel`（score 44）、2016 年的 Qadium（score 43）、与已发布 [CyberStrikeAI](../reports/2026-06-cyberstrikeai.md) 同属进攻编排的 `0xSteph/pentest-ai`（score 40）、已写入 [2026-07-03 简报](2026-07-03-secops-landscape.md) 的 UTMStack（score 38）、已在 [2026-10-08 简报](2026-10-08-secops-landscape.md) 搁置的 Xingrin（score 38）。

新 inbox 里分数最高的技术条目是 ThreatDefence 的检测内容库（score 72）。同一分数带上，Method Security 的 Series B 和 F5 收购 Zenity 都是公司事件；Foxconn、CODESYS、Meta 广告和供水系统几条是因为标题里的 “million” 或 “funding” 被标成 startup，它们是事故或政策，不是可采购的新产品。0security（score 48）和 secfoo（score 32）星数高，公开材料还不能把产品边界说稳，放在文末。Elastic 与 AWS 的关键词分不高，但本周有独立报道，写的是在位平台怎么处理代理。下面五项都 **没有对应的已发布报告**。10 月 12 日简报只在选题之外记过 Zenity 的一次云上披露，没有写这家公司，也没有这笔交易。

主线是：代理已经带着员工的权限在行动。有人卖在客户控制下的压力测试，有人买「意图」这一层，有人把检测内容做成多后端的开源包，两家在位平台则把清点和分诊放进自己的控制面。协议和预览都还不是客户环境里已经合成的架构。

| # | 名称 | 类型 | 赛道 | 本期信号 |
|---|------|------|------|----------|
| 1 | Method Security | 创业公司 | 受限环境里的受控压力测试 | 2026-12-03 公布 Series B $140M；估值口径 $1.4B |
| 2 | Zenity / F5 | 创业公司交易 | 代理意图与边界 | 2026-12-03 签署购买协议；8-K 对价约 $700M |
| 3 | Agentic Attack Detections | 技术 | 代理进攻框架的检测内容 | 2026-12-06 发布 2.14.0；MIT |
| 4 | Elastic AlertZero | 在位产品 | SIEM 内的分诊与自动关闭 | 9.6 技术预览；内部 SOC 另有一套 90% 门槛 |
| 5 | AWS Continuum for agents | 在位产品 | 跨云的代理清单 | 2026-12-01 门控预览，四个区域 |

---

## 1. Method Security — 在客户划定的边界里做压力测试

**一句话：** 公司于 2026-12-03 公布 Series B **$140M**。公司博客、TNW 与 Axios 导语都写了 **$1.4B** 估值，领投方是 Elad Gil 与 Thrive Capital。Help Net Security 次日转述的公告有投资人名单和点名客户，没有写估值。Axios 正文其余部分未能读全。

### 是什么

交叉后可以站住的事实，和只能停在公司陈述上的事实，要分开：

- [公司博客](https://www.method.security/blog/series-b)（Sam Jones，2026-12-03）：Series B **$140M**，估值 **$1.4B**，Elad Gil 与 Thrive Capital 领投。2023 年由 Jones、Sean Hacker、Daniel Kelly 创立。Jones 写三人曾在美国政府做网络行动、在 Palantir 做软件、在 Shield AI 做自主武器系统。TNW 把这段履历收成「三人合计」，本期不把每一段经历安到每一个人身上。博客对产品的描述是：客户决定系统在哪里运行、能作用于什么、哪些动作被允许；用途包括受控的压力测试、发展作业方法、自动处置和狩猎。部署范围写成财富 100 强、美国政府，以及公司自己使用的 “Department of War” 这一称呼。博客没有点名客户，没有写收入。
- [TNW](https://thenextweb.com/news/method-security-140m-series-b-1-4b-valuation-thrive-elad-gil)（2026-12-03）：同一金额、同一估值、同一对领投方。TNW 写明公司没有点名客户，也没有给收入。资金用于增加驻场工程师和平台本身。TNW 还写道，Axios 在 2025 年 11 月报道过 seed 与 Series A 合计 **$26M**，由 Andreessen Horowitz 与 General Catalyst 领投。本期没有重读那篇 2025 年稿。TNW 把 Horizon3 写成同类的 AI 测试工具，并称其估值在 2026 年 8 月超过 $2B。那是 TNW 的对照，不是本期对 Horizon3 的独立核对。
- [Axios Pro](https://www.axios.com/pro/enterprise-software-deals/2026/12/03/method-security-thrive-elad-gil)（Chris Metinko，2026-12-03）的可见导语确认：$140M Series B，估值 $1.4B，对象是用 AI 保护政府和关键机构的公司。
- [Help Net Security](https://www.helpnetsecurity.com/2026/12/04/method-140-million-funding/)（2026-12-04）转述公告：领投 Thrive Capital 与 Elad Gil；既有投资人包括 Andreessen Horowitz、General Catalyst、Pax Ventures；新投资人包括 137 Ventures、Glynn Capital、Positive Sum、Cognition Ventures。这篇转述 **没有** $1.4B。它点名的客户是 Blackstone、美国网络司令部和美国太空军，并写与太空军有一笔 **$30M** STRATFI，以及与 OpenAI、Palantir 的安全合作。这些名字出现在公告转述里，没有出现在公司博客里。Jones 在公告里的原话还包含「投射网络力量、慑止对手」。博客的产品段落没有这句。

### 与现有格局的差异

taxonomy 的检测参照物是 Splunk、Elastic、Sentinel、CrowdStrike、Cortex XDR。AI SecOps 的参照物是 Dropzone AI 与 Prophet Security。已发布的 [Spectrum](../reports/2026-06-spectrum-security.md) 做检测工程生命周期。11 月 30 日简报里的 Brava 被写成：不执行攻击，生成该环境里攻击会留下的遥测。已发布的 [CyberStrikeAI](../reports/2026-06-cyberstrikeai.md) 是公开的进攻编排，本期不重开。

| 维度 | Method（公开陈述） | Brava（11 月 30 日） | Spectrum | 驻场交付的测试服务 |
|------|--------------------|----------------------|----------|--------------------|
| 问题 | 公司称：在本环境里、按客户的规则做压力测试并处置 | 这条攻击的遥测会不会出现 | 覆盖缺口与规则生命周期 | 一次授权测试 |
| 执行 | 公司称对自有系统做受控测试 | SecurityWeek：不执行攻击 | 作者和部署检测 | 常见是在授权范围内执行 |
| 控制 | 公司称：运行位置、作用对象、何时需要人批准，由客户决定 | 人继续调查 | 人拥有规则 | 合同与授权书 |
| 部署 | 博客：云、本地、受限环境；驻场工程师 | 未以气隙为公开边界 | 接到现有 SIEM 和 EDR | 人到现场 |
| 公开证据 | 金额与估值有博客、TNW、Axios 导语 | 已写过的新闻 | 已发布报告 | 成熟交付方式 |

**已经存在的部分：** 授权范围内的红队、攻击模拟和驻场安全工程，是现成的服务形态。把「客户决定在哪跑、对什么动手、何时要人批准」写成产品边界，是 BAS 和托管检测里已经在卖的控制句。

**本期能分开的部分：** 新闻侧重合的是一轮 $140M、一个 $1.4B 的估值口径，以及「受限环境加上驻场」这句话。公告比博客多了三家点名客户和一笔 STRATFI。平台把哪些动作留给模型、批准记录长什么样、气隙部署是否仍要外送模型，公开材料都没有样例。

### 风险与开放问题

- $1.4B 出现在公司博客、TNW 和 Axios 导语。Help Net 的公告转述没有这个数。预钱还是投后，三处都没有写。
- 博客不点名客户。次日的公告转述点名 Blackstone、网络司令部和太空军。两层文本本期都不改写成对方。$30M STRATFI 只出现在公告转述里。
- 「投射网络力量」是公告里的 CEO 表述。博客能对上的产品句是压力测试、作业方法、处置和狩猎。
- 财富 100 强部署、与 OpenAI 和 Palantir 的合作，是公司或公告陈述。没有收入，没有合同摘录。
- 2025 年合计 $26M 只经 TNW 转述 Axios。本期没有重读原文。
- 闭源。SOC 不能用一套已知的日志缺口复现「批准之后发生了什么」。本期不记录任何测试步骤。

---

## 2. Zenity — 购买协议写的是约 $700M，标题里的 $900M 是保留股权的上沿

**一句话：** F5 与 Zenity 于 2026-12-03 签署股份购买协议。SEC 8-K 的购买对价约为 **$700M**（现金无偿债、无现金的口径，另有常规调整）。保留员工的股权在 8-K 里没有金额。Calcalist 的标题写成超过 $900M；正文写的是 $700M 再加上可能把总数推过 $900M 的股权。交割预期在 F5 2027 财年第二季度，条件包括 HSR。

### 是什么

条款以 8-K 为准，估值口径和产品描述以独立报道为准：

- [F5 8-K](https://www.sec.gov/Archives/edgar/data/1048695/000104869526000080/ffiv-20261203.htm)（2026-12-03）：F5 与 Zenity Ltd.（以色列）、所列股东以及 Fortis Advisors（仅作为证券持有人代表）签署协议。交割后 Zenity 成为全资子公司。购买对价约 **$700M**，现金无偿债、无现金，并受常规价格调整。交割后 F5 预期向留下的员工授予股权，金额未写。资金来自手头现金和一笔最高 **$500M** 的新优先无担保定期贷款。交割不以融资完成为条件。预期于 **2027 财年第二季度**交割。终止权包括未能在 **2027-05-31** 前交割。条件包括 HSR 等待期结束。双方董事会已批准。
- [SecurityWeek](https://www.securityweek.com/f5-bets-700-million-on-ai-agent-security-with-zenity-deal/)（Eduard Kovacs，2026-12-04）：约 $700M；保留股权不包含在这个数里，并转述 Calcalist 称总数可能超过 $900M。产品被写成：学习每个代理该做什么，并在 SaaS、终端和云上限制动作；交割后与 F5 已有的应用、API 和模型保护合成一个平台。这是 F5 约 15 个月内的第三笔 AI 安全收购。SecurityWeek 写 CalypsoAI 为 **$180M**（2025 年 9 月宣布），SurePath AI 约 **$50M**（2026 年 6 月）。Zenity 于 2021 年由 Ben Kliger（CEO）与 Michael Bargury（CTO）创立，两人都来自 8200；早期产品是低代码安全，后来转到 AI。SecurityWeek 写 2026 年 8 月 Series C **$125M**，累计超过 **$180M**。
- [Calcalist](https://www.calcalistech.com/ctechnews/article/hyu3iwf8i)（Meir Orbach，2026-12-04）：标题是超过 $900M。正文把结构写成约 $700M 的对价，加上员工保留股权，总数可能超过 $900M。Series C 由 Norwest 领投 $125M，累计约 **$185M**。Calcalist 写当时员工超过 **230** 人，其中约 **150** 人在以色列。2026 年 8 月 Kliger 对 Calcalist 说年收入为数千万美元，前两年每年翻三倍，并预计 2026 年再翻三倍。这是创始人访谈，不是审计数字。Calcalist 把 CalypsoAI 写成现金 **$145.2M**，SurePath 写成 **$50.1M**。与 SecurityWeek、GeekWire 的 $180M 不是同一个数。F5 把 2027 财年收入增长指引从 8%–9% 调到 **9%–10%**，其中包含 Zenity 约 **$20M** 的预期收入；非 GAAP 营业利润率预计下降约 **100 个基点**。2028 与 2029 财年各贡献至少 1 个百分点的增量增长，是公司展望。F5 公告引用的 Cloud Security Alliance 调查称 47% 的机构在过去一年有过代理安全事件。本期没有读到那份调查原文。
- [GeekWire](https://www.geekwire.com/2026/seattles-f5-to-buy-ai-agent-security-startup-zenity-for-700m-as-it-raises-revenue-outlook/)（Kurt Schlosser，2026-12-04）：对价约 $700M，另有留人股权；贷款上限 $500M。GeekWire 把 F5 的财年第二季度写成 2027 年 1 月至 3 月。同一指引：增长 9%–10%，含约 $20M Zenity 收入。CalypsoAI 写成 $180M。周五下午股价约跌 **2.5%**，盘中曾跌约 6.5%。研发在特拉维夫，商业在纽约。投资人名单写了 Norwest、SoftBank Vision Fund 2、Intel Capital 和微软 M12。员工数「超过 230」与 Calcalist 的「当时」是同一量级，GeekWire 没有写截止日期。

François Locoh-Donou 在几家报道里的原话一致：代理带着员工的权限行动，有权限不等于意图正确。这句话是 CEO 声明。8-K 没有描述意图模型，也没有写交割前产品如何集成。

### 与现有格局的差异

taxonomy 里 Zscaler 和 Okta 管的是访问，Wiz 和 Prisma 管的是云上姿态。10 月 26 日简报里的 Project Perception 是微软把内部代理收进身份和风险分。本期第 5 项 AWS Continuum for agents 做的是清单和「权限是否宽于岗位」。已发布的 [B2B 平台把安全做进来](../reports/2026-06-b2b-platform-security.md) 写的是水平平台通过并购进入安全。F5 已经是应用交付和 API 安全厂商。

| 维度 | 协议里能核对的 | Zenity 的产品陈述 | F5 交割后的声称 | 访问控制在位产品 |
|------|----------------|-------------------|-----------------|------------------|
| 买的是什么 | 8-K：全部已发行股份 | 报道：每个代理该做什么、能碰到什么 | 公告：再覆盖代理所依赖的应用、API 和模型 | 身份、会话、策略 |
| 价格 | 约 $700M，另有未量化股权 | 不在 8-K 里 | $20M 收入贡献是指引 | 不适用 |
| 时间 | 2027 财年 Q2；外部日期 2027-05-31；HSR | 交割前仍是独立公司 | 合成一个平台是交割后的说法 | 现售 |
| 证据 | 8-K | SecurityWeek、Calcalist、GeekWire 的转述一致到「意图与权限分开」 | 公司展望 | 成熟品类 |

**已经存在的部分：** 给代理发身份、限制它能调用的工具、在 API 前做策略，是身份厂商和 API 网关已经在卖的层。F5 用收购把模型测试（CalypsoAI）和影子 AI 发现（SurePath）买进来，也是已发生的公司动作。

**本期能分开的部分：** 三家编辑部都把 Zenity 写成「动作在权限之内、但不在这个代理的意图之内」。8-K 证明的是价格、贷款上限、交割不以融资为条件和一个外部日期。意图如何从一次工具调用里判出来，公开材料没有判定样例。CalypsoAI 的 $180M 与 $145.2M 现金还没有合成一个数。

### 风险与开放问题

- 标题上的 $900M 是 Calcalist 对「$700M 加未量化股权」的上沿。8-K 没有 $900M。
- HSR 是交割条件。协议没有把交易写成已经批准。
- Series C 的收入「数千万、每年翻三倍」是 2026 年 8 月的创始人访谈。230 人是当时的公司说法。
- CalypsoAI：SecurityWeek 与 GeekWire 写 $180M，Calcalist 写现金 $145.2M。本期并列，不取其中一个当唯一事实。
- 47% 的代理安全事件是 F5 对一份调查的引用。样本和问卷不在本期材料里。
- 9%–10% 的增长、$20M 的收入贡献、100 个基点的利润率，是公司指引。
- 「单一 AI 安全平台」是交割后的产品故事。交割前 SOC 买到的仍是两家产品。

---

## 3. Agentic Attack Detections — 字符串来自源码，耐久信号被微软写成速度

**一句话：** [ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections) 在本轮 discovery 的 GitHub API 里约 **1,294** stars，MIT，仓库创建于 2026-11-20，由较早的 `artex-detections` 改名而来。2026-12-06 的 2.14.0 声称对齐微软 11 月 25 日、以及 CISA 11 月 30 日点名的框架。仓库自己写明：没有一条规则对着录到的入侵测试过。

### 是什么

仓库（tier B）能对上的部分：

- 许可证 **MIT**。格式包括 Sentinel 与 Defender XDR 的 KQL、Sigma、Suricata、Zeek、YARA、STIX 2.1，以及 Splunk 应用和 Elastic 导入。README 写有一份超过 **1,800** 条、每条带来源的指标 CSV，和由此生成的订阅。另有不绑定单一框架名称的行为规则，以及项目自己标明「任何攻击者也会做」的一般入侵规则。
- 框架目录很长，其中包括 CISA 点名的 ARTEX、Cairn、PentAGI、HexStrike、CyberStrikeAI。CyberStrikeAI 已有[已发布报告](../reports/2026-06-cyberstrikeai.md)，本期不重写那个工具。README 还写了一份互联网上控制台地址的记录，并说明它不是检测订阅。本期不转载地址。
- 规则怎么来的，README 写了三条限制。多数框架规则是在指定提交上读源码，框架本身没有被运行，因此没有在它的真实流量上见过命中。2.7.0 曾在 30 天生产遥测上跑过，当时是 280 条 Suricata、64 条 Sigma、69 条狩猎；今天的多数规则是那次之后加上的，没有再跑生产数据。原文是：没有一条规则对着录到的入侵测试过，在你自己的数据上跑过之前，把每条都当成实验。
- 置信度由项目自己定义。高：更专属于某个框架或某次活动，告警，做过基线之后才考虑丢弃。中：会变、或和其他工具共用，先告警或狩猎，基线之后才考虑丢弃。低：正常软件也会出现，只作上下文，不丢弃。仓库写明规则按告警来写，合法的测试人员也用这些框架，丢弃会挡住自己的测试。
- JA3 与 JA4 在实验里量过，并且 **没有** 做成规则。README 的理由是：指纹指向 TLS 库，不指向框架。这是项目自己的测量结论。
- 2.14.0 的变更说明写：增加了依据微软报告阈值写成的狩猎，以及一条不依赖框架名称、看短时间里多种 ATT&CK 战术是否落在同一实体上的规则。说明还指向 Security Onion 的加载方式和 SOCFortress 基于本仓库做的 Wazuh 规则。SOCFortress 那份规则集本期没有逐条核对。提交图集中在 ThreatDefence 的一个账号上，README 致谢了若干已合并的外部补丁。

独立与官方材料说的是威胁，不是这个仓库的检出率：

- [微软威胁情报](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)（2026-11-25）：ARTEX 自 2026 年 7 月发布后被多个行动者套进现有流程。微软点名 Storm-0940、Storm-3358、Onyx Sleet、Pearl Sleet、Crystal Typhoon 和 Salt Typhoon。微软写：它没有引入新的攻击技术，用的是已有的测试工具；行动者会改 IP 和 User-Agent，用来绕过静态特征。微软把更耐久的信号写成行为：短时间里大量不同请求，并在得手之后以机器速度进入下一阶段。原作者于 2026 年 10 月撤下源码，分叉仍在。本期不记录架构细节和狩猎查询。
- [CISA 警报](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)（2026-11-30）：点名 ARTEX、Cairn、PentAGI、HexStrike 和 Cyber Strike AI。CISA 写这些框架不改变战术和所打的漏洞，改变的是速度、规模、被打到的机构数量和路径的种类。建议仍是减少暴露、补丁、抗钓鱼的多因素认证、最小权限、分段、把日志送到单独的 SIEM，以及为这类事件演练响应。本期不把这份警报展开成操作清单。

### 与现有格局的差异

taxonomy 的检测参照物是 Splunk、Elastic、Sentinel、CrowdStrike。本期第 4 项里，Elastic 在 9.6 发布了 **143** 条针对 AI 代理和 LLM 平台的规则，装在 Elastic 里。已发布的 [KQL 狩猎库](../reports/2026-06-kql-advanced-hunting.md) 是 Defender 与 Sentinel 的社区查询，不是这组框架。已发布的 [Hayabusa](../reports/2026-06-hayabusa.md) 是 Windows EVTX 时间线，不是网络侧的框架特征。

| 维度 | 这份内容库 | 微软 11 月 25 日的判断 | Elastic 的 143 条 | 现成的 Sigma / 厂商规则 |
|------|------------|------------------------|-------------------|-------------------------|
| 对象 | README：多个代理进攻框架，外加不点名的行为 | ARTEX 以及「其他框架也会做出的速度」 | Help Net：编码代理、恶意 MCP、提示中的密钥等 | 已有入侵技术 |
| 特征从哪来 | 指定提交上的源码，或点名的报告 | 观察到的入侵；静态字符串会被换掉 | 厂商内容，装在自己的 SIEM | 社区与厂商 |
| 验证 | 语法、合成流量、一次较老版本的生产遥测 | 厂商威胁情报 | 厂商发布 | 各自的测试 |
| 谁维护 | ThreatDefence，MIT | 微软 | Elastic，随产品 | 社区 |

**已经存在的部分：** 把公开报告里的指标做成 Sigma、KQL 和 Suricata，是检测工程的日常。微软已经说，耐久的部分是速度和阶段切换，不是一条稳定的 User-Agent。仓库里的一般入侵规则，项目自己标成任何攻击者都会做的步骤。

**本期能分开的部分：** 同一份 README 把「从源码抽字符串」和「TLS 指纹不能当框架规则」写在一起，并写明多数规则没有在真实框架流量上见过命中。2.14.0 开始加不依赖框架名称的战术叠加规则，是在向微软的速度判断靠。检出率没有第三方复测。

### 风险与开放问题

- 星数是 discovery 当日 API 的约 1,294。仓库创建只有两周出头，提交集中在一个机构账号。星数不是检出率。
- 「超过 1,800 条指标」是 README 的计数。每条是否仍在其引用的报告里，本期没有全量核对。
- 实验状态是仓库自己写的。先丢弃、或把全集放进 IPS，和仓库的使用说明相反。
- 控制台地址列表不是检测订阅。本期不提供，也不把它当成可以拿去扫第三方网络的清单。
- 微软写行动者会改掉静态网络指示。只部署框架专属字符串，会漏掉换过指示的同一种速度。
- 与已发布的 CyberStrikeAI 报告的关系是：那边是工具，这边是一份声称能检测它的内容。内容未经验证，不能当成那份报告的补丁。
- 本期不记录规则、指标、路径和命令。

---

## 4. Elastic AlertZero — 产品默认 85%，内部 SOC 用的是另一套 90%

**一句话：** Elastic Security 9.6 把 AlertZero 作为技术预览放进 Serverless。Help Net Security 与实验室文章对六名 Worker、三档自主权的描述一致。公司自己的 SOC 在 **9.5.5** 上自动关闭了 **12%** 的案例，门槛是五条同时满足、置信度 **90%**。这不是 9.6 产品页上的默认 85%。12 月 1 日的气隙测试写明，分诊集里的 **260** 条良性告警都被判成误报；帖子没有给出这个集合上的恶意样本结果。

### 是什么

三层文本不要合成一层：

- [Help Net Security](https://www.helpnetsecurity.com/2026/11/24/elastic-security-9-6-features/)（Anamarija Pogorelec，2026-11-24）：9.6 引入 AlertZero，在后台做分诊、狩猎和规则调优，并增加 **143** 条覆盖 AI 代理与 LLM 平台的检测规则。Worker 分成四个 Watch：分诊、狩猎、检测工程、取证。技术预览含六名 Worker。每名 Worker 提交一个提议动作和证据。Manual：提议等人批准。Assisted：可以自己去看规则和覆盖缺口，改动仍要批准。Supervised：选定的动作可以先做，人事后看。分析师批准的动作用分析师的权限，并记成分析师的决定。模型分 Efficient、Balanced、Frontier，可以是开放权重或自托管。AlertZero 当时在 Elastic Cloud Serverless 技术预览；托管云和自管预计 12 月初、企业订阅或试用。实体解析、Linux 勒索防护和自定义 YARA 内存扫描被写成 9.6 的正式功能。143 条规则覆盖的范围，Help Net 写成：被挟持的编码代理、恶意 MCP、贴进提示的凭据、越狱和被盗的 API 密钥。两条举例是 2025 年 8 月的 Nx 投毒，以及冒充 Postmark 的 npm MCP 包把外发邮件抄送出去。
- [AlertZero 实验室文章](https://www.elastic.co/security-labs/blog/ai-soc-agents-alertzero-workers)（2026-11-23）：分诊 Worker 在 Supervised 下关闭达到或超过最低置信度的误报，默认 **85%**。取证 Worker 在 Supervised 下可以隔离主机或结束进程，事后再审。任何自主级别都可以给告警打标、加注释、未经事先批准就打开调查。批准的动作以批准人的身份运行；跳过批准的，以 Worker 的服务账号运行。这是厂商文档。
- [内部 SOC 文章](https://www.elastic.co/security-labs/blog/ai-alert-triage-auto-close-soc-cases)（Maggie Musquez，2026-12-03）：写的是 Elastic 自己的 SOC，版本 **9.5.5** 的 Agent Builder，不是 9.6 的产品默认值。自动关闭 **12%** 的案例；分析师再单击关闭另外 **16%**。五条要同时满足：中等严重性、良性结论、AI 置信度 **90%** 或以上、模式代理标成常见、并且与分析师已经手工关闭过的案例相似。自动关闭的案例不计入以后的历史，所以每一次自动关闭都要能追到一次人的决定。可疑结论不会自动关闭。门槛检查是工作流里的条件，不是模型当场解释。文章说 90% 以上「几乎总是对的」，同时写明准确率不是 100%。图表上的分档百分比没有随正文给出可引用的数字，本期不从图片里读数。检测团队把「永远需要人」的告警升到高或严重，或打上 `NO_AUTOCLOSE`。文章写，熟悉中等严重性之后，计划把自动关闭扩到高严重性。
- [气隙参考架构](https://www.elastic.co/blog/elastic-security-alertzero-nvidia-nemotron-3-ultra)（2026-12-01）：AlertZero 在技术预览中，可由客户自选模型，示例是一台装有八块 Blackwell GPU 的 HGX B200 上、经 NVIDIA NIM 提供的 Nemotron 3 Ultra，调用不回落到外部服务。69 个场景覆盖六名 Worker，其中 28 个是边界和组件检查。数据是合成的，正确结果事先写好。分诊 Worker 把测试集中全部 **260** 条良性告警、13 类常见噪声，都判成误报并写了理由。规则调优对 13 条嘈杂规则提出例外，12 条在预览里降低了噪声，未经分析师批准没有应用。取证 Worker 做了三个受控终端案例，审阅者发现了证据保真问题，留待后续验证；帖子没有给出问题的数量。帖子没有报告这 260 条所在的集合里有恶意告警。

[Echelon Black](https://echelonblack.org/notes/alertzero-confidence-threshold-auto-close/)（Timothy English，2026-11-23）把 85% 读成模型自己的分数门槛，不是测出来的正确概率，并指出帖子没有给出分诊准确率、漏报率或与分析师的一致率。[另一篇](https://echelonblack.org/notes/elastic-alertzero-air-gapped-benign-only-validation/)（2026-12-01）指出：一个把所有告警都关掉的分类器，在只有良性样本的集合上也会得到 260/260。两篇都写明作者没有跑过产品。

### 与现有格局的差异

taxonomy 的 AI SecOps 参照物是 Dropzone AI 和 Prophet Security。已发布的 [Devo](../reports/2026-06-devo.md) 把自主 SOC 写成数据平台上的定位。已发布的 [Agentic SOC Platform](../reports/2026-06-agentic-soc-platform.md) 是接在 Splunk 和 ELK 之上的开源编排。AlertZero 坐在客户已经在用的 Elastic 里。

| 维度 | 9.6 产品预览 | Elastic 自己的 SOC（9.5.5） | 气隙测试 | Dropzone / Prophet |
|------|--------------|----------------------------|----------|--------------------|
| 关闭门槛 | 实验室：Supervised 默认 85% | 五条同时满足，置信度 90%，仅中等严重性 | 260/260 良性合成告警 | 成熟的调查产品 |
| 谁批准 | Manual 先批；Supervised 先做后审 | 门槛是工作流条件；自动关闭不进入历史 | 规则例外未批准不应用；取证动作做成提议 | 视产品 |
| 证据 | Help Net 与实验室文章 | 厂商对自己队列的描述 | 厂商合成集；无该集上的恶意结果 | 公开材料另计 |
| 在哪运行 | Serverless 预览；托管云和自管当时写的是 12 月初 | 他们的生产 SOC | 一台八卡服务器，无外部模型回落 | 厂商云或混合 |

**已经存在的部分：** 用历史结案去关重复的误报、把规则调优和分诊分成不同的人，是 SOC 已经在做的事。85% 或 90% 如果只是模型打出来的分，就还不是一个校准过的概率。

**本期能分开的部分：** 内部 SOC 把「自动关闭不得成为下一次自动关闭的先例」写成了条件，并把门槛放在工作流的判断之外。气隙帖子把证据保真问题写了出来，同时只报告了良性集合上的关闭。这两件事都在厂商文本里，不在一个独立的漏报实验里。

### 风险与开放问题

- 不要把 12%、90% 和五条门槛写成 9.6 的产品默认。那是 9.5.5 上一家内部 SOC 的工作流。产品预览的分诊默认是 85%，而且 Supervised 可以先做后审。
- 12% 和 16% 是 Elastic 对自己队列的计数。30 天准确率的分档数字在图表里，正文没有给出可引用的表。
- 260/260 是合成的、事先标注的良性告警。它回答不了「恶意告警被关掉的比例」。
- 证据保真问题没有数量，也没有例子。取证 Worker 在测试里没有自行隔离主机；产品文档写 Supervised 可以先隔离再审。两句都留着。
- 跳过批准时，动作以 Worker 服务账号运行。这是权限边界，不是一句「决定仍在分析师手里」能代替的。
- 143 条规则的覆盖类别来自 Help Net 对厂商发布的转述。本期没有逐条看规则，也不记录检测逻辑。
- 托管云和自管「12 月初可用」是 11 月 24 日的预期。到本简报日，本期没有再用一份发布说明去核对它是否已经落地。

---

## 5. AWS Continuum for agents — 门控预览里的清单，不是已经生效的意图执行

**一句话：** AWS 于 2026-12-01 宣布 Continuum for agents 进入门控预览，区域是弗吉尼亚北部、俄勒冈、法兰克福和爱尔兰。它声称清点 AWS、Azure 和 Google Cloud 上的代理，包括没有人登记的影子代理，并标出权限宽于「该做的事」的情况。Dark Reading 的导语和 Garman 被引用的原话，说的不是同一件事。

### 是什么

- [AWS what's new](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/)（2026-12-01）：门控预览。不要求开发者打标签、登记或改代码。每个代理给出身份、权限、模型和工具，并附证据。在 AWS 上，跑在 EKS 里的代理会被发布到 Bedrock AgentCore 的 Agent Registry，供所有者认领。四个区域如上。这是厂商公告。
- [Dark Reading](https://www.darkreading.com/cloud-security/aws-ai-agent-security-features-re-invent)（Agam Shah，2026-12-03）：re:Invent 上宣布的是三项。Continuum for Threats（预览）监视 AWS 基础设施，厂商称可以隔离凭据、隔离实例、结束会话，或改为通知人。Continuum for Agents 在 AWS、Azure 和 Google Cloud 上识别代理，看它是否漂出所设范围；Garman 的原话是，如果权限看起来宽于该代理被设计来做的事，就产生一条安全发现。供应链能力声称在包进入开发者、代码或代理之前检查恶意开源包和代理技能，并引用亚马逊向 OpenSSF 提交了超过 **195,000** 份恶意包报告。同周还有 Greenlight 和 IAM for Agents。IAM for Agents 被写成给代理单独的身份和角色，动作可追踪。Jack Gold（J. Gold Associates）对 Dark Reading 说：把它看成高速扫描器；AWS 不是一家以安全为主业的厂商，它不能代替其他安全工具。
- 导语与引语要分开。Dark Reading 的导语写这些能力此前只提供给 Glasswing 或 Daybreak 中的机构。Garman 被引的原话是：最强的安全模型（文中举例 Anthropic 的 Claude Mythos 和 OpenAI 的 GPT-6 Cyber）只对这类限定计划开放，Continuum 在底层使用这些模型。模型准入和产品是否曾经只卖给这两个计划，不是同一句。what's new 把代理能力写成门控预览，不是全面上市。
- [SiliconANGLE](https://siliconangle.com/2026/12/01/aws-continuum-expands-to-cover-software-supply-chains-live-attacks-and-ai-agents/)（Duncan Riley，2026-12-01）：三项都称为当日进入预览，措辞比 what's new 的「门控、四个区域」宽。文中的客户（IBM、Infor、TCS、Robinhood）、自 6 月以来「数千」客户、供应链报告占 OpenSSF 恶意包库 **80%** 以上、以及代码漏洞能力在 CyberGym-E2E 上 **89%**，都是 AWS 的说法经该文转述。89% 所属的代码漏洞能力，文中写 10 月已正式提供，不是本周这项代理预览。Gartner「到 2028 年 33% 的企业软件含代理」也是 AWS 的引用。本期没有读 Gartner 原文。Robinhood CISO 的话是客户对设计合作的评价，不是一份检出率。

### 与现有格局的差异

taxonomy 的云与身份参照物是 Wiz、Prisma Cloud、Defender for Cloud、Okta、Zscaler。本期第 2 项 Zenity 卖的是意图边界，并且正在被 F5 收购。第 4 项 AlertZero 处理的是已经进了 SIEM 的告警。Continuum for agents 声称先回答「跑着哪些代理、权限是否宽于设计」。

| 维度 | Continuum for agents | Zenity（交割前） | IAM for Agents | Wiz / Prisma |
|------|----------------------|------------------|----------------|--------------|
| 问题 | 公告：没人登记的代理，权限是否宽于岗位 | 报道：权限之内、意图之外 | Dark Reading：代理的身份和角色 | 云资产与配置 |
| 动作 | 清单、证据、EKS 上写入登记簿 | 公司称在代理侧限制动作 | 身份可追踪 | 配置与路径 |
| 范围 | 声称含 Azure 和 Google Cloud | SaaS、终端、云 | 文中未写成跨云清单 | 以云 API 为主 |
| 状态 | 门控预览，四个区域 | 独立公司，待 HSR | 同周宣布 | 现售 |

**已经存在的部分：** 从云 API 拉一份工作负载清单，再标出过宽的 IAM，是 CSPM 和 CIEM 已经在做的事。给非人类身份单独建主体，是工作负载身份的延伸。Jack Gold 的话把 Continuum 放回「云厂商多看一层」，而不是换成 SOC 的检测平台。

**本期能分开的部分：** what's new 写明不要求开发者登记，并给每个代理附上身份、权限、模型、工具和证据；EKS 上的代理会进入 AgentCore 的登记簿。权限宽于「设计用途」如何判定，公告没有判定样例。威胁隔离是另一项预览里的厂商能力，不是这份代理清单页上的已启用动作。

### 风险与开放问题

- 「当日可用的预览」和「门控预览、四个区域、需要报名」不是同一句话。采购以 what's new 的范围为准。
- Glasswing / Daybreak 在导语里是产品的旧准入，在引语里是模型的准入。本期不合并。
- 195,000 份报告、80%、数千客户、89% 的基准、33% 的 Gartner 数字，都是 AWS 陈述或 AWS 的转引。
- 清单发现不等于意图执行，也不等于 Zenity 交割之后 F5 声称的那一层。两家本周都在讲代理，买到的不是同一个控制点。
- 隔离凭据和隔离实例是 Continuum for Threats 的厂商描述，且为预览。本期不把它们写成已经对客户环境生效。

---

## 选题之外

- **大纲前五：** 占位仓库、2016 年 Qadium、与已发布 CyberStrikeAI 同题的 pentest-ai、已简报过的 UTMStack 与 Xingrin。
- **0security**（`0sec-labs/0security`，本轮页面约 1,727 stars，Apache-2.0，仓库创建于 2026-08-19）：README 写先跑静态引擎 foxguard，再由客户自己的模型读代码；默认不自行攻击正在运行的应用，点名的例外是对指定目标的探测和可选的 Nuclei。创始人个人网站把它写成会尝试利用并返回证明的自主测试引擎。PlayCISO 在 2026-11-09 的笔记核对的是更早的仓库形态，并把「30 多个内核 0-day」留在厂商主张。没有第二家编辑部。ThreatDefence 的 README 还给它建了框架目录。产品边界本期对不齐，不单列，也不记录探测步骤。
- **secfoo**（约 1,088 stars，MIT，创建于 2026-08-23）：文档写它把固定格式的简报交给已经安装的编码代理，再收集报告。没有读到独立测试。
- **XCLOAK**（约 22 stars）把 SIEM、SOAR、EDR、DPI、MDM 和 NGFW 写进一个仓库。没有独立部署报告。
- **MISP** 本周只是搜索结果里的更新。它是已经长期存在的威胁情报平台，没有新的架构说明。
- **RSS 的主体** 是漏洞利用、勒索和加密告警（Acronis、Veeam、TeamCity、Foxconn、DoorDash）。这些不是可采购的新产品。本简报不记录利用步骤。ARTEX 的操作细节留在微软和 CISA 的原文里，本期只取「速度比可变字符串更耐久」这一句检测判断。

---

## 建议跟进

1. Method 若要做成正式报告，先把博客的未点名客户和公告里的 Blackstone、网络司令部、太空军对上，并要一份非公司提供的批准记录：动作是否外送模型、气隙部署的模型在哪。$1.4B 和 $30M STRATFI 在那之前保持为公司或公告陈述。「投射网络力量」不是产品规格。
2. Zenity 跟踪 HSR，以及保留股权会不会被写成一个数。在那之前，标题上的 $900M 不是 8-K 的购买对价。CalypsoAI 的 $180M 与 $145.2M 现金不要合成。交割前不要把 F5 的内联控制和 Zenity 的意图判定写成已经接在一起。
3. Agentic Attack Detections 先在自己的日志上做基线，再决定告警还是丢弃。微软写静态网络指示会被换掉；仓库写多数规则没有在真实框架流量上见过命中。这两句同时成立时，全集导入 IPS 没有依据。不转载控制台地址。
4. AlertZero 先把三套数字分开问：产品 Supervised 的默认 85%、内部 SOC 在 9.5.5 上的五条 90% 门槛、气隙测试里只有良性样本的 260/260。缺的是恶意告警被关掉的比例。影子模式跑完再开 Supervised。
5. Continuum for agents 按门控预览和四个区域问，不按「已经对所有企业开放」问。清单和过宽权限是 CSPM 的邻层。它不代替检测平台，也不是 Zenity 的意图执行。195,000 和 89% 保持为 AWS 的数字。

---

## 来源

| 来源 | 层级 | 用于 |
|------|------|------|
| [Method 博客](https://www.method.security/blog/series-b) | C | $140M、$1.4B、未点名的部署范围、产品控制句 |
| [TNW：Method](https://thenextweb.com/news/method-security-140m-series-b-1-4b-valuation-thrive-elad-gil) | A | 同一轮次；未点名客户；对 2025 年 Axios 的转述 |
| [Axios Pro：Method](https://www.axios.com/pro/enterprise-software-deals/2026/12/03/method-security-thrive-elad-gil) | A | 导语中的 $140M 与 $1.4B；正文未读全 |
| [Help Net Security：Method](https://www.helpnetsecurity.com/2026/12/04/method-140-million-funding/) | A | 投资人名单、点名客户、$30M STRATFI；无估值 |
| [F5 8-K](https://www.sec.gov/Archives/edgar/data/1048695/000104869526000080/ffiv-20261203.htm) | B | 约 $700M、未量化股权、$500M 贷款上限、外部日期、HSR |
| [SecurityWeek：Zenity](https://www.securityweek.com/f5-bets-700-million-on-ai-agent-security-with-zenity-deal/) | A | $700M 与股权的区分、创始人、Series C、CalypsoAI 的 $180M |
| [Calcalist：Zenity](https://www.calcalistech.com/ctechnews/article/hyu3iwf8i) | A | 标题与正文的 $900M / $700M、现金 $145.2M、收入指引 |
| [GeekWire：Zenity](https://www.geekwire.com/2026/seattles-f5-to-buy-ai-agent-security-startup-zenity-for-700m-as-it-raises-revenue-outlook/) | A | $700M、财季的日历月、股价、CalypsoAI 的 $180M |
| [F5 新闻稿](https://www.f5.com/company/news/press-releases/f5-to-acquire-ai-agent-security-leader-zenity) | C | 意图与权限的公司表述；47% 为对 CSA 调查的引用 |
| [ThreatDefence 仓库](https://github.com/ThreatDefence/agentic-attack-detections) | B | MIT、实验状态、置信度、JA3/JA4 未做成规则 |
| [微软：ARTEX](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) | B | 行动者名单；耐久信号是速度；静态指示会被更换 |
| [CISA 警报](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) | A | 五个框架名称；改变的是速度和规模 |
| [Help Net Security：Elastic 9.6](https://www.helpnetsecurity.com/2026/11/24/elastic-security-9-6-features/) | A | 三档自主权、143 条规则、预览范围 |
| [Elastic 实验室：AlertZero](https://www.elastic.co/security-labs/blog/ai-soc-agents-alertzero-workers) | B | Supervised 默认 85%；服务账号 |
| [Elastic 实验室：内部 SOC](https://www.elastic.co/security-labs/blog/ai-alert-triage-auto-close-soc-cases) | B | 9.5.5 上的 12%、五条 90% 门槛 |
| [Elastic：气隙测试](https://www.elastic.co/blog/elastic-security-alertzero-nvidia-nemotron-3-ultra) | B | 260 条良性告警、证据保真问题未计数 |
| [Echelon Black：85%](https://echelonblack.org/notes/alertzero-confidence-threshold-auto-close/) | A | 85% 是模型分数，不是测得的准确率 |
| [Echelon Black：260](https://echelonblack.org/notes/elastic-alertzero-air-gapped-benign-only-validation/) | A | 良性集合不能证明漏报率 |
| [AWS what's new](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/) | C | 门控预览、四个区域、EKS 登记 |
| [Dark Reading：Continuum](https://www.darkreading.com/cloud-security/aws-ai-agent-security-features-re-invent) | A | 三项能力、Garman 引语、Gold 的评价 |
| [SiliconANGLE：Continuum](https://siliconangle.com/2026/12/01/aws-continuum-expands-to-cover-software-supply-chains-live-attacks-and-ai-agents/) | A | 预览措辞；客户与 89%、80% 均为 AWS 陈述的转述 |
| [0security 仓库](https://github.com/0sec-labs/0security) | B | 选题之外：Apache-2.0 与 README 的产品边界 |
| [PlayCISO：0security](https://playciso.com/blog/0security-open-source-ai-security-harness) | A | 选题之外：2026-11-09 对更早仓库形态的核对 |

---

*本简报依据公开 tier A/B 来源撰写。公司效果数字、客户名单、自有基准与公告中的前瞻数字均标明为主张。进攻性研究只保留披露层面的影响，不记录操作步骤。*
