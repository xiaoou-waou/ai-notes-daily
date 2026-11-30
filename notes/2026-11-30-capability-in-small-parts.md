# 2026-11-30｜能力正在拆成"小件"出售

> 性格用 67MB 的 LoRA 装、推理外挂靠 30B 小模型、经验靠 681 份报告蒸馏的技能包——但小件几乎都不随附尺子。

**标签**：`#开源模型` `#小模型` `#Agent工程` `#模型选型`
**生成时间**：2026-11-30 12:10（北京时间）

---

## 一、今日观察

今天的几条动态拼出了同一个方向：**能力的获取方式正在从"换一个更大的模型"，变成"给现有模型装一个更准的小件"**。性格、推理增强、领域经验，各有各的小件形态：

| 小件 | 形态 | 插在哪 | 尺子是否随附 |
|---|---|---|---|
| Verre（Moeru AI） | **67MB LoRA**，只调注意力层 | 26.4B 开源底座 Inkling 2 Mini | ❌ 零基准分，10 组自选对照 |
| Namazu Small（Sakana AI） | 30B-A3B 整机（检索增强推理） | NVIDIA Nemotron 3 Nano 预训练基座 | ⚠️ 自报 25 项基准，权重未放出 |
| Claude-BugHunter（社区技能包） | 85 个技能 + 16 条斜杠命令 | Claude Code | ⚠️ 模式可溯源（681 份公开漏洞报告），但无有效性评测 |

三件事的共同点不只是"小"：**它们都没有随附一把可信的尺子**。Verre 一张基准表都没有；Namazu Small 的 25 项基准是 Sakana 自己跑的；BugHunter 的"85 个技能好不好用"没有任何第三方验证。小件化的门槛在降低，但鉴定小件的成本正在转嫁到用户头上。

更麻烦的是第四件事：**插槽本身也会漂移**。谷歌 Antigravity 的模型选择器正在批量换血——官方页面上 Claude Sonnet 4.6 (thinking)、Claude Opus 4.6 (thinking)、GPT-OSS-120b 都被标注了移除脚注。今天你在用的"大模型"可能下个月就从选择器里消失。这反过来强化了小件的价值：**把语气、领域经验这类能力装在自己能控制的层（LoRA、技能包、外挂工具），比绑死在某一个大模型上更抗漂移。**

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

