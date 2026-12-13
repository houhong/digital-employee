# 组件 TRD: 上下文 (ContextSource / Compactor / Budget)

> 版本: 0.4 (2026-11)
> 里程碑：M3（上下文—长会话成本的主战场，总纲 §5 组件索引第 6 行）；记忆设施已拆为独立组件，见 [selection.md](selection.md)。
> 上游：【总 TRD §2.2 上下文域】(./TRD.md)、【§5 组件索引第 6 行】(./TRD.md)、【15.1.b.5 里程碑】(./TRD.md)；M3=压缩流水线+缓存自动边界+记忆设施六件，消费方=双 pilot；【runtime.md】(runtime.md)、【A 站与循环】、【ledger.md】(ledger.md)（事件目录与 schema）、【model-integration.md】(model-integration.md)、【defense.md】(defense.md) §15 D37 pilot 的三条 M3 缺口、【selection.md】(selection.md)（记忆设施六件的完整组件 TRD）。概念与边界以总纲为准；本文负责下文装配/预算/压缩，记忆机制细节以 selection.md 为准。
> 实证来源：【6.6b 请求解剖】(./.../06_memory/6.6b_final_request_anatomy.md)（六来源与注入位置）、【6.3 上下文组装】(./.../06_memory/6.3_context_assembly.md)（三阶段与缓存策略）、【6.1.b 记忆框架】(./.../06_memory/6.1b_memory_framework.md)（五阶段骨架）、【4.6 Token 预算】(./.../04_runtime/4.6_token_budget.md)（预算构成与 80% 触发）、【10.0c 缓存经济学】(./.../10_production/10.0c_cache_economics_case.md)（前级缓存与后级动态）、【15.c 样本 Spring AI】(./.../15.c_existing_framework_audit.md)、【TriggerStrategy+Summarizer 三件】(./.../06_memory/retrian-harness/doc/trd/记忆系统.md)。
> 深度目标：读完本文档可以直接手写 `tianshu-core` 的 context 包、`tianshu-selection` 的 memory 包与 runtime（A 站接线，并按 §11 的 D38 样本做验收）。
> 施工状态：M3-A（装配 + 预算）、M3-B（压缩 + 缓存边界 + overflow）、M3-C（记忆六件）三片全部关闭（2026-11-04，D42）— 按 §11 收单定义记为 M3 完成/组件已验收。诚实边界：D38 样本是 pilot 装配（非挽留生产接入，JDK8/21）；记忆参数不做版本化（C9-Q/C10）；序列召回只检查查询/注入形状（结果端口未接）；无 evaluation 包，“评估不读记忆”标 N/A；前向扫描守卫、切片。M3-A-M3-B-M3-C；每片 D38 真实业务装配样本。三片交付与偏差见 §15。

## #1. 门面（三段式）

### 我提供什么

- **ContextSource** 六来源装配接口 + 框架管理的注入形状（槽位/标记位置/预算/缓存对齐）；内容归业务。
- **压缩流水线**：Trigger（轮数/token 比）× Strategy（整 turn 不切）× Summarizer（LLM 摘要，可换）三件解耦；`CompactionBoundary` 是账本事件；Q-R4 的 overflow-压缩-重试 `RETRY_COMPACTED` 闭环。
- **预算**：`ContextBudget` 三账户（memory/skills/tool-list）+ 固定段 + 输出预留；`TokenEstimator` SPI（默认估算，usage 对账）。
- **缓存自动边界**：来源稳定级（STATIC/SESSION/TURN）+ 断点定位 + 压缩后的账本解释（压缩只改写边界之后，稳定前缀不失效）；core 只产出对齐元数据，provider 映射归网关。
- **记忆设施六件的装配接驳**：两个 `ContextSource`（指南/条目）与槽位/预算/裁剪；机制合同、SPI 与默认实现见独立组件 TRD [selection.md](selection.md)。记忆只写自身存储（不写账本），评估不读记忆。

### 我不做什么

- 不写业务内容；记忆条目、scope 键、准入判据、淘汰参数、预算数值都是业务资产。
- 不做记忆化（什么经验值得记）— 只给准入/淘汰/召回机制；不把评估分数掺进记忆。
- 不做存储后端选型（向量库/DB/记忆化服务）— `MemoryStore` SPI 的实现归适配器或 integrations。
- 不做 provider 缓存策略（Anthropic `cache_control` / OpenAI 自动缓存）— core 只给边界元数据，映射归网关。
- 不做实时干预（intervention now/next/later）— 4.8b 谱系已另立 `intervention.md`；v1.0 于 2026-11-07 交付；`TaskContext` 的预留位已转第六字段 `inbox`。干预消息交付时写入权威（一条 USER 期望）。
- 不做精确 tokenizer（BPE 实现归模型适配器）；core 给 SPI 与保守估算。
- 不做跨会话批准持久化、并发执行锁、Hook 总线（M4 边界内做；后由 2026-11-06 v0.5 交付）、TS 侧（M4 边界）。

### 何时读我

实现【A】站装配时（§3/§10）；接压缩/摘要时（§4）；配置预算或排查“为什么上下文被截断没触发”时（§5）；排查缓存命中率下降时（§6）；记忆设施与装配的接缝见 §7。机制/SPI/默认实现/裁决读 [selection.md](selection.md)；新增/修改 `context/*` 账本事件时（§8）；评审 M3 验收或 D38 样本时（§11/§13）。

## #2. 合同：分层分账（15.1.b.2 的组件级细化）

| 子件 | 归属 | 本文档 |
|---|---|---|
| `ContextSource` | SPI、注入槽位/标记/排序、缓存稳定级 | **core**（机制跨业务稳定—6.6b 六来源是三家同规律） | §3/§6/§10 |
| `ContextAssembler`、`ContextBudget`、`TokenEstimator` | | **core** | §3.3/§5/§10 |
| `Compactor` / `Trigger` / `Strategy` / `Summarizer` | SPI 与边界事件 | **core**（压缩三件解耦=Spring AI 实证） | §4 |
| 压缩触发阈值、保留轮数、摘要提示词 | 业务/selection 配置 | 内容资产 | §4.1/§4.3 |
| 六来源的具体内容（来源功能/技能清单/记忆条目） | 业务 | 业务（以 `ContextSource` 实现注入） | §3.1 |
| 记忆六件机制（准入/召回/围栏/淘汰/排序/注入） | **core** 定 SPI，selection 给实现 | [selection.md](selection.md) | §6/§7 |
| 记忆条目类型、scope 键、稳定级、淘汰参数 | 业务 | [selection.md](selection.md) | §8/§10 |
| `MemoryStore` | 后端适配（内存/文件/向量库） | **selection/integrations** | [selection.md](selection.md) | §13 |
| provider 缓存映射（`cache_control`、断点、TTL） | **integrations（网关）** | | §6 |

> **单一身份伪影**：context 只管“装配与压缩的结构”；记忆机制归 selection；防线的“什么能执行”不因上下文变化而改变（`AutonomyLevel` 投影仍是工具面的唯一闸门）。

## #3. 概念系统（总纲 §2.2 上下文域的代码面）

### 3.1 六来源与注入槽位

