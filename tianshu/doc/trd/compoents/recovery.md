# 组件 TRD：崩溃恢复（RecoveryService / RecoveryPlan / AgentRuntime.resume）

版本：0.1（2026-11-08，**待评审—批准前不动码**）
里程碑：M6 候选。定位 = 账本 I3 / §4.2 的组件化兑现，不是新战场
施工基线（2026-11-08 立项实测快照）：全反应堆 **1350 全绿**（core 525 / selection 504 / gateway 20 / mcp 58 / retention 164 / insdev 79）；账本 `schemaVersion=8`、事件目录 **23** 类
上游：【总 TRD §0/§1B/§5A】（../TRD.md）、【账本】（ledger.md）§4、【运行时】（runtime.md）、【防绕】（defense.md）§5.2/Q8、【干预】（intervention.md）§7.3、【11.4b 崩溃恢复】（../../../11_reliability/11.4b_crash_recovery.md）
证实来源：本仓库代码（符号名优先，行为为 2026-11-08 基线辅助）；CC / Codex / dsh 三方源码结论沿用 11.4b §11.4b.2，本文不重复勘察
深度目标：读完能独立施工—每个崩溃窗口"账本里剩什么、重建出什么、哪些动作绝不做"都有判定表

---

## 1. 门面（三段式）

**我提供什么**

- `RecoveryService`：会话级勘察（`inspect`）与恢复装配（`open`）—定位最后一个任务、判定崩溃断点、闭合旧任务、产出 `RecoveryPlan` 与新 `Ledger`；
- `RecoveryPlan`：从账本投影出的**可直接喂回 Runtime 的事实包**（恢复用消息链、轮号偏移、审批事实、干预缺口、补丁清单）；
- `AgentRuntime.resume(TaskContext, RecoveryPlan.Continue)`：从最后一个模型检查点续跑，轮号接续、预算守恒；
- 账本 v9 新增 `task/resumed` 事件与四组补字段（让"模型看过什么"可被精确重建）；
- 非幂等边界：新增 `ToolSemantics.idempotent()` 与 `ToolSkipCause.RECOVERY_UNKNOWN` — **未落账的执行一律不重做**；
- 审批重水化与干预折叠：**未裁决的** `gate/answered{allow}` 续跑不重问（`gate/decided` 已出现的调用再发须重问）；丢正文的干预诚实降级。

**我不做什么**

- 不做跨会话续做（新 Session 装载旧 Task 是本组件的推广形态，Q-R7）—归总纲 §5 组件索引第 11 行「接入层」：那是服务如何寻址会话、授权握手、触发线路的问题；本组件只出事实与计划原材料（`inspect` 报告 / `Continue`），不决定装到哪个新会话里；
- 不做分布式接管 / 多进程并发（R1 仍由 `FileLedgerStore` 的 `FileLock` fail-closed）；
- 不做运行中 checkpoint（内核转储式暂停/恢复，intervention.md §6.4 已裁决不做）；
- 不做非幂等副作用的完美恢复（开放问题，见 11.4b 与 Q-R3）；
- 不替业务决定要不要续跑—续跑是调用方显式动作，失败边界 fail-loud；
- 不重建钩子 / 干预的**外部未交付输入**（收件箱不落盘，D-I6 不变）。

**何时读我**

- 实现 `tianshu-server` 的任务崩溃后续跑接口时；
- 排查"续跑后模型为什么重复说 / 重复调 / 不认账"时；
- 新增工具、要声明能否重做时（§6.4）；
- 改账本事件 / 字段、评估对恢复投影的影响时（§7.3）。

---

## 2. 现状盘点：已有什么、缺什么（先纠正一句错话）

立项口径曾写作"账本 I3 + §4.2 合同已写、**代码零实现**"。这句不对，逐项核过后：

| 能力 | 现状 | 证据（符号） |
|---|---|---|
| 崩溃闭合合成 | ✅ 已实现 | `Ledger.closeOrSynthesize()`：尾事件非终态 → `task/aborted{cause:"crash", synthesized:true}`；`LedgerTest` · `M0VerticalSlice` 已覆盖 |
| 平行截断 / 文件锁 / fsync | ✅ 已实现 | `FileLedgerStore`（R1 `FileLock` fail-closed、R3 双条件截断、N=1 fsync） |
| seq 断点续写 | ✅ 已实现 | `Ledger` 构造：`seq = new AtomicLong(store.maxSeq().orElse(-1L))` |
| 会话只读快照 | ✅ 已实现 | `ConversationState.snapshot()` / `messagesFrom()` |
| 审批记忆写入原语 | ✅ 已实现 | `ApprovalCache.rememberHumanAllow(session, task, tool, argsJson)` |
| 账本 → 会话状态投影 | ❌ 无 | 不存在任何"事件 → 消息链"的生产代码 |
| `resume` 入口 | ❌ 无 | `AgentRuntime` 只有 `run(TaskContext)` 与 deprecated 三重重载；`runLoop` 固定 `turn=1` 起、`ContextRequest(...,1)` |
| 检查点提取 | ❌ 无，且 v8 信息不足 | `context/assembled` 不记历史起点 / 尾部 / `baseSystem`（§5.1） |
| 残缺轮次就地补丁 | ❌ 无 | `tool/executed`、`tool/validated`、`tool/skipped` 均不带 `callId` / `callIndex`；`schema_invalid` 的 `remedy` 不是回喂原文（§5.4） |
| 恢复事件 | ❌ 无 | 事件目录 23 类，无 `task/resumed` |
| 审批重水化 | ❌ 无 | `ApprovalCache` 进程内存（Q8），崩溃即失；`ToolGate` 接口不暴露缓存 |
| 干预崩溃折叠 | ❌ 半 | **未交付侧已折** `dropped(crash)`（`intervention.md` §7.3，不补写）；**已交付但正文未留账** → 重建缺口（§9） |
| 非幂等边界 | ❌ 无 | `ToolSemantics` 无幂等位；恢复无法判定"能不能重做" |

> **施工现状（2026-11-09，S1–S6 已落地）**：上表"❌"是立项基线，逐项处置如下—
> - 投影 / resume / 检查点 / 补丁 / 恢复事件由 S1–S4 关闭（§11.2 改动表即交付清单）；
> - 审批重水化由 S5 关闭（`approvals()` 事实 + `ToolSemantics.idempotent()` 位 + 装配样例）；
> - 干预崩溃折叠维持"半"：未交付侧折 `dropped(crash)` 不变，已交付正文走正文丢失 `delivered_content_lost` 标记（§9；S3 报告层已覆盖）；
> - S6 收口两条端到端：T14 真子进程 `halt(137)`（§12 落点）验进程级事实；T15 真 pilot + 真磁盘账本验业务领域事实（不重复扣减 / 不重复答复）；全反应堆 `mvn clean test` **#1412 绿**。§12 施工合同 T1–T16 全部有落点；
> - 同日补跑一次**真网关手动冒烟**（§12 落点末段）：真模型看到合成未知结果后未重试；E2 改走可撤回的 E1—§6.2 防线③（呈现可行动文案）在真实模型上的一次实证；冒烟的副本干脆件进 CI，全反应堆 **#1414 绿**；
> - **边界收紧（2026-11-09，D84 后补）**：冒烟把"同步重试会命中重水化的 allow 而不重问"暴露为真实语义口子—恢复从此只重灌 W3d（已答、无 decided）的 allow（已落实）；不重灌 W3e（已 decided、结果未知）的 allow（§8）；全反应堆 **#1415 绿**（+1：`t6d`）。

**结论**：I3 的"闭合"已是事实；缺的是**闭合之后的投影、续跑与补丁**，以及让投影可精确执行的 **schema v9**。本组件不是从零造崩溃恢复，是把已有的账本能力接到 Runtime 上。

---

## 3. 合同四问（11.4b §11.4b.4 的工程化答案）

### 3.1 恢复单位是什么

**D-R1：恢复单位 = "最后一个模型检查点 + 其后的账本事实增量"，不是整 Turn。**

