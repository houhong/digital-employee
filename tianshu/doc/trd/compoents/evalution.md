# 组件 TRD: 评估接入 (EvaluationFeed / Judge / Calibration / Rubric)

一句话合同：评估接入把账本事实投影成冻结的判卷用例，在**模型边界之外**用**可版本化、可校准、可跳过**的判卷器打分；分数**不写账本**，失败不算判负；改尺子=新版本+桥接重判；判卷设施全部可退出，Langfuse 停服不影响判分、校准与归档。

## #0. 证据勘察与设计摘要（评审先读）

术语说明：判卷用例、锚点、三化身、桥接重判、分数档案等术语在 §3.0 集中定义；本摘要为叙述连贯优先使用后定义，正文以术语卡为准。

### 0.1 五个关键事实（都已在源码/实测中核对）

| 事实 | 证据 | 对本设计的约束 |
| ---- | ---- | ---- |
| F1 | 投影：`EventRecorder.modelRequested` 现投影模型 I/O 必记已补齐（S0 已落地，v8）；`modelResponded` 现投影 `stopReason` / `responseSeq`；`text`/`toolCalls`/`usage`/`estimatedInput`；`DomainEvent` 必须键与 `Ledger.SCHEMA_VERSION` 同步；`ModelIoLedgerContractTest`（契约）+ `RetentionPilotIntegrationTest`（三幕剧本业务装配）已 | 本组的前置依赖已满足：判卷对成本/材料核算、`replay` 录制点全部可从账本投影；v0.1 的 seam 旁路已废除（D68） |
| F2 | 工具事实（含 args/render/value）已在账本 `DomainEvent.TOOL_EXECUTED`；`EventRecorder.toolExecuted` 另写 `render`/`value`/`spillPath`（`truncated`） | 机器可判维度（数字回溯、占位核查）可直接从账本取，不必等 judge（§5.1/§5.3） |
| F3 | 模型调用有稳定 seam；`ModelAdapter.stream` / `ModelRequest`，`StreamHandler`；`ModelChunk.TextDelta` / `ToolCallDelta` / `Stop` 是封闭块 | runtime 在 seam 处已拿到全部块—D68 切在此处，评估无需再捕获（S2） |
| F4 | 评估防火墙已有 `io.tianshu.evaluation`；该测试施工时必须保持持续（S12） | 该测试禁止读取 `Ledger` / `LedgerStore`；为测试断言一次完整评估前后账本事件数/schema 不变；禁止 import 记忆依赖 |
| F5 | 控制组标签只在文档里、非 runtime；`controlGroup`（bool）列为 `task/started` 可选键；`EventRecorder.taskStarted()` 实际写 `Map.of()`；`TaskContext` 字段无 | 本期不做；对照组由业务 `CaseAttributes` 提供，账本作为后续独立切片（Q-E1） |

### 0.2 三层裁决（本篇的总纲）

| 层 | 归属 | 本组提供 | 本组不提供 |
| ---- | ---- | ---- | ---- |
| 设施层 | 框架 | `Judge` SPI、默认 LLM judge、rubric 生命周期骨架、三化身同步门、校准/稳定性/桥接、分数档案、抽查队列、采样器、批跑器 | 不提供判分内容：维度、锚、门槛、边缘样本定义 |
| 业务层 | 业务（pilot/业务仓） | rubric 维度与描述、判据与豁免、锚定集与人工标签、门槛值、边缘样本选择器、Score 名/属性词表、脱敏策略、arm 标签、模型选择与 judge prompt 的业务内容 | 进业务治理 |
| 判断出口层 | 人 | 定门槛、批准 judge 上岗、批准 rubric 升级、仲裁分歧、决定是否把抽查发现写回 rubric；框架记录 `setBy/setAt/rationale` | 框架不能验证“谁”，只留 provenance，不伪造治理 |

永远不外包的：失败/判负的三态语义、版本不可比的聚合门、三化身同步的机械门、脱敏 fail-closed、账本只读防火墙、停服可退出。

明确可外包的：trace/score 的存储与看板、judge 托管、标注队列 UI、告警监控；通过遥测组件的 OTLp 与 integrations 的 `ScoreExporter` 适配；设施本身不依赖任何平台。

### 0.3 与挽留 04/08 的四处刻意差异

| # | 挽留 04/08 的做法 | 天枢的做法 | 原因 |
| ---- | ---- | ---- | ---- |
| 1 | trace 自带 `script_final`，账本存输出原文 | 天枢经 D68 修补后不同立场：模型 I/O 是账本必记事实（11.0b.3）；判卷对象从账本投影，不再有旁路 | 保留的差异只剩形状：挽留是单个 `script_final` 字段，天枢按事件类型化（`model/requested` / `model/response` 载荷）；隐私治理靠投影层脱敏（11.0b.4），与挽留一致 |
| 2 | 判卷器与 Langfuse EvalTemplate 强绑定；判卷设施进程内执行（`tianshu-selection` 的 `Judge` 实现） | Langfuse、OTLP 适配器在 `tianshu-integrations`，导出只是可选边 | 本地“进程内的 Judge”仍是自托管、不是“core” |
| 3 | 校准跑在具体业务脚本里 | 校准抽成通用 `CalibrationRunner` + 门协议 + 版本化桥接 | 08 的 v1–v8 是方法论，不是一次性脚本；换域要能复用 |
| 4 | 与调优循环同章叙述、本组只出分数/报告 | 调优循环总是 row 10，另立组件 | 避免“评估接入”被调优决策污染（§5.9） |

### 0.4 为什么现在做

1. 总纲 row 9 是 M0–M4 之后最明确的一个未交付能力面：`evaluationProfile` 仍是 15.1c 的 **C 层**（无 judge/calibration/rubric 代码）。
2. 账本、工具事实、模型 seam、hook 观测、真实业务 pilot 全部就位；缺的正是“把账本变成可调优分数”的设施。
3. 挽留 04/08 已把 v1–v8 的坑踩完（限流脏数据、失败折算、桥接重判、三化身同步、抽查回流），有真实数据集背书，不是纸上设计。

## #1. 门面（三段式）

### 我提供什么

- `EvaluationFeed`：把一段账本事件投影成 `EvalCase`（判卷单位、证据切片、锚点 seq、配对结构，只读）；
- `SubjectProvider`：判卷对象（最终话术/报告/答案），从账本投影 `model/response` 的 assistant 正文与工具调用块；D68 版本切片补齐后，是判卷对象的唯一事实源；业务实现决定取哪一轮/哪个产物；框架只提供契约与缺省语义；
- `Judge` SPI + `CodeJudge` + 默认 `LlmJudge`（可替换、可退出） + `JudgeRegistry`（`CANDIDATE`/`ACTIVE`/`RETIRED`）；
- `RubricRegistry`：rubric 生命周期骨架（`DRAFT`–`CALIBRATING`–`ACTIVE`–`RETIRED`）、三化身身份同步门、机器断言门、激活门；
- `CalibrationRunner`：稳定一致率、校准稳定性（flip rate）、门协议（门由输入给）、版本化 `BridgeReport`；
- 追加式分数档案：`JudgmentRecord`（`SCORED`/`SKIPPED`/`FAILED` 三态）、`Score`（按 case/anchorSeq/scorer/rubric 版本）、`CalibrationReport`、`BridgeReport`、`SpotCheckRecord`；
- `EvalSampler`：确定性抽样、标注、仲裁、租约；人工标注是出口，框架不自动改 rubric；
- `ScoreExporter`（SPI） + `JsonScoreExporter`；受控联网、脱敏 fail-closed、归档先于导出、导出失败不做主链路；Langfuse / ingestion / 等网络适配器归 `tianshu-integrations`（可选、本期不施工）；
- `EvaluationRunner`：批跑、预算、采样、重试/跳过/失败统计；
- 一个真实业务载体：`pilot-retention` 的“话术判卷”端到端样本（D38 门）。

### 我不做什么

- 不做 rubric 内容（维度/锚/豁免）、不做门槛数值、不做锚定集标注、不做边缘样本定义—全归业务；
- 不做 UI、不做标注平台、不做 judge 托管平台（可后续委托 Langfuse，但设施本身不依赖它）；
- 不做 trace span / OTLP 适配器（归遥测组件 Q–T）；本组只消费账本事实、只导出分数；
- 不做调优循环（主指标选择、代理链、实验设计、min_gap 判定、晋级决策—row 10）；
- 不做自动改 prompt、自动晋级、自动写记忆、自动改 prompt；
- 不把判卷结果写进账本；不新增账本事件；评估包自身不改 `schemaVersion`（前置的 D68 账本切片是独立 core 改动，见 §2.2）；
- 不做模型调用重放 seam 本体（复用现有 `ModelAdapter`；replay 录制属调优/可靠性组件—D68 只保证其原材料在场）；
- 不做跨进程队列/分布式锁；本期单进程；
- 不做侧路事实再采（产物捕获装饰器已废除—事实只采一遍，账本是唯一事实源，判卷对象、观测投影、replay 录制全都消费同一账本，D68）。

### 何时调我

- 业务要给一个已经跑起来的 agent 接判卷/校准/抽查时；
- 设计 `evaluationProfile` 配置、选默认 judge、定门槛、建锚定集时；
- 排查“为什么这条没分数 / 为什么判卷被跳过 / 为什么两版分数不能比”时；
- 评审“评估设施会不会污染账本/记忆、Langfuse 停服会不会不判卷”时。

## #2. 合同：三层分账与数据流

### 2.1 三层裁剪（设施 / 内容 / 出口）

| 层 | 归属 | 内容 | 验收方式 |
| ---- | ---- | ---- | ---- |
| 设施层 | 框架（`io.tianshu.evaluation`） | 投影、判卷对象投影（账本→subject）、Judge SPI、rubric 骨架与激活门、校准数学与版本门、分数档案、采样器、抽查队列、导出机制、批跑器、测试合同 | 设施可替换/可接管 |
| 内容层 | 业务（pilot/业务仓） | rubric 维度与描述、判据与豁免、锚定集与人工标签、门槛值、边缘样本选择器、Score 名/属性词表、脱敏策略、arm 标签、模型选择与 judge prompt 的业务内容 | 进业务治理 |
| 出口层 | 人 | 定门槛、批准 judge 上岗、批准 rubric 升级、仲裁分歧、决定是否把抽查发现写回 rubric；框架记录 `setBy/setAt/rationale` | 框架不能验证“谁”，只留 provenance，不伪造治理 |

永不外包的：失败/判负的三态语义、版本不可比的聚合门、三化身同步的机械门、脱敏 fail-closed、账本只读防火墙、停服可退出。

明确可外包的：trace/score 的存储与看板、judge 托管、标注队列 UI、告警监控；通过遥测组件的 OTLp 与 integrations 的 `ScoreExporter` 适配；设施本身不依赖任何平台。

### 2.2 模块与包归属

