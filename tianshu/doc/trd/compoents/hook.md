# 组件 TRD: Hook 拦截总线 (HookEvent / HookBus)

本文档回答“钩子能在哪个点、能改什么、出了事落在哪个、账本怎么证明”；`extensibility.md` / `extension-lifecycle.md` 回答“开放到什么程度（Hook 是拦截注入）、挂接型扩展怎么卸”——Hook 不是挂接型扩展，本文独立成文（D-H7）。

> 一句话合同：钩子是时间轴上的拦截型扩展，只能通过统一总线在六个节点观察或干预；**允许拒绝、请求人工、注入上下文、改写当次入参，但永远不能越过 Guard/LadderGate 的拒绝；每次调用与结果必须成对入账。**

## #1. 门面（三段式）

**我提供什么**
- `Hook` SPI：单一 `onEvent(HookEvent)` + `order()` + 稳定 `id()`；
- `HookBus`：注册、排序、串行执行、聚合、失败归一——总线**不持 Ledger**，只产出可入账的记录；
- 六节点事件目录与字段合同（§3），含每个节点的 setter 白名单；
- 与 `LadderGate` 的接线合同：`PreToolUse` 先于阶梯、deny 短路、ask 开顶、allow 不短路（§5）；
- 账本事件 `hook/invoked` / `hook/result` 与改参审计字段（§6, schema v6）；
- **五个真实业务样本**（`pilot-retention` 五节点：`UserPromptSubmit` 入口守卫、`PreReasoning` 收敛提醒、`Stop` 答复契约、`PostToolUse` 证据反馈、`PostReasoning` 只读观测；`pilot-insdev` `PreToolUse` 产物层）与各自验收测试；证据分级如实标注——三个节点有真模型效果数据，三个节点只有跑接线证据（§7）。

**我不做什么**
- 不做挂接型扩展（`ExtensionKind`，不进 `ExtensionRegistry` 的注册/失效词汇）；
- 不允许钩子重写 `Hook` 本身、改能力集、逆转已执行副作用；
- 不允许钩子绕过 `Guard/LadderGate` 的 deny（Q-D3, §5）；
- 不做外部进程式 `command hook`（首期只做进程内 Java SPI；CC/Codex 方言归 `integrations` 的远期项）；
- 不做模型可自注册的钩子（只应由应用代码在装配期注册）；
- 不做跨节点事务（一个节点的失败不自动滚回另一个节点）；
- 不做钩子超时强杀（v1 无强制超时，见 §4.6）。

**何时该我**
- 业务要在工具前后、模型前后、退出前插入逻辑时；
- 审计“这次调用被哪些钩子看过/改过/拦过”时；
- 排查“钩子为什么没生效/为什么转人工/为什么 `Stop` 续跑被截断”时；
- 评审 Q-D3 与 Hook 的验收证据时。

## #2. 合同：分层分账

| 子件 | 归属 | 本文档 |
|---|---|---|
| `Hook` / `HookEvent` / `HookDecision` / `HookBus` / 六节点词表 | **core** `io.tianshu.hook`（建议新包） | §3 / §4 |
| 总线校验（Runtime 六点 + 管线前改参） | **core** `io.tianshu.runtime` | §3.4 / §5.3 |
| `PreToolUse` 与阶梯的优先级 | **core** `io.tianshu.runtime.defense`（合同回归线，执行归 Runtime） | §5 |
| 账本事件与 schema | **core** `io.tianshu.ledger` / `EventRecorder` | §6 |
| 具体钩子实现（业务红线、审计、链路校验） | **业务/pilot** | §7 |
| 外部 command hook 方言（CC/Codex 兼容） | **integrations**（远期，不在本期） | §11 |

> 本文范围：只覆盖进程内 Hook SPI 与六点接线；不覆盖外部进程钩子、工作区信任、管理面开关。

**与干预域的分账**：`intervention/received`（人的实时输入：`now/next/later`）仍归干预域，与 Hook 无直接关系——Hook 是“扩展拦截模型”，干预是“人改方向”。两者可以同用一个 `run`，但互不替代；一个钩子不得在 N=3 的上限分开计数——干预线不计入 `stopHookActive`，也不消耗 N。

**与扩展 registry 的分账**：Hook 的生命周期是装配期固定——总线在 Runtime 构造时注入，run 内与 run 间都不热增删；卸载/热换不在本期；若未来要做，另立合同，不借用 `ExtensionRegistry` 的 `invalidate` 语义（D-H9）。

## #3. 事件目录与字段合同

### 3.1 六节点总表

时间序：`UserPromptSubmit` → `PreReasoning`（模型）→ `PostReasoning` → `PreToolUse×N`（工具）→ `PostToolUse×N` → `Stop`。

| 节点 | 触发时机（天枢代码点） | 最小输入 | 可输出（setter 白名单） | 失灵落点 |
|---|---|---|---|---|
| `UserPromptSubmit` | `recorder.taskStarted()`（`AgentRuntime.java:425`）之后，`ConversationState` 构造前（:437） | `taskId`、`instruction`、`historySummary?` | Pass / Deny / Inject | 中止 run（`hook_denied` / `hook_failure`） |
| `PreReasoning` | 每轮 `prepareContext` 之前（`AgentRuntime.java:567` 前） | `turnNo`、`messagesSummary`、`tokenEstimate`、`tools`、`model` | Pass / Deny / Inject | 中止 run（`hook_denied` / `hook_failure`） |
| `PostReasoning` | 模型响应后、会话合并前（`AgentRuntime.java:655` 前） | `turnNo`、`toolCalls`、`usage`、`rendered` | Pass / Deny / Inject / Ask | 仅 Pass 中止 run（`hook_failure`） |
| `PreToolUse` | 组内前置裁决、`pipeline.adjudicate` 之前（`AgentRuntime.java:executeGroup` 相位 A） | `callIndex`、`callId`、`tool`、`argsJson`、`semantics` | Pass / Deny / Ask / Rewrite / Inject | 工具节点 ask 进入 `Prejudged.Awaiting`；其他节点中止 run（§4.4） |
| `PostToolUse` | `recorder.toolExecuted` 之前（`AgentRuntime.java:1308/1343` 前） | `turnNo`、`callIndex`、`callId`、`tool`、`argsJson`、`ok`、`rendered`、`elapsedMs` | Pass / Inject / Rewrite | 反射（中止 run `hook_failure`） |
| `Stop` | 自然收工判定、`decideExit` 内（`AgentRuntime.java:482–494`） | `turnNo`、`lastAssistantMessage`、`stopHookActive`、`exitReason` | Pass / Block（续跑） | 中止 run |

> 六点的排除项：`Stop` 只在“模型无工具调用、准备自然收工”时触发；`task/aborted`（崩溃/取消/截断/预算耗尽）路径**不触发 `Stop`**——退出原因是失败，不是收工。
> 为什么没有 `SessionStart/SessionEnd/Subagent/Compact/Notification`：天枢当前没有 agent 与生命周期事件消费面；六节点是自研设计（三家均无 `Pre/PostReasoning`），新增节点必须带消费样本，不预填（Q-H8）。

