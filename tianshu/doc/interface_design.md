# 15.framework
## 15.1c 接口设计：SPI 形状、事件 schema 与配置面

本节写框架与业务**真正握手的那一层**：15.0b 裁决装什么、15.1a 裁决为什么做、15.1b 裁决追着什么。但“框架接管复杂度”这句话，业务工程师在代码里能看见的只有三个东西：它要实现的接口、框架写进账本的事件、以及它能调配的配置。这三样就是接口设计的全部地盘。

本节不是设计稿，是事后提炼；素材是 M0–M4 已交付并验收的代码（2026–11，786 测试全绿，D64 基线），不是纸面 API 草案。因此它有两个别的节没有的职责：一是把代码里反复出现的形状规律归纳成可复用的接口口味；二是登记代码与工程文档的漂移——TRD 是设计承诺，代码是交付事实，两者不一致处如实标出，不替任何一方圆场。

分脉：机制原理回指 b 系列（不重述）；职责归属回指 15.1b（不改合同）；连组件的接口细节在 TRD（本节只做跨组件的形状比较与共性提炼）；本节增量是**四条接口口律、七个 SPI 的形状表、事件 schema 的演进规则、配置面的三层实况、十二问检查单**。

### 15.1c.1 定义合同：接口级设计是什么

> 接口级设计 = 把“谁该管什么”（15.1b 的归属合同）翻译成“业务编译器能看见的形状”——类型、字段、默认值、执法点。它不发明机制，只决定机制以什么姿势与业务接触，以及业务违反约定时在哪一层被拦下。

接口值得单立一节，三个理由都由实践给出：
1. 合同只有翻译成形状才可执行；15.1b 的渗漏闸门这段代码在哪一层——接口（包边界、SPI 归属）是那道清晰的物理答案｜记忆选型拆包后 `MemoryPackageLayoutTest` 强制子包单向、机制互不引用（TRD 行 6A）
2. 接口的默认值就是框架的立场；缺省宽松=防堵塞业务自辨；缺省保守=业务必须显式申请重检｜`ToolSemantics.UNDECLARED` 全 false，`ToolGrant.UNSPECIFIED` 按语义收窄
3. 接口是最贵的返工面；改一个字段要动全部调用站与兼容构造——比改实现贵一个数量级｜D64 加理由：红门先输出 20 个生产调用站（18 个旧 deny 工厂 + 2 个单参人构造），这个迁移后才转绿

本节承诺回答的五个问题：

| 承诺回答的问题 | 所在节 |
|---|---|
| 接口设计到底设计什么？ | 四条接口口律 + 四类接口地图｜15.1c.1 |
| 业务实现面长什么样？ | 七个 SPI 的形状、缺省、执法点、不足；缺省接口登记｜15.1c.2 |
| 事实面长什么样？ | 信封字段、24 类事件目录、payload 键、九个 schema 版本的演进规则｜15.1c.3 |
| 配置面长什么样？ | 三层落地度 + TRD §7 八域实况｜15.1c.4 |
| 这些形状凭什么可信？ | 六个实践回样本 + 十二问检查单｜15.1c.5 / .6 |

术语卡（先定义后使用；已有的回指，本节新造仅两个）：

| 术语 | 一句话指称 | 展开在 |
|---|---|---|
| **接口级设计** | 归属合同的形状化：类型 / 字段 / 默认值 / 执法点 | 本节 |
| **形状执法** | 用类型系统、构造器、枚举、门禁测试挡住违约形态—能机械化的不靠注释与 review | 15.1c.1 |
| **双读者（复用）** | 同一能力面对两类消费者输出两个面：模型读教学词汇、框架读机器词汇 | 5.1b；本节用 |
| **缺省即防守** | 业务不声明时框架按最危险处理；宽松必须显式申请 | 15.1c.1 |
| **开放码（新造）** | 词表由生产方自命名、框架只执法格式的“开放枚举”——封闭枚举装不下业务原因时的替代物 | 15.1c.5 (D64) |
| **契约测试（TCK，复用）** | 一个抽象测试套件，所有可替换后端实现必须通过才算实现 | 15.1c.2 (LedgerStore) |

**四条接口口律**（每条都在代码里至少有两个独立实例—不是个别品味，是反复收敛）：

