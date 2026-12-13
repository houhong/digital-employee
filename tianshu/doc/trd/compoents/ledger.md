# 组件 TRD: Ledger 账本

> 版本：0.1 (2026-11)
> 里程碑：M0（脊柱之一，**第一个冻结的契约**）
> 上游：【总 TRD §5A】（合同摘要）。概念与边界以总纲为准，细节以本文档为准。
> 深度目标：**读完本文档可以直接写 `tianshu-core` 的 ledger 包——含全部边界条件与被否决方案。**

---

## 1. 门面（三段式）

**我提供什么：** append-only 类型化事件事实流的写入、按 seq 顺序读取、崩溃闭合、replay 重建、投影的派生底座。事件信封与 15 类事件目录的完整定义。`LedgerStore` SPI（持久化后端可替换）。

**我不做什么：** 不解释事件内容的业务语义（`metadata` 原样保留）；不做查询优化（投影消费者自建索引——账本只保证顺序读）；不做删除/修改（append-only 是不变式不是功能）；不做跨会话聚合（那是投影的职责）。

**何时读我：** 实现 LedgerStore 后端时（§5/§6）；实现 replay/resume 时（§4）；新增事件类型时（§3 的扩展流程）；排查"账本断链/重放不一致"问题时（§7）。

---

## 2. 合同（对总纲的承接与细化）

三条不变式（总纲 §5A 冻结，违反即账本完整性事故，测试必须逐条覆盖）：

| # | 不变式 | 精确语义 | 违反形态 |
|---|---|---|---|
| #11 | append-only | 事件一旦写入成功（append 返回），永不修改、永不删除；连压缩边界（CompactionBoundary）都是新事件，不是对旧事件的标记修改；任何 UPDATE/DELETE 语义："修正上一条" |  |
| #12 | seq 连续 | 会话内 seq 从 1 开始逐条 +1，无空洞无重复；eventId 幂等去重发生在 append 入口（重复 append 同 eventId 返回原 seq，不产生新条目） | 断链（seq 跳号）；重放读到重复 seq |
| #13 | 崩溃闭合 | 任务在账本视角必须有终态；resume 时尾部无终态事件 → 合成 `task/aborted {cause:"crash", synthesized:true}` 补闭合。**合成事件带 synthesized 标记（不伪装成真实事件）** | 无终态的悬挂会话；合成事件混入真实事件无法区分 |

M0 实现数据落实：`LedgerStore` 接口的两个已证实实现形态——①本地文件（JSONL + 追加写 + fsync 策略，M0 默认）；②JDBC（单表 append + 乐观锁，M1 后）。两者足够证明接口抽象成立；Redis/对象存储后端按需追加。

---

## 3. 事件目录（全量定义）

### 3.1 事件信封（冻结）

```json
{
  "seq": 1048576,
  "eventId": "0196a1b2--uuidv7",
  "agentId": "a-uuid",
  "sessionId": "s-uuid",
  "taskId": "t-uuid",
  "type": "tool/executed",
  "timestamp": "2026-11-01T10:00:00.123Z",
  "payload": { /* 按 §3.2, schema 校验 */ },
  "metadata": { /* 透传字段：traceId、业务自定义。框架不解释、投影可读 */ }
}
```

字段裁决：

- `eventId`：用 UUIDv7（时间有序——文件后端按 eventId 幂等去重时不必全量扫描）；
- `timestamp`：毫秒精度（时序对齐用途，不承诺单调——单调性由 seq 保证，时钟回拨不破坏账本）；
- `agentId`：Agent 实体命名空间的键（D13 五层阶梯第四层——跨会话记忆的实体级投影按它聚合；M0 就进信封，成本一个字段，缺了它跨会话事实无处安放）。

### 3.2 事件类型全目录

（当前 24 类已建 = M0 最小集 15 类 + D36 增量 1 类 + C1 扩展生命周期 2 类 + C3 上下文注入 1 类 + 干预 2 类 + H5 钩子 2 类 + 恢复 1 类）