### 3.2 决策词表（`HookDecision`, sealed）

| 变体 | 语义 | 适用节点 | 框架动作 |
|---|---|---|---|
| `Pass` | 不干预 | 全部 | 继续下一钩子 / 下一阶段 |
| `Deny(reason?, remedy?)` | 拒绝本次动作 | `UserPromptSubmit` / `PreReasoning` / `PreToolUse` | 工具节点合成 `GateDecision.DENY`（`by=HOOK`），理由 `hook_denied` 与 `task/aborted` cause 同名不同命名空间；`remedy` 空则框架补 `blocked by hook <id>: <reason>`；其他节点中止 run |
| `Ask(reason)` | 需要人 | `PreToolUse` | 合成 `GateDecision.ASK`（`by=HOOK`），进组级批 ask |
| `Rewrite(argsJson)` | 改写当次入参 | 仅 `PreToolUse` | 校验为合法 JSON 对象后，作为后续 schema/语义/裁决的唯一入参 |
| `Inject(content)` | 注入下文 | `UserPromptSubmit` / `PreReasoning` / `PreToolUse` / `PostToolUse` | 落为 USER 消息；`source=hook:<id>`，同时入账 `context/injected` |
| `Block(reason, continuation)` | 拦住收工并要求续跑 | 仅 `Stop` | 追加 `continuation` 用户消息，下一轮继续；`continuation` 不得为空 |

> 非法组合 = 钩子失灵：例如在 `PostToolUse` 返回 `Rewrite`、在 `Stop` 返回 `Ask`。总线不猜测意图，按 §4.4 走 fail-closed 并记 `hook/result/decision="error"`。

### 3.3 `HookEvent` 信封

所有事件共享：
- `point`（节点枚举）、`turnNo`（可选，不属于某一轮时缺省——如 `UserPromptSubmit` 出现即 ≥1，不设 `-1` 哨兵）；
- `callIndex`（可选，非逐调用节点缺省；出现即 ≥0，不设 `-1` 哨兵）；
- `callId`（工具节点在模型给出 `ToolCall.id` 时必填，其余缺省）；
- `taskId`。

各节点再带 §3.1 的输入字段。事件是**不可变 `record`**；钩子只能通过返回值干预，不得改事件对象。

哨兵裁决（H-C2）：可选关联键用“键缺失”表达不适用，不用 `-1` 魔数；一般层 `EventRecorder.HookCallRef` 亦按此构造校验（`turnNo≥1`、`callIndex≥0`，缺省即不写键）。“不属于某一轮”是事实缺省，不是 `-1`。

**字段纪律**
- 输入给的是快照，不是活引用；钩子不得依赖后续变更；
- `argsJson` 是字符串原文（与 `tool/executed.args` 同口径），改写也必须交回字符串；
- `callId` 与模型 `ToolCall.id` 同源，是跨事件关联的稳定键；`callIndex` 只是执行次序，重试/并行下不拿它冒充身份；会话层在模型 `id` 时合成的 `call-<id>` 是位置派生，**不作为 `callId` 来源**；
- 钩子读到模型原 `id` 时按缺省值处理；
- 不把 `Ledger`、`Tool`、`Toolkit` 等内部对象塞进事件——钩子只给决策所需的最小事实，防止钩子绕过管线直接调用工具。

### 3.4 接线点（施工锚点）

| 节点 | 施工位置 | 关键约束 |
|---|---|---|
| `UserPromptSubmit` | `runLoop` 构造 `ConversationState` 前 | 注入与改写必须进入初始会话，随后才 `task/started` 之后的正常装配 |
| `PreReasoning` | `runTurn` 的 `prepareContext` 前 | 注入必须先于装配，否则 `context/assembled` 与请求不一致 |
| `PostReasoning` | `conversation.assistantTurn(...)` 前 | v1 只读，不改 `toolCalls`（Q-H1） |
| `PreToolUse` | `executeGroup` 相位 A、`pipeline.adjudicate` 前 | 复用 `Prejudged` 三态（§5.3），保住组批 ask |
| `PostToolUse` | `commitSlits`、`toolExecuted` 前 | 只能追加反馈，不能回滚副作用；v1 不做显式替换（Q-H4） |
| `Stop` | `decideExit` 内 | `block` 时不发 `turn/ended`，追加续跑消息后继续循环；受 `stopHookActive` 与连跑上限约束 |

## #4. 总线语义合同

### 4.1 order 与执行序

- 钩子按 `order()` 升序串行；`order()` 相同按**装配序**（构造注入列表顺序）；
- 装配期校验：`id()` 非空且唯一，否则构造期抛（fail-loud）；
- 单个事件内，任何一个钩子拿到的是**前序钩子执行后的当前状态**（改写/注入累积可见）；
- 总线自身无状态、无可变字段；`HookBus` 可在多个任务共享，但钩子实现必须线程安全（同一实例可能被不同任务的线程并发调用）。

### 4.2 改参冲突（`PreToolUse`）

- 串行执行天然消除“完成序竞争”：后执行的钩子看到前一个改写后的 `argsJson`；
- **最终值 = 最后一个成功的 `Rewrite`；没有 `Rewrite` 则用模型原始参数；**
- 每次成功改写记 `hook/result.argsBefore`（该钩子看到的入参），形成可重放的改写链；
- `Rewrite` 必须是合法 JSON 对象：解析失败、空串、顶层非对象 → 该钩子失灵（§4.4），**不采用半成品**；
- `hook deny` 之后的 `Rewrite` 不再执行；但记录的改写仍入账（事实不撤销），不会被执行。

### 4.3 注入

- 每个 `Inject` 落为一条 USER 消息，`source=hook:<id>`；同事件多个注入按钩子执行序累加；
- 入账 `context/injected`：`source` 必填、`content` 原文、`tokens` 估算、`tool` 键可选（v6 泛化，见 §6.2）；
- 框架不消毒注入内容；钩子是应用代码（可信），但注入里若夹带外部内容，来源标记是唯一防线——与 D65 注入姿态一致：**不承诺拦截，只保证可审计**；
- `PreReasoning` / `UserPromptSubmit` 的注入在本次装配预算内计入；`PostToolUse` 的注入随同轮工具结果进入下一轮装配。

### 4.4 失灵与 fail-closed

**失灵定义（任一即触发）**：抛 `RuntimeException`、返回 `null`、返回该节点不允许的决策、`Rewrite` 非法、`Block` 缺 `continuation`、钩子 `id()` 为空。

**落点（D-H5）**
| 节点 | 失灵动作 | 为什么 |
|---|---|---|
| `PreToolUse` | 合成 `GateDecision.ASK`（`by=HOOK`），进既有人载 | 有现成的暂停/人回路，“不自动放行”的最强承重 |
| 其他节点 | 中止 run，`task/aborted{cause:"hook_failure"}`（新增 cause） | 无 gate 可落；“暂停等人”需要新的 run 级状态机，本期不做（Q-H3） |