| 口律 | 违反的失败形态 | 代码锚点（同律的多个实例） |
|---|---|---|
| 1 | 形状执法优先于文档纪律｜注释写“必须”，实现 typo 静默入账；review 漏一次即事故｜`ToolSemantics` 五布尔位置构造不可达（包私有 impl 收窄构造器）；`GateDecision` deny 缺 字段期；`ToolError` 四件任一空白即抛；`PayloadKeys` 常量消灭拼写键；`ContextBudget` 账户之和构造期校验 |
| 2 | 缺省即保守｜声明得到最宽松默认—防线的第一道闸门人记得关｜`ToolSemantics.UNDECLARED` 全 false；`ToolGrant.UNSPECIFIED` 只读放行其余 ASK；`ApprovalDecider` 通道不可达—整批 deny；`SandboxBackend` 可用性不可降为默认 |
| 3 | 双读者分离｜教学词汇 vs 机器词汇（改一句文案即改策略）；机器词汇汇进模型投影（喂 token 且进内部）｜`Tool` 教学词汇 vs 机器词汇；`ToolResult` 的 render vs value；`ToolRejection.reason` 只入不返回；`GateDecision.reason`（给模型）vs `reasonCode`（给审计） |
| 4 | 可选演进只增不减｜每加一字段就升级，消费方要升级；或静默改语义，旧消费方解出错误事实｜`GateDecision` 三/四/五参并存；`LedgerEvent` 多兼容构造；新事件类型开版、可选键单独不开放（D41/D64）；`Decision.Denied` 单参兼容构造 |

```mermaid
flowchart TB
    subgraph BIZ["业务侧（只面向形状）"]
        IMPL["实现面<br/>Tool、ApprovalDecider、ContextSource、ModelAdapter"]
        CONF["配置面<br/>类型化对象、装配式组合、未落地地域"]
        READ["消费面<br/>账本投影只读"]
    end
    subgraph FW["框架侧"]
        SPI["实现面 SPI<br/>调用时序 / 生命周期 / fail-closed 执法"]
        ADJ["裁决面<br/>GateDecision 五字段、Decision 两类答复"]
        FACT["事实面<br/>LedgerEvent 信封、24 类事件、payload 键"]
    end
    IMPL -->|"实现（封闭）"| SPI
    SPI -->|"发起裁决（ask）"| ADJ
    ADJ -->|"答复回灌（allow/deny/改参）"| SPI
    CONF -->|"装配（显式）"| SPI
    SPI -->|"emit 事实"| FACT
    FACT -->|"只读派生"| READ

    style FACT fill:#c8e6c9,stroke:#43a047,color:#000
    style SPI fill:#c8e6c9,stroke:#43a047,color:#000
    style ADJ fill:#bbdefb,stroke:#1976d2,color:#000
    style CONF fill:#fff9c4,stroke:#fdd835,color:#000
    style BIZ fill:#e0e0e0,stroke:#9e9e9e,color:#000
```

> 图 15-1c①：四类接口地图—绿=框架独占并执法；蓝=裁决面（业务有参与，但结果必须过框架的 fail-closed 语义）；黄=配置面（业务显式给）；灰=业务侧。箭头只有三个合法方向：业务→框架（实现/配置）、框架→账本（事实）、账本→业务（只读投影）——没有“业务直写事实”的箭头，这是 append-only 的接口级表达。

### 15.1c.2 实现面：七个 SPI 的形状

七个 SPI 用同一列读：业务要写什么、框架保证什么、不声明会怎样、违反在哪被拦、实践改过什么。**口律用法机制单元五问；源码在哪（本节指组件组 TRD）、意图、收益、不足、对我们设计新接口的启示—不足强制填满，没有“都挺好”。**