每类给 payload 必填字段；可选字段标注。**payload 有 schema，append 入口校验**（校验失败 = 程序 bug，fail-loud 抛出，不入账）。

**目录行标记规约：** `LedgerCatalogConsistencyTest` 据此与 `DomainEvent` 对账：无标记 = 已安装且计入对账；`计划补全` = 枚举已建、payload/发射端待施工（仍计入对账——枚举存在即占目录位）；`计划新增` = 枚举未建（一致性测试跳过该行，不计入）。

**schema 执法已实装（2026-11-02 架构审计修正）：** `DomainEvent` 枚举常量携带必填键清单 `requiredKeys`（上表必填列的代码面）。`Ledger.emit` 入口调用 `requirePayload`，缺键即抛 `IllegalArgumentException`（带缺键清单）；payload 键名统一 `PayloadKeys` 常量类（typo 键从"静默进账本"变编译期锁定）。执法首跑即抓出三处测试夹具违规（空 payload 或 turn/started）——此前 schema 只存在于本表，代码弱执法。

| type | payload 必填 | 可选 | 触发时机 |
|---|---|---|---|
| `task/started` | task 描述、初始上下文指纹 | `controlGroup`(bool)、业务自定义、`instruction`(bool，有任务指令才写 true——恢复侧还原 `hasInstruction`，缺则=false, schema v9) | 任务提交 |
| `extension/registered` | `extension`（扩展 id）、`kind`（`ExtensionKind` wire 值：skill/mcp/plugin） | `requiredKeys` 两键（#C1 实装、D53）、`name`（仅当不同于 id）、`version`（空串不写）、`toolNames`（等工具不写） | 每个 run 的 `task/started` 之后；Registry `active()` 快照按注册顺序逐条发射 |
| `extension/invalidated` | `extension`、`reason`（失效原因，非空白） | `requiredKeys` 两键（#C1 实装、D53）、`toolNames`（失效当刻被摘下的工具；空不写） | 下次 run 的 `task/started` 之后、`turn/started` 之前；`drainInvalidations()` FIFO。**记账时点 = 下一次 run → 失败后无后续 run 则内存态生效但无账本事件（审计边界，Q-E1）** |
| `turn/started` | turnNo、上下文预算快照 | `messages`（会话历史条数，不含 system 与注入）、`tools`（可见工具）、`source`（来源清单：每项 `name` / `kind` / `stability`，被裁剪空着 `tokens=0`）、`totalTokens`（完整请求估算；`messages` 中的下锚）、`tailMessages`（尾部追加消息条数，0/1）、`baseSystem`（未渲染的 `base.systemPrompt`）、`model` / `requested-system` | 每轮开始 |
| `context/assembled` | `messages`（完整消息列表，各 schema） | `requiredKeys` 四键（M3-A 发射、v3 开放填充，D40-A6/D41-B13）、`historyStart`（历史首条在装配后）、`system`（系统指令）、`messages`（完整消息列表投影：每项 `role` / `content` / `toolCall`） | 审计证据：本轮模型看到了什么 |
| `model/requested` | `attempt`（调用局部重试计数）、`maxOutputTokens`（槽位偏移——`max_tokens` 请求上限）、`system`（系统指令）、`messages`（完整消息列表投影） | `id` / `name` / `args` 与 `toolCallId`、与 `context.assembled.messages` 同名异形——那是计数整型，该模型事件类型分流）、`tools`（可见工具单数组） | 模型调用 |
| `model/response` | `stopReason`（provider wire 原样；语义判定在 Runtime 的 FinishReason） | `text`（assistant 正文——TextDelta 拼接；纯工具调用为空串）、`toolCalls`（工具调用块数组）、`estimatedInput`（本请求装配估算——同 `context.assembled.totalTokens`，仅 usage 存在时发射；与 `usage.input` 的差值即估算误差，Q-C1/D41-B15） | 模型返回 |
| `tool/validated` | 错误类型枚举、错误消息、`context.assembled`、`totalTokens` | `callId`（稳定调用 id，模型未给时按模型顺序补）、`callIndex`（本轮模型调用序号）、`feedback`（回源原文——恢复回放用） | 校验失败时：`remedy` 保留为业务事实，schema 失败时它是校验清单而非模型收到的文束 |
| `gate/asked` | `turnNo`、`calls`（待调用调用项；每项 `tool` / `args`） | `semantics`（布尔：`readOnly` / `concurrencySafe` / `interruptible` / `requiresApproval`） | 开闸预提交（入口拒绝 [D34]；一轮多个开闸事件收集全部） |
| `gate/answered` | `verdict`（allow/deny——答复只有两值） | `turnNo`、`callIndex`、`modified`（true=人改参数）、`args`（改后的参数原文）、`modified:true` 时必须携带校验——构造校验按人输入事实审计；未改参数可省，可从 `gate/asked` 省 | 人给出答复——即时判断即入账；`gate/answered` 已定义：`defense.md §10.1—ApprovalDecision`。返回合法 Decision 即入账；缺 `verdict` 抛异常 |
| `gate/decided` | `tool`（主含 M1 直通门"一条"路径的已加已修正项） | `by`（裁决者 human/rule/autonomy；`autonomy`=0 档位门裁决的入账身份）、`verdict`（allow/deny/ask）、`callId`（稳定调用 id——v9 共享一条调用的多条答复，恢复它已放行结果给到 assistant）、`callIndex`（本轮模型调用序号）、`reason`（拒绝理由由 D64；机器可驳回，与面向模型的 `remedy` 分离；格式 `["q-20-0-1","47"]`，由生产自命名、框架不维护封闭枚举；非 deny/未归档不写；审计 `stage` 记录） | 聚合裁决返回（M2 已定义 `defense.md §10.1—deny/ask` 独立承载 → D36） |
| `tool/executed` | `tool`、`args`（调用参数原文，逐字、不可信内容；M3-B 升必填——统计可只校验状态可只凭账本重建，D39-B9/D41-B10） | `callId`（稳定调用 id，与 `callIndex` 区分）、`verifiedBy(human)`、`value`（结构化返回结果）、`error`（前置原文）、崩溃栈与 B2 故障标记 | 工具执行 |
| `tool/skipped` | `tool`、`cause`（`ToolSkipCause` wire 名：`tool_crash` / `intervention` / `recovery_unknown`） | `callId`（稳定调用 id）、`callIndex`（本轮模型调用序号）、`content`（填入工具入参一条，随后 `task/aborted` 稳对每个未派发调用入账一条。不逐级取兄弟调用等并原样顺序入账，故不产生 barrier_wait/cancelled 跳过事件；屏障语义由边界结构性保证，无等待事件注入时：该轮全部 `tool/executed` 之后逐泵发射（模型序），优先于 USER 消息进入历史；**崩溃不发射**（模型从未看见）。钩子注入时，钩子注入无工具主侧省略；`tool` 由必填放宽为可选） | 工具跳过 |
| `context/injected` | `source`（来源标识，如 `skill-name` 或 `hook-id`） | `content`（注入正文原文）、`tokens`（正文估算）、与 `context.assembled.totalTokens` 同口径 | 上下文注入 |
| `hook/invoked` | `hook`（钩子 id）、`point`（六节点 wire 名：`UserPromptSubmit` / `PreReasoning` / `PostReasoning` / `PreToolUse` / `PostToolUse` / `stop`） | `turnNo`、`callIndex`（轮内模型调用序）、`callId`（工具调用 id）——关联链路节点可选；与 `hook/result` 的同源键构成配对证据（hook.md §6.1） | 节点执行前逐钩子一条（同节点多条 hook 按 invoked 顺序，先于该钩子任何决策生效） |
| `hook/result` | `hook`、`point`（同 `hook/invoked`） | `decision`、`durations`（钩子自身耗时）、`reason`（`deny` / `block` 说明，非空白才写）、`argsBefore`（仅 `rewrite` 改写参数原文，审计"改了什么"）、`capped`（仅 `block` 且因量上限收口时写 true；预算耗尽决策，仍以 `block` 入账） | 钩子返回 |
| `intervention/received` | `intervention`（任务内递通知） | `priority`（`now` / `next` / `later`，生效档）、`contentSummary`（内容摘要）、`aftercare`（善后语义标记） | 干预投递（M7，2026-11-07 施工，schema v7） |
| `intervention/resolved` | `intervention`、`outcome`（`delivered` / `dropped`） | `requestedPriority`（policy 改前的请求档，仅改档时）、`source`（提交来源标识，业务自选）、`contentDigest`（去重摘要） | 干预占用待捞位时（先入队；`Duplicate` 不发射） |
| `boundary/form`（`delivered` 必带：`pre-model` / `pre-tool-dispatch` / `turn-end`） | `userMessage`、`tool_skip_user_message` | `degraded`（bool，降级为边界内交付；交付会话或收丢弃时：与同 seq 的 `received` 一对一配对，且先于任务终态事件（崩溃无终态时由 `resume` 补，不补发）） | 边界 |
| `turn/ended` | 退出信号类型枚举 | — | 轮结束 |
| `context/compacted` | `beforeMessages` / `messages`（会话历史条数，与 `context.assembled.messages` 同口径） | `turns`（折叠轮数）、`cause`（`token_threshold` / `turn_threshold` / `overflow_recovery`）、`summary`（摘要原文）、`summaryTokens`（摘要 token 估算） | 一轮结束 |
| `task/completed` | 结果摘要、终止原因枚举 | `synthesized:bool` | 任务终态 |
| `task/aborted` | 被拦截的旧 `taskId` | `turnOffset`（最后一条 `turn/started` 的轮号，续跑从 +1 起）、`messages`（恢复出的历史条数）、`checkpointSeq`（检查点事件 seq）、`headSeq`（恢复时会话最大 seq） | 任务终态 |
| `task/resumed` | `resumedFromSeq` | `synthesizedAbort`（旧任务本次由合成 `task/aborted` 闭合）、`recoveryMode`、`repairs`（补丁数组：`tool`、`callId`、`callIndex`、`action`）、`interventionGaps`（干预缺口数组：`{seq, disposition}`）、`maxTurns`（接跑 run 的预算） | 续跑新任务的 `task/started` 之后、任何补事件之前（单写者：恢复事实本身） |
| `systemPromptDrift` | `system` 与 `baseSystem` 不同 | `approvals`（重水化审批权数——仅未裁决的 allow，已 gate/decided 的不计；recovery.md §8） |  |

