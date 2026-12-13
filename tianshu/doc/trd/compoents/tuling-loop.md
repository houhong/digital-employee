# 组件 TRD：调优循环（Tuning Loop）

## \#0 证据勘察与设计摘要

### 0\.1 五个关键事实

||事实|证据|对设计的约束|
|---|---|---|---|
|F1|调优循环的方法论已经成熟：四病灶、四机制、八步、三条纪律、收敛判据|挽留 07 号 TRD 全文；书 13\.0\.b\.5 六回合坐标下样例|组件化的任务是提炼设施，不是重新发明方法论|
|F2|天枢代码==零调优代码==，也==零 record/replay 适配器==|`grep -r "Tuning"` 调优/坐标下降 主码无命中；`LocalScriptedAdapter` 只在测试|这是从零起的组件。没有历史包袱；重放适配器必须新写|
|F3|评估 50–59 已经提供完整界面：`ScoreAnchor/seq/evidenceSeq/rubricVersion/provisional`、`JudgmentRecord` 三态、`EvaluationArchive` append\-only 等等、`RunReport`|`PowerCheck.spec`、`JudgeDescriptor.deterministic`|调优只读评估档案；判定所需的“分数/效用/确定性”全部由评估提供，不重造|
|F4|seam（被测模型输入）判定式不是代码归并：`==` 被测模型输入的输入是否改变|07 号 11 行动面判定表；注入选材/remedy 是 harness 代码却属上游；分值分类/判卷 rubric 是评估代码却属下游|必须由改动面声明 \+ 门禁执法，不能“改了哪个字段”推断|
|F5|最危险的失败不是噪声，而是**假阴性 \+ 自动撤销**|07 号：上游改动用 replay → 模型未被调 → diff 必空 → 判“无信号”→ 回滚|新组件必须让这种情形不可发生（fail\-closed），否则设施本身创造负价值|

### 0\.2 三层裁剪（设施 / 内容 / 入）

|层|归谁|内容|
|---|---|---|
|**设施（本组件）**|框架|轮次状态机、seam 门禁、预写冻结、重放适配器与 golden diff、实验统计与三值判定、回归库、护栏与停止资格、分数锚|
|**内容（业务）**|接入方|指标体系与目标线、杠杆清单、假设、改动、噪声实测、留/出集、对表证据、触发证据、停轮签署|
|**入（决策位）**|人|开轮、出假设、改代码、签署判定、确认停轮|

裁决理由：框架能保证的是**程序正义**（先预写、单变量、不追噪声、改环入库前拦截），不能保证**内容正确**（指标选得对不对、假设是不是真因）。这条边界与评估组件的“设施/内容/出口”裁剪同构（evaluation\.md §2\.1）。

### 0\.3 与已有设施的分界：尺子 vs 驾驶员

|设施|回答的问题|输出|不做什么|
|---|---|---|---|
|评估（row 9）|“现在分数可信吗？”|分数、档案、校准报告、抽查题|不改参数、不选坐标、不做改动决策|
|调优（row 10）|“下一步改什么？改完算不算数？”|轮次档案、判定、回归、护栏信号|不判卷、不造分数、不执行改动|

一句话：**评估是仪表盘，调优是引擎；账本是事实，轮次档案是管理证据。调优只读评估档案和账本，不反向写任何一边。**

### 0\.4 为什么现在做

1. 评估已经够用：MACHINE 四维（tone/toolUsed/numberTraceable/tierMatch）；JUDGE 模型判列维度可消费；JUDGE 未校准不能 ACTIVE。循环第一版只吃 MACHINE——这是显式的、安全的。

2. 没有循环，参数变更只有两条路：拍脑袋，或全量上线。两条都绕过护栏，等于把“参数资产”交给运气。

3. 分解分数已经产出：坐标下降的“方向盘”是 `min(分解分数)`；评估四维 MACHINE 恰好就是分解后的坐标；现在不接，评估的读数就停在报告里。

4. 循环跑起来会反向评估：真实样本要与本版本 JUDGE 校准的输入（evaluation\.md §13 的 pilot 缺口），但这是副产物，不作为依赖。

5. 反证条件：若近期有真实外部消费方要指标、不需要更改参数。目前无此信号（用户 2026\-11\-08 裁决：先做循环）。

### 0\.5 与挽留 07 号 TRD 的刻意差异（组件化必须补的牙）

||07 号原样|本组件|为什么|
|---|---|---|---|
|1|业务 SOP，人按文档执行|设施：状态机 \+ 门禁 \+ 档案|SOP 不可审计、不可回归；设施才能执行“单变量/预写/入库”|
|2|seam 判定是表格 `SeamTable`|`ChangeFace` 声明 \+ 指纹校验|文档可以跳读；门禁不能跳过|
|3|上游调用 replay → 空 diff → 判无信号 → 回滚|重放指纹未命中 → `INVALIDATED(REPLAY_MISS)`（硬失败）|把最危险的假阴性变成显式失败|
|4|“预写验收”散在各处|`PreRegistration` 在测量前冻结（坐标/方向/门槛/噪声来源/种子数/测量刀/嫌疑标记）|判定只读它|
|5|嫌疑指标是散文本|`Coordinate.suspect` \+ `provisional` 判定|对表证据才是调优最常见的作弊|
|6|回归库把 trace 收进去|`trace` 收在任务 → 改前失败证据 \+ 改后重录的期望 trace|把改前 trace 当基准，CI 会永远红|
|7|停止判三个条件|`CONVERGED_ELIGIBLE`，人签署停轮|与评估激活门同构：计算归机器，签字归人|
|8|无触发归属模型|`RoundTrigger` 三型 \+ 证据形状校验 \+ 责任人|事故轮与常规轮不能同责同类|

## \#1 门面三段式

### 1\.1 我提供什么

- 八步轮次骨架：选坐标 → 出假设 → 声明改动 → 判 seam → 预写 → 测量 → 判定/归档 → 下一轮；状态机与门禁由设施强制。

- seam 门禁：`ChangeFace` 声明是否改变被测模型输入；未知杠杆默认上游；上游改动请求 replay 直接拒绝。

- 预写验收：`PreRegistration` 在测量前冻结（坐标/方向/门槛/噪声来源/种子数/测量刀/嫌疑标记），判定只读它。

- 两类重放：`turn replay`（重放模型，比对账本）与 `evaluation replay`（重判冻结用例，比对分数）；录制适配器无锁可并行、重放适配器命中即失败。

- 实验统计：显式种子、噪声地板先行、`|效应| > minGap` 三值判定：`NO_SIGNAL` / `WORSENED`；功效反推样本量。

- 回归库：只收验证通过的改动；条目带版本钉与校验源；CI 回归轮执法。

- 护栏与停止资格：过拟合、代理漂移、发散三信号；收敛资格可计算，停轮由人签字。

- 分数锚：判定档案引用账本 `seq` 区间（复用评估已有的 `Score.anchorSeq` / `evidenceSeq`），事实不复制。

### 1\.2 我不做什么

- 不执行改动（不改 prompt、不改代码、不改阈值）；框架只收 `ChangeFace` 与前后证据。

- 不决定指标体系、目标线、杠杆清单、假设、留出集、对表证据；这些是内容，归业务。

- 不自动开轮、不自动停轮、不自动上线/回滚生产。

- 不判卷、不校准 rubric、不维护评估档案。

- 不写账本、不加账本事件、不改 `schemaVersion`。

- 不做在线分流/AB 平台、不做因果推断、不做 UI 看板。