| SPI | 业务要写的面（形状要点） | 缺省行为 | 执法点 | 实践修正与不足 |
|---|---|---|---|---|
| **Tool** | `name` / `description` / `argsType` / `execute`；可选 `inputSchemaJson` / `searchHint` / `semantics(args)` / `staticSemantics()` | `staticSemantics()=UNDECLARED`（全 false）；schema 从 `argsType` 派生｜`Toolkit` 重注册防御；注释 tier 描述注册期捆绑；`SchemaValidator` 三分类；`ErrorFeedbackLinter` 兜底 | 注入期；D57 错误四件归为 `ToolError` 构造期、不是 `execute` 同步阻塞，异步工具形态尚未纳入；“语义只升不降”无法在类型上表达，靠约定 + 管线洗法 | 修正：Q-45 后工具结果三轨（render/value/injection）；`ToolError` 四件任一空白构造期抛；`PayloadKeys` 常量消灭拼写；`ContextBudget` 账户之和构造期校验 |
| **Gate / ApprovalDecider / Guard** | Gate 由框架实现（`LadderGate` + 有序阶段列表）；业务只实现 `ApprovalDecider.decide(List<DecisionRequest>)`；`AllowAllGate`（M1 直通）必须显式装填；人裁缺省/异常/返回 null 一概推 deny｜`GateDecision` 构造期：deny 必带非空 remedy；`Decision.Denied` 构造期同样；`Guard` monotonic 不可被后判断推翻 | 修正：D36 答复 `gate/answered` 与 `gate/decided` 分离；D64 理由包；不足：ask 不是异步，待并发一批一起等；人裁通道故障保底 deny 依然稳健安全 |
| **ModelAdapter** | `descriptor()` + 阻塞 `stream` / `handler`，只回调 `onChunk` / `onError`，不聚合｜无缺省实现—不装配适配器跑不起来｜适配器不得集合阻塞（累积归约 core）；`ModelRequest` 构造期校验参数；Q-45 把 `tool_calls` 从文本改为结构化字段（`ChatMessage.ToolCall` / `toolCallId`） | 不足：只接一家真网关；M0 实现内部非流式；能力数据没量化；`AdapterDescriptor` 只有 provider/model 两串 |
| **ContextSource** | `name()` + `slot()` + `contribute(request)`；可选 `contributeDegraded()`；降级缺省返回空贡献（允许省略）｜`ContextContribution` 内容 null 归一空；来源名唯一；槽位封闭枚举（稳定字段/位置/标记的唯一真值）；`priority` 只服务决策不决定注入顺序｜修正：M3-B 把来源清单与估算写入 `context/assembled`；C3 注入走 `ToolResult.Injection` 而非 render；不足：槽位封闭枚举，业务不能新增槽位（有意—请在生产预算账户与注入标记）；序列召回结果端口未接（M3 边界） |
| **LedgerStore** | `append(event)` + `readSession` + `maxSeq` + `close`｜接口上没有 delete 和 update｜无缺省实现；实现必须过 `LedgerStoreTest`；`append` 按 eventId 等；读取严格按 seq 排序；存储故障 fail-loud 不静默丢弃｜不足：无流式 `readSession` 全量；单写假设（并发写语义未定义）；优点可借鉴：`append-only` 不暴露文档修改，靠接口上没有那个方法维持 |
| **ExtensionRegistry** | 业务调用 `register(descriptor, tool)` / `invalidate(id, reason)`；描述符四元组 `id/kind/name/version`；空表：`name` 空白回滚 id、`version` null 归空 | 构造期归一｜原子注册+回滚；重名即抛；失败 FIFO；卸载是“声明失效+账本停留”，不是物理撤销；不足：无 Plugin 装载器；Skill 装载器独立在 selection（`SkillCatalog` / `SkillToolFoot`）；单元集成测试含 `SkillLoadE2ETest` 6 条，2026–11–05 交付、D65 追关闭 M40 Skill 半边；MCP 连接的资源回收要扩展自己 `close` |
| **InterventionPort** | `InterventionPolicy` + `submit(InterventionRequest)` + `InterventionReceipt`（Accepted/Duplicate/Rejected 三态）；策略 `apply(request, view)`-Admit（effective/Reject/code, reason）；可升、可降、可拒收｜不装收件箱就是 `TaskContext.inbox=null`；整条干预不预存在；不注入策略—`submit` 失败归 Rejected；`received` / `resolved` 1:1 配对且 `resolved` 先于任务终态；策略额外执行、不得阻塞 I/O、码不合用户内容｜修正（v1.0, 2026–11–07）：只三边不重工具中断（Q-R3）；策略改档预留 `requestedPriority`；在飞 NOW 降级记 `degraded`；不足：收件箱只在持有任务的进程内有效，跨进程路由由未做（Q-12）；通道适配层（HTTP/IN）无实现样本；真假关效果 A/B 为本轮，本次未跑 |

> `Tool` 的形状值得单独展开——它是业务最常实现的接口，也是“双读者”最完整的样本：

| 面 | 成员 | 语义 | 缺省 | 执法 |
|---|---|---|---|---|
| 教学词汇（模型投影） | `name` / `description` / `inputSchemaJson` / `searchHint` | 模型对工具的全部信念来源；描述被注册期扫描；schema 默认从 record 派生、显式覆写永远赢 | 无 |
| 机器词汇（不进投影） | `staticSemantics()` / `semantics(args)` | 调度器（并发组/超时）与守门人（Gate）的全部决策输入｜`UNDECLARED` 全 false；args 级只能向上隐缩，执法在线程 |
| 语义五布尔 | `declared/readOnly/concurrencySafe/interruptible/requiresApproval` | 五维独立声明，不引入枚举梯度；位置构造公开不可达；`declared` 连锁构造器强位置 |
| 结果三轨 | `render`（给模型）、`value`（给控制器）、`injection`（独立 USER 消息） | 值/呈现分离；注入不参与塑形、不占工具输出预算；失败结果带注入构造期校验；`value` 可为 null（纯文本工具合） |

裁决面的形状（业务唯一要碰的是 `ApprovalDecider`，但读懂 `GateDecision` 才知道框架承诺了什么）：

| 类型 | 形状 | 关键不变量 |
|---|---|---|
| `GateDecision` | `by`, `verdict`, `remedy`, `stage`, `reasonCode` 五字段｜`by/verdict` 非空；deny 必带非空 remedy；ask 空 remedy 归一 `"approval required"`；`stage` 可 null（M1 直通无门段位）；`reasonCode` 可 null（未归类）且非空须匹配格式 |
| `Decision` | sealed：`Allowed(args)`（`args=null` 不修改） / `Denied(message, reasonCode)`；改参调用必须重走管线①–⑥（人裁不能免校验）；deny 必带 message；采纳情况从类型推导，不另立字段 |
| `ApprovalDecider` | `List<Decision> decide(AdjudicationRequest)` — 整批逐条回答｜缺省=该键 deny；多答忽略；抛弃带 null/整批 deny；拒绝以 `Decision.Denied` 回，永不循环 |

