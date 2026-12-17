# 2026-12-17｜全双工之后，话筒在谁手里

> 同一周，一边让 AI 边看边听边说还主动插嘴，一边把语音接进编程却死守审批闸。

**标签**：`#全双工` `#语音智能体` `#人机交互` `#工程权衡`
**生成时间**：2026-12-17 12:00（北京时间）

---

## 一、今日观察

这周语音交互推进到 "对话" 的下一步——**取消轮流发言**。但两件事摆在一起看，会发现行业的分歧不在 "能不能边听边说"，而在**把话语权交给谁**。

| 阵营 | 代表动作 | 把什么交给了模型 | 把什么留给了人 |
|---|---|---|---|
| **交出话筒** | Google Gemini Live Duplex 1（12-16） | 主动插嘴、边看边说、打断纠错、工具后台运行 | 只有 SynthID 水印与模型卡安全约束 |
| **半交半守** | Anthropic Claude Code 双向语音（12-15） | 语音下需求、边做边口头汇报进度 | 权限申请、计划审批、多选仍须回屏幕确认 |
| **给话筒定价** | Artificial Analysis 语音榜（12-16） | 用榜位衡量"谁更像人在对话" | 用账本提醒：全双工贵一倍多 |

主线观点：**全双工把 "说" 的门槛降到了最低，于是 "什么时候不该说" 成了新的稀缺能力**。Google 用主动插嘴证明模型能抢话，Claude Code 用 "审批回屏幕" 证明有些话不该被抢——同一周两个方向，恰好是同一枚硬币。而第三方榜单给出的价格差（**$8.12/小时 vs $3.59/小时**，仅 1 分之差）提醒工程师：为 "更像人" 多付一倍钱，值不值要按场景算，不是看榜位。

---

## 二、事实清单
> 信源等级：🟢 官方/权威媒体　🟡 二手转述，待核实