- 不做 LLM 自动提议改动（RSI 内容层，2\.0 再议）。

### 1\.3 何时读我

- 任何 prompt / 注入选材 / 阈值 / 门规则 / 模板 / 记忆条目 / remedy 文案要进生产前；

- CI 回归轮标准变红时；

- 模型或判卷器升级后需要重启循环时；

- 有人问“这个改动算不算数、能不能入库、要不要停”。

## \#2 合同分账与数据流

### 2\.1 三层裁剪（镜像 evaluation\.md §2\.1）

|层|本组件给什么|业务给什么|出口/入|
|---|---|---|---|
|**设施**|状态机、门禁、重放器、统计器、回归库、护栏、档案|—|设施可退出（§2\.4）|
|**内容**|—|坐标与目标线、杠杆目录、假设、改动、噪声实测、留/出集、对表证据|内容不进框架代码|
|**出口**|判定结果、轮次档案、CR 可引用的证据包、停轮签署、上线决策|人签字||

裁决：设施只保证程序，内容由业务负责。框架不替业务选指标，也不替人拍板停轮。

### 2\.2 模块与包归属

Maven 模块：`tianshu-selection`；模块=构建容器，包=组件身份（D\-E1）；评估同款先例。
包根：`io.tianshu.tuning`；跨组件设施，与 `io.tianshu.evaluation` 平级，不寄居 `selection.*`。
子包：`coordinate` / `seam` / `round` / `acceptance` / `replay` / `experiment` / `regression` / `guardrail`；按八阶段\+切分（D79 判据：合同族，不是目录美观）。

**根类与谁引用、身份**

|根类|谁引用|身份|
|---|---|---|
|`ChangeFace`|`seam` / `acceptance` / `round`|一次改动的声明面|
|`MeasurementMethod`|`seam` / `acceptance` / `replay` / `experiment`|`REPLAY_TURN` / `REPLAY_EVALUATION` / `EXPERIMENT`|
|`ScoreAnchor`|`acceptance` / `regression` / `round`|判定与账本 seq 区间的锚|
|`TuningException`|全部|设施级显式失败基类|

**子包职责与登记边**

|子包|放什么|允许依赖|
|---|---|---|
|`coordinate`|`Coordinate` / `Scoreboard` / `ArchiveScoreboard` / `Lever` / `LeverCatalog` / `ProxyLink` / `SelectionOverride`|根|
|`seam`|`SeamTable` / `SeamRule` / `SeamClassification` / `SeamViolationException`|根|
|`acceptance`|`PreRegistration` / `ReplayExpectation` / `StatisticalTarget` / `Verdict` / `Decision` / `DecisionEngine` / `ProxyEvidence`|`coordinate`、根|
|`replay`|`RecordingModelAdapter` / `ReplayModelAdapter` / `RequestFingerprint` / `GoldenFixture` / `ReplayRunner` / `ReplayDiff` / `EventNormalizer`|`coordinate`、根|
|`experiment`|`ExperimentPlan` / `ExperimentSubject` / `NoiseFloor` / `Distribution` / `EffectEstimate` / `DefaultExperimentRunner`|`coordinate`、根|
|`regression`|`RegressionLibrary` / `RegressionEntry` / `RegressionGate` / `EntryStatus`|`replay`、`coordinate`、根|
|`guardrail`|`GuardrailPolicy` / `GuardrailEvaluator` / `GuardrailSignal` / `StopEligibility`|`coordinate`、`acceptance`、根|
|`round`|`TuningLoop` / `TuningRound` / `RoundState` / `RoundJournal` / `RoundTrigger` / `RoundLease`|全部（唯一装配层，镜像评估 `run`）|

外部依赖边（单向，登记后由门禁执法）：

- `tuning → evaluation`（`Score/archive/run/PowerCheck/JudgeDescriptor/VersionFirewall` 直接来自评估公共接口）

- `tuning → ledger`（只读 `LedgerEvent`）

- `tuning → model`（`ModelAdapter`）

- 复用而非重写：`PowerCheck`、`Ids.sha256Hex`、`VersionFirewall`；禁止让 `evaluation → tuning`（尺子不得依赖驾驶员）。

- 门禁新增 `TuningDependencyArchTest`：登记包白名单、`SANCTIONED_EDGES` 边矩阵、包导下行、禁止设施前级、禁止写账本；`RepoPackageStructureTest` 登记新包（D48 先例）。先验红：先让一条未登记边（如 `seam → acceptance`）触发红，确认门禁真的在执法，再还原。

### 2\.3 数据流铁律

（虚线为禁止边：`ReplayModelAdapter` 只读录制件，命中不到就 `INVALIDATED`。评估侧的对应图见 evaluation\.md §2\.3。）

1. 分数只从评估档案消费；replay 重判也走评估的 `Judge` / `EvaluationRunner`，不另起判卷器。

2. 改动面由人声明，设施只校验 seam：框架不嗅探代码、不解析 diff；它校验声明与重放指纹是否一致。

3. 预写先于测量：`PreRegistration` 必须先持久化，测量才开始；判定函数只读预写 \+ 测量结果。

4. 只有验证通过的改动能改金标准：`IMPROVED` 且非 `provisional`；`WORSENED` / `NO_SIGNAL` 只归档为证据。

5. 轮次不写账本：轮次档案进 `RoundJournal`（append\-only 独立存储）；判定只引用账本 `seq`，不复制事件。

### 2\.4 设施可退出

不接调优组件时：运行时、账本、评估、业务 pilot 全不受影响；没有任何 core 类型被修改；`io.tianshu.tuning` 不启动、不被引用即可。`RoundJournal` 可丢弃；回归库标准可由 record 重做重建（成本可接受）。停服检验：卸载调优包后，全仓除调优测试外零编译失败、零行为变化。

### 2\.5 与评估的接口：row 9 vs row 10（复述 evaluation\.md §5\.9）

|事项|归评估|归调优|
|---|---|---|
|分数、三态、连续值|✅ 只读||
|rubric 内容/锚定集/校准报告|✅ 只读消费（不裁决）||
|抽查题、分族样本|✅ 产出||
|采样率、功效样本量|✅ 提供 `PowerCheck`|✅ 用它反推实验规模|
|指标选型、代理链、三段式||✅|
|`min_gap`（最小可判效应）、噪声地板、种子数||✅|
|改 prompt / 注入/阈值 / 模板||✅（驱动）|
|上线/回滚生产||❌（业务发布系统，不执行）|

一句话：**评估给“尺子 \+ 读数 \+ 校准档案”，不管人调参；调优给“程序 \+ 判定 \+ 沉淀”，不造分数。**

### 2\.6 与账本/档案的接口

|读|用途|写|
|---|---|---|
|`LedgerEvent` 流|turn replay 的 golden diff；失败样本定位|❌ 零写入|
|`EvaluationArchive.judgments()`|构建 `Scoreboard`；取 `Score.anchorSeq` / `evidenceSeq`|❌ 零写入|
|`RunReport`|批跑规模/跳过/失败/功效自检|❌ 零写入|
|`RoundJournal`|轮次状态与预言|✅ 只追加|

账本零变更：不加事件、不改 `schemaVersion`、不改 `PayloadKeys`。调优轮次是**管理证据**，不是领域事实；把它写进账本会污染领域重放并制造 schema 债。

## \#3 概念系统与数据模型

### 3\.0 术语卡