| 项 | 决定 |
| ---- | ---- |
| Maven 模块 | `tianshu-selection`（与 `selection.memory` / `selection.skill` 同模块） |
| Java 包 | `io.tianshu.evaluation`（与既有前向防火墙测试的扫描路径一致） |
| 子包 | `feed`（投影/用例/判卷对象投影）、`judge`、`rubric`、`calibration`、`policy`（门槛）、`score`（分数/报告）、`sampling`、`spotcheck`（S6 已落地）、`export`（仅分数导出）；`ScoreExporter` SPI + `JsonScoreExporter`、`ScoreVocabulary`、`RedactionPolicy`（S7 已落地）、`run`（Runner/Profile，S6 已落地）；无 trace/OTLP 子包 |
| 包内分层（D79，2026–11–08） | 根包只放跨共享合同（13 个）：校准报告族 `CalibrationReport` / `CalibrationReportResolver` / `CalibrationPolicy` / `CalibrationReason` / `CalibrationKind` / `DimensionCalibration` / `StratumCalibration` / `DiscriminationResult` / `DivergenceSamples` / `AgreementMode` / `ScoreKind` / `Directional` / `Ids`（框架内共用，非 SPI）。报告族的原因：judge 的读数门、校准的执行器要读 Judge，报告下沉任一侧都会形成包环。其余 66 个合同按下层：`feed` 10 / `judge` 13 / `rubric` 9 / `archive` 8 / `calibration` 10 / `sampling` 3 / `spotcheck` 7 / `export` 2 / `run` 4 |
| 子包边界（D79） | 子包默认允许；子包包禁止：子包间只允许登记过的：`judge` → `feed, archive, judge, rubric`；`calibration` → `feed, archive, judge, rubric`；`sampling` → `feed`；`spotcheck` → `archive`；`export` → `archive`；`run` → `feed, archive, judge, rubric`。`evaluation` 是合同叶子（导出）：`evaluation` → `ModelChunk` / `ModeException` |
| 依赖边（登记到 `PackageStructureTest`） | `evaluation` → `ledger`（`LedgerEvent`）；`evaluation` 只读 `LedgerEvent`；由 `EvaluationDependencyArchTest.SANCTIONED_EDGES` 执法；新增子包依赖必须先放矩阵，未登记即红 |
| 禁止导入 | 不 import `io.tianshu.ledger.Ledger` / `LedgerStore`（写入口）；不 import 任何 `io.tianshu.memory`；不 import `io.tianshu.selection.memory`；不 import `runtime` / `tool` / `hook` / `defense` |
| 导出适配器归属（v0.3.1） | 分数导出 SPI 与本地 JSONL 在 `tianshu-selection`；Langfuse / ingestion / OTLP 等网络适配器在 `tianshu-integrations`（随需带、可选、本期不施工）；tool span 投影与 OTLP 传输组件（Q–T、本期归 `tianshu-projection-otel` 候选） |
| core 生产约束 | 新重切 D68 已完成（2026–11–07，S0）：`EventRecorder.modelRequested` / `modelResponded` 补请求投影（messages/system/tools）；`modelResponded` 补 assistant 正文与工具调用块。`schemaVersion` v7–v8、必须填入且与 pilot 测试 core 520 同步，全反应堆 v9。评估包开工前的条件已满足：确定包含这些 core 改动；包独立之外包：`PackageStructureTest` 新登记已注册 `REGISTERED_CORE_EDGES`；每个新包写自身“身份”的 `package-info.java`，交叉包列出于包边（D79）；`EvaluationDependencyArchTest.SANCTIONED_EDGES` 登记与执法；新增子包依赖必须先放矩阵，未登记即红 |

为什么不是新模块：总纲 §3.1–3.26 已把三行已将 judge/calibration/rubric 放进 `tianshu-selection`；新开模块要 reactor、BOM、架构扫描与两个 pilot 的依赖，收益只是名字更干净。评估规模若超过 selection 的承载，再按 Q–E 模块复议。

为什么不是 core：core 在 turn 循环，循环热路径、失败不应停机，内容随业务变；core 只提供账本事实与数据模型 seam。放进 core 会把业务尺子锁死在稳定模块里，违反 15.1b 的分层。

### 2.3 数据流铁律（两道防火墙）

```mermaid
flowchart LR
    T["task 运行<br/>dr/turn 循环"] --> L["唯一写入口<br/>（含模型 I/O 必记—D68 切片）"]
    L["账本<br/>（事实，append-only）"] --> E["只读投影<br/>List<LedgerEvent>"]
    E["只写自己的追加档案"] --> S["分数/校准/抽查档案"]
    E --> X["分数导出（可选）"]
    X["integrations<br/>ScoreExporter 适配器<br/>(Langfuse 等)"]
    M["记忆<br/>(selection.memory)"] --> E["禁止：评估不读记忆"]
    E --> M["禁止：评估不写账本"]
    S --> U["供 row 10 调优消费"]
    U["调优循环<br/>(另一组件)"]
    S --> S["不自动写记忆"]
```

虚线为禁止边；本图的两个禁止边由 §12 的架构测试与行为测试执法。判卷对象与 v0.1 不同：**不再有 seam 旁路档案**—assistant 正文/工具调用块经 D68 切片后就在账本里，`SubjectProvider` 直接从账本事件投影。

- 单向流向：`task` → 账本 → 评估 → 分数档案 → 调优 → 记忆 → 下一任务；评估不反向写账本，不直接读写记忆；
- 评估只读账本：`EvaluationFeed` 的输入是 `List<LedgerEvent>`，不是 `LedgerStore`；调用方负责读，评估拿不到 append 入口；
- 评估不读记忆：既有 `MemoryEvaluationFirewallTest` 已扫 `io/tianshu/evaluation`；施工后继续维持；
- 评估不写账本：新增扫描测试禁止 import `Ledger` / `LedgerStore`；行为测试断言一次完整评估前后账本事件数/schema 不变；
- 评估不读/不写记忆：`SelectionMemoryArchTest` 已禁止 memory 依赖 evaluation；调优组件是唯一“把分数变经验”的合法通道。

### 2.4 事实 / 分数两件分离（D68 修订：产物不再是独立文件）

| 件 | 内容 | 存放 | 读写 | 事实/派生 |
| ---- | ---- | ---- | ---- | ---- |
| 事实 | 本次事实、轮次、工具调用、参数、结果、错误、审批、干预、hook、模型请求投影与 assistant 正文/工具调用块（D68 切片补齐） | 账本 | runtime 唯一写点 | 真值（append-only） |
| 派生 | judgment/score、校准报告、抽查记录 | 评估自己的追加档案 | `CalibrationRunner` / `SpotCheckQueue` | 派生（可重判、可重测） |

为什么判卷对象是账本投影（v0.2 的场反转）：v0.1 把“产物”当成账本之外的第三件，在 seam 旁路另写一遍—这违反纪律（事实只采一遍）：同一个事实（模型说了什么）在评估侧成了一次事实、账本里没有，两者必然同步。书 11.0b.3 要求 `model/response` 是必记事件（保住的事后问题就是“当时模型说了什么”）；v0.1 拿来当边界依据的 F2，变为必记缺口收口。判卷对象（话术/报告/答案）是模型响应的投影—取哪一轮、取什么形态，不是新事实—可重可算，事实只采一遍，两者分账。

为什么分数不能写账本：见 §5.2。

### 2.5 设施可退出（停服检验）

| 关掉什么 | 业务是否照常 | 判分/校准是否照常 | 证据 |
| ---- | ---- | ---- | ---- |
| Langfuse / OTLP 接收端（integrations 适配器） | ✅ 照常（评估主链路无外部调用点） | ✅ 本地判分/归档不依赖导出；导出失败隔离测试 |
| `ScoreExporter`（含 Langfuse 适配器） | ✅ 照常 | ✅ 分数已先归档、导出可重放（§4.9） |
| 默认 LLM judge（可换 `CodeJudge`/业务 judge） | ✅ 照常 | ✅ 已产出的分数不动；新判卷显式跳过 | `Judge` SPI 可替换 |
| 整个评估组件 | ✅ 业务不感知（不在 turn 循环） | 评估本来就不在热路径 | 装配可缺省 |

## #3. 概念系统与数据模型

### 3.0 术语卡（首现先定义）

| 术语 | 本稿定义 | 不指什么 |
| ---- | ---- | ---- |
| 判卷单位 | 一次判卷覆盖的账本范围：`STEP`（一轮/一次工具调用）、`TRACE`（一个任务 run）、`TASK`（跨 run 的任务） | 不是模型调用次数 |
| 判卷用例（`EvalCase`） | 从账本读出来的一段证据 + 可选判卷对象投影（assistant 正文/工具调用块） | 不是业务自身的输入；不是活跃本引用；不是可变对象 |
| 锚点（`anchorSeq`） | 用例冻结时账本的最大 seq；分数与账本的连接键 | 不是时间戳（时间可回跳，seq 不会） |
| 判卷器（`Judge`） | 实现 `Judge` SPI 的测量仪器：代码判断器或 LLM 判卷器 | 不是 rubric 内容本身 |
| `rubric` | 刻度表：维度 + 每档描述；三化身（人读文档/机器断言/LLM prompt） | 不是 judge 的 prompt 本身（prompt 是翻译） |
| 锚定集（`AnchorSet`） | 已有人工标签的稳定 case 集合；judge 的教材与考卷 | 不是训练集（不更新模型权重） |
| 一致率 | judge 分数与人工标签在可比维度上的一致比例；分母只含“双方都判了”的样本 | 不是“分数高低” |
| 校准 | 拿稳定锚定集的一致率与稳定性，达标才上岗的过程 | 不是把 prompt 调到高分 |
| 三化身同步 | rubric 的人读文档、机器断言、LLM prompt 三个物理形态同源 | 不是三份独立标准 |
| 桥接重判 | 尺子升级后，用新旧判卷器重判同一批历史，量偏移与可比性 | 不是自动改写旧分数 |
| 分数档案 | `JudgmentRecord` + `Score` + 报告/spot-check 存档；带 case/seq/scorer/rubric 版本 | 不是账本；不是 Langfuse |
| 投影 | 把账本事件映射成判卷用例的纯函数（span 投影归遥测组件，不在本组） | 不是观测 SDK 的自动埋点 |
| `Sampler` | 三种不同东西：`EvalSampler`（本组）、`ExportSampler`（不收不发）、接收端采样（Langfuse） | 不是统一的“省链开关” |
| 停服检验 | 关掉外部依赖、判分/校准方向是否还是可控 | 不是稳定性测试本身 |
| 方向性分数 | judge 与人工标签不一致时，区分“judge 偏严（人达/judge 不达）”与“judge 偏宽（人不达/judge 达）”；一致率是标量、方向才是诊断信号（08 v1 单向分数 vs v2 反向放水） | 不是两种独立分数 |
| 分层一致率 | 按业务 stratum（线/象限/arm）分别报的一致率；总体 93% 可能掩盖某层 70% 的 B 线边缘样本 | 不是采样率 |
| 证据依赖（`requiredEvidence`） | 判卷器声明的它所依赖的账本事实集（如 `tool/executed.value`）；判卷前校验 | 不是判卷提示词内容；不是业务数据本身 |
| 引用判据（`citedCriteria`） | judge 判定时援引的 rubric 列表 | 不是 reasoning 正文；不是 rubric 全文 |
| 边界对照对（`ContrastPair`） | judge 判一条达标、一条不达标的连续用例对，用于钉住边界；校准报告里的 `discrimination` | 不是 pairwise 调优试法 |
| 分歧样本包（`divergenceSamples`） | 校准报告里附带的“用例 + judge 理由 + 人标签 + 评论 + 引用判据”有序列表；供人改 rubric | 不是自动训练信号；框架不改 rubric |

### 3.1 判卷单位

| 单位 | 覆盖范围 | 典型用途 | 主要手段 |
| ---- | ---- | ---- | ---- |
| `STEP` | 一轮（turn）或一次工具调用 | 工具选对/参数合法/执行成功、上下文是否注入 | 断言/规则（账本事实足够） |
| `TRACE` | 一个 run（`task/started` 到 `task/completed` / `task/aborted`） | 任务级产出、流程是否走完 | code + judge |
| `TASK` | 跨 run 的任务（同一 `taskId`；resume 场景） | 端到端成功率、跨轮产物 | 需要业务提供 run 产物 |

本期默认 **`TRACE`**（最常用的判卷单位）；`STEP` 与 `TASK` 用同一套模型，但 `TASK` 需要业务显式声明“哪些 run 属于同一任务”（`CaseAssembler` 的输入），框架不猜。

### 3.2 `EvalCase`（冻结用例）

