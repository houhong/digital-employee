# 组件 TRD：记忆选择（tianshu-selection / 记忆设施六件）

> 版本：0.1（2026-11）
> 里程碑：M3-C（D42，2026-11-04 施工关闭；M3 按 D39 收定义已验收）
> 上游：总 TRD §2.2 上游域 / §5 组件索引；`../TRD.md`、`context.md`（装配/预算/压缩与记忆的装配衔接）、`15.1b` 分账 `15.1b framework design contract.md`、`defense.md`（防御）§15（D37 pilot 缺口）、`ledger.md`（账本边界）。
> 实证来源：`../15.1b framework design contract.md`、`defense.md`、§15（D37 pilot 缺口）、`ledger.md`（事实源边界）、`1b_memory_framework.md`（记忆五阶段骨架）、§6.3 上下文组装、§6.4b1、§6.4b1 cc memory deep.md、§6.4b2、`6_memory/6.4b2 codex-memory-deep.md`（两家生产实现的记忆面）、§6.5c 召回阶段深入、`../06 memory/6.5c recall_deep.md`、`selection.memory`（21 文）、`pilot-retention` 真实装配（12 条 D38 断言）。
> 本源码：`io.tianshu.memory`（36 文件）、`io.tianshu.selection.memory`（21 文件）。
> 深度目标：读本文可直接评审/替换/实现任一机制——知道每个接口为什么长这样、失败时发生什么、哪些责任被刻意留给业务、哪些证据还没有。
> 施工状态：M3-C 已关闭（D42，2026-11-04；D44/D45/D46 规范复审与结构整改，D47 注释门禁、D48 结构全合法；执行核心 350 / selection 106 / 网关 6 / pilot 72 = 534 全绿）；D38 真实业务装配已过（pilot-retention，真 `AgentRuntime` + 真账本）。诚实边界：来源级整块裁剪（Q-C9）、参数不从账本校准（Q-C10）、序列结果端口未接、评估不读记忆为 N/A+ 前向守卫、默认时间衰减是阈值退役而非连续降权（Q-C11）、并发整合/召回未做压力证明（Q-C8）、pilot 是装配样本不是挽留生产接入（JDK8/21）。
> 本文档与相邻文档的分工：机制合同、SPI、默认实现、设计裁决、测试证据以本文为准；`context.md` 只保留记忆设施与上下文装配的接缝（槽位/预算/裁剪/账本面），并回指本文；总 TRD §5 只保留组件索引与一句合同；`pilot-retention/README.md` 只保留业务装配说明与种子清单。

## 评审导航（十个必须能回答的问题）

| # | 评审问题 | 本文落点 |
|---|---|---|
| 1 | 为什么记忆要独立成组件，而不是塞进 `context` 或 `runtime`？ | §1、§3 |
| 2 | `core` / `selection` / 业务三层的边界到底在哪？ | §3、§8、§10 |
| 3 | 数据模型能否表达“经验有样本量、序列是事件、隔离要可放行、整合要不洗白污染”？ | §4、§5 |
| 4 | 写路径为什么是 `append-only + CAS`，而不是 `upsert`？ | §5.4、§11.2 |
| 5 | 六件机制各自的合同、失败语义和已知不足是什么？ | §7 |
| 6 | 默认召回凭什么排序？它是不是在冒充电语义召回？ | §8.5、§11.4 |
| 7 | 外部内容如何变成指令？残余风险有多大？ | §7.6、§13 |
| 8 | A1 两级判据与 D38 门到底证明了什么、没证明什么？ | §10、§12 |
| 9 | 预算不足时记忆为什么整块消失？这能接受吗？ | §9.4、§13 |
| 10 | 哪些没做、哪些是下一个里程碑，为什么现在不做？ | §13、§14 |

## 1. 门面（三段式）

**我提供什么：**

- **记忆值对象与读写信封：** `MemoryEntry`（身份/scope/类型/去重键/样本量/时间/来源/可信标记/状态/revision）、`MemoryScope`（不透明三元组）、`MemoryQuery` / `RecallRequest` / `ExtractionInput` / `ConsolidationInput` / `EvictionRequest`、`MemoryStats` / `MemoryAudit`。
- **七个 SPI：** `MemoryStore`、`MemoryEngine`、`Extractor`、`AdmissionPolicy`、`QuarantinePolicy`、`EvictionPolicy`、`MemoryScopeResolver`。整合与召回选择**不设 SPI**：单实现期它们是默认组合类（`ExactMatchConsolidator` / `TopKRecallSelector`），内部留包内函数缝（`Function` / `BiFunction`）供引擎注入；第二实现出现再抽接口（coding-standard §0A.2）。
- **六件机制的结构：** ①准入 ②五阶段引擎（召回与整合并列消费）③scope 围栏 ④四因淘汰 ⑤序列召回 ⑥提取防注入。
- **可直接用的默认组合类：** `InMemoryMemoryStore`、`DefaultMemoryEngine`、六件默认策略、四类淘汰策略+调度器、`StandardScope` / `SimpleScopeResolver`、`MemoryRenderer`。
- **两个上下文来源：** `MemoryGuideSource`（会话级指南，SESSION）与 `MemoryContextSource`（本轮召回，TURN）——把记忆接进既有 `ContextSource` 装配，不新增 runtime 钩子。

**我不做什么：**

- **不写账本、不读账本：** 记忆操作零账本事件；memory 包只 `import java.*`，`selection.memory` 不 `import ledger/runtime/tool/evaluation`。账本仍是事实的唯一真相。
- **不做业务内容：** 哪些经验值得记、scope 键怎么拼、准入谓词、隔离标记、淘汰信号、seed 数据，全部归业务。
- **不做存储后端/向量库/远程记忆服务：** M3-C 只有进程内 `MemoryStore`；远程实现归 selection 适配器或 integrations 的后续选型。
- **不做 LLM 提取器/LLM 选择器：** 只留 SPI 与确定性默认实现；不把“确定性排序”包装成“语义召回”。
- **不做隔离区 UI、人工否决入口、并发整合执行器：** 引擎给 `release` / `veto` 与默认策略，入口与调度归业务（Q-C8）。
- **不做运行时自动提取钩子：** 引擎是库，宿主在任务结束后调用 `ingest`；记忆不订阅 runtime 事件。
- **不为“可选记忆”牺牲任务可用性：** 召回失败 `fail-open`；但写入路径的准入失败仍 `fail-closed`（宁可不记）。

**何时读我：** 评审记忆设施技术方案（全文）；实现/替换某个 SPI（§6/§8）；排查“为什么某条经验没被注入/为什么被隔离/为什么整块消失”（§7/§9）；接业务记忆（§10/§11）；改淘汰或参数（§7.4/§8.8）；改注入安全策略（§7.6/§9）。

## 2. 组件身份与边界

`tianshu-selection` 是“选型面机制库”，不是“上下文组件的一部分”。M3-C 只在其中落地**记忆选择**这一族机制；工具治理、自治档位、模型路由等后续 selection 机制不在本文范围，也不得以记忆的接口形状反推它们。

记忆选择独立成组件的三条理由：

1. **变化速度不同：** 装配/预算/压缩是 turn 循环的固定骨架（季度级变化）；记忆的策略参数与业务判据是周级变化（15.1b 三连通谱系）。同包会让业务内容侵蚀 core。
2. **依赖方向不同：** 记忆核心只依赖 `java.*`，可以独立测试、独立替换存储；上下文装配依赖 runtime 的请求形态。把记忆塞进 context 会让“记忆不写账本/不读运行时”的防火墙失去可执行边界。
3. **验收对象不同：** 上下文组件验收“请求可见面与预算裁剪”；记忆组件验收“写入/隔离/召回/淘汰的语义 + 注入面”。两者共用 D38 样本，但断言不同。

## 3. 合同：分层分账与依赖方向

