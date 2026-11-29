# 2026-11-29｜账本开源：从"给权重"到"给施工图"

> 开源的新台阶不是权重，而是"怎么练出权重"的全过程：训练手册、合成数据、RL 配方被一起摊上台面。

**标签**：`#开源` `#合成数据` `#训练工程` `#推理成本`
**生成时间**：2026-11-29 12:55（北京时间）

---

## 一、今日观察

过去一周开源圈的主叙事是"给权重"，这周出现了第二个台阶：**把"权重是怎么练出来的"也开源掉**。三件事在同一条线上：

| 谁在摊账本 | 摊了什么 | 覆盖哪段链路 |
| --- | --- | --- |
| 中国电信星辰团队（Xing4.1-Preview） | 32 页技术报告 + arXiv 论文：8192 张昇腾 910C 上从架构选型、并行策略到 Agent 后训练的完整账本 | 国产芯片上的**预训练 + 集群工程 + 后训练**全链路 |
| NVIDIA（Nemotron 3.5 Parse） | 1888 万条合成训练样本 + 生成脚本 + SFT/RLVR 微调配方 + DFlash2 投机解码模块 | **数据合成 → 微调 → 推理加速** |
| Hugging Face（多 agent 训练实战） | 4 个 agent 共享一个 0.6B 策略的 async GRPO 全流程，含"同预算 best-of-N"对照基线 | **多智能体后训练方法论** |

这三家的共同点：交出的不再是"一次性交付物"（权重、模型卡、跑分），而是**可复现的过程资产**。权重证明"能做出来"，账本证明"照着能再做一次"——后者对被排除在既有生态积累之外的团队（无论是国产算力阵营，还是想自建垂直能力的普通工程团队）价值更大。

有意思的是，OpenRouter 同期发布的成本数据给这件事补了经济动机：今年以来付费 token 实际单价降了 83%，其中厂商官方降价贡献**不足 1%**，大头来自缓存（47%）和用户自发转向开源权重（30%）。换句话说，"教你自己省、自己训"的账本，比"厂商再降一次价"更能改变用户的真实成本曲线。

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