| 字段 | 类型 | 语义 | 约束 |
| ---- | ---- | ---- | ---- |
| `caseId` | `String` | 确定性 id：`hash(sessionId, taskId, scope, anchorSeq)`；同一账本重复投影得到同一 id；不可用随机数 |
| `sessionId` / `taskId` | `String` | 账本主键链 | 非空白 |
| `scope` | `enum` | `STEP` / `TRACE` / `TASK` | — |
| `anchorSeq` | `long` | 本用例包含的最大账本 seq | ≥1，且与事件切片一致 |
| `events` | `List<LedgerEvent>` | 冻结的证据切片（按 seq 升序） | 只读；seq 连续；不跨 session |
| `subject` | `Optional<SubjectArtifact>` | 账本投影的判卷对象（assistant 正文/工具调用块，§4.2） | 软层判卷必需；缺失→`SKIPPED` |
| `attributes` | `Map<String,String>` | 业务属性：arm/象限/线/发布版本/stratum | 不可变；由模型原文 |
| `createdAt` | `Instant` | 投影时间（仅诊断，不参与 case id） | — |

用例身份：`caseId` 只由“账本坐标 + 单位”决定，不由投影时间/操作者决定；同一份冻结账本投影相等；追加了新事件的账本会得到新的 `anchorSeq` → 新的 `caseId`（旧用例仍是旧结果，不被覆盖）。

### 3.3 `Judgment` / `Score` / 三态

```text
JudgmentRecord
  judgmentId      唯一（runId+caseId+scorerId 的去重键）
  runId           一次批跑
  caseId/anchorSeq
  scorerId/version
  rubricId/version
  status          SCORED | SKIPPED | FAILED
  score(s)        List<Score>（SCORED 时非空；SKIPPED/FAILED 时为空或说明）
  skipReason      闭枚举（仅 SKIPPED）
  failureReason   闭枚举（仅 FAILED）
  usage           输入/输出 token、模型 id（可空）
  startedAt/finishedAt
  provisional     CANDIDATE judge 产出的分（不进入正式聚合）
```

| 状态 | 含义 | 是否计入一致率分母 | 是否算“判负” | 处理 |
| ---- | ---- | ---- | ---- | ---- |
| `SCORED` | judge 正常给出逐维度结果 | ✅（与人标签可比时） | — | 正常归档 |
| `SKIPPED` | 环境/输入原因没判：限流、模型不可用、输入超限、产物缺失、判据所需证据缺失、rubric 未激活、抽样排除、预算耗尽、源不可取 | ❌ | ❌ | 计数 + 告警阈值；绝不折算成 0/false |
| `FAILED` | judge 跑了但结果不可用：输出 schema 不合法、judge 异常、判卷器配置错 | ❌ | ✅ | 计数 + 告警；不允许静默重试成“低分” |

**`skipReason`（施工时枚举，测试可扩展）**：
`SAMPLED_OUT`、`SUBJECT_MISSING`、`EVIDENCE_MISSING`、`RATE_LIMITED`、`MODEL_UNAVAILABLE`、`INPUT_OVERSIZE`、`RUBRIC_INACTIVE`、`SOURCE_MISSING`、`BUDGET_EXHAUSTED`、`JUDGE_DISABLED`

**`failureReason`**：
`INVALID_OUTPUT`、`JUDGE_EXCEPTION`、`SCHEMA_MISMATCH`

> v3/v4 教训的代码弱化：挽留校准 v3/v4 把限流失败折算成“不达标档”，一致率掉到 ~50% 的脏数据。本设计把“跳过”做成与“判负”不同的类型，校准分母排除跳过；跳过比例超阈值 → 校准无效（`INSUFFICIENT_COVERAGE`），不是“分低”。
> v5 教训的代码弱化：v5 时在缺真实数据集的情况下猜数字真伪。本设计把“维度依赖哪些证据”显式声明为 `requiredEvidence`；判卷前由 `EvaluationRunner` 校验冻结用例是否包含这些事实；缺失 → `SKIPPED(EVIDENCE_MISSING)`，`judge` 不被调用 → 不让测量仪器在没有证据时给出“错误的确定结论”。这与 `SUBJECT_MISSING` 不同：后者是判卷对象本身缺失，前者是判卷对象在但判据依据的事实缺失。

### 3.4 `Score`（逐维度分数）

| 字段 | 语义 |
| ---- | ---- |
| `caseId` / `anchorSeq` | 证据锚 |
| `scorerId` / `scorerVersion` | 谁判的、哪一版 |
| `rubricId` / `rubricVersion` | 用哪把尺子 |
| `dimension` | 维度键（业务定义） |
| `kind` | `BOOLEAN` / `CATEGORICAL` / `ORDINAL` / `NUMERIC` |
| `value` | 数值（布尔 0/1；分类用约定码；序数用档位值） |
| `label` | 分类/序数的可读标签（可选） |
| `passed` | 仅 `BOOLEAN` 维度；不把 `SKIPPED` 当 `false` |
| `reasoning` | judge 给出的理由（可空；不得替代结构化字段） |
| `evidenceSeq` | 引用的账本 seq 列表（可空；让“分数→证据”可点） |
| `citedCriteria` | judge 援引的判据 id 列表（可空；须存在于当前 rubric manifest，否则 `FAILED(SCHEMA_MISMATCH)`） |
| `provisional` | `CANDIDATE` judge 的分数，默认不进入正式聚合；让“分数–判据–可点”，也是抽查选样与分歧归因的键 |

不做合成分：框架不计算“加权总分”（书 04 §4.3 的反面教材）；只返回逐维度分数与计数，业务/调优循环自己决定主指标与约束。

### 3.5 `Rubric` / 锚定集 / 校准报告

#### `RubricManifest`

| 字段 | 语义 |
| ---- | ---- |
| `id` / `version` | 稳定 id + 版本（任何内容改动 = 新版本） |
| `state` | `DRAFT` / `CALIBRATING` / `ACTIVE` / `RETIRED` |
| `dimensions` | 维度键、描述、档位、锚、判定方式（`MACHINE`/`JUDGE`）、证据依赖 `requiredEvidence`（该维度判卷所依据的账本事实键；空=不依赖账本事实，如纯文本针对性判断） |
| `incarnations` | 三化身：`MachineAssertion`、`LLM_PROMPT` 的 ref + sha256 |
| `anchorSetRef` | 稳定锚定集（id@version） |
| `contentHash` | 机器可读内容的哈希（维度/判据的规范化 JSON） |
| `author` / `createdAt` / `provenance` | — |

`requiredEvidence` 的校验空间（S3 裁决）：本期直接写账本 payload（如 `text` / `value` / `render` / `spillPath`），由 `CodeJudge` 在冻结切片的事件载荷里做存在性检查—键即证据；映射只创造第三份口径；第二个消费方再出现抽（同一 id 下的键名漂移由 rubric 升版兜住）。

#### `AnchorSet`

| 字段 | 语义 |
| ---- | ---- |
| `id` / `version` | 若干 `AnchorCase`（`caseId`、冻结用例/产物、人工标签 + 评论 + 引用判据、标注人数、是否已仲裁） + 若干 `ContrastPair`（`passCaseId` / `failCaseId`） |
| `criterionId` | 同一列描述一条判据、一条不达；人工标签是业务真值，框架不生成；评论与判据引用不是可选装饰—08 的实证是“判卷评论是全链条最贵的资产”；没有它们，校准分支无法翻译成判据修订 |

锚定集快照的寿命问题（Q-E13，2026–11–07 已稳：校准资产例外）：`AnchorCase` 的“冻结结果/产物”与 §6.3“评估档案不存储模型原文副本”存在张力。账本若轮转/压缩而锚定集标签仍在，校准会失去参考。采用①：`AnchorSet` 保留被校准后的 subject 快照，登记为“校准资产”（从账本投影一次后冻结），**不是第二份活事实**，与纪律 §5 不冲突。边界：仅 `AnchorSet` 可用、仅保留判卷所需字段、脱敏 fail-closed；账本仍是活事实唯一来源，评估档案不存模型原文副本。

#### `BridgeReport`

`oldRubric` vs `newScorer@newRubric` 在同一锚定集上的每维均值、delta、双方互一致率、`n/skipped`、`comparability`（`STABLE` / `SHIFTED` / `INSUFFICIENT`）。

### 3.6 生命周期图

```mermaid
stateDiagram-v2
    [*] --> DRAFT: 业务写 rubric 骨架
    DRAFT --> CALIBRATING: 登记三化身 + 机器断言
    CALIBRATING --> ACTIVE: 校准达标 + 人批准激活
    ACTIVE --> RETIRED: 升版（新版本从 DRAFT 起）
    RETIRED --> [*]
```

`rubric` 激活（`ACTIVE`）条件（S5 已落）：三化身都存在且哈希与 manifest 一致；审批二选一—`DETERMINISTIC_ASSERTIONS`（纯 `MACHINE` rubric，覆盖全部机器维度）或 `CALIBRATION_REPORT`（解析器回读摘要报告与待激活版本同身份、`qualified`、证据种类匹配—维度集合相等—锚定集绑定一致；门槛 provenance 齐全）。

`ACTIVE` 版本：(a) 绑定的 rubric 精确版本是 `ACTIVE`；(b) 针对该 rubric 版本的 `qualified` 校准报告（身份、种类与登记一致）；(c) 该 judge id 尚无其它 `ACTIVE` 版本；(d) 实例实现 `JudgeLifecycle`—清单上岗时同步迁移实例状态，避免“清单 `ACTIVE` 而实例仍 `provisional`”。`ACTIVE` 之前产出的分数 `provisional=true`、不进入正式聚合。

`RETIRED` 的 `LlmJudge` 仍可判：旧版本保留可读；不能改内容；新版本从 `DRAFT` 重走。

### 3.7 账本 → 用例的映射（只取事实）

| 用例字段 | 账本来源 | 缺失时 |
| ---- | ---- | ---- |
| 时间范围 | `task/started` 到 `task/completed` / `task/aborted` | 无终态=任务未闭合；未闭合用例默认不判（`SOURCE_MISSING`），除非业务显式允许“进行中判卷” |
| 轮次 | `turn/started` / `turn/ended`（按 `turnNo` 配对） | 孤儿轮次：保留证据，标记 `incomplete=true`，软判卷可跳过 |
| 工具调用 | `tool/request` / `tool/callIndex` / `tool/called` / `tool/calling` / `tool/validated` / `tool/executed` / `tool/skipped`（仅 `tool` 名）；按“同轮、同名、未落位期望调用 → 到达序”对位，校验与结果两段证据合并一条 | 未配对：证据保留并标记 `matched=false`；期望了无实证：`hasOutcome=false`（Q-E15） |
| 工具结果 | `tool/executed.value/render/args` | 缺 `value`：数字回溯维度判为 `SKIPPED` 或失败，不猜 |
| 审批/门 | `gate/asked` / `gate/answered` / `gate/decided` | 无门事件=没经过门，不补 |
| 干预 | `intervention/resolved` | 无则不注入 |
| hook | `hook/invoked` / `hook/result` | 无则不注入 |
| 产物 | `model/response` 的 assistant 正文/工具调用块（D68 切片后记）；`SubjectProvider` 在 `EvalCase.responses` 里做业务选择 | v7 旧账本无正文 → `subject_missing`（显式跳过，不猜） |
| arm/stratum | `task/started.controlGroup` | 若未实装或 `CaseAttributes`（业务）；实验聚合拒绝（不允许无 arm 的“对照差”） |

投影是纯函数：同样的 `List<LedgerEvents>` 必得到同样的 `EvalCase`（除 `createdAt`）；`caseId` / `anchorSeq` 确定；不读系统时钟、不读记忆、不读网络。

> 工具实证的配对约束（Q-E15，S2 实测发现）：`tool/validated` / `tool/executed` / `tool/skipped` 的载荷只有 `tool` 名，**不带 `callId` / `callIndex`**；带调用坐标的是 `model/response.toolCalls[]` 的 `callIndex` 与 `gate/asked.calls[]` 的 `callIndex`。因此投影须从模型响应期取调用序，按“同轮、同名、未落位、到达序”对位工具实证；`ToolPair.callId/callIndex` 来自模型响应而非工具事件。同一次调用的校验与执行两段证据要合并成一条（`validatedSeq` + `resultSeq`），校验失败（`ok=false`）是终态。精确到 `callId` 的实证对位需要版本切片补一本源不改 core（不让评估倒推账本），列为后续。