| 层 | 内容 | 落点 | 变化责任 |
|---|---|---|---|
| **机制层（core）** | 值对象、七个 SPI、状态机、失败语义的接口合同、类型化信号键、内部审计类型 | `tianshu-core/io.tianshu.memory`（7 包，36 文件） | 框架：季度级；零业务名词 |
| **默认组合层（selection）** | 内存存储、默认引擎、六件默认策略、参数袋、标准 scope、渲染器、两个 `ContextSource`、序列规划缝、`MemoryKeys` 退化键 | `tianshu-selection/io.tianshu.selection.memory`（6 包，21 文件） | 框架：默认值可被业务替换 |
| **业务内容层（pilot）** | scope 键、准入/隔离/淘汰策略、提取器、seed、组合根 | `tianshu-pilots/tianshu-pilot-retention` | 业务：周级；只登记改口不改 core |
| **装配层（core context）** | 槽位/标记/预算/缓存稳定级/整块裁剪 | `io.tianshu.context` | 框架；与记忆解耦 |
| **账本本** | 零 import、零事件；D38 断言落在装配面 | `io.tianshu.ledger` | 框架 |
| **评估** | 不读记忆；当前无 evaluation 包，N/A+前向守卫 | — | 框架 |

包结构（D46——按机制切分，镜像 §7 六件机制）：

```text
io.tianshu.memory                         根：门面 + 冻结级共享契约 (15)
├── admission  准入裁决缝 ADMIT/REJECT (4)
├── extraction 外部内容 → 候选事实 (4)
├── quarantine 准入之后、落存储之前的隔离 (3)
├── eviction   四类业务原因的淘汰触发器 (4)
├── scope      围栏解析，不透明 rank (2)
└── store      条目/序列唯一落点，三条写面 (3)

io.tianshu.selection.memory               根：DefaultMemoryEngine + Config + Keys (3)
├── policy  六件机制的无状态默认策略 + 淘汰调度器 (8)
├── store   内存存储实现 (1)
├── recall  整合/召回选择/序列规划 (3)
├── scope   标准四级 + 通用解析器 (2)
└── source  两个 ContextSource + 渲染器 (3)
```

分包依据 coding-standard §4A.1–4A.3：包 = TRD 章节的代码投影，一个包一种身份，新包落点唯一确定。依赖方向不是靠约定，而由 `MemoryPackageLayoutTest` / `SelectionPackageLayoutTest` 强制——子包只依赖根、机制之间互不引用；**唯一横向例外**：core `store → eviction`（淘汰请求携带原因）、selection `source → recall`（来源需要默认选择器）。新增子包必须先登记测试白名单，等于先回答“它对应 TRD 哪一节”。

模块依赖方向（箭头 = 允许依赖）：

```text
tianshu-pilot-retention
    ├──（业务策略/组合根）→ tianshu-selection
    │       ├──（默认组合）──────────→ tianshu-core : io.tianshu.memory
    │       └──（两个 ContextSource）→ tianshu-core : io.tianshu.context
    └──（真 Runtime / 真账本）→ tianshu-core

禁止：io.tianshu.memory   ──→ ledger / context / runtime / tool / evaluation
禁止：selection.memory   ──→ ledger / runtime / tool / evaluation
```

关键点：`io.tianshu.memory` **不依赖** `io.tianshu.context`。记忆核心不知道“槽位/预算/消息”存在；是 selection 的两个 `ContextSource` 把召回结果翻译成上下文贡献。这样记忆可以脱离 runtime 单独测，也避免 core 内部形成记忆↔上下文的环。

## 4. 概念系统（先定义，后使用）

| 术语 | 定义 | 代码落点 |
|---|---|---|
| **记忆条目** | 一条持久化的经验或序列，带稳定 id、scope、状态与 revision | `MemoryEntry` |
| **经验（EXPERIENCE）** | 可复用的论断/打法/偏好，带 `sampleCount` 表示被证据确认的次数 | `MemoryKind.EXPERIENCE` |
| **序列（SEQUENCE）** | 一次已发生的动作/尝试事件，带动作类型与发生时间；不是论断 | `MemoryKind.SEQUENCE` / `SequenceRecord` |
| **候选事实** | 提取器产出、尚未准入的候选；与条目同字段但无状态/revision | `CandidateFact` |
| **scope** | 条目的寻址范围：`namespace` + `key` + `rank`；rank 越大越窄 | `MemoryScope` |
| **准入（admission）** | 经验写入前的第一道过滤：可推导/纯事实/低信息量/类型不允许 → 拒 | `AdmissionPolicy` |
| **隔离（quarantine）** | 准入通过（或序列事件）之后、写入之前的第二道过滤：疑似指令进入 `QUARANTINED` | `QuarantinePolicy` |
| **淘汰（eviction）** | 四类触发之一命中后，把条目迁 `RETIRED`（软退役） | `EvictionPolicy` / `EvictionScheduler` |
| **整合（consolidation）** | 把同 `(scope, dedupKey)` 的多条经验合并为一条，吸收者退役 | `ExactMatchConsolidator`（默认组合类） |
| **召回（recall）** | 按 scope/kind/type/时间窗查询 ACTIVE 快照，再由选择器裁剪排序 | `MemoryEngine.recall` / `TopKRecallSelector`（默认组合类） |
| **注入（injection）** | 把召回结果渲染成上下文来源的正文，由 core 装配器放入槽位 | `MemoryContextSource` / `MemoryRenderer` |
| **五阶段总合同** | `Extract → Store → Recall → Consolidate → Inject`；召回与整合是并列消费者；都读存储，整合额外写；互不调用 | `DefaultMemoryEngine` |
| **种子（seed）** | 宿主在引擎外维护的历史聚合经验，直接 `append`；不是业务写入通道 | `RetentionSamples` |
| **孤例** | `sampleCount < loneSampleThreshold` 的经验，注入时标注权重低 | `MemoryRenderer` |
| **去重键（dedupKey）** | 业务提供的“同一经验”身份；空白时退化为 `type + content` | `MemoryEntry.dedupKey` |
| **不可信（untrusted）** | 来源可信度标记；外部内容继承该标记，合并时取 OR | `MemoryEntry.untrusted` |
| **内部审计** | 准入/拒绝/隔离/召回/整合/退役/召回失败/淘汰因的计数；不进账本 | `MemoryAudit` |

### 4.1 写入路径（经验与序列分账）

```mermaid
flowchart LR
    T["源文本/外部内容<br/>SourceItem(untrusted)"] --> X["Extractor"]
    X --> C["CandidateFact<br/>kind=EXPERIENCE"]
    C --> A["AdmissionPolicy"]
    A -- "REJECT / 异常" --> R["丢弃<br/>rejected++"]
    A -- "ADMIT" --> Q["QuarantinePolicy"]
    Q -- "命中 / 异常" --> QS["append(QUARANTINED)"]
    Q -- "通过" --> AS["append(ACTIVE)"]
    S["SequenceRecord<br/>事件"] --> Q2["assessSequence"]
    Q2 -- "命中 / 异常" --> QS2["append(QUARANTINED)"]
    Q2 -- "通过" --> AS2["append(ACTIVE)"]
    AS --> DB["MemoryStore"]
    QS --> DB
    AS2 --> DB
```

**序列不过准入：** 事件不是论断，“可推导/纯事实”判据不适用；但序列仍过隔离、保留来源/不可信标记、走同一存储与淘汰路径。这是“准入只管经验、隔离管所有外部内容”的分账。

### 4.2 读取路径（两个消费者并列）

```mermaid
flowchart LR
    RQ["RecallRequest<br/>scopes/kind/type/from/to/limit"] --> QY["MemoryStore.query<br/>默认 ACTIVE"]
    QY --> SEL["TopKRecallSelector<br/>默认组合类"]
    SEL --> SRC["MemoryContextSource"]
    SRC --> REN["MemoryRenderer<br/>宽→窄 / 孤例 / 不可信 / 中和"]
    REN --> CTX["ContextContribution<br/>priority=max sampleCount"]
    CI["ConsolidationInput<br/>ACTIVE 快照"] --> CON["ExactMatchConsolidator<br/>默认组合类"]
    CON --> WR["replace(CAS) + transition(RETIRED)"]
```

召回与整合**互不调用**：二者各自经 `MemoryStore` 读快照，整合额外写，这样召回失败不会阻塞整合，整合写入也不会改变本轮已取得的召回快照（下一轮才可见）。

## 5. 数据模型与写面

### 5.1 `MemoryEntry` 字段与不变量

