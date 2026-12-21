# 2026-12-21｜上下文竞赛的下半场：不是装得下，而是用得上

> 模型、检索、缓存同时省 token，真正的指标应从“最大上下文”转向“有效上下文”。

**标签**：`#Agent` `#RAG` `#推理优化` `#开源模型`
**生成时间**：2026-12-21 12:02（北京时间）

---

## 一、今日观察

近 72 小时的另一条主线，不是“谁的上下文更长”，而是“谁能让每一段上下文更值钱”。Google 用更短输出压低成本，Meta 用 KV 量化把百万上下文塞进消费级内存，NVIDIA 用稀疏激活降低计算开销，Google Cloud 又试图在模型动手前，先用代码图减少无效阅读。

| 环节 | 今天的例子 | 正在优化的量 | 不能直接外推的结论 |
| :--- | :--- | :--- | :--- |
| 生成 | Gemini Helium | 输出 token、重复读文件 | 默认档提升不等于所有任务都省 |
| 读取 | SpannerCG | 检索轮次、输入 token | “最多省 50%”是内部测试上限 |
| 驻留 | Muse Glimmer 1.5 | 权重与 KV cache 内存 | 装得下 1M 不等于 1M 下速度不变 |
| 计算 | Nemotron Cascade-3 | 每 token 激活参数 | 旧基准高分不等于新终端基准过关 |
| 交互 | GPT-Live-1.2 | 会话时长、视频与工具成本 | 每分钟单价不等于完整任务成本 |

我的判断：**上下文正在从“容量参数”变成“系统工程指标”。** 选型时要一起核算模型生成了多少、检索送进了多少、缓存占了多少、多少内容真的影响了结果；只比最大窗口，会把浪费误认为能力。

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

### 1. Gemini Helium：少输出，也能追平旧模型的最高分　🟢

Google 于 **12 月 18 日** 正式推出 `gemini-helium`。官方称，在默认思考设置下，输出 token **减少超过 40%** 即可与 Hydrogen 的最高智能分持平；内部实时代码测试中，medium 档预估成本降低 **20%–30%**，重复读文件减少 **54%**。定价为 **每百万输入 1.50 美元、输出 7.50 美元**，统一上下文窗口为 **100 万 token**，但每请求默认 **64K**。

这些收益来自 Google 内部测试，不能直接当作外部项目的节省比例；官方也没有承诺所有任务都以相同幅度下降。