**缺省的接口——比已存在的接口更能说明设计纪律。四个“文档承诺与代码实现对不上”的名目，性质各不相同，不能混为一谈：**

| 名目 | 文档承诺 | 代码实况 | 性质与处理 |
|---|---|---|---|
| `Hook` | TRD §6 列为业务 SPI（原记 M1 总线上线） | `core.io.tianshu.hook.Hook` + 六节点事件 SPI；`[components/hook.md]`（trd/components/hook.md）v0.5｜欠账已偿还（D-H2, 2026–11–06）；D65 改记“占位未交付”→D-H1-D-H10 立项→六步交付；`HookBusTest` / `HookRuntimeWiringTest` / `HookPreToolUseWiringTest` / `RetentionReplyGuardHookTest` 全绿；Q-03 由测试执法 |
| `ModelProvider` | 15.1b 两处写作 `ModelProvider` SPI | 实际名 `ModelAdapter`｜命名漂移；设计与实现自演化；D65 已回修 15.1b 两处为代码名 |
| `CapabilityMatrix` | TRD 与 15.1b 的“能力矩阵/档位协商” | 仅 `ModelAdapter` Javadoc 提及，无类型｜承诺未兑现；`AdapterDescriptor` 只有 provider/model 两串，能力数据没做 |
| `SandboxBackend` | “沙箱 SPI 占位” | 空接口，零方法｜有意留白：无消费样本不立签名—与 Hook 的“承诺未兑现”性质相反，是纪律不是欠账 |

这张表给出一条判据：**空接口可以是设计，缺省的接口只能是欠账——区别在于是否有消费样本，以及是否把“不立”写成了决定**。`SandboxBackend` 的 Javadoc 明确写“只立名与职责一句话，不立任何方法签名”，这是决定；Hook 原写“占位（M1 总线上线）”是承诺，D65 改为“占位未交付、Q-03 顺延”后，至少不再伪装成即将兑现的承诺—它仍是欠账，只是账目自诚实了。2026–11–06 D-H1-D-H10 立项并六步交付后，这笔欠账已偿还：接口与总线在 core 落地，`pilot-retention` 有真实消费样本（`RetentionReplyGuard`）；判据依然成立—缺省接口先补消费样本与合同，再施工。

### 15.1c.3 事实面：事件 schema 长什么样

**信封**：TRD §5A 冻结 8 字段，代码实现为 10——两个后来者都是“事后补建不了”的事实，因此进信封：

| 字段 | 作用 | 缺了会怎样 |
|---|---|---|
| `schemaVersion` | 信封格式版本（当前 9；恢复组件只接受 ≥9 的账本，见 15.1c.3 版本表） | 跨版本重放无从判定兼容 |
| `agentId` | 跨会话记忆的实体级聚合键（D13.2） | 跨会话事实无处安放，事后无法补建 |
| `seq` | 会话内连续编号；崩溃后断链检测失去依据 |
| `eventId` | 全局唯一 | 幂等重放去重失效 |
| `sessionId` / `taskId` | 会话/任务归属 | 投影无法按 task 订阅，多任务并行视图失去底座 |
| `type` | 类型化事件名（枚举 + `wireName`） | 目录即契约，缺了无法演进 |
| `timestamp` | 注入 Clock 产生 | 时间线不可信（测试不可重放） |
| `payload` | 按 type 定义的载荷，构造期保存防拷贝 | 外部篡改即已入账事实 |
| `metadata` | 保留字段，框架不解释 | 业务自定义审计信息无处安放 |

**类型目录：24 类（按 `DomainEvent` 枚举常量计量）；早期目录把 `task/completed` / `task/aborted` 并作一类，故曾记 15/18/19 类。D65 已把 TRD §5A 回写为 20 类，并补 v1–v5 演进；Hook v0.5（D-H2, 2026–11–06）新增 hook 2 类；干预 v1.0（2026–11–07）补 `intervention/received` / `intervention/resolved` 第 2 类；恢复组件（D84, 2026–11–09）新增 `task/resumed` 第 1 类，`schemaVersion` 升 9。按域分：**

| 域 | 事件 | 计数 |
|---|---|---|
| `task` | `task/started`、`task/completed`、`task/aborted`、`task/resumed` | 4（`task/resumed` 为恢复组件的续跑事实，v9） |
| `turn` | `turn/started`、`turn/ended` | 2 |
| `context` | `context/assembled`、`context/compacted`、`context/injected` | 3 |
| `model` | `model/requested`、`model/response`、`model/error` | 3 |
| `tool` | `tool/validated`、`tool/executed`、`tool/skipped` | 3 |
| `gate` | `gate/asked`、`gate/answered`、`gate/decided` | 3 |
| `extension` | `extension/registered`、`extension/invalidated` | 2 |
| `hook` | `hook/invoked`、`hook/result` | 2 |
| `intervention` | `intervention/received`、`intervention/resolved` | 2（2026–11–07 已实装，成对发射） |

