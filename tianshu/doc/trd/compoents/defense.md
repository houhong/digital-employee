# 组件 TRD: 防线 (LadderGate 裁决器 / ApprovalDecider 人回路 / Guard / AutonomyLevel / 沙箱 SPI 占位)
## #1. 门面（三段式）
> 版本：0.1 (2026-11)
> 里程：M2（六面墙的第四堵—安全的主战场，总纲 §10）
> 上游：【总 TRD §2.2 防线】(./TRD.md)、【§10 安全合同】(./TRD.md)、【§6 SPI 表】(./TRD.md)、【tool-pipeline.md §6 守门衔接】(tool-pipeline.md)（M1 已立的调用时序三条横切纪律—本组件是其兑现者，不是其修改者；【§15.1.b.2 职责分解】(TRD.md)、【§15.1.b framework design contract.md】。概念与边界以总纲为准，细节以本文档为准。
> 实证来源：12 章 b 系列（12.2 三个不可输入源/裁决频谱/生成程序、12.2b 审批×触发器+批量持久化×组合链、12.3 三反改写与三条元规则、12.3 命令裁决三哲学）【§2.1b 试金石 https://.../02_architecture/2.1b_core-time-layering.md】（双：可协商判断门不可协商约束）→ 切换 02 号 TRD##（L1-L4 阶梯/审批缓存只缓 pass/疲劳回退/E1-E4 对模型的直接出处）→ 换 05 号 TRD##（L1-L4 产品档位/两维成对属性+阈值）→ 研发法 37（生产动作人不能改—验收的裁决出处）。
> 深度目标：读完本文档可以调用 `tianshu-core` 的 `defense` 包与 runtime 里的 ask 暂停协议。
> 施工状态：##02 已施工验收（2026-11-03，同日完成 D34 工程加固与 13 页链路实验验收（D35））→ ##核心 ##215 测试全绿（0 failures/errors/skips；D36 后计数）；##15 条款验收全部通过（14 条自动化落盘 + 0 真链路 smoke PASS；真网关 Qwen3-235B，D36 重跑时 23 事件 seq 0-22，schema version2；偏差 D1-D18 记录施工账。D34 已敲定 D15 留存 key 业务（业务 pass 与 14 人裁决 key 均绑定会话+参数指纹）；##D36 裁决 D34 审计缺口并新增 `gate/answered`（人载真实答复即刻入账、与裁解并刷新），`gate/asked` 单条从此只表示“没人答”，schemaVersion 开 2, fail-closed 因由 human 改 rule。`GateStage` 的 ≥2 个真实业务装配验收条件在 M2 仓库内无样本（只有测试桩），保持 ##未验收##并如实登记于 §15。

## #1. 门面（三段式）
**我提供什么（LadderGate 生产裁决器（Guard 段-L0 档位门-L0.5 语义路径-L1 规则-L2 置信度-L3 可逆分档-L4 人工同构短有序列表，D23 裁决@`executorList` 的合法归“尚”的兑现）：ask 暂停协议（Runtime 侧：`GateAsked` / `gate/asked` 入脉—SUSPENDED-ApprovalDecider 阻塞→Decision 应用+线路—全链路入脉可回放）；审批缓存（只缓 pass；key=会话+任务+工具+参数指纹；L4 人裁-会话-任务×工具×参数—D34）+疲劳回退（同门同任务自动连拒 3 次强制升 L4 的门）；`Decision` / `ApprovalDecider` 人回路 SPI（rogue 返回统一为拒—fail-closed）；`AutonomyLevel` 档位（能力+档位授权开关、审批策略×工具可见性两维成对声明、投影裁剪）；`SandboxBackend` SPI 占位（接口与唯一标识，签名挂需求触发）。**

**我不做什么：不修改六段管线与调用时序（tool-pipeline.md §6.1 冻结—“M2 裁决不改管线”，本组件全部从 `ToolGate` SPI 的实现槽填内容；不截留任何 L1 规则/L2 置信度/L3 表/L4 内容内容（内容归业务与 selection 配置一体体系归集，内容归业务，换 02 同参数）；不做命令级决策（CC 式 AST/Codex 式规则引擎=selection 的 `adjudicationProfile` 表，D31 裁决；不做触发器实现（`SandboxBackend` 网关、映射 integrations，D11 裁决 2）；不额外+持久化标记记忆（08 决议：只做会话级 `CC dangerous_patterns` 检测、`gate/answered` 写入账本、撤销重定向至 `RecoveryPlan.Continue.approvals()` 重建链路内存—recovery-only，§8 的 `ApprovalDecider` 侧）。** 不做离开并发执行栈全量持久化 ##Q-Q1 已交付，D51##：`gate/asked` 全批量前置落盘在本版的【D】点，本组件只提供 `ApprovalDecider` 批形态合同—一次 `AdjudicationRequest` 含组调用请求，逐调用回答，缺省/多答一概不处理（根）。

**何时我被调用：装配生产裁决器时（§5 阶梯+§2 分簇）；实现人工审批回路时（§8 SPI 契约+仅一张卡）；配置档位放权时（§7 两维成对—线偏 L1-L4/研发红线的框架级用法）；排查“为什么被拦/为什么问了两次/为什么升人工”时（§5.2 疲劳+§5.3 疲劳）；改造 runtime ask 暂停时（§11 接线合同—施工项清单逐条可对）；评审安全合规时（§10 账本衔接—审批暂停-裁决-回执全链路入脉可回放-单框 M2 验收 3）。**

## #2. 合同：分层分簇（15.1.b.2 的组件级细化）
| 子件 | 归属 | 本文档 |
|---|---|---|
| 阶梯骨架（层序+短路组合） | Guard 段+审批缓存+疲劳回退 | ##core##（机制跨业务稳定—挽留 02 的阶梯结构是三家同构规律，D13“机制归框架”同裁决表） |
| `Decision` / `AdjudicationRequest` / `ApprovalDecider` SPI | core 裁定接口，##业务实现##（人回路桥接） | ##integrations## 桥接 HTTP | §8 |
| `AutonomyLevel` 类型+消费点（投影裁剪+L0 裁决） | ##core##；档位定义内容归业务（配置资产） | §7 |
| L1 规则清单/L2 置信度函数/L3 E-档表 | ##业务+selection##（内容资产—频控规则/门槛数值全是业务血肉） | §5.1 各层合同 |
| 档位与新装装配（`autonomyProfile` / `adjudicationProfile`） | ##selection## | §7；总纲 §7 |
| `SandboxBackend` core 占位接口，实现归 | ##integrations## | §9 |
| 审批 UI 呈现 | ##业务##（08 headless—干预通道归集框架、呈现归业务） | §8 |

**与 M1 现状的差异**（M1 只立了衔接位）：M1 的 4 阶段调用 `AllowAllGate` 直通（每次调用真入账 `gate/decided` rule/allow—时序与事件位已固定）；`GateDecision` 词汇表已含 `ask` 但按拒（M1 无人回路的近似）。M2 不是改管线—是给 SPI 的实现侧装上真裁决器、给 Runtime 装上 ask 暂停协议。M1 的三条横切纪律（缓存只缓 pass/疲劳回退/deny 永不抛弃）在本组件由“纪律”升级为“执法体”。