|术语|定义|易混点|
|---|---|---|
|**坐标（Coordinate）**|分解分数的一个可优化分项（某维度 × 聚合口径），带方向、目标线、是否约束、是否嫌疑|不是“指标名”；一个维度可拆多个坐标|
|**杠杆（Lever）**|能改变某坐标的可配置量/代码点|不是“改动”；杠杆是位置，改动是动作|
|**改动面（ChangeFace）**|一次改动声明的杠杆（默认单杠杆，捆绑说明） \+ 是否改变被测模型输入|不是代码 diff；是声明|
|**seam**|被测模型输入边界；与代码归属正交||
|**测量刀（MeasurementMethod）**|`replay` / `experiment`|不是“测试方法”泛称|
|**replay（重放）**|用录制响应/冻结用例重测量；不重新调用被测模型|不是“重跑一遍”；输入变了就不是 replay|
|**experiment（实验）**|改变模型输入后用显式种子多次真实运行、出分布|不是“多跑几次看看”|
|**min\_gap（最小可判效应）**|判定“有变化”的最小效应门槛，必须大于实测噪声地板；目标线是“够不够好”，`min_gap` 是“看不看得见”||
|**预写验收（PreRegistration）**|测量前冻结的坐标、方向、门槛、种子、噪声来源|不是“验收标准文档”；是带不变式的记录|
|**噪声地板（NoiseFloor）**|同一配置重复得到的指标波动（连续读数=极差；二值读数=Wilson 区间半宽）|不是假想区间；是 `min_gap` 的下界；二值坐标的 0/1 极差恒为 1，不能当噪声|
|**金标准（GoldenFixture）**|可重放的基准 \+ 录制响应 \+ 期望|不是测试快照；带版本钉|
|**回归库**|已验收改动的金标准集合|不是评估档案；只收验证通过的|
|**嫌疑指标（suspect）**|与最终目标只通过代理链相关的指标（如采纳率）|不是“不准的指标”；是“不能单独定案的指标”|
|**provisional**|嫌疑坐标的改善尚待对表证据的临时判定|不是“可能错的分数”；是判定状态|
|**发散**|连续多轮 min 不动或震荡|不是“没找到假设”；是循环本身该停|

### 3\.1 一轮的完整状态机（八步）

||状态|谁做|门禁|
|---|---|---|---|
|①|`OPEN` → `COORDINATE_SELECTED`|设施算 `min`；人可覆写|覆写必须记录 `SelectionOverride`（成本/收益理由）|
|②|`COORDINATE_SELECTED` → `HYPOTHESIS_READY`|人|假设必须引用失败证据（caseId / 账本 seq）|
|③|`HYPOTHESIS_READY` → `CHANGE_DECLARED`|人执行改动 \+ 声明|单杠杆；多杠杆须 `bundleReason` \+ 人签|
|④|`CHANGE_DECLARED` → `SEAM_CLASSIFIED`|设施|上游 → 只许 `EXPERIMENT`；未知杠杆默认上游|
|⑤|`SEAM_CLASSIFIED` → `PREREGISTERED`|设施 \+ 人|冻结预写；测量前必须落盘|
|⑥|`PREREGISTERED` → `MEASURING`|设施|只按预写的刀与规模执行|
|⑦|`MEASURING` → `DECIDED`|设施判定，人签|判定只读预写；`WORSENED` 不得入库|
|⑧|`DECIDED` → `ARCHIVED`|设施刷新记分板|只有 `IMPROVED` 非 `provisional` 改金标准|

任意非终态都可由人 `ABORTED`（带原因）；`ABORTED` / `INVALIDATED` 之后只能开新轮，不能在同一 `roundId` 上续跑（预写不可变）。

终态：`ABORTED`（人主动放弃，带原因）、`INVALIDATED`（设施判无效，原因见下）。

|失效原因|触发|语义|
|---|---|---|
|`REPLAY_MISS`|重放请求指纹未命中|seam 声明错了或输入有易变值；不是无信号|
|`SEAM_VIOLATION`|上游改动请求 replay|门禁拒绝，轮次不能进入测量|
|`PREREG_MISSING`|测量前无预写|拒绝测量|
|`NOISE_FLOOR_MISSING`|实验无实测噪声来源|拒绝实验预写（顺序不可反）|
|`JUDGE_NONDETERMINISTIC`|evaluation replay 使用非确定性判卷器|改用 experiment（重判 N 次）|
|`SCORE_INCOMPARABLE`|基线/候选的 rubric/judge 版本不可比且无 `STABLE` 桥接/复用评估 `VersionFirewall`||
|`LEAST_LOST`|轮次租约超时/被接管|旧轮次只读归档，不得再写|
|`BUDGET_EXHAUSTED`|测量预算耗尽|记录 `underpowered`，不折 0、不判 `WORSENED`|

### 3\.2 坐标与分解分数

```java
public record Coordinate(
    String id,
    String dimension,
    Aggregation aggregation, // PROPORTION / MEAN
    Direction direction, // HIGHER_IS_BETTER / LOWER_IS_BETTER
    double target,
    boolean constraint, // 约束坐标不参与 min()，破线即事故轮
    boolean suspect // 嫌疑指标：改善只能 provisional
) {}
```

记分板规则：

- 目标坐标 = 非约束坐标；`min()` 只在目标坐标上取；约束坐标单独查红线。

- `PROPORTION` 分母 = `SCORED`；用例 `SKIPPED` / `FAILED` 不计分母、不折 0（与评估校准同口径）。

- `MEAN` 对 `NUMERIC` / `ORDINAL` 生效；`CATEGORICAL` 须先由业务映射为序数，否则拒绝建坐标。

- 基线/候选的 `scorerId/scorerVersion/rubricId/rubricVersion` 必须一致，或附 `BridgeReport.STABLE`；否则 `SCORE_INCOMPARABLE`。

- `provisional` 分数不进入判定（评估已定义：`CANDIDATE` judge 的分不进入正式集合）。

覆写：`SelectionOverride(coordinateId, chosenInstead, costBenefitRationale, by, at)`；设施允许人偏离 `min`，但覆写必须有成本/收益理由并进轮次档案；连续覆写触发护栏“方向漂移”提示。

### 3\.3 改动面与 seam

```java
public record ChangeFace(
    List<String> leverIds,        // 默认一个；多于一个必须有 bundleReason
    Set<String> touchedComponents,
    boolean changesSubjectInput,  // 唯一判定输入
    String summary,
    Optional<String> bundleReason // 多杠杆原子改动才允许
) {}
```

判定式：

- `changesSubjectInput == true` → 上游 → `EXPERIMENT`；

- `changesSubjectInput == false` → 下游 → replay 可用。

门禁不对称性（关键）：声明“否”但实际改了输入 → 重放指纹未命中 → `INVALIDATED(REPLAY_MISS)`（抓住谎报）；声明“是”但实际没改 → 只是多花了实验预算（安全方向）。所以门禁**不依赖人诚实**。

未知杠杆：`SeamTable` 无登记 → 默认 `true`（上游、贵的一侧），并要求在轮次档案写明归类理由。

样例（来自 07 号判定表）：

|改动|改变被测模型输入？|刀|
|---|---|---|
|价值分规则、档位红线|否|replay|
|判卷 rubric 修缮（确定性判卷器）|否|evaluation replay|
|判卷 rubric 修缮（LLM 判卷器）|否\*|experiment（重判有随机性）|
|画像注入选材|是|experiment|
|意图 few\-shot|是|experiment|
|话术 prompt|是|experiment|
|remedy 文案|是|experiment|
|记忆防注入规则|是|experiment|
|B 线文案|是|experiment|