## #4. 端口与 SPI

### 4.1 `EvaluationFeed`（账本 → 用例）

```java
public interface EvaluationFeed {
    List<EvalCase> project(List<LedgerEvent> events, FeedRequest request);
}
```

- 输入是数据，不是账本对象；调用方用 `LedgerStore.readSession(sessionId)` 读出后传入；评估包看不到 `append`；
- `FeedRequest`：`session/task` 过滤、`scope`、是否允许未闭合任务、`CaseAttributes`（arm/象限/stratum）来源；
- 责任：按切分 `task` 时段、校验 seq 连续、配对 turn/tool、计算 `anchorSeq`、生成确定性 `caseId`；
- **不负责**：判卷对象（`SubjectProvider`）、打分（`Judge`）、采样（`EvalSampler`）；但负责把 `model/response` 切成结构化响应（正文/调用/usage/seq）供 `SubjectProvider` 消费；
- 默认实现 `DefaultEvaluationFeed`；业务可替换（比如自定义 task 分组）；
- 本期弱契约（S2）：`TRACE`（一个任务 run 一个用例）与 `STEP`（一轮一个用例）；`TASK` 需要业务 `CaseAssembler` 显式声明 run 归属；框架拒绝（不只用 run 填充）；`EvalCase.responses` 与 `pairing` 随投影一次生成，`subject` 留空由 `SubjectProvider` 落定（`withSubject` 不改 `caseId`）；未闭合任务默认不投影；`FeedRequest.allowUnclosedTasks` 显式允许才产出；事件 seq 断直接拒绝（不补空）。

### 4.2 `SubjectProvider`（判卷对象—账本投影，D68 修订）

```java
public interface SubjectProvider {
    Optional<SubjectArtifact> resolve(EvalCase evalCase);
}
```

为什么从账本投影：判卷对象（话术/报告/答案）是 `model/response` 事件载荷的 assistant 正文/工具调用块，不是业务另交的产物；判卷是“模型说了什么”，评估不再侧路再采（D68 废除 v0.1 的 seam 装饰器）。

`SubjectArtifact`：`text`（该轮 `model/response` 的 assistant 正文，`TextDelta` 拼接）、`toolCalls`（工具调用块）、`stopReason`、`responseSeq`（账本 seq—判卷对象自带，可回指）。

`EvalCase.responses`：`EvaluationFeed` 投影时把 `model/response` 切成可选择集合；`SubjectProvider` 在其中做业务选择。

默认实现：框架提供 `LastResponseProvider`（取该 task 最后一个带正文的 `model/response`—多数域的最终话术）；业务可替换（例如取某轮中间响应、把多轮拼接作为轨迹判卷—Q-E12）。

缺失语义：没有可用正文的纯工具 `model/response` 仍符合正文与工具调用块、`model/request` 含请求投影—这是本组开工前的独立 core 切片（schema v7–v8，见 §2.2）。旧版本（v7 及以前）的 case 无正文，`SubjectProvider` 返回空，`subject_missing`（显式跳过，不是失败）。

备选与否决（v0.1 复盘）：v0.1 曾取 `ModelAdapter` 装饰器旁路捕获（`CapturingModelAdapter` / `ModelArtifact` / `ArtifactStore`）；当时以“零 core 改动”为由；本稿理由由不成立：① 旁路是纪律 §5 的隐门（同一事实两处成真）；② 账本必记缺口是缺陷不是边界（11.0b.3），缺陷不可因“动 core”绕行；③ 隐私不靠事实旁路，投影层脱敏做裁剪。本稿废除三件套。

### 4.3 `Judge` SPI

```java
public interface Judge {
    JudgeDescriptor descriptor();
    JudgmentRecord judge(JudgingInput input); // runId + 冻结用例 + rubric
}

public record JudgeDescriptor(
    String id, String version, JudgeKind kind,
    String rubricId, String rubricVersion,
    String modelId, String promptDigest,
    boolean deterministic
) {}
```

- `CodeJudge`：执行 `MachineAssertion`（业务注册）；输入是 `EvalCase.events` + 可选 `subject`；确定性；不调模型；
- `LlmJudge`（S4 已落）：`rubric` 调模型；`system` 提示渲染 + 输出 schema；用户 = 冻结证据 + 产物；`Judge` 维度形态检查 + 判卷对象前置量 + `requiredEvidence` 证据前置 → 渲染 → 调模型 → 严格解析；任一前置失败都模型调用（缺产物/缺证据不 token 让 judge“猜数字”）；
- **重试策略**：可重试类（`RATE_LIMITED` / `TRANSIENT` / `OVERLOADED` / `STREAM_BROKEN`）按上限指数退避，等待取“本地退避与服务端 `retryAfter` 的较大值”；服务端建议超过策略即视为此刻不可重试，直接停止；耗尽在 `SKIPPED(RATE_LIMITED/MODEL_UNAVAILABLE)`；`CONTEXT_OVERFLOW` → `SKIPPED(INPUT_OVERSIZE)`；不重试；`FATAL` / 其他异常 → `FAILED(JUDGE_EXCEPTION)`；绝不重试非瞬态、输出错/`schema` 错；
- 非空约束（S4 已落）：`judge` 返回在缺真实数据时的数字，维度 id 必须与 `rubric` 完全一致；每维度字段名单 `passed` / `value` / `label` / `reasoning` / `citedCriteria` / `evidenceSeq`；`reasoning` 必须非空；`citedCriteria` 每个 id 必须在该维度清单内；`evidenceSeq` 必须落在冻结切片内；`BOOLEAN` 只收 `passed` 且禁 `value`（value 由框架派生 1/0）；序数/分类 `label` 且字段 `value`；`INVALID_OUTPUT` 与 `rubric` / 证据不符 → `FAILED(SCHEMA_MISMATCH)`；多余字段一律拒绝（防“judge 回想不是 JSON”）。`confidence` 已撤（S5，2026–11–07）：不支持 S4 加字段，判卷可由一致率/稳定性/方向性回答；无消费方前不加无校准语义的自信分；
- `JudgeRegistry`：`JudgeRegistry.register(judge, JudgeManifest)`；只收 `CANDIDATE`，同 `id@version` 同配置哈希 = 幂等操作、不同 = 拒绝（改配置必须升版本）；退役只迁移状态、保留判卷器可读；`activate(judgeId, version, report)` 逐门核对同步状态（§3.6）；
- 可替换：完全可不使用默认 `LlmJudge`，实现自己的 judge；框架只要求 `Judge` 合同。

### 4.4 `RubricRegistry`（三化身与激活门）

```java
public interface RubricRegistry {
    void register(RubricManifest manifest);
    void activate(String rubricId, String version, ActivationApproval approval);
    Optional<RubricManifest> active(String rubricId);
    Optional<RubricManifest> find(String rubricId, String version);
    void retire(String rubricId, String version);
}
```

- `register` 修正（S3 实测）：三化身 ref/hash 已在 `RubricManifest.incarnations` 内；`register` 不再单收一份 `List<IncarnationRef>`—两份入参必然漂移；增 `find` 让退役版本仍可读（S3.6“旧版本保留可读入口”）；
- 机械同步门：`register` 与 `activate` 各三化身其实内容 hash 与 manifest 比对，不一致即拒绝（登记后修改文件、只改证明不更新）；语义门同预期“物理同步”；不证明语义等价；语义由校准报告守住（拿锚定集 judge–rubric 自检两人独立一致率）；
- 机器断言门：所有 `MACHINE` 维度必须有已登记 `MachineAssertion`（按 `dimension` 键）；缺一个即拒绝激活；
- 激活审批（S3 双形态，S5 全部接通）：`ActivationApproval.kind` 二选一—`DETERMINISTIC_ASSERTIONS`（纯 `MACHINE` rubric；审批携带断言测试集 ref/digest + 覆盖维度，登记复核检查全部机器维度–锚定集绑定顺序核对；未匹配断言、报告不存在、摘要不符、身份不符、未达标、种类不匹配、维度缺多、锚定集不一致任一命中即拒绝。顺序是故意的：先证明“批准的就是这份内容（摘要）”，再读内容核对；
- 单一 `ACTIVE` 约束：同一 rubric id 最多一个 `ACTIVE`；升版须先 `retire` 旧版，否则激活拒绝；
- 骨架：框架提供 `RubricRegistry` 版 `validate()`，不是提供具体维度/锚/值；业务填肉；
- 不可变更：`ACTIVE` 后内容只读；开新 `version` 从 `DRAFT` 起；
- 三化身实现：`HUMAN_DOC`（文档）、`MACHINE_ASSERTIONS`（Java 实现或 JSON 规则集，业务选）、`LLM_PROMPT`（模板文本 + 渲染器）；框架默认渲染器按维度/档位生成判卷 prompt；业务可替换。

### 4.5 `CalibrationRunner`（一致率/稳定性/门槛/桥接）

```java
public interface CalibrationRunner {
    CalibrationReport calibrate(Judge judge, AnchorSet anchors, CalibrationPolicy policy);
    BridgeReport bridge(Judge oldJudge, Judge newJudge, AnchorSet anchors);
}
```

校准算法（延续 + 总纲）：

1. 证据前置校验：对每条 `AnchorCase`，按 rubric 维度的 `requiredEvidence` 检查冻结用例是否包含所需事实键；缺 → 该维度 `SKIPPED(EVIDENCE_MISSING)`，`judge` 不被调用（v5 教训）；
2. 对每个 `AnchorCase`：`judge` 的 `SKIPPED` / `FAILED` 不进分母、分别计数；
3. 一致模式 `AgreementMode`：`EXACT`（分类/布尔）、`WITHIN_ONE`（序数档差 ≤1）、`TOLERANCE`（数值绝对差 ≤ε，业务给）；
4. `agreement` 匹配 / 可比（逐维 + 总体）；可报 `n/scored/skipped/failed`；
5. 方向性：对可比样本按人 × judge 列混淆矩阵；`BOOLEAN` 四格统计；`judge` 偏严/偏宽次数；`CATEGORICAL` 混淆矩阵；方向是诊断信号：偏严多→判过松、偏宽多→判过严；`discrimination` 是“尺子有没有刻度”的直接证据；
6. 分层：按 `CaseAttributes.stratum` 分别报 `agreementByStratum`；总体达标但其层显著掉线 → 报告告警，不强制；
7. 稳定性：同一锚定集跑两遍 `stabilityRun(s)`；`flipRate` = 结果不同的可比样本 / 可比样本；LLM judge 必测，代码 judge 可为 0（记录）；
8. 对比对照对：每个 `ContrastPair` 检查 `pass/fail` 两结果（`BOOLEAN`；两判都对仍 `score(fail)`）；`discrimination` 是尺子刻度能力；框架只收集，不改 rubric；
9. `qualified`：收集有边界样本的分歧样本包（`divergenceSamples`）；在 `CalibrationReport` 里呈送；`qualified=false` + `reasons`（方向/分层/判别力/阈值等）；框架只计算与执行，不自动改 `rubric`；
10. 门由人输入：`CalibrationPolicy` 无生产默认；构造器强制 `minAgreement`、`maxSkippedRatio`、`maxFlipRate`、`minAnchorCount`、`maxDivergenceSamples`、`discriminationGated`、`minDiscriminationRate`、`setBy` / `setAt` / `rationale`；框架只执行报告；
11. 发明 85%：由人输入 `CalibrationPolicy`，框架只执行报告。

S5 实测包（`io.tianshu.evaluation.calibration`）：`DefaultCalibrationRunner(Clock, CalibrationRubricResolver)` 按 `run` 外层、case 内层跑“稳定性 Runs、`calibration` / `anchorSetRef` / `judge(id@version)` / run-{k}；首遍驱动计数/一致率/分层/判别力/分歧样本，`flipRate` 比对各遍“状态+分数”签名。`CalibrationPolicy` 14 字段全显式：`minAgreement`、`agreementModes`、`maxSkippedRatio`、`numericalTolerance`、`maxFailureRatio`、`maxFlipRate`、`minAnchorCount`、`maxDivergenceSamples`、`discriminationGated`、`minDiscriminationRate`、`setBy`、`setAt`、`rationale`。框架只计算与执行，不自动改 `rubric`。`CalibrationReportResolver` 读报告族；`CalibrationRuns` 跑、`CalibrationPolicy` 字显式全在报告里。