- 检查点 = 最后一条 `model/requested` 的 `messages` 投影（schema v8 / D68 已记）；它是"模型上一次看到的完整历史"的**逐字快照**，比任何重算都可信。
- 增量 = 该检查点之后的全部事件。
- 修订理由（对 ledger.md §4.2 的"整 Turn 丢弃重做"）：v8 之前账本答不了"第 N 轮模型看到了什么"，只能整轮重做；v8 之后重做反而制造新错误—
    1. 已落账的 `model/response` 是**付过费、发生过**的 assistant 事实，重呼会再付一次费并可能产出不同内容；
    2. 已落账的 `tool/executed` 是执行事实，整轮重做要么重复副作用（R2），要么丢弃事实（违反 I1 的"已发生不蒸发"）；
    3. `finalizeRound` 的轮聚合（`shaper.shapeRound`）会让 `tool/executed.render` 与模型实际收到的值一致—重做会改变聚合结果，账本将**说谎**。
- 保留 §4.2 的第二条"已执行工具结果先回放"—它在新算法里升级为"增量回放"（§5.2）。

### 3.2 写入时机（危险动作前必落账）

**D-R2：恢复的正确性上限由"写入时机"决定；本组件要求一条新纪律—任何可能改变外部世界的动作之前，账本必须有一条可判定"已放行"的事实。**

核账结果（这是本次立项挖出的真缺陷）：

| 事实 | 现状 | 后果 |
|---|---|---|
| `gate/decided{allow}` 写在哪 | `handleOutcome`（`PipelineOutcome.Executed` 分支）—即**工具已执行之后** | 崩溃发生在"放行 → 执行 → 记账"之间时，账本里**没有这条调用存在过的任何痕迹** |
| `tool/executed` 写在哪 | `finalizeRound`（轮末） | 同上 |
| 可判定的痕迹 | 只有 `gate/asked`（ask 流程）；规则直译为 deny 无前置痕迹 | 恢复无法区分"从未派发"与"已派发但结果未知" |

**D-R3：把 `gate/decided` 的发射点前移到"终裁确定后、执行前"**（`PreJudged, Admitted.decision()` 已携带终裁；ask 流在 `resolveAsks` 人裁落定后发射）。收益：账本获得"执行前必有 allow 事实"的前向不变式，恢复的残缺分层判据从"不可知"变"可判定"（§6）。

**影响面（逐条核过代码与测试，不是估计）**：

| 观察面 | 是否变化 | 证据 |
|---|---|---|
| 成功路径事件序 | **不变** | `decided` 本来就在 `tool/executed` 之前（`tool/executed` 在轮末 `finalizeRound` 才写） | `AgentRuntimeGateProtocolTest` 全序列、`AgentRuntimePipelineTest#allowAllGateLandsDecisionBeforeEveryExecution` |
| ask-allow 路径 | **不变** | `asked → answered → decided → executed`（defense.md §8 断序） | `AgentRuntimeConcurrencyTest` / `AgentRuntimeGateProtocolTest` |
| deny / schema / unknown 路径 | **不变**（这些分支本来就没有执行，发射点不变或前移后仍是终裁即写） | `AgentRuntimePipelineTest#customDenyGateLandsDecisionFields` |
| PostToolUse `hook/result` vs `decided` 相对序 | **翻转**：现为 `hook/result → decided`，改后 `decided → hook/result`（仅启用钩子的装配） | `AgentRuntimePipelineTest#customDenyGateLandsDecisionFields`（PostToolUse）再 `handleOutcome`；现有测试**未断言**该相对序（已 grep 全部测试）；`commitSlots` 先 `hooks.dispatch` |
| 崩溃路径 | **新增事实**：崩溃 / 未完成的已放行调用会留下 `gate/decided{allow}`（此前为 0 条），这正是恢复要的信号 | `commitSlots` 的 `FatalCrash` 分支不经过 `handleOutcome`；现有崩溃测试未断言 `decided` 计数 |
| 评估投影 | **不变**：`DefaultEvaluationFeed` 不消费 `gate/decided`（`src/main` 全域仅 `DomainEvent` 与 `EventRecorder` 两处引用） | grep 证据 |
| 调优 replay 基线 | **不需重生成**：指纹是模型请求（`RequestFingerprint` = messages/tools），不是账本事件序；D-R3 不改请求 | `tuning/replay/RequestFingerprint` |
| 文档 | **需改两句**：defense.md Q-D7 的"allow 随执行"→"allow 在执行前"；ledger.md §3.2 时序收紧为"副作用前" | — |

**净影响**：现有 1350 测试里预计改动面是"钩子装配的账本断言（若有）+ 崩溃场景新增一条事实"，而非整体基线重生成。施工批次仍单独成批（S2），因为它是"语义收束"而非纯增量：**先把文档改对，再把文档对齐绿**。

> 备选：新增 `tool/dispatched` 事件（按调用、执行线程写）。不推荐—并发组内由虚拟线程写账本会引入不确定序（对确定性 replay 是新的噪声源），且事件目录再 +1；前移既有事件语义更准。

### 3.3 重建程序是什么

**D-R4：三阶程序—检查点提取 → 事实增量回放 → 就地补丁。**

```text
① 检查点：取最后一条 model/requested 的消息投影，
   按同轮 context/assembled 的 historyStart / tailMessages 切出"会话历史"
② 增量：  按 seq 顺序回放其后事件，映射成消息（§5.2 表）
③ 补丁：  对"assistant 声明了 tool_calls 但没有结果事实"的调用逐条裁决（§6）
```

三阶都是纯函数（输入事件列表，输出消息列表 / 补丁清单），不调模型、不碰 I/O—可单测到逐字节。

### 3.4 fail-loud 边界

**D-R5：恢复只有四种合法结局—继续、重来、拒绝、诚实降级；不存在"猜着继续"。**

| 情形 | 结局 | 行为 |
|---|---|---|
| 检查点存在且增量可完整映射 | **继续** | `RecoveryPlan.Continue` |
| 无 `model/requested`（W0） | **重来** | `RecoveryPlan.Restart`—无任何模型可见历史，重构原任务；不叫 `resume` |
| seq 断链 / 信封校验失败 / `schemaVersion < 9` | **拒绝** | `RecoveryException`，错误码冻结 `SEQ_BROKEN` / `TASK_MISMATCH` / `SCHEMA_TOO_OLD` |
| 系统提示漂移、干预正文丢失、执行结果未知 | **诚实降级** | 继续，但把缺口写进 `task/resumed` 并在模型可见处声明（§9） |

**D-R6 已裁决（2026-11-08）：拒绝 v8，不做"尽力解释"。**

| 选项 | 判定 | 理由 |
|---|---|---|
| v8 + 启发式猜测（historyStart=0、tail=0） | × | 只要装配启用了项目先验 / 技能 / 记忆（pilot 全在用），猜测必错—前缀重复注入、记忆尾部被当真历史。这是**静默的行为污染**（与 Q-M1 同族），不报错、只让模型行为漂移，比拒绝更贵 |
| v8 → 拒绝续跑，但 `inspect` 可读 | ✓ | 边界信息在 v8 里**物理不存在**（装配期才决定）；无存量包袱（账本全来自自身测试 / 冒烟）；拒绝不丢数据—v8 账本仍可审计、可诊断 |
| v8 → 自动 Restart（新任务从零跑） | × | 可以，但必须由调用方显式选择；自动"伪装成恢复"会掩盖"这段历史没被接上"的事实 |

落地：`inspect` 对 v8 返回 `SCHEMA_TOO_OLD` + 可执行的下一步建议（Restart 或人工裁决）；`open` 直接拒绝，零写入。与 D68「消费 v8 账本前须升级」同一条纪律。

**不做不做**：用 `contentSummary` 冒充干预正文、把未知执行结果伪造成成功、把 v8 账本"尽力解释"—三者都是让账本叙事覆盖事实。

---

## 4. 崩溃窗口审计（代码级）

以"最后一个终态事件 / 最后一个 `model/requested`"为锚，逐窗口列出账本残留与恢复动作。**窗口编号与 11.4b §11.4b.5 对齐**。