判卷器输入没变，但输出随机，重判不是零噪声；见 D\-T7。

### 3\.4 预写验收与判定

```java
public record PreRegistration(
    String roundId,
    String coordinateId,
    Direction expectedDirection,
    MeasurementMethod method,
    Optional<ReplayExpectation> replayExpectation,
    Optional<StatisticalTarget> statisticalTarget,
    int seedsPerArm,
    boolean suspectArm,
    boolean bundledChange,
    List<String> evidenceCaseIds,
    String hypothesis,
    ChangeFace change,
    String registeredBy,
    Instant registeredAt
) {
    // 不变式：REPLAY_* → expectation 有、statisticalTarget 无；
    // EXPERIMENT → 反过来，且 statisticalTarget.noiseFloorRef 非空、seedsPerArm >= 5。
}

public record ReplayExpectation(
    List<String> mustChangeCaseIds,    // 必需变化（失败集）
    List<String> mustNotChangeCaseIds, // 不许波及（对照集）
    Set<String> forbiddenChanges      // 禁止出现的 diff 类型
) {}

public record StatisticalTarget(
    double minGap,
    double alpha,
    double power,
    int caseCountPerArm,
    String noiseFloorRef
) {}
```

`Measurement` 是 `ReplayResult | ExperimentResult` 的密封接口；判定是纯函数：`DecisionEngine.decide(PreRegistration, Measurement) → Decision`。

```java
public enum Verdict { IMPROVED, WORSENED, NO_SIGNAL }

public record Decision(
    Verdict verdict,
    boolean provisional, // 仅嫌疑坐标的 IMPROVED 且无对表证据
    double observed,
    double boundary,
    String rationale
) {}
```

- `NO_SIGNAL` 是一等结果：回滚改动、换假设，不记“更差”，不进回归库。

- `WORSENED`：回滚、归档为证据，永不改金标准。

- `provisional=true`：不得入库、不得计入停轮资格；须补 `ProxyEvidence(correlation, sampleSize, window, source)` 转正。

### 3\.5 回归库

|项|合同|
|---|---|
|收什么|`RegressionEntry(entryId, taskSpec, beforeTraceRef, expectedTraceRef, verdictRef, versionPins, status)`|
|什么时候收|仅 `IMPROVED` 且 `provisional=false`，版本钉齐全，改后期望 trace 已重录|
|期望 trace 从哪来|改前/验收后重录的 trace；改前 trace 只作失败证据（D\-T6）|
|版本钉|`promptDigest` / `toolSchemaDigest` / `rubricId+Version` / `judgeId+Version` / `modelId`|
|可比性|版本钉不匹配 → `STALE`（跳过，不判红）；不得静默当作通过|
|退役|`RETIRED` 必须带理由与溯源；只增不改|
|独占|回归库归组件；跨组件共用的任务显式复制/引用，不隐式共享|

### 3\.6 护栏与停止

|信号|判定输入|默认阈值（业务可改）|人做什么|
|---|---|---|---|
|过拟合|调优分数 vs 留出集多轮趋势|调优集连续 3 轮涨、留出集平/跌|封存留出集、补生产失败新题|
|代理漂移（Goodhart）|嫌疑坐标与下一环相关性|默认无阈值，业务必填；低于阈值即报|换指标或换代理链|
|发散|连续轮 `min` 变化 / 震荡|连续 3 轮提升 `< min_gap`|停轮，复盘敏感面|

护栏不是自动回滚器：`INCIDENT` 红线可联动配置回滚（业务发布系统执行），但调优组件只发信号与证据包。

停止判据：框架计算 `StopEligibility(eligible, reasons, since)`。
资格三条件：全部目标坐标 A 分布稳定 \+ 相邻两轮 min 提升 `<` 各坐标自己的 `min_gap` → `CONVERGED_ELIGIBLE`；人确认后写 `stop(reason, by, at)`。框架不说“停止”，只有资格。
不发散也不达标（长期 `NO_SIGNAL`）触发 `DIVERGING` 复核，不自动停。

### 3\.7 触发与归属

```java
public record RoundTrigger(TriggerType type, Map<String, String> evidence,
    String owner, Instant openedAt) {}

public enum TriggerType { ROUTINE, INCIDENT, REGRESSION }
```

|类型|证据形状|设施校验|默认责任人|时限|
|---|---|---|---|---|
|`ROUTINE`|坐标 id \+ 低于目标起始日 \+ 持续天数 ≥ 3|调优值班工程师|每周例会||
|`INCIDENT`|约束坐标 id \+ 红线 \+ 观测时点|当日值班工程师|当日||
|`REGRESSION`|回归库条目 id \+ CI 运行 id \+ 变红时点|提交者|当日||

框架只校验证据形状并记录归属，不替人排期、不抓生产数据。

### 3\.8 分数锚

```java
public record ScoreAnchor(
    String runId,
    List<String> judgmentIds,
    long fromSeq,
    long toSeq,
    String rubricId,
    String rubricVersion,
    String scorerId,
    String scorerVersion
) {}
```

- 判定档案引用 `ScoreAnchor`，不复制分数正文；读数仍以评估档案为准。

- `fromSeq/toSeq` 指向账本区间；`Score.anchorSeq` / `evidenceSeq` 是现成基础。

- 账本被清理/轮转时，锚标记 `DANGLING`（可审计，不静默），并用 `RunReport` 与档案补齐范围。

## \#4 端口与 SPI

|端口|合同要点|默认实现|谁实现|
|---|---|---|---|
|`Scoreboard` / `ScoreSource`|从评估档案读分数并按坐标聚合|`ArchiveScoreboard`（读 `EvaluationArchive`）|业务可换数据源|
|`LeverCatalog`|杠杆 id → 说明/所属组件/默认 seam 侧|内存目录|业务可扩展|
|`SeamTable`|杠杆 → 是否上游 \+ 归类理由|内表 \+ 业务覆盖|业务可扩|
|`RoundJournal`|轮次状态 append\-only|`FileRoundJournal`（JSONL）|业务可换存储|
|`ReplayRunner`|执行一次 turn/evaluation replay，返回 diff|`DefaultTurnReplayRunner` / `EvaluationReplayRunner`|设施；业务可替换但须过 TCK|
|`ExperimentSubject`|`run(arm, seed, caseSet, budget)` → `RunOutcome`|无（业务必须提供）|业务|
|`DecisionEngine`|预写 \+ 测量 → 判定|`DefaultDecisionEngine`|业务必须|
|`RegressionLibrary`|金标准增删/门禁|`FileRegressionLibrary`|设施可换存储|
|`GuardrailEvaluator`|轮次历史 \+ 外部信号 → 护栏发现|`DefaultGuardrailEvaluator`|设施；阈值业务|
|`Clock`|冻结时钟/重放时钟|`Clock.systemUTC()`|业务在 replay 时必须注入冻结时钟|

SPI 纪律：设施端口全部返回不可变记录；业务实现不得抛“静默默认值”；失败用 `TuningException` 子类显式表达；TCK 覆盖 `DecisionEngine` / `SeamTable` / `ReplayRunner` 三个可替换点（§5\.1）。

## \#5 机制设计

### 5\.1 单变量强制与捆绑例外

- `ChangeFace.leverIds` 默认只允许一个杠杆。多于一个必须 `bundleReason` 非空且人签；记录构造时就拒绝“无理由多杠杆”，不拿下游检查。