## #3. 概念系统（总纲 §2.2 防线域的代码面）
**术语先定义后使用**（锚点均 12.0b 术语卡）：
- `fail-closed`：防线失灵时默认拒绝而非放行；
- 单闸 `guard`：只能投否决票、后到监听者不能把拒绝翻回允许的规则；
- 裁决链路：“命令不安全—纯判断（CC AST）到纯物理 dsh 内核沙箱的一条轴，天枢 M0-M2 站”先裁决后执行（“无沙箱托底时的唯一安全档，D11 裁决 1）；
- 审批策略+沙箱策略：两个独立维度（12.2b），M2 只做审批。

| 总纲概念 | 代码面 | 一句话指称 | 包位 |
|---|---|---|---|
| `Gate` | 审批门 | `ToolGate` SPI（M1 冻结位） + `LadderGate` 实现 | 可协商判断门：`allow/deny/ask`；`tool.gate`（SPI 不动） / `defense.ladder`（新） |
| `Decision` 裁决 | `sealed Decision` | `Allowed`（可带改参） / `Denied`（必带消息） | 人对暂停批次的逐调用回答 | `defense`（根） |
| `ApprovalDecider` | SPI（业务实现） | 人回路桥接位：阻塞等人，返回 `Decision` | `defense`（根） |
| `Guard` 守卫 | `GuardStage`（final，非 SPI） | 不可协商约束段：monotonic，框架独占 | `defense.ladder` |
| `AutonomyLevel` | `ToolGrant` | `AUTO/ASK/HIDDEN` | 能力+档位授权开关 | `tool.gate`（§4.3 包位裁决表） |
| 沙箱 | `SandboxBackend` | “能做什么”的执行限制，实现归 integrations | `defense.sandbox` |

**包结构规约**：新立 `io.tianshu.defense` 顶层包（总纲 §2.2 防线域同构—分层三律：文档-代码-架构同构），`tool.gate` 保持 M1 身份（管线③衔接合同：SPI+产物+直通门）不动。D24“gate=M2 着陆场”衔接点已备好，不操作“裁决器代码必须新进 `tool.gate`—身份单一律（分层三律 2）”下，“管线衔接”与“防线裁决”是两个身份、混装即违律。`LadderGate` implements `ToolGate`，依赖方向 `defense→tool` 同构单向，向内合法。

### ##3.2 接口 A1 旁注（抽象判据的评审面—TRD §2.1 A1）
| 接口 | 实现形态① | 实现形态② | A1 判定 |
|---|---|---|---|
| `ToolGate` | `AllowAllGate`（M1 已落：直通门） | `LadderGate`（M2 生产裁决器） | ✅ 两形态，一已落地 |
| `GateStage` | 内建七段：L0/挽留 05 权限矩阵，L0.5/M0-M1 全读直通现状、L1-L4/挽留 02 阶梯 | 业务装配表：`tianshu-pilots/tianshu-pilot-retention` 三段真实装配—L1 规则（任务锚/权限/频控）、L2 置信度（E2 四信号阈值）、L3 可逆分档（E1-E4） | ✅ 校验已落；**业务装配样本=3**（pilot 模块，挽留规则移植；真 Runtime 集成测试 7 条 + 段单测 21 条，D37）；**≥2 个真实业务装配验收条件已满足**。边界：pilot 装配、非挽留生产接入（DK89/21 运行时不可合并） |
| `ApprovalDecider` | 嵌入式阻塞判定桩 | `tianshu-server` HTTP 队列桥（产品矩阵服务器形态） | △ 第二形态 M3 落实；M2 以控制台真实消费验收 |
| `SandboxBackend` | —（无） | —（无） | ❌ A1=0→并不是抽象，是占位**：只立名不立签名（Q-D4），实现面形成再立方法 |

> 这张表就是抽象度的可见账：每个接口旁注两个实现形态（TRD §2.1 A1 的评审要求）；单实现接口不设接口，无消费样本的接口不立签名。`GuardStage` 不在表内—它是 final 执法体不是扩展点（x 区），A1 不适用（不开放第二个实现）。

### ##3.1 裁决七段序（单次调用，图 D-1）
```mermaid
flowchart TB
    CALL["管线④ gate.check<br>(单次调用)"] --> GUARD["Guard 段（框架独占·不可装配剔除）<br/>G1 词汇表归一 / G2 人裁不豁免管线<br/>G3 deny 恒优先 / G4 疲劳升级不可绕"]
    GUARD -->|deny（短路-不可删）| D_REJ["deny + remedy"]
    GUARD --> L0["L0{'HIDDEN' 档位门}"]
    L0 -->|"HIDDEN（业务拍板藏人）"| L4["L4 人工"]
    L0 -->|"AUTO"| SEM["L0.5 语义路径<br/>readOnly?（管线③产物）"]
    SEM -->|"读（无副作用）"| ALLOW["ALLOW['allow']"]
    SEM -->|"写"| L1["L1 规则<br/>L1 规则门<br/>（免费·确定性·业务线规则）"]
    L1 -->|deny| REJ["deny + remedy（回腰带出路）"]
    L1 -->|pass| L2["L2 置信度门<br/>（函数计算·业务供函数）"]
    L2 -->|"低于守门门槛"| REJ
    L2 -->|"pass"| L3["L3 可逆分档<br/>（E1-E4·业务申报档位）"]
    L3 -->|"E1 可逆"| ALLOW
    L3 -->|"E2 及以上"| L4
    L4 -->|"verdict=ask（升顶）"| ASK["ASK['ask → Runtime 暂停余批<br/>（§4.2 协议）']"]
    style GUARD fill:#ffcd2,stroke:#53935,color:#000
    style ASK fill:#ffe0b2,stroke:#f8b800,color:#000
    style ALLOW fill:#c8e6c9,stroke:#43a047,color:#000
    style D_REJ fill:#ffcdd2,stroke:#e53935,color:#000
```

图 D-1：裁决七段序。短路即设计语义##（D23 裁决④）；同构短路有序列表—`deny/ask` 先到先短路，全 `allow` 才放行；Guard 段在最前且 `deny` 不可被后段翻盘（monotonic）。层序便宜在前（L0 档位查表免费）→L1 规则免费→L2 函数→L3 查表→L4 人最贵—与管线①~⑥同一条排序律。

## #4. ToolGate 衔接合同复核（M1 冻结位—M2 只激活，不改动）
### ##4.1 M1 冻结位清单（本组件的全部前提，逐条验收）
| # | M1 冻结项 | M2 对它的动作 |
|---|---|---|
| 1 | `ToolGate.check(Tool, ToolCallRequest, ToolCallContext, ToolSemantics)` SPI 签名（D29 实况） | **不动**；扩容走 `default` 方法迁移（§4.3—加 `AdjudicationContext` 第五参） |
| 2 | `GateDecision` 三字段词汇表（`by/verdict/remedy`，`deny` 必带 `remedy` 构造期执法） | **不动**；`ask` 从“按拒绝收场的近似”激活为真语义 |
| 3 | `GateDecision` 每次执行前调用 `gate.check` 一次、`gate/decided` 入脉位固定 | **不动**（验收④回归断言） |
| 4 | `AllowAllGate` 默认直通 `core`（测试用）、生产装配在 `selection`；M2 生产装配 `LadderGate`；`core` 保持默认行为**不变**（未装配防线=直通，防线是显式装配不是隐式生效） | **不动** |
| 5 | 三条横切纪律（缓存只缓 `pass`/疲劳回退/`deny` 永不抛） | 由“纪律”升为“执法体”（§5.2/§5.3/§6） |