**三条不变式与它们的执法点：**

| 不变式 | 违反后果 | 执法点 |
|---|---|---|
| `append-only` | 事后改事实=审计失去意义 | `LedgerStore` 接口无 delete/update；payload 构造期保存拷贝 + 不可变视图 |
| `seq` 连续 | 静默抛会丢事件而无人知 | `Ledger` 分配 seq；replay 断链 fail-loud 上报 |
| 崩溃闭合 | `resume` 尾部无终态永远记“进行中” | `resume` 发现尾部无终态→合成 `task/aborted {cause:"crash"}` |

**payload 的代码面执法——不是“文档里有个表”，而是三个机械装置：**
1. 键名常量化：`PayloadKeys` 全常量，编译期一致性测试扫打；键名 typo 从“静默同义双键”变为编译期找不到符号。
2. 必须锚链枚举：`DomainEvent` 构造时携带必填键，`Ledger.emit` 统一校验键锚即抛—schema 表格与代码是同一张表的两个视图。特例走 override：`gate/asked` 的 `calls` 还要求非空数组（空数组的主询访问，审计不可解释）。
3. 目录双向相等：`LedgerCatalogConsistencyTest` 断言枚举与 `ledger.md` §3.2 事件目录双向相等—多一个、少一个、改名都红。

**schema 版本演进规则（七个版本，一条判据）：**

| 版本 | 触发 | 变更 | 规则应用 |
|---|---|---|---|
| M0 | 最小集 | — | — |
| v1 | D36 | 新增 `gate/answered` | **新事件类型→升版** |
| v2 | M3-B | `context/compacted` 实装；`context/assembled` 的 `sources/totalTokens` 升必填；`tool/executed` 的 `args` 升必填 | **改必填语义→升版** |
| v3 | D53/C1 | 新增 `extension/registered` / `extension/invalidated`；`tool/executed` 加可选 `extension` | 新事件升版；同一版内可选键不单独升 |
| v4 | D-C3-B | 新增 `context/injected` | 新事件升版 |
| v5 | D-H1-D-H2（Hook v0.5） | 新增 `hook/invoked` / `hook/result`；`context/injected.tool` 由必填放宽为可选 | 新事件升版；同一版内放宽必填不单独升版 |
| v6 | 干预 v1.0（2026–11–07） | 新增 `intervention/received` / `intervention/resolved`；由占位补为四项必填；`ToolSkipCause` 替换 `cause` 对 `AbortCause` 的借用（wire 值不变）；`Ledger.emit` 同步化；新事件+改必填升版；纯实现机制（emit 同步）不单独升版 |
| v7 | D68（模型 I/O 入账） | `model/requested` 的 `system/messages/tools` 等五键升必填；`model/response` 补 `toolCalls` 必填 | **改必填语义→升版**（账本要能回答“第 N 轮模型看到了什么、说了什么”） |
| v9 | 恢复组件（D84, 2026–11–09） | 新增 `task/resumed`；`context/assembled` 加 `historyStart` / `tailMessages` / `baseSystem`（检查点切分）；`tool/validated` / `gate/decided` / `tool/executed` / `tool/skipped` 的 `callId` / `callIndex` 等升必填；`context/compacted` 加 `turnNo` | 新事件+改必填→升版；**v8 及更早版本拒绝继续跑（`SCHEMA_TOOL_OLD` fail-loud，只可诊断不可继续）** |

> 判据一句话：加可选键是加法，新事件与改必填是改契约—加法不升版，改契约才升版（D41 先例，D64 复用）。与之配套的消费纪律：开放码表（如 `reason`）遇到未知值不得当错误丢弃—D64 已写进 `ledger.md` §3.3。

```mermaid
flowchart LR
    RT["Runtime"]-->emit["emit(type, payload)"] --> CHK["DomainEvent.requirePayload<br/>必须填执法"]
    CHK --> ENV["Ledger<br/>seq/eventId/timestamp/schemaVersion"]
    ENV --> ST["LedgerStore.append<br/>eventId 幂等"]
    ST --> PRJ["投影<br/>审计 · OTLP · UT"]
    ST --> REP["replay<br/>断链检测 · 续跑"]
    CRASH["进程崩溃"] -->|"尾部无终态"| SYN["合成 task/aborted<br/>cause=crash"]
    SYN --> ST

    style ST fill:#c8e6c9,stroke:#43a047,color:#000
    style ENV fill:#c8e6c9,stroke:#43a047,color:#000
    style PRJ fill:#e0e0e0,stroke:#9e9e9e,color:#000
    style REP fill:#e0e0e0,stroke:#9e9e9e,color:#000
```

> 图 15-1c②：事实面只有一条写入路径—校验→落库；两个消费方向分账：投影允许丢（可重建），replay 不允许丢（续跑的唯一依据）。崩溃闭合不在写入路径上，在读/重放路径补—尾部无终态才合成中止事实。