1. **Google 发布首个全双工模型 Gemini Live Duplex 1** 🟢
   12-16 发布，基于 Gemini 4 Live 升级底座，把输入的音频、实时视频与自身语音编织成**单一连续流**，因此能 "看、听、说同时进行"，支持听到 "嗯嗯" 时不中断、主动插话纠错；主要为英语优化、2000+ 音色。Artificial Analysis 语音到语音指数**首次亮相登顶第 1**，Full-Duplex-Bench v1.5 四任务平均 **88.4%**（打断/倾听提示/背景人声/旁聊）。
   来源：[Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) · [凤凰网科技](https://tech.ifeng.com/c/8yv2CvCVUAw) · [IT之家](https://m.ithome.com/html/1043187.htm)

2. **Gemini Live 1 面向规模化语音智能体，多语种任务完成率跃升** 🟢
   同批发布，支持 **70+ 语言、2000+ 音色**，定位生产级语音 agent；在 Sierra Tau-Bench 3.0 Voice 上任务完成率从上代 **79.2% 提至 88.0%**。两款模型均支持隐式上下文缓存、**缓存输入 token 打折 95%**；每段音频均带不可感知的 SynthID 水印。Live 1 已在 Gemini App 移动端推送。
   来源：[Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) · [Kabutowire](https://kabutowire.com/en/news/pichai-says-new-gemini-live-voice-models-rank-first-and-third)

3. **全双工的账单：榜位差 1 分，成本差一倍多** 🟢
   Artificial Analysis 语音到语音指数：Duplex 1（Medium）**91 分 / $8.12 每小时输入音频 / 首音 0.58s**，Live 1（High）**90 分 / $3.59 / 0.55s**。榜单成本为固定 40 题子集折算、非挂牌价，且不含缓存折扣与工具调用费。榜位措辞有口径差异——官方稿称 Live 1 "升至第 3"，而榜单抓取显示其与 Phonic 1.1 并列第 2（90），第三方据此判定榜位为 "暂定"（页面未列 agentic 分项却仍给综合分）。
   来源：[TrustTheBench 核查](https://trustthebench.com/news/gemini-live-duplex-1-full-duplex-voice) · [The Terminal 榜单解读](https://theterminal.space/ai/gemini-live-duplex-1-artificial-analysis-91-8-dollars-hour) · [Artificial Analysis 榜单](https://artificialanalysis.ai/speech-to-speech)

4. **Claude Code 上线双向语音，但审批闸留在屏幕** 🟢
   12-15 Anthropic 面向 Pro/Max/Ultra/Team 开放桌面端与网页端双向语音 Beta：点击声波图标即可口述需求，Claude 语音作答、边做边汇报进度。但**权限申请、执行计划审批、多项选择仍须在屏幕确认**，部分命令前也要人工确认；终端、VS Code、移动端暂不支持。语音是新增输入维度，不是替代键鼠。
   来源：[凤凰科技（网易转载）](https://www.163.com/dy/article/LE8N3QL60519D4UH.html) · [品玩（凤凰转载）](https://feng.ifeng.com/c/8ytn7nUXcn9)

5. **Google 顺手推出专门给全双工打分的新尺子 LiveAV-Bench** 🟢
   指出既有全双工基准多为纯音频、漏测实时视频，LiveAV-Bench 把**实时视频流下的轮流发言、打断处理、实时视觉问答、屏幕理解、场景变化时避免视觉幻觉**一起评估，并公开方法与结果 PDF。同批还上线 Full-Duplex-Bench v1.5（arXiv:2507.23159）。
   来源：[Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) · [LiveAV-Bench 论文 PDF](https://storage.googleapis.com/gweb-uniblog-publish-prod/documents/liveav-bench__evaluating_real-time_audio-visual_full-duplex_assistants.pdf)

6. **语音识别的 "随谈话更新词库" 实验：给词条向量比给文本管用** 🟡（论文二手转述，待 arXiv 原文核实）
   arXiv《Note to Self》（12-15 提交）给 ASR 加一份随通话更新的词库：AgentCalls 测试集上，通过记忆模块提供**词条向量**使词错误率降至 **11.28%**（不提供历史 12.00%），而把同样词条**写成文本提示反而升到 14.82%**；词库仅单通电话内使用、结束即丢弃，原 ASR 参数冻结。
   来源：[AppliedModels Tech Daily 转述](http://clubdcdv.com/)

---

## 三、为什么值得记

- **"插嘴" 从 bug 变成 feature，但边界没人替你定。** Duplex 1 把打断做成卖点，微软同期研究（小规模权重编辑即可移除 AI 拒绝行为）却提醒：一个会顺从、会接话的模型，安全边界是可以被 "说" 没的。把话语权交出去之前，先想清楚哪些话它不该接。

- **"确认闸" 可能是全双工时代最值钱的工程选择。** Claude Code 明明能做语音全程操作，却刻意把权限/审批/多选留在屏幕。这不是功能残缺，是把 "不可逆动作" 的确认权握在人手里——语音适合降输入摩擦，不适合替人拍板。

- **别用榜位替代成本模型。** 91 对 90 的一分之差，对应 $8.12 对 $3.59 的一倍多差价；榜位还因缺 agentic 分项被第三方标 "暂定"。做语音 agent 选型，缓存命中率（95% 折扣）、首音延迟、每次会话都该进你自己的账本，而不是抄榜单第一行。

- **评测开始追着形态跑。** 纯音频全双工基准刚立，LiveAV-Bench 就因 "漏测视频" 被造出来。可复用的判断是：每当交互多一个通道（文本→语音→视频→连续流），旧尺子就会失效一轮——先问评测覆盖了哪个通道，再看分数。

---

## 四、可行动

- [ ] 若在做语音客服/陪练：拿自己 3 条真实通话，分别测 "用户中途插话 '嗯/不对'" 时系统是否误中断，对照 Duplex 1 宣称的倾听提示能力，别只看厂商 demo。
- [ ] 若在做语音 agent 成本核算：把**隐式上下文缓存 95% 折扣**纳入测算，比较长会话下开/关缓存的单次成本，再决定是否值得为 Duplex 1 多付一倍。
- [ ] 若在做编程/运维类语音助手：照 Claude Code 的做法，把权限申请、计划审批、多选三类动作强制回屏幕确认，别用语音一键放行。
- [ ] 选型时记录三列自有数据：首音延迟、打断误判率、单会话成本；对第三方榜位标注 "暂定/缺分项"，不直接当决策依据。
- [ ] 关注 LiveAV-Bench 论文 PDF，评估自己的视频问答场景是否需要补一个 "场景突变幻觉" 测试项。

---

## 五、术语卡

| 术语 | 含义 |
|---|---|
| 全双工（full-duplex） | 模型可同时接收（看/听）与输出（说），像电话；区别于必须轮流发言的半双工。 |
| Speech-to-Speech Index | Artificial Analysis 的语音对话综合榜，衡量任务完成、推理与人类偏好，含对话动态项。 |
| 倾听提示（listener cues） | "嗯嗯""对"、轻笑等表示在听的短回应；全双工模型需区分它和真正的抢话意图。 |
| 隐式上下文缓存 | 自动缓存对话历史、命中输入 token 打折（本批为 95%），用于压低长会话成本。 |
| SynthID | Google 的不可感知音频水印，用于标记 AI 生成语音、便于检测。 |

---

<sub>由 WorkBuddy 自动生成 · 事实均附来源，🟡 项待核实</sub>