| # | 崩溃点（相对事件） | 账本残留 | 内存丢失 | 恢复动作 |
|---|---|---|---|---|
| **W0** | `task/started` 之后、首条 `model/requested` 之前 | `task/started` ± `turn/started` / `context/assembled` / `extension/*` / `hook/invoked` | 全部会话 | **Restart**（见历史） |
| **W1** | `model/requested` 之后、`model/response` 之前 | 同上 + 请求投影 | 在飞调用 | 检查点 = 该请求：**重发本次调用**（无 assistant 事实，重发不产生重复） |
| **W2a+** | `model/response` 之后、轮执行开始前 | + assistant 事实 | — | 回放 ASSISTANT 消息；按 §6 裁决其 tool_calls |
| **W3a*** | 轮执行中，调用已有 `tool/executed` | 部分结果事实 | 未提交的消息 | 回放 TOOL 消息（`render` 即模型实际收到的值） |
| **W3b*** | 轮执行中，调用只有 `tool/validated{ok:false}` | 失败事实 | 同上 | 回放失败 TOOL 消息（v9 的 `feedback` 字段，§5.4） |
| **W3c*** | ask 流程 `gate/asked` 之后、`gate/answered` 之前 | 询问事实 | SUSPENDED 相 | 本轮整体重派发 ~ 再问人（"没人答"必须重问，ledger.md §4.3） |
| **W3d*** | `gate/answered{allow}` 之后、执行 / 记账之前 | 答复事实 | — | 重水化审批（§8）→ 走 §6 判定 |
| **W3e*** | 执行中、`gate/decided` 已前移（D-R3 落地后）但无结果 | 放行事实 | 结果 | **未知**：非幂等合成；幂等重做（§6）；**不重水化审批**（§8） |
| **W4*** | `finalizeRound` 之后、下一轮 `model/requested` 之前 | 全轮事实 | 会话内存 | 全部回放，无需补丁；从 N+1 续 |
| **W5*** | `turn/ended` 之后、下一轮 `turn/started` 之前 | 完整轮 | 会话内存 | 全部回放；从 N+1 续 |
| **W6*** | 压缩中 `compact()` 已完成、`context/compacted` 未写 | 旧事件 | 压缩后历史 | 检查点是**压缩之后**的请求投影；摘要已在检查点里；`lastCompactedTurn` 退化取 `turnOffset`（v9 后） |
| **W7*** | 干预交付：`appendUser` 之后、`intervention/resolved` 之前 | `intervention/received` | 交付消息 | 正文未落账、诚实标记（§9）；`resolved` 未写 → 读侧仍按"末决"处理，恢复不写 |
| **W8*** | `intervention/resolved{delivered}` 之后，下一 `model/requested` 之前 | 交付事实，无正文 | 交付消息 | 用 `contentSummary` 合成带标记的 USER 消息（§9），并记 `delivered_content_lost` |
| **W9*** | 终态事件（`task/completed` / `task/aborted`）已写 | 完整任务 | — | 不是崩溃任务；`inspect` 报 CLEAN |

**审计结论**：tianshu 的崩溃窗口按**轮末刷账**成段，段内长度由"一轮的工具调用数"决定；W3 段是唯一需要裁决的区间，W3e 在 D-R3 前**不可判定**—这是本次唯一的结构性缺口。

---

## 5. 重建算法

### 5.1 检查点提取（为什么需要 v9）

`model/requested.messages` 是**装配后**的请求投影 = `[前缀 USER（项目先验 / 技能）…] + [会话历史] + [尾部 USER（记忆条目）]`（`ContextAssemblySession.assemble()`）。直接拿 `ConversationState` 会：① 下一轮装配重注入前缀；② 尾部被当成历史；③ 压缩保护段错位。

v8 的 `context/assembled` 只有 `messages`（历史条数），**没有起点、没有尾部计数、没有 baseSystem**。因此：

**D-R6：`resume` 只接受 `schemaVersion ≥ 9` 的账本；v8 账本 fail-loud（`SCHEMA_TOO_OLD`）。**

理由：v8 是 2026-11 的施工基线，尚无真实生产账本；"尽力解释"会让恢复在第一条真实用例上就撒一个小谎，代价远高于要求升级。

v9 给 `context/assembled` 补三键（可选键单独不升 schema，但本批与 `task/resumed` 同批升 v9）：

| 键 | 语义 | 恢复用途 |
|---|---|---|
| `historyStart` | 会话历史在装配后 messages 中的首条下标（现 `ContextAssembly.historyStartIndex`，已有值，只是没进账） | 切出历史起点 |
| `tailMessages` | 尾部追加消息条数（0 或 1；现由 `!tailBlock.isEmpty()` 判定） | 切掉尾部 |
| `baseSystem` | 未渲染的 `base.systemPrompt()`（**并非** `model/requested.system`—后者已混入 `## memory` 指南） | 系统提示漂移判定：`ConversationState.systemPrompt` 还原 |

提取公式：

```text
checkpoint = 最后一条 model/requested（attempt 取最大）
assembled  = checkpoint 之前最近一条 context/assembled
history    = checkpoint.messages[assembled.historyStart .. size - assembled.tailMessages]
```

配对不成立（找不到 `assembled` / 下标越界 / 条数不符）→ `RecoveryException.CHECKPOINT_MALFORMED`。

### 5.2 事实增量回放

对 `seq > checkpoint.seq` 的事件按序映射；**只映射会改变消息链的事件**：

| 事件 | 消息效果 | 依据 |
|---|---|---|
| `model/response` | 追加 ASSISTANT（`text` + `toolCalls` 结构化；缺 id 按模型序补 `call-<index>`，与 `ConversationState.effectiveCallId` 同规则） | `EventRecorder.modelResponded` 必记 text/toolCalls |
| `tool/executed` | 追加 TOOL（`content = render`，`id = callId`）。`render` 是轮聚合后的终值—正是模型收到的值 | `finalizeRound` ② 注释"账本必须记模型实际收到的值" |
| `tool/validated{ok:false}` | 追加 TOOL（`content = feedback`，v9 新键） | 见 §5.4 |
| `tool/skipped` | 追加 TOOL（B2 场景 `content = TOOL_SKIP_TEXT`；v9 记 `content`）。崩溃轨不续跑，不参与 `skipRoundForIntervention` | |
| `context/injected` | 追加 USER（`content`）。工具注入与钩子注入按事件序追加—**顺序与内存追加序一致**：`finalizeRound` 先写全部 `tool/executed` 再写工具注入，`appendHookInjections` 后写钩子注入 | 三处写入顺序已核 |
| `intervention/resolved{delivered}` | 追加 USER（`content` 由 §9 规则给出；v9 前无正文） | 见 §9 |
| `turn/*`、`gate/*`、`hook/*`、`extension/*`、`intervention/received` | 不改消息链（只作恢复判据） | — |

**两段式追加的对齐证明**：内存序是 `TOOL×n → USER(工具注入)×k → USER(钩子注入)×m`；账本序是 `tool/executed×n → context/injected(工具)×k → context/injected(钩子)×m`（钩子注是 `appendHookInjections` 才 `recordInjection`，不是钩子执行时）。两者同构，故顺序回放不会错位。

### 5.3 就地补丁（assistant 声明的调用没有结果事实）

补丁只作用于**最后一条 ASSISTANT 的 `tool_calls`**。逐 call 判定见 §6。补丁产物是一组"模型可见文本"：

| 裁决 | 模型可见文本 | 账本动作 |
|---|---|---|
| 已执行（回放） | `render` | 无（原事件已存在） |
| 确定性失败（回放） | `feedback` | 无 |
| 未派发（可安全重做） | 正常执行结果 | 正常 `tool/executed` |
| 幂等重做 | 正常执行结果 | 正常 `tool/executed` |
| 结果未知（不重做） | 固定文案：`[recovery] 该调用在崩溃前可能已生效，结果未知。可先查询状态再决定是否重试。` | `tool/skipped{cause:"recovery_unknown", content:...}` + `task/resumed.repairs` |

**施工补充（2026-11-09，S4）—"未派发 / 没人答"的补丁不是补消息，是补执行**：前四行的"回放"与第五行的"合成"都由投影在内存里完成；而"重派发"不能由投影伪造结果（副作用必须真的发生），故落点是 `AgentRuntime.resume` 里的 `redispatchedPendingRound`：