- 原子捆绑（如 prompt 与其模板常量必须同版发布）可接受，但轮次标记 `bundledChange=true`；判定照样写 `seam` 与归因；该杠杆有效性的证据：若该坐标同时是嫌疑坐标，仍按 §5\.5 记 `provisional`。护栏把捆绑轮次计入拟合观察。

- 为什么不一刀切拒绝：真实发布单元有时就是原子的；一刀切会把回退逼到“拆开发布”，反而制造中间态事故。代价：归因力下降。所以用档案标记而不是假装没有。

### 5\.2 seam 门禁（fail\-closed）

1. 人提交 `ChangeFace`，设施查 `SeamTable`；未知杠杆 → 上游。

2. 上游请求 replay → `SEAM_VIOLATION`；轮次从 `CHANGE_DECLARED` 直接进 `INVALIDATED`（终态），不允许“先跑跑看”。

3. 下游 \+ replay → 允许进入 `MEASURING`；若重放指纹未命中 → `INVALIDATED(REPLAY_MISS)`。`ChangeFace` 已预写不可变，校正落在 `SeamTable`（该杠杆改判上游）与下一轮：下一轮只能走 experiment。

4. 门禁结果写进 `RoundJournal`，CR/报告可引用。

### 5\.3 replay：两类、fail\-closed、确定性

#### A\. turn replay（模型调用重放）

```java
public record RecordedExchange(
    RequestFingerprint fingerprint,
    List<ModelChunk> chunks, // 保留流式形状，按序回放
    AdapterDescriptor descriptor,
    Instant recordedAt
) {}

public record RequestFingerprint(String canonicalDigest) {}
```

- `RecordingModelAdapter` 装饰真实 `ModelAdapter`：录制强制串行（同一时刻一个写者），保存请求指纹 → 响应块序列；花真实配额。

- `ReplayModelAdapter` 实现同一 `ModelAdapter`：不读密钥、免费、可并行；按指纹查表；未命中抛 `ReplayMissException`（轮次记 `INVALIDATED(REPLAY_MISS)`），绝不调用真实模型、绝不返回随机。

- 指纹规范化：`systemPrompt`（换行归一）、`messages`（role/content/tool\-call 结构）、`tools`（name/description/schema）、`maxOutputTokens`、`cacheBoundaryIndex`；易变内容原样保留，由 `Clock` 固定 id 消除。

- 录制前预检：`ReplayPreflight` 用冻结时钟把同一 case 跑两遍，指纹必须相同；不同则拒绝录制并报“输入含易变值”（Q\-L1）。

- `golden diff`：比对两份账本用 `LedgerEvent`；已用 `LinkedHashMap`，天然可比。默认归一化只去掉 `eventId` / `timestamp` / `sessionId` / `taskId`；业务若要忽略字段，必须登记 `VolatileKeys` 并版本化——每云一个字段都是声明过的盲区，不允许静默归一。

- 结果：`ReplayDiff{status, firstDivergenceSeq, changedFields, eventsCompared}`；`MATCH` / `DIVERGED` / `INVALIDATED`。

#### B\. evaluation replay（尺子重判）

适用：rubric 修锚、CodeJudge 断言修正、评分口径修正 → **不改变被测模型输入**。
前提：`JudgeDescriptor.deterministic() == true`；LLM 判卷器（`deterministic=false`）→ `JUDGE_NONDETERMINISTIC`，改用 experiment。
做法：用同一冻结用例集与同一版本事件，换新 rubric 重跑 `EvaluationRunner`，比对分数/判决（不是账本）；`runId` 必须换新（评估合同：同一 `runId` 重跑复用档案）。
预写期望用 `ReplayExpectation`：`mustChangeCaseIds` / `mustNotChangeCaseIds` / `forbiddenChanges`；通过 ≈ 必需变化发生且禁止变化未发生。
边界：evaluation replay 只能证明“尺子变了、读数按预期变”，不能证明生产效果；生产效果仍要 experiment。

### 5\.4 experiment：噪声先测、预写后跑

执行顺序（不可反）：

1. **噪声地板**：同一配置、同一用例集重复跑，按读数口径取证 `NoiseFloor(coordinateId, repeats, min, max, spread, basis, sourceRunIds, measuredAt)`。

    - 连续读数：`basis=OBSERVED_RANGE`；`K >= 10` 次，记录实测极值 `min/max` 与极差 `spread = max - min`；噪声幅度 = 极差。

    - 二值读数（每用例 0/1）：`basis=BINOMIAL_INTERVAL`；`K >= 30` 个已测样本，记录 Wilson 95% 区间上下界 `(min/max)` 与区间宽 `(spread)`；噪声幅度 = 区间半宽。二值坐标的 0/1 极差恒为 1，当极差噪声门槛永远过不了；全通过/全不通过也不等于零噪声。

    - 跳过不是读数：其链判题可能因证据缺失/主体缺失 `SKIPPED`（如模型没调用工具、没有 `render`）。地板只累计已测样本，跳过的样本按原因记录；手动设地板上限 `2K` 与跳过率上限 20%——超过上限说明它是系统性缺失，测量无效，不拿补齐后的样本硬地板。

    - “没测到”已是系统性缺失，测量无效，不拿补齐后的样本硬地板。

2. **min\_gap**：`min_gap > noiseMagnitude`（连续=极差；二值=Wilson 半宽）；预写的 `StatisticalTarget.noiseFloorRef` 指向该实测记录，设施校验坐标一致、口径地板、`min_gap` 门槛，否则拒绝跑。

3. **定规模**：比例性用 `PowerCheck.Spec(baseline, minDetectableEffect, alpha, power, requiredNPermArm())` 反推每臂用例数；均值/序数无闭式公式，报告自助法 CI，不假装有效保功效。

4. **跑实验**：`ExperimentPlan(coordinate, caseSet, arms, seedsPerArm=5, minGap, alpha, budget)`；种子显式，设施绝不自己发明种子；每等种子一次 `ExperimentSubject.run()`，运行仍伪随机、不判失败。

5. **判定**：`observed = mean(candidate) - mean(baseline)`；方向感知：`HIGHER_IS_BETTER` 时 `observed > minGap → IMPROVED`、`observed < -minGap → WORSENED`，否则 `NO_SIGNAL`；`LOWER_IS_BETTER` 反向。

6. **分布**：`N >= 5` 个有读数的用例才分布；每个用例的均值分母是该用例实际被测量的种子数（跳过不折 0），全部种子都跳过的用例不进分布但计入 `skippedCounts`；报均值、标准差、min/max、分布与汇总。

7. **预算**：复用 `RunBudget` 口径；耗尽记 `SKIPPED(BUDGET_EXHAUSTED)`，不折 0、不判负。运行级预期跳过（整次没跑）与用例级跳过（跑了但没测到）是两种语义：前者报告欠功效、无汇总，后者计入分布。

8. **样本量口径**：`StatisticalTarget.caseCountPerArm` 是**用例数**（`PowerCheck.requiredNPermArm()` 的输出口径）；`seedsPerArm` 是对同一用例集的重复测量数，用于估计运行间方差。功效按用例级均值估计；同一个用例的种子间相关会虚增功效。

9. **三个不许**：不许在噪声内编造改动；不许把“测不出”写成“更差”；不许先看结果再定门槛。

### 5\.5 嫌疑指标条款（代码化）

|状态|条件|后果|
|---|---|---|
|嫌疑生效|`Coordinate.suspect=true`|每次验收必须附“该坐标与代理链下一环的相关性现状”|
|临时改善|`IMPROVED` 且无 `ProxyEvidence`|`provisional=true`；不得入库、不计停轮资格|
|转正|附 `ProxyEvidence(correlation >= 阈值, n, window, source)`|`provisional=false`，可入库|
|回滚|`WORSENED`|无论嫌疑与否都不入库；回滚|