> ##D64 增补（2026-11-05）—第 2 行由三字段演进为五字段：M1 冻结时的三字段事实不改，此处登记演进：`GateDecision` 增 `stage`（M2）与 `reasonCode`（M4/01，编码规范 §3.2 落点）。`by` / `verdict` / `remedy` 语义不变，`deny` 必带非空 `remedy` 的构造期执法不变；新增带码工厂 `deny(reasonCode, by, remedy, stage)`，保留（码=null，旧工厂 `@deprecated` 指向带码形态）。两个字段不可互推：`reasonCode` 答“为什么拒（机器可读、供审计聚合与规则回放）”，`remedy` 答“怎么办（面向模型的自然语言出路）”——拿 `remedy` 反解原因（或反之）都是把本当 NLP 用。

> ##码制归属##：码由**生产段命名**，框架只执法格式 `[a-z][a-z0-9_]{1,47}`；`null`=未归类；空白串是编程错误。构造期抛—不维护封闭枚举，因为业务原因闭不了。闭集会把“框架没预见的原因”逼成“其他”。聚合因此分为 `stage + reason`（与既有的 `by + stage` 并存：前者答“哪一步因何而拒”，后者答“谁在哪一步拒”）。`ReasonCode` 放 `tool.gate` 包；`DefenseDependencyArchTest` 禁止 `tool→defense` 互引，两边都要用。

| 生产段 | 当前词表（示例，非闭集） |
|---|---|
| Guard | `null_tool` / `blank_tool_name` / `null_call` / `human_denied` |
| L0 档位门 | `tool_hidden_by_autonomy` |
| L0 调度 | `stage_exception`（段抛异常或入口兜底） / `stage_null_decision` |
| Runtime 人通道 | `approval_re_escalated` / `approval_channel_not_configured` / `approval_channel_failed` / `approval_channel_no_answer` |
| 业务段（pilot） | `subject_*` 五码 / `confidence_below_threshold` / `tier-*` 三码 / `release_quadrant_blocked` / `touch_cap_exceeded` / `args_unparsable` |
| 业务段（pilot） | `anchor_missing` / `requirement_*` / `stage_not_allowed` / `tool_stage_unregistered` / `repo_out_of_scope` / `deploy_env_out_of_scope` / `tier_unregistered` / `trd_missing` / `scan_evidence_missing` / `args_unparsable` |

> 人裁 `Decision.Denied` 的码由裁决方自填，`null` 合法（`by=human` 本身已是最好的归类）。账本落点见 §10.1（可选链，不升 schemaVersion）。

### ##4.2 ask 激活：`PipelineOutcome.GateAsked` 变体
M1 管线对非 `allow` 一律收 `GateDenied`。M2 增补：`verdict=ask` → 新变体 `GateAsked(name, decision, semantics)`。**这是 `sealed` 出厂时写明的设计意图兑现**（“新增变体必须补入账分支—架构测试 @”的编译期反模式来强制 Runtime 必须处理它）。管线六阶段、时序、其余四变体零改动。

> **为什么 ask 要让管线看见、而不是在 Gate 内部阻塞等人（该做四件事）：**
> 1. **论断**：ask 的暂停与归服只归 Runtime，Gate 只负责“判到需要人”；
> 2. **分散**：Gate 内部阻塞：Gate 需要 Ledger 发射 `gate/asked`—破坏“入账单点在 Runtime”（D23 修正②管线的纯函数化裁决源）；发射 `SUSPENDED` 状态机转换也够不着；
> 3. **抗辩**：“管线不动”的字面诱惑：让 `check` 阻塞等人—确实一行不改，但代价是把账本写权灌给裁决器，违反账本单点铁律；
> 4. **佐证**：`CC canUseTool` 返回 `ask` 决策由宿主外层暂停与入账；Codex `ReviewDecision` 悬浮由 `orchestrator` 编排—三家的人回路都在循环层不在判断层。

### ##4.3 SPI 扩容：default 方法迁移（冻结级变更纪律）
L1 频控需要任务锁、L2 置信度门需要置信度—M1 四参签名（D29 实况：`check(Tool, ToolCallRequest, ToolCallContext, ToolSemantics)`）不够。冻结级变更走 `default` 方法迁移（D23 已立的 Tool SPI 同款纪律，不编译断链）：

```java
public interface ToolGate {
    // v2 (M2)：带基调用裁决上下文—归实现自动兼容（转发 M1 四参签名，缺省无上下文裁决）。
    default GateDecision check(Tool tool, ToolCallRequest call, ToolCallContext env,
                               ToolSemantics semantics, AdjudicationContext adjudication) {
        return check(tool, call, env, semantics);
    }

    GateDecision check(Tool tool, ToolCallRequest call, ToolCallContext env,
                       ToolSemantics semantics); // M1 冻结签名（D29）

    // 调用裁决上下文（L1/L2 的免费输入 + 档位/人裁提示—框架供给，业务门只读）。
    public record AdjudicationContext(int turnNo, int callIndex, Double lastConfidence,
                                      AutonomyLevel autonomy, HumanHint humanHint) {}

    // 人裁事实（Runtime 由 Decision 转化；gate 消费后写会话缓存）。
    public record HumanHint(boolean allowed, boolean modified) {}
}
```

> 包裁决（分层三律 4A：依赖单向的编译语法）：`AdjudicationContext` / `AutonomyLevel` / `ToolGrant` 放 `io.tianshu.tool.gate`—它们是 `gate` SPI 的输入词汇。`ExecutionPipeline` / `ToolGate`（tool 模块）必须引用它们，而 `tool` 不能依赖 `defense`（只在 `runtime` 汇合）。`Decision` / `AdjudicationRequest` / `ApprovalDecider` 留 `defense` 根（runtime 是唯一消费者）。`ToolCallContext` 继续只带任务环境（`taskId/sessionId/agentId/Ledger`）—裁决上下文是**递归调用用的**，与任务环境分簇（Q-P8 分簇律的 M2 延伸）。

## #4.4 与总纲 §4 时序偏差登记（诚实账，Q-P1 已关闭）
总纲核心时序的前提：**全批先裁决、ask 暂停、Decision 后才执行**的形态。**Q-P1 已交付（D51）：并发执行器把“全批前置”落在组粒度—组内全部调用先按模型序跑完 `lookup@schema` 语义 `gate/asked` 一次→`gate/asked` `calls` 数组含整组待调用、一个 `SUSPENDED`、一次 `decider.decide` 批调用；回答落下后才开始执行本组。M2 的“串行条批”形态（表上，不做 TTL 版本化—无长驻会话宿主证据前，TTL 是加不进测试的复杂度）的区别仅在于同组仍串行推进（由临界边界结构性保证），所以“全批”是组内全批，不跨组透支—跨组透支会把后续组的 gate 结果提前暴露，也破坏屏障独占语义。原串行形态下“已执行前馈”本身都是 `allow` 过的调用，无安全—差在“人若早看到后批会被拒，前批是否还该跑”，属交互面非防线；Q-P1 交付后这条交互互差也被消除。