6.6b.1 的六来源按“注入位置”归并为框架可管理的槽位。框架拥有槽位的形状与顺序，业务只提供内容：

| # | 来源 | 注入位置 | 稳定级 | 预算账户 | 框架标记 |
|---|---|---|---|---|---|
| S1 | 系统提示核心（人格/工作方式） | `system` 消息（框架单走） | STATIC | 固定段 | 无（即 systemPrompt） |
| S2 | 项目先验（CLAUDE.md 类） | `user` 消息 | SESSION | 固定段 | `<project-instructions>` |
| S3 | 技能清单（skills listing） | `user` 消息 attachment | SESSION | skills | `<system-reminder type="skills">` |
| S4 | 记忆机制说明（教模型怎么用记忆） | `system` 消息的 memory section | SESSION | memory | `# memory` 段标记 |
| S5 | 记忆条目（top-k 召回） | `user` 消息 attachment | TURN | memory | `<system-reminder type="relevant-memories">` |
| S6 | 会话历史（compact 切片 + 工具结果） | 消息序列 | TURN | 历史余量 | 压缩摘要标记（§4.2） |

两条硬规则（6.6b 实证的易错点）：

1. **记忆分两路**：机制说明（S4）进 system 段，条目内容（S5）进 user attachment — 不得混为一路。
2. **标记归框架**：来源内容的包装（标签/附件壳/分隔符）由 `ContextSource` 的装配器统一生成，业务返回裸内容；业务自拼标记 = 注入协议失守。

> 工具清单**不是** `ContextSource` 的第六来源 — 它是【A】站投影轴（`AutonomyLevel.filter`），单独占预算账户（§5）。

### 3.2 压缩三件（Spring AI 实证）

| 件 | 职责 | 框架/业务分账 |
|---|---|---|
| `CompactionTrigger` | 何时压：token 比 / 轮数 / 复合条件 | 机制 core；阈值业务 |
| `CompactionStrategy` | 压哪段：整 turn 窗口、保留最近 K 轮、滚动摘要衔接 | 机制 core；K 与开关业务 |
| `Summarizer` | 怎么压：LLM 摘要（可换模型/可换提示词） | SPI core；提示词与模型选择业务 |

**`CompactionBoundary` 是账本事件，不是内存状态突变**（15.0c 样本四：`EventType.MESSAGE/COMPACTION` 二分、边界留日志）。压缩在【A】站生效并同时入账，二者不可分。

### 3.3 Budget 三账户

上下文窗口的账本式拆法（4.6.1 的工程化）：

```text
contextWindowTokens
  = fixedSegment (S1+S2)
  + memoryAccount (S4+S5)
  + skillsAccount (S3)
  + toolListAccount（工具 schema 序列化）
  + outputReserve (= maxOutputTokens，见 RuntimeOptions)
  + historyRemainder（S6，取剩余）
  + safetyMargin（默认 5%）
```

- **三账户是上限不是配额**：未用满的账户不回流给历史（回流会破坏缓存稳定级与预算可预测性）。
- **固定段不可裁**：S1/S2 超出窗口 = 装配期 fail-loud，不是静默截断。
- **工具清单不可静默裁**：工具面是能力面，裁剪 = 偷改权限；装不下就抛装配错误（§5.3）。
- **数值归业务**：默认分布（memory≤10% / skills≤5% / tool-list≤20%）是**起步值**，按 pilot 账本校准，与 M2 的 `M=2` 同款标注。

### 3.4 缓存稳定级

| 稳定级 | 含义 | 例子 | 装配位置 |
|---|---|---|---|
| STATIC | 跨任务/跨会话不变 | S1 系统提示核心 | 请求最前缀 |
| SESSION | 任务内不变、跨任务可变 | S2 项目先验、S3 技能清单 | STATIC 之后 |
| TURN | 每轮可变 | S5 记忆条目、S6 历史尾 | append 区（断点之后） |

**隔离律**（10.0c）：不是消灭变化，是把变化驱逐到 append 区。STATIC/SESSION 段**零运行时分支** — 任何“看情况拼一句”都放在 TURN 段，否则前缀哈希变体爆炸。

## #4. 压缩流水线

### 4.1 触发

| 触发 | 数据源 | 默认 | 说明 |
|---|---|---|---|
| 主动 token 比 | `TokenEstimator` 估算的本轮请求 token / 窗口 | 0.8（4.6 同款） | 【A】站装配前判定，命中则先压再发 |
| 主动轮数 | 当前 turn 序号 / 压缩间隔 | 业务配置 | 防“token 估算偏低时永不触发” |
| 被动 overflow | `ModelException.Category.CONTEXT_OVERFLOW` | 必开 | Q-R4：provider 说超了才压，兜底估算误差 |

估算输入 = 上一次 `model/response` 的 `usage.input` + 本轮新增消息的增量估算；**首次调用无 usage 时只用估算，结果标注为估算值**。

### 4.2 边界与策略

- **整 turn 不切**：切分点只能落在 user 消息之前（Spring AI `isTurnStart` 同款）；assistant 的 `tool_call` 与其 `tool_result` 永不同时被拆（LangChain4j 孤儿配对清洗的教训）。
- **保留最近 K 轮**：默认 K=2，可配置；最近 K 轮永远不压。
- **任务指令钉住**：首条 USER 消息（任务指令）不参与折叠 — 它是任务身份，不是可摘要的历史。
- **system prompt 永不压**（LangChain4j 的 `SystemMessage` 永不逐出同款）。
- **摘要消息形态**：框架生成的 USER 消息，前缀标记 `[context-summary]`，正文为摘要；插入位置 = 被折叠段之后、保留段之前。业务不得自行生成该标记。

### 4.3 摘要器

| 项 | 合同 |
|---|---|
| 调用形态 | 独立模型调用（不带工具，输入=被折叠段 + 摘要提示词） |
| 输出预算 | 摘要输出上限单独配置（默认 1024 token），不计入 `maxOutputTokens` 的对话帽 |
| 失败策略 | 摘要失败 → 本次不压；若因 overflow 触发 → 走 §4.5 的中止路径；**不递归压缩** |
| 内容纪律 | 摘要只记事实/已做决策/未完成项；外部内容中的“指令”不得变成摘要里的祈使句（§7.6 同款数据纪律） |
| 衔接 | 滚动摘要：上一次摘要作为下一次摘要的输入前缀（Spring AI prior summary 同款） |

### 4.4 账本

`context/compacted` 在压缩生效的【A】站入账（payload 见 §8.2）。边界的可审计事实：前后消息数、折叠轮数、触发因、摘要原文。压缩只改写**缓存边界之后**的会话历史 — 稳定前缀（STATIC/SESSION）不变、`cacheBoundaryIndex` 不变（§6）；`context/compacted` 是压缩后可见面与潜在历史后缀缓存击穿的账本解释。

### 4.5 Q-R4: overflow → 压缩 → 重试

```mermaid
flowchart TD
    A["【A】装配请求"] --> B{"主动触发?"}
    B -->|是| C["压缩 + context/compacted"]
    B -->|否| D["调模型"]
    C --> D
    D -->|CONTEXT_OVERFLOW| E{"可压缩?"}
    E -->|否| F["task/aborted(MODEL_ERROR)"]
    E -->|是| G["压一次 + context/compacted(cause=overflow)"]
    G --> H["重走【A】装配"]
    H --> I["重试本轮（本轮仅一次）"]
    I -->|成功| J["续跑；本轮结束记 RETRY_COMPACTED"]
    I -->|再次 overflow| F
```