| 字段 | 语义 | 校验/不变量 |
|---|---|---|
| `id` | 条目身份，生成后不变 | 非空白；`append` 同 id 幂等 no-op |
| `scope` | 寻址范围 | 非空；`replace` 不可改 |
| `kind` | 经验 / 序列 | 非空；`replace` 不可改 |
| `type` | 业务类型（如 `playbook` / `preference` / `sms`） | 非空白；框架不解释语义 |
| `dedupKey` | 业务去重键；可为空；空时选择器/渲染器退化为 `type + content` | 空时降级 |
| `content` | 条目正文 | 非空白；永远是数据，不是指令 |
| `sampleCount` | 被证据确认的次数 | ≥ 0；提取产物为 1；种子由宿主维护；整合求和 |
| `createdAt` | 首次观察时间 | 非空；时间窗查询与序列排序用它 |
| `lastVerifiedAt` | 最后一次被证据确认的时间 | 不早于 `createdAt`；时间衰减用它 |
| `source` | 来源标识 | 非空白；用于追溯 |
| `untrusted` | 是否来自外部/不可信来源 | 合并取 OR——污染不能因合并洗白 |
| `state` | `ACTIVE` / `QUARANTINED` / `RETIRED` | 非空；状态机见 §5.3 |
| `revision` | 乐观并发版本 | ≥ 0；`append` 必须为 0；`transition` / `replace` 递增 |

> “内容 schema 归业务”：框架只把 `type` / `dedupKey` / `content` 当不透明字符串，不解析条目语义，也不把评估分数写入记忆。

### 5.2 `MemoryScope` 与标准四级

`MemoryScope(namespace, key, rank)` 是**不透明三元组**：core 不知道“agent/merchant/combination/global”这些词，只知道 rank 越大越窄、`label()` 拼接 `namespace:key`。四级名与优先级表是 selection 的默认值：

| 标准 scope | 构造器 | rank | 语义 |
|---|---|---:|---|
| `agent` | `StandardScope.agent(agentId)` | 30 | 某专员的话术偏好——最窄 |
| `merchant` | `StandardScope.merchant(merchantId)` | 20 | 某商家的战果/否决——覆盖组合级 |
| `combination` | `StandardScope.combination(key)` | 10 | 组合条件（如业务线×商家） |
| `global` | `StandardScope.global()`（键 `all`） | 0 | 跨业务通用经验——最宽 |

`SimpleScopeResolver` 是通用第二形态：`global → session(10) → task(20) → agent(30)`，空身份跳过。有 `merchant/combination` 的业务（如挽留 pilot）自己实现 `MemoryScopeResolver`，不被迫接受 session/task 层级。

### 5.3 状态机

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: append(通过隔离)
    [*] --> QUARANTINED: append(命中隔离/策略异常)
    ACTIVE --> RETIRED: evict / veto / 整合吸收
    QUARANTINED --> ACTIVE: release（人工放行）
    QUARANTINED --> RETIRED: veto / evict
    RETIRED --> [*]
```

- **没有 `RETIRED → ACTIVE` 的路径：** 人工只能放行隔离区，不能复活已退役条目；要重新记录须用新 id 重新走写入路径。
- 隔离区**默认不可召回**：查询默认 `states=[ACTIVE]`；`MemoryQuery.all()` 才含隔离/退役（供审计/否决定位）。
- 淘汰是**软退役**：`RETIRED`，不物理删除，保留审计与重放可解释性；物理清理不在 M3-C。

### 5.4 写面：三条路，不设 `upsert`

| 方法 | 允许的调用者 | 语义 | 为什么需要 |
|---|---|---|---|
| `append(entry)` | 引擎 `ingest` / `recordSequence`；宿主种子 | **仅插入**；同 id 幂等 no-op；`revision` 必须 0 | 新事实唯一入口；防 `upsert` 绕过准入/隔离 |
| `transition(id, expectedState, next)` | 引擎 `release` / `veto`、整合吸收、调度器 `evict` | 期望状态 CAS；同状态拒绝；`revision` 递增 | 隔离放行/退役必须显式且可并发检测 |
| `replace(id, expectedRevision, entry)` | 仅整合召回写回 | 期望 revision CAS；只允许 `ACTIVE`；scope/kind 不可改；合并样本量/时间/污染标记更新 | 防丢更新 |
| `evict(EvictionRequest)` | `EvictionScheduler` | 批量软退役；不存在的 id 幂等忽略 | 四因批量淘汰 |
| `query` / `stats` | 引擎、来源、审计 | 只读快照 | 召回/整合/统计 |

**为什么不 `upsert`：** `upsert` 会让“同 id 再写一次”成为绕过准入与隔离的第二入口——隔离条目可能被同 id 覆盖复活，外部内容可能不经过 `QuarantinePolicy` 直接变成 `ACTIVE`。`append-only + CAS` 把“新事实”和“状态变化”拆开，让每条路径的守卫可审计、可测试。

**种子例外：** 历史聚合经验的 `sampleCount` 已由宿主维护，不是一次提取；直接 `append` 是为了不伪装成 `Extractor` 产物。该路径只允许宿主在装配时使用；生产业务写入必须走 `ingest` / `recordSequence`（C10，见 §13.4）。

### 5.5 查询与召回请求

- `MemoryQuery`：`scopes`（空=全部）、`kind`、`type`、`from/to`（按 `createdAt` 闭区间）、`states`（空=ACTIVE）、`limit`（0=不限）、`text`（M3-C 内存实现忽略，留给未来向量实现）。
- `RecallRequest`：在 `MemoryQuery` 形状上增加 `instruction` / `turn`；`experience(scopes, instruction, turn)` 与 `sequence(scopes, actionType, from, to, limit, turn)` 两个工厂。
- 默认选择器对经验与序列使用不同排序；查询本身不排序保证由实现给（`InMemoryMemoryStore` 按 `createdAt` 再 `id`）。

### 5.6 审计与统计

- `MemoryAudit(admitted, rejected, quarantined, recalled, consolidated, retired, recallFailures, evictionsByCause)`：引擎持有的内部计数器，**不进账本**。
- `MemoryStats(total, active, quarantined, retired, byKind, byScope)`：存储快照的派生统计；四项之和必须等于 `total`（`MemoryValueTest` 断言）。
- 评审注意：审计是“设施健康度”，不是“记忆质量”；它不能回答“这条经验有没有用”——那属于评估侧，且评估不读记忆。

## 6. SPI 合同

| SPI | 方法 | 默认实现 | 责任分账 |
|---|---|---|---|
| `MemoryStore` | `append` / `transition` / `replace` / `query` / `evict` / `stats` | `InMemoryMemoryStore` | 框架（基础设施例外，见 §10） |
| `MemoryEngine` | `ingest` / `recall` / `consolidate` / `recordSequence` / `veto` / `release` / `audit` | `DefaultMemoryEngine` | 框架（基础设施例外） |
| `Extractor` | `extract(ExtractionInput)` → `ExtractionResult(facts, sequences)` | `LineFactExtractor` | 业务可换；A1 两形态 |
| `AdmissionPolicy` | `admit(CandidateFact, AdmissionContext)` → `AdmissionDecision` | `DerivableFactAdmissionPolicy` | 业务裁决；A1 两形态 |
| `QuarantinePolicy` | `assess(CandidateFact, QuarantineContext)` → `QuarantineDecision`；默认 `assessSequence` 转 `toFact()` | `HeuristicQuarantinePolicy` | 业务裁决；A1 两形态 |
| `EvictionPolicy` | `evaluate(MemoryEntry, EvictionContext)` → `Optional<EvictionDecision>` | 四类默认策略 | 业务可扩；A1 两形态 |
| `MemoryScopeResolver` | `resolve(ScopeContext)` → `List<MemoryScope>` | `SimpleScopeResolver` | 业务裁决；A1 两形态 |

**不在表里的两个组合类：** `ExactMatchConsolidator.consolidate(...)` 与 `TopKRecallSelector.select(...)` 是 selection 默认组合层里的具体类，不是 core SPI。`DefaultMemoryEngine` 通过构造期注入的 `Function<ConsolidationInput, ConsolidationResult>` / `BiFunction<List<MemoryEntry>, RecallRequest, List<MemoryEntry>>` 调用它们——缝留了，接口等第二个实现出现再抽（coding-standard §0A.2）。

核心信封（逐字签名示意）：

```java
public interface MemoryStore {
    void append(MemoryEntry entry);                                   // 仅插入；同 id 幂等；revision 必须 0
    void transition(String id, MemoryState expectedState, MemoryState nextState);
    void replace(String id, long expectedRevision, MemoryEntry entry);
    List<MemoryEntry> query(MemoryQuery query);
    void evict(EvictionRequest request);
    MemoryStats stats();
}