## #5. 审批阶梯（LadderGate—挽留 02 阶梯的框架化）
### ##5.1 七段合同（每段同签名 `(tool, call, env, semantics, adjudication) → GateDecision`）
| 段 | 判什么 | 实现归属 | 代价 | 出处 |
|---|---|---|---|---|
| Guard | 框架不变式执法 | core, final 不可删除 | 免费 | §12.4b 三元规则 |
| L0 档位门 | 来自 `Grant`（`AUTO/ASK/HIDDEN`） | core 机制+业务档位表 | 免费（查表） | 挽留 05 两维成对 |
| L0.5 语义路径 | `semantics.readOnly` & `semantics.requiresApproval`—放行（读无副作用；声明“需审批”的只读工具不豁免—`requiresApproval` 守门语义优先；`NO-MI` 全读直通的 M2 正名：直通被升为内核） | `core` & 挽留 02-12.0b 频谱 | 免费 | 挽留 02-12.0b 频谱 |
| L1 规则门 | 业务红线（频控/占位/前置校验/屏蔽） | `selection` 装配 | 免费（确定性代码） | 挽留 02 §2.4 门全集 |
| L2 置信度门 | 置信度阈值（置信度<阈值→deny） | 业务供函数 | 免费（函数计算） | 挽留 02 §2.3 |
| L3 可逆分档 | 业务申报的 E1-E4 档位：E1-全自动；E2+升 L4 | 业务申报档位表 | 免费 | 挽留 02 §2.5 对偶 |
| L4 人工 | `verdict=ask`（升顶给 Runtime→人回路） | ask 协议+业务 Decider | 最贵（人） | 挽留 02 图 2-2 |

```java
/**
 * 阶梯段：L1-L3 业务装配点（可裁剪、按 id 递增装配；Guard/L0/L0.5/L4 框架独占）。
 * 稳定扩展点—只增量演进（允许未来加 default 方法，不删/不改两个 abstract 签名）。
 */
public interface GateStage {
    /** 段 id：只允许 L1_RULES/L2_CONFIDENCE/L3_REVERSIBILITY（装配期校验）。 */
    GateStageId id();

    /** 段序即语义：allow 继续、deny/ask 短路；抛异常/返回 null 按 deny 归一（fail-closed）。 */
    GateDecision judge(Tool tool, ToolCallRequest call, ToolCallContext env,
                       ToolSemantics semantics, AdjudicationContext adjudication);
}
```

> 层间组合=同构短路有序列表（`List<GateStage>` 逐段转发，`deny/ask` 短路、`allow` 继续）—与六阶段管线的“模板方法写死”相对：这里层可插拔（`selection` 按配置裁剪 L1-L3 哪几层在场），但 **Guard 段与顺序不可动**（Guard 在首、L0 在 Guard 后、L4 最后一段装配校验 `fail-loud`）。
> 每层假设上层会错##（挽留 02 阶梯第一律）：L1 放行不代表 L2 不拦，全 `pass` 到 L4 之前没有任何“白名单缓存”能跳层—缓存只加速**已判过的同 key**（§5.2），不跳未判的层。

### ##5.2 审批缓存（纪律①的执法化）
| 项 | 合同 | 出处 |
|---|---|---|
| key（业务 `pass`） | “会话+任务×工具×参数段”（D34 修正：参数以 SHA-256 指纹入 key，避免大 args 常驻内存；原“任务+工具×段”三元已废止） | 挽留 02 §2.3 + 12.0b per-input |
| 只缓 `pass` 规则 | 同 key 已 `pass` 的段不重判；`deny` 永不缓存—数据状态可能变化（30 天频控窗口滚动，下轮计数已不同），`deny` 必须每次重判 | 挽留 02 Codex `ApprovalCacheKey` |
| 缓存策略 | `M3-B/B41-B11`：`GateStage.cachePolicy()` 默认 `CACHEABLE`；依赖易变状态的段声明 `VOLATILE`（处理 `M3` 宁可不读缓存）。这是声明式正确性，不是新裁决机制：选择只影响命中率，不改变 `deny` 赢人赢、段序等语义安全语义。`GateStage.CachePolicy`：`pilot` `RetentionRulesStage` = `VOLATILE` |
| 升级重试不同人 | L4 人对“会话×任务×工具×参数指纹”已 `allow` 记会话缓存，后续同 key 不再弹窗；`ask` 换参必须重问（人批的是意图，不是工具名） | 挽留 02 Codex `ApprovedForSession` |
| 修改失效 | 人裁 `modified=true`，先失效该“会话×任务×工具”全部 `pass` 再走 `selection` 重判定（`allow` 且 `modified`—`belt-and-braces`） | G2 per-input |
| 生命周期 | 进程内缓存，不额外落盘。无超时（Q8 决议：`gate/answered` 入账本=重放源，崩溃恢复不经 `approvals()`、对新 `taskId` 重建 `recovery-only` 链路）；`sessionId`，同一会话可跨调用复用；量级—会话级而非永久（12.2b 超时语义） | 挽留 02 原场景 |
| 典型路径 | 站内被频控拒 → `deny` 模型改短信 → 短信只持久控与可逆分档（同参数已 `pass` 的段吃缓存，不重走完阶梯） | 挽留 02 原场景 |

> ##D15 裁决（2026-11-03）：原三元 key 不含 `args`—同一任务内先以新参数 `pass` 过，换参数后 `pass` 会被缓存、裁决取候选②①：业务段 `pass` 校验函数（主修正）+ 人 `modified` 时再整体失效该次缓存（双保险）；人放行 `key` 同绑定参数指纹—此前 `deploy(A)` 的批准会静默放行 `deploy(B)`、同一缺口一并关闭。**pass 性质由“同一任务内重复调用”改为：依赖易变外部状态的段（如带动滚动窗口的频控）不应把外部读数当作可缓存的 `pass` 事实，M3 若引入 TTL 成本再评估。**
> ##D41 裁决（M3-B，2026-11-04）：易变状态段的时效性以 `CachePolicy.VOLATILE` 声明式关闭（上表），不做 TTL/版本化—无长驻会话宿主证据前，TTL 是加不进测试的复杂度。##Q-C5 同批裁决：缓存留“进程内存、无淘汰”（沿用 Q8）；键含 `sessionId`，量级=会话×任务×工具×参数指纹；容量/TTL/淘汰待长驻会话或并发执行器证据再评估，本版不新增淘汰代码。`pilot` 实证：`RetentionRulesStage` `VOLATILE` 后，`touchCap=1` 的同第二次 E1 调用被 L1 频控拒绝（`LadderGateCachePolicyTest` 4 + `RetentionConnectionTest.volatileFrequencyGateIsJudgedEveryCall`）。

### ##5.3 疲劳回退（纪律②的执法化—一元门）
**防的是防线自己的失灵**：规则门误拦时，“更用力地自动拦”只会锁死循环（门自身失灵不能放大成循环卡死）。合同：**自动段（L0.5-L3）对同一“任务×工具”累计 `deny ≥3` 次 → 该工具该任务余下次自动升人工（裁决疲劳）；M2 实现取累计计数、无 reset API（连续语义会话级衰减策略，M3 后评估—D4）；计数器会话内存；L4 的人裁不进计数（已在顶）。出处：挽留 02 §2**。