- **触发**：重建链最后一条 ASSISTANT 的调用里，其后没有配对 TOOL 消息者（`pendingFrontierCalls`，配对口径与 `ConversationState.effectiveCallId` 同源）。投影已把规则 1–4/6' 的补丁消息插进链内，剩下的恰好是规则 5/7（及 S5 启用的规则 6' 幂等分支）—**同一入口，不同裁决已在上面完成**。
- **时机**：预算守卫之后、首轮循环之前。预算已耗尽的任务不得因恢复获得任何新执行。
- **轮号**：取 `max(1, plan.turnOffset())`—这些调用属于被截断的那一轮；新任务首条 `turn/started` 仍是 `turnOffset + 1`，轮号语义不被恢复改写。
- **通道**：走正常 `executeCalls` 管线（可再触发 ask、结果以正常 `tool/executed` 回灌、拒绝以正常 `tool/validated{gate_denied}` 回灌）—**不合成未知文案**，未知只属于规则 6' 的非幂等分支。重派发因此不进 `repairs`：它由正常事件自证。

### 5.4 精确性边界（账本答不出什么）

| 缺口 | 影响 | 处置 |
|---|---|---|
| `tool/executed` 无 `callId` | 同轮混有失败轨时，按位置配对会错位（失败轨不写 executed） | v9 补 `callId` / `callIndex` |
| `tool/validated.remedy` 对 `schema_invalid` **不是**回喂原文 | `handleOutcome` 入账 `s.check().summary()`，模型实际收到的是 `schemaRemedy(s)` 拼的 `ToolError`（回喂原文）；`remedy` 保留为业务事实 | |
| `tool/skipped` 无 `callId` / `content` | B2 场景无法配对；合成文案只能靠常量猜 | v9 补 `callId` / `callIndex` / `content` |
| `model/requested.system` 已混入记忆指南 | 不能直接当 `ConversationState.systemPrompt` | v9 `context/assembled.baseSystem` |
| `context/compacted` 无 `turnNo` | `LastContactedTurn` 不可精确恢复 | v9 补 `turnNo`；v8 拒绝 |
| 干预正文不落账（D-I6 的隐私合同） | 已交付但未进入检查点的干预无法逐字恢复 | §9 诚实标记，不补写事件 |

---

## 6. 残缺分层裁决与非幂等边界

### 6.1 判据（依赖 D-R3 的前向不变式）

对前沿 ASSISTANT 的每个 `tool_call`，在增量事实里找证据，按**唯一**优先级裁决：

```text
1. 有 tool/executed              → 已执行，回放
2. 有 tool/validated{ok:false}  → 确定性失败，回放
3. 有 tool/skipped              → 已跳过，回放合成文案
4. 有 gate/decided{deny} 无反馈 → 确定性拒绝；按决策字段重建反馈文案（不重问）
5. 有 gate/asked 无 answered    → 没人答 → 本轮重派发（重新问人）
6. 有 gate/decided{allow} 无结果 → 已放行、结果未知 → 幂等？重做；合成未知
7. 无任何决定事实                → 未派发 → 重派发（安全：没有 allow 就没有执行）
```

规则 7 的合法性**完全依赖 D-R3**：`gate/decided` 前移后，"无 allow 事实"才等价于"未执行"。这是本组件与既有代码的强耦合点，施工顺序必须先 D-R3 后恢复。

### 6.2 非幂等边界

**D-R7：默认不重做。** 工具必须显式声明 `idempotent=true` 才允许在"已放行但无结果"时重做。

**问题本质**：账本只能证明"已放行"，不能证明"外部副作用已发生 / 已完成"。崩溃窗口 W3e 是物理极限—单机日志无法原子覆盖外部副作用（没有分布式事务）。所以幂等问题的正确答案是分层承担：

| 层 | 谁负责 | 做什么 | 失败时的后果 |
|---|---|---|---|
| ① 声明 | 工具作者 | `ToolSemantics.idempotent()`：仅当"重复执行不改变最终状态"才置 true；声明撒谎 → 重复副作用（最贵，故默认 false） | |
| ② 裁决 | 框架 | §6.1 判定表：无 allow → 未派发；有 allow 无结果 → 未知 | 判错 → 重做不该重做的 / 不重做本可重做的 |
| ③ 呈现 | 框架 | 未知文案必须**可行动**：工具名 + 参数摘要 + "先查询状态再决定" | 模型看不到不确定性 → 盲目重试 |
| ④ 记录 | 框架 | `tool/skipped{recovery_unknown}` + `task/resumed.repairs` | 账本叙事与事实脱节 |

规则：

- `ToolSemantics` 增 `default boolean idempotent() { return false; }`（接口默认方法—源 / 二进制兼容、既有实现零改动）；`declare()` 增 `idempotent()` 位。
- **不从 `readOnly` 自动推导**：readOnly 是"有无外部副作用"的语义声明（服务守门 / 直通），幂等是"重复执行是否安全"的恢复契约。二者大多重合但不等价（消费型读取、游标推进、缓存写回）。唯一会**真的执行两次**的地方，这里的信任必须单独且显式，代价是每个工具多一行声明—这个代价换的是"新用途不悄悄改变旧语义的信任面"。
- `UNDECLARED` 语义：未声明 = 不幂等（fail-closed 与五布尔同款）。
- 判定位与危险级同源：只影响恢复，不改调度 / 守门（不进 `readOnlyAutoPassable`）。
- 重做是**新执行**：账本记新的 `tool/executed`，中间不补"假的第一次结果"；`task/resumed.repairs` 记 `RE_DISPATCHED_IDEMPOTENT`。

**施工补充（S5，2026-11-09）**：落地比本节字面多两处，都是"锁不住就漏"的边界。

| 落点 | 决定 | 理由 |
|---|---|---|
| `ToolSemanticsImpl` 第 6 分量 | 位置构造 `(declared, readOnly, concurrencySafe, interruptible, requiresApproval, idempotent)` | 幂等位必须进同批改批，删掉任一编译即红 |
| `@ToolMethod.idempotent()` | 注解 flag → `ToolFactory.semanticsOf` 逐位映射 | 声明式工具与手写工具走同一条信任面 |
| `gate/asked.semantics` 快照 | **不加**幂等等键（仍五布尔） | 该快照是守门决策输入；幂等只服务恢复裁决，且恢复读装配方的 `IdempotencyOracle`（可按参数现算） |
| `readOnlyOnlyBundle()` / `asReadOnly()` | 均**不顺带置幂等**（显式断言在 `ToolSemanticsTest`） | 只读 ≠ 幂等；预设包只表达"最常见组合"，扩展信任面会悄悄放宽恢复契约 |

重做上限的判定面（规则 6'）读的是**本会话全部** `task/resumed.repairs`，因此"第一次崩溃已重做、第二次崩溃又落到同窗口"的调用会走 `retry_cap` 分支合成为未知—S5 用 `t4b` 构造该场景并断言执行计数为 0。

**D-R7 附加护栏：同一调用至多重做一次。** 崩溃循环下，若每次 resume 都对"已放行无结果"的幂等调用重做一次，重复副作用会被 `maxTurns` 放大（最多 N 次），预算守恒只兜：

```text
规则 6': 有 gate/decided{allow} 无结果
         且 idempotent
         且该 callId 在既有 task/resumed.repairs 中无 RE_DISPATCHED_IDEMPOTENT
         → 重做（记 RE_DISPATCHED_IDEMPOTENT）
         否则 → 合成未知（repair 记 SYNTHESIZED_UNKNOWN，reason=retry_cap）
```

`callId` 稳定（模型原始 id 或 `call-<index>`），resume 计划能看到本 session 全部历史 `task/resumed`，故该上限可跨任意多次崩溃维持。**声明错的最坏损害因此被钉死为"溃一次"。**

**未知文案（③ 的具体形态）**：

```text
[recovery] 工具 <tool> 在崩溃前已放行，但执行结果未入账。
参数：<argsJson 截断至 200 字符>
副作用是否已发生：未知。
建议：先用只读工具查询当前状态；确认未生效再决定是否重试。
```

**明确不做**（都已评估过，不是遗漏）：

| 备选 | 为什么不做 |
|---|---|
| 框架注入幂等键 / 去重缓存 | 只有业务工具真的认这个键才有意义；否则是**假安全**—账本看起来防重，实际副作用照旧 |
| 两阶段 `tool/intent` + `tool/committed` | 单机日志给不出比"已放行"更强的保证；intent 只是多一条同样含糊的事件，事件目录白涨 |
| 补偿事务（saga） | 需要业务提供补偿动作，框架无从生成；且补偿本身也可能非幂等—问题后移不消失 |
| 自动重试非幂等工具 | 唯一确定会放大损害的选择 |