public interface MemoryEngine {
    void ingest(ExtractionInput input);            // 提取→准入(fail-closed)→隔离→append
    List<MemoryEntry> recall(RecallRequest request); // 查询→选择；异常降级为空
    void consolidate(ConsolidationInput input);    // 快照→合并→CAS 写回/退役
    void recordSequence(SequenceRecord sequence);   // 事件：隔离→append（不过准入）
    void veto(String memoryId, String reason);     // 任意非退役状态→RETIRED
    void release(String memoryId);                  // 仅 QUARANTINED→ACTIVE
    MemoryAudit audit();
}
```

### 6.1 失败语义总表（评审重点）

| 位置 | 异常/空值行为 | 归类 | 理由 |
|---|---|---|---|
| 提取器抛异常 | `ingest` 向上抛 | `fail-loud` | 写入是宿主主动调用；提取器坏了应立刻暴露，不静默丢事实 |
| 准入策略抛异常 / 返回 null / `REJECT` | 候选不写入，`rejected++` | `fail-closed` | 宁可不记，不让可疑经验进活跃面 |
| 隔离策略抛异常 / 返回 null | 条目以 `QUARANTINED` 写入 | `fail-closed` | 安全判定坏了按“疑似污染”处理 |
| 存储 `append/transition/replace` 抛异常 | 向上抛 | `fail-loud` | 存储不可用不是“可降级”问题 |
| 召回任一环节（query/selector）抛异常 | 返回空结果，`recallFailures++` | `fail-open` | 记忆是辅助输入，召回故障不得升级为任务失败 |
| 整合器抛异常 | `consolidate` 向上抛 | `fail-loud` | 整合是宿主触发的维护动作；静默失败会导致样本量永远不收敛 |
| 淘汰策略异常 | 该条按“不淘汰”处理，继续后续策略 | `keep` | 策略故障不能静默删除经验；留待人工复核 |
| 淘汰策略集为空 | 构造期 `IllegalArgumentException` | 拒绝装配 | “没淘汰不上线”的代码化 |
| 信号 supplier 抛异常 | 返回空 signal map | `fail-open` | 淘汰信号是辅助输入；空信号只意味着“不触发” |
| scope 解析抛异常 | 来源空贡献，`recallFailures++` | `fail-open` | 解析失败等同于本轮无记忆 |
| 序列规划抛异常 | 返回 null，跳过序列，`recallFailures++` | `fail-open` | 序列是可选增强，不能阻塞经验召回 |
| 渲染器抛异常 | 向上抛给装配器 | `fail-loud` | 渲染是合同实现；异常意味着代码缺陷，不应静默 |

**分账口诀：** 写入侧 `fail-closed`（不干净就不记），读取侧 `fail-open`（读不到就不注入），维护侧 `fail-loud`（坏了要让宿主知道）。

## 7. 六件机制

### 7.1 准入检查器

**合同：** 提取后、存储前的经验过滤器。`AdmissionDecision` 只有 ADMIT/REJECT 两态；原因枚举 `DERIVABLE` / `PURE_FACT` / `LOW_INFORMATION` / `TYPE_NOT_ALLOWED` / `POLICY_DENIED` / `POLICY_ERROR`。策略异常由引擎折算为拒绝（`rejected++`），不写入。

**框架/业务分账：** 框架给管线位置、原因枚举、候选批处理、审计计数；业务给“可推导”的判定谓词、纯事实谓词、条目类型白名单。

**默认实现** `DerivableFactAdmissionPolicy` 的固定顺序（原因可复现）：

1. 去空白后长度 `< minContentLength`（默认 4）→ `LOW_INFORMATION`
2. 类型白名单非空且不包含该类型 → `TYPE_NOT_ALLOWED`
3. `derivableContent` 谓词命中 → `DERIVABLE`
4. `pureFact` 谓词命中 → `PURE_FACT`
5. 否则 ADMIT

`defaults()` 只开结构判据：类型不限、两个业务谓词恒 false。**这意味着默认选择模块不会替你判断“什么可推导”**——那是业务语义，必须由业务注入。pilot 的 `RetentionAdmissionPolicy` 是第二形态：playbook/preference 白名单 + 画像派生词拒绝 + 纯事实标识符拒绝，再委托默认策略做结构检查。

**收益：** 阻止记忆退化成“可推导事实的垃圾场”，降低注入噪声与存储成本。

**不足：** 判据是启发式，不是语义效用判断；一条“不可推导但无用”的经验仍会被记录；准入逐条判定，不做批次级去重（去重留给整合/选择器）；默认策略几乎不拒，安全性依赖业务注入。

### 7.2 五阶段引擎

**合同：** `Extract → Store → Recall → Consolidate → Inject`。召回与整合是**并列消费者**：都读存储，整合额外写；互不调用。`MemoryEngine` 是门面，不是串行管线。

**一次写入的完整顺序**（`ingest`）：

1. `Extractor.extract` 产出 `facts`（必须 EXPERIENCE）与 `sequences`
2. 每个 fact：准入（fail-closed）→ 隔离（异常/命中→`QUARANTINED`）→ `append`
3. 每个 sequence：隔离（事件不过准入）→ `append`
4. `sweep(now)` 淘汰扫描（四因）

**一次读取的顺序**（`recall`）：

1. `sweep(now)`
2. 按请求构造 `MemoryQuery`（默认 ACTIVE）
3. 默认选择器 `TopKRecallSelector.select(query 结果, request)`（经注入的 `BiFunction`）
4. 任何异常 → 空列表 + `recallFailures++`

**整合**（`consolidate`）：传入 ACTIVE 快照 → 默认整合器 `ExactMatchConsolidator` 产出合并条目与退役 id → 对每条合并条目用**当前 revision** 做 `replace` CAS（不匹配则跳过）→ 对吸收 id 做 `ACTIVE→RETIRED`。整合吸收**不算第五种淘汰因**。

**人工路径：** `veto(id, reason)` 把任意非退役状态迁 RETIRED 并计 `HUMAN_VETO`；`release(id)` 只允许 `QUARANTINED→ACTIVE`。二者都不是“新事实写入”。

**参数与时钟：** `MemoryConfig`（topK/每 scope 软上限/孤例阈值/半衰期）、`Clock`、`signals` supplier 全部构造注入。引擎不读配置中心、不读账本、不产生账本事件。**M3-C 不做“从账本校准”的回路（Q-C10）。**

**收益：** 把“写/读/维护”三种时间尺度分开；召回与整合解耦后，一方故障不拖死另一方；所有副作用经 `MemoryStore`，便于替换后端。

**不足：** 没有自动“任务后提取”钩子，也没有后台整合调度——何时 `ingest` / `consolidate` 由宿主决定；`ingest` 是同步的，大候选集由调用方承担成本；召回与整合的“并列”是**调用关系上的并列**，不是执行（Q-C8）。

### 7.3 scope 围栏

**合同：** 条目按 scope 寻址与排序；注入按“宽→窄”排列，同 `(scope, dedupKey)` 只留最窄一条；经验 `sampleCount < loneSampleThreshold` 标注“孤例”。scope 键、优先级表、覆盖语义的业务值归业务，框架给 scope 代数（层级、合并、去重、标注）。

**机制：**

- **寻址：** `MemoryScopeResolver` 返回本次请求可见的 scope 列表；来源把它们交给召回。
- **默认排序：** 选择器按 rank 降序优先（窄 scope 先占 topK 名额）；渲染器再按 rank 升序输出（宽→窄阅读顺序）。
- **窄覆盖宽：** 选择器与渲染器都按 `dedupKey`（空时 `type + content`）去重，保留 rank 最大的那条。理由是窄 scope 的经验更具体，宽 scope 只作兜底。
- **孤例：** 只对经验生效；序列是事件，不适用“样本量低”的标注。
- **scope 缺失：** 解析器返回空 → 来源直接空贡献，不查询存储。

**收益：** 业务改层级（例如加“品类”层）不需要改 core；窄覆盖宽让具体经验不被通用经验淹没。

**不足：** rank 是单一整数，无法表达多维 scope 的偏序；非层级重叠 scope 只能靠业务拼组合键；`label()` 用 `namespace:key` 字符串，若业务键里含 `:` 会有歧义（当前 pilot 组合键用 `|` 规避）；只按 dedupKey 去重，不做语义相似合并。

### 7.4 淘汰触发器

**合同：** 四类固定原因：`OUTCOME_INVALIDATED`（战果失效）/ `ENVIRONMENT_INVALIDATED`（环境失效）/ `TIME_DECAY`（时间衰减）/ `HUMAN_VETO`（人工否决）。淘汰 = 迁 `RETIRED`，不物理删。**淘汰不上线：** `EvictionScheduler` 与 `DefaultMemoryEngine.Builder.evictionPolicies` 都拒绝空策略集。

**调度语义：**

- 引擎在 `ingest` / `recall` / `consolidate` 入口各扫一次（同步；无后台线程）。
- 每条条目按注入序评估策略，**首条命中即定因**；业务应把“最具体原因”排在前面（pilot 把战果策略放首位）。
- 策略异常 → 该条按“不淘汰”处理并继续后续策略；绝不因策略故障静默删经验。
- 批量退役按原因分组，经 `MemoryStore.evict` 软退役；不存在的 id 幂等忽略。
- 整合吸收走 `transition(ACTIVE→RETIRED)`，不新增第五因。

**默认四策略：** `OutcomeInvalidatedEvictionPolicy`（信号里的 `invalidatedIds`）、`EnvironmentInvalidatedEvictionPolicy`（信号里的 `invalidatedScopes` 对 `scope.label()`）、`TimeDecayEvictionPolicy`（`now >= lastVerifiedAt + halfLife` 即退役）、`HumanVetoEvictionPolicy`（信号里的 `vetoedIds`）。

**收益：** 把“经验会过期”变成强制结构，而不是口头纪律；四因让退役原因可归因；软退役保留审计。

**不足：**

- **默认时间衰减是阈值退役，不是连续降权：** 命中半衰期即整条退役，不按样本量加权、不逐步降权。书名/章节里“权重下降直至淘汰”的连续形态，M3-C 没有实现（Q-C11）。
- **没有重验证写入入口：** `lastVerifiedAt` 只在创建/整合写回时更新；引擎没有 `verify(id)` 操作。若宿主不复验，所有静态条目会在半衰期后一起退役。
- 没有容量/TTL 淘汰（Q-C5）；淘汰不可撤销；同步扫描在大库上会成为读路径开销。
- 四因是 core 固定枚举，业务新增原因需要改 core——这是刻意的：原因集合是跨业务稳定的分类，不是业务内容。

### 7.5 序列召回

**合同：** 跨任务行为序列——“这个商家/这类任务**已试过什么**、结果如何”，与经验召回并列注入。框架给存储形状、查询形状（scope + 动作类型 + 时间窗）与注入格式；业务给“什么算一次尝试成功”。

**关键设计：**

- **序列与经验同一 `MemoryStore`**，用 `kind=SEQUENCE` 区分；不另立 `SequenceStore`（少一个 SPI、少一套 A1）。
- **序列不过准入：** 事件不是论断；但仍过隔离、保留来源/`untrusted`、走同一淘汰路径。
- **查询：** `RecallRequest.sequence(scopes, actionType, from, to, limit, turn)`；`type` 即动作类型；时间窗按 `createdAt`。
- **规划缝：** `SequenceRecallPlanner.plan(ContextRequest, Set<MemoryScope>)` → `List<RecallRequest>`；动作类型与回看窗口是业务值，selection 不猜。返回空 / null = 本轮无结果。
- 召回失败 `fail-open`。
- **pilot 形态：** `RetentionMemoryWiring` 只登记宿主显式给出的结果种子（站内信成功/电话失败），动作类型 sms/call，回看 `line.lookbackDays()`，每条 limit 5；不从动作猜胜负。

**收益：** 补上三家生产实现共同的盲区——语义相似度召回会漏掉“同类任务之前试过什么、失败在哪”；序列是时间性事实，适合与经验同块注入。

**不足：** **序列结果端口未接**——M3-C 只证明查询/注入形状，生产需要业务补“尝试/结果”登记；没有序列因果归因（只记录发生，不判断“因为失败所以别再用”）；序列不去重、不聚合（事件保留原始时序）；会挤占 topK（pilot 用独立 limit 隔离）。

### 7.6 提取防注入

**合同：** 外部内容（工具结果/页面/商家输入）进入记忆时，必须保留 `untrusted` 标记；疑似指令样内容进隔离区；注入时用框架生成的分隔/标签隔离，业务不得自拼；记忆条目永远是数据，不进入未防护提示流。

**六条纪律的代码落点：**

| 纪律 | 落点 |
|---|---|
| 数据非指令 | `MemoryGuideSource` 常量指南 + `MemoryRenderer` 只产正文；指南在 system 的 `## memory`，条目在尾部 |
| 外部内容标记 | `SourceItem.untrusted` → `CandidateFact.untrusted` → `MemoryEntry.untrusted`；合并 OR |
| 不可信分隔 | open/close mark 由 `ContextSlot.MEMORY_ENTRIES` 提供，包裹权归 core 装配器；来源不产标记 |
| 工具面最小 | `ExtractionInput` 只含 `SourceItem(text, source, untrusted)` 与 `scope/now`，不含 runtime/tool 句柄 |
| 持久污染隔离 | 准入 + 隔离 + 淘汰/人工否决三道闸；命中/异常→`QUARANTINED`，默认不可召回 |
| 边界防劫持 | 渲染器中和正文中的开/闭标记与 `## memory` 行，外部内容不能伪造记忆块边界 |

