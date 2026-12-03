# 2026-12-03｜开源开始交钥匙：送的不只是权重，还有机房里的活

> 本周开源重仓落地，但没有一家只放权重：推理 runtime、训练环境、检查点、评测集被一起交出来，开源的竞争单位从权重变成整套生产系统。

**标签**：`#开源生态` `#推理工程` `#垂直模型`
**生成时间**：2026-12-03 12:04（北京时间）

---

## 一、今日观察

这两天开源圈的重磅项目密集落地，把它们排在一起看，有一个此前不明显的共同点：**没有一家只交权重**。

- **DeepSeek** 开源 DeepInfer 在昇腾上的生产级推理代码——交的是 runtime，是让权重在国产算力上跑出真实流量水平的"手艺"；
- **AWS** 交出首个开放权重前沿模型 Ergo，但配套的是自家 Trainium3 芯片、Bedrock 定价和 $1/$3 的价格锚；
- **Ai2** 交权重之外连训练数据、代码和 1707 个中间检查点一起交，DR Tulu 2 干脆把"训练环境本身"做成可自建的开源件；
- **知满科技** 的墨子 27B 把三套评测集和一键复现脚本一起开源——把考卷也交了出来；
- **LangChain** 则演示了闭环的另一端：拿自家生产轨迹微调小模型并真实上线。

一句话观点：**开源的价值重心正在从"权重"下沉到"权重外围的生产设施"——推理 runtime、训练环境、数据谱系、评测集。权重每季度都在贬值，配套才是稀缺件。** 与此同时，每家的"开放"都留了保留条款（DeepInfer 不含线上服务三件套、Ergo 许可疑似留了 MaaS 口子、墨子不开训练数据），选型时读许可和 README 的"不包含"清单，比读新闻稿重要。

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

