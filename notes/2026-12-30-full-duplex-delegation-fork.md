# 2026-12-30｜边说边派活：全双工智能体的架构分叉

> 全双工从抢话走向委派，开源给出单模型全包与前后台分离两条路。

**标签**：`#全双工` `#Agent工程` `#开源权重` `#端侧推理` `#国产大模型`
**生成时间**：2026-12-30 12:01（北京时间）

---

## 一、今日观察

如果说 12 月 17 日那波全双工产品的考题还是「谁在说话、何时打断」，那么今天两款开源权重模型把考题换成了另一道：**说话的同时，能不能把活派出去、改需求、再取消，而不让后台事件污染语音流**。这条分叉把「实时交互」和「Agent 执行」正式缝到了同一条时间线上。

两条路线的分歧不在跑分，而在任务状态放在哪一层：

- **单模型全包（MiniCPM-o 5.5）**：35B-A3B MoE 用时分复用把实时音视频、语音、推理、工具调用压进同一条时间线；长任务再通过 CPM-o Desktop 与 AgentBus 交给 Codex、Claude Code 等后台智能体，对话中可派发、更新、取消。工程重心是**端侧显存预算与调度**——LES 2.0 把内存从 42.4 GiB 压到 7.58 GiB，P95 帧级决策延迟从 2.28 s 降到 0.88 s（官方口径）。
- **对话与执行分离（LLaDA3.0-Live）**：7.9B-A1.3B 的 Thinker 负责对话状态与委派请求，Talker 只负责 24 kHz 语音流，搜索与电脑操作明确交给外部 Agent-Venus；运行时先收集并校验完整委派请求再派发，只把校验过的语音文本送进 Talker。工程重心是**事件隔离与授权边界**。
- **商业 API 第三答案（Qwen-Audio-4）**：拆成 Live / TTS / ASR 三款专项模型，Live 走前后台协同、支持语音补充修改或取消任务，定价低至每分钟 0.18 元；用产品拆分换取各子任务的可控性。

同一天，蚂蚁灵波 60 亿元 A 轮与 Anthropic 停用桌面端设备检测测试，一正一反提醒：当语音入口拿到桌面执行权，**能力曲线之外，还有一条授权与透明度的曲线**。

| 观察维度 | 单模型全包 | 对话与执行分离 | 商业三拆分 |
| :--- | :--- | :--- | :--- |
| 今日代表 | MiniCPM-o 5.5（Apache-2.0） | LLaDA3.0-Live（Apache-2.0 推理代码） | Qwen-Audio-4 Live/TTS/ASR |
| 任务状态归属 | 模型时间线 + AgentBus 协同 | 外置 Agent，运行时校验后派发 | 云端前后台协同 |
| 主要工程赌注 | 端侧显存/延迟优化 | 工具参数校验与事件隔离 | 单价与多语种覆盖 |
| 需要自己验什么 | 量化后并发与 P95 延迟 | 授权确认与失败回注 | 端到端时延与可用性 |

## 二、事实清单

> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

### 1. 🟢 蚂蚁开源 LLaDA3.0-Live：对话与后台委派解耦，模型卡自带限制清单