> 与三家对照：CC/Codex/dsh 桥的钩子失灵都是非阻塞 fail-open；dsh 原生仅在 `ask` 无审批通道时降级为 deny。天枢取更严的 fail-closed，是自定合同（`extensibility.md` §3 已承诺“失灵 ask”），本文把它精确写到节点：工具节点 ask，其他节点中止。

> `ask` 已发生的副作用不可撤销：`PostToolUse` 阶段的钩子失灵无法回滚工具执行；账本保留 `tool/executed` 事实与 `hook/result(error)`。这是“事实不可撤销”的直接体现。

### 4.5 Stop 续跑与循环防护

- `Block` 必须带非空 `continuation`；空 `continuation` 视为失灵（Codex 的“空 block 被忽略”教训：静默忽略会让钩子作者误以为生效）；
- 续跑期间 `stopHookActive=true`，钩子可据此避免自我触发；
- 连续强制续跑上限 `N=3`（同一 `run` 累计 `Stop` block，缺省 3）；到顶后不再接受 `Block`，记 `hook/result(capped:true)`，按自然收工结束；
- 总轮次仍受 `maxTurns` 约束——`Stop` 续跑消耗轮次，预算耗尽走 `BUDGET_EXHAUSTED`；
- `Stop` 只作用于自然收工路径；`abort` 路径不能触发 `Stop`（§3.1）；
- 干预优先：`Stop` 后复检（D-H9, 2026-11-07 实装）：`Block` 交付在 `decideExit` 内、`hooks.active()` 之外；先于 `Stop` 执行一干干预交付侧不跑 `Stop`、直接续跑；`Stop` 执行期间到达的干预在 `Stop` 之后；
- 重复一次：命中则不写 `task/completed`、转续跑。这两条保证“人改方向”不被包装成钩子续跑，也不会因 `Stop` 刚放行而丢消息（`intervention.md` §5.1/§5.6）。

### 4.6 并发、线程与超时

- 总线串行执行；钩子自身不得开线程等待总线（递归检测：同一事件内的重入直接失灵）；
- v1 不设强制超时：进程内调用无法安全强杀、假超时只会留下“线程还在跑、账本已写失败”的双真相；合同要求钩子快速返回（建议 `<50ms`，禁止阻塞 I/O）；
- 外部 `command hook`（可 kill、可超时）列入远期（Q-H8），届时另立超时/进程组合同。

### 4.7 信任与注册

- 钩子是**应用代码**，不是模型输出；它可以读环境、写文件、做网络请求——框架不沙箱、不承诺拦截；
- 注册只发生在装配期（Runtime 构造注入 `List<Hook>`）；运行期不增删；
- 模型不能触发注册/卸载；`ExtensionRegistry` 不登记 Hook（D-H9）；
- 钩子作者对副作用负责；账本只保证“谁在哪个点做了什么”可审计，不保证钩子行为正确。

## #5. 与防线/阶梯的裁决合同（Q-D3）

### 5.1 段序

组内逐调用（模型序）：
`PreToolUse hooks`（order 升序串行）
→ `Deny` → `Prejudged.Rejected(GateDenied{by=HOOK})` → 回滚
→ `Ask` / 失灵 → `Prejudged.Awaiting(GateDecision.ASK, by=HOOK)` → 组级批 ask
→ `Pass`（可带 `Rewrite`）
→ `ExecutionPipeline` ①lookup → ②schema → ③semantics → ④LadderGate
  └ `Guard / L0/L0.5/L1–L3` 照常规判，deny 恒赢
→ 执行 → `PostToolUse hooks` → 入账/回灌

### 5.2 三条不变式

1. `hook allow` 不产生“跳过阶梯”的路径——结构上不存在该分支，而不是靠 Guard 再拦一次；
2. `hook deny` / `ask` 可归因回 `gate/decided,by="hook"`（新增 `GateAdjudicator.HOOK`，`stage=null` 不在阶梯段位内）；
3. **钩子失灵不自动放行**：工具节点 ask，其他节点中止（§4.4）。

### 5.3 接线关键：复用 `Prejudged` 三态

`executeGroup` 相位 A 已经有一个“逐调用前置裁决”的槽位（`ExecutionPipeline.Prejudged`：`Rejected` / `Awaiting` / `Admitted`）。`PreToolUse` 钩子不另造路径，直接产出同一联合：
- `Deny` → `Rejected(GateDenied)`，与管线 ④ 的 deny 同形态入账/回喂；
- `Ask` / 失灵 → `Awaiting(...)`，与管线 ④ 的 ask 一起进 `resolveAsks` 的组级批 ask——一次 `gate/asked` 承载整组 ask（D51 合同不被改）；
- `Pass`（含 `Rewrite`）必须匹配到同 `task/point/hook` 且同一关联键（`callId` → `callIndex` → `turnNo` 三级回退）的 `hook/invoked`；非工具节点无 `callIndex` / `callId` 时按 `turnNo` 配对（H-C2）。

这样做的收益：
① 组级批 ask 语义原样保留；
② `gate/decided` / `gate/asked` / `tool/validated` 的既有审计形状不变；
③ 不需要改 `ExecutionPipeline` 的六阶段与 `LadderGate` 的七段序。

顺序裁决法：钩子在 ①–③ 之前执行，因此可以“修好”模型给出的非法参数；若改后仍不合法，由 ② schema 拒绝。钩子 deny 时不跑 ①–③（没有待执行的动作，无需校验）。

### 5.4 与 Codex 的差异（有意）

Codex 的审批优先级是 **Hooks → Guardian → 用户**，`hook allow` 即终裁（`approvals.rs:453–480`）。天枢明确拒绝这一侧：它等于让扩展点绕过 Guard/LB/业务段，与 G3“deny 恒优先”和 `defense.md` §6 的“旁路无最终权”冲突。天枢取 CC/dsh 侧：`hook allow` 只是“不反对”，最终裁决权仍在阶梯。

## #6. 账本合同

### 6.1 新增事件

| 事件 | 可选 | 说明 |
|---|---|---|
| `hook/invoked` | — | `hook`（唯一 `id`）、`point`、`turnNo`、`callIndex`、`callId`（关联三联，按节点可选、两侧同源）；每个钩子每次执行一条；在 `task/started` 之后即可出现（`UserPromptSubmit` 尚无 open turn，故配对域 `task` 而非 `turn`） |
| `hook/result` | — | `hook/result(decision)`、`turnNo`、`callIndex`、`callId`（与 `invoked` 同源）、`reason`、`argsBefore`、`capped` 与 `invoked` 按 `taskId, point, hook` + 关联键三级回退配对：`callId`（缺省）→ `callIndex`（缺省）→ `turnNo`；`decision` ∈ `pass/deny/ask/rewrite/inject/block/error` |