### 15.1c.4 配置面：三种现实层，不是一张表

TRD §7 列了八个配置域，读起来像同一类东西；代码实况是**三种性质完全不同的配置面**，混在一张表里讨论会得出错误结论（“八域都还没做完”或“八域都差不多了”都不对）：

| 层 | 形态 | 实例 | 接口特征 |
|---|---|---|---|
| **A 类型化配置对象** | 名字不可变 record + 缺省工厂 + 自检 + `withX` 新件 | `RuntimeOptions`（六拨盘）、`ContextBudget`（六账户）、`MemoryConfig`（四参数）、`AutonomyLevel`（授权枚举） | 非组合装配附件；默认值带出；`combineWith` 只覆盖显式项 |
| **B 装配式组合** | 没有独立配置类型，**组合即配** | `Toolkit` 注册三个 tier；`LadderGate.standard(List<GateStage>)`；`AgentRuntime.builder()` 注入 gate/decider/sources/compactor/extensions；配置的正确性由顺序与类型保证；程序即顺序（`GateStageId`） | 没有默认或单条记录；runtime / tuning / 工具治理｜无类型就无 fail-closed 落点—写不出形状，只能写缺口。干预期已离开 C 层（`trd/components/intervention.md` trd/v0.3.14（2026–11–08 收官，Sp-58）—判卷设施在 `selection.io.tianshu.evaluation`，业务内容与组合根在 `pilot-retention`（装配即配置） |
| **C 未落地地域** | 只有设计承诺或事件占位 | `modelRouting`、`tuningLoop`、`toolGovernance` | 无独立配置类型；装配即配置；JUDGE 维度（针对性/擦边红线）待 pilot 1.1 校准接入；Langfuse 远端超标 integrations |

**TRD §7 八域的实况（A/B/C 对应上表）：**

| 配置域 | 层 | 代码落点 | 缺口 |
|---|---|---|---|
| `memoryPolicy` | B（参数） | `MemoryConfig`；`selection/memory` 六件机制；三范式（全程 LLM/工具化/投影） | 没有切换入口—只落了一套机制 |
| `toolGovernance` | C | 只有 `ToolSearchHint()` 提示位；检索制/预算制未做 |
| `adjudicationProfile` | B | `LadderGate.standard(stages)` + `GateStageId` 七段；无独立配置类型；段序由枚举声明顺序承载 |
| `interventionScheme` | B | `InterventionScheme`（core `runtime`）+ `InterventionPort`（core `intervention`）；`InterventionPolicy` 构造注入；`TaskContext.inbox` 携带｜（2026–11–07）策略默认 identity，业务规则在 `pilot`（`RetentionInterventionPolicy`）；通道适配器仍缺一端口在、实现样本只有进程内 |
| `modelRouting` | C | `ModelAdapter` 按用途路由未落地 |
| `autonomyProfile` | A | `AutonomyLevel` + `ToolGrant`（AUTO/ASK/HIDDEN/UNSPECIFIED）；配置有了，。 |
| `evaluationProfile` | B（装配组合） | `RetentionEvaluationWiring`（七部件构建固定、`SamplingPlan` 唯一来源）；设施在 `io.tianshu.evaluation`（judge/calibration/rubric/archive/sampler/spot-check/export） | 无独立配置类型（装配即配置） |
| `tuningLoop` | C | 循环设施未落地 |

另有一类不在 §7 里的运行参数（`RuntimeOptions`、`ContextBudget`）：它们是“一次 run 怎么跑”，不是“选哪个机制”，两类配置的判据来源不同，不该合成一张表。

已落地部分沉淀出五条配置纪律：

| # | 纪律 | 代码证据 |
|---|---|---|
| 1 | **默认值必须带出** | 初值不是品味，是某个证据的数值化｜`RuntimeOptions` 六个拨盘各带出（Q-R1 初值/p99 校准/7.5b.3 提额上限/D62 Retry-After 上限） |
| 2 | **非法组合在装配期炸** | 不拖到第 100 次调用｜`RuntimeOptions` 帽 `ceiling`；`ContextBudget` 账户和窗口；`MemoryConfig` 参数全正 |
| 3 | **配置不可变，改配置返回新件** | `withX` 系列；`AutonomyLevel` 构造期 `Map.copyOf`（装配后被外部改表=改权限） |
| 4 | **业务只覆盖想改的项** | `MemoryConfig.combineWith()`：只应用显式设置（非 null）的字段 |
| 5 | **没有消费样本不立配置类型** | 一般配置比没有更好｜`SandboxBackend` 零方法；C 层三域宁可缺着，不造空 schema |

> “不设最优默认”与“必须给可运行默认”的张力（TRD §7 要求判据，`defaults()` 又必须能跑）：解在措辞之外—`defaults()` 是起步值≠不是推荐值；判据写在配置旁边（Javadoc 的出处），而不在默认值本身。已落地的 A 层把出处写进了 Javadoc；C 层连“旁边”都还没有，所以现在谈“默认值”就是谈想象。