桥接：新旧判卷器/新旧 rubric 在同一锚定集上同判；输出每维 `delta`、互判一致率、`comparability`。S5 实测判定：全部维度 `delta=0` 且互判一致率=1 → `STABLE`；有可比偏移 → `SHIFTED`（“新尺子更好”）；总可比样本为 0 → `INSUFFICIENT`（新旧跳过/失败数据）。框架不自动改写旧分；跨版本聚合查询必须带覆盖每对系列的 `BridgeReport`，否则抛 `IncomparableVersionsException`；`INSUFFICIENT` 与 `provisional` 分数同样拒绝；同维度混合 `ScoreKind` 也拒绝（`VersionFirewall`）。

纯代码判卷器：确定性 code judge 可以不用人机一致率，改用“断言测试集（已知输入→期望结果）作为上岗证据；`CalibrationReport` 仍记录 `kind=CODE` 与测试集版本。这样不会把“代码判对断言”误当成人一致。

### 4.6 追加式评估档案

```java
public interface JudgmentArchive {
    void append(JudgmentRecord record); // 幂等键：judgmentId；无 update/delete
    List<JudgmentRecord> readRun(String runId);
    List<JudgmentRecord> readCase(String caseId);
}

public interface ReportArchive {
    void append(CalibrationReport | BridgeReport); ...
}

public interface SpotCheckArchive {
    void append(SpotCheckRecord); ...
}
```

形状保证：接口只有追加/读取（对齐账本五纪律①：不改写、无修改入口）；
默认后端：`FileEvaluationArchive(baseDir)`；三条 JSONL 流（`judgments` / `reports` / `spotchecks`）；`InMemoryEvaluationArchive` 供测试（v0.1 的 artifacts 流旁路废除）；
幂等：`judgmentId` 由 `runId, caseId, scorerId` 确定性生成；同一批量跑同 `runId` 无操作（返回已存在）；新 `runId` = 新记录（稳定性/重判需要多份）；
`append` 强：追加单条、写者自审；最后一行不完整 → 读端跳过并计数（不“修复”成半条）；重跑靠幂等；
并发：单进程、单写者；跨进程文件锁不在本期（Q-E9）。

### 4.7 `EvalSampler`（判不判）

```java
public interface EvalSampler {
    boolean include(EvalCase c);
    double rateFor(EvalCase c); // 写进 Score.metadata，供下游加权
}
```

- 确定性：`hash(caseId)` 分桶；同一 case 在任何重试中得到同一判定（Langfuse ingestion 的 traceId 哈希同族）；
- 分层：`stratum` 来自 `CaseAttributes`（如象限/线/arm）；`SamplingPlan` 给每层 rate；
- 功效自检：`SamplingPlan` 带 `baseline`、`minDetectableEffect`、`alpha`、`power`；`PowerCheck` 用两比例样本量公式估算每层所需 N；若计划样本量不足 → 报告 `underpowered`；
- 不自动改 rate：人看着 `underpowered` 决定加样本或改设计；框架只报；
- 三种采样分开命名：`CaseSampler`（评不评）、`ExportSampler`（不收，§4.9）、接收端采样（Langfuse 自己，框架不管）；
- S5 实测 `io.tianshu.evaluation.sampling`：`DeterministicEvalSampler(SamplingPlan)` 的桶值 = `SHA-256(caseId)` 前 8 字节取高 53 位 → `[0,1)`；`include` / `plan.rateFor(case)` 不耦合 `runId` / 投影顺序—这是可解释性的硬约束：掺任何一项，同一用例在不同跑里就会漂移，分层一致率失去意义。`rateFor` 直接读 `SamplingPlan`（读 `attributes` 的层键，缺省回 `DEFAULT_STRATUM`）；采样器不解释层语义。边界实验：命中是期望值，小样本下实际判卷数会偏离 `rate × 用例数`；功效判断以 `run` 实测计入为准。

功效公式与定值集：`requiredN` 由 `(z(1-α/2)-z(1-β))² (p1(1-p1)+p2(1-p2))) / (p2-p1)²`；`p=(p1+p2)/2`，单侧备择、每层自计。TRD 记参数 `baseline` 0.1–0.6（0.1–0.6）、`α` 0.05、`power` 0.8 的定值是 `≈388`；最早草稿里的 415 系笔误，施工时按算术纠正并以 `PowerCheckTest.knownValueMatchesHandCalculation()` 锁死。

### 4.8 `SpotCheckQueue`（抽查）

```java
public interface SpotCheckQueue {
    static String itemIdOf(String judgmentId, String dimension);
    void enqueue(SpotCheckClaim record, SpotCheckReason reason);
    Optional<SpotCheckItem> claim(String reviewerId, Duration lease);
    void annotate(String itemId, String reviewerId, HumanLabel label);
    void adjudicate(String itemId, String reviewerId, HumanLabel label); // 第二人（分歧样本）
    void release(String itemId, String reviewerId);
    List<SpotCheckItem> items();
    SpotCheckStats stats();
}
```

`HumanLabel` 的形状（S7 分量）：`dimension`（须与抽查维度一致）、`kind`（须与抽查类型一致）、`value`（`BOOLEAN` 只能 0/1）、`label`（档位文本，非 `ORDINAL`/`CATEGORICAL` 可空）、`passed`（`BOOLEAN` 派生，与 `value` 同源；`BOOLEAN` 必须为 `null`）、`comment`（必须非空；评论是校准回路最贵的资产，08 v8 就是把人判评论编码进判据）、`citedCriteria`（人引用判据）。

- 状态机：`PENDING` → `CLAIMED`（标注一致）→ `CLOSED` / 分歧 `ADJUDICATED` →（第二人）`CLOSED` / `ANNOTATED`；租约到期可重领；`ADJUDICATED` 仅分歧样本需要第二人；`ANNOTATED` 枚学标记。但不是驻留标志（标注在同一操作内落标签并出态）；保留该枚举是为将来接异步步骤；
- 一致性判定：`BOOLEAN` 比 `passed`，其余 `value`（阈值相等即一致）；一致则不耗第二人，只有分歧才升级；
- 租约：`claim(reviewerId, lease)` 认领后写 `claimant` + 租约截止；过期 `CLAIMED` 可被他人重领—认领人失联不会把队列卡死。`annotate` 必须由认领人本人在 `CLAIMED` 态执行；
- `release` 只能由认领人放回 `PENDING`；
- 标签不重试：已标注的不覆盖；分歧项仲裁人输入不得 = 第一标注人（“一个人的口味”不能当校准真值）；
- 策略：`SpotCheckPolicy`、`EdgeCaseSelector`：按 `N` 每轮抽检 K 条；`EdgeCaseSpotCheckPolicy(EdgeCaseSelector)` 确定性可复现；`EDGE_CASE`、`LOW_CONFIDENCE`、`MANUAL`—没有低置信原因（`confidence` 已于 S5 剔除，Q-E6）；
- 统计只读：`SpotCheckStats` 给 `total/pending/claimed/annotated/adjudicated/closed/agreed/disagreed`；一致率持续只是信号，不自动触发 rubric 修订（人的出口不变）。

边界样本可按判据引用选：`EdgeCaseSelector` 可实现“选出 judge reasoning 引用了某判据 a 的样本”（08 §8.4 的抽查类型）；前提是 `Score.citedCriteria` 结构化，而不是从自由文本里正则抓。

### 4.9 `ScoreExporter`（分数导出，v0.3.1 收窄）

| 项 | 内容 |
| ---- | ---- |
| 契约 | `ScoreExporter.export(runId, records)`；`ExportOutcome`（`SCORED` 判卷的逐维分数 → 外部副本；`exported` + `failed` 必须等于分数条数；不承载 trace/span） |
| 默认实现 | `JsonScoreExporter`（本地文件，追加；一行一条分数，随 selection 发布） |
| 网/流适配器 | `ScoreVocabulary`（identity 维度名本身是合法 snake_case/点名）或注册映射；未登记、非法、重名拒绝；导出器校验失败（§4.9.6 的三个 dashboard 挂不起来） |
| 网络适配器 | `Langfuse` / `ingestion` 的 `SCORE_CREATE` / `EVALUATOR_CREATE` 等 → `tianshu-integrations`（可选，本期不施工） |
| trace/OTLP | 不在本组本体；账本 span 归 `SpanProjector`；OTLP/HTTP 传输归遥测组件（Q–T） |
| 安全 | 避免把 OTLP 原生信号（`SCORE_EVALUATOR` 不是 `SPAN`）与 trace 分流；`ScoreVocabulary` 用 identity（维度名本身是合法 snake_case/点名）或注册映射；未登记、非法、重名拒绝；导出器校验失败（§4.9.6 的三个 dashboard 挂不起来） |
| 失败 | `fail-closed`：`RedactionPolicy` 决定输出是否；默认：把 `score`、`content` / `args` / `output` / `summary`、`contentSummary` 等敏感字段，返回 `false`、只留键、脱敏并继续；不删除样本、计数、告警 |
| 顺序 | 归档先于导出：先写 `EvaluationArchive`；导出失败可重试，下游接 `JudgmentId` 等 |
| 确定性 | JSONL 字段顺序显式、metadata 按键维持一份 `Map.copyOf`；`run/exported` 稳定 |
| 执行模型 | 输出边界：本地 JSONL 在同步/每步（本稿是高松比，不在 turn 循环；有队列→后台线程；输出边界自己重试；不导出 500 同步失败；判列与抽样结果已归档；`RunReport.exportFailed` 记导出失败） |

S57 实测 `io.tianshu.evaluation.export`：`JsonScoreExporter(Path, ScoreVocabulary, RedactionPolicy)`；JSONL 行 schema `tianshu.score/v1`，固定顺序 `schema/runId/judgmentId/caseId/anchorSeq/scorerId/scorerVersion/rubricId/rubricVersion/dimension/scoreName/kind/value/label/passed/reasoning/evidenceSeq/citedCriteria/provisional/metadata`；文件 I/O 失败抛 `UncheckedIOException`（编排计全失败），行级失败继续下一行。

### 4.10 `EvaluationRunner`

能力：批跑、预算、采样、Judge 路由、归档、抽查入队、汇总、导出（可选，S7）。

输入：`EvaluationRunRequest`（账本切片（或 `LedgerStore` 读取结果）、`FeedRequest`、`SubjectProvider`、`EvalSampler`、`Judge`（`ACTIVE`）、`EvaluationArchive`、导出器）。

顺序：投影 → 冻结 → 采样 → judge（逐 case）→ 归档 → 抽查入队 → 汇总 → 导出（可选，S7）。

幂等：同 `runId` 重跑 = 已存在则跳过；新 `runId` = 新记录。

预算等：`runBudget`、`maxModelCalls` / `maxTokens`；耗尽 → 剩余 case `SKIPPED(BUDGET_EXHAUSTED)`，不是失败。

默认单进程：可选 N 并发（受模型池约束）；单进程单写者。

报告：`RunReport`：`cases/scored/skipped/failed`，各 skip/fail 计数、token/成本（若配置了单价）、`underpowered`、`export_failed`、耗时。

失败：`judge` 异常按 S4 分类；runner 本身不把异常当“低分”；归档失败 `fail-fast`（分数不能丢）。

S56 实测包 `io.tianshu.evaluation.run`：`DefaultEvaluationRunner(EvaluationFeed, SubjectProvider, EvalSampler, Judge, RubricManifest, EvaluationArchive, Clock)`；请求 `EvaluationRunRequest(runId, events, feedRequest, budget, samplingPlan, spotCheckQueue, spotCheckPolicy, exporter)`（队列与策略必须成对，单给其一构造拒绝）；产出 `RunReport` 并强制 `scored+skipped+failed == cases`。S57 接纳：归档与抽查入队后调用 `exporter.export(runId, scoredRecords)`；接收端异常返回；`exported+failed` 与分数条数一致。