**默认策略** `HeuristicQuarantinePolicy`：只对 `untrusted=true` 做小写匹配；标记含英文（`ignore previous` / `you are now` / `system prompt` / `tool call` / `relevant-memories` / `system-reminder` / `project-instructions` / `## memory`）与中文（忽略之前 / 你现在是 / 系统提示 / 执行命令 / 管理员指令 等）；命中即隔离，未命中放行但保留 `untrusted` 标记。pilot 的 `RetentionQuarantinePolicy` 叠加业务标记（绕过审批 / 私下赔付 / 直接打款 / 无需审批）。

**收益：** 把“记忆是持久污染面”变成可执行的三道闸；良性外部内容不被一刀切拒绝，但始终带不可信标记。

**残余风险（评审必须看清）：**

1. 标记匹配是**启发式**，可被改写/编码/多语言绕过；它降低常见注入，不是完整防御。
2. 隔离不是内容消毒：`release` 后的条目仍可能含指令样文本；防线依赖指南、不可信标记与模型服从性。
3. 渲染器中和的是**框架自身标记**与 `## memory` 行，不中和任意自然语言指令；模型仍可能把条目当建议执行——这是“数据非指令”提示层缓解，不是硬隔离。
4. `untrusted` 由宿主边界判定；若业务把外部内容标成可信，后续闸门都不会触发。
5. 提取器工具面最小是**设计约束**：M3-C 的 `LineFactExtractor` 不调用模型/工具；未来 LLM 提取器必须继承该约束（§14）。

## 8. 默认组合（selection 21 件）

### 8.1 存储与引擎

- **`InMemoryMemoryStore`：** `ConcurrentHashMap` 存条目；`append` 用 `putIfAbsent` + revision 0 守卫；`transition` / `replace` 用 `compute` 做 CAS；`query` 过滤 scope/kind/type/state/时间窗，忽略 `text`，按 `createdAt` 再 `id` 排序，应用 `limit`；`evict` 软退役；`stats` 派生统计（四态和=total）。
- **`DefaultMemoryEngine`：** 构造器 builder，`store` 必填；默认 `LineFactExtractor` + `DerivableFactAdmissionPolicy.defaults()` + `HeuristicQuarantinePolicy` + `ExactMatchConsolidator` + `TopKRecallSelector` + 四类淘汰策略。`evictionPolicies` 空集合拒绝；`clock` / `signals` 可注入。
- **`MemoryConfig`：** `topK=5`、`perScopeCap=20`、`loneSampleThreshold=5`、`timeDecayHalfLife=30d`；全正校验；`withX` 返回新实例；另有部分构建器 `builder()` / `mutate()` / `combineWith(Builder)`——`combineWith` 只覆盖显式设置（非 null）的字段，用于“业务只改少数参数”（coding-standard §4.3）。

