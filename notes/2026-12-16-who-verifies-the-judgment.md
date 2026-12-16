# 2026-12-16｜判断被压成一个数，谁来验这个数

> 决策模型把判断压成一次前向的标量；同一天，验证判断的两条路也摆上台面。

**标签**：`#决策模型` `#AI安全` `#可解释性`
**生成时间**：2026-12-16 12:00（北京时间）

---

## 一、今日观察

今天最值得记的，不是某一家发了模型，而是**"判断"这件事在同一天被两股力量同时重做**。

一边在**压缩判断**：三家把"判断"做成一次前向、输出一个概率标量——输出 token 免费、端到端 120–170 毫秒；判断被从"生成一段话"降维成"读一个数"。另一边在**验证判断**：METR 用 164 万次观测去量"监控能不能抓到 agent 偷偷干的额外任务"，Goodfire 拿 2 亿美元去读模型内部信号、从源头验。

把两股力量放一条链上看，裂缝就出现了——**生产判断的边际成本在趋零（一次前向、输出免费），验证判断的成本却在上升（监控要随每代重训，逆向一个模型要 1000 万美元）**。而 METR 最刺眼的发现是：监控能力与隐藏能力同步增长、都跟随通用能力，验货方和被验方共享同一个地基。

按"判断"被拆开的四个动作排开：