### 4.11 `EvaluationProfile`（配置记录，非 core）

```java
public record EvaluationProfile(
    List<JudgeBinding> judges,        // id@version + rubric 绑定
    CalibrationPolicy calibration,    // 门槛（人给）
    SpotCheckPolicy spotCheck,
    SamplingPlan sampling,
    ExportConfig export,
    String archiveDir
) {}
```

- 只存在于 evaluation 包，不进 core 配置；15.1c 的 `evaluationProfile` C 层在交付后回写为“selection 组装记录”；
- 构造期自验：judge 必须有 `ACTIVE` rubric + `qualified` 报告；采样 rate ∈ `[0,1]`；门槛 `provenance` 非空；导出端点可有可无（无一不导出）。

## #5. 机制设计

### 5.1 事实管道：账本 → 冻结用例

- 配对：`turn` 按 `turnNo` 配对 `turn/started` / `turn/ended`；工具按 `callId`（缺省 `callIndex`）配对 `tool/validated` / `tool/executed` / `tool/skipped`；gate 按 `callId`；`hook` / `intervention` 按其关联键；
- 完整性：`seq` 必须连续与 `Ledger.verificationChain` 同口径；不连续 → `ProjectionException`（不静默修复）；未闭合任务默认不认（`SOURCE_MISSING`）；
- 证据保留：不裁剪事件（冻结切片全量）；`anchorSeq` 是最后一条 seq；judge 需要的证据由 `JudgingInput` 按维度选择（机器断言可读 `tool` 事实；LLM judge 读完切片 + 产物）；
- 确定性：不读时钟/网络；`caseId` 只由账本坐标决定；
- 跨任务身份：默认一个 `taskId` 只由一个 `TRACE`；`TASK` 单位由业务 `CaseAssembler` 显式给 run 列表，框架不猜。

### 5.2 失败/判负（v3/v4 的代码弱化）

| 场景 | 错误做法 | 本设计 |
| ---- | ---- | ---- |
| judge 被限流 | 记为 0 分/不达标档，`SKIPPED(RATE_LIMITED)`；不计分母；跳过比例超阈值 → 校准无效 | `SKIPPED`，单独计数；不折算 |
| judge 输出不是 JSON | 用正则抓一个数/默认 0 → `FAILED(INVALID_OUTPUT)`；不计分母；告警 | `FAILED`，单独计数；不折算 |
| 产物没取到 | 让 judge 看残缺证据猜数字 | `SKIPPED(SUBJECT_MISSING)` |
| 判据所需证据不在用例里 | 让 judge 看着残缺证据猜 | `SKIPPED(EVIDENCE_MISSING)`；judge 不被调用 |
| 预期型窗口已满 / 截断后 | 让 judge 继续猜 | `SKIPPED(INPUT_OVERSIZE)` 或业务显式压缩后再判；不静默截断 |
| 预算耗尽 | 继续栈/记失败 | `SKIPPED(BUDGET_EXHAUSTED)` |
| 校准跳过比例过高 | 用剩下样本凑一致率 | `qualified=false` + `INSUFFICIENT_COVERAGE` |

告警阈值也是业务策略（`CalibrationPolicy`），框架只执行并报告。

### 5.3 校准：把分数翻译成判据（v1–v8 实测）

| 版本 | 一致率 | 分歧根因 | 动作 | 框架对应 |
| ---- | ---- | ---- | ---- | ---- |
| v1 | 56.3% | 判据漏，直接接回“半条” | 修判据；业务改 rubric → 新版本 | 记录每版 report、分歧样本、逐维一致率；不自动改判据；改 rubric 是人 |
| v2 | 62.5% | 漏“回答核心疑问”（反向放水） | 再修 | 同上 |
| v3/v4 | ~50% | 限流失败折算成“不达标档”（脏数据） | 修 fail 语义：显式跳过 + skipped 计数（§3.3 / §5.2） | 跳过比例超阈值 → 校准无效 |
| v5 | 数据集对齐 | 把真实数据集喂进判卷器输入；机器断言读 `tool/executed.value`；维度 `requiredEvidence` 声明 | 判卷前校验，缺证据显式跳过 | `SKIPPED(EVIDENCE_MISSING)` |
| v8 | 93.3–93.8% | 6 条评论逐条编码判据与豁免；达标上岗；锚定集 + 门槛 + 激活门 | 校准报告里的分歧样本包；人改 rubric；框架桥接重判 | 稳定、可追溯、版本门 |

四条方法论（框架能自动化 / 不能自动化）：

- 校准不是“调到高分”：是把分歧翻译成判据；记录每版 report、分歧样本、逐维一致率；不自动改判据；改 rubric 是人；
- 失败/判负的三态 + 分母排除 + 跳过门：不把失败塞进一致率；
- 门槛由人握在手里：`CalibrationPolicy` 执行 `policy`、记录 `provenance`；拒绝未达标激活；不发明 85%、不自动晋级；
- 分歧方向是诊断信号：按方向性混淆、分层一致率、对照判别力、分歧样本包；不据此自动改判据、不擅自加门（除非业务在 policy 显式声明）。

真实网关校准冒烟实测（`CalibrationRealGatewaySmoke`，2026–11–07，Qwen3–235B–A228B，2 锚点 × 2 跑 = 4 次真调用）：

| 迭代 | 现象 | 定性 | 处置 |
| ---- | ---- | ---- | ---- |
| ① | judge 偶发 `FAILED(INVALID_OUTPUT)`，同锚点成对失败 | 框架缺陷：严格解析器把显式 `"label": null` 当类型错误；缺兜底口径统一为“缺键或 `null`”；类型错误仍 `INVALID_OUTPUT`；补测试 |
| ② | tone 两跑一致 `false`；实交立不住 | 收承诺了账本里没有的电话回访渠道；先停人判：收属只陈述已做动作 |
| ③ | 判据“模型预期与模型一致” | 模型要的费用与手续费；稳定事实可喂给机器断言；只保留风格与可交付；判据改为“如实即可、不逐字核对”；动作真伪归 `MACHINE` 维度 |
| ④ | `qualified=true`，一致 1.0，flip 0.0，9.4 calls；两次独立运行均通过 | 报告存入锚定集 + rubric 七门，judge 大门 `ACTIVE` |

两条边界（本稿实测）：

1. 人判立不住时，模型 `false` 可能是对的 → 校准不是让人迁就模型，也不是让模型迁就人；分歧先判人是否有理；
2. `JUDGE` 维度不得承担稳定性核对 → 要求“逐字与账本一致”一般会随模型输出抖动；这类事实最好由 `CodeJudge` 的 `requiredEvidence` 判定。

校准的对象是人标签 + rubric 判据 + prompt 翻译 + LLM 理解 + 判定的复合链条；框架知道的是这条链的结果（一致率/稳定性/方向、证据、判别力），不假设知道在哪一环；锚点定位靠分歧样本与 `reasoning`。08 的实测还要分出 `v1` 漏翻译、`v2` 反向放水（偏宽）、`v5` 缺证据、`v8` 理解偏差（转写豁免）；框架把可机器化的部分（方向、证据、判别力）报出来，其余由人看 `divergenceSamples` 定位。


### 5.4 版本化与衔接（改尺子=新序列）

- **判卷器 = 规则/代码/模型 + rubric 版本 + prompt**：任一变化 → 新 `scorerVersion`；
- **不可直比**：旧分与新分不在同一序列；聚合查询遇到多版本无 `BridgeReport` → 拒绝（`IncomparableVersionsException`）；
- **桥接**：新旧在同一锚定集上重判 → `BridgeReport`（delta/互判一致率/comparability）；`SHIFTED` 不表示“新尺子更好”，只表示“刻度动了”；
- **旧分不变**：新接不重写历史分；需要“旧序列换算”时，业务显式用报告里的偏移，框架不自动算；
- **rubric 升版顺序**：先改人读设计图 + prompt → 新版本 → 桥接重判 → 重校准 → 再上岗（08 §8.6）。
- **分分辨率升级（二值→三档）是另一种升版**：08 的前置条件是锚定集攒够（业务阈值，如 50+）且二值稳定；顺序同上（设计图 → 两处机器翻译 → 桥接 → 重校准）；档位粒度变化=新版本，但旧分分辨率不升级，不因为“是同一个 rubric 名字”就直比。

### 5.5 三化身同步纪律

```text
rubric vN (人读 md: 维度 + 判据 + 锚 + 校准状态)
| 同版本、同 contentHash、同 anchorSetRef
├─ MACHINE_ASSERTIONS（代码/规则：可机器判的维度）
└─ LLM_PROMPT (judge prompt: 判据 + 锚 + 输出 schema)
```

- **机械门**：三化身 hash 一致 + 机器断言覆盖 + 校准报告绑定 → 才 ACTIVE；
- **语义门**：校准/两人一致率；框架不解析 md 与 prompt 做语义等价判断（做不到，也不假装）；
- **顺序**：先设计图、再机器翻译、再重校准、再上岗；任何“只改一处”会被 hash 门挡；
- **token 经济学**：人读版可写全铺，机器版可写压缩要点（08 §8.6）；框架允许同一 `contentHash` 下不同 incarnation 的长度差异，但语义等价由校准守住。

### 5.6 抽查回流（人的永久位置）

| 项 | 08 实现 | 建议 | 框架提供 |
|---|---|---|---|
| 频率 | 每 50–100 条判卷抽 5 条边缘样本 | `SpotCheckPolicy.everyNJudgments` + `EdgeCaseSelector` | |
| 边缘类型 | B 线脱敏话术、放行挡、reasoning 引用某判据 | 业务 SPI；框架不定义“边缘” | |
| 人的角色 | 审计员 + 标准制定者；不是日常判卷员 | 队列/标注/仲裁；不自动改 rubric | |
| 反向案例 | 同一 trace-id 重跑后已标记样本，人判标签过期，judge 判对 | 用例流 `anchorSeq` 让“标签过期”可被发现；重判需新 caseId | |
| 三种回流信号 | 抽查一致率持续掉（>15% 分歧）、新轮种/新抱怨、调优要改 rubric | `SpotCheckStats` / `DisagreementReport` 暴露；触发动作是人的 | |
| 锚定集合 | 新锚定集可、标准可，比术语活得久（反案例）；重跑后话术已改，人判标签过期而 judge 判对 | 0-E13 已裁（脱敏快照=校验资产例外、2026-11-07）；Q-E14 本期只建模 `anchorSetRef` | |
| 分歧的去向 | `DisagreementReport`（case, judge 理由, 人工标签, 维度）→ 人决定改锚 → 新 rubric 版本 + 校准。框架不把分歧当训练信号自动学习。 | |

### 5.7 采样：统计功效自变量

| 采样 | 守什么 | 单位 | 本设计 |
|---|---|---|---|
| `CaseSampler` | 判卷预算/统计功效 | caseId | 确定性哈希 + 分层；`underpowered` 显式标记；rate 写进 score metadata |
| `ExportSampler` | 管道过载 / trace/session | 确定性哈希 | 默认 1.0；只是入口保护 |
| 接收端采样（Langfuse） | 接收端过载 | traceId | 框架不管理；文档提醒别与判卷采样混为一谈 |

- **功效自检**：`PowerCheck.requiredN(baseline, minDetectableEffect, alpha, power)` 用两比例公式估算；`SamplingPlan` 计划样本量低于所需 → `underpowered=true`。人决定加样本或接受功效不足。这样“sampling=0.1 检出 8pp 需要更大样本”的教训进入报告，而不是变成静默的省钱。

### 5.8 导出（分数归本组，trace 归遥测）