**`deny` 永不抛弃异常**（纪律③）已由 `GateDecision` 构造期执法兜底（`deny` 必带 `remedy`，M1 已落）→ 三层纪律至此全部有执法体。

## #6. Guard（框架独占段—monotonic 执法体）
一句话：业务决定“允不允许”，框架决定“拦住没拦住”（§1B 铁律）—Guard 是这句铁律的代码占位。它是阶梯首段、`final`、不在装配面（x 永不开放行：无 `setter/factory/override/extension` 可套）。

**M2 装载的内置规则（四条全部从已冻结裁决推出，零新发明）：**
| # | 规则 | 执法内容 | 源头 |
|---|---|---|---|
| G1 | 词汇表封闭/rogue 归一 | `ApprovalDecider` 返回 `null`/抛异常/缺省的调用 → 归一为 `Denied`（12.4c：“normalize a rogue answer return to the fail-closed outcome”）；已扩展点也不信任；非法 `GateDecision` 构造期已抛（M1） | 12.4b 元规则 3 |
| G2 | 人裁不豁免管线 | `Decision` 的 `allow`（带改参）必须重走管线①–⑥（`lookup/schema/语义/缓存确认`）—人批的是“这个意图”，不豁免“参数合法性”；改参后语义重判（per-input） | fail-closed 全家福 |
| G3 | `deny` 恒优先 | 多源裁决冲突时 `deny` 赢（Guard `deny` > 业务 `allow`；CC `permissions.ts:1190` 决策序 1a 同构） | 12.4b |
| G4 | 疲劳升级不可绕 | §5.3 触发后，该“任务×工具”余下裁决必须走 L4—业务阶梯不得对其自动放行 | §5.3 |

> **执法点按可见性定簇**：G1（rogue 归一）/G2（人裁不豁免）的执法点在 **Runtime 的 Decision 应用面**—`ApprovalDecider` 的唯一消费者是 Runtime，`GuardStage` 物理上看不见 Decider、与 `GateDecision` 词汇表封闭由 Guard 段执法；G4 由 `LadderGate` 段序（Guard 之后、业务段之前的疲劳检查）执法—`GuardStage` 物理上看不见疲劳计数器。同一 `fail-closed` 律，座位按定义。

### ##12.4b 三段收敛的对照表（否决权设计律）
| 律 | 天枢兑现 | 残余（诚实标注） |
|---|---|---|
| 单向性 | Guard 只有 `deny` 方向—失败最坏=误拒（DoS 自己），制造不了误放 | — |
| 词汇表封闭 | `GateDecision` / `Decision` 均 `sealed`/构造期执法—实现 bug 的爆炸半径被类型锁死 | — |
| 旁路无最终权 |（Hook 已上线）hook 的 `allow` 过不了 Guard `deny`—Q-D3 承接 | **已执法（v0.5）：hook `allow` 不短路阶梯、deny 恒优先、ask 升顶；`HookPreToolUseWiringTest#preToolUseAllowDoesNotBypassLadder` 等 9 条测试覆盖（hook.md）** |
| 输入完整性 | `ToolCallRequest` / `AdjudicationContext` 不可变 `record`、框架构造 | **Guard 读到的输入若被上游污染会“正确地”基于脏输入裁决—三家共同（12.4b 同残余）** |

## #7. AutonomyLevel（L0 档位门—能力×档位授权开关）
一句话：同一个 Tool 按档位免批/需批/禁用—“能力一次建成，权限分级放开”的框架级实现（挽留 L1-L4 产品线的通用化）。

### ##7.1 Grant 三值（两维的积）
| `Grant` | 审批策略 | 工具面可见性 | 裁决去向 |
|---|---|---|---|
| `AUTO` | 免批 | ✅可见（进 tools 投影） | 走阶梯（L1-L3 仍可拦—“免批”免的是人，不免规则） |
| `ASK` | 需批 | ✅可见 | 直抵 L4（业务已拍板要人，跳过自动段） |
| `HIDDEN` | 禁用 | ❌不可见（不进 tools 投影） | L0 即 `deny`（模型幻觉调用此工具→`remedy`“当前档位未开放”） |

> 两维成对声明（挽留 05 §0）：总览两维裁决的框架化；审批策略×工具面可见性必须成对配置—下沉不放开=放权没给枪，放开不收=给枪没人管。`AUTO`=两维同开；`HIDDEN`=两维同关；`ASK`=两维同开；`HIDDEN`=两维同关；`ASK`=开枪—
> 证据缺一不可、防护线自动降档—/回退的“证据与流程”归 `selection` 调优域（05 号 TRD 证据包机制），本组件只交付档位的**读档与执法**。

### ##7.2 消费点（双点执法）
| 点 | 机制 | 性质 |
|---|---|---|
| [A] 投影裁剪 | `autonomy.filter(toolkit.tools())` → `HIDDEN` 工具不进请求 `tools` 数组 | 教学面（模型看不见=不会想到） |
| 管线④ L0 段 | `Grant` 查表（图 D-1） | 执法面（看得见也调不动） |

> 双点同构“教学词汇/机器词汇”分账：投影是教学、门是执法—只栽投影不设门=幻觉调用穿透；只设门不栽投影=模型天天撞墙。

### ##7.3 缺省（fail-closed）
工具未被当前档位表：`readOnly`→语义捷径放行（读无副作用，12.0b 频谱按环境选—天枢 M0-M1 全读直通的延续）；**写→`ASK`（不声明=需审批，与 `ToolSemantics.requiresApproval` `fail-closed` 律）。**

> 档位包位：`TaskContext` 加 `AutonomyLevel autonomy` 字段（`runtime.md` §1A 预埋位—`record` 加字段比 `run` 加参数温柔一个数量级）；档位定义（每个工具/档位）=业务配置 `autonomyProfile` 装配。读档经 `AdjudicationContext.autonomy` 进 gate（`TaskContext→Runtime→` 递调用上下文）：`AutonomyLevel` / `ToolGrant` 的包位在 `tool.gate`。

## #8. Decision 与人回路（ApprovalDecider SPI）
### ##8.1 类型（词汇表封闭）
```java
/**
 * 人/规则对暂停批次的逐调用回答（总纲 §2.2 Decision 的代码面）。
 */
public sealed interface Decision {
    /** 放行：args=改参后的完整 argsJson，null=不改（原样执行）。 */
    record Allowed(String args) implements Decision {}

    /** 拒绝：message 即 remedy—必带，构造期执法（缺=抛，与 GateDecision 同律）。 */
    record Denied(String message) implements Decision {}
}
```

> 采纳情况由 `gate/answered` 的 `verdict` + `modified` 推导（D36），不另立字段：`allow` 无改参=采纳 / `allow` 带改参=修改 / `deny`=拒绝。

### ##8.2 SPI 契约
```java
/**
 * 人回路桥接位（业务实现—阻塞等人；tianshu-server 实现为 HTTP 队列桥）。
 */
public interface ApprovalDecider {
    /** 对待决批次逐调用回答。全键必答；缺答→该键 `deny`；多答→忽略。 */
    List<Decision> decide(AdjudicationRequest request);
}
```

