# 2026-12-11｜智能体开始“入职”：发工牌容易，立规矩难

> 谷歌、Perplexity、OpenAI 同周给智能体发独立身份与邮箱；真正的门槛是权限、审批与可机检的纪律。

**标签**：`#Agent工程` `#多智能体` `#企业落地` `#身份与治理`
**生成时间**：2026-12-11 12:32（北京时间）

---

## 一、今日观察

这周最值得记的不是又发了什么模型，而是三家厂商几乎同时在做同一件事：**给智能体办入职手续**。发工牌（独立身份）、开邮箱（可被触达）、给工位（共享工作区）、指定主管（人类 owner + 单点审批）——“AI 同事”从一个比喻变成了可购买的产品形态。

把今天的动作按“入职清单”拆开看：

| 入职环节 | 今天对应的产品动作 | 随附的默认护栏 |
|---|---|---|
| 发工牌 | Google 团队 minis 获独立企业身份与 `name@agents.yourcompany.com` 邮箱；豆包“AI 同事”可分配姓名、部门、汇报关系 | 可见 agent badge、进 agent registry、每个 agent 有具名人类 owner |
| 开邮箱 / 通路 | OpenAI 的 Dotmail 给每个 Dot 独立邮箱，可收任务、转发、抄送；Dots 开始小范围测试代拨电话 | 电话中主动声明是 AI、不冒充人类 |
| 给工位 | Perplexity Multiplayer 让多人 + 多个 Teammate 在同一 Project 里编辑同一份交付物 | 只有 Project owner 收到 sign-off 请求 |
| 划权限 | Google 团队 mini 从零私有数据权限起步，按岗位逐项授权；自带 Drive、Calendar、云电脑 | 最小权限 + 敏感动作前人工批准门 |
| 立规矩 | 把反复口头纠正写成 ruff 规则，用 PostToolUse hook 在每次 Edit/Write 后强制执行 | 解析器可见的确定性检查，单文件约 8 毫秒 |

共同的设计语言非常一致：**身份独立于人、权限默认最小、审批收敛到单点、行为可审计**。这四句话几乎是所有“数字员工”产品的共同底座。

但工牌发得比规矩快。三家都把“能发邮件、能打电话、能进群协作”做成了卖点，却没有一家回答三个真正决定成败的问题：多智能体互审是否会互相强化同一个错误？agent 继承的人类权限如何收窄？并行 agent 的消耗如何封顶？目前最可复用的答案反而来自工程习惯那条线——把重复纠正从 prompt 迁到 lint 规则：**prompt 是请求，长会话里会被稀释；lint 是检查，每次写文件都会跑。**

（撞题边界：12-10 写的是“把业务判断写成机器可检查的契约字段”，本轮聚焦智能体取得组织身份后的治理边界；11-24 判断者独立性、12-04 评测过拟合只作呼应，不展开。）

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

1. **Google 把 Gemini 智能体全球开放，团队 minis 拥有独立企业身份** 🟢
   Google Cloud 与 Workspace 官方博客同日宣布：minis 分个人版与团队版；团队 mini 获得**独立验证过的 Workspace 账号与专属邮箱 `name@agents.yourcompany.com`**，自带 Drive、Calendar 与云电脑，**默认对私有邮件、聊天、文件零访问权限**，像新员工一样按岗位逐项授权。每个 mini 带可见 agent badge、具名人类 owner、agent registry 实时追踪、最小权限与敏感动作前的人工批准门。管理员即日起可选 Claude Opus 5.5 / Sonnet 5.5，OpenAI 模型下周起预览接入；个人版与团队版处于预览，未来 10 天分批开放。罗技已在试用中给每个 agent 配独立邮箱和团队聊天席位。
   来源：[Google Cloud 官方博客](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent) · [Google Workspace 官方博客](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace)

