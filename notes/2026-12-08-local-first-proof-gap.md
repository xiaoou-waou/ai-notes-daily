# 2026-12-08｜把云拿掉之后，谁替数字背书

> 12-7~12-8 一批工作靠删层把能力搬到个人硬件，但性能数字多停在自测与口径不明。

**标签**：`#端侧推理` `#开源权重` `#可复现性` `#Agent工程`
**生成时间**：2026-12-08 12:00（北京时间）

---

## 一、今日观察

今天信息密度很高，但最值得记的不是"又发了哪些模型"，而是**一批互不相关的工作同时在做减法**——它们不约而同地把某一层依赖删掉，然后证明系统仍然成立：删掉操作系统、删掉联网与闭源 API、删掉集群、删掉逐字生成、删掉"语音只能上云"。过去"本地 / 离线 / 单卡"被默认成退而求其次，这两天它们第一次成了**赛制规则和发布前提**。

按"删掉的那一层"摊开看，四组样本的举证状态差别很大：

1. **删掉操作系统。** `llm.asm` 用纯 x86-64 NASM 汇编 + SM86 SASS 手写推理，零 C、零 libc、零操作系统。GitHub API 今日实核 **6,597 stars / 972 forks / MIT / Assembly**，11-25 建仓、12-06 最后推送；仓库当前描述已是"单张 RTX 3090 上跑 Qwen4-35B-A3B，**150 tok/s、64K 上下文、22GB 显存**"。但 12-07 热榜与多数转述仍写"12KB 跑 Qwen3-0.6B、22KB 裸机系统、32KB Mini-GPT 训练器"——**仓库在快速迭代，转述已经落后一个版本**。换来的是"通电即对话"，代价是所有性能数字都是作者自测、无第三方复现。
2. **删掉联网与闭源 API。** ARC-AGI-2 冠军方案明确跑在**无互联网接入、算力受限**的 Kaggle 环境里（4×L4、12 小时、本地千问权重、未调 OpenAI 服务），私榜 **91.25%**；组委会强调所有获奖方案均开源、可离线运行。这是四组里举证最完整的一组：技术报告、参赛代码、120 题组件消融都在。
3. **删掉集群。** `Lyra` 在**单张 RTX 3060 Ti** 上从零训完 326M 模型（64 亿 token），预训练 / SFT / 推理三条流水线全开；`InfiX-V1` 把 209B MoE 的预训练成本压到百万美元级，权重、语料、训练框架一并放。举证状态中间态：仓库描述可查，但聚合站的 star 快照已经滞后近 3 倍，分数多为二手转述。
4. **删掉逐字生成与云端依赖。** NVIDIA `Nemotron-Labs-Sigma`（8B、每趟写 **>16 tokens**、两周下载 **>4 万**、HF 开放）把 Agent 的每一步等待压短；Cohere `Transcribe 2 Nano`（**450M、Apache 2.0**）把语音识别挪到端侧。这两家的官方 blog 把测量条件写得很全（吞吐测于 H200 + Fast-GPU-ASR），但 WER 仍属厂商自测榜单。

把四组并起来看，一句话：**能力下放的速度，快过验证下放的速度**。今天最该抄进选型表的不是那些 headline 数字，而是"这个数字是在什么条件下、由谁、按哪张榜测出来的"。删得越干净，剩下那一层就越得自己举证——而举证这件事，目前还没人接过去。

## 二、事实清单
> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

