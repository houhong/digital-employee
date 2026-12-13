# 组件 TRD: AgentRuntime 循环宿主

> 版本: 0\.1 \(2026\-11\)
> 里程碑: M0 \(脊柱之一\)
> 上游: \[总 TRD §4\] \(\.\./TRD\.md\) \(核心时序\)。概念与边界以总为准，细节以本文档为准。
> 深度目标：读完本文档可以直接开写 `tianshu-core` 的 runtime 包—包含循环状态机、每站的精确职责、错误路径。
>
>

## 1\. 门面（三段式）

**我提供什么：** Task 的完整生命周期编排（提交\-Turn 循环\-终态）；\[A\]\-\[E\] 时间轴五站的执行骨架；退出信号判定；错误回曝；对账本的每步入账调用；对 ModelAdapter/Tool/Gate/Hook 的统一调用时序。
**我不做什么：** 不做编排（多任务/多 agent 的组织是业务侧—总纲 D 决议）；无编排引擎；不做模型调用与解析（ModelAdapter\+Accumulator 的职责，本组件只编排时序）；不做裁决（Gate 的职责）；不持久化任何状态（账本的职责→Runtime 自身无状态，全部状态可从账本 replay 重建）。
**同时读我：** 实现循环本体时（§3 状态机）；排查“循环为什么不退出/为什么重复执行工具”时（§4/§5）；新增时间轴站点时（§6 扩展流程）；理解所有组件怎么被串起来时（§2 总纲）。

## \#1A\. 概念系统（代码面三件—2026\-11\-02 分层手术落盘）

> 分层三律的 runtime 落点：TRD→概念一比一映射类型（不造文档没有的词，不滥文档已有的词）。
>
>

