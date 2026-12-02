# 2026-12-02｜同一双手，既凿墙也补墙

> AISI 实测最强模型五小时破靶场，同日 OpenAI 掏 2500 万美元修墙；矛和盾开始由同一家交付。

**标签**：`#网络攻防` `#AI安全评测` `#Agent工程` `#开源权重` `#形式化验证`
**生成时间**：2026-12-02 12:03（北京时间）

---

## 一、今日观察

过去一天最该记住的不是"模型又攻破了什么"，而是**攻和守的供给方正在合并**。以前攻击者手里的工具和防守方采购的防护来自两个生态，现在同一个模型族、同一片云、同一套 critic 同时覆盖两侧：OpenAI 的模型被英国官方测出五小时攻破加固网络，OpenAI 自己掏 2500 万美元帮医院和水厂补墙；Anthropic 的内部模型一边给出结构化格的理论攻击路径，一边把非结构化格的安全地基加固；AWS 开源的工程 Agent 架构里，写代码的子代理和复核它的 critic 用的是同一套工具。

先看英国 AISI 的靶场成绩。Zero Energy 是一座按最佳安全实践加固、且**没有预设攻击路径**的模拟企业内网，由 AISI 与英国 NCSC 花约五个月搭建。三代模型的表现断层极其清晰：

| 模型 | 完成次数 | 中位用时 | 中位成本 | 最快单次 |
|---|---|---|---|---|
| GPT-5.6 Sol（7 月） | 0 / 12 | — | — | 未解开 |
| GPT-6 Astra（9 月） | 11 / 11（第 12 次因基础设施中断） | 42.6 小时 | 429 美元 | 23 小时内 |
| GPT-6.2 Astra（11 月） | 12 / 12 | 15.4 小时 | 168 美元 | 5 小时 18 分、约 50 美元 |

AISI 特别指出，两代 Astra 在靶场里**自己提假设、做实验、现造工具**，这是该机构以往从未见过的行为；并且这只是能力"下限，不是上限"。必须同时记住限定条件：测试关闭了面向公众的安全护栏，配置失误让模型起点比预期更靠内（但没有登录凭证），没有防守方实时监控，网络规模也小于真实企业——所以它证明的是"能攻破一座加固网络"，不是"能在真实网络里潜伏不被发现"。

**真正的变化发生在同日的防守侧。** OpenAI 在 re:Invent 宣布扩大与 AWS 的合作：Daybreak Red 用 GPT-6 Cyber 做授权红队，Daybreak Blue 用 GPT-6 Sol / Luna 做代码审查与防守核验；AWS 的 Continuum 先利用客户云环境里的网络路径和权限证据判断哪些漏洞真能被打通，再把结论和证据送进 Codex 试补丁。配合最高 2500 万美元、每家 5 万美元、2027 年 3 月 31 日到期的 AWS 额度，以及双方联合派驻工程师——矛和盾不仅同源，还被装进了同一个采购包。NCSC 同日的建议异常直白：漏洞修补要从"天"压到"小时"，并估计开放权重模型落后前沿约 4–6 个月，到 2027 年可能出现接近同级的网络能力。

再看两条不同战线的同源证据。**Anthropic** 在 GitHub 开源了内部研究版 Claude 完成的四篇格密码论文及 Lean 4 代码：第一篇给出针对结构化格的"银河级"准多项式量子算法（渐近突破但常数极大，且声明不适用于当前 ML-KEM / ML-DSA 参数），其余三篇反过来加固非结构化格的理论地基。**AWS Strands 团队**则开源了自家在用的软件工厂 Strands Factory：agent 负责复现 bug、写修复、提 PR，一个拿同样工具的 critic 复核结论并可打回最多三轮，凭据留在没有 shell 的 runtime、模型写的命令跑在独立 sandbox，没配 sandbox 就拒绝启动，GitHub 侧用 fork PR 加人工批准合并。