> `callId` 的条件必须严谨：工具节点，模型给出 `ToolCall.id` 时 `hook/invoked` 与 `hook/result` 必须写入同值 `callId`；模型未给 `id`（本地合成调用）时才允许缺省并回退 `callIndex`。**不得用 `callIndex` 冒充 `callId`，也不得两者互填。**
> 配对不变式（施工时由专用测试与文档一致性测试共同执法）：
> - 同一条 `hook/invoked` 必须匹配到同 `task/point/hook` 且同一关联键的 `hook/result`；非工具节点无 `callIndex` / `callId` 时按 `turnNo` 配对；
> - `durationsMs` 非负有限；`hook` 与 `point` 非空；
> - `hook/*` 不得出现在 `task/started` 之前或 `task/completed/aborted` 之后；
> - 与 dsh 的差异：dsh 要求“必须在 open turn 内”，天枢的 `UserPromptSubmit` 在 turn 1 之前，故配对域降为 `task`（这是自研节点带来的必要偏差）。

施工修正 H-C（0.2 落稿时回写，原 0.1 契约的三处不可实现点）：
- H-C1（非工具节点无配对键）：`PreReasoning/PostReasoning/Stop` 没有 `callIndex` / `callId`，`callId` ↔ `callIndex` 两级回退落空；修正：补第三级 `turnNo` 回退；`UserPromptSubmit` 在 `task` 调用的上下文原样写入；
- H-C2（工具节点无配对键）：`PreReasoning/PostReasoning/Stop` 没有 `callIndex` / `callId`，`callId` ↔ `callIndex` 两级回退落空；修正：补第三级 `turnNo` 回退；`UserPromptSubmit` 在 `task` 调用的上下文原样写入；
- H-C3：一条 `hook/invoked` 用 `turn`，账本序取最近未配对的 `hook/invoked` 配对；且 `invoked/result` 计数必须闭合；不得因此把 `callIndex` 当身份；三条均在步骤 1 代码与测试中执法（`HookRecorderContractTest`），本表即修正后契约。

### 6.2 schema v6 与既有事件泛化

- 事件数：20 → 22，`schemaVersion 5 → 6`；
- `context/injected` 泛化：`tool` 键由必填改为可选（保持 `source` / `content` / `tokens` 必填）；工具注入仍写 `tool`，钩子注入只写 `source=hook:<id>`——同一事件记录“模型多看到了什么”，不区分两个不同事件；
- 新增归因词：`GateAdjudicator.HOOK`（wire `"hook"`）、`AbortCause.HOOK_DENIED`（`"hook_denied"`）与 `HOOK_FAILURE`（`"hook_failure"`）；
- 改参审计：`tool/executed.args` 最终值 + `hook/result.argsBefore` 记改写前值（仅变更时）。两者合起来回答“谁改的、原值是什么、最终执行了什么”；
- 已同步落地（步骤 1）：TRD 5A 与 ledger.md 已改 22 类/v6 口径，`LedgerCatalogConsistencyTest` 双向断言与代码同步；`context/injected.tool` 可选在 `DomainEvent.requiredIf` 两处执法。

### 6.3 重放证据（验收用）

一次真实的 `PreToolUse` 改写应能重放出完整因果链：

```
hook/invoked(hook=redline, point=PreToolUse)
hook/result(hook=redline, decision=rewrite, argsBefore={...})
gate/decided(stage=null, by=hook|rule, verdict=allow)
tool/executed(args=改写后)
```

`Stop` 续跑应能重放：`hook/result(block)` 新增 USER 消息（可由会话事件与 `context/injected` 对应）→ 下一轮 `turn/started` → 最终 `turn/ended(completed)`；到顶时能看到 `hook/result{capped:true}`。

## #7. 消费样本与验收（D38 门）

### 7.1 首个真实业务装配（D-H8）：`Stop` × 答复契约层（v0.5）

**首个真实业务装配（D-H8）：`tianshu-pilots/tianshu-pilot-retention` 的 Stop 钩子**
- 业务意图：模型准备自然收工时，最终答复必须包含“挽留原因码 + 下一步建议”两个约定字段；缺失则拦住收工，注入一句定向提醒，强制绕一轮补齐；
- 为什么是 `Stop` 而不是现有机制：这发生在“无工具调用的退出点”，`GateStage` 管不到、`ContextSource` 管不到、Skill 也不执行——六节点里只有 `Stop` 能表达这类拦截；
- 为什么不是为了选流而选：挽留 pilot 的最终答复质量是真实验收指标，缺失字段会导致下游无法归因。

两条验收（红先后跑）：
1. 答复缺字段 → `Stop` 钩子 Block → 续跑一轮 → 补齐后 `COMPLETED`；账本因果链完整；
2. 连续 3 次 Block → 第 4 次不再续跑，`hook/result(capped:true)` + `turn/ended`，任务不失控。

装配配点：`RetentionPilot.builder.hooks(List<hook>)` 传给 `AgentRuntime.builder.hooks(...)`；空表=不启用；
- 单测：`RetentionPilotGuardTest`（7 条业务 + 4 TCK 3）——缺字段 → Deny；改参重试 → 符合目标；账本 `gate/decided{by=hook, verdict=deny, reason=hook_denied}` + `tool/validated{reasongate-notmatch}`；
- 效果实验（`RetentionHookEffectSmokeTest`，手动同构）：A 臂 `hooks=[]`、B 臂 `hooks=[RetentionReplyGuard]`；系统提示词同 pilot 数据，交错各 N 次；指令不含两个字段以天花板效应；记录字段命中、轮廓、模型调用数、token、`hook/result` 的 `block/pass` 与 `durationsMs`、墙钟耗时；判断分两类：① 模型有重写，② 模型遵守新断言（`COMPLETED`、账本成功、只该边界）。A 臂字段只记录不校验，那是被测链路；B 臂 `block` → 续跑 → `pass`，且提醒稳定进入第二次请求、模型始终不遵守时该链路封挡（判断先红后绿）。`execute` 交错排布两臂跑通。

**真值数据（2025–11–06，Qwen3-235B-A22B / 京东云 OpenAI 兼容网关；正式批次 `runs=3` 交错的数据，连同先前试验合计 6 次/臂。字段结果与下表一致）**

| 臂 | 字段命中（原因码/建议） | 轮均值 | 模型调用均值 | token in/out 均值 | Stop 钩子 block/pass | 钩子耗时均值 | 墙钟均值 |
|---|---:|---:|---:|---:|---:|---:|---:|
| A（无钩子） | 0/0 | 3.0 | 3202 | 150 / 0 | 0/0 | — | 2.34 s |
| B（有钩子） | **3/3 / 3/3** | 4.0 | 4470 | 188 / 3 | 3/3 | 0.33 ms | 3.35 s |