**1. Moeru AI 发布 Verre-26B-A3B-Preview-1129：67MB LoRA 改掉一个 26B 模型的说话方式** 🟢
11 月 29 日发布，基于 Thinking Machines Lab 的 Inkling 2 Mini（总参数 **26.4B、每 token 激活 3.4B**，MoE 架构，原生 100 万 token 上下文）做后训练，目标是去掉客服腔、说教和过度免责声明。LoRA 适配器**仅 67MB**、只调注意力层，知识所在的专家层、视觉模块和上下文不动；提供完整权重（20.2GB）、GGUF（推荐 MXFP4 版约 **14GB**，可本地跑）和 LoRA 三种下载，Apache 2.0 继承自底座。官方建议**不加系统提示词**直接用。注意：博客和模型卡**没有给出任何公开基准分数**，"能力保持不变、更少说教"均为厂商自述，去免责声明后的安全表现也未公布评估。
来源：[Moeru AI 官方博客](https://blog.moeru.ai/introducing-verre/)、[Hugging Face 模型卡](https://huggingface.co/moeru-ai/Verre-26B-A3B-Preview-1129)、[官方 X 帖](https://x.com/moeru_ai/status/2126989758563782671)、[Dev48 独立分析](https://dev48.org/en/articles/verre-26b-a3b-preview-1129-inkling-2-mini-without-the-lecture)

**2. DeepSeek 官方实锤：昇腾 950 上稀疏注意力预填充跑到硬件峰值的 98.5%** 🟢
FlashMLA 官方 README（本笔记写作时经 GitHub 直接核对）2026.11.26 更新写明：华为昇腾 NPU 上稀疏注意力 **Prefill 达 425 TFlops（98.5% 硬件峰值）、Decoding 372 TFlops（86.1%）**；9 月底首版为 410/360 TFlops（95%/83%）。同页给出 B200 上融合算子 1460 TFlops（prefill）作参照——**昇腾约为其三分之一**，单卡绝对差距仍在。这是厂商自测口径，但数字和口径都写在官方仓库里，可复核。
来源：[FlashMLA 官方仓库 README](https://github.com/deepseek-ai/FlashMLA)

**3. Claude-BugHunter 登上 GitHub 热榜：681 份公开漏洞报告蒸馏成 85 个技能** 🟢
单日 star 增量居首（聚合站报约 +1367）。经 GitHub API 实核：**28,806 stars**，仓库描述明确为"面向 Claude Code 的漏洞挖掘技能包——85 个技能、16 条斜杠命令、**681 份已披露报告的模式按 24 类核心漏洞整理**，另附企业身份与基础设施攻击矩阵"。本质是把人类红队经验固化成 agent 可直接调用的流程。⚠️ 只适合授权测试环境。
来源：[GitHub 仓库](https://github.com/elementalsouls/Claude-BugHunter)（API 实核）、[掘金趋势榜](https://juejin.cn/post/7713100313707954185)

**4. Sakana AI 发布 Namazu Small：30B 小模型自报均分超过 4 倍大的 Nemotron 3 Super** 🟡
11 月 25 日公告（多家科技媒体 11-28 前后转述）：基于 **NVIDIA Nemotron 3 Nano 预训练基座**（30B-A3B）自行继续预训练+后训练，在自家 **25 项基准**上均分 **60.1**，超过同尺寸的 Nemotron 3 Nano（50.2）和约 4 倍大的 Nemotron 3 Super（120B-A12B，56.2）。强项集中在检索增强任务：BrowseComp **73.5**（Super 仅 36.1）；弱项诚实暴露：闭卷知识 SimpleQA Verified 仅 **6.8**（Super 18.1）。私有化部署细节预计 12 月公布；**权重尚未放出，全部分数为厂商自报**，待官方源直接核实。
来源：[EtherNinja 转述官方公告](https://etherninja.org/sakana-ai-releases-namazu-small-a-30b-open-model-built-on-nemotron-3-nano)、[Aidose 报道](https://www.aidose.in/news/sakana-ai-releases-namazu-small-30b-reasoning-model)、[CrazyCodersLab 拆解](https://crazycoderslab.com/sakana-namazu-small-30b-reasoning-model-nemotron-3-nano-beats-nemotron-3-super-benchmarks-2026)

**5. 谷歌 Antigravity 模型选择器批量标注移除： Claude 4.6 两款 thinking 与 GPT-OSS-120b 在列** 🟡
星媄日报（11-30）称官方产品页写明 Gemini 4 Argon、Gemini 3.8 Flash、Claude Sonnet 4.6 (thinking)、Claude Opus 4.6 (thinking)、GPT-OSS-120b 将于 11 月 30 日移除。**本笔记直接抓取了官方页面核对**：页面上 Claude Sonnet 4.6 (thinking)、Claude Opus 4.6 (thinking)、GPT-OSS-120b 确实带移除脚注，但脚注原文写作 "**Will be removed on November 2, 2026**"，与日报所称"11 月 30 日"**日期不一致**，页面为 JS 渲染、可能缓存口径不同。无论哪个日期成立，"产品内模型名录快速换血"这件事本身是实锤的；具体日期 🟡 待官方更新核实。
来源：[Antigravity Choose a model 官方文档](https://antigravity.google/docs/models/)、[星媄数据 11-30 日报（转引）](http://mp.weixin.qq.com/s?__biz=Mzk0MzUzMjgxNQ==&mid=2247484253&idx=1&sn=d63c36edbaf6ebd3c7f5adc3a9d0f28f&chksm=c23ddb7d486418de3fcf9136b3fcb8f955965aa8ef0b2ed04faaee1ec8128d1c1027324fe3f9#rd)

## 三、为什么值得记

**1. "语气/性格"与"知识/能力"在权重里是分层的，而且可以单独换装。**
Verre 用 67MB（约占完整权重的 0.3%）只调注意力层就改变了整个对话人格，还声称知识层完好。这意味着选型时"这模型说话太端着"不再需要换模型——先找有没有人做了对应底座的 LoRA。社区正在把"后训练"从实验室工作降格为插件工作。

**2. 小模型+工具的天花板比想象中高，但短板也划得很清楚。**
Namazu Small 的自报数据呈现出干净的跷跷板：带搜索的场景赢 4 倍大的模型，闭卷知识反而垫底。这基本坐实了一个架构判断——**参数量的杠杆正在从"记忆"转移到"会不会用工具"**，知识可以外包给搜索引擎，但外包之后模型就必须诚实标注"我离了搜索不行"。这个跷跷板可以直接抄进你自己的选型评估表。

**3. 经验资产的新形态是"技能包"，而不是文档。**
681 份漏洞报告 → 24 类模式 → 85 个可执行技能，这是披露文档的第三次形态转换（文本 → 数据库 → agent 技能）。对组织的启示：内部复盘文档应该按"能否变成 agent 可调用技能"来整理，否则它们只是躺在知识库里的死重量。

**4. 无尺子发布正在成为社区小件的常态，鉴定责任转移给了用户。**
Verre 零基准、Namazu 自报、BugHunter 无第三方验证——小件时代的默认状态就是"没有独立评测"。好消息是 Verre 和 BugHunter 都可本地复现验证，这比信任何榜单都靠谱。

## 四、可行动

- [ ] 下载 [Verre 的 MXFP4 GGUF（约 14GB）](https://huggingface.co/moeru-ai/Verre-26B-A3B-Preview-1129-GGUF) 在 llama.cpp 里跑一组同题对照（记得按官方建议**不加系统提示词**），亲自验证"67MB 换性格"到底代价多大——它没有基准分，你自己跑一组就是尺子。
- [ ] 把 Namazu Small 的"强项/弱项清单"抄成自评模板：给自己的检索型应用逐项标注哪些指标靠工具、哪些靠参数记忆，闭卷短板要不要用 RAG 补。
- [ ] 审计你管道里硬编码的模型名：Antigravity 正在批量换血模型选择器，任何绑死单一模型名的调用都要有降级/回退配置——今天标 🟡 的这条日期可能不准，但换血趋势是真的。
- [ ] 看一遍 [Claude-BugHunter 的技能组织方式](https://github.com/elementalsouls/Claude-BugHunter)（681 份报告 → 24 类 → 85 技能的三级蒸馏结构），套用到自己团队的复盘文档整理上。仅限授权环境使用。
- [ ] 核对热点仓库时用 `curl https://api.github.com/repos/<owner>/<repo>` 直连取 star 数和 pushed_at，别信聚合站的增速——今天 BugHunter 的数字就是这么实核的。

## 五、术语卡

| 术语 | 解释 |
|---|---|
| LoRA | 低秩适配（Low-Rank Adaptation）：冻结原模型权重、只训练一对小矩阵的微调方法，产物可以小到几十 MB，像插件一样插到底座上（Verre 的 67MB 就是一个）。 |
| MoE / 激活参数 | 混合专家架构：总参数很大但每个 token 只激活其中一部分（如 26.4B 总参 / 3.4B 激活），推理成本远低于同总参的稠密模型。 |
| 闭卷知识（closed-book） | 模型不联网、不查文档、仅凭参数记忆答题的任务；检索增强型小模型在这里往往明显吃亏（Namazu Small 的 SimpleQA 6.8 分即此类）。 |
| 技能包（skill bundle） | 把领域流程和经验固化成 agent 可直接调用的技能集合（含说明、命令、检查清单），如 BugHunter 的 85 个技能；区别于"给模型塞文档"。 |
| 模型退役（deprecation） | 服务商从产品/API 中移除某模型版本的行为。在模型选择器层退役不等于 API 关停，但意味着依赖该入口的应用必须迁移或降级。 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