对表通过的临时胜利不是最终裁定：嫌疑坐标的改善只算“快赢了”，等对表通过后才进回归库。

### 5\.6 回归库准入与退役

- **准入**：`IMPROVED` ∧ `provisional=false` ∧ 版本钉齐全 ∧ 改后期望 trace 已重录。

- **拒绝**：`WORSENED` / `NO_SIGNAL` / `provisional` / 版本钉缺失 / 重录失败。

- **门禁**：CI 回归轮用 `ReplayRunner` 跑金标准；`DIVERGED` → `REGRESSION` 触发；`STALE` → 跳过并报告，不判红；`INVALIDATED` → 红，并查输入易变值。

- **退役**：`retire(entryId, reason, by, at)`；条目只改状态，不删历史。

- **增长治理（RSI 反熵）**：回归库必须支持退役，否则只会膨胀成不可维护的考古层；退役节奏由业务定（Q\-L5）。

### 5\.7 护栏三信号

|信号|计算|输出|干预|
|---|---|---|---|
|过拟合|调优集分数 vs 留出集多轮趋势|`OVERFIT_SUSPECTED`|封存留出集、补生产失败新题|
|代理漂移（Goodhart）|嫌疑坐标与下一环相关性|`PROXY_DRIFT`|换指标或换代理链|
|发散|连续轮 `min` 变化 / 震荡|`DIVERGING`|停轮、复盘敏感面|

护栏不是自动回滚器；`INCIDENT` 红线可联动配置回滚（业务发布系统执行），但调优组件只发信号与证据包。

### 5\.8 停止判据

框架计算 `StopEligibility(eligible, reasons, since)`。
资格三条件：全部目标坐标 A 分布稳定 ∧ 相邻两轮 min 提升 `<` 各坐标自己的 `min_gap` → `CONVERGED_ELIGIBLE`；人确认后写 `stop(reason, by, at)`。框架不说“停止”，只有资格。
不发散也不达标（长期 `NO_SIGNAL`）触发 `DIVERGING` 复核，不自动停。

### 5\.9 并发与租约

- 一个组件同时只允许一个活跃轮：`RoundLease(roundId, owner, expiresAt)`；租约过期 → `LEASE_LOST`，旧轮只读。

- `record` 串行（真实配额）；replay 可并行（无外部调用）；experiment 的并行度由 `ExperimentSubject` 自组；设施只保证种子与预写默认。

- `RoundJournal` 单写者 append；多进程场景由文件锁/业务存储实现，本期默认单进程。

## \#6 账本与档案

### 6\.1 零新事件、零 schema 变更

|项|裁决|
|---|---|
|新 `DomainEvent`|❌ 不加|
|`schemaVersion`|不动（当前 v8）|
|`PayloadKeys`|不动|
|写 `Ledger` / `LedgerStore`|❌ 禁止（arch test 执法）|
|轮次记录位置|`RoundJournal`（独立 append\-only，schema `tianshu.tuning.round/v1`）|

理由：调优轮次不是领域事实，写进账本会污染领域重放（评估 replay 与账本重放都依赖“账本只记事实”），并且每加一类管理事件就多一次 schema 迁移。代价：轮次档案不在账本里。

### 6\.2 轮次档案（RoundJournal）

每条 JSONL：`{"schemaVersion, roundId, seq, type, at, payload"}`；类型：`round/opened`、`round/preregistered`、`round/measured`、`round/decided`、`round/closed`、`invalidated`、`round/aborted`、`lease/acquired`、`lease/lost`。只追加、不改写；`PreRegistration` 在 `round/preregistered` 落盘后不可变，改标准→开新轮。

### 6\.3 分数锚

`ScoreAnchor` 记录 `runId + judgmentIds + 账本 seq 区间 + 版本四元组`；判定引用锚，分数正文留在评估档案。账本轮转导致区间不可达 → `DANGLING` 标记（不静默）。

### 6\.4 与评估档案的关系

|评估档案|调优档案|
|---|---|
|判卷事实、分数、三态、校准报告、抽查|轮次、预写、判定、改动面、回归库|
|append\-only，幂等键 `judgmentId`|append\-only，幂等键 `round+seq`|
|只读消费|只读评估|

不反向写：调优不 append 评估档案；重判定走新的 `runId`，由评估设施自己归档。

## \#7 消费样本与验收

### 7\.1 三个消费样本

|样本|改动面|刀|证明什么|
|---|---|---|---|
|S1|下游 replay|`MACHINE` rubric 的 `numberTraceable` 抽取锚修正（CodeJudge 确定性）||
|S2|retention 上游 experiment|remedy 文案 / 注入选材|模型输入改变 → replay 被拒；多种子分布；噪声内不造|
|S3|CI 回归|已入库金标准|turn replay → 金标准红 → `REGRESSION` 触发 → 定位到提交者|

### 7\.2 验收门（A0–A4）

|门|断言|证据等级|
|---|---|---|
|A0|合同与结构|包/边/身份门禁全绿；spi 编译；无 core 变更；CI|
|A1|seam fail\-closed|上游改动请求 replay → `SEAM_VIOLATION`；未知杠杆默认上游|
|A2|replay 失效|指纹命中中的 `INVALIDATED(REPLAY_MISS)`；**不是**`NO_SIGNAL`；且不调用真实模型|
|A3|统计纪律|无噪声地板拒绝预写；`|observed| < minGap → NO_SIGNAL`；嫌疑改善 → `provisional`|
|A4|端到端|S1/S2/S3 各跑通一次；真 pilot 装配|

### 7\.3 红先绿后清单

1. `upstreamChangeCannotUseReplay`：先让门禁缺失时测试绿（错误通过），补门禁后红，再实现转绿。

2. `replayMissIsInvalidatedNotSignal`：先实现“空 diff=无信号”版本并让它通过，再用新测试钉死 `INVALIDATED`。

3. `preregistrationIsImmutable`：测量后尝试改门槛必须失败。

4. `noiseFloorMustPrecedeMinGap`：先看结果后补噪声必须被拒。

5. `provisionalImprovementDoesNotEnterRegressionLibrary`。

6. `stopRequiresHumanSignature`：`CONVERGED_ELIGIBLE` 不等于已停止。

### 7\.4 证据等级（诚实账）

|等级|能证明|不能证明|
|---|---|---|
|CI 剧本模型|程序正确：门禁、状态机、统计公式、档案、diff|真实模型噪声、真实业务收益|
|真 pilot E2E|生产装配的账本能进循环、判定能落档|统计显著性的外部有效性|
|真网关 experiment（手动）|真实噪声地板与种子分布|生产长期效果|
|生产表（业务）|代理链有效|框架不提供，不能冒充|

二级地板的口径教训（D81）：T7 真网关首跑用 10 次二值读数的极差记为 0，种子分布却出现 `0.4/0/0/0/0` 的跨次方差——极差在二值坐标上要么是 0（全同）要么是 1（有异），既测不出真实过零噪声的假象。现行口径改为 Wilson 95% 区间半宽、二值至少 30 次重复；极差口径只用于连续读数。