**残余风险（诚实登记）**：模型看到"未知"后仍可能自行重试同一调用—框架能做的止于**把不确定性显式化**，不能替模型决定。真正的兜底在业务侧：幂等键、状态查询接口、审批门。Q-R3 登记该风险的实测观察项。

**误声明的检测面**：框架无法验证 `idempotent=true` 是否诚实，但每一次重做都留下 `RE_DISPATCHED_IDEMPOTENT` 事实，`RecoveryReport.repairs` 必须可被运维消费—**重做清单 = 对账清单**。业务据此核查"这份副作用是不是多出来的"。声明漂移（工具改了实现没改声明）与参数相关性（同一工具部分参数幂等、部分不幂等）都只能靠这条对账线索发现；后者可用"逐调用语义"化解（`semanticsFor(tool, argsJson)` 本就按参数派生，工具可按参数返回不同 `idempotent()`）。

### 6.3 新原因码

`ToolSkipCause` 增 `RECOVERY_UNKNOWN("recovery_unknown")`—与 `tool_crash`（任务中止）和 `intervention`（B2 暂停）并列，回答"这次调用为什么没有结果"。

---

## 7. 恢复事件与 schema v9

### 7.1 `task/resumed`（第 24 类）

**发射点**：`AgentRuntime.resume` 内，`task/started` 之后、任何补丁事件之前（单写者）。

payload（必填加粗）：

| 键 | 语义 |
|---|---|
| **`resumedFrom`** | 被续跑的旧 taskId |
| **`turnOffset`** | 最后一条 `turn/started` 的轮号（续跑从 +1 起） |
| **`messages`** | 恢复出的历史条数 |
| **`checkpointSeq`** | 检查点事件 seq |
| **`headSeq`** | 恢复时的会话最大 seq |
| `synthesizedAbort` | 旧任务本次由合成 `task/aborted{crash}` 闭合 |
| `systemPromptDrift` | 调用方 system 与 `baseSystem` 不同（漂移是事实，不致命） |
| `approvals` | 重水化的审批条数 |
| `repairs` | 补丁数组：`{tool, callId, callIndex, action}` |
| `interventionGaps` | 干预缺口数组：`{interventionSeq, disposition}`（`undelivered` / `delivered_content_lost`；键名与 `ApprovalFact` / `RepairFact` 的全称风格一致—S4 落码定形） |
| `maxTurns` | 本 run 的预算（预算口径见 §10） |

### 7.2 v9 字段补丁汇总

| 事件 | 新增 | 理由 |
|---|---|---|
| `context/assembled` | `historyStart`、`tailMessages`、`baseSystem` | 检查点可切分、系统提示可还原 |
| `context/compacted` | `turnNo` | 压缩间隔触发可恢复 |
| `gate/decided` | `callId`、`callIndex` | 裁决的调用身份—§6.1 规则 4/6 按具体调用配对（同名工具多调用时 tool 主语不可区分；**2026-11-09 施工补入**） |
| `tool/executed` | `callId`、`callIndex` | 与 assistant 声明精确配对 |
| `tool/validated` | `callId`、`callIndex`、`feedback` | 配对 + 回喂原文 |
| `tool/skipped` | `callId`、`callIndex`、`content` | 配对 + 合成文案 |
| `task/started` | `instruction`（bool，可选键） | `hasInstruction` 还原（压缩保护段） |
| — | 新事件 `task/resumed` | 恢复事实本身 |

`Ledger.SCHEMA_VERSION` 8→9；`Ledger.closeOrSynthesize` 的裸串 `"crash"` 同批改为 `AbortCause.CRASH.wireName()`。

### 7.3 读侧消费者审计（schema 升版必做）

| 消费者 | 风险 | 处置 |
|---|---|---|
| `LedgerCatalogConsistencyTest` | 枚举 ⇔ ledger.md 目录双向相等 | 同批更新目录行 |
| `DefaultEvaluationFeed.pair` | 新事件落 default 分支无害；但**恢复补丁事件在首个 `turn/started` 之前** → 进"孤儿工具证据"：续跑产生两个 taskId、可能被当成两次独立交付 | 按投影 `task/resumed.resumedFrom` 合并 / 排除；补丁事件带 `turnNo` 但仍可能在 turn 外—登记为已知投影语义 |
| `tuning/replay` 指纹 | **不含账本事件序**（`RequestFingerprint` 只覆盖 messages/tools）—D-R3 与 v9 新键都不改既有请求，**既有基线无需重生成** | 只需为"续跑产生的请求"新录基线；归一化器忽略 `task/resumed` 的 `headSeq` / `checkpointSeq` |
| `ScoreExporter` / 评估投影 | 续跑任务的产物可能双计 | 与上同批处理 |
| `RepoPackageStructureTest` | 新包 `io.tianshu.recovery`、新边 | 登记 `recovery -> ledger`、`recovery -> model`、`runtime -> recovery` |
| 账本侧通用投影 | 未知事件必须容忍（前向兼容） | 已按 default 分支设计，补一条契约测试 |

---

## 8. 审批重水化（`gate/answered` 免重问）

**事实链**：`gate/asked.calls[callIndex].args`（原参）+ `gate/answered{verdict, modified, args}`（改参后终参）→ 续跑任务的 `ApprovalCache`。

**收集面（W3e 收紧，2026-11-09）**：只有**没有** `gate/decided` 的 `gate/answered{allow}` 才算审批事实。decided 出现即表示那次派发意图已兑现—要么已执行，要么（W3e 执行中崩溃、结果未知）是**那一次派发**，不是"此后任何同参调用"；把 allow 带到新任务会让模型重发同参调用时跳过询问，等于把"要不要再冒一次不可逆副作用"的决定权让给模型。W3d（已答、无 decided）才是"批准了但从未派发"，需重灌。decided 载荷无 `turnNo`（schema v9），轮次按同一任务内最近的 `turn/started` 归属；缺失时退回旧行为（不排除，宁可少改历史账本）。

**D-R8：恢复只产出事实，重水化由装配方执行。**

- `RecoveryPlan.Continue.approvals()` 返回 `List<ApprovalFact>(tool, argsJson, turnNo, callIndex)`（仅**未裁决**的 `verdict=allow`）；
- 装配方（pilot assembly / server 装配）持有 `ApprovalCache`（`LadderGate` 构造时传入的那一个），在 `run/resume` 前逐条 `rememberHumanAllow(session, newTaskId, tool, argsJson)`；
- **不新增 gate SPI、不让 core 反射 gate**：`ToolGate` 是业务扩展点，恢复不应假设其实现是 `LadderGate`；"装配知道所有零件"是本项目的既有模式（`LadderGate.standard(cache, ...)` 已把缓存交给装配方）。

**taskId 作用域**：续跑创建新 taskId，缓存键随之变化—重水化必须写**新** taskId（§3.1 的语义：同一逻辑任务的延续）。这一点与 defense.md §5.2 的"人批的是意图"一致。

**Q8 修订**：defense.md 现文"批准记忆不落盘、进程结束即失"需补一句—**账本是它的重放源**：`gate/answered` 落账后，进程内存可由恢复重建；"不落盘"改为"不额外落盘"。

**施工补充（S5，2026-11-09）**：本节零新增生产 API—事实面 `Continue.approvals()` 在 S3 已随计划产出，重水化动作按 D-R8 全部发生在装配方（§11.3 样例）。S5 的交付是把"装配方照抄样例即可生效"钉成测试：

| 用例 | 构造 | 断言 |
|---|---|---|
| `t6` | W3d（asked + answered allow，**无** decided）→ 逐条 `rememberHumanAllow(session, newTaskId, ...)` → `LadderGate.standard(cache, ...)` | decider 调用 0 次；工具执行 1 次；`gate/decided{allow}` 在新 taskId 下恰 1 条 |
| `t6b` | 同夹具，**不**重水化 | decider 调用 1 次—证明 t6 的"不问"确由重水化而来 |
| `t6c` | `answered {deny}` | `approvals()` 为空—deny 永不重灌 |
| `t7` | `answered {allow, modified:true, args:"{\"dryRun\":true}"}` | 事实用改参后 args；缓存对改参命中、对原参不命中；重派发按原参再问（人批的是意图 + 参数） |
| `t6d` | W3e（asked + answered allow + **decided allow**，无结果）→ 按 §11.3 重水化 | 续跑模型重发**同参**调用；`approvals()` 为空；重问 1 次；人拒 → 执行 0 次（旧行为为实测：0 问、1 执行—模型同参重试可绕过人裁） |