> `AdjudicationRequest` 呈现合同（07 兑现—裁决请求当不可信输入处理）：结构化字段=待决调用清单（工具名/参数段/语义标志/升顶段与逐段裁决痕迹）+来源链（`taskId/tur` 轮模型响应来），供人溯源。**`args` 原文标记为不可信内容**：它是模型产物、可能携带工具结果注入的污染（输入源②）；呈现端只可展示解析、永不执行、永不当指令解析—文档义务消毒（指令高亮/来源可视化）归接入层 UI（Q-D2）。
> `rogue` 归一（G1）：`decide` 抛异常/返回 `null` → **整批 `deny`**（裁决通道不可达=拒—`fail-closed` 全家福）；个别键缺答 → 该键 `deny`。`Decider` 永不炸循环：拒“deny 永不抛异常”同律。
> 阻塞模型：D3 虚拟线程天然阻塞—嵌入式形态 Decider 直接阻塞（控制台/`tianshu-server` 实现为队列桥：`POST /decision` 入队、`decide()` 出队）。循环骨架等改动。

### ##8.3 权-责卡（extensibility 纪律：无卡不发布）
| 扩展点 | 能（权） | 不能（责） | 失灵时（fail-closed 形态） |
|---|---|---|---|
| `ApprovalDecider` | 收到结构化裁决请求（含来源链）；逐调用回答 `allow`（可改参）/`deny`（带消息） | 翻转 Guard `deny`（G3）；豁免改参调用的管线校验（G2）；写账本；跳过裁决 | 整批 `deny`；缺答=该键 `deny` |

### ##8.4 resume 路径（Decision 的应用，图 D-2）
```mermaid
sequenceDiagram
    participant RT as AgentRuntime【D】站
    participant PL as ExecutionPipeline
    participant LG as LadderGate【④段】
    participant LED as Ledger
    participant HU as ApprovalDecider（业务）

    RT->>PL: execute(call K)
    PL->>LG: check(tool,call,env,semantics,adjudication)
    LG->>PL: verdict=ask（L4 升顶）
    PL->>RT: PipelineOutcome.GateAsked(name,decision,semantics)
    PL->>LED: gate/asked（待决键数组+语义标志）
    RT->>RT: RUNNING→SUSPENDED
    RT->>HU: decide(AdjudicationRequest)—阻塞
    HU-->>RT: 逐调用 Decision（allow[可改参]/deny）
    RT->>LED: gate/answered（真实答复即刻刻→含改参后 args）
    RT->>LED: deny→gate/decided（即刻·by-human）
    Note over RT,LED: allow 的终裁随跑执行入账（答复事实已由 answered 承载）
    RT-->>RT: SUSPENDED→RUNNING
    loop 余批逐调用（模型序）
        RT->>PL: Allowed→execute（原参或改参—改参重走①–⑥）；Denied→Runtime 合成 GateDenied
        PL-->>RT: outcome（照常入账/回眼）
    end
```

图 D-2：`ask` 暂停协议（Q-P1 起为组织批形态）。**人载真实答复先走 `gate/answered` 即刻入脉**（答复事实与裁解解耦—D36）；`Decision` 是一次性消费不进 `deny` 缓存；`Denied` `GateDenied` 回账（`by-human`），`gate/decided` 在裁决落地时即刻入账—“只缓 `pass` 侧”不被 `resume` 违反（`deny` 答的是“这一次”，不是记忆）；`Allowed` 不在此刻二次入账；`AdjudicationContext.HumanHint` 回 `gate, gate` 写“`Admitted`”即入账一条 `gate/decided`（by-human）。随后才执行改参；2026-11-08，一次调用只写一条 `gate/asked` 事实（与 M0 目录 `gate/decided` 逐调用同构，避免同调用双事件—Q-D7）；若线程死于 gate 之前（schema 违规/工具消失），账本只缺 `gate/asked` 批了但没执行“与人”形状分离。改参调用时 `gate/answered` 写入本—重放源，崩溃恢复不经 `approvals()`、对新 `taskId` 重建 `recovery-only` 链路；`sessionId`，同一会话可跨调用复用；量级—会话级而非永久（12.2b 超时语义）；典型路径：站内被频控拒 → `deny` 模型改短信 → 短信只持久控与可逆分档（同参数已 `pass` 的段吃缓存，不重走完阶梯）；挽留 02 原场景。

## #9. SandboxBackend SPI 占位（D11 裁决 2）
**占位纪律**：M2 只立名与职责一句话，**不立方法签名**—内部部署无 Docker/行云容器/K8s 的统一沙箱消费样本，无消费立签名全是想象（与总纲占位纪律同源）。

```java
/**
 * 沙箱后端（占位—“能做什么”的执行限制；审批维之外的第二维，12.2b）。
 * 实现：integrations（按部署环境选—bwrap/Landlock/Seatbelt/容器）。
 * 触发：容器化部署场景出现时立签名（Q-D4）。可用性不可降级为裸跑—fail-closed。
 */
public interface SandboxBackend {}
```

## #10. 账本衔接（事件 payload 定义+M1 已知项修正）
### ##10.1 事件合同（M0 冻结目录的 M2 激活）
| type | M2 payload | 说明 |
|---|---|---|
| `gate/asked` | `calls`：待决调用数组（每项=`tool`/`args` 原文/`semantics` 标志/`stage` 升顶段/`callIndex`）+ `turnNo`。**勘误**：Ledger 信封到只有 `agentId/sessionId` 不在信封，必须放进 `payload`；待决链→升到 L4 的调用。**Q-P1 起（D51）批次范围=组内全批前置**：组内全部调用先跑完①–④，该组所有升顶合成一次暂停、`calls` 数组含整组待决调用；调用不用提前排列、不跨组推送。M2 串行形态的“本批全批”维持暂存为“串行历史” |
| `gate/answered` | 逐调用：`tool` / `verdict`（`allow/deny`）/ `turnNo` / `callIndex`；改参时必带 `args`（改参后原文）与 `modified`；**人载真实答复即刻入脉**（`ApprovalDecision` 同判决；`rogue` 归一—不产生此事件的 `gate/answered`） |
| `gate/decided` | 逐调用：`tool` / `by`（`human`/`rule`/`autonomy` 三值—`autonomy`=档位门裁决，L0 的入账身份）/ `verdict` / `remedy`；可选 `modified`（bool—改参标记）/ `reason`（拒绝理由码—D64；可补选 `reason`—审批按 `stage + reason` 聚合，未归类/`allow/ask` 不带） |
| `intervention/received` | **不用于 `Decision`**：`Decision` 是对框架之间的回答（裁决域），不是给模型的新输入（干预域 M3）—`gate/decided` 即继续跑事实。`TaskLifecycle` `SUSPENDED-RUNNING` 对 `intervention/received` 回做为 `gate/decided`（M2 裁决）、`intervention/received`（M3 输入）双通道（修正②） |