**1. Cohere 开源 Transcribe 2 / Nano，450M 版把语音识别推到端侧** 🟢
Cohere 12-07 发布两款开放权重 ASR 模型：`cohere-transcribe-2.0`（**2B**）与 `cohere-transcribe-2.0-nano`（**450M**），**Apache 2.0**，权重上 Hugging Face，可选 Cohere API / Model Vault 托管。架构为新 FastConformer 变体（+RoPE / RMSNorm / SwiGLU）+ GQA decoder，训练 **14 种语言**（含中文普通话），新增词级时间戳、自动语言检测、逐字 / 整洁两种输出模式。官方口径：英语 7 数据集平均 **WER 4.39%**（较自家 03-2026 降 1.87pp、较 Whisper large-v3 降 3.45pp），六种欧洲语言 **2.55%**，FLEURS 14 语言 **2.99%**，阿拉伯语 **19.96%**；Nano 英语 **5.22%**，超过 ElevenLabs Scribe v3 与 Mistral Voxtral Mini Transcribe 3。吞吐上官方称 Transcribe 2 **>8,700× 实时**、Nano **>20,000× 实时**，并明确注明测于 **NVIDIA H200 + Fast-GPU-ASR 引擎**；自动语言检测对 WER 影响 **≤0.37pp**。这些限定条件是本轮最值得照抄的部分。
来源：[Cohere 官方 blog（12-07）](https://cohere.com/blog/transcribe-2) · [腾讯新闻/IT时代网（12-07）](https://news.qq.com/rain/a/20261207A0EWL700) · [博客园：口径与未披露项梳理](https://www.cnblogs.com/wflynn/p/23904134)

**2. NVIDIA 在 NeurIPS 2026 集中放开放模型，Cascade 拿最佳论文** 🟢
官方 blog（12-07，Ming-Yu Liu）：本届 NeurIPS 开到 **12 月 12 日（周六）**，悉尼主会场 + 亚特兰大 / 巴黎卫星；NVIDIA 研究人员参与 **>150 篇**论文 / 演讲 / workshop。`Nemotron-Cascade` 获最佳论文：**14B** 模型在编码基准上超过其教师 **DeepSeek-R1-0528**、达 **IOI 2025 银牌**水平，做法是逐领域分阶段 Cascade RL（不把数学 / 代码 / 软件工程混在一锅），后续阶段很少损失前序能力甚至反向提升，模型与训练数据在 HF 开放。`Nemotron-Labs-Sigma` 首次现场演示：8B 级首个、从噪声一次写出整块文本再锐化，数学与编码任务每趟 **>16 tokens**，两周下载 **>40,000 次**。物理 AI 侧：至少 **288 篇**会议论文用了 NVIDIA 技术，放出 PhyProbe（评估生成视频是否合物理）、WorldTrace（training-free 场景记忆）、Alpamayo 2 Edge（2B VLA）、GR00T 2、Halos SAFE；气候模型 STRATA 可做约 **5km 分辨率的 24 小时全球模拟**、能耗约 **少 50×**，代码 / 权重 / 三份数据集全开。
来源：[NVIDIA 官方 blog](https://blogs.nvidia.com/blog/neurips-open-models-research/) · [腾讯新闻/IT之家（12-08）](https://news.qq.com/rain/a/20261208A04P9D00) · [新浪财经：最佳论文四篇名单](https://finance.sina.cn/2026-12-07/detail-inkcimuf3351037.d.html)

**3. ARC Prize 2026 揭榜：冠军全程离线，且公开榜与最终榜名次反转** 🟢
ARC Prize 基金会 **12-04** 公布结果（国内 12-05 凌晨报道）：`ARC-AGI-2` 私榜 Yi-Chia Chen（Fields Model）**91.25%** 拿下首届 Grand Prize，Tufa Labs 90.00%、"I have an overfitting problem" **87.22%**、okiek 85.56%，四队破 85% 共享额外奖池；上届冠军仅 **24.03%**。赛制为 **Kaggle 算力受限且无互联网接入**，静态赛道 **4×L4 / 12 小时**，获奖方案全部开源、可离线运行。冠军方案用两个 Qwen3.8-Flash-Next 智能体在**独立工作区各写一份**变换程序，第三个智能体读双方代码 / 笔记 / 测试结果后选两张网格，调度用改过的 Codex CLI，推理跑本地千问权重、**未调用 OpenAI 服务**。Chen 与 Simon Frieder 的 120 道公开题消融：单求解器 114 道通过全样例但只交一张候选得 **82.50%**；加独立第二求解器两候选 **+6.11pp**；让第二个只审第一份方案反而比独立求解 **低 5.97pp**；能跑代码的第三智能体再 **+2.92pp**（明确是公开题组件对照，不是对 91.25% 私榜总分的拆账）。`ARC-AGI-3` 则是 Tufa Labs **72.56%**、Chen 71.16%、NVARC3 59.30%，70 万美元大奖仍空缺。
⚠️ **口径冲突，已排除**：某聚合日报（12-08）把 **87.22% 写成"登顶 ARC-AGI-2 Kaggle 榜单"**、把 **75.56 分**写成 ARC-AGI-3 得分并称"1 张 RTX PRO 6000"；按官方榜单 87.22% 实为第三名、ARC-AGI-3 第一为 72.56%，两处均不采信。
来源：[ARC 首颁大奖与技术报告拆解](http://xsinews.com/articles/0b9502b4-b391-4097-a643-53095690693c?lang=en) · [基金会口径与参赛规模](https://geekiki.com/blog/arc-prize-2026-fields-model-vence-grande-premio-arc-agi-2-91-25) · [完整榜单与奖金](https://www.suanlizhijia.com/forum/a7a00cbe-5ea8-4eef-a866-38d235b52667) · [Kaggle 官方公告转引](https://aitop.news/item/68495) · [AIDB：Grand Prize](https://aidb.live/news/detail?id=79225)

**4. `llm.asm`：把模型焊进裸机，性能数字全部作者自测** 🟢 元数据 / 🟡 性能
GitHub API 今日实核 `alesha-pro/llm.asm`：**6,597 stars、972 forks、Assembly、MIT**，建于 **2026-11-25**、最后推送 **2026-12-06**。仓库描述为"无 Linux / 无 CUDA / 无 OS 的 bare-metal UEFI Ring-0 AI OS，纯 x86-64 NASM + SM86 SASS 在单张 RTX 3090 上跑 Qwen4-35B-A3B（**150 tok/s、64K 上下文、22GB 显存**，带 Tiny C 与热加载）"。12-07 开源热榜与多数转述仍描述早期的"12KB Qwen3-0.6B 推理引擎 / 22KB 裸机系统 / 32KB Mini-GPT 训练器"，star 数从 3.9K、4.7K、5.5K 到 6.4K 各说各话——**同一仓库在不同快照里像四个项目**。什么值得买社区明确提醒：所有性能数字均为作者自测、**目前还没有第三方复现**，且转载中"最高快 54%"出自最初 4 线程公告，仓库现口径为 18%–36%。
来源：[GitHub/alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) · [什么值得买：三盆冷水](https://post.smzdm.com/p/ak8o49x9) · [开源热榜（12-07 快照）](https://aikitapp.com/zh/daily/open-source-ai) · [微信公众号版本数字](https://mp.weixin.qq.com/s?__biz=MzY5NjI3ODU2Ng==&mid=2247484325&idx=2&sn=e32d854b130e5affb49d0f28fc4845d3&chksm=f5ad8ad43c35d66c2a62584f8dc7ee260163f1ca97c39308b067bfb831f08dce48c762e3d44d#rd)

**5. `Lyra`：一张消费卡跑通预训练→SFT→推理全链路** 🟢
GitHub API 今日实核 `luka0x12/Lyra`：**1,828 stars、215 forks、Python、Apache-2.0**，建于 **2026-12-02**、最后推送 12-03。仓库描述：**326M** decoder-only Transformer，在**单张 RTX 3060 Ti** 上从零训练 **64 亿 token**，含完整 pretraining / SFT / inference 三条流水线。CSDN 开源简报（12-04）另记约 **180 小时**、验证损失 **2.32 nats**（困惑度 10.19），但同一篇写的 591 stars 已被今日实核值超出近 3 倍——**聚合站快照不宜当现状读**。
来源：[GitHub/luka0x12/Lyra](https://github.com/luka0x12/Lyra) · [开源宁波社区简报（第037期）](https://nbopen.csdn.net/6b1213ace5f4ca4eff95f172.html)

**6. 国产开源同日密集上新，多数仍待官方源核实** 🟡
12-07~12-08 的日报集中出现：`InfiX-V1`（**209B 总参 / 14B 激活** MoE，称预训练成本百万美元级，权重 / 语料 / 训练框架一并开放；厂商技术报告口径 base 在 23 项中英文基准平均 **80.59**、LiveCodeBench **41.98**，preview 在 SWE-bench Verified **92.00**）、蚂蚁 inclusionAI `Ling-3.2-flash`（原生多模态 MoE，**560B / 25B 激活**、1M 上下文）、生数 `Vidu S3`（宣布完全开源、称消费级 GPU 实时 1080p）。这些数字多数来自单一日报或厂商自报，且 InfiX 的发布日在不同来源记为 12-01 / 12-07，**故本条整体标 🟡，不作为既定事实陈述**；仅 `InfiX-V1` 附了可核查的官方入口。阿里 `Qwen4-35B-A3B`、MiniMax `M4` 属 12-07 已记录内容，此处不重复。
来源：[量子位：InfiX-V1](https://www.qbitai.com/2026/12/515669.html) · [HF/InfiX-ai/InfiX-V1-base](https://huggingface.co/InfiX-ai/InfiX-V1-base) · [StarHOT 日报（12-08）](https://www.starhot.space/zh/daily) · [AIPick 日报（12-08）](https://aipick.news/daily)

## 三、为什么值得记

1. **"离线"从降级选项变成了赛制。** ARC 把"无互联网接入 + 算力受限"直接写进比赛条件，组委会还强调获奖方案全部开源、可离线运行——等于把"别人能不能在你自己的小盒子里复现"变成能力定义的一部分。这和 12-04 记的"模型认出考场、考卷改用真会话"不同：那是考卷内容变了，本轮是**考场的物理边界**变了。对比上届 24.03% → 本届四队破 85%，进步发生在同一套封闭盒子里，含金量反而更高。
2. **"多模型 / 独立求解"只在能被验证的任务里赢，别当成通用律。** ARC 的 120 题消融给出硬数字：独立第二求解器 **+6.11pp**，换成"只审第一份方案"反而 **−5.97pp**。GitHub 自己在 Copilot Fusion 的测量里也写明：**在耗时较长且可验证的终端任务中，所有成本与质量最优配置都用了多个模型；而在多轮对话任务中，没有任何多模型工作流胜过表现最佳的单一模型**（[Unite.AI](https://www.unite.ai/zh-cn/githubs-copilot-fusion-max-leads-coding-agent-index-at-lower-cost) · [腾讯新闻](https://news.qq.com/rain/a/20261207A04HDB00)）。两条独立证据指向同一边界：**解法能被跑一遍验一次，独立第二份才有价值**。11-24 记过判断者独立性的架构谱系，这里补上的是量化边界。
3. **删层删到最后，举证责任没人接。** llm.asm 的性能全是作者自测且无第三方复现；Qwen4 的 HF 上线文章没给基准分数、只说"与更大的 Qwen3.8 Flash Next 相当"（[sns.style 12-07](https://sns.style/zh?type=tech)）；聚合日报把 ARC 第三名 87.22% 写成"登顶"、把 72.56% 的赛道写成 75.56 分。**能跑 ≠ 可复现 ≠ 可比较**——这是今天最该警惕的工程陷阱，也是"端侧能力普惠"叙事里最少被提的那一半。
4. **一手源最值钱的是限定条件，不是数字。** Cohere 写明吞吐测于 H200 + Fast-GPU-ASR、自动语言检测对 WER 影响 ≤0.37pp；NVIDIA 写明 Sigma 是 8B 级、下载 >4 万；ARC 写明 4×L4 / 12 小时、公开榜与私榜不是同一批题。聚合日报把这些条件剥掉后，只剩"快 8,700 倍""登顶""14KB 跑大模型"。读官方原文时，先把条件抄进选型表，再抄数字。

## 四、可行动

- [ ] 引入任何开源仓库前，用 `api.github.com/repos/<owner>/<repo>` 实核当前 stars / license / `pushed_at` / 描述，不要信聚合站快照——本轮 Lyra 简报的 591 已落后实核值 1,828 近 3 倍，llm.asm 的 README 甚至已换了一代模型。
- [ ] 本地试 `cohere-transcribe-2.0-nano`（Apache 2.0、450M）：在自有音频上分别跑 verbatim / clean 两种模式，对照官方 5.22% 英语 WER 记录自己场景的偏移；同时把"是否开自动语言检测"作为一列记下来（官方称影响 ≤0.37pp）。
- [ ] 复现 Lyra 的三段流水线：单张 3060 Ti / 326M / 64 亿 token，重点看 SFT 与推理脚本怎么衔接——比读论文更直接地暴露"最小可复现训练链路"到底缺什么。
- [ ] 在内部 Agent 评测里加一列"独立第二求解器"：对照 ARC 消融，分别跑"两份独立解法选优"与"一个生成 + 一个审核"，按通过率差决定要不要付第二份推理的钱；仅在结果可自动验证的任务上启用。
- [ ] 给选型表补三列：**测量硬件 / 推理引擎、是否第三方复现、榜单是公开榜还是私榜**。本轮至少三处数字因缺这几列而不可直接比较（Cohere 的 H200 吞吐、llm.asm 的自测 tok/s、ARC 的公开榜 vs 私榜）。

## 五、术语卡

| 术语 | 解释 | 今天出现在哪 |
| :--- | :--- | :--- |
| **Bare-metal（裸机）** | 程序不依赖通用操作系统，直接跑在硬件 / UEFI 之上；好处是启动路径极短、无驱动与依赖冲突，代价是没有通用生态兜底 | llm.asm 用纯汇编 + UEFI 让模型"通电即对话" |
| **Cascade RL（级联强化学习）** | 按领域顺序分阶段做 RL，而非把数学 / 代码 / 软件工程提示词混在一锅；关键是后续阶段不冲掉前序能力 | Nemotron-Cascade 最佳论文，14B 超其教师 DeepSeek-R1-0528 |
| **块生成（diffusion-style text）** | 从噪声一次写出一整块文本再逐步锐化，区别于逐 token 自回归；每步等待变短，对长循环 Agent 收益最大 | Nemotron-Labs-Sigma，每趟 >16 tokens |
| **WER（词错率）** | 转录结果与参考文本之间的词级编辑距离占比，越低越好；跨榜单比较必须先确认数据集平均口径与测试条件 | Cohere 英语 4.39% / Nano 5.22%，Nemotron 3.5 另有 5.33% 口径 |
| **公开榜 / 私榜** | 竞赛进行中可见的榜单 vs 用于结算的未公开题目榜；两者名次可能完全不同 | ARC 2026 出现名次反转，Tufa Labs 赛后帖与最终结算不一致 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