```mermaid
flowchart TB
    subgraph A["A 类型化配置对象（已落地）"]
        A1["RuntimeOptions 六拨盘"]
        A2["ContextBudget 六账户"]
        A3["MemoryConfig 四参数"]
        A4["AutonomyLevel 授权表"]
    end
    subgraph B["B 装配式组合（已落地）"]
        B1["Toolkit 三 tier 注册"]
        B2["LadderGate.standard(段列表)"]
        B3["AgentRuntime.builder() 注入"]
        B4["InterventionInbox + Policy 构造注入"]
        B5["RetentionEvaluationWiring 组合根"]
    end
    subgraph C["C 未落地地域（只有承诺/事件位）"]
        C1["modelRouting"]
        C2["tuningLoop"]
        C3["toolGovernance"]
    end
    B --> A
    A -->|"装配进 Runtime"| RT["AgentRuntime"]
    B -->|"装配进 Runtime"| RT
    C -->|"无类型可装配"| RT

    style A fill:#c8e6c9,stroke:#43a047,color:#000
    style B fill:#fff9c4,stroke:#fdd835,color:#000
    style C fill:#e0e0e0,stroke:#9e9e9e,color:#000
    style RT fill:#c8e6c9,stroke:#43a047,color:#000
```

> 图 15-1c③：配置面三层—绿=A 类型化（自检/缺省/不可变）；黄=B 装配式（组合即配置）；灰=C 未落地（虚线=无处安放）。三层不是完成度阶梯，是三种不同性质：A 靠自稳，B 靠类型与顺序，C 连判据都还没写。

### 15.1c.5 实践回传：接口被真实打验的六个样本

这一节是 15.3b 回修回路在接口层的账。每个样本给出三件事：**什么触发了改动、接口怎么改、沉淀出哪条可复用判据**。判据是本节对下一批接口的真正交付物。

| # | 触发样本 | 接口改动 | 可复用判据 |
|---|---|---|---|
| 1 | Q-Q5 真网关类 | M0 把 `tool_calls` 拼进文本塞进 content，第三轮起模型开始模仿这段文本，任务收不了局｜`ModelRequest.ChatMessage` 增加 `toolCalls` / `toolCallId` 结构化字段；方言归化适配器｜合进模型上下文的数据，必须按“模型会模仿它”的形态设计——文本化与结构化不是风格选择，是行为差异 |
| 2 | Q36 | 人裁“答与否”挤在一个事件里，答复了但终裁失败时无法区分｜新增 `gate/answered`（答复事实），`gate/decided` 保持用同格一条终裁｜一个事实一个问题；两种真值不能共用一个事件+合并事件一张表，换来事后拆不开 |
| 3 | D41/D64 | 新增可选字段时是否升 schema 版本｜可选键可单独不升版（`gate/decided.reason` 复用 `PayloadKeys.REASON`）；加可选键是加法，改必填语义是演进；改语义不滚动通知各方｜开放码表的文案不能当统计量——审计维度必须稳定，开放码是封闭枚举装不下业务原因时的解法 |
| 4 | D57-D60 | 错误反馈四件（路径/原因/合法值/出路）起初靠运行期 Linter 检查｜新增 `ToolError` record，四件任一空白构造期抛；Linter 退为门生兜底｜构造期检查是最好的，不是设计；能前移到构造期就前移；Linter 是最后的网，不是设计 |
| 5 | D64++ | `remedy` 文案随调优变化，审计按它统计则每次改文案就改统计源｜新增可选 `reasonCode`（开放码 + 格式执法），与 `remedy` 分槽｜会被调优的文案不能当统计键——审计维度必须稳定，开放码是封闭枚举装不下业务原因时的解法 |
| 6 | D36 vs D64 对照 | 前者需要一个新事件，后者一个可选键就够｜新事件只在新“事实类别”出现时立；能靠可选键承载的不立事件｜新事件是最后选项—先问现有事件+可选键能否承载；立事件的成本是永久 schema 债 |

六个样本里有四个落在同一条元判据上：**接口的改动成本不在写代码，而在迁移调用站与维持兼容**（D64 一次改动 20 个生产调用站）。所以接口设计的第一问不是“这样最优优雅吗”，是“这个形状以后改起来要动多少人”。

### 15.1c.6 接口检查单：四律的可执行版

新增一个 SPI、一个事件、一个配置项之前，过十二问。答不上来的问题就是设计还没完成的地方：