**判读**
1. 天花板效应不存在：指令只要求“三句挽留建议”，A 臂 6 次里一次也没自发写出两个字段——缺口是真缺口，不是模型没完成任务；
2. 框架承诺兑现：B 臂 6/6 命中，且每次都是 `Stop` block → pass 3 次、等 `capped`；钩子没有触及拦截硬限流、模型读到定向提醒后改写到位；
3. 代价可预期且集中在模型：每次 +1 次模型调用、+1268 输入 token（约 +40%）、+38 输出 token、墙钟 +1.0 s；钩子自身 0.33 ms/run。可忽略。换言之，这项验证买的是“多一次模型往返”，不是框架开销；
4. 极限是边界估算：首轮 `runs=3` 在第三次 B 打满同样提醒的阈值（`429 request limit for model` 偶然 FATAL）。校验已加 `tianshu.smoke.pauses[]`、`maxRetries=3`、`retryBackoffBaseMs=10000`，正式批次用 `pausesMs=12000`、`maxRetries=2`、`retryBackoffBaseMs=30000` 跑通。

**不能保证**：N=3/臂、单模型、单网关、单一任务与单一样例，无统计显著性；“一次 block 就纠偏”是 Qwen3-235B 在该任务上的行为，不能外推为所有模型/任务的线验胜率。**可复用结论**：`Stop` 钩子把“自然收工”变成“带业务契约的收工”，其收益在真模型上成立，定价是一轮模型往返。

### 7.2 第二个真实业务装配（v0.9）：`PreToolUse` × 产物层

- 业务意图：`pilot` 的 TRD 合同落仓 `write_trd_contract` 之前，`content` 必须含“回滚方案：<非空值>”；否则 `Deny` 并给定出路，模型改参重试。这里刻意不用 `Rewrite`：回滚范围与步骤是业务判断，框架代写等价于交付物一句钩子拒绝，纠正模型。
- 为什么是 Hook 而不是现有机制：`SchemaGuard` 只管类型形状，`LadderGate` 管阶段与射程（“能不能写 TRD”），都不看正文语义；等工具自身在副作用里判，合同已经落仓。只有“入参成形后、执行前”的 `PreToolUse` 能表达这一层。

装配配点：
- 业务件：`tianshu-pilots/tianshu-pilot-insdev/.../hook/TrdRollbackGuard.java` ——只对 `write_trd_contract` 生效，判定“字段名 + 冒号 + 非空值”（中英文冒号均可）；`content` 缺失或 JSON 不合法时 `Passes`（把更准确的 schema 出路留给管线，避免双报错误）；
- 装配口：`InsdevPilot.builder.hooks(List<hook>)` 透传；空表=不启用；
- 单测：`TrdRollbackGuardTest`（7 条业务 + 4 TCK 3）——缺字段 → Deny；改参重试 → 符合目标；账本 `gate/decided{by=hook, verdict=deny, reason=hook_denied}` + `tool/validated{reasongate-notmatch}`；“`schema invalid`” + `tool/executed` 为空，一次且仅一次 `Stop`；事件顺序正确；模型 JSON 不标准（`content` 与正文及字段名不等）不算；
- 效果实验（`InsdevHookEffectSmokeTest`，手动同构）：A 臂 `hooks=[]`、B 臂 `hooks=[TrdRollbackGuard]`；系统提示词同指令 pilot 数据，交错各 N 次；指令不含“回滚方案”以天花板效应；验证有效性两同构：`List<repos>` 合法、不另独立校验白名单；`content` 是否存在是观测值不是断言；A 臂可能不写、那是缺口数据；B 臂产物由承诺到强报红（并打印可执行过的工具与最终落仓用于归因）。已过校验工具如 `InsdevHookEffectSmokeHarnessTest` 5 条干跑：A 臂有记录缺口、B 臂 deny → 改参 → 合格、交付不报错、承诺链路校验、隔离判定优先。

**真值数据（2026–11–06，Qwen3-235B-A22B / 京东云 OpenAI 兼容网关；正式批次 `runs=3` 交错，`pausesMs=20000`、`maxRetries=3`、`retryBackoffBaseMs=30000`）**

| 臂 | 落仓合同带“回滚方案” | 轮均值 | 模型调用均值 | token in/out 均值 | PreToolUse 钩子 deny/pass | 钩子耗时均值 | 墙钟均值 |
|---|---:|---:|---:|---:|---:|---:|---:|
| A（无钩子） | 0/3 | 3.0 | 6589 | 441 / 0 | 0/0 | — | 6.13 s |
| B（有钩子） | **3/3** | 3.0 | 9809 | 844 / 3 | 3/15 | 2.0 ms/run | 11.11 s |

**判读**
1. 天花板效应不存在：A 臂 3/3 都把 TRD 合同写进了仓，而 0/3 自发写回滚方案——缺口是真实的，不是模型没做完任务；
2. 框架承诺兑现：B 臂 3/3 落仓带字段，且每轮都是第一次被拒、输出后一次改参补齐（`deny` 3 / `pass` 16——其余 16 次放行是 `list_repos` 等其它工具的调用，不是反复当同一动作）；零 `ask`、零重试；
3. 代价仍集中在模型：每次 +1 次模型调用、+3229 输入 token（约 +49%）、+403 输出 token（约 +91%）、墙钟 +5.0 s；钩子自身约 2 ms/run。这项验证买的同样是“多一次模型往返”，不是框架开销；
4. 与前例不重复：A 臂也完整走完第一到第四阶段工具链；两例差异只在落仓正文。所附“能不能做”：本钩子“做出来的产物不合业务”给一个平顶。

**合同先行判据（若样本延期：v0.5 起已由实际样本满足 C1–C3）**
- C1：TRD 主文点名一个真实业务装配与两条验收测试；
- C2：样本必须使用至少一个现有机制无法表达的节点（`Stop` / `UserPromptSubmit`）；
- C3：账本必须能重放“调用–结果–下游事件”的完整因果；
- C4：未满足 C1–C3 前不写总结实现，只保留合同与词表——Hook 是欠账，不是 SandboxBackend 式的有意留白。

### 7.3 五节点业务样本与分级证据（v1.0）

为什么补这一轮：v0.9 前，六节点中只有 `Stop`（retention）与 `PreToolUse`（insdev）有业务装配；另外四点的证据全部来自 core 通用接线测试——“每个节点在真实业务里该拦什么/为什么”没有可评审的答案。本轮把四点的样本全部落在 `pilot-retention.hook`，使 retention 成为**五节点业务样本试点**（insdev 保持 `PreToolUse` 单点，避免样本被摊薄）。