**1. DeepSeek 开源 DeepInfer 在华为昇腾平台上的生产级推理代码**　🟢
系统性优化核心算子、通信与内存管理、推理流程与任务调度；官方披露线上实测：平均输入 98K tokens 下 **P50 首字时延 277ms、单流输出 137.9 tokens/s**，按闲时价格折算**每卡每小时收入约 118 元**，已在生产环境承接 DeepSeek V4.1 Flash 的用户流量。注意边界：**分布式 KV 缓存、Prefill/Decode 分离编排、跨副本负载均衡三个线上服务必需模块未包含**（与内部基础设施深度耦合）。GitHub 仓库实核存在：Apache-2.0、27.5k stars、最近 push 为北京时间 12-02（媒体口径开源日期 12-01/12-02 不一，以仓库为准）。
来源：[科技日报](https://www.stdaily.com/web/gdxw/2026-12/03/content_623474.html) · [新华财经](https://www.cnfin.com/yw-lb/detail/20261202/4503193_1.html) · [新京报贝壳财经](https://news.qq.com/rain/a/20261201A0FQE600) · [GitHub/deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)

**2. AWS re:Invent 发布首个开放权重前沿模型 Amazon Ergo，配 Trainium3SR 推理系统**　🟢
总参数 **1.1 万亿、每 token 激活 55B** 的 MoE，100 万 token 上下文；Bedrock 标准模式输出 **>400 tokens/s，定价 $1/M 输入、$3/M 输出**；Trainium3SR（Trainium3 + SRAM 芯片）Turbo 模式达 **2200 tokens/s**（限量预览）。AWS 官方博客称其内部 holdback 评测（真实业务问题、未用于训练）在开放权重模型中排第一，完成 AI SWE 任务**比 Kimi K3.1 Pro 快 50%、成本低 10%**，比 Opus 5.5 快 3.5 倍、成本约 1/10。
来源：[AWS 官方博客](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) · [Amazon News](https://aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [澎湃新闻](https://m.thepaper.cn/newsDetail_forward_34605875) · [中央社](https://www.cna.com.tw/news/ait/202612020031.aspx)
🟡 附注：媒体转述许可含"做 MaaS 转售且连续 12 个月营收超 2000 万美元需与亚马逊另签协议"条款（[超能网](https://www.expreview.com/111896.html)），官方博客未展开，以许可原文为准。

**3. Ai2 全开放 Olmicro 小模型套件 + DR Tulu 2 深度研究智能体**　🟢
Olmicro 五档 **275M–2.7B**，权重、训练数据、代码与 **1707 个中间检查点**全部公开（2.7B 全套优化器状态 20.6 TB）；80% 循环 Gated DeltaNet + 20% 全注意力的混合架构下，64K 上下文内存约 **1.55 GiB，仅为全注意力模型的 1/5**。DR Tulu 2（4B）用 DR-Anything 把训练环境里的商用搜索换成本地模拟环境，Ai2 对照实验：模拟组搜索支出 **$17.52 vs 实时网页组 $4,548**，回真实网页测试**模拟组不落后**，十项基准九项领先所评开源深度研究智能体。
来源：[Ai2 Olmicro 官方博客](https://huggingface.co/blog/allenai/olmicro) · [思否技术解读](https://segmentfault.com/a/1190000048435887) · [DR Tulu 2 解读（原始出处为 Ai2 HF 博客）](https://www.openai-hub.com/news/3157) · [华军软件园](https://www.onlinedown.net/article/10049641.htm)

**4. 知满科技开源半导体科学工程模型墨子 Micius-Flash-27B，考卷一起交**　🟢
27B 单张 80GB 显卡可跑，256K 上下文；12 项硬件代码评测平均 **64.2 分，与 1.6T 参数、体量约 60 倍的开源大模型（63.8）相当**；半导体专项 Agent 评测 **62.4 分，反超该 1.6T 模型 5 分**；PCB Agent 83.3 接近 GPT-5.6 Sol 的 86.7。方法可拆解：18 棵半导体知识树合成 21 万+ 可溯源问答 → 四位专科教师多教师在线蒸馏（MOPD）→ 训练轨迹经沙箱实际编译/仿真验证。同步开源 SemiBench（167 题）、Semiconductor Agent（197 任务环境）、PCB Agent（30 任务）与一键脚本。**官方自己声明：成绩为团队自测、尚无第三方复现**；权重为非商用研究许可，训练数据与框架不开源。
来源：[极客公园（知满官方公众号全文转载）](https://www.geekpark.net/news/374805) · [腾讯新闻/CNMO](https://news.qq.com/rain/a/20261202A0EEAR00) · [GitHub/Zhiman-BJ/Micius-Flash（实核存在）](https://github.com/Zhiman-BJ/Micius-Flash) · [技术报告 arXiv:2611.10015](https://arxiv.org/abs/2611.10015)

**5. 智谱 GLM-5.4（首款 Loop Transformer 旗舰）API 上线**　🟢
Loop Transformer 让一组共享权重的层循环执行，**参数量不变、推理深度变深**：官方文档披露对 750B 基座 28 层做两轮循环，配门控渐进更新、KV Cache 全局共享+滑窗独立、稀疏注意力索引复用三项改动，"多一轮循环几乎不多占显存"；智能水平对标 2–3T 级模型，GPQA、MMLU-Pro 上平均输出长度下降 **10%–14%**。11-23 发布、12-02 API 上线（1M 上下文、最大输出 128K）。
来源：[智谱官方文档](https://docs.bigmodel.cn/cn/guide/models/glm-5.4) · [智谱发布记录](https://docs.bigmodel.cn/cn/update/new-releases) · [中国证券网](https://www.cnstock.com/commonDetail/836117)

**6. LangChain 用生产轨迹微调 GLM 5.3 Flash 并真实上线**　🟢
Chat LangChain 生产 traces → 建 128 题留出集 benchmark → 对比 SFT/GRPO/DPO/自蒸馏 → 部署 answer-only DPO 版本：得分 **0.735**（基座 0.679、GPT-6.1 Sol 0.748），成本 **$12/千题**（较 GPT-6.1 Sol 便宜 83%）；三项线上对照中 grounding 最好，用户追问率 36% vs Gemini 的 41%。注意：benchmark 是 LangChain 自建的，头对头数字不宜直接外推。
来源：[LangChain 官方博客](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)

## 三、为什么值得记

1. **开源竞赛进入了"配套赛"。** 权重本身正在快速商品化——每个季度都有更新的权重把旧的打下去；真正稀缺且难复制的是 runtime 手艺（DeepInfer 的算子与调度优化）、环境生成能力（DR-Anything）和数据谱系（Olmicro 的 1707 个检查点）。谁开源配套，谁就占住生态位。
2. **"开放"越来越像"开放到某一层"。** DeepInfer 缺线上服务三件套、Ergo 许可疑似给 MaaS 留口子、墨子不开训练数据、LangChain 的 benchmark 不公开全部控制变量。这没有对错——开放边界就是商业策略——但对选型者的要求变了：必须读许可原文和 README 的"不包含"清单，新闻稿里的"全面开源"永远比你以为的少一层。
3. **垂直小模型的方法论已经成型，不再是玄学。** 墨子 27B 打平 60 倍体量模型的路径可拆成三步：知识树合成可溯源数据、多教师在线蒸馏解耦能力冲突、沙箱执行结果把关训练数据。这套流水线对医疗、法律、金融等任何垂直团队都可复刻，前提是你能搭出"执行结果可验证"的闭环。
4. **微调小模型的性价比拐点有了真实生产流量背书。** LangChain 这单的价值不在 0.735 这个数，而在"生产 traces → benchmark → 后训练 → 三臂线上对照 → 全量切换"这条可复制的工程路径，以及一个反直觉结论：answer-only DPO 的分数增益最大、副作用最小（SFT 教会了学生 14.5 次工具调用，延迟从 17s 涨到 75s）。

## 四、可行动

- [ ] 读 [deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer) 的 README 与部署文档，列出"离线推理"与完整在线服务的差距清单（KV 缓存 / PD 分离 / 负载均衡），评估其算子与调度优化能否借鉴到自己的国产算力推理部署。
- [ ] 用 Ai2 的 DR-Anything 把自己的文档库构建成模拟搜索环境，训一个 4B 级研究 agent，再回真实网页对照评测（Ai2 的成本对照：模拟训练 $17.52 vs 实时网页 $4,548）。
- [ ] 抄 LangChain 的作业：从自家 agent 生产 traces 抽样建 100+ 题留出集，先跑基座分数，再试 answer-only DPO，画出分数/成本曲线再决定是否切流量。
- [ ] 下载 Amazon Ergo 权重前先读 Amazon Ergo Open-Weights License 原文，重点确认"MaaS 转售 + 年营收阈值"条款是否影响你的商业模式（🟡 条款细节为媒体转述，以许可文本为准）。
- [ ] 用 Olmicro 的 1707 个检查点做一次"能力涌现时间线"实验：从 checkpoint 分支挑 10 个时间点跑同一评测集，观察能力何时出现。

## 五、术语卡

| 术语 | 解释 |
|---|---|
| Loop Transformer | 让一组共享权重的网络层循环执行的架构。参数量不变，靠"多跑几圈"换取更深的推理，等效获得更大模型的效果；GLM-5.4 是首个采用该架构的旗舰模型 |
| MoE（混合专家） | 把模型拆成多个"专家"子网络，每个 token 只激活其中一部分（如 Ergo：总参 1.1T、激活 55B）。省计算但所有专家常驻显存，通常需多卡部署 |
| KV Cache / 输入缓存命中率 | 推理时缓存历史 token 的中间计算结果以避免重复计算。跨请求命中（如 DeepSeek 线上 97.2%）意味着大量输入无需重算，直接决定长文本场景的经济性 |
| Prefill/Decode 分离（PD 分离） | 把"读入并理解输入"（Prefill）和"逐字生成输出"（Decode）放到不同机器上分别优化调度的推理架构，是高并发在线服务的常见组件 |
| Answer-only DPO | 只对最终答案施加偏好优化信号、不对中间轨迹训练的后训练方法。LangChain 实测中它分数增益最大且不像 SFT 那样把模型的工具调用次数推高、拖慢延迟 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