来源：[Google 官方发布](https://china.googleblog.com/2026/12/gemini-helium.html) · [Gemini API 变更日志](https://ai.google.dev/gemini-api/docs/changelog)

### 2. SpannerCG：把“反复找代码”换成图查询　🟢

Google Cloud 于 **12 月 19 日** 发布开源代码图索引器与 MCP 工具 SpannerCG。它把符号定义、调用路径和跨仓库依赖建成图，让 Claude Code、Antigravity、Codex 等智能体查询精确代码片段，而不是持续全文扫描。官方内部 A/B 测试称，智能体最多少用 **50% token**、少做 **65% 工具调用**；Google 同时估计，编程智能体常有 **40%–60%** 的轮次和 token 预算花在找代码上。

“最多”是上限：官方明确说，节省受代码库结构、语言、模型思考强度和 harness 输出限制影响，未披露完整复现实验。共享部署需要 Spanner 环境，个人可用 SpannerOmni Developer 版试用 **90 天**。

来源：[Google Cloud 官方博客](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) · [开源仓库](https://github.com/cloudspannerecosystem/spannercg)

### 3. Muse Glimmer 1.5：百万上下文进入 32GB 内存叙事　🟢

Meta 于 **12 月 18 日** 发布 **30B 稠密多模态模型** Muse Glimmer 1.5，以 **Apache 2.0** 开放权重，并同步开源 `muse-inference`。官方表格显示：启用 **4-bit KV cache 量化** 后，权重加 100 万 token KV cache 的 INT4 版本约占 **22.1 GiB**，NVFP4 版本约占 **21.8 GiB**；Meta 称 **32GB 内存**可容纳百万上下文。

关键限定是：该内存表**不含约 2.5–3.5 GiB 的运行计算与激活缓冲区**。所以“32GB”是模型与缓存的容量口径，不是整机最低配置；也不能据此推断百万上下文下的吞吐与短上下文相同。Meta 公布的 DeepSWE v1.1 **74.1**、OSWorld v2.1 **32.1** 等仍是厂商评测，且新模型使用 xhigh、旧模型使用 high，档位并不完全一致。

来源：[Meta 官方发布](https://research.meta.ai/blog/muse-glimmer-1-5) · [IT之家报道](https://www.ithome.com/1/044/486.htm)

### 4. Nemotron Cascade-3：激活 3B，也要看最难的基准　🟢

NVIDIA 于 **12 月 18 日** 开放 Nemotron-Labs Cascade-3-30B-A3B 权重：总参数约 **30B**、每 token 激活约 **3B**，上下文配置上限 **1,048,576 token**，采用 **Mamba、MoE 与注意力混合架构**，许可是 **OpenMDW 1.1**。模型卡报告 SWE-bench Verified **75.7**、Terminal-Bench 2.1 **85.3**，但 Terminal-Bench 4.1 为 **18.5**。

这组数字比单一“编程模型很强”的标题更有用：同一模型跨基准会出现明显落差，旧终端基准的高分不能替代对最新、更难任务集的验证。分数均为 NVIDIA 自报；模型卡给出了 mini-swe-agent、Claude Code 等评测 harness，但独立复现仍应另做。

来源：[NVIDIA 官方模型卡](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) · [NVIDIA 研究页](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)

### 5. GPT-Live-1.2：实时视频按分钟计费，也按失败模式计费　🟢

OpenAI 的 GPT-Live-1.2 支持全双工语音与实时视频输入。官方 API 价格为：活动音频 **0.05 美元/分钟**、共享视频 **0.07 美元/分钟**、待机 **0.02 美元/分钟**，按秒计费；**后端模型与工具用量另计**。这意味着，视频客服或现场指导机器人的账单不能只乘视频时长，还要叠加推理、检索和工具执行。

OpenAI 同时提醒，模型可能漏掉快速动作、误读小字，或把用户跳过的步骤误判为已完成。对工业巡检、远程维修等场景，“看错了”不是体验瑕疵，而是流程设计输入。

来源：[OpenAI 官方模型文档](https://developers.openai.com/api/docs/models/gpt-live-1.2) · [财联社报道](https://finance.sina.cn/2026-12-19/detail-inkeqyxw5708764.d.html)

## 三、为什么值得记

1. **“省 token”至少有三条不同路径。** Helium 少生成、SpannerCG 少读取、Glimmer 少占用缓存，分别作用在输出、输入和内存上。把它们混成一句“模型更便宜”，会掩盖真正的工程杠杆。
2. **最大上下文很容易制造虚假安全感。** 1M 窗口只回答“能否放进去”，不回答“关键证据是否被注意到”“长上下文下是否变慢”“缓存是否挤爆显存”。有效上下文必须同时考察召回、位置敏感性、延迟和成本。
3. **厂商节省数字适合当假设，不适合当预算。** SpannerCG 的 50% 是内部测试上限，Helium 的成本下降也有任务与档位条件。正确做法是固定自己的仓库、任务集与 harness 做 A/B，而不是把发布博客直接替换进年度预算。
4. **开源小模型的短板开始变得具体。** Cascade-3 在旧终端基准很强，新基准却明显下滑；Glimmer 能本地跑，但知识问答仍是弱项。可落地的组合不是“一个模型包打”，而是本地执行、云端兜底、结构化检索各司其职。

## 四、可行动

- [ ] 取 20–50 个真实仓库任务，分别记录基线、Helium 与本地 Glimmer 的输入/输出 token、工具调用数、耗时和人工返工率；至少重复两轮，避免只测演示任务。
- [ ] 为一个大型仓库建立 SpannerCG 的 A/B：同一批修改需求，一半用文件搜索，一半用图查询；除 token 外，统计漏掉的调用方、误改文件与索引同步延迟。
- [ ] 本地部署 Glimmer 前先做内存预算：权重 + 目标上下文 KV cache + 运行时缓冲区 + 系统余量，并分别测试 32K、128K 与 1M 的吞吐，不把“可加载”当作“可交互”。
- [ ] 给 Cascade-3 做双基准门槛：既看 SWE-bench Verified，也看 Terminal-Bench 4.1；任何选型结论同时附 harness 版本、思考档位与失败样例。
- [ ] 给实时视频 Agent 建一份失败清单：快速动作、小字、跳步、网络抖动、后端工具超时；分别设计“要求重做”“停下确认”和“人工接管”，而不是只提示模型谨慎。

## 五、术语卡

| 术语 | 含义 | 今天为什么重要 |
| :--- | :--- | :--- |
| 有效上下文 | 在任务中真正被检索、注意并影响结果的那部分上下文 | 区别于模型标称的最大窗口 |
| KV cache | 缓存历史 token 的 Key/Value，避免每轮重复计算 | 长上下文与多轮 Agent 的主要内存开销之一 |
| MoE | 混合专家模型，每 token 只激活部分专家 | Cascade-3 以约 3B 激活参数支撑约 30B 总参数 |
| MCP | Model Context Protocol，智能体连接外部工具与数据的协议 | SpannerCG 通过 MCP 向编程 Agent 暴露图查询 |
| Harness | 包裹模型的工具、提示、循环、权限与评测框架 | 同一模型换 harness，分数和成本都可能变化 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