> `PayloadKeys` 新键：`CALLS` / `MODIFIED`—先登记 `ledger.md` §3.2 再进常量类（两处同一 schema 的两个视图、KS 执法纪律）；`GATE_ASKED` 枚举补 `requiredKeys=['CALLS']`；`reason` 复用 `PayloadKeys.REASON`（与 `tool/validated,reason` 同键同义）—为同一个语义造第二个名字会得到同义双键。**施工实况（D10）：`GATE_DECIDED.requiredKeys` 已补 `VERDICT`—`EventRecorder` 实发 `payload` 不变，是绕过 `EventRecorder` 直接 `emit` 的地方。**
> 审计缺口（D14—已由 D36 裁决并落码，2026-11-04）：原缺口 0–07“`allow` 随执行”下人裁 `allow` 后该调用若死在管线①–③（如 schema 违规），账本只有 `gate/asked`、没有 `gate/decided`（`human`）；解法：人载真实答复即刻入脉 `gate/answered`（含改参后 `args`），`gate/decided` 仍是框架终裁、每调用一条。四维同：`allow`→规则，`deny` 赢人裁决，`ask`→`answered`+`decided(human)`；`allow`→`asked-answered-decided(rule)`；单条从此只表示“没人答”。同题修正归因：缺 `decider`/抛异常/`null`/空答归一为 `deny` 时记 `by=rule`（`fail-closed` 是框架担保的，不再冒充 `human`）。冻结目录变更按 `ledger.md` §3 流程 1–2。

### ##10.2 M1 已知项修正（本组件施工首勘顺手）
| # | 缺陷 | 修正 |
|---|---|---|
| ① | 直通门 `allow` 入账 `gate/decided` 只带 `by=verdict` 不带 `tool` 主语—多工具轮次中 `allow` 事件无法归属（审计/采纳率统计的新链） | `Executed` 携带 `GateDecision`（`by/verdict/stage`），Runtime 的 `Executed` 分支从 `decision` 取 `by` 并**借带 `TOOL` 主语**—事件反映真实裁决者（不再硬编码 `rule/allow`） |
| ② | `TaskLifecycle` Javadoc 续跑对齐错挂 `intervention/received` | 见 10.1 第三行 |

## #11. 接线合同（runtime 侧施工项清单）
| # | 施工项 | 锚点 |
|---|---|---|
| 1 | `PipelineOutcome` 加 `GateAsked(name, decision, semantics)` 变体；`Executed` 补 `decision` 字段；`handleOutcome` 补分支（`sealed` 编译器强制） | §4.2 |
| 2 | `executeCalls`：`GateAsked` → `emit gate/asked` → `transitionToTo(SUSPENDED)` → `decider.decide` 阻塞 → 真实答复先 `gate/answered` → `deny` 即刻 `gate` |  |
| 3 | `Decision` 应用：`Allowed`（改参则换 `args`）→ `pipeline.execute(..., HumanHint)` 重走；`Denied` → 合成 `GateDenied`（by=HUMAN）回账；**G1 rogue 归一在此执法（null 忽略）** | §8.4 / §6 |
| 4 | `TaskContext` 加 `AutonomyLevel autonomy` 字段（预埋位兑现） + [A] 站投影裁剪（`HIDDEN` 不进 `tools` 数组） | §7.2 |
| 5 | `AgentRuntime.Builder` 加 `decider()` 注入位（缺省=无可升顶：`LadderGate` 无 L4 时 `ask` 即 `deny`—`fail-closed`） | §8.2 |
| 6 | M1 已知项修正①② | §10.2 |
| 7 | `AdjudicationContext` 送管线④（Runtime 供 `turnNo/callIndex/semantics` / `lastConfidence=null`—D6 定案：M2 无置信度生产者） | §4.3 |
| 8 | 无 `Decider` 装配而档位 `ASK/L4` 升顶 → `deny`（裁决通道不可达，`remedy` 指路“未装配审批回调”） | §8.2 rogue 归一 |

> 包结构：`io.tianshu.defense`（根：`Decision` / `AdjudicationRequest` / `ApprovalDecider`） + `defense.ladder`（`LadderGate` / `GateStage` / `GuardStage` / `ApprovalFatigueEscalation`） + `defense.sandbox`（`SandboxBackend` 占位） + `tool.gate` 增补（`AdjudicationContext` / `AutonomyLevel` / `ToolGrant` / `GateStageId`—3 位裁决）；每包 `package-info` 身份声明（分层三律 2）。**依赖方向**：`defense → tool`（单向，编译器执法：`tool` 不得 `import defense`）；`runtime` 同时依赖二者（唯一）。

## #12. 开放问题
| # | 问题 | 状态 |
|---|---|---|
| Q-P1 | 全批前置裁决 vs 串行余批暂停 | ✅ 已关闭（D51，Q-P1 交付）：组级批次前置—组内全批先裁决（①–④）→ 一次 `gate/asked`、一次 `decider.decide` 批调用 → 同 Q-P1 同一重构统一（语义判定单写者）。此合同 = 逐调用回答、缺答/空答 `Denied(fromHuman=false)`、多余忽略 |
| Q-D2 | 裁决请求呈现层深度消毒等（07 承接）：`core` 已结构化+来源链+`args` 不可信标记（§8.2）；呈现端 UI 消毒（指令高亮/来源可视化）归 `tianshu-server`/业务 UI；随接入层（§5）。总线已交付（hook.md v0.8），`hook allow` 无最终权由 `HookPreToolUseWiringTest` 10 条测试覆盖 | ✅ 已关闭 |
| Q-D3 | ##Hook 总线（09 承接） | ✅ 已关闭（D12，2026-11-06）：`hook allow` 不短路阶梯、`deny` 恒优先、`ask` 升顶；`PreToolUse` 复用 `PreJudged` 三态，不另造路径在 `hook.md` §5；审批 UI 呈现与呈现层消毒（D8—归业务/接入层）；晋级证据包与回退流程机制（`selection` 调优域—本组件只交付档位读档执法） | ✅ 已关闭 |
| Q-D5 | `SandboxBackend` 签名（011 裁决 2 占位）：容器化部署场景出现时—先审计环境可逆性（E1-E4 部署纪律）、先改环境再配沙箱；需求触发 | 同缺｜M3 后评估 |
| Q-D6 | 审批记忆跨会话持久性（08 承接）：M2 只保证会话内存不额外落盘（账本内的 `gate/answered` 是恢复重放源）；跨会话持久化（若未来要“总是允许”）须配消毒+衰减（12.4b 元规） |  |
| Q-D7 | 置信度门的置信度来源：M2 取 `model/response` 可选 `confidence`（模型自报；挽留 01 号 TRD 校准的确定性插值函数（四维）是业务侧更优实现—`selection` `MessageAccumulator` 无置信度字段—M2 `lastConfidence=null`，L2 段只在业务提供校准信号时装配（选择装配，确定性不强制） |  |
| Q-D7 | `Decision` 事件时序：`deny` 即刻入账 vs `allow` 随执行入账—同调用只留一条 `gate/decided`；##M2 定案##（施工勘误；D36 后答复事实独立入账 `gate/answered`；`recovery` D-R3（2026-11-08）修订为 `allow` 在终裁确定后、执行前入账—恢复需要“无 `allow` 事实即未执行”的前向不变式） |  |