用例跳过不是 0（D82）：T7 换 30 次 Wilson 口径后首跑在 `t7-floor-4` 上判卷 `SKIPPED(EVIDENCE_MISSING)`——那一栏模型没调工具，rubric 的 `numberTraceable` 要求跳过就换一文档口径与设施表达不一致。修法：跳过成为一等事实，`RunOutcome` / `SeedRun` 增 `skippedCaseIds`；`ArmDistribution` 的用例均值分母是该用例实际被测量的种子数，只进 `skippedCounts`；runner 校验 `universe` 已测 `v` 跳过 = 等于计划用例集（跳过也不能改用例空间），只有 case\-3 的 1/5 种子通过；两次地板都全等，但种子分布 `caseMeans=[0,0,2,0,2]`，`mean=0.04`、`stdDev=0.0894`。与 D81 前那次 10 次极差口径的 `0.4/0/0/0/0` 相比，只有 case\-3 的 1/5 种子通过；两次地板都全等，但本版已能区分“可补齐”（证据/主体缺失）与“配置错误”（采样/预算/限流等），不解释模型为何不调工具；20% 是手动的测量有效性策略，不是统计定理。

D82 后真网关复测（2026\-11\-08，Qen3\-235B\-A228）：55 运行 / 235 次真实模型请求 / 0 跳过。本次模型每轮都调用了工具，跳过路径没被触发；地板 30 次全测出读数（Wilson `[0, 0.113]` 的半宽——地板样本全同不等于“零噪声”）。这正是 D81 换 Wilson 口径的原因。跳过路径的验证来自更早的 `t7-floor-4` 实验与三条剧本测试，不依赖这次重跑的跳过。

第一版边界：循环只吃 MACHINE 四维；JUDGE 维度未校准前不参与判定。风险是偏向浅层合规优化——用护栏、停止判据、嫌疑指标条款与显式目标函数噪声声明来对冲；JUDGE 接入只换目标函数，不改循环。

### 7\.5 一条完整循环的验收剧本（示意，数值来自 07 号）

采纳率坐标 0\.42 → 分解分数选 `min` → 人出假设 → remedy 文案改动（上游）→ 门禁判 experiment → 噪声实测 `spread=4pp` → 预写 `min_gap=6pp`、5 种子、50 用例/臂 → 观测 `+9pp > 6pp` → 对表（当日挽留相关性）通过 → 转正 → 改后 trace 重录入回归库 → 记分板刷新 → 下一轮。八步里人只出两次：出假设、签判定/停轮。

# 组件 TRD: 调优循环（Tuning Loop）

## #7 消费样本与验收

## #8 深钻证据与取舍

### 8.1 挽留 07 号 TRD: 四病灶 → 四机制

| 病灶 | 机制 | 本组件的落点 |
| --- | --- | --- |
| 信号与噪声不分 | `min_gap` + 多种子分布 | `StatisticalTarget` + `NoiseFloor` + 三值判定 |
| 多变量不可归因 | 单变量纪律 | `ChangeFace` 单杠杆 + bundle 标记 |
| 失败不可定位 | replay/golden diff | `ReplayRunner` + `ReplayDiff` |
| 改进不可保 | 回归库 | `RegressionLibrary` + CI 门禁 |

### 8.2 书 13.0b.5 的六回合教训（机制已吸收）

1. **坐标会回来**：优化 A 可能让 B 变差—记分板每轮重算，min 不是一次性的。
2. **噪声内不追**：`|差| < min_gap` 时停手，不换假设硬追。
3. **`min()` 非全部贪心**：允许成本/收益覆写，但覆写要留证。
4. **嫌疑指标带对表条款**：快环指标不能单独定案。
5. **回放是零噪声有限差分**：下游改动的理想刀；上游改动不可用。
6. **收敛要三种子分布稳定**：单次跑赢不算赢。

### 8.3 11.0b 重放三时态

账本重放的“过去/现在/未来”三时态说明：重放不是重新执行副作用，而是**用记录的事实重建状态**。turn replay 同理：回放的是模型响应，不是“再问一次模型”。这决定了 replay 的前提是重放，不是新实验。

### 8.4 14.3.6 RSI: 调优循环是 L3 外锚

- 结构层 L1 内容 / L2 规则 / L3 代码 / L4 权重；调优循环属于 **L3 的改进算子具体化**：它降低的是“做改进这件事的成本”（replay 免费、预写便宜、回归自动），符合复利判据。
- 三病（测量环缺失/自我确证/Goodhart）分别由：评估校准、预写+盲测、嫌疑指标条款对冲。
- **外锚**：代理链对表（采纳→当日挽留→d30 留存→有效挽留保期）是循环的外部参照；没有外锚的自我改进就是自我确证。

### 8.5 天枢源码事实（消费面）

| 事实 | 文件 | 用途 |
| --- | --- | --- |
| `Score.anchorSeq/evidenceSeq` | `evaluation/Score.java` | 分数锚现成基础 |
| `JudgmentRecord` 三态 + 版本四元组一致性 | `evaluation/archive/JudgmentRecord.java` | 记分板可比较性校验 |
| `EvaluationArchive` append-only + 幂等冲突显式 | `evaluation/archive/EvaluationArchive.java` | 复用档案，不另起分数库 |
| `RunReport.underpowered` | `evaluation/run/RunReport.java` | 实验规模不足只告警 |
| `PowerCheck.Spec.requiredNPerArm()` | `evaluation/sampling/PowerCheck.java` | 比例坐标样本量反推 |
| `JudgeDescriptor.deterministic` | `evaluation/judge/JudgeDescriptor.java` | evaluation replay 的准入条件 |
| `ModelAdapter.stream(...)` + `StreamHandler` | `model/ModelAdapter.java` | 录制/重放适配器可实现 |
| `ModelRequest(systemPrompt, messages, tools, maxOutputTokens, cacheBoundaryIndex)` | `model/ModelRequest.java` | 请求指纹字段全集 |
| `LedgerEvent` 保存 `LinkedHashMap` | `ledger/LedgerEvent.java` | golden diff 确定性 |
| 主码零调优、零 replay 适配器 | `grep` | 从零起的组件，不背历史包袱 |

### 8.6 机制卡五问（调优循环）

| 问 | 答 |
| --- | --- |
| **源码** | 07 号 TRD + 评估档案 + 账本/模型合同 |
| **意图** | 把参数资产变更从“拍脑袋/全量上线”变成可审计、可回滚、可复利的受控循环 |
| **收益** | 下游改动零噪声验证；上游改动有统计护栏；改坏被拦；改进沉淀为回归 |
| **不足** | 只保证程序不保证内容；第一版只吃 MACHINE；跨组件改动归因弱；回归库会膨胀 |
| **启示** | 调优不是“自动优化”，是**变更管理系统**；设施的价值在于让坏决策更早、更便宜地暴露 |

---

## #9 设计裁决（D-T 系列，评审后入总纲决策表）