**四个样本（节点 × 决策 × 业务契约）**
| 节点 | 样本 | 决策 | 业务契约 | 为什么必须在这个节点 |
|---|---|---|---|---|
| `UserPromptSubmit` | `RetentionIntakeGuard` | Deny / Inject / Pass | 指令必须锁定唯一商家 `shop-\d+`；否则 Deny + 改写出路；含动词词（发送/短信/站内信/报名/解约）→ Inject 审批提醒 | 无主体指令过不了 LL，但白框统一拦截；审批提醒只有先于模型到才有效 |
| `PreReasoning` | `RetentionConvergenceBriefing` | Inject / Pass | 从第 3 轮（可配）起每轮注入；轮次预算有限、不得扩大查证、证据不直接给结论建议 | 原生生效，但拦不住第 5 轮还在查证 |
| `PostToolUse` | `RetentionEvidenceFeedbackHook` | Inject / Pass | `past_cases` 相似度 `< 0.75` → 要求最终答复写“兜底依据：<非空>”；业务工具 `ok=false` → 失败处置（禁止重试）；同样要求兜底 | 底依据：`RetentionToolEvidence` 才知道相似度；`PreToolUse` 看不到结果，`Stop` 太晚（答复已写完） |
| `PostReasoning` | `RetentionTurnObserver` | Pass（仅观测） | 按 `taskId` 隔离、`token` 最后 `stopReason`（`ConcurrentHashMap` 分桶）；合同只允许 Pass——这是“只读接入”的合法用法（评估/调优观测），同时把此栏不能不连贯的边界讲清 | 评估/调优观测；同时把此栏不能不连贯的边界讲清 |

判定格式与形状纪律：`intake/convergence/evidence` 是纯函数（只读当次事件）；参数非法、`rendered` 无法解析相似度 → Pass，交给管线下游接着（与 `TrdRollbackGuard` 同口径）；证据只认 `RetentionTools.PAST_CASES` 与业务工具失败，框架工具不碰。样本复用 `RetentionTools` 工具常量名；新增结构边 `hook → tools`（arch test 已登记，与示例理由）。

**分级证据（本轮最关键的诚实标注）**
| 节点 | 业务验收（干跑，进 C1） | 真模型效果数据 |
|---|---|---|
| `UserPromptSubmit` | ✅ `RetentionIntakeGuardTest`（7 条主体等模型调用前，`ABORTED` / 写动词注入进首个请求 / 只读不读伤 / 链路口径） | ❌ 无（等真实业务需要再跑） |
| `PreReasoning` | ✅ `RetentionConvergenceBriefingHookTest`（7 阈值边界 / 真 Runtime、第三轮请求模型增量 / 阈值可配 / 非目标节点） | ❌ 无 |
| `PreToolUse` | ✅ `TrdRollbackGuardHookTest` | ✅ B 臂（见下） |
| `PostToolUse` | ✅ `RetentionEvidenceFeedbackHookTest`（7 聚合口径 / 不致结果 / `taskId` 隔离 / 非目标节点） | ✅ A 臂（见下） |
| `Stop` | ✅ `RetentionReplyGuardHookTest`（57.1 A / 57.2 A / 57.2 B） | ✅ 57.1 A / 57.2 A / 57.2 B / 3/3 |
| `PostReasoning` | ✅ `RetentionTurnObserverHookTest` | ❌ 无——合同只允许 Pass，本轮也不做效果实验 |

`PostToolUse` 真跑装置与数据（2026–11–06，Qwen3-235B-A22B / 京东云 OpenAI 兼容网关；A 臂 `hooks=[]` vs B 臂 `hooks=[RetentionEvidenceFeedback]`，交错各 3 次，`pausesMs=20000`、`maxRetries=3`、`retryBackoffBaseMs=30000`）：
- 任务锚：稀疏商家 `shop-1003`（`recall=0.0`，低证据分支必触发）；指令要求先 `vendor_profile` 再 `past_cases`；**判别不碰“兜底依据”——A 臂才有真实缺口。**
- 校验条件比 `Stop` 实验多一层：B 臂每次必须至少一次 `past_cases` 成功执行 + 至少一条 `PostToolUse` 注入，否则判“实验无效”（而非钩子无效）。A 臂零钩子事件、两臂工具只读、账本成链同断言。

| 臂 | 兜底字段命中 | 轮均值 | 模型调用均值 | token in/out 均值 | PostToolUse 钩子 inject/pass | 钩子耗时均值 | 墙钟均值 |
|---|---:|---:|---:|---:|---:|---:|---:|
| A（无钩子） | 0/3 | 2.3 | 1950 | 122 / 0 | 0/0 | — | 52.4 s |
| B（有钩子） | **3/3** | 3.3 | 3076 | 182 / 3 | 3/3 | 0.33 ms | 2.58 s |

A 臂含一次 152 s 的网关响应偏慢（另两次 1.9 s / 3.1 s）；墙钟均值被这一次拉高，不作为代价口径。

**判读**
1. 天花板效应不存在：A 臂 3/3 都执行了 `past_cases` 并看到“相似度 0.0”，仍 0/3 自发写兜底依据——缺口真实，B 臂补齐归因成立；
2. 框架承诺兑现：B 臂 3/3 命中，每次只有一条 Inject；3 条 Inject 对应 3 次运行的 `past_cases` 结果；其余 7 次 pass 是 `vendor_profile` / `ins_knowledge` 等非目标或高证据调用；模型读到后下一次补齐即可，无需反复；
3. 代价仍集中在模型：均值 +1.0 轮、+0.3 次模型调用、+1126 输入 token（约 +58%）、+60 输出 token；钩子自身 0.33 ms/run。同 `§7.1/§7.2` 结构：保证买的是模型往返，不是框架开销；
4. 校验教训（写进测试逻辑）：“钩子没触发”与“钩子无效”必须可区分——`RetentionPostToolUseEffectSmokeHarnessTest` 5 条里专门有一条先验红：B 臂从不查 `past_cases` 时断言必须“实验无效”。另一条先验红：“注入发生但模型仍缺字段”时承诺断言失败。

**不能保证**：N=3/臂、单模型/单网关/单任务，无统计显著性；只证“字段存在且非空”，不证兜底建议内容正确；其余三节点（`UserPromptSubmit` / `PreReasoning` / `PostReasoning`）没有真模型效果数据——它们只有干跑接线证据，不能声称“在真模型上有效”。`PostReasoning` 按合同只允许 Pass，本轮也不做效果实验。

## #8. 深钻：三家源码证据与可复现设计决策

### 8.1 事件目录

