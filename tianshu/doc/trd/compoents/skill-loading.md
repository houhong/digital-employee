# 组件 TRD: Skill 场景知识装载 (C3)

版本：0.4 (2026-11-05)
已交付：S1→S2a→S2b→S3 四片全关，施工记录见 §9.1
里程碑：M4 验收的 skill 半边关闭；知识完整管线运行时；MCP 半边已由 D54 关闭
上游：【总 TRD §1C / 组件索引第 6B 行】（../TRD.md）、扩展装配期（extension-lifecycle.md §4.2.2/4.2.3/Q10-E10、【上下文】context.md §3.1/§5、【工具管线】tool-pipeline.md §54、【扩展属性】extensibility.md §1/S3

证实来源：§8.6b.12 (CCodex 的 `SKILL.md` + frontmatter 常驻、正文按需两阶段；正文以 `<system-reminder>` 包裹的独立 user 消息交付；三态激活为 CC 证实)。D53（扩展注册/失效/审计）、D54（MCP 工具走同一管线与 Gate 的施工先例）、D55/D56（真网关验收方法）、真模型+真数据+pilot 装配+真账本，手动件非 CI。

阅读对象：评审者（§4 裁决清单、§6 账本、§8 验收）；实现者（§5/§9）；业务接入方（§2/§10）

本文档回答一个问题：**技能包（SKILL.md）如何从文件变成模型按需看见的场景知识，而不让格式知识污染 core，也不给模型开一条绕过 Gate 的路？**

`extension-lifecycle.md`（extension-lifecycle.md §4.2.3）已给出合同形状（发现/索引注入/正文注入/生命周期），但明确留待 C3 四项裁决四个未决：激活时机、正文落槽、动态来源接续、外部信任策略。本文不重复其来源证实，只做四件事：合同、机制设计（§5）、账本与安全（§6/§7）、验收与切片（§8/§9）。

一句话合同：框架拥有“发现接缝 + 索引槽位 + 预算/稳定级 + 加载工具的管线 + 一个通用的消息注入位与版本”；技能格式与正文归业务，是否加载归模型。技能不能带来任何新能力——正文是知识，动作仍必须过 Gate。

裁决状态 (v0.4，已交付)：D-C3-1=A、D-C3-2=A、D-C3-3=B'、D-C3-4=B、D-C3-5=B、D-C3-6=B、D-C3-7=A → 全部已确认（用户 2026-11-05 认可后可开工）。见 §9.1，M40 Skill 半边关闭；唯一保留：真网关 smoke 为手动件，不构成 CI 门禁。v0.3 修订摘要（评审已通过，保留决策依据）：
1. 正文交付改为 B'（工具触发 + user 消息交付 + core 通用注入位），回调书 8.6b.12；
2. 可见性实现两态（unconditional / conditional，dynamic 不做）；
3. frontmatter 改用 Jackson YAML + 严格 schema（语法放宽、结构不放宽）；
4. 账本新增通用 `context/injected`，schema v5（与 B' 成对，不混搭）；
5. 信任保持单一业务可信级；core 改动面收为 8 个文件的通用接缝；
6. 切片改为 S1 → S2a → S2b → S3，S2a 先用非技能测试工具验证注入位。

## #1. 门面（三段式）
### 我提供什么（C3 施工后）
`tianshu-selection` 中的默认装载器：`SkillCatalog`（发现+解析）、`SkillDescriptor`、`SkillIndexSource`（索引注入）、`SkillLoadTool`（正文按需加载）、`SkillExtensions`（装配/失败门面）；
- `SKILL.md` + frontmatter 的默认格式（CC/Codex 事实范式）；语法由 `jackson-dataformat-yaml` 解析，**schema 仍由装载器严格校验**（D-C3-5 B）；
- 可见性两态：unconditional（常驻索引）+ conditional（`paths` 命中宿主提供的活动路径才进索引）；正文统一按需（D-C3-3 B'）；
- 正文交付：模型调用 `skill_load(name)` → 工具消息只回一句“已加载”（满足 `tool_call` 配对）→ 正文作为独立 user 消息（`<system-reminder>` 包裹）由 core 通用注入位追加到历史（D-C3-3 B'）；
- 与 C1 注册表一致的技能生命周期：每技能一个工具 `ExtensionDescriptor(kind=SKILL)`，注册/失效走 `ExtensionRegistry`；
- 一个真实业务消费样本（预留 pilot 的残留话术技术栈）+ 真网关验收 smoke（手动，缺凭据 SKIP）；
- core 只新增一个通用注入位与一个通用事件（`ToolResult.Injection` → `context/injected`，schema v5）；core 不再硬编码 `SKILL.md` / frontmatter / `skill_load` 等技能词汇（D-C3-1 A 修订）。

### 我不做什么
- 不做 run 内热装载/热卸载（与 C1 同一纪律：变更只发生在 run 边界）；
- 不做 Plugin 打包/分发（宿主/工具链，不是运行时机制；8.6b.4）；
- 不做 marketplace 网络拉取、签名、信任链、无消费样本（D-C3-4 留待立项）；
- 不做“会话中动态补入”（conditional 做，dynamic 不做；见 D-C3-4）；
- 不做“文件一被触碰就自动激活”——没有路径信号，且会破坏 run 内冻结（Q-C3-1）；
- 不做内容审查/消毒（提示词注入被拦截“承诺”与 D10/D11/Q-E11 一致：只做来源标记、默认审批、审计）；
- 不做 YAML 的任意结构：语法交给 Jackson，schema 仍严格（未知键/嵌套/重复键/别名 fail-loud，见 D-C3-5）；
- 不做来源三分类/归属行/外部审批策略（v1 单一业务可信级，见 D-C3-7）；
- 不让技能声明工具（技能给知识；工具来自 MCP）。