| # | 问 | 答不上来的后果 |
|---|---|---|
| 1 | 谁实现？谁调用？生命周期归谁？ | 归属错位—业务被迫管时序，框架被迫管内容 |
| 2 | 缺省行为是什么？保守还是宽松？ | 不声明得到宽松默认，防线自毁 |
| 3 | 违约形态能在编译期/构造期挡住吗？挡不住的运行期兜底在哪？ | 靠 review 记规则—漏一次即事故 |
| 4 | 这个对象有几个读者？教学词汇与机器词汇分清了吗？ | 改一句文案改了策略；或机器词汇灌进模型投影 |
| 5 | 它会被模型上下文明白吗，会、模型会模仿它的什么形态？ | Q-Q5 重演：数据格式变成提示词 |
| 6 | 它进账本吗？以哪个事件、哪些必填键？ | 事后回答不了“它当时为什么这么做” |
| 7 | 该键遇到未知值怎么办？开放词表还是封闭枚举？ | 新增合法值被老消费方当错误丢弃 |
| 8 | 这是类型化配置、装配式组合，还是根本不该配？ | 配置量：有 schema 无落点，比没有更坏 |
| 9 | 非法组合在哪炸？装配期还是运行期？ | 配置错误拖到第 100 次调用才暴露 |
| 10 | 换一个业务，这段接口还在吗？ | 15.1b 渗漏闸失守—第二个业务接入时改核心 |
| 11 | 换一个更强的模型，这段接口还在吗？ | 15.0b 双闸失守—固化的是会贬值的机制 |
| 12 | 怎么测？契约测试/一致性测试/门禁在哪？ | 没有测试的形状只是建议，不是合同 |

> 四律与检查单是同一件东西的两面：四律是**为什么**（违反会出什么事），检查单是**怎么做**（设计时逐项过）。与前序节的关系也顺理成章：第 10/11 问是 15.0b 双闸与 15.1b 渗漏闸的接口层执行版，不是新判据。

### 15.1c.7 与其他节的接口

- 给 15.1b：本节是三条业务通道（代码 SPI / 内容穿透透明/配置显式）的接口化兑现；四条接口口律是渗漏闸在形状层的延伸。**已回修一处（D65）：15.1b 两处 `ModelProvider` 已改为代码名 `ModelAdapter`**
- 给 TRD：本节是 §5A/§57 的教材侧提炼。**漂移登记与回写（D65, 2026–11–06）：原先只登记的五处已一次收口—§5A 事件目录改 20 类（按枚举常量）并补 v1–v5；Hook 标“占位未交付、Q-D3 顺延”；§57 八域加落地度列（A/B/C 等）；15.1b 两处 `ModelProvider` → `ModelAdapter`；§56C/55 改“已交付”、D65 追认关闭；M40 Skill 半边，并撤销旧表述“等新事件/schema 不变/core 等效”（实际新增 `context/injected`，schema v5、core 通用注入位）。审计口径 D-C3-1-7 逐条符合，无返工；最终基线 #786 全绿。**
- 给 b 系列：双读者回指 5.1b；结构化 `tool_calls` 与 Q-H5 回指 7.1b；缺省保守回指 12.0b fail-closed 全家福；`append-only` 与崩溃闭合回指 11.0b；事件时态命名回指编码规范 2.1。
- 给 15.3b：本节六个回传样本是“实践反哺教材”在接口层的实例——每一条都不是设计出来的，是撞出来的；接口设计的下一步演进，仍应以“新样本是否推翻本节判据”为准。

### 15.1c.8 诚实账

未做/未覆盖：
1. 本节是事后提炼，不是设计先行——四条接口口律是从已交付代码归纳的，不是演绎出来的；它们的预测力要等下一批新接口（tianshu-server、TS SDK、插件装载器）验证。七个 SPI 全部定义在 `core/selection`（integrations 只提供实现）。接口样本栈心底主：野生态的接口检验只有 MCP 适配一个实现样本，不足以支撑“生态隔离带的接口规律”。
2. 漂移登记记、回写：本节初期只登记不回写（五处），D65 已全部回写并追认 C3；“登记”与“修复”的时间差是这次的真实教训：代码先落、总线后改、中间窗口里关键记录是错的。以后同类收口应随施工完成同步更新总纲，而不是攒到下一份教材。其余未重叠项仍成立。
3. 配置重大不出形状—C 层三域没有类型、没有判据，本节只能写缺口。真正落地时，“不设最优默认”与“必须可运行”的张力会再次出现，届时按 A、4 的五条纪律与 TRD §7 的判据重新裁决。
4. 未覆盖生态模型：开放 SPI 的线程安全契约（哪些回调允许并发并被调用、状态由谁隔离）、`tianshu-server` 的 HTTP/SSE 端点形状（未施工）、TS 客户端的客户端 SDK 面（D10 延期）。虚拟线程模型下的“阻塞”等人是接口语义的一部分，但本节没有把它写成合同。
5. 事件 schema 的校验强度有隐债：`requirePayload` 只校验必须键存在，不校验类型与嵌套结构；payload 没有 JSON Schema 级执法。这是已知边界：账本是事实源，宁可在写入端保持轻检，也不引入一套会随业务膨胀的校验器。
6. 15.1b.9.3 留给 15.1c 的依赖白名单裁决，本节没有裁决—`core` 零生态依赖的依赖树白名单是构建期 CI 问题，不是接口形状问题；它归编码规范与构建门禁，归本节会制造“接口设计管构建”的错位。此处如实记为未决项。