- **score 领域导出（本组件）**：`ScoreExporter` SPI；Langfuse `/ingestion` 的 `SCORE_CREATE` / `EVALUATOR_CREATE` 是评估词汇；OTLP 无原生对应（13.1b.5）；默认 Langfuse 适配器在 integrations（可选，本期不施工）；
- **trace 走遥测组件（0–T）**：账本事实 → span 树 → OTLP；不属本组件，评估侧只消费账本；不把 score 塞进 span attributes；
- **命名词表**：`ScoreVocabulary` 预注册外部名字；名字是评分设计的副产品（04 §4.6）；
- **服务默认**：默认 deny 正文链；fail-closed：策略异常 → 丢整条 + 计数；
- **顺序**：分数先归档，再导出；导出失败可重放；复用记录也重（按 `judgmentId` 幂等）；
- **停服**：导出器缺失/失败不影响判分校准/档案，只记 `RunReport.exportFailed`。

### 5.9 与调优循环的边界（row 9 vs row 10）

| 问题 | 本组件（评估接入） | 调优循环（row 10） |
|---|---|---|
| 指标选哪个、代理链怎么搭 | 不做 | 做 |
| 主指标/约束/分解三段式（可存业务写的评分设计文档） | 做 | |
| 采样率与功效的**数值** | 提供 `PowerCheck` 与 `underpowered` 报告 | 决定接受/加样本 |
| 新旧对比的 **pairwise 同法** | 不做（只产分数；pairwise 是调优的同法） | 做 |
| 实验是否显著 / min_gap / None | 不做 | 做 |
| 改 rubric / 改 prompt 决策 | 不自动做；记录版本与校准（人驱动） | |
| 分数/校准报告/抽查队列 | 本组组件的产出 | 消费 |

**一句话**：本组组件是“尺子 + 读数 + 校准档案”，不是“调优驾驶员”。

## 6. 账本与分数档案

### 6.1 零新事件、零 schema 变更

| 项 | 计划 |
|---|---|
| `DomainEvent` | 评估包不新增/不改名/不加必填键（S0 已由 D68 完成模型 I/O 必填键补齐——那是 core 缺陷修复，不是评估包改动） |
| `Ledger.SCHEMA_VERSION` | ##8##（S0 已升；评估包自身不再变更） |
| 事件目录 | 保持 ##23 类（S0 只改载荷，未增删事件类型） |
| `Ledger.emit` / `EventRecorder` | 评估包不改（S0 已完成必要补齐） |
| 账本读法 | `LedgerStore.readSession`（已有）→ 传 `List<LedgerEvent>` 给 feed |
| 架构测试 | `RepoPackageStructureTest` 只加包/边登记；`MemoryEvaluationFirewallTest` 保持绿 |

### 6.2 为什么不把判卷写进账本

| 理由 | 说明 |
|---|---|
| 防火墙 | 评估若写账本，就要拿 `Ledger` / `LedgerStore` 写入口；§2.3 的“评估不写账本”变成口号 |
| 重放纯净 | 账本是任务事实；判卷事件会让 golden diff 混入“尺子变化”的噪声，replay 对比失真 |
| 事件目录封闭 | 账本事件是 M0 冻结清单；判卷是派生数据，不是任务事实 |
| 版本爆炸 | 版本/校准/抽查产生的记录量远大于任务事件；进账本会把账本变成评估数据库 |
| 可删性 | 业务可能要求删除/标注数据（合规）；账本 append-only 不可删；分数档案是独立生命周期 |

- **代价**：账本不能自证“这条分是谁判的”；补偿：每条 judgment 带 `caseId` / `anchorSeq` / `scorerVersion` / `rubricVersion`，与账本按 `(sessionId, seq)` 可连接；分数档案同样 append-only。

### 6.3 档案形状与锚

```text
<archiveDir>/
  judgments.jsonl   每行一条 JudgmentRecord（含逐维 Score）
  reports.jsonl      每行一条 BridgeReport / CalibrationReport（type 字段区分）
  spotchecks.jsonl   每行一条 SpotCheckRecord（claim/annotate/release 事件）
```

- 三条流各自 append-only；读端按 `runId` / `caseId` 建索引（内存索引，文件可重建）；
- `anchorSeq` 是连接键；`caseId` 是确定性键；`judgmentId` 是幂等键；
- 不存模型原文副本：判卷对象在账本里（D68），评估档案不重复存（facts once）；档案里只有 digest/锚，按需回账本取；
- **已裁例外（0-E13, 2026-11-07）**：`AnchorSet` 的冻结卷快照保留锚 + 供照，登记为校准资产（从账本投影一次后冻结），不是第二份事实，与纪律 §5 不冲突；边界—仅锚定集可用、仅判

### 6.4 重判/重放的时态

| 动作 | 输入 | 约束 |
|---|---|---|
| 重判（换 judge） | 同一 `EvalCase` + 同一 subject digest | 旧 judgment 不动；新 `runId`；锚不变 |
| 桥接（账本增长后） | 新 `anchorSeq` → 新 `caseId` | 旧/新是不同用例，不互相覆盖 |
| 桥接 | 新旧 judge 在同一锚定集 | 输出 `BridgeReport`，不改历史分 |
| 产物缺失 | 账本无正文（v7 旧账本）或按 digest 对不上 | `SKIPPED(SOURCE_MISSING)`，不用别的正文冒充 |
| 账本版本不同 | `schemaVersion` 不同 | feed 只读已知事件目录；未知事件类型 → 投影异常（不猜） |

- **重判的定义**：在账本边界上换尺子 ≠ 重跑 agent、不重调模型（judge 自己的模型调用除外）。这是 13.0.e 的 “judge seam at ledger boundary”：冻结用例是 seam，改 judge 只影响被测系统。

## 7. 消费样本与验收（D38 门）

### 7.1 挽留 pilot 的评估装配（main 代码，不是测试夹具）

```mermaid
flowchart LR
    R["RetentionPilot<br/>AgentRuntime"] --> L["账本（含模型 I/O—D68 切片）"]
    F["EvaluationFeed<br/>TRACE 用例 + 响应切片"]
    P["LastResponseProvider<br/>框架，取最终话术"]
    J["CodeJudge<br/>本轮 4 机 MACHINE"]
    S["JudgmentArchive"]
    Q["CalibrationRunner<br/>锚定集 + 门槛<br/>（独立管线，§5）"]
    H["SpotCheckQueue"]
    X["ScoreExporter<br/>JSONL; Langfuse 适配器在 integrations"]
```

- **业务内容**（放 pilot，不放框架）：`RetentionEvalRubric` 四维全 MACHINE—`tone`（最终话术不得含红线词）/ `toolUsed`（真实触达 E1/E2、RELEASE 不得触达）/ `numberTraceable`（话术里的数字）/ `tierMatch`（GENTLE / RELEASE 不得说折扣弹药，线索限制性 fail-closed）；锚定集 `retention-anchors@1`、三化身同步（人文档 `RetentionAssertions` / LLM 提示版 `DRAFT`）；分数（标 provisional）；判据 14、Score 名与门槛全部业务所有；
- **采样率**（与实际判断各说各话）：`judge/calibration/archive/sample/spot-check/export`；业务侧只通过 `RetentionEvaluationWriting` 组合继续线—`SamplingPlan` 是唯一来源，同时驱动采样器与报告分层；
- **输出选择**：框架 `LastResponseProvider` 从 `EvalCase.responses` 取最后一个带正文的 `model/response`（最终话术）；无正文响应（v7 旧账本纯 tool_call 轮）→ 整条 `SKIPPED(SUBJECT_MISSING)`；该前置门先于证据门（S8 修 `CodeJudge` 合同缺口后与 `LlmJudge` 对齐），不是 `EVIDENCE_MISSING`、不折 0 分；
- **机器断言**：数字可溯从 `tool/executed` 校验，数字与话术数字对联（书 13.0 的 redline 判据：这两维不推 LLM；
- **软判（未进本轮 pilot）**：`LlmJudge` 设施已可用（S4/S5 验收），但 JUDGE 维度的 rubric 激活须先有校准报告（`CALIBRATION_REPORT`）；“针对性/擦边红线”两维留给 pilot 1.1+；先配其与真词校准，再接入 `LlmJudge`；本轮 CI 的判判替代物是账本 judge 干（证据分级 Hook/干预：能干 vs 真跑）。

### 7.2 证据分级

| 级 | 是否进 CI |
|---|---|
| A (CI) | 账本—用例、配对、失败、跳过、版本门、脱敏、导出隔离、pilot 端到端（脚本 judge/假适配器/本地假 `ScoreExporter` 接收端）✅ |
| B（手动） | 真 LLM judge 的一致率/稳定性（真网关、需凭据）；`LlmJudgeRealGatewaySmoke`（S4）、`CalibrationRealGatewaySmoke`（S5, 2 锚点 ×2 跑，含报告+双向激活） |
| C（设计） | 功效公式、Langfuse `ScoreExporter` 字段映射（integrations, Q–T） | ❌（文档 + 契约测试） |

### 7.3 验收清单（红先绿后）

1. `EvaluationFeed` 对一段真实 retention 账本产出 TRACE 用例，`caseId` 重投影稳定；
2. 数字可溯断言对“编造数字”和“1.18→118”分别红/绿；
3. 限流 judge → `SKIPPED`，不参与一致率；校准报告 `qualified=false(INSUFFICIENT_COVERAGE)`；
4. 改 rubric 一处不升级 → 激活被拒；桥接后 → `SHIFTED_STABLE` 报告；
5. 两版分数无桥接 → 聚合拒绝；桥接后标注不可改；
6. 抽查队列：两人抢同一锚，第二人失败；
7. 脱敏策略异常 → 接收端跨零条；导出器标注 → 分数档案完整；
8. 完整评估跑完，账本事件数/schema 不变；
9. `MemoryEvaluationFirewallTest` 继续绿；
10. 全反压 `mvn clean test` 绿（S0 520 为 S0 后基线；selection/retention 增加新测试）；
11. 方向性诊断：构造恒/恒宽 judge，`directional` 计数与 `agreementByStratum` 正确，总体一致率相同但诊断相反；
12. 证据前量与对照：维度声明 `requiredEvidence` 而用例缺该键 → `SKIPPED(EVIDENCE_MISSING)` 且 judge 零调用；`ContrastPair` 的 `discrimination` 对测得开/判不开分别正；
13. **真实本体接收验收（S2 已过）**：`RetentionEvaluationProjectionTest`—真 Runtime + 真 Gate 链路；同时驱动采样器与报告分层；一致率、两轮执行（`callId` 来自模型侧）；判卷对录取取收正文且摘要稳定；投影前后账本事件与 `schemaVersion` 不变；
14. **真网关校验 smoke（S5 已过）**：`CalibrationRealGatewaySmoke` v8 账本锚点 2 跑，报告达标后经存储分别进 rubric 七门与 judge 六门，实例同步 A 一致率 1.0、`flipRate=0.0`；装配由 `CalibrationRealGatewaySmokeHarnessTest` 在 CI 剧本干跑钉住。

## 8. 深钻证据与取舍

### 8.1 挽留 04/08（真实校准数据）

- 04 §4.1 五纪律（append-only/类型化+配对键/seq 连续/崩溃闭合/事实只采一遍）：一天根账本已实现前四条；本组件不复制账本本，只读；
- 04 §4.2 rubric 五图（四对象—维度从失败模式来→分档锚—机器可再下沉→校准闭环）：本组件的 `RubricSkeleton` 只提供工序骨架，不提供内容；
- 04 §4.3 三段式（主指标+约束+分解，不合成）：本组组件只产逐维分数，不做合成；
- 04 §4.6 委托边界—发射端/内核自持，接收端可委托；本组组件把“判卷设施”放本地，导出可选；
- 08 §8.3 v1–v8 校准表—本组组件的三态/跳过/门槛/桥接直接对应；
- 08 §8.5 四道治理（校准门槛/稳定性/版本化/抽查回流）—本组组件的四个机制；
- 08 §8.6 三化身与同步纪律—本组组件的 `RubricRegistry` 机械门 + 校准语义门；
- 08 §8.2 抽检/对照对、§8.3 v1–v8 断点分类、§8.4 抽查类型—v0.3 的**方向性分歧/分层一致率/证据依赖/判据引用/对照对/分簇样本**直接来自这些实测；08 的阈值与维度内容仍归业务。

