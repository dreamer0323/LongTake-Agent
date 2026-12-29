# DOVideo-AI 一天速成学习计划（面试导向）

> 说明：飞书文档《项目拷打 副本》（https://my.feishu.cn/wiki/K5PzwchG3iU8gLk8eomcqGIUnDe ）已通过浏览器渲染抓取全文，本地副本在 `D:/dev/doVideo/study/feishu-project-grilling.md`（1578 行，约 4.2 万字）。本计划同时对照了飞书文档、仓库内 README、`docs/interview-qa-six-pillars.md`、`docs/interview-qa-v2.md`、`docs/analysis-reliability.md` 和实际代码。

## 一句话定位

DOVideo-AI 是面向**长视频内容理解**的 Video Agent：用户上传视频并给出分析目标，系统先用 FFmpeg + ASR + OCR 把视频加工成带时间戳的 `VideoContext`，再按 5 分钟分块做摘要 / 关键词 / Embedding 混合检索，最后用 Planner-Executor-Critic 的受控 Agent 流程输出**每条结论都绑定时间戳证据**的结构化结果，并支持围绕同一视频继续追问。

两条主线，面试时反复用：

1. **工程主线**：视频大、处理慢、第三方接口不稳 → 分片上传、RocketMQ 异步、幂等、限流、退避重试、Checkpoint 断点恢复、SSE 进度。
2. **Agent 主线**：一次总结适配不了不同目标、长视频上下文过载、结论缺依据 → VideoContext、分层摘要、混合检索、Claim 级证据校验、Critic 定向补证、预算终止。

## 一天时间表（约 8 小时，可按实际情况压缩）

| 时段 | 内容 | 产出 / 检查点 |
| --- | --- | --- |
| 0:00–0:30 | 跑起项目（已由本次部署完成），打开 `http://localhost:5173/?demo` 走一遍界面；登录/注册后看一次真实提交入口 | 能说清页面上的「上传 → 模式 + 目标 → 进度 → 报告 + 证据 → 追问」 |
| 0:30–1:00 | 读 README「核心功能」「系统流程」+ 飞书文档「项目真实性准备」，背下两条主线和四层能力 | 2 分钟项目介绍能脱稿 |
| 1:00–2:30 | 工程主线一：飞书文档的 RocketMQ / Redisson / 分片上传三章 + README 对照；分片上传、异步、幂等、锁、限流与重试 | 能画出「提交分析 → 202 → MQ → 消费者」时序 |
| 2:30–3:30 | 工程主线二：Checkpoint 恢复、SSE、失败消息与重投；对照 `docs/analysis-reliability.md` | 能回答「任意一步失败，从哪继续、如何不重复烧钱」 |
| 3:30–4:30 | Agent 主线一：VideoContext 构建（60s ASR 切片、场景变化抽帧 + 30s 保底、OCR、pHash 去重、并行与容错） | 能解释为什么不是纯 ASR、为什么不是多模态大模型直读 |
| 4:30–5:30 | Agent 主线二：5 分钟 Chunk 摘要 + 关键词 + Embedding 混合检索；Qdrant/Embedding 降级 | 能解释长视频上下文压缩与 TopK 证据回填 |
| 5:30–6:30 | Agent 主线三：Planner-Executor-Critic、Claim 证据校验、Critic 反馈如何真正改变下一轮、四类预算与终止 | 能用「二叉树课程两小时视频」例子完整讲一遍 AgentLoop |
| 6:30–7:30 | 读 `docs/interview-qa-v2.md` 的「已确认事实 / 必须修正 / 个人贡献边界 / 当前实现边界」，把不能吹的边界记牢 | 知道哪些旧说法已经过时、哪些能力还没做 |
| 7:30–8:00 | 自测：下面 10 道题口头作答，卡壳的回到对应章节 | 能连续讲 5 分钟不卡壳 |

只有 4 小时的话，优先级：项目 2 分钟介绍 → AgentLoop + 证据校验 → 分片上传 + 异步幂等 → VideoContext → 其余浏览。

## 必须能脱稿讲清楚的 10 个问题