| 断言 | 源码位置 |
|---|---|
| CC 有 ≈27 个事件（`PreToolUse/PostToolUse/PostToolUseFailure/Notification/UserPromptSubmit/SessionStart/SessionEnd/Stop/StopFailure/SubagentStart/SubagentStop/PreCompact/PostCompact/PermissionRequest/PermissionDenied/Setup/TeammateIdle/TaskCreated/TaskCompleted/Elicitation/ElicitationResult/ConfigChange/WorktreeCreate/WorktreeRemove/InstructionsLoaded/CwdChanged/FileChanged`） | `src/entrypoints/sdk/coreTypes.ts:25–56` |
| CC 输入公共底座 `session_id/transcript_path/cwd/permission_model/agent_id/agent_type`；`PreToolUse` 加 `tool_name/tool_input/tool_use_id`；`PostToolUse` 再加 `tool_response`；`Stop` 加 `stop_hook_active/last_assistant_message`；`UserPromptSubmit` 加 `prompt` | `src/entrypoints/sdk/coreTypes.generated.ts:69–200` |
| CC 输出按事件集合：`PreToolUse` `permissionDecision`、`permissionDecisionReason`、`updatedInput`、`additionalContext`、`updatedMCPToolOutput`；`PostToolUse` `updatedInput` 按顺序后覆盖 | `hooks.ts:2957–3020`；`src/services/tools/toolExecution.ts:877–880` 场景同样 |
| Codex 有 ≈11 个事件，**没有 `Pre/PostReasoning`**；`codex-rs/src/hooks/src/sync/hook_response_schema`；Codex 支持 `PreToolUse`、`post_tool_use.rs`；输出 `hook_events`、`should_block`、`block_reason`、`additional_contexts`、`updated_input` | `codex-rs/` |
| dsh 原生是类型化拦截点（`session-start/pre-step/tools-pre-execute/tools-execute/tools-post-execute/tool-result/turn-stopping`），不是 JSON 目录；方言 payload 只存在于桥；`agents/notes/implemented/feature/2026-06-30-interception-extension-points.md`；`packages/hooks/README.md` | — |

**决策**：天枢保留六节点，不追平 27/11；`Pre/PostReasoning` 字段自定（三家无先例），`PostReasoning` 首期只读。

### 8.2 执行序与改参

| 断言 | 源码位置 |
|---|---|
| CC 钩子并行执行；`all()` 用 `Promise.race` 按完成序产出 | `src/utils/hooks.ts:2881`；`src/utils/generators.ts:34–60` |
| CC 权限行为为“`deny` > `ask` > `allow`”，与到达顺序无关（pass-through 场景同样）；`hooks.ts:2957–3020` 场景同样 | `src/services/tools/toolHooks.ts` |
| Codex 并行（`FuturesUnordered`），报告按最终序、改参冲突按顺序取最新（`latest_updated_input`） | `codex-rs/hooks/src/engine/dispatcher.rs:100–185`；`events/pre_tool_use.rs:149–167` |
| Codex 的 `allow` 只有同时带 `updatedInput` 才被接受；裸 `allow` 记 `Failed`；`ask` 不支持 | `pre_tool_use.rs:213–291` |
| dsh 原生：`allow` 只有 `material=false`；`pre-tool-execute` 只有 `allow/deny/ask`；参数不可改（`registry seals arguments before policy`） | `packages/core/tools/src/index.ts:583–592`；Agent Note |
| dsh 合并：`deny > ask > allow`；`continuation=false` 首个粘滞；`additionalContext` 按 hook 序累加；`updatedInput` 桥新增但不生效 | `packages/hooks/protocol/src/merge.ts`；`README.md` |

**决策**：取 CC/dsh 侧，拒绝 Codex 侧的改参能力 → 串行、`order` 升序、后者看见前者、最后成功改写稳定；方便账本重放。

### 8.3 权限优先级

| 断言 | 源码位置 |
|---|---|
| CC：`hook allow` 不能绕过 `settings` 的 `deny/ask` 规则；`hook deny` 立即返回 | `src/services/tools/toolHooks.ts:329–440` |
| Codex：审批优先级 `Hooks → Guardian → 用户`；`hook allow` 即终裁 | `codex-rs/core/src/approvals.rs:453–480` |
| dsh：策略 waterfall 之后的 guard 只能 `deny` / 弃权；无法把拒绝翻回放行 | `packages/core/tools/src/index.ts:704–711` |
| 天枢：Guard monotonic、deny 恒优先（G3）；`hook allow` 无最终权——“已登记但无法否决对象” | `defense.md` §6/Q-D3；`LadderGate.java` 类注释 |

### 8.4 失灵语义

| 断言 | 源码位置 |
|---|---|
| CC：仅 `exit 2 + stderr` 阻塞；其他非零退出/超时/取消均为非阻塞错误（fail-open） | `src/utils/hooks.ts:2784–2833`；`:2609/:2618` |
| CC：`exit 2 + stderr` = Blocked；其余失败记 Failed，非阻塞（fail-open） | `pre_tool_use.rs:213–291` |
| dsh：执行器拒绝/基础设施故障抛 `exitCode: undefined` 的非阻塞错误；仅 `ask` 无审批通道时降级为 deny | `hook-protocol/README.md`；`packages/core/tools/src/index.ts` 事件文档 |
| 天枢：保留 fail-closed 承诺并精确到节点（工具节点 ask，其他节点中止）——这是天枢的自定合同，三家无直接先例，必须显式写清 | `extensibility.md` §3；`extension-lifecycle.md` §1 |

### 8.5 账本

| 断言 | 源码位置 |
|---|---|
| dsh：记录 `hook/invoked` + `hook/result`（含 `decision/exitCode/stderrSummary/durationMs`），按 `handlerId` 配对；只在 open turn 内；`SessionStart` 不入账 | `hook-protocol/src/events.ts`；`invariant.ts`；`README.md` |
| Codex：发 `HookRunSummary`（`Running/Completed/Failed/Blocked/Stopped`） | `codex-rs/protocol/src/protocol.ts:1476–1632` |
| Codex 工具钩子事件带 `tool_use_id`；同一次工具调用的前后钩子稳定 id 关联；调用序不承担身份 | `codex-rs/hooks/src/core/hook_runtime.rs` |
| 天枢：23 类事件；`schemaVersion=7`（干预 `v1.0` 交付后；`hook v0.5` 实装时为 22/v6）；**账本组件 D84 后视 24/v9**；目录一致性由 `DomainEvent.archtest:LedgerCatalogConsistencyTest.java` 双向断言 | TRD 5A |

**决策**：取 dsh 的配对形状 + Codex 的稳定调用键 → 天枢把节点调整配对域到 `task`，而非 `turn`；工具节点优先 `callId`、缺省回退 `callIndex`。

### 8.6 机制卡（五问：源码/意图/收益/不足/启示）

| 机制 | 意图 | 收益 | 不足 | 天枢启示 |
|---|---|---|---|---|
| CC 27 事件 | 全生命周期可插 | 覆盖细、面大、实现/文档/兼容成本高 | 六节点够用，新增节点必须带消费样本 | — |
| CC 并行 + 完成序 | 降延迟 | 快 | 改参不确定、难重放、串行换确定性 | — |
| CC `allow` 不越 `settings` | 防扩展放权 | 安全 | 规则面仍可被误配 | 天枢更进一步：`allow` 不越整条阶梯 |
| Codex hooks 优先 | 让可靠钩子兜底 | 扩展可绕过防线 | G3 不可破 | — |
| dsh 类型化点 + monotonic guard | 策略与宪法分离 | 权限不可被策略反转 | 生态要翻译 | `PreToolUse` 复用 `Prejudged`，不另造路径 |
| dsh 拒绝按 `hook/*` 配对 | 审计可追溯、因果可重建 | 要求轮内 | 无双向真相 | 天枢把配对域放到 `task` |
| dsh `hook/*` 配对 | 可审计、因果可重建 | 要求轮内 | 无双向真相 | 天枢把配对域放到 `task` |
| dsh 改参必须付 `argsBefore` 审计账 | 可审计 | 可审计 | 改参必须付 `argsBefore` 审计账 | — |