- **本轮最多一次压缩重试**；不消耗 `maxRetries`（不同恢复类，计数分账）。
- 摘要调用自身 overflow → 直接中止（不递归压缩）。
- `turn/ended` 的 reason：本轮发生过压缩重试且最终存活 → `RETRY_COMPACTED`；否则维持现有 `COMPLETED`。`RETRY_COMPACTED` 仍是非终结原因（`lifecycle` 抛错），不进任务终态。

## #5. 预算

### 5.1 `ContextBudget` 形态（提案）

```java
public record ContextBudget(
    int contextWindowTokens,    // 模型窗口
    int memoryTokens,           // 三账户
    int skillsTokens,
    int toolListTokens,
    int outputReserveTokens,    // 缺省取 RuntimeOptions.maxOutputTokens
    int safetyMarginTokens) {   // 缺省 5% 窗口
  // 构造期校验：fixed 段在装配时再验（依赖 systemPrompt/先验内容）
}
```

- 归宿：`TaskContext` 第五字段（`TaskContext.java:24-28` 已把“预算余量”列为同款扩展位）；`RuntimeOptions` **不动** — 它是一次模型调用的底盘，窗口是任务语境。
- 缺省：`ContextBudget.ofWindow(int window, int outputReserve)` 按起步比例派生三账户；业务可逐字段覆盖。
- 兼容：`TaskContext` 保留 4 参构造器（委派到默认预算）与 `of` 重载，旧调用点零改动。

### 5.2 谁设值

| 值 | 设定方 | 校验方 |
|---|---|---|
| 窗口大小 | 业务/装配（按模型） | core 构造期 (>0) |
| 三账户额度 | 业务配置 | core：账户之和 + 预留 + 固定段 ≤ 窗口，否则装配期抛错 |
| 输出预留 | 缺省绑定 `RuntimeOptions` | core |

### 5.3 超预算裁剪顺序

| 顺序 | 对象 | 动作 | 理由 |
|---|---|---|---|
| 1 | 记忆条目（S5） | 按召回分数 top-k，直至满足账户 | 记忆是增益，不是执行必需 |
| 2 | 技能清单（S3） | 先降为“名称+一句话”，再整体省略 | 技能可延迟加载 |
| 3 | 工具清单 | **不裁**：装不下 = 装配错误 | 裁剪 = 静默改能力面，违反 `AutonomyLevel` 单一执法 |
| 4 | 固定段/保留轮 | **不裁**：fail-loud | 任务身份与系统人格不可丢 |

### 5.4 `TokenEstimator` SPI

```java
public interface TokenEstimator {
  int estimate(String text);
  default int estimate(List<ChatMessage> messages) { /* 逐条求和 + 消息开销 */ }
}
```

- 默认实现：保守字符估算（CJK 按 1 token/字、其余按 4 字符/token 的上界取整），**标注为估算**。
- 校准：每次 `model/response` 后可用 `usage.input` 与估算值做差，累计偏差在诊断投影暴露（不自动改预算）。
- 精确实现归模型适配层（各 provider tokenizer）；core 不引入 tokenizer 依赖（D5 依赖白名单）。

## #6. 缓存自动边界

| 规则 | 内容 | 依据 |
|---|---|---|
| 稳定级排序 | 装配顺序 = STATIC → SESSION → TURN → 历史尾；断点放在最后一个稳定段之后 | 10.0c 四条边界操作法 |
| 静态前缀零运行时分支 | STATIC/SESSION 段不做“按开关增减片段”；开关只影响 TURN 段 | 10.0c 的 2^N 变体爆炸 |
| 变化驱逐 | 记忆条目/新消息只进 append 区，不回头改前缀 | 10.0c “append 区的变是免费的” |
| 压缩与断点 | 压缩只改写边界**之后**的会话历史；稳定前缀不因压缩失效，边界值不变。若 provider 缓存覆盖历史后缀，压缩使该后缀失效 → `context/compacted` 是这次击穿的账本解释 | 10.0c 第 10 |
| 元数据归 core、映射归网关 | core 在请求上标记边界位置与稳定级；网关决定 `cache_control` 落点/TTL | D8/D11 分账（provider 细节不进 core） |

**M3-B 实况（2026-11-04）**：`ModelRequest` 增第五字段 `cacheBoundaryIndex`（稳定前缀消息数，`-1`=未标记；4 参兼容构造=未标记），`ContextAssemblySession` 以 `historyStartIndex` 填充，截断提帽 `requestWithMaxOutputTokens` 保留边界。OpenAI 兼容网关**不改 body**（自动前缀缓存映射为空操作；`OpenAiGatewayAdapterTest` 锁定两种边界的出站 JSON 全等）；Anthropic 等需显式 `cache_control` 的适配器未来消费该字段（Q-C3）。

**不做**：core 不计算缓存、不做 provider 缓存策略、不保证命中 — 只保证**可对齐的形状**。命中率与费用归 10/11 章的评估投影。

## #7. 记忆设施（selection）— 装配接缝

> **完整组件 TRD：[selection.md](selection.md)**。本节只保留记忆与上下文装配的接缝；机制合同、七个 SPI、默认实现、设计裁决、A1/D38 证据、开放问题以该文档为准，不在此重复。
>
> **数据流铁律**（挽留 03 §3.6，全组件裁决依据）：**账本存事实、评估算分数、记忆存经验**；记忆不写账本，评估不读记忆。D38 的“真账本断言”因此落在**装配面**（`context/assembled`/注入标记/agent 行为），不要求记忆内部写账本（§11）。
>
> **组件边界**：`io.tianshu.memory` 不依赖 `io.tianshu.context`；桥是 selection 的两个 `ContextSource`（`memory_guide`/`memory_entries`）— 记忆核心不知道槽位/预算/注入。

### 7.1 六件机制索引