**关键数据**：Thinker 为 **7.9B MoE / 每 token 激活 1.3B**；Artificial Analysis Intelligence Index Conversational Dynamics **94.3/100**；Full-Duplex-Bench v1.5 平均**打断后 600 ms 停止说话、结束后 990 ms 回复**；Full-Duplex-Bench v3 搭配 Qwen3.5-9B、DeepSeek4.1-Flash、Ling3.2-Flash 三个后端均取得 **53.0% Pass@1**；自投机解码平均 **2.63 tokens/forward**，Talker 首帧约 **10 ms**。模型卡明确写出：方言控制是六项语音控制中最低的 **58.40%**；实施外部动作前必须校验工具参数并取得授权，且只把校验过的语音文本送往 Talker。技术报告 [arXiv:2612.44721](https://arxiv.org/abs/2612.44721) 于 12 月 28 日提交。
来源：[Hugging Face 模型卡](https://huggingface.co/inclusionAI/LLaDA3.0-Live) · [arXiv 摘要](https://arxiv.org/abs/2612.44721) · [GitHub](https://github.com/inclusionAI/LLaDA3.0-Live)

### 2. 🟢 OpenBMB 开源 MiniCPM-o 5.5：单时间线全双工行动，显存降 82%

**关键数据**：12 月 29 日开放权重与代码，**Apache-2.0**，**35B-A3B MoE**；官方自报 Omni-StreamingEval **76.6**、FDB v1.5 **86.4**、FDB v3 **60.0**，称在 sub-100B 全模态模型中 SOTA；LES 2.0 将内存占用从 **42.4 → 7.58 GiB（−82%）**，P95 帧级决策延迟从 **2.28 s → 0.88 s**，可在 M4 iPad 本地实时交互；Day-0 适配昇腾、Intel、AMD、沐曦、后摩等，并直接支持 vLLM、vLLM-Omni、SGLang-Omni、llama.cpp、llama.cpp-omni。CPM-o Desktop 通过 AgentBus 与共享内存调度 Codex、Claude Code 做前后台并行。以上分数为官方自报，未见独立复现。
来源：[GitHub OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) · [Hugging Face 模型卡](https://huggingface.co/openbmb/MiniCPM-o-5_5)

### 3. 🟢 阿里发布 Qwen-Audio-4 三件套：Live / TTS / ASR，部分后训练跑在真武 810

**关键数据**：12 月 30 日发布，官方口径称 TTS 登顶 Artificial Analysis 语音合成与声音复刻榜，支持 **138 种语言、24 种方言**，DRAMA-Eval 中文 CER **2.16%**、英文 WER **3.69%**；ASR 识别 **153 种语种**，16 个重点语种平均错误率较上代降 **42.2%**；Live 为原生全双工、前后台协同，API 每分钟低至 **0.18 元**。部分后训练基于平头哥真武 810 完成，单卡每小时处理 **465 万 token 与 60 小时语音**。上述性能与榜单结论均为厂商发布口径，经多家权威媒体转述，非独立评测结果。
来源：[雷峰网](https://www.leiphone.com/category/industrynews/kG0ksZLC5dfaEqBr.html) · [证券时报/人民财讯](https://www.stcn.com/article/detail/4401369.html) · [财联社](https://www.cls.cn/detail/2576688)

### 4. 🟢 推理框架 Day-0 接入；🟡 SGLang 统一显存池「4.7× 请求容量」待官方技术细节核实

**关键数据**：🟢 MiniCPM-o 5.5 官方仓库已给出 [vLLM / vLLM-Omni 部署文档](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5/vllm.md)、[SGLang-Omni Cookbook](https://github.com/sgl-project/sglang-omni/blob/main/docs/cookbook/minicpm_o_5_5.md) 与 llama.cpp-omni SKILL，开源权重发布同步带动实时全双工推理栈就位。🟡 另有聚合简报与媒体转引 SGLang 12 月 29 日帖文称：在 Beam 1.0 编码 Agent 负载下，全局注意力与滑动窗口注意力共享 KV 显存池后，滑动窗口层实际只需 **9%** 的 KV 缓存而默认划分预留 **79%**，4 张 B300 上 **75,000 token** 长上下文请求容量达 **4.7×**——该数字为**请求容量而非生成速度**，且目前仅见二手转引、无基准表与复现说明，**待官方源核实**。
来源：[OpenBMB 官方仓库](https://github.com/OpenBMB/MiniCPM-o) · [AI Daily Brief（转引）](https://aidailybrief.cn/en/archives/2026-12-30) · [Digg（转引与限定语）](https://digg.com/ai/olqqxeu2)

### 5. 🟢 蚂蚁灵波完成 60 亿元 A 轮：资本押注「具身大脑」，CEO 自警范式未收敛

**关键数据**：12 月 29 日公司宣布完成 **60 亿元 A 轮**，20 余家产业与财务投资机构参投，含中国电信人工智能基金、汇川产投、蓝思科技、深创投、君联资本等，蚂蚁集团持续参投，资金用于具身原生基础模型研发与商业化落地。CEO 朱兴在全员信中直言「**基础模型和数据增长的技术范式尚未收敛，产业应用仍处于早期小范围试点阶段**」。🟡 证券时报引「有消息称」的三档估值（100/150/200 亿元）属未证实口径，**待官方源核实**。
来源：[中国金融新闻网](https://www.financialnews.com.cn/2026-12/30/content_463922.html) · [科技日报](https://www.stdaily.com/web/gdxw/2026-12/29/content_637785.html) · [经济参考报](http://jjckb.xinhuanet.com/20261229/7908d832d4174b2cbac23532ff4de745/c.html) · [证券时报（估值传闻）](https://www.stcn.com/article/detail/4400646.html)

### 6. 🟢 Anthropic 停用 Claude 桌面端设备指纹测试并删除数据：执行权扩张的信任对照

**关键数据**：官方帮助中心声明披露，测试于 **12 月 15–27 日**进行，覆盖**不到 10%** 的 Free/Pro/Max/Ultra 桌面版个人账号，采集哈希后的机器 ID、硬件序列号、TPM 公钥及 CPU/内存/显卡/磁盘型号、系统版本与杀毒状态等；**未读取聊天记录、文档或键入内容**，Team、Enterprise、API 账户及终端版 Claude Code 未参与；测试已对所有用户关闭，数据正在删除，桌面客户端更新移除停用代码。据中新经纬转述，公司亦承认检测代码访问范围超出测试需要；iOS/Android 中的类似测试也已关闭。
来源：[Claude 帮助中心官方声明](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · [中新经纬](https://www.jwview.com/jingwei/html/12-29/702371.shtml) · [21 世纪经济报道（腾讯转载）](https://news.qq.com/rain/a/20261229A0HKTT00)

## 三、为什么值得记

1. **全双工的评估指标变了**：从「打断多久停、多久接」升级为「后台任务运行中，改需求与取消能否被正确接收，且中间事件不会误入语音输出」。LLaDA3.0-Live 模型卡专门强调「只把校验过的语音文本送 Talker、原始事件与委派请求留在音频流之外」，这类工程约束比榜单名次更能预测线上稳定性。
2. **单模型全包不是终点，前后台分工仍是主力**：MiniCPM-o 5.5 把感知、对话、工具调用合一，但长程任务照样交给 Codex / Claude Code；LLaDA3.0-Live 干脆把执行完全外置。选型真正要问的是「谁持有任务状态、谁能被中断、撤销失败的回滚在哪一层」，而不是参数量。
3. **跑分不可横比，尤其别跨 FDB 版本排名**：今天同时出现 FDB v1.5、FDB v3、Omni-StreamingEval、AA Conversational Dynamics 四套口径，且多为厂商自报框架、后端配置各异。把「分」当结论容易踩坑，把「分项条件与限定语」抄进选型表才有价值。
4. **入口拿到执行权，透明度就成了硬指标**：同一天，一边是端侧语音模型开始请求操作桌面与工具，一边是 Anthropic 因静默设备检测致歉并删代码。语音 Agent 天然要常驻麦克风、读屏幕、触发外部动作，若默认权限过宽或日志不可审计，用户无法区分「在帮我干活」与「在悄悄采集」。

## 四、可行动

- [ ] 按 [LLaDA3.0-Live 模型卡](https://huggingface.co/inclusionAI/LLaDA3.0-Live) 锁定同一 `REVISION` 下载 `thinker/`、`talker/` 与 `router/`，先用离线 `question.wav` 跑通 400 ms 分块；开启 `trust_remote_code=True` 前先审自定义 Python 代码与依赖。
- [ ] 在 Apple Silicon 设备上按官方 [SKILL](https://github.com/openbmb/llama.cpp-omni/blob/main/docs/SKILL.md) 试一次 MiniCPM-o 5.5 的 GGUF 量化本地部署，实测显存与 P95 帧级决策延迟，核对 7.58 GiB / 0.88 s 是否在自己并发下成立。
- [ ] 给语音 Agent 画一条「委派请求生成 → 参数校验 → 用户授权 → 后台执行 → 结果回注语音流」状态机，明确禁止原始工具参数与原始事件进入 Talker 音频流。
- [ ] 在选型表里拆开列出 FDB v1.5 / v3、Omni-StreamingEval、AA Conversational Dynamics 的评测方、后端模型与是否独立复现，禁止跨榜直接比总分。
- [ ] 检查本机 Claude 桌面端是否已更新到移除检测代码的版本；对涉及资金、身份或外部写入的语音指令保留二次人工确认。

## 五、术语卡

| 术语 | 解释 |
| :--- | :--- |
| 全双工（Full Duplex） | 模型在输出语音的同时持续接收音频/视频输入，可处理停顿、附和与打断，而非一问一答的轮次制。 |
| 自投机解码（Self-Speculative Decoding） | 用同一主干的块扩散快速草拟 token、再由自回归验证，以更少前向次数换取低延迟；LLaDA3.0-Live 报告平均 2.63 tokens/forward。 |
| 异步委派（Asynchronous Delegation） | 对话继续进行的同一时间，把搜索、电脑操作等耗时任务交给后台智能体执行，用户可随时用语音补充、修改或取消。 |
| TDM / OmniAgent-Flow | 时分复用机制，把实时视频、音频、语音、推理与工具调用交织在同一条时间线上，优先保障实时交互、用剩余算力做思考与调用。 |
| LES 2.0 / 统一 KV 显存池 | 前者是跨层前瞻专家调度，把调度从解码扩展到 prefill 以压低端侧显存与延迟；后者让全局与滑动窗口注意力共享 KV 缓存，减少固定划分造成的预留浪费。 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