1. 用两分钟介绍 DOVideo-AI（定位 + 两条主线 + 你的职责边界）。
2. 从用户上传视频到拿到分析结果，完整链路是什么？（上传、合并、提交、MQ、VideoContext、检索、AgentLoop、Checkpoint、SSE）
3. 为什么视频分析要异步 + MQ？为什么不是本地线程池？受理接口为什么返回 202？
4. 幂等 Key 为什么不能只有视频 MD5？activeKey、Redisson 锁、Checkpoint 各解决什么？
5. 断点续传怎么做的？为什么是「先写 MinIO 再记 Redis」？合并如何保证顺序和幂等？
6. 纯 ASR 为什么不够？VideoContext 怎么构建？两路局部失败怎么办？
7. 长视频上下文怎么压缩？关键词 + Embedding 混合检索怎么配合？Qdrant 挂了怎么办？
8. Planner、Executor、Critic 各自负责什么？Claim 级证据校验到底校验什么？不通过时下一轮有什么不同？
9. Agent 的轮次 / 时长 / Token / 费用预算怎么生效？预算耗尽为什么不再交给 MQ 重试？
10. 项目哪些地方是 AI Coding 辅助的？你个人的贡献体现在哪？当前实现的边界和不足是什么？

## 飞书文档怎么用（以及必须校正的旧口径）

飞书文档是**旧版项目的面试拷打稿**，后半部分合入了通用的 RAG 问答，部分段落被其他编辑者标注了「已遗弃」（原始轮询、MinIO 生命周期自动清理、Function Calling 等）。仓库的 `docs/interview-qa-v2.md` 已列明哪些旧说法与当前代码不符，本计划的「面试口径与边界」一节也做了汇总。建议：

1. 先用 1~1.5 小时通读飞书文档的「项目真实性准备」「RocketMQ」「Redisson + WatchDog」「分片上传与断点续传」四块，建立语感和追问角度。
2. 再用下面这张对照表把口径校正到当前代码——面试官对着仓库追问时，以「当前仓库实际」为准。
3. 通用八股（RAG、SSE、Transformer、上下文记忆、A/B 测试等）可以背，但别把它们说成这个仓库已实现的功能。

| 飞书文档里的旧口径 | 当前仓库实际（以代码 / README / v2 审计为准） |
| --- | --- |
| 前端在 Web Worker 计算整文件 MD5，用 MD5 做上传任务标识和 `/check` 秒传 | 服务端生成 `uploadId` 管理上传（`ChunkUploadService`）；合并时顺序读分片写临时文件并计算内容 MD5。前端不计算 MD5 |
| MinIO `composeObject` 在存储侧原地合并分片 | 后端按序号把分片读入临时文件，计算 MD5 后再上传完整文件 |
| 分片 MD5 双端校验、MySQL 分片双写、MinIO Lifecycle 24 小时自动清理 | 均未实现（v2 审计明确列为「不能当作已实现能力」）；MySQL 只持久化上传任务级记录（`media_uploads`，见 `UploadLedger`） |
| 前端每 3 秒轮询任务状态 | 已改为 SSE 推送（`TaskEventService`），断线后指数退避重连并用状态接口恢复终态 |
| Redis Hash + Lua 手写令牌桶（10 个/秒、容量 60） | 改为 Redisson `RRateLimiter`（`ModeRouter`，用户 + 全局两维）；另有 `AiQuota` 用 Redis Set + Lua 统计每分钟 AI 请求数（每用户 5 次/分、全局 30 次/分） |
| 指数退避 = RocketMQ 原生阶梯重试（10s/30s/1m）+ 死信 | 当前 ASR、LLM 调用各自做有限次指数退避；整个任务 3 次失败后进入死信主题 + 失败任务表，由管理接口重新投递 |
| 内容级去重 = 视频 MD5 一把 Redisson 锁 + MySQL 唯一索引 | 任务身份 =（媒体记录, 目标, 模式），结果复用范围 =（内容指纹, 目标, 模式）；activeKey、Redisson 锁、Checkpoint 分别解决不同问题（`AnalysisTaskKeys`、`VideoAnalysisConsumer`） |
| 基于 Function Calling 的字幕检索 + Redis List 会话记忆 | 仍然存在：追问走 `retrieveEvidenceWithFunctionCalling` + Redis List 历史（`AiService.followUp`），并叠加了混合检索、Planner-Executor-Critic |
| RAG 通用段（Milvus、BM25、RRF、Cross-Encoder rerank、HNSW 调参） | 项目实际用 Qdrant 做向量存储，检索是关键词匹配 + Embedding 混合，并保留本地排序降级；没有 BM25、RRF、reranker、Milvus 的实现 |
| 主链路描述里的「视频转码」 | 主分析链路没有整视频转码；FFmpeg 负责 60 秒音频切片、场景变化抽帧 + 30 秒保底采样；另有一个音频导出下载（转 mp3）功能 |
| 文档末尾 TODO 里的 AgentLoop / ASR+OCR 并行 / 上下文压缩 / 事件流 / 评测 | 这些在**当前仓库已经实现**，是相对旧文档新增的核心能力，应使用 README + `interview-qa-v2.md` 作答 |
| 旧文「接口 60s → 50ms」基准 | 旧版同步架构的本地对比数据；当前提交分析返回 202 Accepted（异步受理）。被问数据来源时说明是本地基准，不是生产 SLA |