测试文件：`tianshu-core/src/test/java/io/tianshu/runtime/RecoveryRedoAndRehydrationTest.java`。

**不重水化的情形**：`verdict=deny` 永不重灌（deny 不缓存，defense.md 纪律①）；ask 无 answered 不重灌（重问）；**已** `gate/decided` 的 allow 不重灌**（W3e—派发意图已兑现，同参再发须重问，`t6d`）。

---

## 9. 干预折叠（崩溃窗口与正文缺口）

两层事实分开：

| 层 | 事实 | 处置 |
|---|---|---|
| 未交付 | `intervention/received` 无 `resolved` | 读侧折叠为 `dropped(crash)`（intervention.md §7.3，**不补写事件**）；收件箱不续投（D-I6）；`task/resumed.interventionGaps` 记 `undelivered` |
| 已交付但正文丢失 | `resolved{delivered}` 存在，但正文不在账本（只 `contentSummary`） | 恢复时合成 USER 消息：`[recovery] 崩溃前有一条干预已交付，原文未留存。摘要：<contentSummary>`；`interventionGaps` 记 `delivered_content_lost` |

**D-R9：不新增"干预正文入账"**—那会推翻 D-I6 / §7.1 的隐私合同（账本不存原文、只存摘要 + 指纹）。诚实标记是这条合同的代价，登记为新边界。

**窗口 W7（`appendUser` 后、`resolved` 前）**：正文与 token 都丢了，恢复按"未交付"处理并重问（不补写 `resolved`）—宁可重问，不伪造交付。

---

## 10. 轮号与预算

**D-R10：轮号接续、预算守恒。**

- `turnOffset = max(turn/started.turnNo)`；续跑首轮 `= turnOffset + 1`；
- `ContextRequest` 与 `contextSession.assemble(base, turn)` 收实际轮号（现 `runLoop` 硬编码 1）；
- **预算取剩余**：`for (turn = firstTurn; turn <= options.maxTurns(); turn++)`—总轮次上限跨崩溃守恒。理由：崩溃循环（同一任务反复崩溃续跑）若每次发新预算，就是预算放大器；恢复绝不能放大失败模式。
- `firstTurn > maxTurns` → 直接 `task/aborted{max_turns}`（视为原预算已耗尽），`task/resumed.maxTurns` 仍记录，便于审计。
- 需要"续跑后另给预算"的调用方，正确做法是**开新任务并带摘要**（Restart 语态），不是偷偷放宽恢复语义（Q-R4）。

恢复的会话状态重建（package-private 工厂 `ConversationState.resumed(...)`）：

| 字段 | 取值 |
|---|---|
| `messages` | §5 重建的完整链 |
| `hasInstruction` | v9 `task/started.instruction`；缺失时保守取"首条为 USER" |
| `summaryIndex` | 有 `context/compacted` → `hasInstruction ? 1 : 0`（字段语义冻结）；无 → -1 |
| `lastCompactedTurn` | v9 `context/compacted.turnNo`；无压缩 → -1 |
| `baselineTokens` | -1（首轮全量估算，保守但不撒谎） |
| `baselineMessageIndex` | 0 |
| `lifecycle` | PENDING → RUNNING（与 `task/started` 对齐） |

**UserPromptSubmit 不重跑**：其注入已在检查点里（hook 注入发生在首条 `model/requested` 前，`appendHookInjections` 后装配）；重跑会重复注入。W0 的 Restart 走正常 `run`，该钩子照常执行。

---

## 11. 实现落点与装配面

### 11.1 新包：`io.tianshu.recovery`

```java
public final class RecoveryService {
  public RecoveryService(Clock clock, Supplier<String> taskIdFactory);
  /** 显式接入幂等判定面（规则 6'；见下方施工补充）。 */
  public RecoveryService(Clock clock, Supplier<String> taskIdFactory,
      IdempotencyOracle idempotency);
  /** 只读勘察：任务目录、终态相、最后检查点、断点分类。 */
  public RecoveryReport inspect(LedgerStore store, String sessionId);
  /** 闭合旧任务 + 投影 + 构造新 Ledger（顺序在 API 上锁死）。 */
  public RecoveredSession open(LedgerStore store, String agentId, String sessionId);
}

/** 幂等判定面：该调用重做是否安全（默认 none — 一律 false，D-R7 fail-closed）。 */
@FunctionalInterface
public interface IdempotencyOracle {
  boolean isIdempotent(String tool, String argsJson);
  static IdempotencyOracle none() { return (tool, argsJson) -> false; }
}

public record RecoveredSession(Ledger ledger, RecoveryPlan plan) {}

public sealed interface RecoveryPlan {
  /** 无可续检查点（W0）—调用方走 run。 */
  record Restart(String sessionId, String closedTaskId) implements RecoveryPlan {}
  record Continue(String sessionId, String resumedFrom, String newTaskId,
      String baseSystem, List<ModelRequest.ChatMessage> messages,
      int turnOffset, int lastCompactedTurn,
      long checkpointSeq, long headSeq,
      boolean oldTaskSynthesizedAbort,
      List<ApprovalFact> approvals,
      List<RepairFact> repairs,
      List<InterventionGap> interventionGaps) implements RecoveryPlan {}
}

public record ApprovalFact(String tool, String argsJson, int turnNo, int callIndex) {}
public record RepairFact(String tool, String callId, int callIndex, RepairAction action) {}
public record InterventionGap(long interventionSeq, String disposition) {}
public enum RepairAction { REPLAYED, RE_DISPATCHED_IDEMPOTENT, SYNTHESIZED_UNKNOWN }
public final class RecoveryException extends RuntimeException { public enum Code {} }
```

```java
/** 模型可见文案的单一工厂（S4）—账本 content 与重建链 TOOL 消息同源。 */
public final class RecoveryTexts {
  public static String unknown(String tool, String argsJson);      // §6.2 四行文案
  public static String interventionGap(String contentSummary);    // §9 的 USER 标记
}
```

**施工补充（2026-11-09，S4）**：`RecoveryTexts` 是原文列出 API 之外的落码件—"合成的模型可见文本"必须只有一处工厂，否则 `tool/skipped.content` 与重建链里那条 TOOL 消息（投影侧拼的）会随实现漂移成两份文案。投影与 Runtime 都走它，测试按逐字相等断言（W3e）。`open` 的拒绝面同时在 API 上定形：`EMPTY` / `CLEAN` 两相抛 `IllegalStateException`（没有崩溃可恢复，调用方直接 `run`），四类账本问题抛 `RecoveryException`—**两者都发生在任何写入之前**，恢复拒绝不留半痕迹。

**施工补充（2026-11-09，S3）**：`RecoveryService` 增三参构造，原因是上面冻结的两参构造没有幂等判定入口，而规则 6'（已放行无结果）必须知道"这条调用重做安全吗"。判定面收为两参函数而非直接依赖 `ToolSemantics`：恢复服务在装配层构造，手里没有 `Toolkit`；且幂等声明本就按参数派生（§6.2 的 `semanticsFor(tool, argsJson)` 先例），业务可以接 Toolkit、也可以接自己的语义表。两参构造默认 `IdempotencyOracle.none()`—一律不重做，与 D-R7 的默认同向。S5 把 `ToolSemantics.idempotent()` 接进来后才启用重做分支。

**勘察报告形状**（`inspect` 的产物，只诊断不产计划）：`RecoveryReport(sessionId, schemaVersion, tasks, phase, activeTaskId, breakKind, checkpointSeq, headSeq, recoveredMessages, repairs, interventionGaps, approvals)`。其中 `phase ∈ {EMPTY, CLEAN, CRASHED}`；`breakKind ∈ {NONE, NO_CHECKPOINT, CHECKPOINT_USABLE}`；`newTaskId` 只由 `open` 生成—`inspect` 是看，不是动。`schema < 9` 直接抛 `SCHEMA_TOO_OLD`，不产出报告（报告所需的检查点切分在 v8 物理上不存在）。

### 11.2 既有代码改动（最小集）