2. **Perplexity 上线 Multiplayer Teammates：多人多 agent 共用一个项目** 🟢
   官方公告：多个 Teammate 与同事进入同一个共享 Project，**各自带不同的指令与工具权限**，分工、交接、互审，遇到决策时 tag 人类；所有人编辑同一份交付物。权限设计上，**只有 Project owner 收到 sign-off 请求**，其他人可看进度但不能放行。高难任务可切到 Multiagent effort level，由 lead agent 拆分给跑在不同前沿模型上的一组 agent，再汇总成一个答案。Web 端对 Max 订阅者开放，Enterprise 由管理员开启。第三方分析同时提醒：两个 agent 读同一份错误 brief 会互相确认错误、并行 agent 消耗 credits 更快。
   来源：[Perplexity 官方博客](https://www.perplexity.ai/hub/blog/multiplayer-teammates) · [风险分析（ExplainX）](https://explainx.ai/blog/perplexity-teammates-multiplayer-shared-chat-agents-humans-december-2026)

3. **OpenAI 让 Dots 代拨电话，配套 Dotmail 独立邮箱** 🟢
   Dots 负责人 Samir Ahmed 于 12 月 9 日在 X 确认小范围测试代拨外呼电话，**每次通话都会主动声明自己是 AI**；前一天上线的 Dotmail 给每个 Dot 分配独立邮箱，可通过邮件派活、转发消息附件或抄送进对话。Dots 由 GPT-6 Astra 驱动，9 月 DevDay 发布，上周扩展至 Plus 订阅者，Enterprise 默认启用。**OpenAI 未公布扩大范围的时间表，也未说明通话后是否回传转写或结构化结果。**
   来源：[The AI Wire / netpractitioner](https://netpractitioner.com/story/2026-12-09-openai-chatgpt-dots-phone-calls-testing-announced) · [腾讯新闻（CNMO）](https://news.qq.com/rain/a/20261210A05C1U00)

4. **把重复纠正写成 lint 规则，而不是继续写进 prompt** 🟢/🟡
   Google DeepMind Kaggle 团队的 Ivan Leo 在 12 月 9 日 AI Engineer 演讲中提出：每天跑一个自动化问 agent“我还在反复纠正你什么”，把每条可重复的纠正映射成 ruff 规则——"用 httpx 不用 requests" → **TID251 banned-api**，"日期加时区" → **DTZ005**——再用 PostToolUse hook 在每次 Edit/Write 后执行。据演讲转述，在 OpenAI Agents SDK 的某个 commit 上，ruff 检查单文件约 **8 毫秒**、含 Python 启动的整个 hook 约 **40 毫秒**；该仓库 pyproject.toml 选了 14 条 ruff 条目。**机制本身有官方文档支撑，具体数字为二手转述，待原视频核实。**
   来源：[演讲转述（Web Pulse）](https://wpnews.pro/news/googles-ivan-leo-stop-correcting-your-ai-agent-write-a-lint-rule) · [Claude Code Hooks 官方文档](https://code.claude.com/docs/zh-CN/hooks-guide)

5. **阿里成立企业 AI 事业部，把四条 B 端线并进同一张组织结构图** 🟢
   12 月 9 日阿里在 ATH 事业群下成立 Enterprise AI 事业部，整合千问办公、钉钉、Qoder、瓴羊及其企业级软件产品，由原钉钉 CEO 陈宇森统筹，丁宇、朋新宇向其汇报。官方给出的理由是“软件边界消融、企业工作流被多智能体协同重构，必须整合”。厂商自己的组织调整，和给 agent 建汇报线是同一件事的两面。
   来源：[华夏时报](https://www.chinatimes.net.cn/article/157719.html) · [腾讯新闻](https://news.qq.com/rain/a/20261209A0ANKV00)

6. **国内厂商同步给 Agent 建身份：豆包“AI 同事”、Salesforce 身份声明** 🟡
   行业日报转述：豆包工作 12 月 3 日上线“AI 同事”，企业可给 Agent 分配姓名、部门与汇报关系，审批后以独立身份进入飞书并连接 CRM、MES；Salesforce 12 月 3 日发布 Agententity 与 Agent Memory，并称 12 月 8 日起访问 Salesforce 的 AI Agent 必须明确声明身份、存量迁移截止 2027 年 3 月。**均为二手聚合，待两家官方源核实，不作既定事实。**
   来源：[企业 AI 日报（微信公众号，2026-12-11）](https://mp.weixin.qq.com/s?__biz=MzkzNzgxMzE1Ng==&mid=2247484265&idx=1&sn=7636043720cb21eaa851e7d9948d4336)

## 三、为什么值得记

1. **身份先于能力，成了企业 AI 的新卖点。**今天的竞争焦点不再是“谁的模型更强”，而是“谁能被授权、被审计、被追责”。一个不能独立持有身份的 agent，就只能借用员工登录态——出了事无法归因，也进不了正式业务流程。

2. **“默认零权限 + 单点审批”是当前最优解，但不是终局。**Perplexity 把 sign-off 收敛到唯一 owner，是在防“多人七嘴八舌谁都能放行”；代价是 owner 变成瓶颈。真正的规模化路径大概是把审批也拆成规则：哪些动作永远自动放行、哪些必须人工、哪些直接禁止。

3. **互审不等于正确。**两个 agent 读同一份错误 brief 后互相确认，只会把错误变成共识。这和 11-24 的判断者独立性、12-04 的考场识别是同一个病根：没有独立信息源时，多智能体只是一个更贵的回音室。判断多 agent 是否值得，要看评审方有没有拿到写作者看不到的证据。

4. **最实用的答案在工程习惯里，不在产品发布里。**把重复纠正从 prompt 迁到 lint：prompt 是请求，模型在长会话里会把它和一堆上下文一起权衡掉；lint 是检查，每次写文件都跑一遍、精确报出行号。前者靠说服，后者靠执行——这和今天所有“ agent 治理”产品的底层逻辑其实是同一条。

## 四、可行动

- [ ] 给在用的编码 agent 加一个 PostToolUse hook：对每次 Edit/Write 跑 ruff，只开你反复纠正过的那几条规则（如 TID251、DTZ005），把报错原文回喂给 agent，而不是再打一遍字。
- [ ] 试用任何“AI 同事”产品前，先写下四个字段：owner 是谁、默认权限清单是什么、哪些动作必须人工批准、审计日志在哪看；四项有一项答不出就别接到真实业务上。
- [ ] 拿一个真实任务做 A/B：1 个 agent 对 3 个 agent，对比 token 消耗、耗时和返工次数；质量持平就留单 agent，别为“多人协作”的叙事多付钱。
- [ ] 若要让 agent 对外发消息或拨打电话，先定死身份披露话术和“结果回执通道”——通话/邮件结束后谁能看到转写或结构化结果，没有回执就别开这个权限。
- [ ] 把 AI 同事纳入现有入职/离职流程：离职即回收邮箱、凭证和注册表中的身份，避免留下无人认领的僵尸 agent 账号。

## 五、术语卡

| 术语 | 解释 |
|---|---|
| Team mini | Google 的团队型智能体，有独立企业身份、邮箱与 Workspace 账号，默认零私有数据权限，需像新员工一样逐项授权 |
| Sign-off gate | 审批门：agent 在发送、发布、提交前必须停下等人确认的节点；Perplexity 把它收敛到唯一 Project owner |
| Multiagent effort level | Perplexity 的高难任务模式，lead agent 把任务拆给跑在不同前沿模型上的多个 agent，再汇总为一个答案 |
| PostToolUse hook | 在 agent 写完文件之后触发的确定性脚本，可强制执行 lint 而不依赖模型自己记得规则 |
| TID251 / DTZ005 | ruff 的两条规则：禁用指定 API（如 requests 改 httpx）、要求 datetime 带时区；是“把口头纠正写成机器检查”的典型例子 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