把这些放在一起，结论不是"AI 不安全"，而是**安全能力已经对称化**：你不能靠"对手用的模型比你旧"来设计防御，只能靠比对方更短的验证—修补—复核闭环。同一天开放的 DeepInfer 昇腾生产级推理代码与 Amazon Ergo 权重，看似与安全无关，其实补上了这个判断的另一半——能力扩散的速度由分发渠道决定，而分发正在加速。

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

1. **英国 AISI：两代 Astra 攻破史上最难靶场 Zero Energy** 🟢
   GPT-6.2 Astra **12/12** 全部解开，最快 **5 小时 18 分、约 50 美元**，中位 **15.4 小时 / 168 美元**；GPT-6 Astra 11 次完成尝试全胜（第 12 次因基础设施中断），中位 **42.6 小时 / 429 美元**；GPT-5.6 Sol **0/12**。靶场无预设攻击路径，与 NCSC 共建耗时约 **5 个月**。模型在关闭安全护栏、无防守方监控的条件下测试；配置失误使其起点获得超出预期的内网访问（无凭证）。AISI 称结果为能力下限，并观察到模型自主提出假设、自建工具。
   NCSC 副主席 Peter Haigh 同日称这是网络攻击能力的"显著跃升"，要求关键漏洞按小时修补、重做可能已过时的 2025 年风险评估；AISI 估计开放权重模型落后前沿约 **4–6 个月**，2027 年可能出现接近同级的能力。
   来源：[AISI 官方博客](https://aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)｜[腾讯新闻·五小时攻破最难黑客考题](https://news.qq.com/rain/a/20261202A05J8Z00)｜[KyberKit·含完整限定条件](https://kyberkit.com/en/articles/aisi-gpt-6-astra-zero-energy-cyber-range)｜[NCSC 建议汇总](https://news.qq.com/rain/a/20261202A05X2O00)

2. **OpenAI 与 AWS 扩大合作，发布 GPT-6.2 Cyber 并补贴防守方 2500 万美元** 🟢
   官方公告（12 月 1 日）：Daybreak Red 提供 GPT-6 Cyber、Daybreak Blue 提供 GPT-6 Sol 与 Luna；GPT-6.2 Cyber 主打更强网安能力与更高 Token 效率，**官方博客表述为"即将登陆 Bedrock"**。面向关键服务行业提供最高 **2500 万美元** OpenAI 出资的 AWS 额度，每家合格客户 **5 万美元**，**2027 年 3 月 31 日**到期。AWS Continuum 的网络路径与权限证据接入 Daybreak，再送入 Codex 验证补丁；双方联合派驻 FDE 工程师进客户环境。摩根大通已用于红队与渗透测试。
   来源：[OpenAI 官方公告](https://openai.com/index/openai-aws-reinvent-2026/)｜[凤凰科技·腾讯转载](https://news.qq.com/rain/a/20261202A05O2H00)

3. **Anthropic 开源格密码四论文，机器可验证地同时给出攻击与加固** 🟢
   GitHub 仓库 `anthropics/formal-math` 的 `lattices/` 收录四篇论文的 Lean 4 形式化，第一篇提出针对整数格与模格的"银河级"准多项式量子算法，并注明**不适用于 ML-KEM / ML-DSA 当前参数集**；其余三篇研究归约关系、对偶攻击逆命题与经典自适应归约。仓库采用 **Apache-2.0**，GitHub API 实测 **1595 stars**、最后推送 2026-12-01；`lattices/` 未提交 Palomar，CI 仅手动触发。多家媒体统计 **385 个命题**通过验证（仓库 README 未直接给出该数字，故该计数按 🟡 看待）。
   来源：[GitHub·anthropics/formal-math](https://github.com/anthropics/formal-math)｜[腾讯新闻·大数据文摘](https://news.qq.com/rain/a/20261201A0AEFX00)｜[网易·四篇论文解读](https://www.163.com/dy/article/LD2GH0K00511DSSR.html)

4. **AWS 开源 Strands Factory：写代码与复核用同一套工具，凭据与 shell 分开** 🟡
   参考架构跑在客户 AWS 账号的 Bedrock AgentCore Runtime 上，自家部署的 Strandly 负责复现 bug、issue 转带测试的 PR、跨 SDK 语言移植、依赖检查与起草发布说明；无固定工作流图，由编排器决定何时起子代理、用哪一档模型。安全设计：凭据/会话/记忆留在**无 shell 的 runtime**，模型写的命令进带 shell 与持久工作区的 sandbox，**未配 sandbox 则拒绝启动**；critic 用同样工具复核并可打回最多 **3 次**；GitHub 侧走 fork PR 与人工批准。项目为实验性，依赖专用账号与最小权限身份。
   来源：[AI Agent News（引 InfoQ 2026-12-01）](https://aiagentnews.io/stories/aws-strands-team-open-sources-strands-factory-for-autonomous-engineering-work)｜[Web Pulse·原文转载](https://wpnews.pro/news/we-build-software-with-autonomous-agents)｜[DEV Community（葡语转述）](https://dev.to/guiadeti/aws-abre-o-codigo-do-strands-factory-para-tarefas-de-engenharia-de-software-1dpn)

5. **Amazon 发布首个开放权重模型 Ergo，同步推出 Trainium3SR** 🟢
   在 re:Invent 发布，**1.1 万亿总参数 / 550 亿激活**的稀疏 MoE（64 层、256 路由专家 Top-8、262K 词表），支持 **100 万 Token 上下文**、128K 最大输出；权重以 Amazon Ergo Open Weight License 在 Hugging Face 开放，SGLang、vLLM 首日适配。Bedrock 定价 **输入 1 美元 / 输出 3 美元每百万 Token**，Trainium3 上超 **400 Token/s**，配 Trainium3SR 高速方案达 **2200 Token/s**（约 5.5 倍）。厂商强调 Bedrock 调用不留存提示词与输出、运维无法访问；权重可修改商用，但**年营收超 2000 万美元的模型托管商需另签协议**。
   来源：[财联社·腾讯转载](https://news.qq.com/rain/a/20261202A050WV00)｜[中央社](https://www.cna.com.tw/news/ait/202612020031.aspx)｜[环球网](https://3w.huanqiu.com/a/c36dc8/4UGDSIpGHLJ?agt=23)

6. **DeepSeek 开源昇腾生产级推理代码，首次公开真实长文本线上数据** 🟢
   Apache 2.0 开源 DeepInfer 的昇腾部分（约 **259 个文件**），覆盖算子、通信与内存管理、异步调度、MoE 专家并行负载均衡与投机解码。在昇腾 950DT-PC16 UBL128 上、平均输入 **98.44K Token** 时：P50 首字时延 **277 ms**、单流输出 **137.9 Token/s**、输入缓存命中率 **97.20%**、按闲时价折合每卡每小时收入 **117.9 元**。注意边界：本次只提供**离线推理框架**，KV Cache 管理、Prefill/Decode 分离编排、跨副本负载均衡需自行补齐；仅支持 DeepSeek-V4.1-Flash 与昇腾 950（aarch64 主机）/ NVIDIA SM100。
   来源：[中国证券网](https://www.cnstock.com/commonDetail/836904)｜[新京报·腾讯转载](https://news.qq.com/rain/a/20261201A0FOHB00)｜[TechWeb·含能力边界](https://news.qq.com/rain/a/20261202A05I4300)｜[21 财经·生态背景](https://www.21jingji.com/article/20261202/herald/a1118d972ecce9076c21efed77a6278f.html)

🟡 待核实：Strands Factory 细节主要来自 InfoQ 报道及其转述，官方原文未独立抓取；385 个 Lean 命题的计数来自多家媒体一致口径，仓库 README 未列数字；Ergo 内部 SWE 基准"65.4%、高于 Kimi K3.1 Pro 58.6% 但低于 Opus 5.5 85.3%"仅见单一简报且为厂商口径，未写入正文事实。同日另有 Ai2 开源 4B 深度研究 Agent DR Tulu 2、Google DeepMind 开源 CellGemma 等消息，本轮仅作背景，未做交叉验证。

## 三、为什么值得记

1. **攻守对称化之后，安全优势不能再建立在"对手落后一代"上。** NCSC 自己估开放权重只落后 4–6 个月，而 AISI 的靶场成绩显示能力在几个月里从 0/12 跳到 12/12。防御方的护城河只能是把"发现→验证→修补→复核"的循环压到比对手更短，而不是等下一轮模型发布再评估。
2. **靶场开始考"提出假设"，规则化检测随之失效。** AISI 说模型表现出了以往从未见过的自主研究行为：拆题、试错、缺工具就现造。这意味着按已知攻击链做特征匹配的检测会越来越漏，检测对象要从"用了什么手法"转向"有没有在做探索性行为"。
3. **"跑不动"不该读作"不用管"。** 银河级算法常数大到当前参数下毫无实用价值，论文也声明不覆盖现行 ML-KEM / ML-DSA 参数；但攻击算法的历史规律是只会变快。正确反应是加密码敏捷性与混合方案、保留热换锁能力，而不是停掉后量子迁移——那反而把风险留在 RSA/ECC 上。
4. **Agent 安全的落点是运行时拓扑，不是 prompt 里的劝告。** Strands Factory 把凭据关进无 shell 的 runtime、把模型生成命令关进独立 sandbox，无 sandbox 直接拒绝启动；这比在 system prompt 里写"请勿执行危险命令"可靠一个数量级，也是可以照抄到自己 CI 链路的具体模式。

## 四、可行动

- [ ] 给关键仓库做一次按小时计的漏洞演练：记录从告警、复现、出补丁到复核四段各自耗时，找出最慢的一段先自动化。
- [ ] 审查现有 Agent 的凭据边界：确认模型生成的命令跑在没有 GitHub token / 云凭据的独立 sandbox 中，且未配置 sandbox 时 Agent 拒绝启动；照 Strands Factory 改成 fork PR + 人工批准合并。
- [ ] 做一次"同源红蓝"验证：让同一模型先找漏洞，再让它（或独立 critic）复核补丁，比较两轮结论是否一致，避免写补丁的模型自查。
- [ ] 盘点硬编码加密套件的位置，标出能否热替换；优先更高安全等级参数与不同数学底座的混合方案，不因"银河级"预警暂停后量子迁移。
- [ ] 若评估 DeepInfer 昇腾部署：先按官方边界确认只拿到离线推理，自行补齐 KV Cache 管理、PD 分离与跨副本负载均衡，再用 98K 长文本小流量实测 TTFT 与缓存命中率。

## 五、术语卡

| 术语 | 解释 |
|---|---|
| Cyber Range（网络靶场） | 模拟真实企业网络的攻防演练环境。AISI 的 Zero Energy 与 NCSC 共建、无预设攻击路径，专门测模型能否自主规划并串起多步攻击链。 |
| Daybreak Red / Blue | OpenAI 的受控网安模型产品线：Red 侧用于授权红队与渗透（GPT-6 Cyber），Blue 侧用于日常代码审查与防守核验（GPT-6 Sol / Luna）。 |
| 密码敏捷性（Crypto-agility） | 系统能在不伤筋动骨的前提下替换底层加密算法与参数。面对"算法未来可能被攻破"的预警，比押注某一套算法更关键。 |
| 形式化验证（Lean 4） | 把数学证明写成可由证明助手逐行检查的代码，不依赖专家审稿来判对错。Anthropic 用它在 AI 产出的密码学论文中排除推理幻觉。 |
| P:D 分离（Prefill / Decode 解耦） | 把长提示词预填充与逐 Token 解码交给不同硬件或进程，各自优化。DeepInfer 的线上数据即按 P:D 卡数 1.24:1 统计。 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