新增事件类型的流程：提组件 TRD 变更（含触发场景与消费者侧）→ 总纲 §5A 同步 → schema 版本号 +1。**不允许只改组件 TRD 不动总纲**（两处是同一契约的两个视图）。

### 3.3 事件 schema 版本化

信封带 `schemaVersion`（int，从 1 起）——读取方按版本判定兼容集；M0 只写不读旧版，版本机制先行占位（评估重放跨版本时的演进通道，13.0b 判据版本化的同簇纪律）。

已实现（commit fe98d83, 2026-11-02）：`LedgerEvent` 首位字段，`Ledger.emit` 统一生产点写 `SCHEMA_VERSION=1`；原架构适配器把缺省 0 视为"无版本旧文件"归一到 1（Jackson 反序列化缺字段路径）；落盘 JSON 原文校验通过。

- D36（2026-11-04）：`gate/answered` → `SCHEMA_VERSION=2`；旧版本 v1 仍可读（既有事件语义不变），新增字段不读；
- D41（2026-11-04）：M3-B 校验、`requiredKeys` 同步扩充 → `SCHEMA_VERSION=3`；`context/assembled` 升级四键（`sources` / `totalTokens` / `context/compacted` 五键兼容、`tool/executed` 开三键 `args`）；
- 2026-11-05，C1 扩展生命周期新增 `extension/registered` / `extension/invalidated` → `SCHEMA_VERSION=4`；`tool/executed` 同步扩充。