1. **中国电信开源 Xing4.1-Preview，8192 张昇腾 910C 全程训练，32 页技术报告随权重公开** 🟢
   总参数 **2850 亿**（MoE）、单 token 激活 **170 亿**、原生支持 **1M 上下文**，Apache-2.0 协议，提供 MindSpore 与 PyTorch 双格式权重（HF 权重更新于 11-26）。技术报告（arXiv 2611.22115）给出多项工程账本：45 层"矮胖"MoE 替代 60 层深窄结构使训练吞吐 +10%；HSDP 混合分片替代流水线并行端到端吞吐 +16.1%；1024 卡剖析集群上单步耗时从 36.4s 压到 24.5s。SuperCLUE 2026 年 11 月榜智能体场景 **96.2 分**、代码场景 **73.3 分**，均列第三（榜单成绩为发布方援引口径，独立复测待见）。
   来源：[量子位（腾讯新闻）](https://news.qq.com/rain/a/20261128A0EXE100)、[arXiv 技术报告](https://arxiv.org/html/2611.22115v1)、[Hugging Face 模型卡](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)、[知乎详细拆解](http://mp.weixin.qq.com/s?__biz=MzcwMTQ4MTIyOA==&mid=2247485014&idx=1&sn=67db45ed6d13a83f08db39bb04bb1371&chksm=f57e6e33a5b5f130e5ff4862ba7def44d24b4a123f2588d9467ad85f251b73dcf08114f23f5f#rd)

2. **NVIDIA 开源 Nemotron 3.5 Parse 背后的 1888 万条合成训练数据与完整配方** 🟢
   11-26 通过 Hugging Face 博客发布：**998 万条**渲染图表 + **100 万条** HTML 表格 + **790 万条**多语言 OCR 合成页，附生成脚本与 NeMo SFT/GRPO(RLVR) 训练管线，OpenMDW 1.1 商用友好许可；配套 **89.3M 参数 DFlash2 草稿模块**，单 H200 并发 1 下吞吐提升 **7.62 倍**。RLVR 阶段把循环输出的页数从 126 降到 29（-77%）。社区已据此扩展出泰语、波斯语、阿拉伯语版本。
   来源：[Hugging Face 博客（经 Emergent 转述）](https://emergent.sh/news/nvidia-opens-18-9m-nemotron-parse-training)、[AI Tool Insights](https://aitoolinsights.com/nvidia-open-sources-the-training-data-behind-nemotron-3-5-parse)、[DEV Community 解读](https://dev.to/paullovelace/nvidia-just-open-sourced-1888m-training-examples-for-its-document-parser-and-a-762x-faster-way-1e7p)

3. **OpenRouter：付费 token 实际均价年内降 83%，官方降价贡献不足 1%** 🟢
   1 月 5 日 **$0.84**/百万 token → 11 月 16 日 **$0.15**（OpenRouter 官方 11-28 于 X 发布）。归因拆解：缓存 **47%**、用户转向开源权重 **30%**、输入占比变化 5%、折扣 2%；同期付费 token 量增长 **44 倍**而总支出仅增长 **7.6 倍**，Q4 价格弹性降至 **1.2**（Q2 为 5.5），Jevons 效应在四季度明显降温。
   来源：[The Hype 报道（含官方数据拆解）](https://thehype.news/openrouter-token-price-drop-2026)、[ExplainX 分析](https://explainx.ai/blog/openrouter-jevons-paradox-83-percent-token-price-drop-november-2026)、[RSS 聚合（@OpenRouter 口径）](https://rss.bz/zh/digest/2026-11-28)

4. **蚂蚁灵波开源机器人空间记忆双模型 LingBot-Map 2.0 / LingBot-Navi** 🟢
   流式三维重建 + 带空间记忆的导航，均可在机器人端侧本地运行；约 **5.2 公里**城市测试路线平均轨迹误差从 **31.12 米降至 4.72 米**；同步开源技术报告、代码与覆盖 **511 个实拍场景**的数据集。
   来源：[量子位](https://www.qbitai.com/2026/11/513352.html)、[科技 & AI 每日快报（转述蚂蚁灵波/量子位）](http://mp.weixin.qq.com/s?__biz=MzI4NjM2NjA3NA==&mid=2247485275&idx=1&sn=0c8b09c6ce3dbb143ffe75ba86afbca5&chksm=f56bdb11e1ab89364a77c499a3d82009f4f490d126aa7f6286c54f492a6256781efdfef#rd)

5. **Hugging Face 首篇多智能体训练实战：4 个 agent 共享一个 Qwen3-0.6B 策略** 🟡
   TRL async GRPO（一台 H200 跑 vLLM、一台跑训练），单 agent 无法完成的任务上团队成功率从约 **6.6% 升至 82.3%**，单次尝试 token 降约 37%；文中给出的对照值得照抄——未训练团队 best-of-8 重试仅 37.5% 且耗约 103k tokens，训练后 8k tokens 即达成。（原始出处为 HF 官方博客，此处为第三方转述，建议直接读原文核数。）
   来源：[Talking Fingers 日报（转述 HF 官方帖）](https://talkingfingers.net/news/2026-11-27)

6. **Anthropic 开源 claude-code-playground** 🟡
   公开团队自用的 CLAUDE.md、settings.json、hooks 与 skills 配置，逐条附失败尝试与限制说明；官方明确称"非产品化最佳实践"。属于"过程资产开源"在工具链维度的又一个样本。（聚合渠道单一来源，建议直接查 GitHub 仓库核对内容。）
   来源：[AI Atlas 日报转述（@Anthropic GitHub）](http://mp.weixin.qq.com/s?__biz=MzY5ODM5NjY4OQ==&mid=2247484350&idx=1&sn=7e38508c09a43f41e1b7b6d0f89cb9ab&chksm=f5293e29767007a1642b912ee462e830a59bfd5617ffef28de93598f3112fa3c4400753f5a58#rd)

## 三、为什么值得记

- **开源的"解释权"正在从结果转向过程。** 权重是一次性交付，账本是可迁移的方法论。对中国电信这类团队尤其关键：技术报告里明说学术界的训练积累几乎都在 CUDA 上，切到国产框架相当于积累清零——所以 32 页施工图的价值不在帮它刷分，而在让整个国产算力阵营不必每轮迭代从零摸索。这也是判断一次开源"含金量"的新标尺：看它公开的是交付物还是过程。
- **合成数据正在拆掉垂直能力的语料壁垒。** Parse 的路线是"渲染出带真值的变体，再让模型学回去"：图表、表格、多语 OCR 都不依赖真实语料的获取与清洗。这意味着企业自建文档 parser 的门槛从"有没有数据"迁移到"有没有可靠的 verifier"——后者才是新护城河。注意其许可细则：模型走 OpenMDW 1.1，但数据集当时的整包复用许可尚未分配，商用前要逐个数据集核对条款。
- **RLVR 把后训练从"玄学"变成"工程验收"。** Parse 用 GRPO 把循环输出砍掉 77%，HF 用共享策略 GRPO 把多 agent 成功率拉到 82%——两者的共性是奖励由可程序化验证的检查项构成。可以预期：明年开源评测的新焦点会是"谁把 verifier 写得更好"，而不是谁的超参更妙。
- **成本侧写：省钱靠自己，不靠厂商降价。** OpenRouter 的归因里官方降价贡献不足 1%，缓存结构（agent 长前缀稳定、命中缓存计费打折）和开源权重替代才是大头。对技术选型的直接含义：把"缓存命中率"和"开源权重可替代率"当成一级架构指标，而不是等厂商降价。

## 四、可行动

- [ ] 通读 [Xing4.1-Preview 技术报告](https://arxiv.org/html/2611.22115v1)第 4-5 章：HSDP 逐参数零拷贝通信、Muon "单卡债主"去冗余、CPU 绑核隔离三招，评估哪些能直接搬进自己团队的分布式训练配置。
- [ ] 按 [Nemotron Parse 3.5 配方](https://emergent.sh/news/nvidia-opens-18-9m-nemotron-parse-training)做一次领域适配：用自家报表渲染 100-1000 张带真值的合成页，SFT + 写一个 extraction verifier，对照基线 pass@1 变化。
- [ ] 给 RAG/Agent 管道加 DFlash2 式投机解码评估：文档解析吞吐单并发即可测，看 7.62 倍的上限在你的页型上能兑现几成。
- [ ] 审计当前 agent 调用链的缓存形态：把系统提示与工具 schema 固定为稳定前缀、把易变内容后置，按 OpenRouter 缓存占 47% 的口径估算账单潜在降幅。
- [ ] 多 agent 试点先立对照再上报：成功率、token 消耗、消息数三列并排，必须带"同预算 best-of-N"基线（HF 模板），没有基线的多 agent 战报一律不采信。

## 五、术语卡

| 术语 | 解释 |
| --- | --- |
| HSDP（混合分片数据并行） | 超节点内对参数做 FSDP 式分片、超节点间各留完整副本的混合策略，用数据并行维度扛显存切分，替代流水线并行以消除气泡；Xing4.1 实测端到端吞吐 +16.1%。 |
| RLVR（可验证奖励的强化学习） | 用程序化检查（抽取对不对、结构是否可用、是否死循环）当作奖励信号做 RL（如 GRPO），把"训练好不好"变成可自动验收的工程问题。 |
| 投机解码 / 草稿模块（DFlash2） | 用一个极小的草稿模型一次提出多达 32 个 token，主模型一次验证一批；验证为主模型矩阵运算，把串行解码转成并行计算，单并发下吞吐可提升数倍。 |
| 合成数据渲染真值 | 先程序化渲染出"已知标准答案"的图表/表格/页面变体，再让模型学习从图像反推答案——绕开真实语料的采集、标注与隐私问题。 |
| 价格弹性（Jevons 效应） | 单价每降 1% 带动用量增长的百分比；弹性大于 1 时降价反而推高总支出（Jevons 悖论）。OpenRouter 数据显示该弹性已从 Q2 的 5.5 降至 Q4 的 1.2。 |
| MoE 激活参数 | 混合专家模型总参数中每个 token 实际参与计算的部分。Xing4.1 为 2850 亿总参/170 亿激活——用大参数保能力、小激活压单次推理成本。 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