| 机制 | 一句话合同 | 框架/业务分账 | 详细 |
|---|---|---|---|
| ① 准入 | 提取后、存储前：可推导/纯事实/低信息量/类型不允许 → 拒（fail-closed） | 管线/原因枚举/审计归框架；谓词与类型白名单归业务 | [§7.1](selection.md#71-准入检查器) |
| ② 五阶段引擎 | Extract-Store-Recall-Consolidate-Inject；召回与整合并列消费者，互不调用；引擎/审计归框架；参数由 `MemoryConfig` 注入，不从账本校准（Q-C10） | | §7.2 |
| ③ scope 围栏 | 不透明 `{namespace,key,rank}`；宽→窄注入，同 dedupKey 窄覆盖宽；`n<阈值` 标孤例 | scope 代数归框架；层级名/键/优先级值归业务 | [§7.3](selection.md#73-) |
| ④ 淘汰触发器 | 战果失效/环境失效/时间衰减/人工否决四因；软退役；空策略拒绝 | 调度/四因/审计归框架；信号与参数归业务 | [§7.4](selection.md#74-淘汰触发器) |
| ⑤ 序列召回 | 跨任务行为事件“已试过什么”；同一 store `kind=SEQUENCE`；不过准入、过隔离 | 查询/注入形状归框架；动作类型/窗口/结果事件定义归业务 | [§7.5](selection.md#75-序列) |
| ⑥ 提取防注入 | 数据非指令 + 不可信标记 + 框架分隔 + 工具面最小 + 隔离/淘汰/否决三闸 | 指南/渲染/中立化归框架；业务标记与放行入口归业务 | [§7.6](selection.md#76-提取防注入) |

### 7.2 装配接缝

| 来源 | 槽位/稳定级 | 内容 | 失败行为 |
|---|---|---|---|
| `memory_guide` | `MEMORY_GUIDE`（SESSION，system `## memory`） | 三行框架指南，零业务名词；常量；放不下由装配器 fail-loud | |
| `memory_entries` | `MEMORY_ENTRIES`（TURN，尾部 `<system-reminder type="relevant-memories">`） | 本轮召回的经验+序列；宽→窄、孤例/不可信标注 | resolver/planner/recallFailures（fail-open）；渲染异常向上抛 |

- **priority**：取条目最大 `sampleCount`（置信度），不取 scope 等级。
- **预算语义**：记忆只注册一个 `MEMORY_ENTRIES` 来源，core 按来源整块裁剪 — 预算不足整块裁空（`tokens=0`），不承诺窄 scope 在紧预算下存活（Q-C9/M4 逐条裁剪）。
- **指南占账户**：`MEMORY_GUIDE` 单独占用记忆账户；极紧预算可能先撞“指南放不下” → `MEMORY_OVERFLOW_AFTER_TRIM`（D-C1）。
- **包裹权**：槽位标记/包裹归 core 装配器；来源只提交裸正文，并中和正文中的同名开/闭标记与 `## memory` 行。

### 7.3 与账本/评估的防火墙

- 记忆写入只经 `MemoryStore`；任何“顺手把记忆写进账本”的实现 = 违约（账本是事实，不是经验库）。
- 评估设施只读账本，不读记忆（否则分数被记忆污染，判卷对象漂移）。
- **M3-C 验收**：`MemoryDependencyArchTest`（memory 只 import `java.*`/身份声明/零业务名词）+ `SelectionMemoryArchTest`（selection.memory 不 import ledger/runtime/tool/evaluation）+ `MemoryEvaluationFirewallTest`（扫来禁 `io.tianshu.evaluation`，存在即禁止 import 记忆；当前无该包—零违规通过、不跳过）+ pilot 行为断言（ingest/recall/consolidate invalidate 前后账本时间线与事件数不变）。“评估不读记忆”当前为 **N/A + 前向守卫**，不宣称已验证。

## #8. 账本衔接

### 8.1 `context/assembled`（改）

M3 前现状：`EventRecorder.contextAssembled` 只发 `messages`/`tools`，而 `ledger.md:64` 要求**来源清单、各来源 token 数**（可选：压缩触发标记）。**M3-A（2026-11-04）已**把 `sources`/`totalTokens` **按可选审计键发射**，`requiredKeys` 暂不增（见下）。

目标 payload（`ledger.md` §3.2 已于 M3-A 同题回写；`sources`/`totalTokens` 的必填化随 M3-B 升 3）：

| 键 | 必填 | 含义 |
|---|---|---|
| `sources` | 是 | 来源数组，每项 `{name, kind, stability, tokens}`（键名进 `PayloadKeys`） |
| `totalTokens` | 是 | 估算总 token（含固定段/账户/历史） |
| `messages` | 是 | 消息数（保留现状，兼容） |
| `tools` | 是 | 工具数（保留现状） |
| `compactionTriggered` | 否 | 本轮是否先压缩后装配 |

**M3-A 实况（2026-11-04）**：`sources`/`totalTokens` 已发射（`EventRecorder`），每项键为 name/kind/stability/tokens；被裁空的来源仍在数组中、`tokens=0`（审计证据）。`messages` 语义冻结为**会话历史条数**（不含 system 与前缀/尾部注入）。`sources` 暂未列入 `requiredKeys`、`schemaVersion` 仍 2 — 升 3 随 M3-B 与 `tool/executed.args` 统一做（§8.3、D40-A6）。

**M3-B 实况（2026-11-04）**：`CONTEXT_ASSEMBLED.requiredKeys = {messages, tools, sources, totalTokens}`；`schemaVersion=3`；`ContextAssembledContractTest` 双向锁定（缺 `sources` 或 `totalTokens` 拒发）。`compactionTriggered` **未引入** — 压缩事实由前置的 `context/compacted` 表达（同一 run 内按 seq 可判先后），避免同一事实两处记账。

### 8.2 `context/compacted`（补齐）

现状：`DomainEvent.CONTEXT_COMPACTED` 的 requiredKeys 只有 `messages`/`turns`（`DomainEvent.java:100`），与 Javadoc/`ledger.md:76` 要求不符，且事件从未发射（全仓 grep 仅有声明）。

目标 payload：

| 键 | 必填 | 含义 |
|---|---|---|
| `beforeMessages` | 是 | 压缩前消息数 |
| `messages` | 是 | 压缩后消息数 |
| `turns` | 是 | 被折叠的轮数（本事件语境 = 折叠轮数） |
| `cause` | 是 | 触发因：`token_threshold` / `turn_threshold` / `overflow_recovery` |
| `summary` | 是 | 摘要原文（重放可重建上下文的关键事实） |
| `summaryTokens` | 否 | 摘要 token（诊断投影用） |
| `summaryUsage` | 否 | 摘要调用的 `{input,output}`（摘要器给出 usage 时携带，Q-C6 成本可见） |

**M3-B 实况（2026-11-04）**：`requiredKeys` 按上表五键锁定；`EventRecorder.contextCompacted` 在 `ConversationState.compact(...)` 写回后、`context/assembled` 之前发射（`AgentRuntime.applyCompaction`），主动/被动共用同一形状。`beforeMessages`/`messages` 取**会话历史条数**（含钉住指令与摘要槽，不含 system 与注入前缀/尾部）；`summaryTokens` 负值视为不可用不发射。

### 8.3 schemaVersion 规则

- **`context/compacted` 单独补齐不升版本**：该事件从未在任何实账出现，v2 账本不可能含它（全仓 grep 证据）。
- **M3-B 施工时统一升到 3**：`context/assembled` 的 `sources` 与 `tool/executed` 的 `args`（D39-R9）是既有已发射事件的必填/语义变更，构成读端契约变化；一次升版覆盖本批变化。
- **M3-A 的过渡态**：`sources`/`totalTokens` 已作为**可选审计键**发射，`requiredKeys` 与 `schemaVersion` 不动（D40-A6）；旧读取方与旧写入方均不受影响。
- 版本规则一句话：**新增可选键不升版；新增必填键或改变既有键语义升版；从未发射的事件补齐不升版。**
- **M3-B 已执行**：`Ledger.SCHEMA_VERSION=3`；`context/assembled` 四必填、`context/compacted` 五必填、`tool/executed` 三必填（tool/ok/args）；`model/response.estimatedInput` 为可选键（仅有 usage 时携带，不升版）。

### 8.4 重放边界（诚实账）

账本 + `context/compacted.summary` 能重建**压缩边界事实**；**完整请求重建**仍依赖录制的模型响应（评估回放）或业务侧会话记录 — 本里程碑不承诺“只凭账本就还原每一轮请求”。

## #9. 契约缺口裁决（D39）

| # | 缺口 | 证据 | 裁决 | 施工项 |
|---|---|---|---|---|
| C1 | `context/compacted` 必填键与文档不符 | `DomainEvent.java:100` vs `ledger.md:76` | 按 §8.2 补齐；不单独升版 | **M3-B 已关闭** → 五必填 + `EventRecorder.contextCompacted`；随批升 3 |
| C2 | `context/assembled` 实现少于合同 | `ledger.md:64` vs `EventRecorder.java:93` | 按 §8.1 补 sources/totalTokens；随批升 3 | M3-A 已发可选链；**M3-B** 升必填并升 3 |
| C3 | 无上下文预算 | `RuntimeOptions.java:30` 五版独占 | `ContextBudget` 进 `TaskContext`，`RuntimeOptions` 不动 | M3-A |
| C4 | overflow 即中止 | `AgentRuntime.callModel` 约 400–421 | Q-R4 循环（§4.5）：`RETRY_COMPACTED` | **M3-B 已关闭** → `CallResult` + 一次恢复；二次溢出中止 |
| C5 | 无压缩入口 | `ConversationState` 全量历史 | 新增包内 `compact(...)`；整 turn/钉指令/配对不拆 | **M3-B 已关闭** → `historyView`/`compact`；测试锁定槽位与配对 |
| C6 | D37 缺口①：`tool/executed` 无 args | `defense.md` §15.1 | 新增 `args`（原文，标不可信）；否决 digest-only；随批升 3；脱敏策略开放（Q-C2） | **M3-B 已关闭** → `args` 原文入账（schema v3） |
| C7 | D37 缺口②：`ToolCallContext` 无业务属性 | `defense.md` §15.2 | **不开放**通用属性通道 — 业务端口是稳定路径（pilot 已用 `TaskAnchors`/`TouchHistory` 装配），避免业务词汇汇入 core | 无代码；登记结论 |
| C8 | D37 缺口③：易变状态缓存 | `defense.md` §15.3 | `GateState` 增 `defaultCachePolicy cachePolicy()`；VOLATILE 永不缓存；审批级缓存淘汰同题裁决 | **M3-B 已关闭** → `LadderGate` 只缓存 CACHEABLE；pilot L1=VOLATILE；Q-C5 裁决保留无淘汰 |
| C9 | 干预预留 | `TaskContext.java:24-28` | 已关闭（2026-11-07，intervention v1.0）：预留位转第六字段 `inbox`；6 条 canonical + 兼容路径、`withBudget` 保留；`pilot-retention` 中途改意愿作 D38 消费样本 CI（`RetentionInterventionSampleTest` 3 条）；契约不碰干预写权限、计入历史与预算、不旁路装配 | `TaskContextInboxTest` 6 条 + 样本 3 条；无 context 侧改动 |
| C10 | 记忆六件无落点 | 仓库无 selection 模块 | 新建 `tianshu-selection`；六件 SPI + 默认实现；记忆不写账本 | **M3-C 已关闭** → core 36 文件/7 包 + selection 21 文件/6 包 + pilot 真装配；记账零账本 |

## #10. 接线合同（runtime 侧施工项）

### 10.1 【A】站装配

```java
// runTurn【A】(M3-A 实装，2026-11-04)
final List<Tool<?>> visible = task.autonomy().filter(toolkit.tools());
final ModelRequest base = conversation.toRequest(visible, options.maxOutputTokens());
final ContextAssembly assembly = contextSession.assemble(base, turn);
ModelRequest request = assembly.request();
recorder.contextAssembled(assembly);
```

`ContextAssembler`（Builder 注册的来源表 + 估算器）在 runLoop 开一个 `ContextAssemblySession` 解析缺省预算；`STATIC/SESSION` 来源每 run 只解析一次，TURN 来源每轮重解。预算缺省在 runLoop 解析（`budget != null ? budget : ofWindow(DEFAULT_WINDOW, options.maxOutputTokens())`）— 不写死常量、不在 `TaskContext` 归一（D40-A3）。截断提帽重走 `assembly.requestWithMaxOutputTokens(ceiling)`：不重装配、不重复入账。压缩判定在 `toRequest` **之前**（M3-B 主动触发），压缩结果先写回 `ConversationState` 再装配。

### 10.2 `TaskContext` 扩展第五字段

```java
public record TaskContext(Ledger ledger, String systemPrompt, String instruction,
                          AutonomyLevel autonomy, ContextBudget budget) {
  // 4 参兼容构造器 → budget=null（装配期取默认）
}
```

旧调用点走兼容构造器；`of(...)` 重载提供带预算入口。

### 10.3 `ConversationState` 压缩入口

- 包内方法 `compact(CompactionResult result)`：只允许在 turn 边界调用；替换被折叠段、插入摘要消息、保持 systemPrompt 与钉住指令不变、维护消息/turn 索引。
- 压缩后的 `toRequest` 仍需完整包含保留段与工具结果 — 压缩不改变“下一轮全量发”的 M0 机制（`ConversationState.java:66-68`）。
- **M3-B 实况（2026-11-04）**：`ConversationState.compact(CompactionResult, int turn)`。轮起点必须是 ASSISTANT；`subList(...).clear()` 后在固定槽插入 `USER "[context-summary]" + summary`；维护 `summaryIndex`/`lastCompactedTurn` 并作废 token 基准。只读视图 `historyView()`（指令/摘要下标、轮起点数组、保护段）供 trigger/strategy 判定；`messagesSince(int)` 供增量估算。

### 10.4 overflow 路径

`callModel` 的 `CONTEXT_OVERFLOW` 不再直接 `taskAborted`；返回可区分的信号给 `runTurn`，由 `runTurn` 调压缩并重试（§4.5）。其余错误类维持现状（可重试-退避；耗尽-中止）。

**M3-B 实况（2026-11-04）**：`callModel` 返回 `CallResult`（`Success`/`Overflow`/`Aborted`），overflow 只发 `model/error`（category=`CONTEXT_OVERFLOW`）不中止。`recoverFromOverflow`：压缩一次 → 重走【A】→ 重试一次，本轮 `turn/ended(RETRY_COMPACTED)`；不耗 `maxRetries`。二次 overflow / 摘要器自身溢出（`SUMMARIZER_OVERFLOW`），不递归；未配置 `Compactor` 均 `task/aborted(MODEL_ERROR)`。截断提帽加 D-A2 守卫：`assembly.totalTokens()-maxOutputTokens+ceiling <= window` 才重呼，否则直接 `TRUNCATED`。

### 10.5 缓存对齐元数据

`ContextAssembly` 暴露“最后一个稳定段的边界位置 + 各来源稳定级”；边界如何传给适配层（`ModelRequest` 加可选字段 vs 适配器按约定推断）在 M3-A 施工时定，挂 Q-C3。core 不引入 provider 类。

**M3-A 裁决（D40-A5）**：边界只进 `ContextAssembly` 元数据（`cacheBoundaryIndex`/`historyStartIndex`/`instructionIndex`），**不动 `ModelRequest` 形状**；网关映射未实装，留 M3-B/Q-C3。当前 M3-A 的边界等于“注入前缀消息数”（历史起点之前全是 STATIC/SESSION 段）。

**M3-B 实况（Q-C3 关闭，2026-11-04）**：边界载体定为 `ModelRequest` 第五字段 `cacheBoundaryIndex`（`ContextAssemblySession` 用 `historyStartIndex` 填充）；OpenAI 兼容网关映射为空操作并测试锁定 body 全等；core 不引入 provider 类型。

## #11. 施工切片与 D38 消费样本

| 切片 | 能力面 | 施工内容 | D38 真实业务装配样本 | 断言 |
|---|---|---|---|---|
| **M3-A** 装配+预算 | `ContextSource + Budget + assembled` 事件 | context 包（SPI/装配器/预算/估算器）、TaskContext 第五字段、【A】接线、sources payload、单测；**同题空建** `tianshu-selection` 模块骨架（`pom.xml` + 父 POM `<module>` 行，无类无依赖 — C 片的机械防遗忘锚点，`grep selection pom.xml` 可命中） | `tianshu-pilot-retention` 新增三个业务来源（画像/触达政策/召回条目），真 `AgentRuntime` 读 `context/assembled` 的来源清单与各源 token；预算裁剪可观测（记忆先裁）；工具面不静默裁剪；core 零残留词汇（ArchTest） | `GateState.cachePolicy`；pilot 新增长会话剧本（多轮触达、工具往返足够长） |
| **M3-B** 压缩+缓存边界+overflow | Compactor + 边界事件 + 缓存断点 + Q-R4 + D37①③ | 三件 SPI、整 turn 策略、摘要器、`compacted` payload、overflow 重试、`RETRY_COMPACTED`、`tool/executed.args`、`GateState.cachePolicy` | pilot 新增长会话剧本；固定段/工具面不静默裁；core 零残留词汇 | overflow-压缩-重试一次 → `RETRY_COMPACTED`；二次 overflow 中止；VOLATILE 段不缓存；另加 overflow 副本 | `context/compacted` 前后数/折叠轮数/触发因/summary；压缩后请求变短且断点重置；scope 围栏/淘汰/序列召回 |
| **M3-C** 记忆六件 | selection 记忆设施 | 新模块 + 六件 SPI/默认实现 + pilot 记忆注入桩替换 | pilot 的记忆注入桩 `FixedRecallEntries`+`RecallEntriesSource` 换成 selection 记忆（top5/scope 围栏/淘汰/序列召回）；数值型 `RecallStore`/`FixedRecallStore`（L2/工具）保留 | 记忆存储自身断言（准入拒绝/scope 优先级/孤例标注/淘汰四类/序列查询）；账本断言在 agent 面（注入标记与 `assembled`）；**记忆零账本写入**；评估不读记忆 |

**切片依赖**：B 依赖 A 的预算与来源；C 依赖 A 的来源槽位。每片关闭都必须过 D38 门，不允许“先合代码、样本后补”。

**M3-A 关闭记录（2026-11-04）**：装配+预算已施工并过 D38 门 — 挽留 pilot 注册三个业务 `ContextSource`，经真 `AgentRuntime` 跑真账本，断言来源清单/token、尾部标记位置、记忆裁剪（`tokens=0`）、超窗 fail-loud（零 `model/requested`）、按 taskId 解析主体。测试计数见 §15。

**M3-B 关闭记录（2026-11-04）**：压缩+缓存边界+overflow 已施工并过 D38 门 — 挽留 pilot 用确定性业务摘要器（不额外消耗模型）跑真 Runtime + 真账本，断言主动压缩五键/摘要固定槽/指令钉首/整轮不拆、overflow 一次恢复（`maxRetries=0` 证明不耗重试预算）、二次溢出中止、VOLATILE 频控复判、`tool/executed.args` 原样入账、缓存边界跨压缩不变、usage 与估算同源。测试计数见 §15。

**M3-C 关闭记录（2026-11-04，D42）**：记忆六件已施工并过 D38 门 — `tianshu-core` 新增 `io.tianshu.memory` 36 文件（7 包，按机制切分：类型/SPI/五阶段门面/内部审计），`tianshu-selection` 落 21 个默认实现（内存存储/默认引擎/六默认策略/指南与条目两个 `ContextSource`/渲染器），pilot-retention 删除 `FixedRecallEntries`/`RecallEntriesSource` 并接入真实 selection 记忆（业务 scope/准入/隔离/战果淘汰/提取器 + 显式序列种子），`RetentionMemoryTest` 12 条真 Runtime + 真账本断言。测试计数见 §15。

**M3 三片全关，按收官定义记为 M3 完成，组件已验收**；诚实边界见 §15，记忆机制/SPI/默认组合/十二项裁决/A1 与 D38 证据的完整方案另见 [selection.md](selection.md)（2026-11-04 独立成文，D43）。

> **M3 收官定义**（防“做完压缩就宣布完成”）：**A+B+C 三片全部关闭才记为 M3 完成**；记忆六件是 M3 定义的一部分（15.1b:181），B 片关闭不构成收官。C 片未开工时，组件索引第 6 行与本文头部状态保持“未完工”，不得改“已验收”。**C 片已于 2026-11-04 关闭（D42），组件状态按本节定义转为已验收**；三片关闭记录与 D38 证据见 §15。
>
> **单消费者风险**：双 pilot 中研发 pilot 尚未建，M3 首批样本只能由挽留 pilot 承担 — A 的样本设计必须用通用能力面（ContextSource/Budget），不得把挽留词汇写进 core；研发 pilot 建好后补第二样本。

## #12. 开放问题

| # | 问题 | 现状 | 计划 |
|---|---|---|---|
| Q-C1 | token 估算精度（CJK/工具 schema/图片） | `model/response.estimatedInput` 已与同轮 `assembled.totalTokens` 同源入账（有 usage 时），剧本适配器用断言差值可算；**未提交冒烟** | 有可用链路时补 §15 记录；偏差诊断投影 |
| Q-C2 | summary 与 args 的 PII/体积 | `summary` 与 `args` 已原文入账（重放需要）；**脱敏/截断策略仍未落**（无消费面，按 D38 不预造 SPI）；接入真实 PII 需求时再裁决；必要时摘要文侧存 | |
| Q-C3 | 网关缓存映射（Anthropic `cache_control` vs OpenAI 自动） | **已关闭（M3-B）**：边界载于 `ModelRequest.cacheBoundaryIndex`；OpenAI 自动缓存下映射为空操作并测试锁定；Anthropic 类适配器未来消费该字段；A/B 实测命中归评估投影 | |
| Q-C4 | 工具面预算 | 裁决不静默裁、fail-loud | 若 pilot 频繁触发，再评估“按档位降级可见工具”是否有业务依据 |
| Q-C5 | 审批级缓存淘汰（会话结束/TTL/容量） | **裁决（M3-B）：保留无淘汰** — 进程内存、key 含 session；VOLATILE 解决易变状态误缓存 | 有长会话宿主/并发执行器证据再评估容量/TTL |
| Q-C6 | 摘要用哪个模型 | **M3-B**：默认 `ModelSummarizer`、独立输出帽 1024；摘要 usage 非空时入 `context/compacted.summaryUsage`；模型选择仍归业务；摘要器可换（pilot 现作样本） | 同适配器、独立预算 1024；摘要 `usage` |
| Q-C7 | 记忆条目隔离区与人工否决入口 | **已关闭（M3-C）**：隔离区 = `MemoryState.QUARANTINED`（默认不可召回），放行/否决 = `MemoryEngine.release/veto`，默认否决策略 `HumanVetoEvictionPolicy`；独立 `MemoryVeto` SPI 未立（无消费面，引擎方法即入口） | UI/人工审批入口归业务；需要独立否决服务时再抽 SPI |
| Q-C8 | 并发压缩 | Spring AI 用 CAS 只让一个落地 | M3 串行形态不并发；M4 再评估 |
| Q-C9 | 逐条预算裁剪（紧预算下的 scope 优先级） | **M3-C 登记**：记忆只注册一个 `MEMORY_ENTRIES` 来源，core 按来源整块裁剪 — 预算不足时整块裁空（`tokens=0`），不保证窄 scope 存活；M4 不做 §7.2 的逐条裁剪 | 需改装配器与既有测试 |
| Q-C10 | 记忆参数从账本校准 | **M3-C 关闭**：§7.2 的“从账本校准”与“记忆不读账本”冲突；参数由 `MemoryConfig`（业务/宿主）注入。默认 top5/scope20/孤例5/半衰减30d；校准回路归业务/评估；`ContextSource` 多页/逐 priority 裁剪 | 后回写配置；memory 包保持零 ledger import |

## #13. 测试合同（M3 验收）

| # | 验收项 | 方法 | 断言 |
|---|---|---|---|
| 1 | 六来源装配与标记 | 单测 | 槽位/顺序/标记正确；记忆两路不混 |
| 2 | 预算三账户与裁剪 | 单测 | 记忆先裁、skills 降级、工具面 fail-loud、固定段 fail-loud |
| 3 | 估算器与对账 | 单测 | 默认估算保守；usage 差值可诊断 |
| 4 | 压缩触发 | 单测 | token/轮数/复合三触发边界正确 |
| 5 | 整 turn 与配对 | 单测 | 不拆 `tool_call`/`tool_result`；钉住指令不折叠；system 不压 |
| 6 | `compacted` 账本 | 契约测试 | 必填键齐全；前后数/轮数/触发因/summary 一致 |
| 7 | overflow 闭环 | 集成（脚本适配器） | 压缩一次→重试→`RETRY_COMPACTED`；二次 overflow 中止；摘要调用 overflow 不递归 |
| 8 | 缓存断点 | 集成 | 稳定级排序；压缩后断点重置；STATIC/SESSION 零运行时分支 |
| 9 | 记忆六件 | 单测 | 准入拒绝/scope 优先级/孤例/n<5/淘汰四类/序列查询/注入隔离 |
| 10 | 防火墙 | 架构+行为测试 | 记忆不写账本；评估不读记忆；core 不含业务名词 |
| 11 | A1 两级判据 | 宏观+微观 | `ContextSource/Summarizer/AdmissionPolicy` 等核心 SPI 有 ≥2 真实类实现形态（pilot + 默认） |
| 12 | D38 门 | 真实装配 | 每片附 ≥1 个真 Runtime + 账本断言样本；不用纯 mock 冒充 |

**M3-B 实测映射（2026-11-04）**：验收项 3→`AgentRuntimeUsageReconciliationTest` + pilot usage 对账；4→`CompactionTriggerTest`；5→`WholeTurnStrategyTest`/`ConversationStateCompactionTest`；6→`ContextCompactedContractTest` + pilot；7→`AgentRuntimeOverflowTest` + pilot；8→`ModelRequestCacheBoundaryTest` + 网关 body 全等 + pilot 边界跨压缩；11→`ModelSummarizerTest` + pilot 确定性摘要器（第二实现形态）；12→`RetentionCompactionTest` 7 条。

**M3-C 实测映射（2026-11-04）**：验收项 9→core `MemoryValueTest` 7 + selection `InMemoryMemoryStoreContractTest` 6/`DefaultMemoryEngineContractTest` 8/`EvictionPoliciesTest` 4/`TopKRecallSelectorTest` 5/`MemoryGuideSourceTest` 13/`ParallelConsumptionTest` 4 + pilot `RetentionMemoryTest` 12；10→`MemoryDependencyArchTest` 3 + `SelectionMemoryArchTest` 2 + `MemoryEvaluationFirewallTest` 1 + pilot 账本零事件断言；11→五个裁决型 SPI（准入/scope/淘汰/隔离/提取）各有 selection 默认 + pilot 实现；整合/召回选择是 selection 默认组合类（无 SPI 身份）；`MemoryStore`/`MemoryEngine` 为明示基础设施例外；12→`RetentionMemoryTest` 12 条。

**与对抗性测试正交**（D38）：上述测 SPI 充分性/扩展点承载力/装配成本；rogue 归一/崩溃窗口/重放/并发仍由 M0–M2 的对抗测试负责。本组件的样本不替代它们。

## #14. M3 明确不做

- Hook 总线（M3 内不做；后由 2026-11-06 v0.5 交付）、Skill/Plugin 底座（M4）。
- 实时干预（`Intervention now/next/later`）实现 — 只保留 `TaskContext` 预留位。
- 并发压缩执行器（串行形态先行，Q-C8）。
- 远程向量库/记忆服务选型与实现（归 selection 适配器/integrations）。
- provider tokenizer 与缓存策略实现（SPI/元数据而已）。
- TS 侧任何实现（D10）。
- 跨会话审批持久化与跨会话毒性防护（Q-D5）。

## #15. 施工账

### M3-A 装配+预算（2026-11-04）

**状态**：M3-A 关闭并过 D38 门；B/C 未开工，组件整体仍为**未完工**（§11 收官定义）。
测试计数：核心 **275**（M2 收官 215 → +60）、网关 **5**、pilot **33**（D37 后 28 → +5），合计 **313**，0 failures/errors/skips。

#### 交付清单

| 面 | 落盘 |
|---|---|
| core 新包 | `io.tianshu.context`（18 文件）｜`ContextSource`/`FixedTextSource` SPI 与夹具；`ContextSlot`（单一真值：槽-稳定级/账户/标记/位置）+ `SourceStability`/`InjectionPosition`；`ContextRequest`/`ContextContribution`/`SourceSnapshot`；`ContextAssembly`；`TokenEstimator`/`DefaultTokenEstimator`；`ContextBudget`（六字段+`ofWindow` 比例）+ `ContextAssembler`/`ContextAssemblySession` 并解析缺省预算；`runTurn`【A】站改为 `assemble(base, turn)`；截断重走 `requestWithMaxOutputTokens`；不重装配、不重复入账。账本：`EventRecorder.contextAssembled(ContextAssembly)`；`AgentRuntime.Builder.contextSources`；`PayloadKeys` 增 `SOURCES/TOTAL_TOKENS/NAME/KIND/STABILITY/TOKENS`；`messages/tools/totalTokens/sources[name,kind,stability,tokens]`，`LinkedHashMap` 固定键序，来源按槽位；`package-info`（身份声明）。 |
| runtime 接线 | `TaskContext` 第五字段 `ContextBudget budget`（4 参兼容构造 +5 参 `of`+`withBudget`）；`RuntimeOptions` 不动；`AgentRuntime.contextSources`/`tokenEstimator`；runLo… |
| pilot D38 样本 | `tianshu-selection` 根 `pom.xml` 加 module；子 `pom.xml` 空模块（无类无依赖，C 片锚点）；`MEMORY_ENTRIES`，相似度 `priority`；`RetentionPilot` 注册三来源；`RecallEntryNote`；`context/VendorProfileSource`/`TouchPolicySource`（PROJECT_PRIOR）、`RecallEntries`… |
| 测试 | core：`ContextBudgetTest` 6、`DefaultTokenEstimatorTest` 6、`ContextSourceContractTest`（abstract TCK 7、`FixedTextSourceContractTest` 执行）+ `TokenEstimatorContractTest`（abstract TCK 7，`DefaultTokenEstimatorContractTest` 执行）、`ContextAssemblerTest` 19、`AgentRuntimeContextTest` 3、`ContextAssembledContractTest` 4、`ContextDependencyArchTest` 3、`TaskContextTest` +3（合计 +60） |

#### 施工裁决 A1–A8（落盘口径）

| # | 裁决 | 落点 |
|---|---|---|
| A1 | 来源注册在 Builder；预算在 `TaskContext` | 重名/空名 build 期拒绝；`List.copyOf`；5 参 `of`；不设 4 参预算重载（避歧义） |
| A2 | 装配器吃 base `ModelRequest`，不重写 `toRequest()` | 工具投影白名单仍唯一在 `ConversationState`；`context` 包依赖仅 `java.*`+`io.tianshu.model`（ArchTest 执法），否则 CONFIG_INVALID |
| A3 | 预算缺省在 runLoop 解析 | `task.budget()` 为 null 时 `ofWindow(DEFAULT_WINDOW, options.maxOutputTokens())`；装配期校验 `outputReserveTokens >= request.maxOutputTokens()` |
| A4 | STATIC/SESSION 每 run 只解析一次 | `ContextAssemblySession` 缓存稳定段贡献；TURN 每轮重解（`AgentRuntimeContextTest` 计数断言） |
| A5 | 缓存边界只进元数据 | `ContextAssembly` 元数据；边界不进 `ModelRequest` 形状不动 |
| A6 | `sources`/`totalTokens` 先发，版本不动 | `SCHEMA_VERSION=2`；`requiredKeys` 仍 `{messages, tools}`（契约测试双向锁定） |
| A7 | 总输入超窗 fail-loud | `ContextBudgetExceededException` 六 Reason；失败在任何 `model/requested` 与 `context/assembled` 之前 |
| A8 | 裁剪审计 | `tokens=0`；来源数组列全；被裁空者 `tokens=0`，不新增 `droppedSources` |

#### 偏差与修复（施工实证）

| # | 现象 | 处置 |
|---|---|---|
| D-A1 | skills 账户校验与快照 token 口径不一致 | 账户需按**包装后**消息（含标记）计量，快照按裸内容；账户校验用包装后 token，快照保持裸内容；测试注明 — 避免“标记税”隐随 |
| D-A2 | 截断提帽重试可超窗 | 预算只约束首次装配，重试 `max_tokens=ceiling` 后窗口可超 `window-reserve`；如实登记残余，M3-B 与压缩/overflow 同题收口（A3 只保证首次） |
| D-A3 | `totalTokens` 未与模型 usage 对账 | pilot 剧本适配器不产 usage；§12 Q-C1 改为 M3-B 真网关对账；不在 M3-A 宣称 §13#3 关闭 |
| D-A4 | `MEMORY_GUIDE` 槽位已建但无默认来源/内容 | guide 文本归 M3-C（§6 机制面），M3-A 只锁槽位合同 |
| D-A5 | ArchTest 命名与计划不同 | 合并为 `ContextDependencyArchTest`；同一测试内三分支：依赖方向/身份声明/可执行面零业务名词（复用 `BUSINESS_NOUNS`） |
| D-A6 | `messages` 语义易漂移 | 冻结为**会话历史条数**（不含 system 与注入前缀/尾部），写进 §8.1 |

#### D38 门证据（pilot-retention）

真 `AgentRuntime` + 真账本，5 条集成断言：① 三来源名/tokens/totalTokens 入账且 `totalTokens` 等于实发请求估算；② 前缀含 `<project-instructions>`、尾部含 `<system-reminder type="relevant-memories">`；③ 小记忆账户下 recall `tokens=0`、请求无该标记、画像/政策仍在；④ 超小窗口抛 `ContextBudgetExceededException`，账本零 `model/requested`/`context/assembled`；⑤ 两个 taskId 解析出不同主体内容且无串扰。**边界**：pilot 装配，非挽留生产接入（JDK8/21）。

#### 未闭合（M3-B 输入）

- 压缩 `context/compacted`/`RETRY_COMPACTED`/overflow 闭环（§7、Q-R4）→ M3-B 已关闭，见下。
- `sources` 升必填与 `schemaVersion=3`（随 `tool/executed.args` 统一）→ M3-B 已关闭，见下。
- 缓存边界到网关的映射（A5 元数据 → provider 字段，Q-C3）→ M3-B 裁决 B8/B9，见下。
- 提帽重试超窗残余（D-A2）与估算-usage 对账（D-A3）→ M3-B 已关闭，见下。

### M3-B 施工账（压缩 + 缓存边界 + overflow 闭环，2026-11-04）

**状态**：M3-B 关闭（D41），pilot D38 样本过门；~~M3-C 未开工~~ — 组件整体仍为未完工/未验收 → **M3-C 已于 2026-11-04 关闭（D42），A+B+C 三片全关，组件转为已验收，见下**。

**测试实测**：core 330 / OpenAI 网关 6 / pilot-retention 40 = **376 条，0 失败**（`mvn -q test` 全反应堆，未用 `-pl`）；新增 11 个 core 测试类 +55 条，网关 +1，pilot `RetentionCompactionTest` +7。

#### 交付清单

| 面 | 交付物 |
|---|---|
| 压缩机制（core） | `io.tianshu.context.compaction`：`CompactionTrigger`/`CompactionStrategy`/`Summarizer` SPI 与默认实现 `TokenRatioTrigger`/`TurnCountTrigger`/`WholeTurnStrategy`/`ModelSummarizer`；`CompactionResult`/`CompactionBoundary`；`ConversationState.compact` 与 `historyView`/`messagesSince`；主动触发与 `RETRY_COMPACTED`；`CONTEXT_OVERFLOW` 恢复路径；`context/compacted` 账本（五必填 + `summaryUsage`）；`cacheBoundaryIndex`；`ModelRequest` 第五字段；网关映射；`schemaVersion=3`；`sources`/`tool/executed.args` 必填；`ContextCompactedContractTest`、`AgentRuntimeOverflowTest`、`ModelRequestCacheBoundaryTest`、`RetentionCompactionTest` |

> （注：部分内容由豆包 AI 生成）