版本兼容策略要点：

- 低版本可读高版本（有新增字段不读，不抛异常）；
- 高版本读低版本：缺失字段按 schema 默认/可选规则处理；
- 不破坏旧重放：旧账本文件不需要迁移重写；
- 版本只约束信封 + payload 契约，不改变 append-only、seq 连续、崩溃闭合三条底层不变式。

---

## 4. Replay（重放语义）

### 4.1 三个消费形态（11.0b 三时态）

| 形态 | 输入 | 输出 | 关键语义 |
|---|---|---|---|
| `resume`（续跑） | 账本（崩溃后） | 恢复的 Runtime 状态 + 继续执行 | 崩溃闭合（I3）先执行；从最后完整 Turn 的边界线；**跨会话读做它的推广形态**（新 Session 装载旧 Task 状态——按 agentId 读 TaskId 读取旧账本投影重建上下文，"事实连续性归框架"的兑现，D13） |
| `diagnose`（诊断） | 账本（任意时点） | 时间线/状态投影 | 只读；postmortem 式按 seq 提审 |
| `evaluate`（评估回放） | 账本 + 录制的模型响应（Seam-ModelAdapter） | 重放执行 + 断言 | 喂养录制响应跑 Runtime——replay 差分的定义域（13.0b） |

### 4.2 resume 的状态重建规则