## #9. 设计裁决（D-H1–D-H10，2026-11-06 已批准）

| 编号 | 议题 | 裁决 | 理由 |
|---|---|---|---|
| D-H1 | 事件目录 | 六节点全保留；`PostReasoning` 首期只读 | 无先例、改 `toolCalls` 会与已写会话打架（Q-H1） |
| D-H2 | 改参 | 允许有序串行 + `argsBefore` 审计 | 兑现 TRD 既有承诺；审计成本必须付 |
| D-H3 | 顺序/冲突 | 串行、`order` 升序、最后成功改写胜 | 确定性、可重放 |
| D-H4 | Q-D3 | `hook allow` 不短路；deny 恒优先 | 扩展不可绕过 Guard；G3 拒绝 |
| D-H5 | fail-closed | 工具节点 `ask`；其他节点中止（新增 cause） | 无 gate 可落时不假装有人载 |
| D-H6 | 账本 | 新增两事件 + schema v6；`context/injected` 泛化；`GateAdjudicator.HOOK`、两个 `AbortCause` | 可归因、可重放 |
| D-H7 | 本体 | `components/hook.md`；Hook 横跨 gate/runtime/ledger，不是干预通道的子集 | 独立文档 |
| D-H8 | 消费样本 | `pilot-retention` Stop 钩子；`insdev` `PreToolUse` 钩子 | 现有机制不可表达；D38 要求 |
| D-H9 | 注册信任 | 仅应用装配注册；模型不可自主注册；不并入 `ExtensionKind` / `Registry` | 拦截与挂接型生命周期不同 |
| D-H10 | 开放 | 进程内 Java SPI；外部 `command hook` 远期 | 先立合同与最小消费面，避免过早官方 |

> D-H6 的连带改动清单（施工时同步）：`DomainEvent` 两新事件、`PayloadKeys`、`EventRecorder`、`TRD.md` §5A（20–22 / v5→v6）、`ledger.md` 目录表、`LedgerCatalogConsistencyTest`；`GateAdjudicator.HOOK`；`AbortCause.HOOK_DENIED` / `HOOK_FAILURE`；`context/injected` 的 `tool` 键可选。

## #10. 开放问题（Q-H）

| # | 问题 | 当前倾向 |
|---|---|---|
| Q-H1 | `PostReasoning` 是否允许改 `toolCalls` | v1 只读；要在写会话前拦截，涉及 `assistantTurn` 顺序，放后续 |
| Q-H2 | 多个 `ask` 是“短路一次全问”还是后续 | 取收集（与组级批 `ask` 一致，一次暂停同组全组） |
| Q-H3 | 非工具节点失灵是否要支持 `run` 挂起而不是中止 | 本期中止；挂起需要新的 `run` 级状态机，成本高 |
| Q-H4 | `PostToolUse` 是否允许“替换呈现”而不只是追加反馈 | v1 只追加；替换涉及 `ShapedResult` 不可变与预接口口径 |
| Q-H5 | `context/injected` 的 `tool` 键泛化，还是新增 `hook/context/injected` | 泛化（一事件一语义，避免事件目录膨胀） |
| Q-H6 | `GateAdjudicator.HOOK` 是否由 `pilot` 按 `by` 聚合的统计口径影响 | 新增增值不改旧值；投影需补一档（施工时回写 pilot 文档） |
| Q-H7 | 钩子注册是否要并入 `ExtensionRegistry` 的来源簿记 | 不并入（D-H9）；若未来需要“这批钩子来自谁”，只借来源字段，不借 `kind` |
| Q-H8 | 外部 `command hook` 与 `SessionStart/SessionEnd/Subagent` 等节点是否列入远期 | 列入远期；触发=出现真实消费方 |
| Q-H9 | 钩子内再触发工具（模型重入）如何界定 | 算总线重入；钩子若自行调用工具不受框架保护，需在权责卡写明 |
| Q-H10 | 注入内容是否要去做长度/预算估算兜底 | v1 不限长（预算估算兜底）；去重不做（可能改变语义） |
| Q-H11 | 是否引入 `hook matcher`（注册期按节点/工具过滤） | v1 不做；每个钩子收全部事件；触发=该业务装配出现 ≥3 个钩子且分发开销可测，或出现工具别名需求；届时合同须匹配 `point × tool name ×` 显式谓词、未知/别名处理、与 `order()` 的关系 |

## #11. 明确不做（边界宣言）

- 不做 Hook 的文本注入检测/沙箱（沿用 D65 注入姿态：不承诺拦截）；
- 不做运行期热注册/卸载；
- 不做跨节点事务与回滚；
- 不做外部进程钩子、工作区信任、管理面开关；
- 不做 Plugin 打包分发（`skill+hook+command` 的组分分属 Plugin 域）；
- 不改 `ExecutionPipeline` 六阶段与 `GateStage` 业务段同一线只在 Runtime；
- 不做 `SessionStart/End`、`Subagent`、`Compact`、`Notification` 等节点（无消费样本）；
- 不做 `Hook matcher` / 注册期过滤（Q-H11：第 3 个钩子出现且开销可测时再立合同）。

## #12. 测试合同（M5 验收）

| 层 | 用例 |
|---|---|
| 单元 | `order` 稳定性（同序按装配序）；`deny/ask/allow` 聚合；改参链路与 `argsBefore`；非法决策/非法 JSON/缺 `continuation` → error；`Stop` 连跑上限与 `capped`；递归检测；`callId` 条件必缺与缺省 |
| 回退 | 真 Runtime + 真 `LadderGate`：`hook deny` 短路且回喂；`hook allow` 仍被 Guard deny；`hook ask` 与 gate ask 合成一次 `gate/asked`；改参后 schema/gate 看到新参；`PostToolUse` 反馈进入下一轮 |
| 接线 | `ToolCall.id` 原样进入前后两个钩子事件；`hook/invoked` / `hook/result` 配对（优先 `callId`、回退 `callIndex`、`task` 级配对对 `UserPromptSubmit` 无 open turn）；`context/injected` 无 `tool` 键；`gate/decided,by=hook`；重放 |
| 因果链 | 崩溃闭合不受影响； |
| 账本 | `DomainEvent` 双向一致；core 依赖白名单；`Hook` 不依赖 `integrations`；`HookBus` 不持 `Ledger`（静态断言） |
| Pilot | `retention` 五节点样本：`Stop`（缺字段续跑 / 连跑到顶）、`UserPromptSubmit`（缺主体等模型调用拒绝 / 写动词注入提醒）、`PreReasoning`（轮次注入提醒）、`PostToolUse`（证据兜底提醒）、`PostReasoning`（只读不做效果实验）；`insdev` `PreToolUse` 单节点 |

> （注：部分内容由豆包 AI 生成）