### 8.2 书 13.0b/13.1b（方法论）

- 13.0b.3 rubric/pairwise/judge 三零件；五步建法；judge 三纪律；
- 13.0b.4 五性质，尤其**时间可比对（换判卷器=换尺子）**；
- 13.0b.5 设施与委托边界（内核/发射端自持，接收端可委托）；
- 13.0b.7 落地五步；
- 13.1b：采样是统计功效自变量、traceId 哈希采样、脱敏在 emit 前、停服检验、六件必做（账本/emit/脱敏/命名字典/seam/门控）；
- 13.1b.5：OTLP 无 score 语义，`SCORE_CREATE` / `EVALUATOR_CREATE` 是领域词汇 → **score 走本组的领域导出；trace/OTLP 归遥测组件（Q–T）**。

### 8.3 Langfuse 源码（装置证据）

| 机制 | 对天枢的启示 |
|---|---|
| 事实 | `EvalTemplate`：判卷器模板是壳，`sourceCode` 是你的判卷函数；版本 `(projectId,name,version)` 唯一；判卷代码/内容归业务；框架只做版本门与托管边 |
| Dataset/Run | 考题/实验存管；运行与分数关联；锚定集/桥接样本可后续委托；本期本地文件 |
| AnnotationQueue | 领单一完成、锁定语义；抽查队列的认领/组同构；本期单进程 |
| OTLP 路由 | `/api/public/v1/traces` 原生 OTLP（protobuf）；与自有 `/ingestion` 并行；trace 走 OTLP（**遥测组件 Q–T**）；score 走本组组件 |
| ingestion 采样 | 按 traceId 哈希，由 trace 决定不随机；`ExportSampler` 同构；评估采样另有功效语义 |
| 停服检验 | 接收端可证（OTLP），内核/发射端不可外包；本组进程内判断/归档优先；适配器在 integrations |

### 8.4 天枢源码（当前事实）

| 事实 | 位置 | 影响 |
|---|---|---|
| `LedgerEvent` 字段 | `ledger/LedgerEvent.java`：`schemaVersion/agentId/seq/eventId/sessionId/taskId/type/timestamp/payload/metadata` | 用例信封：seq 即错 |
| `LedgerStore` API | `append/readSession/maxSeq/close`；接口无 update/delete | feed 只接受读结果；评估拿不到写入口 |
| `model/response` 无正文（现状） | `EventRecorder.modelResponse()` | D68 必记缺口—core 切片补正文；本组组件才有判卷对象源（§4.2 前依赖） |
| `tool/executed` | 有 args/render/value | `EventRecorder.toolExecuted`；机器断言可做（§5.1） |
| `ModelAdapter` | `model/ModelAdapter.java`；`ModelChunk` sealed | 装饰器捕获产物 |
| `PostReasoning` 无正文 | `hook/EventRecorder.java` | 判卷对象不走 hook（账本才是事实源；hook 只做观测聚合） |
| `task/started` | `payload` `EventRecorder.taskStarted()` | `controlGroup` 未安装（Q–E1） |
| 既有防火测试 | `MemoryEvaluationFirewallTest` | 包名/只读约束已前向执法 |
| `RepoPackageStructureTest` | 包白名单+边登记+package-info“身份” | 新包必须登记，施工门多一道 |

### 8.5 机制卡五问（源/意图/收益/不足/启示）

| 机制 | 源 | 意图 | 收益 | 不足（强制填） | 启示 |
|---|---|---|---|---|---|
| 三态判卷（SCORED/SKIPPED/FAILED） | 08 v3/v4；11.0.b.5 fail 方向 | 不让环境失败伪装成质量结论 | 一致率不被脏数据污染；跳过率可告警 | 需要业务锚过滤率；跳过太多仍可能掩盖系统性问题 | 失败语义是通信异常，不是异常处理细节 |
| 锚定集一致+稳定+校准 | 08 §8.3；13.0.b.3 | judge 当且仅当校准后才读数 | 上岗有证据；分歧可归因 | 锚定集小/偏会高估一致率；LLM judge 的非确定性只能量不能消 | 校准产出双份：更准的 judge + 更精确的 rubric；人也被校准 |
| 版本化+桥接重判 | 08 §8.5/8.6/13.0.b.6 | 改尺子=新序列，不移动目标 | 跨版本不做误比；偏移可见；桥接本身不代表新尺子更好 | 桥接样本要维持；校准不证明新尺子本身更优 | 桥接报告说“刻度动了”，不是“新尺子更好” |
| 三化身同步门 | 08 §8.6/8.7 | 人读/机器/LLM 三处同源 | 机器同步可执法；token 分级 | 哈希不证明语义等价；语义只能靠校准；语义门只校验 | 机械门挡“忘改一处”；语义门人+校准 |
| 输出导出 | 08 §8.4/8.7 | 人永远是准确定义者 | 新失败模式/漂移可发现；标签过期可暴露；抽查频率/边缘样本是业务判断 | 覆盖不全；人的位置是审计员+标准制定者，不是日常判卷员 | 抽查要产出 score 映射；OTLP JSONL/protobuf 兼容性属遥测组件（Q–E2） |
| 单向分流/反向放水 | 08 v1/v2 | 单向防放水、框架只接收 | 一致率是标量，分不出偏严/偏松 | 校准失败可归因：偏严–漏判、偏宽–误判、偏混–过松 | 要足够样本；小稳定集下方向统计大，报警与门槛仍只报诊断 |
| 证据证据链 | 08 v5（judge 捕数字） | 不让仪器在缺证据时给确定结论 | v5 类数据能在入口被挡住，judge 调用也省了 | 证据需要业务声明正确；声明漏了仍会错；契约类响应应包含“依赖什么证据”，不只写“判什么” | |
| 对照对 | 判据引用 | 让尺子有刻度“可测、可让抽查定向”，`discrimination` 直接测边界；`citedCriteria` 让分数可审计、抽样可选 | 对需要人工构造；判据 id 维护成本 | 锚定集不只是带标签的样本，要有打边界的结构 |

### 8.6 为什么不是 08 的直接移植

- 08 是挽留域的操作故事：维度、锚、判据、豁免、抽查频率都带业务内容；直接移植会把业务尺子焊进框架；
- 08 的 trace 形状带 `script:fmt`；天枢要的是“可退出的设施，导出是可选边”；
- 08 的 Langfuse 托管是当时的选择；天枢要的是“可退出的设施，导出是可选边”；
- 08 的校准是脚本；天枢要可复用的 `CalibrationRunner` + 账本门 + 桥接报告。

## 9. 开放问题（Q–E）

| 编号 | 问题 | 现状 | 建议 | 谁定 |
|---|---|---|---|---|
| Q-E11 | 对照组标签从哪来 | `ledger.md` 声明 `task/started.controlGroup`，代码未安装；`TaskContext` 无 arm；本期由业务 `CaseAttributes` 提供；版本锁作为独立 runtime（可选锁不升级） | 用户（是否扩容 runtime） |
| Q-E12 | OTLP 编码（遥测组件）与 Langfuse `ScoreExporter` 适配器（integrations） | JSON 还是 protobuf？Langfuse 是否收 JSON？Langfuse OTLP 路由由 pro；OTLP/HTTP 规范有 JSON；2026-11-07 明确：Langfuse 本轮评估做完再做；用户 / OTLP 适配器等用户自己换 transport + JSON + 接收端；Langfuse score 适配器在 integrations，接平台实时按实测补 protobuf/transport；组件不做 D68 输出；用户 2026-11-07 明确：Langfuse 适配器等本轮评估做完再做；用户 / OTLP | |
| Q-E13 | 关闭（已解决） | 产物捕获新路子—装饰器→vs-core→观察等→D68 锁；判卷对象从账本投影；core 只做账本必记切片；已裁决（D68） | 用户 |
| Q-E14 | rubric 内格式 | JSON/VANIL vs Java 代码；业务内容需要可 diff/可版本化；机器断言可能要代码；机器模型用 JSON（可略静态），机器断言宜用 Java SPI/规则集；人读 md；三者同版本 | 用户 |
| Q-E15 | 锚定集/标签存储 | 本期文件（archiveDir）；长期可能要 DB；S0 3: Langfuse Dataset 可后续适配 | 用户 |
| Q-E16 | judge 输出 schema | 是否允许 `confidence` / 多标签 | 08 有 reasoning；置信度可用于抽查选择；54 B 量：`reasoning`、必维字段严格、多标签后续。55 已裁（用户 2026-11-07）：`confidence` 不扩判分 schema | 用户 |
| Q-E17 | 分数档案长期后端 | 文件 JSONL 便于测试/审计；量大要 JDC/对象存储；先文件；接口 SPI 与 `LedgerStore` 后端选型同族 | 用户 |
| Q-E18 | 功效自检还是硬门 | 公司有阈值；`underpowered=true` 先告警；`underpowered=true` 不自动断；本期不施工 | 用户 |
| Q-E19 | 抽查/归档进程 | 实例倒换重拿；多实例容量认知并发写；本期单实例；跨进程归 integrations | 用户 |
| Q-E20 | judge 自身是否被观测 | 延迟/失败/成本 | 08 提 judge 也过五性质；`RunReport` 有统计；v1 统计 `RunReport`/档案；完整 judge trace 后续 | 用户 |
| Q-E21 | 成本单价 | `JudgmentRecord` 有 token；本期文件侧；业务配置单价；框架算单价；无单价只保默认 | 用户 |
| Q-E22 | 多产物的 subject 范围 | 08 §3.5 的最终话；有的域要判整条链；业务 `SubjectProvider` 决定；框架只结构化传 artifact（text/ref/digest） | 用户/业务 |
| Q-E23 | 锚定集快照与不存模型原文副本 | 本期文件 `AnchorSet` 含冻结用例；S0.3 不存原文，只存 digest；业务可选择 `powered` 锚；二选一：① 锚定集保留原 subject 快照（反向保持案例）；② 只存 digest + 账本原快照 SLA | 用户 |
| Q-E24 | 锚定集刷新与标签过期 | 08 反转案例；重跑后账本已改；人判标签过期；锚定集的取样应是“业务输入/输入”，不是一次 run；本期只建模 `AnchorSet.id/version`；刷新节奏/源检测不自动刷新；已确认（2026-11-07）：按接口建议→抽样单位=业务场景/输入；本期只建模版本，不自动刷新检测 | 用户 |
| Q-E25 | 工具真实证据链 | `tool/validated` 这些 | `tool/executed` / `tool/skipped` 链路只有 `tool` 名，无 `callId` / `callIndex` / `model.response.toolCalls` / `gate/asked.calls`；模型响应应为期望调用调用源，按“同轮、同名、未落位 + 到达序”对位；两段证据合并；精确 callId 对位需账本补键；暂不改 core；已按此收口落码（2026-11-07）；账本补链列为后续独立切片 |

## 11. 明确不做（边界宣言）

1. 不做 rubric 内容/维度/锚/判据/豁免（业务含）；
2. 不做门槛数值、自动告警、自动激活（人给门槛，框架执行）；
3. 不做自动改 rubric / 自动改 prompt / 自动学习（抽查回流是人驱动）；
4. 不做调优循环：主指标选择、代理链、pairwise、min_gap 判定、晋级决策（row 10）；
5. 不做模型调用 replay 录制 / 录制 judge 本体（复用 `ModelAdapter`；录制归调优/可靠性）；
6. 不做跨进程队列 / 分布式锁 / 多写者；
7. 不做 UI / 标注平台 / judge 托管平台；
8. 不做“把分数写进账本”/新增账本事件/`schemaVersion` 变更；
9. 不做读记忆/写记忆/把分数自动变成经验（调优组件是合法通路）；
10. 不做隐藏事实再采样（D68 模型 I/O 属账本必记，归 core 切片；判卷对象只做投影，不再采一遍）；
11. 不做加权总分的“单一综合分”；

> （注：部分内容由豆包 AI 生成）