一句话现状：今天 Skill 正文可以由业务自己写 `ContextSource` 注入，但没有“文件→发现→索引→按需正文”的装载器；`ExtensionKind.SKILL` 与 `ContextSlot.SKILLS` / `BudgetAccount.SKILLS` 只是预留词汇和槽位（extension-lifecycle §4.2.3 末尾、D53/D54 边界）。

## #2. 合同：分层分账
| 能力面 | 归属 | 依据 / 现状 |
|---|---|---|
| `ContextSlot.SKILLS` | SESSION 稳定级/前缀/`<system-reminder type="skills">` | /SKILLS 账户/降级与 `SKILLS_OVERFLOW_AFTER_TRIM` fail-loud（core 已有，等改动） |
| `ContextSlot` 已定义：`ContextAssemblySession.planSkills` | 已实现降级与 fail-loud |  |
| `Tool` SPI、六段管线、`SchemaValidator`、分组调度、Gate、`ToolSemantics` | core（已有，等改动） | `skill_load` 只是又一个 `Tool`，走同一管线 |
| `ExtensionRegistry` / `Invalidate` | extension/* | Runtime run 起点报账（core 已有，等改动） |
| 通用消息注入位：`ToolResult.Injection` → `PipelineOutcome.Executed` → `RoundEntry.Executed` → `ConversationState` 追加 USER 消息：`context/injected` 事件（schema v5） | core（新增，见 D-C3-3 B' 的必要链接） | 不含任何技能词汇；任何工具可用 |
| 技能格式解析（`SKILL.md` / frontmatter）、目录扫描、索引渲染、`paths` 过滤、加载工具、装配门面 | selection（新增） | extension-lifecycle §4.2.3 “默认发现/格式适配器 selection” |
| 技能文件内容、目录位置、安装与否、活动路径集、业务信任判断 | 业务（pilot/宿主） | 内容自由（extensibility §1） |
| 是否调用 | 模型 | 框架不做语义匹配（见 D-C3-2） |
| 版本本不变式、Gate 执行语义 | 框架独占 | 不可越（extensibility §1） |

单一身份律：技能不是第四种执行机制——它是上下文内容 + 一个只读工具 + 一次通用注入。注入位是通用的 `Injection`，不属于技能，任何工具都可携带；技能只是第一个消费者。若施工中发现注入位需要认识技能，说明裁决错了，回到 §4 重审。

core 改动面（可机械检查）：仅限 §5.5 列出的 8 个主代码文件；`git diff --name-only -- tianshu-core/src/main` 必须是这 8 个文件的子集。且 core 中不得出现 `SKILL.md` / frontmatter / `skill_load` 等技能词汇。

## #3. 概念系统（先定义后使用）
- **技能（Skill）**：一个目录 `<root>/<slug>/SKILL.md`；`SKILL.md` = frontmatter + 正文。
- **frontmatter**：文件首行 `---` 与下一个 `---` 之间的键值块。v1 字段：
    - `name`（必填，`[a-z0-9]-[a-z0-9-]*`，全局唯一）；
    - `description`（必填，一句话，模型据此判断相关性）；
    - `whenToUse`（可选，补充触发场景）；
    - `version`（可选，标量，按文本处理）；
    - `maxBodyTokens`（可选，默认 2000，正整数）；
    - `paths`（可选，字符串列表；缺省/空列表 = 无条件可见）。
    - 未知键、嵌套映射、重复键、别名 → fail-loud（schema 严格，防“写了但被静默忽略”）。
- **正文（body）**：frontmatter 之后的全部内容。发现阶段不读正文。
- **索引（index）**：把所有**可见**技能的元数据渲染成一段文本，落 `ContextSlot.SKILLS`；每 run 由 SESSION 稳定级解析一次，run 内不变。
- **invocations（调用）**：模型调用 `skill_load(name)` 这个动作；框架不猜测“这句话该用哪个技能”。
- **交付（delivery）**：一次 invocation 产生两条历史消息——tool 消息（短回执，满足 `tool_call` 配对）+ 独立 user 消息（正文，`<system-reminder type="skills">` 包裹）。两者分工见 D-C3-3。
- **活动路径集（activePaths）**：宿主在 run 边界提供的、当前任务涉及的工作区相对路径集合（POSIX 风格字符串）。框架只做简单 glob 匹配，不解释路径语义。
- **可见性**
    - `unconditional`（无 `paths`）：已注册即进索引；
    - `conditional`（有 `paths`）：仅当 `activePaths` 中任一字符串命中任一 glob 时进索引；
    - `inactive`：已注册但当前不可见 → 不在索引；`skill_load` 拒绝加载并给出可见技能列表。
- **失效（invalidation）**：业务调用 `SkillExtensions.unregister(name)` → 注册表描述待下一次 run 起点记 `extension/invalidated`；索引不再包含它；run 内不变。

## #4. 关键裁决（全部已确认；标 A/B/B' 为最终选择）
### D-C3-1 归属：装载器放哪里（已裁决：A）
| 选项 | 内容 | 代价 / 风险 |
|---|---|---|
| A（采纳） | 装载器全部落 `tianshu-selection`；core 仅新增 D-C3-3 B' 所需的通用注入位与 `context/injected`；core 有 8 个文件的机械改动；selection 包局部测试登记已包含 | extension-lifecycle §4.2.3 已定“core 只认 `ContextSource`/槽位，不认文件格式”；C3 仍是该合同的兑现。v0.1 的“core 改动”在 D-C3-3 选 B' 后不再成立，但收敛为“core 只多一个通用接缝，不认识技能”——这一比为了零改动把正文塞进 tool 消息更符合框架的长期形状。验收改用文件名白名单机械检查，防止“通用接缝”被悄悄扩成技能专用钩子。 |
| B | core 新增 `SkillSource` SPI 与加载器；违反“core 不认格式”；格式迭代要动 core，触发全回归 |  |

### D-C3-2 正文怎么被“调用”（已裁决：A）
| 选项 | 模型动作 | 审计 | token 成本 | 风险 |
|---|---|---|---|---|
| A（采纳） | 索引常驻；模型调 `skill_load(name)` → `tool/executed.args.name` 逐次留痕；走完整管线 + schema 校验 + L0.5 只读路径；工具列表 +1；索引 0(n) | 模型可能不调用（不保证） |  |  |
| B | 每技能一个工具 `skill_<name>` / `tool/executed.extension`；天然逐技能 | 工具列表 O(n)，与索引描述重复；技能多时 `TOOL_LIST_OVERFLOW`；工具描述与索引双份 token |  |  |
| C | 框架语义匹配自动注入正文；无模型动作、无工具事件 | 索引 O(n)，无额外工具；框架替模型做语义判断 → 退化成语义网关；§4.2.3 的该区警示；不可审计“为什么加载了它” |  |  |

采纳 A：工具列表保持 O(1)；索引承担“知道有哪些”，工具承担“取正文”；每次加载都是事实事实 `tool/executed.args.name`，而不是不可见的装配副作用。B 的代价（双份描述）在技能数量增长时不可接受；C 把非确定性塞回框架，方向相反。

本裁决只定触发（模型调用工具）。交付形态仍是 D-C3-3，单独裁决。

### D-C3-3 正文注入形态（已裁决：B'）
| 选项 | 内容 | 与既有文档 |
|---|---|---|
| A | 正文作为 `skill_load` 的工具结果（tool/source）进入历史；偏离 extension-lifecycle §4.2.3 与书 8.6b.12 |  |
| B | 正文作为 `<system-reminder>` 包裹的独立 user 消息，由 core 在工具调用后自动注入；无模型触发的工具；与 §4.2.3 原设一致，但需要 core 认识“技能调用”或新增轮次槽 |  |
| B'（采纳） | 触发与交付分离：模型调用 `skill_load(name)`（D-C3-2 A）→ 工具结果只回一句短回执（满足 `tool_call` 配对）→ 正文由 core 的通用注入位作为独立 user 消息追加（`<system-reminder type="skills"/>` 包裹）；与 §4.2.3 的交付形态一致；核心新增的是通用接缝，不是技能钩子 |  |

采纳 B'，五条理由：
1. 与指南一致，且是生产事实。书 8.6b.12 的实证：正文是独立 user 消息、`<system-reminder>` 包裹，不进 SystemPrompt（`wrapInSystemReminder` / `wrapMessagesInSystemReminder` 同构）；`messages.ts:3467/3472`；索引同样以 user 消息注入（`skill_listing`，`attachments.ts:535`）。A 只满足了“按需、不进 SystemPrompt”，却把正文做成 tool 角色数据。
2. 语义权力一致。core 正文需要“指令”域；tool 消息在模型侧是“工具返回的数据”，容易被当成得分对象而非要遵循的场景知识；保留 user 消息，同时不污染 SystemPrompt（缓存友好）。
3. 两阶段因果。框架已经把请求组装成 `MessageRole.USER` + `<system-reminder type="skills">` + `ContextAssemblySession` 的稳定前缀，然后才跑 tool 消息。同一功能的两个阶段用两种角色：可审计且不破坏事件记录。
4. 可审计且事件不混淆。A 下正文靠 `tool/executed.render` 留痕 → 语义上“工具结果”与“注入的上下文”混为一谈，且 `render` 还会被塑形/超限改写。B' 下 tool 消息只是回执，正文由专门的 `context/injected` 事件记录（`content` / `tokens`），不与 tool 回执混同。
5. 配对协议不被破坏。工具结果仍是一条 tool 消息，保证 `assistant(tool_calls)` → `tool` 的配对完整；正文 user 消息追加在全部 tool 消息之后，不插在工具响应中间。兼容要求 tool 响应连续的协议。

代价与边界：
- core 需要新增注入位（§5.5）：`ToolResult.Injection` → `PipelineOutcome.Executed` → `RoundEntry.Executed` → `finalizeRound` 追加结果映射 → 发 `context/injected`；`ConversationState.toolResults` 在全部 tool 消息之后追加 USER 消息。
- 版本开 schema v5（D-C3-6）；4 处硬编码 v4 的断言（3 个测试类）与 `ledger.md` 同批更新。
- 正文不参与工具结果的轮合塑形（超限由技能工具自己按 `maxBodyTokens` 拒绝；崩溃路径不注入——模型从未看见）。
- 注入的 user 消息不是稳定的轮起点（`HistoryView` 轮起点 = ASSISTANT 下标）；它可以作为某一轮的内容被压缩/摘要；Q-C3-2 记录摘要可能丢步骤。
- 不选 A：正文在 tool 角色里，摘要、两阶段角色不一致、账本语义浑浊。
- 不选 B：需要 core 认识“技能”或引入轮次槽；且没有模型显式触发，无法回答“为什么加载了它”。

### D-C3-4 可见性两态（已裁决：B）
| 选项 | 内容 | 代价 |
|---|---|---|
| A | 只实现 unconditional：已注册技能全部进入索引；正文按需 |  |
| B（采纳） | 增加 `paths` 条件激活：宿主在 run 边界提供活动路径集，命中才进索引；正文按需 |  |
| C | 动态会话补入：业务自定义 `ContextSource` 自行决定（不属装载器 v1） |  |

采纳 B，但把“条件激活”限定在可判定的边界上：
- 信号来自宿主，不来自框架猜测；`ContextRequest` 当前只有 agent/session/task/instruction/turn，没有路径信号；C3 不扩 core 的请求形状，而是 `SkillExtensions.install(..., Supplier<Collection<String>> activePaths)`；宿主知道这次任务涉及哪些文件；路径只做字符 glob 匹配。
- 只在 run 边界生效：`SkillIndexSource` 是 SESSION 稳定级，每 run 解析一次；`activePaths` 的变更必须在 run 之间。run 内变化不保证被索引看见（与 C1 的注册/失效同一纪律）。
- 不做“文件事件通知”：没有文件事件通道；中途激活会破坏 SESSION 稳定级与缓存，代价远大于收益（Q-C3-1）。
- 匹配语义：工作区相对 POSIX 路径、`glob`（`*`、`?`、`**`，大小写敏感）；`paths` 为空/缺省 = 无条件；`activePaths` 为空 = conditional 全部不可见。路径字符串的基准由宿主定义（框架不做目录遍历）。
- 加载也受可见性：`skill_load` 对 inactive 技能返回 `failed`，并列出当前可见技能——不给出“绕过索引直接按名加载”的后门。
- 账本可隐性可见性明细（哪个技能因哪条路径激活）不单独事件；`context/assembled.sources` 维持“来源聚合”，与所有来源槽口径一致（Q-C3-7）。
- 代价：宿主必须提供 `activePaths`；否则 conditional 技能永远不可见；这是显式的接线责任，不是隐式魔法。测试覆盖“同一 run 内路径集固定、下一 run 变化 → 索引变化”。

### D-C3-5 frontmatter 解析（已裁决：B）
| 选项 | 内容 | 代价 |
|---|---|---|
| A | 手写严格子集解析器 `{key: value}`、`key: [a, b]`；布尔/整数；不支持嵌套映射、多行块标量、锚点别名；遇到复杂 YAML 会 fail-loud；能力边界清晰可测 |  |
| B（采纳） | 引入 `jackson-dataformat-yaml` 解析为 `JsonNode`；schema 仍由装载器严格校验；新增第三方依赖；解析错误映射成技能错误 |  |

采纳 B，实现约束如下（防止“引入 YAML 引擎”变成“引入任意结构”）：
- 依赖：父 `dependencyManagement` 增加 `jackson-dataformat-yaml:2.17.2`（与现有 `jackson.version` 同源），显式 pin `snakeyaml:2.2`；只有 `tianshu-selection` 声明使用，core 三方单不变；`CoreDependencyArchTest` 只归 core 的 `src/main/java`。
- 严格解析：`YAMLFactory.builder().loaderOptions().setAllowDuplicateKeys(false)`、`setMaxAliasesForCollections(0)`（禁别名/锚点）、`setCodePointLimit(64 * 1024)`；`setTestingDefault(4)`；并启用 `StreamReadFeature.STRICT_DUPLICATE_DETECTION`。
- 反序列化：`JsonNode`（树模型），不开默认类型绑定，不做多态绑定 → YAML 不能实例化任意类。
- 手工 schema 校验：只允许 `name` / `description` / `whenToUse` / `version` / `maxBodyTokens` / `paths`；`name` 正则；`paths` 每项为字符串且可 glob；`maxBodyTokens` 正整数；未识别键、嵌套、null 值一律 fail-loud；`version` 接受标量并按文本读取（`1.0` 不变成 `1`）。
- 错误报文：`skill-loading: 文件路径:<x> 行:<y> 原因:<z>`；YAML 语法错误与 schema 错误同一出口；装配期 fail-loud（不静默跳过）。
- 测试：重复键、别名、超嵌套、超码点、非文本 `name`、`paths` 非法、未知键、合法块标量各一条；错误信息含行号。

不选手写 A 的原因：v1 只有 6 个字段，但业务无法预期哪些 YAML 写法被支持；“半支持”的拒绝行为比明确依赖更难诊断。B 的生态成本是一次性依赖，且已被 Jackson 统一管理。

### D-C3-6 版本（已裁决：B，且与 D-C3-3 成对）
| 选项 | 内容 | 与既有文档 |
|---|---|---|
| A | schema 变更：每技能注册为零工具 `ExtensionDescriptor(id=skill, name, kind=SKILL, name, version)`；正文加载记 `tool/executed.args.name`；索引与装配记 `context/assembled.sources[]` |  |
| B（采纳） | 新增通用 `context/injected` 事件（schema v5）；`tool`、`source`、`content`、`tokens`；不新增 `skill/loaded`、不新增 `extension/registered.skillNames` |  |

采纳 B，理由与边界：
1. D-C3-3 B' 正文不再在 `tool/executed.render` 里；tool 消息只是回执。若不加事件，账本就回答不了“模型实际被送入了什么”（重放/评估/审计都缺关键事实）。A 的“零 schema”只在 D-C3-3 A 下成立。
2. 事件必须是通用的 `context/injected`，不是 `skill/loaded`。注入位属于通用能力；事件名若带技能词汇，等于把技能概念掺进账本目录、重放“core 格式”的根基。`source` 用 `skill:<name>` 提供来源溯源；未来其他工具注入时各用各自来源。
3. 不新增 `extension/registered.skillNames`：安装事实已由每条 `extension/registered` 回答；再加聚合字段就是第二真相源。
4. `payloadKeys`（required 四槽）：
    - `tool`：触发发送的工具名（如 `skill_load`）；
    - `source`：注入来源（如 `skill-retention-playbook`）；
    - `content`：实际追加的消息原文（包含标记；重放可逐字）；
    - `tokens`：该消息的 `TokenEstimator` 估算值（由 Runtime 同口径）；`context/assembled.totalTokens` 同口径；不承诺等于供应商计费值（Q-C10 同纪律）。
5. 新增时序：同一轮 `tool/executed` 之后、`turn/ended` 之前；按模型程序顺序。崩溃路径不注入、不发事件（模型从未看见）。失败/无注入的调用不发。
6. schema v5 的联动：`Ledger.SCHEMA_VERSION=5`；`DomainEvent.CONTEXT_INJECTED`；`EventRecorder.contextInjected(source, content, tokens)`；`LedgerCatalogConsistencyTest`、`ContextAssembledContractTest` 更新；19 个常量 + 20 个常量与 §3.3 同步（v5 说明）；4 处硬编码 v4 的断言（3 个测试类）；`ContextOutputContractTest:97`；`ContextAssembledContractTest:32/65`；`ExtensionLifecycleLedgerTest:146`。v4 账本可读：v4 读无法反序列化新事件类型（只写不读旧版的既有承诺）。
7. 可见性明细不入账：哪个 conditional 技能因哪条路径激活，不单独事件；`context/assembled.sources` 仍是聚合口径（Q-C3-7）。若未来所有来源都需要明细，统一扩 `sources` 的结构，不为技能单独扩字段。
8. 变更纪律：若 D-C3-3 回到 A，则恢复零 schema（正文已在 `tool/executed.render`）；B' + 零 schema 会造成“正文不可审计”。

### D-C3-7 信任与来源（已裁决：A）
| 选项 | 内容 |
|---|---|
| A（采纳） | v1 单一可信级：本机配置目录里的技能 = 操作者安装的；业务内容 ***；正文不加不可信归属行；动作仍过 Gate |
| B | 预埋来源三分（business/local/external）+ 外部技能归属行 + 审批策略 |

采纳 A：v1 没有网络拉取；“外部技能”只是操作者手工放进目录的文件，与项目指令同级；为不存在的消费场景预埋安全语义，会制造“看起来做了防护”的假象（“规范必须配门禁”的同款教训——没有执法体的标签只是装饰）。来源可追溯已经由两处事实提供：安装看 `extension/registered`，注入看 `context/injected.source=skill:<name>`。若未来接入远程市场，再按 D10/D11 模式补“真实来源标记 + 审批/白名单”，而不是只加一行标签（D-C3-4）。

诚实边界：框架不承诺拦截正文里的恶意引导；它能保证的是“正文不能绕过 Gate 直接执行动作”。

## #5. 机制设计（按已确认裁决）
### 5.1 发现（`SkillCatalog`, selection）
- 输入：一个根目录（业务给）+ 可选 `TokenEstimator`（用于 `maxBodyTokens` 检查，默认 `DefaultTokenEstimator`；建议与 Runtime 同一个实例）。
- 扫描：递归寻找 `*/SKILL.md`；不递归归约（确定性优先）。
- 每文件：Jackson 严格解析 frontmatter → schema 校验（必填/未知键/name slug/重复 name/重复 `id`/`paths` glob 可编译）→ 产出 `SkillDescriptor(name, description, whenToUse, version, maxBodyTokens, paths)`。
- 任何一项失败 → 装配阶段 fail-loud（带文件路径与行号）；不静默跳过；不提供 `ignoreMalformed`（Q-C3-5）。
- 发现阶段不读正文（两阶段）：避免大文件 IO 与“发现即加载”的缓存污染。

### 5.2 索引注入（`SkillIndexSource`, selection）
- `implements ContextSource`，`slot()=ContextSlot.SKILLS`，`name()="skills"`。
- 每次解析读 `ExtensionRegistry.active()`，过滤 `kind=SKILL`，再按可见性过滤：
    - `unconditional`：恒可见；
    - `conditional`：仅当 `activePaths.get()` 中任一字符串命中 `paths` 任一 glob；
    - `activePaths` 缺省 `List.of()` → conditional 全部不可见。
- 可见技能按排序（发现顺序）渲染；`whenToUse` 缺省则省略第二行。
- 只交换内容：`<system-reminder type="skills">` 包裹、账户计费、降级、fail-loud 全部由已有装配器负责（D40）。
- 预算：索引引起 `SKILLS` 账户 → 先 `contributeDegraded`（只留 `name: description` 单行）；仍超则 `SKILLS_OVERFLOW_AFTER_TRIM` fail-loud，不静默丢技能。
- `activePaths` 每 run 只取一次（SESSION 稳定级）；run 内变化不保证被看见（宿主责任，D3 同级别纪律）。索引与 `skill_load` 共用同一供应商；宿主若在 run 内改动它，索引与按名加载可能不一致。

### 5.3 正文加载（`SkillLoadTool`, selection）
- 工具名 `skill_load`；参数 record `SkillLoadArgs(String name)`（schema 由框架派生）。
- 语义：`ToolSemantics.readOnlyBundle()`（只读、并发安全、可中断）→ `LadderGate` L0.5 只读捷径，不触发人工审批。
- 执行：
    1. 查注册表确认 `skill:<name>` 仍活跃（失效即拒绝）；
    2. 查可见性：`inactive` 的 conditional 技能 → `failed`，列出当前可见技能；
    3. 读正文（`Files.readString`，限定在发现根内；`toRealPath()` 后仍须在根内，拒绝符号链接逃逸；文件 > 1 MiB → `failed`）；
    4. 用 `TokenEstimator.estimateBody()` 检查 `maxBodyTokens`（超限 → `failed`，不截断）；
    5. 正文禁止包含闭合标记 `</system-reminder>`（会破坏 message 结构）→ `failed`；
    6. 成功：返回 `ToolResult.ok(render, value, Injection)`：
        - `render` = `已加载技能 {name} (v{version})`；正文随后注入；
        - `value` = `Map.of("name", name, "version", version)`；
        - `Injection.source` = `"skill:<name>"`；
        - `Injection.content` = `<system-reminder type="skills">\n<body>\n</system-reminder>`（正文逐字原样；来源由 tool 回执与 `context/injected.source` 标识，不另加归属行）。
- 失败文案遵循管线纪律：事实+出路（“技能不存在：x；可用技能：a, b, c”）。
- 正文不做任何修改：“正文原样”是合同。同一轮多次加载时，按模型程序追加；正文顺序与 tool 回执顺序一致；不在正文里加归属头（来源由回执与版本承担）。

### 5.4 生命周期与装配门面（`SkillExtensions`, selection）
```java
SkillCatalog catalog = SkillCatalog.scan(Path.of("pilot-skills")); // fail-loud
SkillExtensions skills = SkillExtensions.install(
    toolkit, registry, catalog,
    () -> taskContext.activePaths(), // 宿主提供；run 边界更新
    tokenEstimator); // 与 Runtime 同口径（可选，默认字符估算）