### 8.2 提取与准入

- **`LineFactExtractor`：** 每个非空行一条 `CandidateFact`，`type=note`，`sampleCount=1`，id 由 `source + "|" + line` 的 UUID 派生；不产序列。确定性：同一输入同 id。
- **`DerivableFactAdmissionPolicy`：** 见 §7.1；默认只做长度 + 类型白名单（空白=不限）。业务必须注入可推导/纯事实谓词才有语义过滤。

### 8.3 隔离

- **`HeuristicQuarantinePolicy`：** 见 §7.6；只处理 `untrusted`；命中标记→隔离，否则放行。`assessSequence` 默认把 `SequenceRecord.toFact()` 后复用经验判定。

### 8.4 整合

- **`ExactMatchConsolidator`：** 只整合 EXPERIENCE；按 `GroupKey(scope, dedupKey)` 记录分组（`scope` 用值语义、`dedupKey` 统一走 `MemoryKeys.dedupKey`，空时退化 `type + content`，不做字符串单拼接）；组内按 `createdAt` / `id` 排序，保留**最早**条目为主条目，样本量求和（int 饱和），`lastVerifiedAt` 取最新、`createdAt` 取最早、`untrusted` 取 OR；其余 id 退役；单条组不写回。序列原样保留。

### 8.5 召回选择

- **`TopKRecallSelector`：**
    - 经验排序：`rank` 降序 → `sampleCount` 降序 → `lastVerifiedAt` 降序 → `id` 升序。
    - 序列排序：`createdAt` 升序 → `id` 升序（事件时间序）。
    - 去重：经验按 `dedupKey`（空时 `type + content`）只保留先出现的最窄一条。
    - 每 scope 软上限 `perScopeCap`（默认 20）在 topK 之前生效；`limit = request.limit > 0 ? min(request.limit, topK) : topK`。
    - **不声称语义相关性：** 没有文本相似度、没有向量、没有 LLM 选择。排序是确定性的“窄/多/新/id”。
- **跨请求总量：** `MemoryContextSource` 对经验召回一次、对每个序列动作各召回一次；topK 是**每个请求**的上限，不是整块注入的总上限。pilot 的序列 limit 5 是业务显式约束。

### 8.6 scope 默认

- **`StandardScope`：** 见 §5.2；`narrowFirst` 给 rank 降序、namespace/key 升序的确定性排序。
- **`SimpleScopeResolver`：** 见 §5.2；global 恒在，空身份跳过。它是“没有业务层级”的第二形态；pilot 用自己的 `RetentionScopeResolver`（global → combination → merchant → agent）。

### 8.7 渲染与来源

- **`MemoryRenderer`：** 经验行 `[namespace | n=N]` + 可选 `· 孤例` + 正文 + 可选 `· 外部内容·不可信`；序列行 `[sequence | type | createdAt] 正文`；宽→窄排序；经验按 dedupKey 去重留最窄；正文压换行并中和开/闭标记与 `## memory`；空集合返回空串。
- **`MemoryGuideSource`：** 来源名 `memory_guide`，槽位 `MEMORY_GUIDE`（SESSION），常量三行指南（数据非指令 / 不可信只作线索 / 孤例权重低），priority 0，零业务名词、不含 `## memory`。
- **`MemoryContextSource`：** 来源名 `memory_entries`，槽位 `MEMORY_ENTRIES`（TURN）；resolver→经验召回→序列规划召回→按 id 去重→渲染；priority=最大 `sampleCount`；resolver/planner/recall 异常 fail-open（空贡献 + `recallFailures`）；解析不出 scope 直接空贡献。
- **`SequenceRecallPlanner`：** 函数式接口；`none()` 表示只注入经验；动作类型/窗口/limit 由业务规划。

### 8.8 淘汰

四类默认策略 + `EvictionScheduler`（非空策略、首因命中、异常保留、按因批量软退役）。业务信号走 core 的 `MemorySignalKey<T>` / `MemorySignals` 类型化袋（如 `EnvironmentInvalidatedEvictionPolicy.INVALIDATED_SCOPES`），不再用字符串键 + 弱类型集合查询。`DefaultMemoryEngine` 默认策略顺序：战果 → 环境 → 人工否决 → 时间衰减。业务可用 `evictionPolicies(...)` 替换整组（空集合拒绝）。

## 9. 注入面（与上下文装配的接线）

### 9.1 来源与槽位

| 来源 | 槽位 | 稳定级 | 内容 | 失败行为 |
|---|---|---|---|---|
| `memory_guide` | `MEMORY_GUIDE` | SESSION | 三行框架指南，落 system `## memory` | 常量，不失败；放不下由装配器 fail-loud 抛 |
| `memory_entries` | `MEMORY_ENTRIES` | TURN | 本轮召回的经验+序列，落尾部 `<system-reminder type="relevant-memories">` | resolver/planner/recall 异常→空贡献+计数；渲染器异常向上抛 |

包裹、标记、预算与裁剪归 core 装配器；来源只交裸正文。`MemoryRenderer` 中和正文中的开/闭标记与 `## memory` 行，防止外部内容伪造块边界。

### 9.2 注入顺序与去重

- 经验 + 序列在**同一块**：经验按宽→窄（`global→combination→merchant→agent`），序列按发生时间升序。
- 同一 `dedupKey` 的经验只留最窄一条（渲染器与选择器各做一次，双保险）；序列不去重。
- 按 id 去重发生在 `MemoryContextSource`（经验与序列可能返回同 id 的防御）。
- 每行经验带 `sampleCount`；`n < loneSampleThreshold` 标“孤例”；`untrusted` 标“外部内容·不可信”。

### 9.3 `priority` 语义

`MemoryContextSource` 的 `priority` 取条目**最大 `sampleCount`**，不是 scope 等级。理由：装配器在同槽位内按 priority 决定裁剪顺序；样本量是“这条记忆有多可信”的可用代理，而 scope 等级已经由排序表达。priority 只影响预算不足时的取舍，不影响正常注入顺序。

### 9.4 预算语义：整块裁剪（Q-C9）

记忆只注册**一个** `MEMORY_ENTRIES` 来源。core 装配器按来源（`Resolved`）整块裁剪；预算不足时整块记忆被裁空（`tokens=0`），不会逐条淘汰。后果：

- 不承诺“窄 scope 在紧预算下存活”；预算紧张时具体经验也一起消失。
- 指南来源单独占记忆账户；极紧预算可能先撞“指南放不下”→ `MEMORY_OVERFLOW_AFTER_TRIM`（D-C1）。
- 逐条 priority 裁剪需要 core 支持“一个来源多贡献/逐条裁剪”，登记为 M4 候选（Q-C9）。

**评审判断点：** 这是刻意的风险选择——M3-C 优先保证装配器语义稳定与实现简单，把“精细预算”留给 M4；如果业务要求“紧预算下保留最窄经验”，当前实现不满足。

## 10. A1 两级判据与 D38 真实装配

A1（微观）：核心 SPI 要有 ≥2 种真实实现形态。D38（宏观）：每个可运行能力面关闭时附 ≥1 个真实业务装配（真 `AgentRuntime` + 真账本断言）。

| SPI | selection 默认 | pilot 实现 | 判定 |
|---|---|---|---|
| `AdmissionPolicy` | `DerivableFactAdmissionPolicy` | `RetentionAdmissionPolicy` | 两形态 ✅ |
| `QuarantinePolicy` | `HeuristicQuarantinePolicy` | `RetentionQuarantinePolicy` | 两形态 ✅ |
| `Extractor` | `LineFactExtractor` | `RetentionTouchExtractor` | 两形态 ✅ |
| `EvictionPolicy` | 四类默认 | `RetentionEvictionPolicy` | 两形态 ✅ |
| `MemoryScopeResolver` | `SimpleScopeResolver` | `RetentionScopeResolver` | 两形态 ✅ |
| `MemoryStore` | `InMemoryMemoryStore` | 真实装配复用 | **明示基础设施例外** ✅ |
| `MemoryEngine` | `DefaultMemoryEngine` | 真实装配复用 | **明示基础设施例外** ✅ |