| 编号 | 裁决 | 理由 | 代价 |
| --- | --- | --- | --- |
| D-T1 | 组件放 `tianshu-selection`，包根 `io.tianshu.tuning`，八子包按阶段族 | 评估同款先例；模块是构建容器，包根是身份 | 与评估同模块，依赖边需门禁 |
| D-T2 | 设施/内容/人三层裁剪 | 框架不能替业务选指标 | 接入方必须供给内容 |
| D-T3 | seam 门禁 fail-closed；未知杠杆默认上游 | 上游误用 replay 是最危险假阴性 | 保守归类会多花实验预算 |
| D-T4 | 预写先落盘、判定只读预写；改标准=新轮 | 防事后挪门槛 | 流程多一步 |
| D-T5 | `Verdict` 三值；`NO_SIGNAL ≠ WORSENED` | 噪声内测不出不能当变坏 | 统计素养要求 |
| D-T6 | 回归库收“任务+改前失败证据+改后重录期望值” | 改前 trace 当期望会让 CI 永红 | 验收后要再录一次 |
| D-T7 | 两类 replay；evaluation replay 仅限确定性判卷器 | LLM 判卷有随机性，重判不是零噪声 | JUDGE 维度只能走 experiment |
| D-T8 | 账本零新事件；轮次进独立 RoundJournal | 管理证据不是领域事实 | 审计要跨两份存储 |
| D-T9 | 设施可退出 | 不接调优不影响任何现有设施 | 无 |
| D-T10 | 框架不执行改动 | 改动需业务代码/配置系统 | 接入方要自己动手 |
| D-T11 | `min_gap` 必须引用实测噪声；顺序机械强制 | “先看结果再定门槛”是最常见作弊 | 每坐标先花噪声预算（连续 ≥10 次；二值 ≥30 次） |
| D-T12 | 触发三型 + 证据形状校验 + 责任人 | 事故轮与常规轮不能同速问责 | 证据要结构化 |
| D-T13 | 停止资格可计算，停轮人签 | 与评估激活门同构 | 人必须到场 |
| D-T14 | 嫌疑指标代码化（provisional + ProxyEvidence） | Goodhart 需要类型而非提醒 | 对表数据必须提供 |
| D-T15 | 重放适配器归本组件，不进 core/integrations | 只依赖 `io.tianshu.model`；core 不背重放 | 适配器生命周期归调优 |
| D-T16 | 复用 `PowerCheck`/`Ids`/`VersionFirewall` | 同一公式只应有一般本 | 调优将依赖评估公共合同 |
| D-T17 | 聚合默认：BOOLEAN→比例，NUMERIC/ORDINAL→均值；跳过/失败不计分母 | 与评估校准口径一致 | CATEGORICAL 须业务映射 |
| D-T18 | 每组件同时只一个活跃轮，租约保护 | 并发轮次会争用同一金标准与记分板 | 多团队需排队 |

---

## #10 开放问题（Q-L 系列；勿与遥测 Q-T 混淆）

| 编号 | 问题 | 当前倾向 | 触发条件 |
| --- | --- | --- | --- |
| Q-L1 | 输入含墙钟/随机 id 时如何保证指纹稳定 | 冻结 `Clock` + `ReplayPreflight` 双跑指纹比对；不稳定拒绝录制 | 首个真实 replay 接入 |
| Q-L2 | 原子多杠杆捆绑的归因 | 允许但标记 `bundledChange`，护栏加权观察 | 首次 bundle 改动 |
| Q-L3 | 均值/序数坐标的功效保证 | 无闭式公式；自助法 CI，不承诺 power；比例坐标用 `PowerCheck` | 首次非布尔坐标实验 |
| Q-L4 | 留档集的保管与泄露防护 | 框架只封印 id；内容与访问控制归业务 | 首个留档集接入 |
| Q-L5 | 回归库膨胀与退役节奏 | 支持 `RETIRED` + 溯源；节奏业务定 | 条目超过 100 或 CI 超时 |
| Q-L6 | 跨组件改动的轮次归属 | 一轮只服务一个记分板；跨组件改动由业务协调并指定 owner | 首次跨组件改动 |
| Q-L7 | 判卷器/模型升级导致金标准 `STALE` | 标记 `STALE` 不判红；重录成本由升级方承担 | 首次模型升级 |
| Q-L8 | 供应商模型漂移的外部有效性 | 代理链对表 + 定期重测噪声地板；框架不声称因果 | 首次发现基线漂移 |

---

## #11 明确不做

1. LLM 自动提议改动/自动写代码（RSI L1/L2 内容层，2.0 再议）。
2. 自动执行改动或自动上线/回滚生产（发布系统职责）。
3. 在线分流/AB 平台、实时流量实验。
4. 自动停轮（只计算资格）。
5. 新账本事件/schema 变更。
6. 判卷内容、rubric、锚定集设计（评估职责）。
7. 生产数据采集、代理链对表数据生产（业务职责）。
8. UI/看板/告警通道（遥测与集成职责）。
9. 因果推断与计量经济学建模（只做单变量受控实验，外部有效性显式声明）。
10. 跨组件编排（一个轮次只服务一个组件记分板）。

---

## #12 测试合同（施工切片 T0–T7）

| 切片 | 内容 | 测试数（预估） | 关键性质 |
| --- | --- | --- | --- |
| **T0** | 根合同 + 八步状态机 + 单变量/预写不变式 | 15 | 非法状态跳转拒绝；预写不可变；改标准=新轮 |
| **T1** | seam 表与门禁 | 10 | 上游 replay 必红；未知杠杆默认上游；门禁不对称性 |
| **T2** | replay（record/replay 适配器 + 指纹 + 归一化 + 两类 replay） | 14 | 未命中=INVALIDATED；不调用真实模型；流式形状保真；确定性判卷器准入 |
| **T3** | experiment 统计与判定 | 14 | 无噪声拒绝；`NO_SIGNAL ≠ WORSENED`；方向感知；种子显式；预算跳过不折 0 |
| **T4** | 回归库准入/门禁/退役 | 10 | 只有 IMPROVED 非 provisional 入库；`STALE` 不判红；只增不改 |
| **T5** | 护栏与停止资格 | 10 | 三信号；`CONVERGED_ELIGIBLE` 需人签；不发散也不达标不停 |
| **T6** | pilot E2E（S1/S2/S3） | 6 | 真 Runtime + 真账本 + 剧本模型；档案可审计 |
| **T7** | 真网关动手件（不进 CI） | 1 | 真实噪声地板与种子分布；无凭据 SKIP |
| **合计** |  | **约 80** | 预估数，施工账以实测为准 |

**先验红**：T1/T2/T3 各至少一条“错误实现能过”的反例测试，先绿（暴露缺口）→ 加合同测试红 → 修实现绿。**禁**：测试里自引用期望值（D65 教训）；固定种子必须显式；时间全部注入。

---

## #13 施工账（待填）

| 切片 | 状态 | 测试数 | 全反应堆 | 备注 |
| --- | --- | --- | --- | --- |
| T0 | 已交付 | 32 | 1184 绿 | 根合同四件 + 八步状态机 + 九包骨架 + 架构门禁（依赖矩阵/根包零下行/评估不得反向依赖）；红门：`TuningRound` 私有字段缺 Javadoc 被 RepoCon 拦下，补注释后转绿 |
| T1 | 已交付 | 14 | 1198 绿 | 内置表收载 §3.3 十杠杆 + 业务内存表；门禁保守归类（声明/登记/未知三者取或）；上游 replay 硬失败并置 `INVALIDATED(SEAM_VIOLATION)`；变异明“后”5 条测试转红 |
| T2 | 已交付 | 28 | 1226 绿 | 请求指纹（换行归一，工具 schema/输出槽入摘要）+ 录制/重放适配器（流式块保真、失败不落录制件、命中不抛 `ReplayMissException`）+ 录制前预检归一化（默认只去 `eventId`/`timestamp`，易变 payload 键须显式登记）+ turn replay（会话/任务钉住、事件数与 `payload.<key>`/`metadata.<key>` 键级定位）+ evaluation re…（图片在此截断，后续内容未拍到） |

> 说明：以上内容按上传的四张图片顺序提取；#7 正文、#13 中 T3–T7 等切片未在图片中出现，T2 备注末尾被图片边界截断，未作补写。

> （注：部分内容由豆包 AI 生成）