## 代码阅读入口（按优先级）

后端在 `server/src/main/java/com/example/server/`：

| 主题 | 关键类 |
| --- | --- |
| 上传与合并 | `service/ChunkUploadService.java`、`service/UploadLedger.java`、`service/MediaIngestService.java`、`controller/MediaController.java` |
| 异步投递与消费 | `service/AnalysisDispatchService.java`、`service/AnalysisRelay.java`、`consumer/VideoAnalysisConsumer.java`、`service/AnalysisRuns.java` |
| 幂等 / 锁 / 限流 | `utils/AnalysisTaskKeys.java`、`service/AiQuota.java`、`service/QueueAdmission.java`、`service/ActiveTasks.java` |
| VideoContext | `service/VideoTranscriptionService.java`、`service/SegmentedTranscriptionService.java`、`service/VideoContextService.java`、`service/LongVideoContextService.java`、`utils/OcrUtils.java`、`utils/MediaProcessRunner.java` |
| 检索 | `service/VideoChunkingService.java`、`service/VideoEvidenceRetrievalService.java`、`service/QdrantVectorStore.java`、`utils/EmbeddingUtils.java` |
| AgentLoop | `service/AgentLoopService.java`、`service/EvidenceVerificationService.java`、`service/AgentExecutionBudget.java`、`service/AgentTelemetry.java`、`utils/DeepSeekUtils.java` |
| 断点与状态 | `service/AgentCheckpointService.java`、`repository/AgentCheckpointRepository.java`、`service/AnalysisStatusService.java`、`service/TaskEventService.java`、`service/FailedAnalysisTaskService.java` |
| 数据库迁移 | `server/src/main/resources/db/migration/V1` ~ `V11` |

前端在 `client/src`：工作台状态管理、`components/MediaCard.vue`、SSE 解析与断线重连。

## 面试口径与边界（来自 `docs/interview-qa-v2.md` 的审计结论）

- 大量编码由 AI Coding 辅助完成。正确说法：**「我设计和实现，AI 辅助编码」**；重点讲你如何识别业务矛盾、比较方案、确定状态边界、审查 AI 代码、补齐异常链路。
- 没有真实生产流量和线上 SLA，不要把本地 Demo 的设计包装成大规模生产验证。
- Claim 校验能确认绑定关系、证据来源和文本匹配，**不能完全替代语义蕴含判断**。
- 时长预算在模型阶段之间检查，不能强行中止已经发出的阻塞式模型请求。
- Token 用字符规则估算；费用只有配置真实模型单价后才有约束意义。
- 离线评测只有 4 个 Golden Case，且仓库文档记录**当前没有实际运行结果**，不能宣称模型质量已被充分证明。
- 用户反馈主要存 Redis 并参与指标统计，还没有形成长期评测数据集和自动优化闭环。
- 旧说法已过时，不要再说：前端算整文件 MD5、MinIO `composeObject` 原地合并、分片 MD5 双端校验、MinIO 生命周期自动清理、MySQL 分片双写、前端 3 秒轮询、手写 Redis Hash + Lua 令牌桶（现在是 Redisson `RRateLimiter`）。
- 项目已接入 Qdrant 向量库，同时保留本地关键词排序作为降级；ASR + OCR 的准确表述是「语音、字幕及关键帧文本」。

## 配套资料

- 飞书文档《项目拷打 副本》：https://my.feishu.cn/wiki/K5PzwchG3iU8gLk8eomcqGIUnDe （本地全文副本 `D:/dev/doVideo/study/feishu-project-grilling.md`）。
- `README.md`：项目介绍、系统流程图、本地运行、常见问题。
- `docs/interview-qa-six-pillars.md`：六大亮点 + 高频追问（361 行，建议通读）。
- `docs/interview-qa-v2.md`：更严谨的面试问答与口径审计（566 行，重点看审计结论）。
- `docs/analysis-reliability.md`：可靠性、故障演练、监控与升级回滚。
- `docs/local-setup-windows.md`：本次 Windows 本地部署记录。