|概念|类型|一句话指称|维度归属（D13 五层阶梯）|演进预埋|
|---|---|---|---|---|
|**RuntimePioneer**|record \(runtime 包\)|一次 run 的全部可调盘—maxTurns/maxRetries/maxOutputTokens/**maxOutputTokensCeiling**/retryBackoffBaseNs 五盘各自有出处 \(0\-R1/TRD §5\.7\.5/7\.1\.1b\)，defaults\(\) \+withX 回调五种 \(dsh EnginePrimitives 例\)；构造期自封（懒，fail\-loud）|Task 层参数|record \+Scope。Builder 语义不变|
|**TaskContext**|record|全回合的执行环境—ledger/systemPrompt/instruction/subject/budget/**inbox** 的“这一个” \(AgentScope RuntimeContext 的天经根\)|语境贯通|runLoop 不包无状态，概念从入口贯穿循环体；**Task** 是 runtime 的执行语境就是 Task，设计如此：Session\-账本分区/Agent 实体\-投影集合，均经事件信封携带—从不会跨会话，跨会话发生在装配时刻**（新 TaskContext 组装材料来自 agent 投影，记忆规约归 selection）**；AutonomyLevel 档位该档已随 M2；**InterventionInbox 第六字段已随 v1\.0 实装 \(2026\-11\-07\) → §6 参考 5 参量式 \+ 4 参兼容 \(****`inbox=null`****\) \+ ****`withBudget`**** 保留原 inbox \(****`intervention.md`**** §4\.1\)；record 字段而非加数，冻结级 API 稳定性得以保持**|
|**EventRecorder**|record|包级类（runtime）\| 账本事件记录器—Ledger 的入账门面；类型化工厂每件事件—方法 \(payload 组装知识的家\)、fail\-fast 收单点、Ledger 渗透止于 runLoop \(D26, 2026\-11\-02\) emit 开关单点 `closeOnTerminal` \(`intervention.md`/`intervention.md` §5\.2/5\.6\)；仍为包级类/单份，未公开物|||
|**TaskLifecycle**|enum|六大状态|PENDING/RUNNING/SUSPENDED/COMPLETED/ABORTED/CRASHED—生命周期状态机（账本才是）\| 是投递消费\+干预合法性判定（PENDING/RUNNING 收干预；SUSPENDED 只收 Decision，干预拒绝 `suspended`—`intervention.md`/`intervention.md` §3\.3）；Task 层状态|SUSPENDED 已由 gate/ask 入盘点接通 \(M2\)；\+javadoc 三处表述已随干预项 v1\.0 订正 \(2026\-11\-07\)—**INTERVENTION 终态 ****`lifecycle()`**** 抛 ISE（干预不是生命周期状态，见 §24）**|

**装配面：**`AgentRuntime.builder().model(),toolkit(),gate(),shaper(),options().clock().build()` \(ReActAgent 例形态; build 收口校验必须 fail\-loud\)；`run(TaskContext)` 为唯一主表，`run()` 已 deprecate 转发 `run` 消费着静态时、下次测试时序手顺迁移后期。**字段表身份第一律：AgentRuntime 字段=adapter/toolkit/pipeline/shaper/options/clock—全部注入或构造期组装，字段表=装配配合 GroupPlanner；无状态单例不占字段位**

## \#2\. 合同：时间轴五站的职责分账（总纲 §4 时序的细化）

**核心设计裁决：** Runtime 是**薄编排层**—每一站的具体工作全部委托给组件，Runtime 只拥有“顺序、入账、异常路径”这三件事，是 2\.1b“画时间因果序串行化 loop”的落地；主干不 import 任何具体 provider（dsh 主干纪律）。

|站|Runtime 做什么（编排）|委托给谁（工作）|入账什么|
|---|---|---|---|
|**\[A\] 上下文准备**|调用各 ContextSource 收集、按 Budget 合成→触发压缩判定|ContextSource×N \(M3\)；Compactor \(M3\)|`context/assembled`|
|**\[B/C\] 解析校验**|取累加结果→schema 校验→失败则生成三类错误文案回曝（下一轮 \[A\]）|校验器\+错误文案生成（core 内，7\.0b 通用教学层）|`tool/validated`（失败时）|
|**\[D\] 工具执行**|`GroupPlanner` 分组（模型序→组内全批前置裁决（管线①②④，③复用组列语义）→ask 合成一次 `gate/asked` 批 `decide`→执行（并行组继续编排、屏障组独占）→按模型序 outcome 切换入结果模型回送（0–P1, D51）|`ExecutionPipeline` \+ `GroupPlanner` 分组并执行|`gate/requested`、`gate/answered`、`tool/skipped`、`tool/executed`|
|**\[E\] 状态更新**|退出信号判定→续 or 修→Turn 终结|（判定逻辑在 Runtime—这是 Runtime 少有的“工作”）|`turn/ended`、`task/completed`、`task/aborted`|

> 压缩位的两级契约（2026\-11\-02 契约先行裁决）→“契约先行”与“不写想象代码”的切分（用户问“压缩占位没问题但契约呢”的答复）：
>
>

|级|内容|落点|
|---|---|---|
|一级|`runtime` 自己的骨架，零想象|①触发判定链 \[A\] 站合同（本表）；②`context/compacted` 事件进 DomainEvent 目录（压缩边界是账本事件—总纲 §2\.2 已冻结）；③`RETRY_COMPACTED` 重试语义|
|M3 前置清零|消费面出现后才定型|`Compactor` SPI 具体签名（M4）→ 文档将解三档解释、整 turn 不切；输入是六来源会话，ContextSource 形状未落地前签名—想象与 Tool SPI 同路径；落 M0、M1、M2 落实现—压缩是 M2 落位、M3 落实现|

`callModel()`（用户问“是不是要做 `model-integration`”）：**`callModel`**** 是 ****`model-integration`**** 契约的消费者不是缺口—SPI \(NodeAdapter 四条实现契约\) /组件 TRD \(****`model-integration.md`**** 九节\) /数据契约 \(ModelRequest/ModelChunk/NodeException\) 三层 M0 已立齐；后续演进（流式/第二适配器）全在替换 Adapter 实现与扩展 ****`ModelRequest`****，调用时序不动。**
`model/request`：请求（含工具清单）一路按用途由 ModelAdapter 转成 `ModelRequest`（SPI）；`model/response`：`ModelResponse`（`model/response` 或 `model/error`）

M0 形态：\[A\] 只有 system prompt\+用户输入两源；\[D\] 串行单工具、无 Gate；\[E\] 完整。

## \#2A\. 干预接线（2026\-11\-07 交付 v1\.0—`intervention.md` 的 runtime 落点）

**论断：** runtime 对于干预只做三件事—在三个时间边界取件、交付、入账。**能不能收/升不升槽归 ****`InterventionPolicy`****（selection 侧的装配物，runtime 只认接口）。消息从哪来归 integrations 的通道适配器；runtime 不判断“该不该打断”。这与薄编排层同一条纪律：策略与通道都是注入物，主干只拥有顺序与入账。**

**三边界分账表（代码位置以 2026\-11\-07 实装为准）：**

|边界|位置|何时取件|取哪些档|交付形态|本轮后轨迹|
|---|---|---|---|---|---|
|**B1 轮首**|`runTurn()` → `compactIfDue` 之后、PreReasoning 之前|每轮 \[A\] 站之前|NOW\+NEXT|一条 USER 消息（marker\+原文），逐条 `resolved(boundary-pre_model, form-user_message)`|正常接续；注入先于装配，PreReasoning 的 view 已含本轮干预|
|**B2 派发前**|`runTurn()` → \[B/C\] 之后、\[D\] 之前|模型返回非空 `toolCalls` 时|仅 NOW|整批不派发：逐条 `tool/skipped(cause=intervention)` \+ 合成 tool 结果一条 USER 消息：`resolved(boundary-pre_tool_dispatch, form-tool_skip_user_message)`|`turn/ended(INTERVENTION, 0)`—reason 覆盖但**任务不终结**，继续下一轮|
|**B4 收工**|`decideExit` 前：Stop 之前再复检一次|模型无 `toolCalls` 时|全部三档|同 B1，`resolved(boundary-turn_end)`|有交付→`turn/ended(INTERVENTION, 0)` 继续且不为 Stop；复检轮给 `closeIfEmptyOnTerminal` 封口后记 `task/completed`|

> 为什么 B2 的 `turn/ended` 调用数记（抗辩）：该字段记“派发数”不是“声明数”—暂停轮确实一条未派发；声明函数会让“截停了多少调用”从账本读不出来，且与 `tool/skipped` 重复计数。被截停调用的身份仍在 `tool/skipped` 与 assistant 消息里。
>
>

**收口与并发：**

|机制|实装形态|防的是什么|
|---|---|---|
|绑定生命周期|`runLoop` 开头 `inbox.bind(recorder)` \+ `recorder.bindInbox(inbox)`；绑定前 `submit` 一律 `task_closed`；收件脱离高账本单独存活（收到就无人联）|跨生命周期乱投递|
|终态单点|终态事件写由 `EventRecorder.closeOnTerminal` 触发 `inbox.closeOnTerminal`；拒新\+残留逐条 `resolved(dropped, reason=task_ended)`→CLOSED；幂等；残留 received 永不闭合|终态后又投递|
|复检与封口同锁|`closeIfEmptyOnTerminal` 在锁内“确空即 CLOSED”；复检之后又收下一条的窗口|竞态|
|异常兜底|`runLoop` 的 `finally` 调用 `inbox.close()`|崩溃/中断路径漏关闭|
|锁序|`inbox` 锁—任何路径不反序；`Ledger.emit` 同步使 `seq` 顺序 `append` 序|死锁与序错乱|
|无钩子子|B4 在 `hooks.active()` 之外执行|未装钩子的任务同样交付干预|
|在飞降级|模型调用期间收下的 NOW 不在 B2 生效（模型已产出），但 B4 交付并记 `degraded=true`；`resolved` 的 `degraded` 字段让“想要立即、实际延后”可审计|`InterventionInFlightNowTest` 打住|

**佐证（CI 基本适配器，确定性）：** B1 `InterventionB1WiringTest` 2 条，B2 `InterventionB2WiringTest` 1 条，B4 `InterventionB4WiringTest` 1 条、关闭序 `InterventionCloseOrderTest`。3 条在飞 NOW `InterventionInFlightNowTest` 1 条、Recorder 合同 `InterventionRecorderContractTest` 4 条；消费样本 `RetentionInterventionSampleTest` 3 条覆盖截留/降级/跨阶段。收真网关 A/B 效果实验是手动件（`RetentionInterventionEffectSmoke`）**已备好跑脚本（本会话无凭据）；其装配与判理由 ****`RetentionInterventionEffectHarnessTest`**** 4 条脚本本地先跑住，避免“真跑时才发现装配写反”。**

## \#3\. 循环状态机（指导写代码的精确形态）

```text
TaskState: RUNNING —> COMPLETED | ABORTED | FAILED
TurnState: PREPARING —> CALLING —> PARSING —> EXECUTING —> DECIDING
（每态可 — ABORTED—FatalError；干预 now 不进状态机，只截停未派发调用）

runTurn(task):
    turnNo = ++task.turnCount
    ledger.append(turn/started {turnNo, 预算快照})
    context = prepareContext(task)                // [A]
    ledger.append(context/assembled)
    response = callModel(task)                    // 调模型（内含 accumulator 等待）
    if response.isError:
        ledger.append(model/error)
        action = FailurePolicy.on(response.error) // 重试/换模型/收缩/终止
        goto action.branch                        // 重试回 CALLING；终止进 DECIDING
    ledger.append(model/response {usage, confidence})
    calls = response.toolCalls
    if calls.isEmpty:
        exit(natural)                             // 退出信号 ①自然收工
    validated = validate(calls)                   // [B/C]
    if validated.hasFailure:
        ledger.append(tool/validated)
        continue                                  // 错误文案已注入下一轮上下文，回 [A]
    groups = planGroups(validated)                // [D] GroupPlanner：模型序、屏障切组
    for group in groups:                          // 组串行推进（屏障-结构性成立）
        slots = adjudicateAll(group)              // 组内全批前置：管线①②④（③复用分组语义）
        awaits = gateAsked(awaits)
        if awaits: ledger.appendAwaits(awaits)    // 一次 gate/asked → SUSPENDED
        decideBatch(awaits)                       // 一次 decider.decide → gate/answered
        executeAll(slots)                         // 并行组=虚拟线程并发；屏障组=独占
        commit(slots)                             // 模型序：入账 tool/executed/denied + 回灌
    goto runTurn                                  // [E] 续：回顶

exit(signal):                                     // 退出信号 ②③④
    ledger.append(turn/ended {signal})
    ledger.append(task/completed | task/aborted {cause})
```

> **循环骨架的裁决记录：**
>
> - 选递归改迭代（dsh 递归 vs CC while）：迭代—深任务不栈溢出，且状态机跳转显式（`goto` 形态用显式分支实现，不用真 `goto`）
>
> - **每轮一个 ****`runTurn`**** 函数**（事务边界\-Turn，与账本 replay 的 Turn 原子性对齐，`ledger.md` §4\.2）
>
> - `model/error` 不直接终止：先过 `FailurePolicy` 分流（重试是常态路径不是异常路径，7\.1b）
>
>

## \#4\. 退出信号判定（\[E\]，总纲 §4\.1 的实现细化）

|信号|判定处|善后|
|---|---|---|
|1|no tool calls|PARSING 后|
|2|maxTurns|默认 50，可配|
|3|Intervention\.now|**非任务退出信号：** B2 预派发 / B4 轮终（不杀在飞工具/模型调用）|
|4|FatalError|execute/callModel 抛出|
|5|输出撞顶（输出截断）|`max_tokens` 且提桶用尽（`intervention.md` 提到 `ceiling`→`maxOutputTokensCeiling`（提桶上限）；槽位税=按输出槽位计费）|

**判定优先级（任务终止路径）：** Fatal \> 截断 \> maxTurns \> 自然收工（半截答复永远不得进 COMPLETED）。**干预不参与任务终止判定—****`now`**** 只截停未派发调用，轮与任务继续（4\.8b 原“人为”编为边界截停，见 ****`intervention.md`**** §5\.3）。**

## \#5\. 错误路径总表（每条都要有测试）

|错误源|形态|Runtime 的动作|对模型可见吗|
|---|---|---|---|
|模型调用|stream 中断/超时/5xx|调用 `FailurePolicy` 分流：429 等待重试（默认 3 次）/529 连接模型/超限收缩上下文/断流重试|重试不可见；换模型后注入一条系统提醒（模型应知上下文）|
|退避等待被中断|（\#D63）|调用 `Thread.interrupt()`（取消，不是模型失败）\| 中断位恢复（编码规范 6\.2）→ `task/aborted {cause: cancelled}` → 返回 `ABORTED`；不以异常逃逸（否则脚本停在 `model/error` 而无终态，崩溃仍契约坚守）；取消与 `MODEL_ERROR` 分流—审计不得把“人停了”读成“供应商挂了”|否—主动收场、边界只收通道 sleep 期的中断；`adapter` 具执行期内的中断归适配器/工具自己处理|
|累加结果非法|parse 失败/tool\_call 孤儿|预校验清洗（7\.0b \#11）→ 错误文案回曝|可见（`tool/validated` 事件回曝内容入账）|
|工具抛错|RecoverableError|按合同回合并回曝（模型下一轮）|可见|
|工具崩溃|FatalError（契约之外的异常）|终止 Turn→`task/failed`|可见|
|输出截断|`finish_reason="length"`|首次提到 `ceiling` 重呼一次；仍截断 → `TRUNCATED` 终态，不把截断文本追加进会话（7\.5b、3/033）|否—半截文本不回，避免模型把截断当事实续接|
|Gate 拒绝|写失败|`append` 抛异常|立即 fail\-fast 终止任务—账本是真相，写不进账本的执行不许继续（哲学二的极端形态）\| `task/failed`（若失败事件本身可写入账本；否则文件后启动时合成）|

> **设计裁决：** 账本写失败选 fail\-fast 而非降级旁路—对照 CC/Codex 无显式分支（隐式依赖“本地文件写不会失败”），我们把 11\.0b“账本不许丢”做成结构保证：宁可停机也不可无账。
>
>

## \#6\. 扩展流程（新增时间轴站点）

新站点（如 M3 的压缩触发点）进主干的条件：过总纲 A4 双岗 \+ 组件 TRD 变更记录（触发场景/入账事件/被否决方案）。**主干函数的行数预算：****`runTurn`**** 全函数 ≤150 行—超过即站点太多，该下沉为组件的代码级体现。**

## \#6A\. 已知实现项（代码层债务，TRD 合同无缺口）

|项|裁决|
|---|---|
|K1|**语义判定重复执行：** \[D\] 站 `semanticsFor`（供 GroupPlanner 分组）与管线③阶段（自治六阶段）各跑一次 `tool.semantics(args)`—同一调用判定两遍（2026\-11\-02 架构审计⑦—不改正）。判定单写，K1 原病灶消失|
|K2|**`ExecutionPipeline#adjudicate(call, ctx, adjudication, semantics)`** 四重重载接收 `PlannedCall.semantics()`；③段不再自算；仅人修改后走三重重载判定（改参必改）|
|K3|**emit 遗漏无键事件上下文** → 已修（2026\-11\-02 审计⑥）：`LedgerStoreException` 重抛时带 `type`\+键清单（last\-known 事件上下文，溯源诊断断点）；关闭 `AgentRuntime` 时关闭|
|K4|**`Payload`**** 键名携带散着 ****`tool-`**** 手打 10 次 → emit 无\-schema 执法** → 已修（2026\-11\-02 用户指认⑧）：`PayloadKeys` 常量类 \+ `DomainEvent.requiredKeys` 必须键执法（缺键抛 `IllegalArgumentException` 带清单）；执法首跑抓出 `LedgerTest` 三处空 `payload` 违规并修复；正反面执法断言入 `LedgerTest`|
|K5|**`AgentRuntime`**** 需要接口化？** → 裁决：不做（2026\-11\-02 用户问询）；无第二实现（ToolGate/ToolSemantics/ExecutionPipeline 各有真实多实现或近程替身实现。`AgentRuntime` 无任何字段里存在第二形态）；薄编排层的可变性已全在 SPI 上；`final class` 是冻结级负担但最低形态。配套条件=Q10 编排立项出现第二循环形态（AgentScope 的 Agent 接口正是多形态/编排转发场景才长的）|
|K6|**`maxOutputTokens`****—2024\-勘法数** → 已修（2026\-11\-02 审计⑩）：4096 起步槽位依据（7\.5b 槽位裁决：账本 `usage` p99（第 99 百分位）=4911 前保守值）。**2026\-11\-03 补修（D33）：****`cause:truncated`****，截断响应不应进会话；****`model/request`**** 记忆槽位（****`max_tokens`**** 请求上限）。三条回归测试（****`AgentRuntimeTruncationTest`****）**|

## \#7\. 开放问题

|问题|状态|
|---|---|
|Q\-R1|`maxTurns` 默认值（50 是拍脑袋，待 pilot 实测校准） \| M0 后|
|Q\-R2|换模型时“上下文被接手”的系统提醒措辞（错误教学的通用层文案） \| M0 实现时定稿|
|Q\-R3|干预中的断点粒度（每站边界 vs 每工具边界） \| M0 只做任务边界；**已由 ****`intervention.md`**** v1\.0 裁决并交付（§3）：三个边界 B1/B2/B4，不逐工具中断；不杀在飞工具/模型调用；接线形态见本文 §2A**|
|Q\-R4|**`#OVERFLOW`**** 分流的 M3 转接点：**`FailurePolicy` 的 `OVERFLOW` 目前终态 abort（M0 无压缩可转、正确）；M3 接 Compactor 后此处是改造点—`OVERFLOW` 从“终态”转 \[A\] 站压缩判定走 `RETRY_COMPACTED` 重试本论。改造位在 `ModelException` Javadoc；有注但未进问题表（2026\-11\-02 补记 M3 施工墙） \| M3|
|Q\-R5|**流式呈现出口（双槽 handler 契约）：**`callModel` 当前阻塞等 `accumulator.build()`（整轮收完才往下）—`agentLoop` 无流式出口是结构现状不是 bug；流式的真实消费者是 M2 接入层投影流（DB headless—UI 一个不做，投影流就是流式呈现通道）。投递形态已预埋：① `StreamHandler` 双槽（适配器 handler 同时喂累加器\+投影发射器—chunk 一到，账本收事实、投影推给 UI）② `callModel` 阻塞语义不变（账本记终值不记中间流—`model/response` 是完成时事实）③ 首 token 时刻由投影层从 chunk 流自己掐，不污染循环。循环骨架等改动=编排层的验证点。4\.1d：流式真值是 token 延迟\+取消时机 \| M2 投影流|

> （注：部分内容由豆包工作 AI 生成）