AgentRuntime.Builder b = AgentRuntime.builder()
    .toolkit(toolkit)
    .extensions(registry) // C1: run 起点报账
    .contextSources(List.of(skills.indexSource()));
```
- 缺省重载 `install(toolkit, registry, catalog)` 等价于 `activePaths = () -> List.of()`（conditional 全不可见）且 `tokenEstimator = new DefaultTokenEstimator()`。
- `install`：全部解析/查重通过后，逐技能 `registry.register(desc, List.of())`（零工具），再把 `skill_load` 注册进 `Toolkit`（框架工具，不带扩展来源）；中途意外失败 → 对本批已注册技能做 `unregister(name, reason)`；`registry.invalidate("skill:"+name, reason)`；下一次 run：`task/started` 后记 `extension/invalidated`；索引在下一 run 重新解析时消失；`skill_load` 对已失效技能返回 `failed`。
- run 内冻结：注册/失效/`activePaths` 变更只允许在 run 之间；不做 run 内守卫，调用时机是宿主责任（D3）。

### 5.5 core 通用注入位（D-C3-3 B' 的唯一 core 改动面）
文件清单（`src/main/java`，8 个）：
1. `Tool.java` / `ToolResult.java`：`ToolResult` 增加 `Injection injection` 组件；`ok/failed` 传 `null`；新增 `okWithInjection(render, value, injection)`；新增嵌套 `record Injection(String source, String content)`（非空白校验；外部类型 `ToolResult.Injection`，文中简写 `ToolResult.Injection`）。
2. `tool/pipeline/ExecutionPipeline.java`：`PipelineOutcome.Executed` 增加 `Injection injection`；执行后从 `ToolResult` 取出，塑形前捕获。
3. `runtime/AgentRuntime.java`：`RoundEntry.Executed` 增加 `Injection injection`；`finalizeRound` 写回 `injection`；随后逐发 `context/injected`；崩溃冲刷则不注入。
4. `runtime/tokens.java`：用 `tokenEstimator.estimate(content)`；
5. `runtime/ConversationState.java`：`toolResults` 两段式：先全部 TOOL，再全部注入 USER；更新两个追加“文档与相关不变说明”。
6. `runtime/EventRecorder.java`：新增 `contextInjected(id, source, content, tokens)`；
7. `ledger/DomainEvent.java`：新增 `CONTEXT_INJECTED("context/injected")`；
8. `ledger/PayloadKeys.java`：新增 `SOURCE`、`CONTENT`、`TOKENS`（通用，不带技能词）；`Ledger.java`：`SCHEMA_VERSION = 5`。

不变量：
- 注入只在成功且内容非空时发生；`failed` 无注入；崩溃（`FatalCrash`）只冲刷 `tool/executed`，不注入、不发 `context/injected`（模型从未看见）。
- 注入内容不参与 `shapeRound` 的预算剪裁；技能工具自己按 `maxBodyTokens` 拒绝。通用接缝不替工具做内容裁剪。
- 注入的 USER 消息不是稳定轮起点（`HistoryView` 轮起点 = ASSISTANT 下标）；它可以作为一轮的内容被压缩/摘要。
- core 不消耗 `ContextSlot`、预算账户；它进入历史，下一轮 `context/assembled.totalTokens` 自然计入。
- core 不解析标记，不认识技能；`source` 只用于账本溯源。
- `context/injected` 与 `tool/executed` 成对但不是同一事件：前者记“模型被注入了什么”，后者记“工具执行了什么”。

为什么不做二次消费 / 不改 `SystemPrompt`：core 两次理解“技能调用”的语义；`SystemPrompt` 会破坏前缀缓存并让正文获得过高的稳定级。通用注入位是两者之间最小的形状（与 §8.6b 的 `wrapMessagesInSystemReminder(UserMessage)` 同构）。

测试圈（S2a）：`ToolResult` 构造校验、`ExecutionPipeline` 透传、`AgentRuntime` 事件/追加消息顺序、崩溃不注入、`ConversationState` 先 tool 后 user、schema v5 联动、`HistoryView`/压缩不把注入 USER 当轮起点。

### 5.6 失败策略
| 场景 | 行为 | 可见事实 |
|---|---|---|
| frontmatter 缺 `name` / `description`、未知键、嵌套、重复键、别名、`name` 非法、`paths` 非法 | 装配期 fail-loud（带路径+行号） | 无 run（装配失败） |
| 两个目录同名技能 | 装配期 fail-loud | 无 run |
| `activePaths` 供给异常 | 装配期 fail-loud（不静默当空集——否则 conditional 技能无故消失） | 无 run（装配失败） |
| 索引超预算 | 先降级，仍超 → `SKILLS_OVERFLOW_AFTER_TRIM`；`context/assembled` 不发出（A7） |  |
| 模型调用不存在的技能 | `failed("可用技能: ...")` 回显；`tool/executed(ok=false)` |  |
| 模型调用 inactive 的 conditional 技能 | `failed("技能当前不可见; 可见技能: ...")`；`tool/executed(ok=false)` |  |
| 正文超 `maxBodyTokens` / 文件超 1 MiB | `failed("正文超限")`；不截断；`tool/executed(ok=false)` |  |
| 正文含 `</system-reminder>` | `failed("正文含闭合标记")`；`tool/executed(ok=false)` |  |
| 正文被拒绝（文件被删/符号链接逃逸） | `failed("技能已失效")`；不抛异常进管线；`tool/executed(ok=false)` |  |
| 按配已失效 | `failed("技能已失效: ...")` + `extension/invalidated` + `tool/executed(ok=false)` |  |
| 工具崩溃 | Turn 终止；不注入；`tool/executed`（已执行事实）+ `task/aborted` |  |

## #6. 账本合同（schema v5，D-C3-6 B）
要回答的事实、事件、键：
- 装了哪些技能：版本、`extension/registered`；`extension:skill:<name>`、`kind:skill`、`name`（`id` 时）、`version`（非空时）；`toolNames` 非空时才出现（零工具技能省略该键）。
- 卸了哪些、为什么：`extension/invalidated`；`extension:skill:<name>`、`reason`；`toolNames` 非空时才出现。
- 模型调用了什么：`tool/executed`；`tool-skill_load`、`args.name`、`ok=true`、`render` 回执。
- 模型实际被注入了什么：`context/injected`（新）；`tool:skill_load`、`source:skill:<name>`、`content=完整 user 消息`、`tokens`。
- 索引引进没进、占多少预算：`context/assembled`（新）；`sources[]` 含 `name="skills"`、`kind`、`source`、`stability`、`tokens`。

版本升级：到 5；本事件目录 19–20 枚枚举常量（v4 已含 D53 的 `extension/registered` / `invalidated`）；C3 只加 `context/injected`。同批更新：`PayloadKeys.SOURCE/CONTENT/TOKENS`；`Ledger` 四键说明；与 §3.3 版本说明（v5）同步。
- `LedgerCatalogConsistencyTest`（枚举 ↔ 文档双向相等）；
- 4 处强绑 schema v4 的断言（3 个测试类）；
- 不新增 `skill/loaded`；`extension/registered.skillNames`；`context/assembled.skillDetails`——避免第二真相源。
- 可见性明细不单独事件；`sources` 维持聚合口径；conditional 的激活原因不进账本。
- 内容边界：`content` 是注入的完整消息（受 `maxBodyTokens` 约束），与 `tool/executed.render` 的全量口径一致；`tokens` 是估算值、不是供应商计费值（Q-C10 同纪律）。
- 重放：`context/injected` 足以逐字重建注入消息；`tool/executed` 足以重建工具回执；二者成对，不互相填充。

## #7. 安全与信任边界（与全局姿态一致）
1. **技能正文是业务内容**（extensibility §1 行）：文字由业务内容决定；槽位/稳定级/预算/标记/生效时机由框架决定。
2. **正文不能执行动作**：`skill_load` 只返回文本 + 注入文本；正文里的任何“去删除/去发消息”都要变成模型工具调用，仍过 Gate。
3. **不承诺拦截恶意引导，也不宣称防提示词注入**（D10/D11/Q-E11 一致）：本地技能与项目指令同级信任。
4. **标记注入**：索引：frontmatter 的 `description` / `whenToUse` 进槽前，已有装配器拒绝闭合标记 `ContextSlot` 防注入检查；正文：技能工具显式校验 `</system-reminder>`，并构造固定包裹；core 注入位不解析内容，只追加。
5. **路径安全**：正文读取必须 `toRealPath()` 后仍在发现根内；符号链接逃逸被拒绝（fail-closed）；`paths` 只用于可见性，不用于授权。
6. **预算即防溢**：索引槽账户降级/fail-loud；正文 `maxBodyTokens` / 1 MiB 拒绝——防止一本书塞满上下文把任务挤垮。
7. **来源可追溯**：安装看 `extension/registered`；注入看 `context/injected.source=skill:<name>`；没有来源三分/归属行，不制造“已防护”的假象（D-C3-7 A）。

## #8. 验收与测试合同（M40 Skill 半边）
验收口径（沿用 D55/D56 用户校准）：真模型 + 真数据 + pilot 装配 + 真账本；不承诺“生产级技能市场”。

| 验收项 | 证据 | 类型 |
|---|---|---|
| 发现与格式 | `SkillMdAdapterTest`：合法文件解析六字段；缺必填/未知键/嵌套/重复键/别名/ `name` 非法/ `paths` / 非文本 `name` 各自 fail-loud（带行号）；单测 + 红门 |  |
| 索引可见性 | `SkillIndexSourceTest` + 真 `AgentRuntime`：`unconditional` 进索引；`conditional` 在 `activePaths` 命中时进、未命中时不进；同一 run 内固定、下一 run 变化；超账户先降级 |  |
| 正文过程链 | `SkillLoadE2ETest`：scripted 模型调用 `skill_load` → 过六阶段管线 → `gate/decided` → `tool/executed(args.name)`、`render` 回执；历史中出现 role=USER 的 `<system-reminder type="skills">` 正文；下一轮模型可见索引与正文 | 集成 |
| 生命周期 | `SkillLifecycleTest`：`unregister` 后下一 run 索引消失 + `extension/invalidated`；未注册/inactive/超限/闭合标记/逃逸五条失败回路 | 集成 |
| 完整跨过 Gate | 工具只读 L0.5，`gate/decided` 有记录；成功路径发给 `tool/validated`；被拒路径仍发 `tool/validated(ok=false)`（现有“成功不发 `tool/validated`”口径不变） | 集成 |
| 账本不变 | `SkillLedgerConsistencyTest`：`context/injected` 被此类校验；`tool/source/content/tokens` 时序正确；双向一致；schema v5；崩溃不注入 | 集成 |
| 真网关样本（D38） | 真 pilot 加载 `pilot-skills/retention-playbook/SKILL.md`，真实 `AgentRuntime` 测整条 | 集成 |
| core 改动面 | `git diff --name-only`，铁坑：`SkillLoadTool` → `skill_load` 收到 user 注入、索引引用正文等；连跑 3 次全绿、管间隙隔离；手动 smoke |  |
| 压缩交互 | 注入正文在轮级后压缩还原：不崩溃、摘要可重建任务（不承诺保留全部步骤，Q-C3-2）；`HistoryView` 不把注入 USER 当轮起点 | 集成 |

红门清单（施工时逐条注入红→还原→绿）：
- 去掉 frontmatter 必填/未知键校验 → 格式测试红；
- 索引装配期快照而不注册表 → 失败测试红；
- 索引忽略 `activePaths` → conditional 可见性测试红；
- `skill_load` 不查可见性 → inactive 仍可加载 → 可见性测试红；
- `skill_load` 不查注册表 → 失效后仍可加载 → 生命周期测试红；
- 去掉路径越界检查 → 逃逸测试红；
- 正文超限改为截断而非失败 → 超限测试红；
- 正文改为截断而非失败；
- 注入走 tool 消息（回避 A）→ 交付角色测试红；
- `finalizeRound` 先注入后 tool（或插在 tool 之间）→ 消息顺序测试红；
- 崩溃路径也注入 → 不发 `context/injected` → 账本测试红。

门禁：全反应堆 `mvn clean test`（禁 `-pl`，JDK21 显式 `JAVA_HOME`）；51 时点基线：##691 全绿（core 379 / selection 106 / gateway 8 / mcp 58 / retention 75 / insdev 65）；分片记录实际增量；最终基线以 59.1 53 与 D65 为准：786 全绿（core 419 / selection 149 / gateway 14 / mcp 58 / retention 79 / insdev 67）。手动 smoke 非 CI 门禁。

## #9. 施工切片（不得换序）
| 切片 | 内容 | 关闭判据 | 依赖 |
|---|---|---|---|
| S1 | 发现 + 索引 + `paths`：`SkillCatalog` / `SkillDescriptor` / Jackson 适配器 / `SkillIndexSource` / `paths` 可见性；selection 包登记；单测 + 红门 | ① | core 零 diff；无 |
| S2a | core 注入位：`ToolResult.Injection` → `PipelineOutcome.Executed` → `RoundEntry.Executed` → `ConversationState` → `context/injected`；schema v5；用测试工具（非技能）验证消息顺序/事件；验收 6 的 core 半边；core 全绿；core 白名单 8 文件 | 无（可与 S1 并行） | 无 |
| S2b | 加载工具与真实样本：`SkillLoadTool` + `SkillExtensions.install` + e2e（scripted）；正文 user 交付 | 验收 ③⑤ | core 变更堆 + S2a |
| S3 | 生命周期、审计、真网关 smoke：`unregister` / 失效接线、pilot 技能与集成测试、真网关 smoke、压缩交互、全部验收 ④⑦⑨⑩；M40 Skill 半边证据完整 |  | S2b |

四段各自可独立验收；S3 之前不得宣称 M40 整体关闭（MCP 半边已于 D54 关闭，Skill 半边以 S3 收口）。

### S2a 先行的理由
core 注入位是通用能力，应先用一个**非技能的测试工具**验证“tool 消息 + user 注入 + 事件 + 崩溃不注入”，再让技能工具当第一个消费者。这样 core 的形状不由技能的需求反向塑形。

### 9.1 施工记录 | 证据（2026-11-05）
| 切片 | 状态 | 证据 |
|---|---|---|
| S1 | 已交付 | `SkillMdAdapterTest` 21 + `SkillIndexSourceTest` 10 + `SkillIndexRuntimeTest` 2 全绿；红门三条（去掉 frontmatter 必填 S 红 / 索引读表快照 S 红 / 忽略 `activePaths` S 红）均已红后原样还原；全反应堆 ##730 全绿（core 385 / selection 139 / gateway 8 / mcp 58 / retention 75 / insdev 65）；红门三条（`finalizeRound` 不注入→2 红；单趟回退→2 红；去掉失败不可注入校验→1 红）均红后原样还原；全反应堆 ##730 全绿 |
| S2a | 已交付 | 8 文件白名单全覆盖（`Tool` / `ExecutionPipeline` / `AgentRuntime` / `ConversationState` / `EventRecorder` / `DomainEvent` / `PayloadKeys` / `Ledger`）；`ContextInjectionTest` 6 条全绿：注入顺序、TOOL-USER 顺序、不崩溃、崩溃不注入、崩溃不发事件、双向一致；`LedgerCatalogConsistencyTest`；schema v5 断言四处改回预期；红门三条（`finalizeRound` 不注入→2 红；单趟回退→2 红；去掉失败不可注入校验→1 红）均红后原样还原；全反应堆 ##730 全绿 |
| S2b | 已交付 | `SkillLoadTool`、`SkillExtensions`、可见性、加载回执、正文注入、版本、`maxBodyTokens`、路径逃逸、闭合标记校验；集成脚本测试；core 白名单不动 | S2a |
| S3 | 已交付 | 生命周期、失效、注册表、`extension/invalidated`、pilot 装配、真网关 smoke、账本一致性、预算降级、溢出 fail-loud、红门剩余项；M40 收口 | S2b |

> （注：部分内容由豆包 AI 生成）