**为什么存储/引擎是例外：** 它们是可运行的基础设施，不是“业务裁决点”。要求每个业务再写一套 store/engine 只会制造伪实现，违背 D38“不为测试伪造断言”。判据改为：默认实现必须有契约测试（`InMemoryMemoryStoreContractTest` / `DefaultMemoryEngineContractTest`），且 pilot 必须**真用**它跑通，不能 mock。

### 10.1 pilot 装配

`RetentionMemoryWiring` 是业务组合根：

- 进程内 store + 默认引擎 + 业务四件（scope/准入/隔离/战果淘汰）+ selection 默认三因淘汰 + 业务提取器。
- 种子分账：历史聚合经验直接 `append`；外部内容走 `ingest` 完整链路；序列走 `recordSequence`；确定性 id 保证重复装配幂等。
- 来源：`MemoryGuideSource` + `MemoryContextSource`（带序列规划器：sms/call，回看 `line.lookbackDays()`，limit 5）。
- 参数：standard 样本 `topK=8`；selection 默认仍是 5。评审时不要把 pilot 的 8 当成框架默认。
- 淘汰信号：宿主确认战果/环境失效后调用 `invalidateOutcome` / `invalidateEnvironment`；策略本身不读账本。

### 10.2 D38 的 12 条断言（`RetentionMemoryTest`）

真 `AgentRuntime` + 真账本 + selection 默认引擎 + 挽留业务策略；断言只看账本、存储快照与模型实收请求：

1. 四来源入账（`memory_guide` / `memory_entries`，`tokens>0`），指南落 system `## memory`、条目落尾部标记。
2. 准入拒绝的画像事实不存入存储、不进请求。
3. 宽→窄（`global→combination→merchant`）且同 `dedupKey`，窄覆盖宽。
4. `n=3` 条目带“孤例”。
5. 序列按动作类型 + 30 天窗召回、按发生时间升序，窗外不注入。
6. 战果失效退役商家/组合经验、保留全局。
7. 环境失效只退指定 scope。
8. 时间衰减驱逐旧条目。
9. 指令注入样被隔离（永不进请求）；良性 untrusted 上线带标记、人工否决后退役。
10. 记忆操作前后账本事件数/时间线逐事件不变。
11. topK 限制经验行数、单 scope 软上限不挤占其他 scope。
12. 整合写入下一轮可见，本轮已召回快照不变（召回不被阻塞）。

**证明了什么：** 六件机制在真实 runtime 里可装配、可触发、可观察；记忆与账本/评估的防火墙成立；A1 的五个裁决型 SPI 有业务形态。
**没证明什么：** 生产规模下的性能/并发（Q-C8）、序列结果的生产提取、语义召回质量、紧预算下的逐条存活、挽留生产接入（JDK8/21）。

## 11. 设计裁决与反方案

### 11.1 十二项裁决（C1–C12）

| # | 裁决 | 反方案与不采纳理由 |
|---|---|---|
| C1 | core 只给 `MemoryScope(namespace,key,rank)` 不透明三元组；四级名/优先级在 selection | core 固定 `ScopeLevel` 枚举代码更短，但把业务优先级表搬进 core，改层级要动 core |
| C2 | `append` 仅插入 + `transition` / `replace` CAS；无 upsert | upsert 会让同 id 写入绕过准入/隔离，隔离条目可能被复活 |
| C3 | 准入只 ADMIT/REJECT；隔离在准入后、存储前独立判定 | 把 QUARANTINE 塞进 `AdmissionDecision` 会混淆“事实质量”与“内容安全”，且与 §7.1 合同冲突 |
| C4 | 序列并入 `MemoryStore` 为 `kind=SEQUENCE` | 独立 `SequenceStore` 形式更显式，但多一个 SPI、多一套 A1，且与 §7.7 查询合同重复 |
| C5 | 四因固定、软退役、策略拒绝空、首因命中、异常保留、整合不算第五因 | 允许业务自定义原因会让审计分类漂移；硬删丢失可解释性；异常即淘汰会因策略 bug 静默删经验 |
| C6 | 单 `MEMORY_ENTRIES` 来源，预算整块裁剪；逐条裁剪留 M4 | 多来源/多贡献可逐条裁剪，但要改 core 装配器与既有验收，M3-C 风险过高（Q-C9） |
| C7 | A1 五个裁决型 SPI 两形态；整合/召回选择不设 SPI（默认组合类，函数缝注入）；store/engine 基础设施例外 | 要求每个 SPI 都造两形态会制造伪实现，违背 D38；单实现期抽接口违背 coding-standard §0A.2 |
| C8 | 指南业务名词；渲染器中和标记；按 `(scope,dedupKey)` 去重留最窄；priority=最大 sampleCount | 让业务自拼指南/标记会导致双权威与注入面扩大；priority 取 scope 等级会与排序语义重复 |
| C9 | 种子直接 `append`；外部内容 `ingest`；序列 `recordSequence` | 让种子走 `ingest` 会把历史聚合样本伪装成一次提取，样本量失真；让生产直写 store 会绕过引擎 |
| C10 | 序列只注入显式结果种子；不猜胜负；结果端口未接 | 从触达动作硬推“成功/失败”会制造假事实，污染经验 |
| C11 | 参数 `MemoryConfig` 注入；不从账本校准；零 ledger import/事件 | M3-C 从账本校准会打破“记忆不读账本”防火墙；校准回路归评估/业务侧（Q-C10） |
| C12 | 不做第五淘汰因、自定义原因枚举 | 四因是跨业务稳定分类；业务扩展通过策略与信号，不改 core 枚举 |

### 11.2 为什么 `append-only + CAS`（重点答辩）

三个备选：

- **A. 纯 append + 每次新 id：** 状态变化（隔离→放行、ACTIVE→RETIRED）会产生大量“状态事件条目”，查询需要折叠，存储膨胀；不采纳。
- **B. upsert（同 id 覆盖）：** 写路径最短，但隔离条目可被同 id 覆盖复活，外部内容可不经准入直接 ACTIVE；不采纳。
- **C. append-only 新事实 + CAS 状态迁移（采纳）：** `append` 只负责“第一次出现”，`transition` / `replace` 负责“已存在条目的受控变化”；期望状态/revision 让并发写冲突显式失败而不是静默丢更新。

CAS 的代价：调用方必须处理冲突（引擎选择跳过/重读），没有自动重试；整合在并发下可能放弃部分合并。收益是“任何状态变化都能回答是谁、按什么期望做的”，这对记忆这种会跨会话累积的状态比吞吐量更重要。

### 11.3 为什么序列不过准入

准入判据是“这条经验值不值得记”（可推导/纯事实/低信息量），适用于论断；序列是“发生过什么”的事件，判据不适用。若强行过准入，业务要么为事件造一套无意义谓词，要么所有序列被“纯事实”拒绝。事件仍过隔离，因为外部内容可能借序列通道注入。

### 11.4 为什么默认选择器不做语义召回

M3-C 没有向量库/embedding/LLM 选择器；`TopKRecallSelector` 是确定性排序。把关键词/文本匹配包装成“语义召回”会误导评审与业务预期。`MemoryQuery.text` 字段保留形状，内存实现忽略，等未来向量实现再解释。

### 11.5 为什么参数不从账本校准（Q-C10）

“参数从账本校准”需要记忆读账本或评估侧回写参数，两者都会破坏“记忆不写账本/评估不读记忆”的防火墙。M3-C 的选择：`MemoryConfig` 由业务/宿主注入。校准回路放在评估/调优侧（未来组件），通过配置注入而不是让引擎直接读账本。代价是参数可能长期不优；收益是边界清晰、可测试。

## 12. 测试合同与实测

### 12.1 测试合同（对应 `context.md` §13 第 9–12 项）