- **Turn 粒度原子：** 一个 Turn 未完整（无 `turn/ended`）→ 整 Turn 丢弃重做（工具可能已执行——非幂等工具的重放风险见 §7 R2）。
- 已执行工具的结果在账本里：重放 Turn 前先按 `tool/executed` 事件向模型回放"这些已发生"（上下文重建含工具结果，防幻觉性重发）。
- **seq 断链检测：** read 时逐条 +1 校验，断链 fail-loud（禁止静默续跑）——M0 实现为 `LedgerStoreException.Code.SEQ_BROKEN`（错误码承载同义，不设独立异常类型）；文件后端 read 不自检，读出后由 `Ledger.verifyChain` 统一执法。

### 4.3 人裁答复的折叠规则（D36）

- `gate/asked` 单条 = 没人答（暂停中崩溃/无审批回路/通道失败）；有 `gate/answered` = 人真的答了——两种事实形状分离，不再靠推断。
- 答复事实 vs 终裁事实：`gate/answered` 记"谁答、答什么、改后的 args"；`gate/decided` 记框架终裁（每调用一条）。二者不一致（人 allow + 规则 deny 赢人裁）时，**终裁以 `gate/decided` 为准，答复原样留档**。
- 采纳策略：取 `gate/answered` 的 `verdict` + `modified`（allow 无改 = 采纳；带改参数 = 修改/deny = 拒绝）；`gate/decided` 只记终裁身份。
- `resume` 续跑：`ask` 级线程归后续里程逻辑；遇 `gate/answered (allow)` → 不再重问人，从拒绝/执行事实继续。

---

## 5. `LedgerStore` SPI（integrations 实现）

```java
public interface LedgerStore extends AutoCloseable {
    /**
     * 追加事件。幂等：同 eventId 重复 append 返回已存在的 seq，不抛错不新增。
     * 返回后事件视为已持久（持久化语义由实现保证——见 §6 各后端的承诺强度）。
     */
    long append(Event event);

    /**
     * 按 seq 升序读一个会话的账本。实现必须保证：读到 seq N 后，
     * 再次 read 返回 N+1 起的流（顺序一致性）。
     */
    LedgerReader read(String sessionId);

    /**
     * 会话内最大 seq（resume 时定位断点）。
     */
    long lastSeq(String sessionId);
}
```

SPI 边界裁决：崩溃闭合（I3）、seq 分配、schema 校验都在 **core 的 Ledger 编排层**，不在 Store——Store 只管字节落盘。这样换后端不重写闭合逻辑，且 Store 实现者不用理解账本语义。Store 实现者只见事件字节 + 三个方法。