## #13. 测试合同（M2 验收）
验收判据全部为可跑测试（TCK 化）。**章程 M2 三条验收的映射：①研发 pilot 部署红场场景过 Gate+③；②挽留分级放权在 `AutonomyLevel` 上配置生效+⑨；③审批暂停—裁决—回执全链路**

| # | 验收 | 断言形态 |
|---|---|---|
| ① | 直通回归：未装配防线的默认装配行为与 M1 全同（④时序/事件位/`AllowAllGate`） | 行为回归 |
| ② | 阶梯跑通：L1 `deny` 不触 L2；L1-L13 全 `pass` 放行；`readOnly && !requiresApproval` 走捷径；`requiresApproval` 走捷径；ASK 档直抵 L4；`HIDDEN` 在 L0 即拒 | 行为测试 |
| ③ | `ask` 暂停协议全链路：`gate/asked` `calls` 数组+语义标志+`turnNo` → `SUSPENDED`→`decide`→`gate/answered`（真实答复复刻）→（`deny` 即 `gate/decided` / `allow` 随续执行）；由 `AgentRuntimeConcurrencyTest#asksInParallelGroupAreBatchedIntoOneSuspension` 断言—两组同调用时升 L4 恰一次 `gate/asked`、一次 `decider.decide`（2 pending answered / `allow/deny`） | 行为测试 |
| ④ | `rogue` 归一：Decider 抛异常/`null`—整批 `deny`；个别键缺答→该键 `deny`；多答忽略 | 行为测试 |
| ⑤ | 审批缓存只 `pass`：同 key 二次调用不重判（计数器/推断断言段未被触发）；`deny` 后同 key 再调用—`deny` 必须重判；人裁 `allow` 后同 key 不再问；`ask` 换参必须重判（段 `pass` 与人裁批准会话不串联） | 行为测试 |
| ⑥ | 疲劳回退：自动段（“任务×工具”）连拒 3 次→第 4 次强制 L4（ask）；人裁不进计数 | 行为测试 |
| ⑦ | Guard monotonic：Guard `deny` 后业务 `allow` 段不放行；`deny` 恒优先（G3） | 行为测试 |
| ⑧ | 人裁不豁免：改参后 `schema` 违规照样拒（G2）；改参后语义重判（per-input）；同任务同工具换参时业务段换新参数重判（D34）；`unknown tool` 人裁 `allow` 照样 `unknown` | 行为测试 |
| ⑨ | `AutonomyLevel` 双点：`HIDDEN` 不进 `tools` 投影+它 L0 拒；`AUTO` 走阶梯；`ASK` 直抵 L4；档位从 `TaskContext` 读 | 行为契约 |
| ⑩ | 档位缺省 `fail-closed`：未申报工具且非 `readOnly` | 行为测试 |
| ⑪ | `replay` 重放：`ask-decided` 的账本序列在 `replay` 下任务正确就绪（`kill -9` 后含 `SUSPENDED` 段的恢复）；##M2 边界：验到账本可重建裁决事实 + `FileLedgerStore` 重开放 `resume/kill -9` 后继续归账 | 【D12】`replay` 测试 |
| ⑫ | 词汇表契约：`Decision` `sealed` 无匿名实现（反射断言）；`Denied` 缺消息构造抛；`GateDecision` `deny` 必带 `remedy` 回归 | 契约测试 |
| ⑬ | 真链路 smoke：内部网关研发红场场景—部署工具 ASK 档，模型发起部署→`ask`，人 `deny/remedy` 回嘴—模型改通道（如改提工单）；全链路 `gate/*` 入账可回放（续用 `/tmp` 一次性验收） | 人工验收 |

> 溯源引用豁免（全量文本公共输出处）：D13 剥离自身有单独溯源（字符串内 `//` 不得再写代码，D34）；架构测试 ## 实况##：业务名词检查面取 `##` 可执行脚本（单道词法剥离法）；账本契约：`GATE_ASKED.requiredKeys=['CALLS']` 执法（`call` 必须非空—语义组语法非法，`gate/decided` 全入账器带 `TOOL` 主语（修正①）：`Executed` 携带 `decision` 带 `by`；`GATE_DECIDED.requiredKeys` 已补 `TOOL`（D10）；M2 六维一致性由 `GateLedgerContractTest` 断言 `deny` 带 `reason`、`allow` 与未归类人裁 `deny` 不同 |
> 理由码契约（D64）：生产码的 `GateDecision.deny` 一律走带码工厂（`DenyReasonCodeTest` 扫全仓 `src/main/java`，源码正则先后验后继；带码工厂/兼容构造/格式执法由 `GateDecisionContractTest` 盯；账本侧 `GateLedgerContractTest` 断言 `deny` 带 `reason`）。

## #14. M2 明确不做（边界宣言，与 M0/M1 同款）
命令级裁决深度（AST/规则引擎—`selection` `adjudicationProfile` 选项）；沙箱实现与签名（Q-D4）；批准记忆跨会话持久化（Q8-D5）；Hook 总线与 hook 权限核对（Q-D3—已由后续 v0.5 交付）；审批 UI 呈现与呈现层消毒（D8—归业务/接入层）；晋级证据包与回退流程机制（`selection` 调优域—本组件只交付档位读档执法）。

## #15. 施工验收记录（2026-11-03）
三趟施工收官（①词汇地基+七段阶梯；②Runtime `ask` 暂停接线；③15 条验收）。核心测试：M1 收宫 136 → 趟 1 171 → 趟 2 180 → 趟 3 200 全绿（0 failures/errors/skips）。

| 验收 | 落盘证据 |
|---|---|
| ① | `AgentRuntimeGateProtocolTest.defaultAssemblyKeepsM1GoldenSequence`（默认装配金序列逐项相等） |
| ②⑤⑥⑦ | `LadderGateTest`（短路序/缓存只 `pass`/疲劳/Guard monotonic—20 条） |
| ③④⑧⑨⑩ | `AgentRuntimeGateProtocolTest`（16 条：暂停窗口、rogue 归一、人裁不豁免四态、Autonomy 双点、档位来自 `TaskContext`、无 `decider` `fail-closed`） |
| ⑪ | `AskProtocolReplayTest`（折叠重建 + `FileLedgerStore` 读，边界 D12） |
| ⑫ | `DecisionContractTest` + `GateDecisionStageTest`（`sealed` 封装/构造期执法/词表稳定） |
| ⑬ | `tianshu-m2/DefenseSmoke.java`（研发红场场景：部署 `ASK` 档—人裁 `deny`→`remedy` 改提工单；`AUTO` 执行 1 次；终态 `COMPLETED`；`gate/asked` `gate/answered` `gate/decided`；`human/deny`，`file_ticket` 的 `autonomy allow` 无 `answered` 人裁，符合语义） |

> 施工中实证的两处遗留缺陷（均已最小修复）：
> - D6：类型化语义桥 `raw` 调用 `tool.semantics(argsJson)`—对覆写 `semantics(Args)` 的工具抛 `ClassCastException` 并被静默收容为 `UNDECLARED`（安全声明失效且无日志信号）。两处改：`ToolFactory.semanticsFor` 回归 `typedSemanticsOrNull`；
> - D18：`GATE_DECIDED.requiredKeys` 缺 `TOOL`—契约测试先行暴露；补齐枚举层（实发 `payload` 零变化）。