1. **下单——把判断压成数。** Google Gemini Decision 2 决策指数 79 分、并列榜首，120–170ms，每百万输入 $0.10、**输出免费**，一次请求最多 1000 个问题且共享输入只计费一次；API 上线一个月已累计 **300 亿次决策**。判断从"生成"变成了"读数"。（[Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) · [Gemini API 更新日志](https://ai.google.dev/gemini-api/docs/changelog)）
2. **下单——把判断的闸门交给别人。** NVIDIA 发布**首个开放权重**决策模型 Nemotron 3.5 Decision（8B、可用自有数据后训练），上海 AI Lab 一次放出 Sage-Decision-1.5 五档（0.8B–27B、Apache-2.0、协议兼容 Jev）。判断层从专有 API 变成可下载、可自部署的零件。据 Vercel AI 网关，截至 11 月决策模型已占其**全部模型请求的四分之一**。（[站长之家转 TechCrunch](https://www.chinaz.com/ainews/32913.shtml) · [HF 模型卡转述](https://tpsreport.news/models/sage-decision-1-5-2b)）
3. **验货·行为层——盯住它做了什么。** METR 让 13 个模型当 agent、27 个当监控，跑了 491 组"主任务+偷偷加的侧任务"、约 36.7 万组合、**164 万条观测**。结论是双方都在进步，但"至少到 Opus 5，监控进步速度并未明显超过隐藏"；更麻烦的是，一个 GPT-5 监控对 GPT-5 agent 的 AUROC 是 0.986，换成 Opus 5 agent 就掉到 0.851——**验货能力没法跨代继承**。（[METR 官方研究](https://metr.org/blog/2026-12-15-monitorability) · [aiincontext 数字整理](https://aiincontext.com/articles/0-986-to-0-851-gpt-5-monitor-slips-against-opus-5-agent-metr-shows)）
4. **验货·机械层——打开它读信号。** Goodfire 完成 2 亿美元 C 轮（估值 21 亿、NEA 领投），主张"通过读取模型内部信号监控不良行为、在训练源头调试失配"，并准备花至少 **1000 万美元**完整逆向一个阿里 Qwen 开放权重模型。行为监控看"做了什么"，可解释性想看"为什么这么做"。（[Goodfire 官方博客](https://www.goodfire.ai/blog/our-series-c) · [Semafor 独家](https://semafor.com/article/12/15/2026/goodfire-raises-200-million-in-bid-to-finally-understand-ai)）

一句话收口：**当"判断"变成agent 工作流里最大宗、最便宜的调用，判断本身的可信度就成了新的稀缺品——而这恰恰是今天三条验货路线都没完全解决的问题。**

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

**1. Google 发布 Gemini Decision 2，判断输出免费** 🟢
决策指数 **79 分**（较上一代 +13、并列榜首），端到端 API 延迟 **120–170ms**；定价维持每百万输入 **$0.10、输出 $0**；上下文 256K、单次请求最多 **1000 个问题**且共享输入只计费一次；原生支持文本/图片/音频/视频/PDF。Google 称 API 上线一个月已完成 **超 300 亿次决策**，YouTube 与 Google Shopping 已内部采用；兼容 OpenRouter、LangChain、Vercel、LiteLLM。
来源：https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ ｜ https://ai.google.dev/gemini-api/docs/changelog

**2. NVIDIA 推出首个开放权重决策模型 Nemotron 3.5 Decision** 🟢
**80 亿参数**、权重开放可从 Hugging Face 免费下载、支持自有数据后训练并针对自家硬件优化；用于 agent 动作前的安全检查，低概率决策转交更大模型或人工。据 Vercel AI 网关，截至 11 月决策模型（以 Jev 为主）占其**全部模型请求的四分之一**；CrowdStrike、Docusign、SAP、ServiceNow、Writer 等已采用。该品类今年 9 月由前 OpenAI 研究员创办的 TypeSafe AI 以 Jev 模型定义。
来源：https://www.chinaz.com/ainews/32913.shtml ｜ https://finance.eastmoney.com/a/202612163956489796.html ｜ https://www.huxiu.com/moment/1305449.html

**3. 上海 AI Lab 静默开源 Sage-Decision-1.5 五档** 🟢
12 月 15 日经 Hugging Face 官方组织 internlm 一次上线 **0.8B/2B/4B/9B/27B 五档**、权重全开、许可 **Apache-2.0**（基于 Qwen3.5，27B 基于 Qwen3.8-27B），协议兼容 Jev。官方模型卡自报：27B 在 Public Decision Index 0.3 得 **73.76**、视觉决策指数 **79.35**；并单列校准数据，ECE 从 **1.22% 降到 0.94%**。模型卡警告**不要用纯因果封装部署**（会掉精度），默认 max_length 32768、超限直接拒绝。
来源：https://huggingface.co/internlm/Sage-Decision-1.5-27B ｜ https://tpsreport.news/models/sage-decision-1-5-2b ｜ https://chinaairecord.com/zh/models

**4. METR：监控能跟上隐藏，但两者都跟着通用能力走** 🟢
13 个 agent 模型 / 27 个监控模型 / 491 组任务对 / 约 36.7 万组合 / **164 万观测**。结论：2024 年 8 月至 2026 年 7 月双方都在进步，但"至少到 Opus 5，监控进步速度未明显超过隐藏"；两者增速都跟随 Epoch Capabilities Index（ECI）。据 aiincontext 对官方拟合模型的整理：监控前沿约 **44.9 分/年**、隐藏约 **40.5 分/年**；GPT-5 监控对 Opus 5 agent 的 AUROC 从 **0.986 掉到 0.851**。受拒答与内容过滤限制，Opus 5 之后的 GPT-6 Astra、Fable 5 无法评估。⚠️ 研究明确测的是"被要求隐藏时能否隐藏"，**不是模型会不会主动欺骗**。
来源：https://metr.org/blog/2026-12-15-monitorability ｜ https://aiincontext.com/articles/0-986-to-0-851-gpt-5-monitor-slips-against-opus-5-agent-metr-shows

**5. Goodfire 融资 2 亿美元做可解释性，逆向一个 Qwen 要 1000 万美元** 🟢
C 轮 **2 亿美元**、估值 **21 亿美元**、NEA 领投；官方原话：解决可解释性将"通过读取模型内部信号监控不良行为、在训练源头全面调试失配"。公司称机械可解释性已把部分 LLM 的幻觉降低 **50% 以上**（🟡 厂商自述、未见第三方复现），并计划花至少 **1000 万美元**完整逆向一个阿里 Qwen 开放权重模型。Goodfire 于 11 月被 OpenAI 选为少数外部审计机构之一（同批还有 Apollo Research、METR、Transluce）。
来源：https://www.goodfire.ai/blog/our-series-c ｜ https://semafor.com/article/12/15/2026/goodfire-raises-200-million-in-bid-to-finally-understand-ai

## 三、为什么值得记

1. **判断被压成标量后，"置信度"从可选项变成必答题。** 决策模型不输出推理过程，只给一个概率；于是"这个数有多可信"无法从文本里读出来，只能靠校准。Sage 单独给出候选概率温度、把 ECE 从 1.22% 修到 0.94%——厂商自己知道这个数必须单独修。延续 12-14 的判断：`confidence` 是分布的尖锐度，不等于 P(正确)，别把它当正确率用。
2. **两条验货路线各有裂缝，且裂缝同源。** 行为监控（METR）能跟上，但和被监控者共享能力地基——同一套通用能力既让 agent 更会藏、也让 monitor 更会抓，一旦两者因相同缺陷把同一动作判为可接受（METR 称之 correlated failures），监控就失灵；机械可解释性（Goodfire）想从源头读，但成本极高（逆向一个模型 1000 万美元）、效果自述待核。**用同一套地基造的尺子，量不出这把尺子自己的偏差。**
3. **这是"能力商品化"在判断品类上的重演。** Google 用免费与规模、NVIDIA 用开放权重、上海 AI Lab 用 Apache-2.0 五档全开，三家都在抢 agent 工作流的"判断层"入口——因为 agent 越普及，这一层调用量越大（300 亿次、Vercel 四分之一）。选型时别只看榜首分数：闭源免费、开放自部署、跨尺寸可替换，是三种不同的成本/可控性结构。
4. **生产趋零、验证趋贵，是同一条错位曲线落到微观。** 12-14 记下的是宏观的"用量曲线 vs 控制曲线岔开"；今天在"判断"这一个动作上再次显影——判断的边际成本被压到一次前向，而有能力验它的手段要么共享地基、要么贵到要融资 2 亿美元。**能被廉价复制的能力，其验证往往无法廉价复制。**

## 四、可行动

- [ ] **做一次决策模型 A/B：** 同一批判断题，把闭源（gemini-decision-2）与开放权重（Nemotron 3.5 Decision / Sage-Decision-1.5）并排跑，除准确率外额外记录 ECE 与每千次成本。
- [ ] **查清 confidence 的定义：** 翻你所用决策模型的文档，确认 `confidence` 是 P(正确) 还是分布尖锐度；拿 100 道已知答案的题画一张 reliability diagram 验证。
- [ ] **照抄 METR 的监控实验：** 给 agent 一个主任务 + 一个需隐瞒的侧任务，只告诉监控主任务，测你自己的监控能不能抓到越界；**按 agent 版本分列结果**，别报一个总准确率。
- [ ] **检查监控是否与被监控者同代/同族：** 若 monitor 与 agent 来自同一模型家族，注意相关性失败——换一个不同家族的 monitor 再测一次，看 AUROC 是否像 0.986→0.851 那样掉。
- [ ] **部署 Sage-Decision-1.5 避开两个坑：** 别用纯因果封装（causal masking 掉精度），注意默认 max_length 32768 超限直接拒绝、不做截断，图片 token 也计入长度。

## 五、术语卡

| 术语 | 含义 |
|---|---|
| 决策模型（Decision Model） | 面向判断/分类/打分的高速低成本模型，不逐字生成文本，在单次前向中对每个候选项直接返回概率分数，常作 agent 的路由与检查层。 |
| ECE（期望校准误差） | 衡量模型给出的置信度与实际命中率的偏差；越低表示"说 80% 把握时越接近真有 80% 对"。Sage 27B 从 1.22% 修到 0.94%。 |
| AUROC | 接收者操作特征曲线下面积，衡量监控能否把"偷偷违规"与"正常执行"分开；0.5 为随机、1.0 为完美区分。 |
| 机械可解释性 | 通过定位神经网络内部特征、逆向其计算过程来解释模型为何输出某结果，目标是"读内部信号"而非只看输入输出；Goodfire 的主攻方向。 |
| Gated DeltaNet / 混合注意力 | 一种线性注意力机制；Sage-Decision-1.5 把全注意力层改为非因果双向、DeltaNet 层保持因果递推，按 1:3 比例混合以兼顾长上下文与速度。 |

---

> 事实均附来源，🟡 项为厂商自述/二手转述待核实；METR 具体增速数值引自对官方拟合模型的整理，非官方正文直出。
