# 2026-11-29｜造 Agent 的变少，管 Agent 的排满了榜单

> GitHub AI 周榜前列没有一个新 agent 框架，全是监督、编排、复用 agent 的工具——能力不再稀缺，稀缺的是有人看着它跑。

**标签**：`#Agent工程` `#开源动态` `#人机协作`
**生成时间**：2026-11-29 11:15（北京时间）

---

## 一、今日观察

今天的 GitHub AI 热榜呈现出一个结构性信号：**榜单前排已经没有"再来一个 agent 框架"的项目了，排满的是"管 agent"的工具**。我把六个仓库的真实数据（今天用 GitHub API 逐个核验，非聚合站转述）排成一张表：

| 仓库 | 定位（官方描述） | Star 数（11-29 实测） | 增速口径 |
|---|---|---|---|
| [stablyai/orca](https://github.com/stablyai/orca) | 用自己的订阅跑一队 bot（Claude Code、Grok、Codex 等） | 143,880 | 聚合站称 7 日 +9,156 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 从手机/任意设备远程操控本机的编码 agent | 83,057 | 聚合站称 7 日 +14,536 |
| [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | "stay in the loop"：对 agent 的计划做批注、审批、评审 | 15,576 | 聚合站称 7 日 +1,596 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 遵循 Agent Skills 开放标准的技能库，跨 Gemini CLI / Claude Code / Cursor | 13,941 | 聚合站称 7 日 +2,616 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | agent 把应用逐段改写成 Rust，每段对照原行为验证 | 11,175 | 11-16 上线十天破万星，两天再涨约 1,100 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 有自己"电脑"的个人 agent，在真实网站上跑腿、行动前先问 | 4,907 | 新面孔 |

把这张表和同期新闻并排看，故事更完整：Railtown（11-27）发布了用**历史 agent 执行数据**对比候选模型能力的评测功能——连"评估用哪个 agent"这件事本身都开始产品化；Cognition 的新一代长程编码模型 SWE-2.1 主打"同任务推理速度约 10 倍"（🟡 厂商口径）。

我的读法是：**agent 的能力层正在快速收敛，差异化全部涌向了管理面**。谁来看、谁来批、怎么把多个 agent 排成一队、怎么复用上一次的轨迹——这些一年前写在流程文档里的东西，正在变成独立的产品品类。这跟"模型能力见顶"无关，而是经典的基础设施规律：当引擎不再稀缺，仪表盘和调度台就值钱了。

---

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

1. **GitHub 六大"管 agent"仓库数据实核** 🟢 — 今天用 GitHub API 直接核验：Orca **143,880** 星、T3 Code **83,057**、plannotator **15,576**、stitch-skills **13,941**、rust-anything **11,175**、nod **4,907**，全部为 TypeScript/Rust 活跃仓库（pushed_at 均在 11-28/11-29）。7 日增速数字出自聚合站（[AI榜单](https://aitujian.cn/trending.html)、[GitHub AI 排行榜](https://cataito.com/zh/ranking)），绝对值以 API 为准。
2. **rust-anything：agent 干重活的标准动作是"逐段验证"** 🟢 — 官方描述即方法论："Rewrite your app in Rust, piece by piece, checked against the original at every step"，支持十种源语言。11-16 上线，十天破万星（[AI Agent GitHub Digest 2026-11-27](http://quidproquo.cc/posts/daily/2026-11-27-ai-agent-github-digest)），11-29 API 实测 **11,175** 星，增速自洽。
3. **腾讯混元发布 3D 大模型 Hy3D 3.6** 🟢 — 11-27 上线腾讯云 TokenHub API 及三个创作平台，重点优化高模与 PBR 材质贴图，官方称组件边界更清晰、生成的 3D 资产更易编辑；混元 3D 创作服务每日提供 5 次免费额度。来源：[腾讯云公告（news.qq.com）](https://news.qq.com)、[AI Impact Hub 11-29 日报](https://www.aiimpacthub.com/ai-news/2026-11-29)、[艾媒网 11-28 产品讯息](https://www.iimedia.cn/c1088/120938.html) 多源一致。
4. **知乎与 DeepSeek 展开内容合作** 🟢 — 11-27 起，知乎通过数据开放平台向 DeepSeek 网页端/移动端开放问答、文章、热榜等内容的检索能力；内容被引用时展示来源标识、标题与创作者信息，可跳转原文。这是内容平台与模型厂商之间"检索授权 + 溯源标注"的成体系案例。来源：[艾媒网](https://www.iimedia.cn/c1088/120938.html)。
5. **鸿海研究院发布 FoxBrain v2.1** 🟢 — 11-27 发布，31B 参数，官方称可在单台配置合适的 AI 服务器上运行，在台湾主权 AI 基准中文组件得 **96.2%**（分数为厂商自报口径）。企业级本地部署又多一个选项。来源：[AI Impact Hub 11-29 日报引 hhri.foxconn.com](https://www.aiimpacthub.com/ai-news/2026-11-29)。
6. **CrewAI 1.15.45 修复两个安全问题** 🟡 — 修复拒绝空密码认证并改用常数时间比对、跨域重定向不再夹带凭证。仅见单一博客转述，升级前请自行核对官方 release notes（[Digest 11-27](http://quidproquo.cc/posts/daily/2026-11-27-ai-agent-github-digest)）。

---

## 三、为什么值得记

1. **榜单结构本身就是情报。** 连续观察这份榜单会发现，"agent 框架"类项目的相对位置在下降，"编排/监督/复用"类项目在抢前排。判断生态走向，看资金和榜单往哪流，比看单个发布会更早。
2. **"人在环"正在从合规要求变成产品面。** plannotator 的定位一句话就是 "stay in the loop"——批注、审批、一键反馈。11-24 那篇写的是自动判断者的独立性，今天这批工具补上了另一半：自动闸门管不了的场景最终要回到人，而人需要趁手的工具，否则监督就是一句空话。
3. **rust-anything 指出了 agent 干大活的通用模式。** 不是"给 agent 更大权限一次做完"，而是"逐段执行 + 每段对照原行为"。这个模式可以从 Rust 重写迁移到任何高风险批量改造：数据库迁移、API 版本升级、依赖替换。
4. **生成模型开始按下游工作流设计输出。** Hy3D 3.6 主打的不是分数而是"组件边界更清晰、资产更易编辑"——垂直生成模型的竞争力正在从"生成得多真"转向"接下去好不好改"，这对所有内容生成管线（3D、视频、文档）都是同一个信号。

---

## 四、可行动

- [ ] 把 `https://api.github.com/repos/<owner>/<repo>` 存成 shell 函数，以后看到"7 日涨 N 星"先用 API 核绝对值再看增速，聚合站数字只当方向参考。
- [ ] 在 Orca 与 T3 Code 里挑一个试用：如果你已经常跑 Claude Code/Codex，先试 T3 Code 的远程接管（手机批任务），团队场景再试 Orca 的 bot 队列。
- [ ] 给自己的 agent 工作流抄一个 rust-anything 模式：任何批量改造任务，拆成段、每段完成后与改造前行为做一次对照 diff，再进下一段。
- [ ] 若项目在用 CrewAI，核对版本是否 ≥1.15.45（空密码认证与重定向凭证两处修复）；升级前以官方 release notes 为准，别只信二手转述。
- [ ] 做 3D/游戏资产管线的团队，用混元 3D 创作服务的每日免费额度实测 Hy3D 3.6 的"可编辑性"：生成的资产在你的建模软件里拆组件顺不顺手，这比官方截图更能说明问题。

---

## 五、术语卡

| 术语 | 解释 |
|---|---|
| 人在环（Human-in-the-loop） | 在 agent 自动执行的关键节点插入人工审批/批注，plannotator 把这个流程做成了可视化工作台，而不是靠口头约定 |
| Agent Skills 开放标准 | 一种跨编码 agent 通用的技能描述规范，同一份技能库可在 Gemini CLI、Claude Code、Cursor 等不同 agent 中复用，避免绑定单一厂商 |
| Bot Fleet（agent 舰队） | 用一份已有订阅同时驱动多个 agent 实例并行干活，Orca 的核心概念；调度、排队与结果回收是它的主要工程量 |
| 逐段对照验证 | 把大改动拆成小段，每段完成后与原实现的行为做对照，保证"改了但没改坏"；rust-anything 将其固化为 agent 技能 |
| 溯源标注（Attribution） | 模型回答引用外部内容时展示来源标识与原文链接，知乎×DeepSeek 合作是内容平台侧成体系落地的代表案例 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