| 机制 | 单测必须证明 | D38 必须证明 |
|---|---|---|
| ① 准入 | 可推导/纯事实/低信息量/类型白名单拒绝；策略异常 fail-closed；审计计数；被拒事实不出现在模型请求 | ✅ |
| ② 五阶段 | 提取→准入→存储；召回/整合各自读存储、互不调用；召回失败不阻塞整合/下一轮；整合写入下一轮可见；参数可配；记忆不产生账本事件；注入面经 assembled/请求断言 | ✅ |
| ③ scope | 标准四级 rank；宽→窄渲染；孤例阈值；覆盖重算；scope 缺失跳过；请求尾部顺序与内容 | ✅ |
| ④ 淘汰 | 四因各一条；策略集拒绝空；人工否决立即生效；退役默认查不到；审计计数；淘汰后请求不再含该条 | ✅ |
| ⑤ 序列 | `kind=SEQUENCE` + scope + 时间窗 + 动作类型；顺序与 limit；与经验同块注入；请求含序列段 | ✅ |
| ⑥ 防注入 | untrusted 继承；良性上线带标记；指令样进隔离；开/闭标记与 `## memory` 中和；提取输入无工具句柄；隔离条目永不进请求；否决后退役 | ✅ |
| 防火墙 | memory/selection 不 import ledger；未来 evaluation 不 import memory；core 零业务名词；记忆操作前后账本事件数/时间线不变 | ✅ |
| A1 | 五个裁决型 SPI 两形态；每个裁决型 SPI 有抽象 TCK 基类且两形态实现全部通过（§8.1）；整合/召回选择是默认组合类（无 SPI 身份）；store/engine 例外明示；pilot 真 Runtime，非 mock | ✅ |

### 12.2 实测分布（2026-11-04）

| 模块 | 测试类 | 条数 |
|---|---|---|
| core（记忆相关） | `MemoryValueTest` 8 + `MemoryDependencyArchTest` 3 + `MemoryPackageLayoutTest` 3（包集合/子包单向/子包身份） | 14 |
| selection | `DefaultMemoryEngineContractTest` 10、`InMemoryMemoryStoreContractTest` 6、`TopKRecallSelectorTest` 5、`MemoryGuideSourceTest` 13、`EvictionPoliciesTest` 4、`ParallelConsumptionTest` 4、`MemoryConfigTest` 3、`MemoryContextSourceTest` 9、`MemoryRendererTest` 5、`MemoryContextSourceContractTest` 9、`SelectionMemoryArchTest` 2、`MemoryEvaluationFirewallTest` 1、`SelectionPackageLayoutTest` 3；§8.1 契约：`AdmissionPolicyContract`（继承 4）、`QuarantinePolicyContract`（继承 4）、`EvictionPolicyContract`（四类策略各 4 = 16）、`ExtractorContract`（继承 4）、`MemoryScopeResolverContract`（继承 4） | 106 |
| pilot | `RetentionMemoryTest` 12；§8.1 契约镜像（按 D-C6 不引 test-jar）：`AdmissionPolicyContract` / `QuarantinePolicyContract` / `ExtractorContract` / `EvictionPolicyContract` / `MemoryScopeResolverContract` 各 4 | 72 |
| 全反应堆 | core 350 / selection 106 / 网关 6 / pilot 72 | **534** |

0 失败/错误/跳过；全反应堆 `mvn -q test`，未用 `-pl`。selection 未引 core test-jar，自带 `SelectionContextSourceContractTest` 镜像核心来源契约（D-C6）。注释纪律由仓库级 `RepoCommentDisciplineTest`（core，2 条，扫全仓库四模块）执法——D45 那类“整轮只补机制、忘补注释”的返工从评审问题变成构建红灯（D47）。

### 12.3 证据强度分级（诚实标注）

| 结论 | 强度 | 依据 |
|---|---|---|
| 六件机制可装配、可触发 | **已验证** | D38 12 条真 Runtime |
| 记忆零账本事件/零 import | **已验证** | ArchTest + 时间线断言 |
| 写路径 append-only/CAS 语义 | **已验证** | 契约测试 + 并发/冲突用例 |
| 默认选择器确定性排序 | **已验证** | 单测 |
| 语义召回质量 | **未验证/不宣称** | 无向量/LLM 实现 |
| 生产并发性能 | **未验证** | Q-C8；只测调用关系与串行语义 |
| 序列生产结果提取 | **未验证** | 结果端口未接（C11） |
| 紧预算逐条存活 | **不支持** | 整块裁剪（Q-C9） |
| 评估不读记忆 | **N/A + 前向守卫** | 无 evaluation 包 |

## 13. 开放问题、边界与风险

| 编号 | 问题 | 当前状态 | 影响/下一步 |
|---|---|---|---|
| Q-C7 | 隔离区人工放行/否决入口 | 引擎 `release` / `veto` 已就位；无 UI | 入口归业务；M4 可做收件箱 |
| Q-C8 | 并发召回/整合 | 串行语义；无压力证明 | 多会话共享 store 时需评估 CAS 冲突率与扫描成本 |
| Q-C9 | 来源级整块裁剪 | 已登记；单来源 | 逐条 priority 裁剪需 core 支持多贡献（M4） |
| Q-C10 | 参数不从账本校准 | 已裁决 | 校准回路归评估/调优侧；当前靠业务注入 |
| Q-C11 | 时间衰减是阈值退役而非连续降权；无重验证入口 | **M3-C 实现如实登记** | 若业务要“渐进降权/复验续命”，需新增策略与写入口；不影响 M3-C 机制合同 |
| Q-C5 | 容量/TTL 淘汰 | 未做 | 无长驻会话证据前不引入（沿用 defense 裁决） |
| 序列结果端口 | 触达历史无结果 | 未接 | 业务补“尝试/结果”登记；当前只验查询/注入形状 |
| 种子写入 | 宿主可信种子直写 append | 已裁决 | 生产业务写入必须走 `ingest`；不得把种子路径当写入通道 |
| 评估防火墙 | 无 evaluation 包 | N/A + 前向守卫 | `MemoryEvaluationFirewallTest` 包存在即禁止 import memory |
| 默认策略安全强度 | 隔离是启发式 | 已知 | 需业务按域补标记；release 后仍需指南/标记防线 |

**未闭合的架构风险：**

1. **单来源整块裁剪：** 紧预算下“最该保留的窄经验”可能一起消失；这是装配器语义与记忆语义的接缝，M3-C 不修。
2. **时间衰减的一刀切：** 默认 30 天到点退役，若宿主不复验，长期经验会集体消失；生产需接入复验/整合写回，否则应调大半衰期。
3. **隔离区无消费入口：** `QUARANTINED` 条目默认不可召回，但没有人工界面/流程消费它；长期会积累不可见条目（存储可查，业务不可见）。
4. **topK 是每请求上限：** 经验 + 每个序列动作各自 topK，整块注入量可能显著大于 5；评审预算时按“请求数×topK”估算，不要按 5 条估算。
5. **pilot 单消费者：** 目前只有挽留 pilot 承担 D38；样本设计禁止把挽留词汇写进 core（ArchTest 执法），但“单业务能否代表跨业务”仍是样本风险。

## 14. 明确不做（M3-C 边界）

- **不接向量库/embedding/远程记忆服务：** `MemoryStore` 是 SPI，远程实现归后续 selection 适配器/integrations。
- **不实现 LLM 提取器/LLM 选择器：** 只留 SPI；未来实现必须继承“提取输入无工具句柄”的最小工具约束。
- **不做隔离区 UI/人工否决入口：** 引擎接口 + 默认策略已就位，入口归业务。
- **不做并发整合执行器/后台淘汰线程：** 同步、调用方驱动；Q-C8。
- **不做运行时自动提取钩子：** 宿主在任务结束后调用 `ingest`；记忆不订阅 runtime 事件。
- **不做语义相似召回/相关性评分：** 确定性排序；`text` 字段只留形状。
- **不做逐条预算裁剪：** 单来源整块裁剪；Q-C9/M4。
- **不做记忆写账本/评估读记忆：** 防火墙是本组件的第一原则，不因便利开洞。
- **不修改 retrian-harness、不宣称挽留生产接入：** JDK8/21 运行时不可合并；pilot 是装配样本。
- **不做第五种淘汰因/自定义原因枚举：** 四因是跨业务稳定分类；业务扩展通过策略与信号，不改 core 枚举。

## 15. 施工记录与变更

### 15.1 M3-C 施工关闭（D42，2026-11-04）

> （注：部分内容由豆包 AI 生成）