| 文件 | 改动 |
|---|---|
| `ledger/DomainEvent.java` | `TASK_RESUMED("task/resumed", RESUMED_FROM, TURN_OFFSET, MESSAGES, CHECKPOINT_SEQ, HEAD_SEQ)` |
| `ledger/PayloadKeys.java` | `RESUMED_FROM` / `TURN_OFFSET` / `CHECKPOINT_SEQ` / `HEAD_SEQ` / `HISTORY_START` / `TAIL_MESSAGES` / `BASE_SYSTEM` / `FEEDBACK` / `SYNTHESIZED_ABORT` / `SYSTEM_PROMPT_DRIFT` / `APPROVALS` / `REPAIRS` / `INTERVENTION_GAPS` / `ACTION` |
| `ledger/Ledger.java` | `SCHEMA_VERSION=9`；`closeOrSynthesize` 用 `AbortCause.CRASH.wireName()` |
| `runtime/EventRecorder.java` | `taskResumed(plan, drift, maxTurns)`（S4 落码：`maxTurns` 必写进 payload）；`contextAssembled` 补三键；`contextCompacted` 补 `turnNo`；`toolExecuted` / `toolValidatedFailed` / `toolSkipped` 补 `callId` / `callIndex`（后者补 `content`）；`taskStarted(hasInstruction)`；`gateDecided` 前移点不变签名 |
| `runtime/ConversationState.java` | `static ConversationState resumed(String systemPrompt, List<ChatMessage> messages, int turnOffset, int lastCompactedTurn)`（`hasInstruction` 由链首消息角色派生—注入与指令同为 USER，只能按位置判别）；包内 `messages()` 只读快照（重派发判定消费） |
| `runtime/AgentRuntime.java` | `resume(TaskContext, Continue)`；`execute/runLoop(ctx, plan)`；轮号围与 `ContextRequest` 轮号参数化；`gate/decided` 发射点前移（D-R3）；`emitRecoveryPrologue`（`task/resumed` + 合成 `tool/skipped`）；`redispatchedPendingRound` / `pendingFrontierCalls`（§5.3 施工补充） |
| `runtime/AgentRuntimePipeline.java` | 无签名变化（`Admitted.decision()` 已够用） |
| `tool/ToolSemantics.java` | `default boolean idempotent()`；`Builder.idempotent()` |
| `ledger/ToolSkipCause.java` | `RECOVERY_UNKNOWN`（该枚举在 `io.tianshu.ledger` 包） |
| `archtest/RepoPackageStructureTest.java` | 包与边界登记 |
| `evaluation/feed/DefaultEvaluationFeed.java` | 恢复链路投影（§7.3） |

### 11.3 装配样例（pilot / server）

```java
try (LedgerStore store = new FileLedgerStore(root, sessionId)) { // 一会话一实例（FileLock）
  RecoveredSession recovered = recovery.open(store, agentId, sessionId);
  if (recovered.plan() instanceof Restart) { /* run */ }
  else {
    var plan = (RecoveryPlan.Continue) recovered.plan();
    for (ApprovalFact a : plan.approvals()) {        // 装配方持有缓存
      approvalCache.rememberHumanAllow(sessionId, plan.newTaskId(), a.tool(), a.argsJson());
    }
    TaskContext ctx = new TaskContext(recovered.ledger(), systemPrompt, instruction,
        autonomy, budget, inbox);
    TaskOutcome out = runtime.resume(ctx, plan);
  }
}
```

**三条装配铁律**（写进 Javadoc 与测试）：

1. `LedgerStore` 每会话进程一个实例（`FileLedgerStore` 的 `FileLock` 对同进程第二实例同样 fail-closed）；
2. 新 `Ledger` 必须在 `open()` 之后构造（`open` 内已写合成闭合事件；先构造会读到旧 `maxSeq` → seq 重叠）；
3. 续跑用新 taskId**，且 `TaskContext(ledger(), taskId())` 必须等于 `plan.newTaskId()`（不等即 `TASK_MISMATCH`）。

**施工现状（S6，2026-11-09）**：pilot 组合根已按本样例留好装配面，上面那段可直接照抄—`RetentionPilot.Builder#approvalCache(cache)` 注入（缺省新建），构造体把它传给 `LadderGate.standard(cache, new FatigueEscalation(), stages)`，并暴露 `approvalCache()`（重水化写入目标）与 `idempotencyOracle()`（`ToolFactory.semanticsFor` 的 `idempotent()` 投影）—即"缓存由装配方持有、恢复只产事实"两条在 pilot 上都有落点。T15（§12）就是照这段样例写的：`plan.approvals()` 逐条 `rememberHumanAllow(newTaskId, ...)` 后 `runtime.resume(ctx, plan)`。W3e 崩溃时 `approvals()` 为空（§8 收紧）—样例照抄即可，循环空转；不是装配方需要特别判的分支。

---

## 12. 测试合同（红先绿后）

| # | 测试 | 断言 |
|---|---|---|
| T1 | 检查点提取（v9 夹具账本） | history 切分逐字节等于原请求的历史段；尾部 / 前缀不混入 |
| T2 | W0–W9 窗口矩阵（副本 `ModelAdapter`） | 每个窗口 resume 后的**首条** `model/requested.messages` **等于期望链**；W0 返回 Restart |
| T3 | 非幂等未知 | `gate/decided{allow}` 无结果 + 工具幂等=false → 工具执行计数=0；模型收到合成文案；账本有 `tool/skipped{recovery_unknown}` |
| T4 | 幂等重做 | 同上但 idempotent=true → 执行计数=1；账本有新的 `tool/executed`；无假结果 |
| T5 | 未派发重派发 | 无任何决定事实 → 正常走管线（可触发 ask）；不产生未知文案 |
| T6 | 审批重水化 | **未裁决**的 `gate/answered{allow}`（W3d）+ 崩溃 → 续跑不弹第二问；`ApprovalCache` 命中新 taskId；换参仍重问；已 decided 的 allow（W3e）不重灌、同参再发须重问 |
| T7 | apply 改参 | `gate/answered{modified}` → 重水化用**改参后** args；原参不命中 |
| T8 | 干预缺口 | W8 → USER 标记含摘要；`interventionGaps=delivered_content_lost`；未交付侧仍 `dropped(crash)` 且**无**新 `resolved` 事件 |
| T9 | 轮号 / 预算 | 崩溃于第 3 轮、maxTurns=50 → 续跑首轮=4；崩溃于第 50 轮 → 直接 max_turns 中止 |
| T10 | 系统提示漂移 | `baseSystem != systemPrompt` → 继续 + `task/resumed.systemPromptDrift=true`；不致命 |
| T11 | 拒绝路径 | v8 账本 / seq 断链 / taskId 不符 → `RecoveryException` 对应码，零写入 |
| T12 | 账本自一致性 | `DomainEvent` 24 类 ⇔ ledger.md §3.2 双向相等 |
| T13 | 契约 | 恢复后账本仍满足 §11 / §12 / §13；`verifyChain` 通过；seq 连续；尾终态 |
| T14 | **kill-process E2E** | 子 JVM 在注入点 `Runtime.halt(137)`；父进程重开 store → `open` → resume → 终态；断言串行截断告警 + 闭合 + 续跑事实 |
| T15 | **pilot 崩溃续跑 E2E** | `pilot-retention` + 真 `FileLedgerStore` + 剧本适配器，在 W3e 崩溃 → 续跑 → 领域断言（不重复扣减 / 不重复答复；W3e 的 allow 不进审批事实） |
| T16 | 读侧前向兼容 | 未知事件不作投影；`task/resumed` 被评估投影识别（不双计） |

**验收批**：全反应堆 `mvn clean test`（禁 `-pl`）全绿，测试数从 1350 起只增不减；真网关不是本组件的验收条件（崩溃语义是确定性的剧本可测）。真网关 smoke 为可选项—2026-11-09 已实跑一次（落点见下）。

**S4 落点（2026-11-09）**：T2 的 W0–W9 矩阵 + T9 / T10 / T11 / T13 落成 `tianshu-core/src/test/java/io/tianshu/runtime/AgentRuntimeResumeTest.java`（18 例，全绿）。T5 的重派发由该文件 W2 / W3c / W3d 三例覆盖：未派发 → 执行一次、已答 allow → 审批事实跨任务存活且正常执行；三例都断言"首条 `model/requested.messages` = 重建链 + 本回合补"且不产生 `tool/skipped`。T3 / T4 / T6 / T7 / T8 依赖 S5 的幂等位与审批重水化，S5 补测。