---

## 6. M0 默认后端：本地文件（`tianshu-ledger-file`）

格式：**每会话一个 JSONL 文件 `<ledgerRoot>/<sessionId>.jsonl`，一行一事件（信封 + payload 序列化）。**

写入路径与崩溃窗口（指导写代码的核心细节）：

```text
append(event):
  1. eventId 幂等检查（内存索引 sessionId-lastSeq + 文件尾扫描兜底）
  2. 追加写一行（含换行符）到 FileOutputStream（append 模式）
  3. flush；每 N 条或每 T 毫秒 fsync（组提交——M0: N=1，先保正确后保性能）
  4. 返回 seq
```

崩溃窗口语义：

- `fsync` 前 kill -9 → 尾行可能残缺（半行）→ 重启时读入检测：最后一行 JSON 解析失败 → 截断该半行（该事件视为未发生，调用方靠 Runtime 的 Turn 原子重做兜底——§4.2）
- `fsync` 后 kill -9 → 事件已持久，I1/I2/I3 全部成立

持久承诺强度：M0 = `fsync` 完成才算 append 成功（最强语义，性能预算内：单会话串行，append 吞吐目标 >10k events/s 在 SSD 上；fsync 组提交 N=1 也可达；实测后放开 N）。

文件增长与压缩：账本文件不压缩不轮转（append-only 是事实的完整性）；归档策略（冷会话搬对象存储）属运维层，M1 后议。

---

## 7. 已知风险与裁决记录

| # | 风险 | 裁决 |
|---|---|---|
| R1 | 多进程并发写同一会话（同一任务被两个实例同时接管） | M0 拒绝：文件后端用 `FileLock` 排他锁，第二个实例启动即失败（fail-closed）；分布式锁是 M3 以后的集成层问题 |
| R2 | `resume` 重放 Turn 时非幂等工具被再次执行（崩溃前工具已生效，重做再执行一次） | 承认这是 M0 已知边界（CC/Codex 同样边界——非幂等副作用的完美 resume 是开放问题）；缓解：重做 Turn 前先回放已执行工具结果（§4.2）；彻底解法等 M2 Gate 的不可逆分级联动 |
| R3 | 半行截断误伤（合法 JSON 恰好被截断成另一合法 JSON） | 概率上不可能；事件行以换行符结尾，截断行结尾执行——检测条件是"最后一行无换行符或解析失败"双条件 |
| R4 | metadata 透传字段被业务塞大 payload | schema 校验不限制 metadata 体积（框架不解释），但文档警示：metadata 不进投影索引，别当存储用 |

---

## 8. 测试合同（M0 验收的账本部分）

| 测试 | 断言 |
|---|---|
| 顺序与幂等 | 连续 append 1 万条：seq 1..10000 连续；重复 append 同 eventId 返回原 seq，总数不变 |
| 崩溃闭合 | 写到 seq=N 无终态 kill -9 → resume：读到合成 `task/aborted {synthesized:true}` 在 N+1 |
| 半行截断 | 人为写半行 JSON 后 read：截断告警 + 可读 seq 1..N-1 |
| 断链 fail-loud | 人为删中间一行：`verifyChain` 抛 `SEQ_BROKEN`（`LedgerStoreException` 错误码承载——实现裁决 D20，不设独立异常类型） |
| replay 三态 | 同一账本分别跑 resume/诊断投影/评估回放，结果一致性断言 |

---

## 9. 开放问题

| # | 问题 | 状态 |
|---|---|---|
| Q-L1 | fsync 组提交的 N/T 参数（M0 锁 N=1，性能实测后放开） | M0 后校准 |
| Q-L2 | JDBC 后端 schema（单表 vs 按会话分表） | M1 设计 |
| Q-L3 | 跨会话的账本级联查询（多 agent 共享任务）——预留还是拒绝 | 等编排场景实测 |