**S5 落点（2026-11-09）**：T3 / T4 / T4b / T4c / T6 / T6b / T6c / T7 落成 `RecoveryRedoAndRehydrationTest`（7 例，全绿；D84 后补 `t6d` 共 8 例）。覆盖对照：T4（幂等重做恰一次）与 T4c（`readOnly` 但未声明幂等 → 执行 0 次）成对，T4b 把"同一调用至多重做一次"钉成跨两次崩溃的计数断言；T6（重水化后 0 问）与 T6b（不重水化 → 1 问）成对。T8 的干预缺口已在 S3 报告层（`RecoveryServiceInspectTest`）与 S4 运行时（W7 / W8）双面覆盖，S5 不重复造断言。T4 / T6 的幂等判定面在测试内由 `ToolFactory.semanticsFor(tool, argsJson).idempotent()` 适配为 `IdempotencyOracle`—即 §11.3 装配样例的 core 版，验证"装配方接语义位"这条路可走通。

**S6 落点（2026-11-09）**：T14 落成 `tianshu-core/src/test/java/io/tianshu/recovery/` 下的 `CrashKillProcessE2ETest`（1 例）+ 子进程夹具 `CrashChildProcess`（不以 Test 结尾，surefire 不收集；父进程用 `ProcessBuilder` 拉起，`halt(137)` 不走关闭钩子）。两条实现事实写进测试 Javadoc：① `FileLedgerStore` 每条 append 都 fsync，halt 只发生在完整事件之间、**不产生残行**—残尾由夹具显式 append 一段无换行字节，把"append 中途死亡"做成确定性输入；② 截断告警断言的是**效果**（残尾字节消失、文件末字节回到换行、长度变小），日志文本不是稳定契约。

T15 落成 `tianshu-pilots/tianshu-pilot-retention/src/test/java/io/tianshu/pilot/retention/` 下的 `RetentionCrashResumeE2ETest`（1 例）：真 `RetentionPilot` 组合根 + 真 `FileLedgerStore` + 剧本适配器，在 E2（不可撤回短信）执行体第一行抛 `Error` 制造 W3e；两层各测各的事实—T15 测业务领域断言（触发记账 0、E2 不重问、模型只见合成未知、单次收尾请求），T14 测进程级事实（exit 137、残尾截短、seq 不撕裂）。两例均带 `verifyChain` 整会话校验；`timeline()` 是整会话视图，跨任务断言一律按 `taskId` 过滤。

**真网关冒烟（可选项，2026-11-09）**：T14 / T15 都是剧本链路，答不了一个只有真模型才能回答的问题—**模型看到"副作用是否已发生：未知"后会不会自己重发不可撤回调用**（§6.2 的残余风险）。`tianshu-pilots/tianshu-pilot-retention/src/test/java/io/tianshu/pilot/retention/smoke/RetentionCrashResumeRealGatewaySmoke.java` 补上这一格：崩溃段剧本化（真模型无法被强制在指定位置崩溃），续跑段接 `OpenAiGatewayAdapter`。2026-11-09 实跑 Qwen3-235B-A22B 一次：5 轮 `COMPLETED`，续跑模型调用 `vendor_profile` / `past_cases` / `ins_knowledge` 后**改走可撤回的 E1 站内信**、**未重试 E2**；红线全过（首条请求带合成未知文案、E2 `tool/executed` 0 条、恰一条 `tool/skipped{recovery_unknown}`、`verifyChain`）。同一 `execute(...)` 路径的剧本干跑先用它分诊"环境 vs 装配"；全反应堆 **#1415 绿**（retention 167）。本次运行曾暴露"同参重试命中重水化 allow 而不重问"的口子，已于同日 D84 后补收紧**（W3e 不重灌、`t6d` 钉住）—现在同参重试会重新问人。**"模型是否重试"仍只是观察项**：重试本身不违规（重问后人由人裁决），红线是"不问人就执行"；一次运行也不构成统计结论。

---

## 13. 设计裁决汇总

| # | 裁决 |
|---|---|
| **D-R1** | 恢复单位 = 最后模型检查点 + 事实增量；**修订 ledger.md §4.2 的"整 Turn 丢弃重做"** |
| **D-R2** | 危险动作前必落账；恢复正确性的上限由写入时机决定 |
| **D-R3** | `gate/decided` 前移到"终裁确定后、执行前"（获得"无 allow 即未执行"的不变式）—**用户已裁决接受（2026-11-08）** |
| **D-R4** | 重建 = 检查点提取 → 增量回放 → 就地补丁（纯函数） |
| **D-R5** | 四种结局：继续 / 重来 / 拒绝 / 诚实降级；不猜 |
| **D-R6** | `resume` 只接受 v9 账本；v8 fail-loud，`inspect` 仍可诊断并给出 Restart 建议（**2026-11-08 定**） |
| **D-R7** | 非幂等默认不重做；`ToolSemantics.idempotent` 默认 false、不从 `readOnly` 推导；未知文案必须可行动（**2026-11-08 定**） |
| **D-R8** | 审批重水化：恢复产出事实，装配方写缓存；不做 gate SPI |
| **D-R9** | 干预正文不入账（D-I6 不变）；丢正文诚实标记 |
| **D-R10** | 轮号接续；预算跨崩溃守恒（同一条预算线取剩余）—**用户已裁决（2026-11-08）** |
| **D-R11** | 续跑创建新 taskId；旧任务先闭合（真实或合成） |
| **D-R12** | `UserPromptSubmit` 不重跑（注入已在检查点） |

---

## 14. 开放问题

| # | 问题 | 建议 |
|---|---|---|
| Q-R1 | 已交付干预的正文是否允许"选择性入账"（业务显式开启）？ | 不做；先看诚实标记在 pilot 的体验 |
| Q-R2 | `gate/decided` 前移对评估"采纳率 / 终裁时点"口径的影响 | 施工前跑一遍评估夹具，列出断言变更 |
| Q-R3 | 幂等工具"已放行无结果"重做时的重复执行审计口径 | 记 `RE_DISPATCHED_IDEMPOTENT`；不伪造第一次结果 |
| Q-R4 | 续跑预算：剩余 vs 新给 | **剩余**；新给请走 Restart + 摘要 |
| Q-R5 | 检查点取"最后一条 request"还是"最近一条完整轮的 request" | 取最后一条（W1 重发不产生重复）；完整轮语义由 `turn/ended` 另判 |
| Q-R6 | 恢复补丁事件归到哪个 turnNo（它们发生在首个 `turn/started` 之前） | 用旧轮号 + `recovered:true`；读侧按 `task/resumed` 关联 |
| Q-R7 | 跨会话续做（新 session 装载旧 task） | 本组件推广形态，**已挂总纲 §5 第 11 行「接入层」占位（未立项）**：立项时 core 侧只补两件：按 agent 的只读寻址（`LedgerStore.readSession`，否则由服务层自建索引）与 `task/resumed` 的跨会话引用链—先让 crash-resume 跑通 |
| Q-R8 | 恢复失败（`RecoveryException`）后的运维动作 | server 层告警 + 人工裁决；core 不自动重试恢复。**已挂总纲 §5 第 11 行「接入层」占位（未立项）** |

**施工状态（2026-11-09，S1–S6 收口）**：已定案并落码—Q-R2（S2 交付了 `gate/decided` 前移的 read-side 断言变更清单），Q-R3（`RepairAction.RE_DISPATCHED_IDEMPOTENT` 已入码，重做清单经 `RecoveryReport.repairs` 可被运维消费），Q-R5（检查点取最后一条 `model/requested`）。**Q-R6 的实现形态与建议不同**：补丁不在事件上逐条挂 `recovered:true`，而是折叠进重建链、由 `task/resumed.repairs` 数组（`{tool,callId,callIndex,action}`）承载。仍开放：Q-R1（不做，先看 pilot 体验），Q-R7 / Q-R8（跨会话续做与崩溃后的运维动作—两者都需服务层的寻址 / 授权 / 触发，已挂总纲 §5 第 11 行「接入层」占位，未立项；本组件只出事实与计划，core 不自动重试恢复）。

> （注：部分内容由豆包 AI 生成）