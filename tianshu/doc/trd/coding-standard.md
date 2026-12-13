> 生成方式：五仓库源码实证（Spring AI / dsh-superagent / JDOxyGent4J / AgentScope-Java / LangChain4j）+ 保留 TRD 工程裁决，逐条映射固化。本规范是方法论-实践-固化流水线在代码层的第一次运行。
> 规范形态：判据式，非清单式；每一条规则带依据与样本出处，多数带“可破条件”。没有样本依据的规则不收；实现期遇 trade-off 先查 §9 索引回看样本原文，裁决记入 TRD §10 并回写本文件（15.3b 回路的码层实例）。
> 与 TRD 的关系：TRD 立合同（做什么、边界在哪），本规范定写法（怎么写才有工程感）；冲突时先修本文件再改代码。

## #0. 总纲：工程感的公因子
五家（含一面参照）殊途同归的结论：
把纪律做成数据结构（错误表/理由/角色/接口），把约束做成类型（`sealed`/Pick/最小签名），把文档做成测试（docs.spec/TCK）——凡人自觉维持的，都找到机械化的替身。
这是天枢哲学在代码层的投影：哲学三“管住模型不替模型做主”→管住程序员，不靠程序员自觉；哲学四“成本是税制不是技巧”→把税基（按量计费的部分）钉进结构（枚举/类型/版本字段），不靠审计时补缴。

## #0A. 写作时六问与模式预算（2026-11-04 立）
> 定位：本节是 §1–§58 的动笔/收笔入口，**不新增规则正文**——六问答不上来才跳到对应节；模式预算只在“要不要立多态点”时使用。判据来源：M0-M2 施工复盘（索引见【15.3b practice_charter.md】）。

### ## 0A.1 写作时六问（动笔前、收笔前各过一遍）
| # | 判据问句 | 答不上来时去读 | 天枢判例 |
|---|---|---|---|
| 1 | 这个概念是 TRD 名词，还是实现手段？（一个概念一个类型） | §1 (1.5 课)；§4A.1 文档-代码同构 | `TaskContext` 维度合同；`ContextBudget` 进第五字段 |
| 2 | 读方法名序列，能画出流程图吗？（管道显式化） | §5.1 模板方法 | `runTurn` 五站 |
| 3 | 违反契约会不会不编译？（契约类型化） | §1.2/§1.3；§3.1/§3.2 | `ToolArgs` 泛型化；`sealed` 事件族；`Reason` 理由码 |
| 4 | 唯一写点 / 唯一 mapper / 唯一发现成立点吗？（变化点单化） | §4.2；§4.4；§5.3.3 | 账本单点；`internal.TianshuJson.MAPPER` |
| 5 | 这条依赖链会被 CI 抓住吗？（依赖可执法） | §4.8.2；§4B；ArchTest | `tool` 绝不 `import` `defense` |
| 6 | 默认行为是不是最保守的那个？（失败路径先写） | §5.4；§6.1/§6.2 | `fail-closed` 全家福；`UNDECLARED` 保守；transient 分流 |

> 用法：六问不是六段散文一一答“是/否”，同一份问题在收笔时再问一遍——动笔时防错猜想，收笔时防写飘。

### ## 0A.2 模式预算：三个判据 + 慎用清单
> 每引入一个多态点，就欠一套契约测试（§8.1）、一份 Javadoc（§7.3）和一个“第二实现”的承诺——模式是 API 形状的预算，不是装饰。

#### 三条判据（全过程才立接口）
| # | 判据 | 不过的后果 |
|---|---|---|
| 1 | **第二实现是谁？** 答不出具体实现（且 A1 的 ≥2 实现形态不可达） | 过早抽象—接口是负债不是资产 |
| 2 | 是否已稳定，或 TRD 已定义消费方？ | 预判变化必须有 TRD 证据；凭手感预留的扩展点，无人消费即腐烂 |
| 3 | **模式名能否从调用点消失？** 出现 `AbstractFactoryProxy` 一类命名 | 结构没被消化，只是被重命名 |

#### 必用三类（问题形状决定，不选）
- 骨架固定/局部可变 → **模板方法（§5.1）**
- 同合同多实现 → **策略/端口（§4.4 / §7.4）**
- 顺序敏感 → **有序列表/短路链（§5.3）**

#### 慎用/不用
| 模式 | 为什么 |
|---|---|
| 单例 / 静态全局 | 隐式依赖、测试不可并行、replay 失败—§4.1 已禁 |
| 上帝基类 / 深继承链 | 横切耦合进继承链—§10 反例 1 |
| 反射 / 动态代理做业务扩展 | 控制流不可读、编译期不红；只许出现在序列化边界 |
| Visitor / Bridge / 多层 AbstractFactory | 无稳定双维变化轴时，只是把 `if` 换成类名的复杂度转移 |

> 附 H3 应用：值得评估的多态点只有四个——`ContextSource`、`Confactor`、`Summarizer`、`MemoryStore`（记忆六件的准入/淘汰/召回选择器）→先写默认实现，第二实现出现再补接口，不铺空 SPI。
> 落差一级（L1 参数化 / L2 函数缝 / L3 SPI / L4 事件）的判据与实测裁决见 §4B——本节只管“要不要立”，§4B 管“立在哪个高度”；必须设计期定死 vs 可以以后再加的分界见 §4B.6（数据形状/依赖图/已发布契约 vs 行为接口）。

## #1. 类型纪律
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 1.1 | 配置与值对象一律 `record`（不可变）；派生用 `withX()` / `toBuilder()` | Spring AI `ChatOptions` `mutate()`；反例：OxyGent `@SuperBuilder` 40+ 可变字段 | 无—M0 第一天立，后补是债 |
| 1.2 | 接口按**消费者角色**切，不按功能切：一个实现多副面孔（`LedgerForRuntime` 写面 / 投影只读面 / 业务只读面） | dsh `EngineForSources/MainSession/People/Executor` 全是 `Pick<Engine,...>` | 权限边界是编译错误不是文档约定（仅当两个消费者 100% 重合时合并） |
| 1.3 | 事件族用 `sealed interface ... permits`，消费侧 `exhaustive switch` | AgentScope `HookEvent` `sealed + permits` 六事件族；需要跨版本 schema/重放/单一目录表时改用枚举+键（版本 `DomainEvent` + `PayloadKeys`） | 即此例，权衡见 §4B.4；`sealed` 适用于进程内事件族 |
| 1.4 | 可修改 `setter` 的有无，约定写进每个事件的 Javadoc | AgentScope: “Events with setters allow modification, without are notification-only” | 无 |
| 1.5 | 数据主干强锁 `Map<String,Object>`—外部数据在框架边界处一次性转类型 | 反例：OxyGent `inputSchema/arguments/sharedData` 全裸 `Map`；协议传递字段（metadata 保留区除外） | 保留区除外 |
| 1.6 | 接口/函数签名最小依赖—只收它真正读的字段（窄接口或 `record` 分解） | dsh `liveTicket = (ticket: Pick<Ticket, 'ended'>)`—签名即文档 | 无 |
| 1.7 | 集合入构造点即防御拷贝 | `List.copyOf` / `Map.copyOf`；AgentScope `InterruptContext` 元素级深拷贝按需，引用拷贝必须有不可变约定 | 无 |

## #2. 命名语法
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 2.1 | 时态三分：命令祈使句 `stopTicket()`、适配器上报的事实用过去时 `turnEnded` / `toolExecuted`、查询用名词 `candidate`；动词形态声明数据流方向 | dsh 架构文档明文立法：天枢件全是全过去时，时态一乱本规范就乱 | 无 |
| 2.2 | 生命周期对称命名：`preXxx` / `afterXxx` / `postXxx`；`runTurn()` 方法体是一列对称调用，读方法名序列即得管道图 | OxyGent `execute` 流水线 | 这是它最好的部分 |
| 2.3 | 常量携带语义命名（`REQUESTS` / `TRANSIENT_TRIES`）且 Javadoc 记**取值依据**（源码实证 or “初值是估的，待版本校准”） | dsh：挽留 00 章统一 | 无 |

## #3. 数据结构化
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 3.1 | 错误一级结构化：`code + [category, template]` 单点维护，调用方按 `code` 路由（HTTP 状态/版本事件/本地化）；散装落处的自由文本 `throw dsh "USER_ERRORS"`（missing/refused 两类）；枢点：`TianshuError` |  |  |
| 3.2 | 拒绝理由统一 `Reason {code, values}` 码+参数，机器可读与渲染分离（`reasonText` 只做渲染） | dsh `REASONS`；天枢落点 `@004` 已建：`GateDecision.reasonCode` / `Decision.denied.reasonCode` / `gate/denied.reason` 可选链—理由码由生产命名，不堆维护闭包 |  |
| 3.3 | 确定性 ID：先排序再序列化再给哈希（防 map 不稳定—同一内容不同序必不同哈希） | OxyGent `inputIds`（排序后 NDS）→ dsh 模 `key()`；天枢落点：`eventId` 等重放、定位 |  |
| 3.4 | 排序契约常量化，Javadoc 写“为什么是这个位置” | Spring AI `DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER` +200 的语义=包住工具循环；天枢落点：Hook order |  |

## #4. 依赖与配置
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 4.1 | `Clock`、事件出口，全部依赖构造注入；**禁静态 Config 单例读取默认值** | dsh `EngineOptions`（`now/policy/emit` 全注入—引擎可整体变纯函数）；反例：OxyGent `@Builder.Default timeout = Config.get().getTimeout()`；replay 测试的地基 |  |
| 4.2 | 副作用经端口出入：事务/账本写入只认端口，提交后由适配器执行外部动作 | dsh Engine 同步+每命令一事务+端口 `enqueue-after-commit`；无—删一致性语义 |  |
| 4.3 | 选配配置对象：`builder + mutate()`（取现值回护）+ `combineWith()`（`null` 不覆盖合并） | Spring AI `ChatOptions`；langchain4j `ChatRequest` 双轨参数归一 |  |
| 4.4 | SPI 发现时三线（`ServiceLoader` wrapper），不散落 `ServiceLoader.load`、`langchain4j` `ServiceHelper` | 无 |  |

### ## 3B. 依赖深度三线（2026-11-02 立法—“用到底”的精确边界）
> 用户问“JSON 工具类这些完全可以用？”的裁决：可以且应该用到底（棘手提 JSON—换留程序事故学），但“到底”有三条线——依赖是 `implementations` 的拐杖，不是 `contract` 的词汇。
| # | 线 | 规则 | 样本 |
|---|---|---|---|
| 3B.1 | 契约跨 `Jackson` 类型 | SPI 签名/公开 `record` 组件/事件 payload 的 Java 类型不出现 `JsonNode`/`ObjectNode`—业务给对象（`ToolResult.value=Object`），程序序列化 | `ToolResult` 若为 `EventRecord` 转换 |
| 3B.2 | 用法限于脚手架 | 构造访问+序列化注入可用；注解侵入禁止 `@JsonProperty`/`@JsonCreator` 进领域模型（wire 格式不渗类型定义）；`DomainEvent.wire()` 显式方式优于注解 |  |
| 3B.3 | `mapper` 单点不散 | 框架内统一 `internal.TianshuJson.MAPPER`（jsr310 已注册）—各处 `new ObjectMapper` 配置漂移；三处 mapper 分层时本稿有 | `Jsr310` 两处处理 `Instant` 即 |
|  |  | 构建 `JsonUtils` 辅助例：收到别 `FileLedgerStore`/`SchemaValidator`/网关三处 |  |

> 引入依赖的三判据（白名单准入）：JDK 无替代（staleness 检查过）/ 三家 Java 样本同用 / 纯跨零传递依赖（D9 验证程序）。

## #4A. 分层结构四律（2026-11-02 立三律，2026-11-04 增 4A.4—总分 TRD 模式的代码版）
> **4A.1–4A.3 的全仓执法（2026-11-04，§48）：`RepoPackageStructureTest`（core，一次扫四模块）① 每个主包必须有 `package-info` 且声明「身份」；② 父包 `package-info` 必须列出每个直接子包（父包与目录结构同向）；③ 包集合与登记表双向相等（新增未登记，删包静默；顶层包白名单单一核心 `io.tianshu`，`io.tianshu.extension` 注册层）；④ 顶层依赖白名单单一核心 `io.tianshu.pilot.retention.<>`；未登记的新边即红。就是 4A.3「演进方向强」的可执行形态：结构要变，先改登记表并写清方向，而不是悄悄长出来。最内层 `memory.*`、`selection.memory.*` 仍归组件级 `MemoryPackageLayoutTest` / `SelectionPackageLayoutTest`，本表不重复。**

### ## 4A.4 的切分判据（按序执行，缺一条即“机械切分”）
1. **实测耦合岛**：不按文件数；先包内引用可达、互不引用的簇=候选；“36 个文件所以切六份”是错的，切分的理由是边界不在，不是数量大。
2. **共享等信赖岛**：每个被引用的共同依赖（`MemoryEntry` / `MemoryScope` 前置桩）留在根包，不下潜—否则包子互引，横向依赖爆炸。
3. **子包自单一身份**：`package-info` 声明：一个子包说得出“我是什么”（准入/提取/淘汰/存储…），答不出的并回。
4. **结构必须可测试**：白名单测试包集合与依赖方向必须先回答“对应 TRD 哪一节”。没有测试守着的包结构=风格偏好，下一轮施工就会被摊平。
5. **横向例外显式登记**：确实需要包子互引（`store ↔ eviction`、`selection source ↔ recall`）时，在白名单与组件 TRD 同题写理由，不做隐性放行。

> 配套纪律（质件四，2026-11-02 用户必有一句：命名分层（名字即层次，读路径知身份）/抽象（TRD 概念一比一映射类型）/模式选择别强驱动（“第二个实现是谁”）/注释写法不写流水—Javadoc 是 TRD 的回声。字段表即同合同：类字段与派生字段必须各有一句 Javadoc，写容器身份、默认值来源、不变量归属；本条由 `RepoCommentDisciplineTest` 执法（见 §8A）。

## #4B. 抽象方式：阶梯、函数抽象、模式 trade-off（2026-11-04 立）
> 定位：§4A 管“东西放哪”，§4B 管“东西抽象成啥”。§0A.2 回答“要不要立多态点”，本节回答**立在哪个高度、为什么是这一级**。错位的代价是双向的：提前上升=负债（契约测试 + Javadoc + 第二实现承诺）。

### ## 4B.1 抽象阶梯：五级，先问“下一级能解决、本级也能解决吗”
| 级 | 形态 | 升级触发（两个都满足才上） | 天枢判例 |
|---|---|---|---|
| L0 | 直白代码 | 只有一处调用；出现第二处改一次性装配留在组合根 |  |
| L1 | 参数化 | 配置/字段/参数注入；差异只是=数值/开关，行为不变 | `MemoryConfig(top/perScopeCap/半表栅)`、`ContextBudget`、`RuntimeOptions` |
| L2 | 函数缝 | `@FunctionalInterface` / 方法引用注入；行为要换，但同模块、单方法、无跨模块契约 | `Consolidator`、`RecallSelector` 以方法引用注入 `DefaultMemoryEngine`；`SequenceRecallPlanner` |
| L3 | SPI 端口 | 接口 + 契约（§8.1）+ 门面三段式文档（§7.4）+ 第二实现跨模块 + 同合同多实现必须行为一致 | `AdmissionPolicy` / `EvictionPolicy` / `Extractor` / `MemoryStore` / `ContextSource` / `ModelAdapter` |
| L4 | 事件/注册表 | 领域事件目录 + 订阅方按类型消费；或注册表按 key 发现 + 消费方开放（不知道消费、数量会变）或需要 replay | 账本 `DomainEvent`；目录：`ToolRegistry` |

> 判据问句（收笔时逐条问）
> 1. **本级能解决吗？** 能就别上（最小威力原则—同一问题多解时选最矮那级）。
> 2. **下一级的成本付得起吗？** L3 的价码是 TCK + 文档 + 第二实现，见 §0A.2。
> 3. **能不能降级？** 已立的 L3 若半年没有第二形态，先降 L2 再加回去，比留着僵尸端口便宜。
> 4. **它必须现在定在那类吗？**（数据形状/依赖方向/构造点/已发布签名）是，设计期定死；不是，按 1–3 描述，现为想象中的第二实现接口。

### ## 4B.2 L2 与 L3 的分界：函数缝还是 SPI（记忆六件的实测裁决）
| 判据 | 答“是” → 天枢对照 |
|---|---|
| 第二实现跨模块吗？ | L3 `AdmissionPolicy` `selection` 默认 + pilot 业务，跨模块→SPI |
| 同合同必须行为一致、值得写契约套件吗？ | L3；同上：`Consolidator` 只有 `selection` 内部两种形态，无契约文件→L2 |
| 缝是一个动词还是服务（有状态/多方法）？ | 服务→L3；`Consolidator.consolidate`、`RecallSelector.select` 都是单方法→函数缝；`MemoryStore` 多方法多状态→SPI |
> 反模式：给单方法函数缝补一份接口 + 一组空实现，只是把 lambda 改写成文件；反之，把多方法服务硬压成 `Function<X,Y>`，调用方只能靠强转拿上下文。

### ## 4B.3 函数的抽象：五条判据
| # | 判据 | 反例（见过的写法） | 天枢判例 |
|---|---|---|---|
| 4B.3.1 | **名字 + 参数表 = 一段可读合同**；签名只收它真正读的字段（§1.6） | `render(state, config, clock, logger, flags)` 里只用两个；渲染器只交文本，槽位/标记由框架补 |  |
| 4B.3.2 | **缝由变化点决定，不由行数决定**——抽函数是为了隔开依赖（时钟/IO/存储）或容纳变化，不是为缩短方法 | 为达 150 行预算把 `runTurn` 切成五段私有方法，读者跳五次，变化点没变 | `runTurn` |
| 4B.3.3 | **纯函数能写成（输入→输出）的，不读 `this`、不碰 `Clock` / IO—测试不用桩；静态工具类里藏 `Instant.now()`** | 排序比较器、`MemoryKeys`、渲染函数 |  |
| 4B.3.4 | **函数缝收一个动词吗？需要两三个动词时它是服务，升 L3；同名接口塞 `apply` + `reset` + `describe`** | `SequenceRecallPlanner` 只有一个方法 |  |
| 4B.3.5 | **位置参数 >3 或同类型相邻 → 参数对象（record）** | `run(ledger, systemPrompt, instruction)`；每加一个语境量就改全调用点；`TaskContext` 收编三参候选（2026-11-02 概念三） |  |

### ## 4B.4 设计模式 trade-off 矩阵（何时赢、何时输）
| 模式 | 何时赢 | 何时输（改用别的） | 天枢判例 |
|---|---|---|---|
| 模板方法 | 骨架固定、站内可变；流程顺序是框架合同，业务只填坑；骨架本身随业务变→模板变天花板，改回组合 | `runTurn` 五站；§5.1 |  |
| 策略/端口 | 合同同期多实现、运行时可选 | 编译期已定只有一实现→无间接；六件策略 SPI |  |
| 责任链/短路链 | 判定要按序、可插拔、可短路；全部要跑且顺序无意义→有序事件列表更诚实 | 七段裁决阶梯；§5.3 |  |
| 状态机 | 合法转换本身是合同（干预合法性） | 状态会成为第二真相源—只留账本投影；`TaskLifecycle` 是账本投影的消费面，不是第二真相 |  |
| 密封族（`sealed` + `exhaustive switch`） | 进程内事件族，需要编译期穷举；需要跨版本 schema/重放/单一目录表 | 账本选枚举+枚举+键控载荷；`DomainEvent` + `PayloadKeys`；目录表是唯一真相、可测文档一致（§8.2）；可带 `schemaVersion`；`sealed` 适合 `AgentScope HookEvent` 那类同进程事件 |  |
| 注册表 vs SPI | 注册表=运行时按 key 发现，消费方开放；发现方还要契约测试→其实是 SPI，只是换了发现方式 | `ToolRegistry`（注册+发现）与工具契约（SPI）分离 |  |
| 横切（重试/日志/审计） | 做成管线或 Hook，顺序显式；用装饰器层层包装→栈无法从方法名读出；重试在 `runTurn` 站内显式分支，不套装饰器 |  |  |
> 共用判据：**模式的成本是“调用点还读得出流程吗”（§0A.2 判据 3）。读不出，说明结构没被消化，只是被重命名。**

### ## 4B.5 抽象错位的四个红灯（评审只看这四样）
1. 只有一个实现，且说不出第二实现是谁的接口 → L3 早产（§0A.2）。
2. 构造器注入三个以上 `lambda` → 该升 L3（服务）或该合并（变化点没找对）。
3. SPI 方法参数出现具体实现类 / 框架内部类型 → 端口没洗干净，抽象泄漏。
4. 同一判据在两个模块各写一份（如两处排序、两处去重）→ 该升 L2/L3 或收进 `internal` 单点。

### ## 4B.6 提前预留：分界线是“改动穿不穿透数据、依赖图、已发布契约”
> 反方向判据：4B.1 的升级触发全部由“第二处出现”驱动，只覆盖行为扩展点；但有一类决定要拆骨头，必须在设计期定死。分界线不是“重要不重要”，而是**改动会不会穿透数据、依赖图与已发布契约**。

| 现在必须定（改即拆骨头） | 不能改的原因 | 天枢实证 |
|---|---|---|
| 数据形状：事件目录、载荷键名、`schemaVersion` | 有历史账本后改键名要迁移或双读，重放断裂 | `DomainEvent` 三处预留字段“注释先占键位（对照组/置信度/裁决者）”；`LedgerEvent.schemaVersion` 版本机制先行占位 |
| 依赖方向 | 谁依赖谁、包边界、反向依赖要动全仓 `import`，改造期间编译全红 | `RepoPackageStructureTest` 顶层白名单（§4A.1–4A.3） |
| 构造点 | 组合在哪、端口出现在哪 | 每加一个语境量要改所有调用点；`TaskContext` 收编三参候选（§4B.3.5） |
| 不可进步承诺 | 已发布 SPI 的签名，第二实现一到即冻结，改名=破坏全部实现 | A1 两级判据 |

| 可以以后升（成本近线性） | 为什么便宜 | 天枢实证 |
|---|---|---|
| 行为扩展点（策略/选择器/提取器） | 在方向已定的端口上加文件 + 改一个构造点，调用方不动；记忆六件：默认实现先行，pilot 第二实现同到达时升 SPI | 新实现、新来源、装配表加一行；`ContextSource` 来源表 |

> 中间态：占位=位置留好、实现不留假货。三条规则：
> 1. 占位必须有 `owner` 与触发条件，且登记在 TRD（只写在注释里不算）；
> 2. 占位可以是空实现/`null` 映射，但**不得伪造第二实现**去过 A1 门（假第二形态比没有更糟）；
> 3. 到期不消费就删，不留僵尸。
     > 判例：`SandboxBackend` SPI 占位、M1 工具管线 `Gate` 只留 SPI 位、`ModelRequest.cacheBoundaryIndex` 网关侧不序列化、序列结果端口未接（N3-C 诚实边界）。

> 为什么“预留接口多半是大局观的错觉”：接口冻结的是**参数表**，而参数表恰恰是设计期最容易猜错的东西。L2 函数缝只冻结一个方法引用，签名要改时改的是 `lambda`；L3 一旦有第二实现，改签名要同步所有实现与契约。所以预留在 `shape` 上（接口方法签名）—位置留着、方向如何、数据携带哪些字段，不预留在 `shape` 外（接口方法签名）—位置错了是设计事故，形状错了是迟早要还的债。

> “后面写不下去”的四种真实形态（对治都不是提前立接口）：
| 形态 | 症状 | 对治 | 无效手段 |
|---|---|---|---|
| 参数雪崩 | 每加一个语境量改全调用点 | 参数对象（§4B.3.5） + 加 SPI |  |
| 依赖反向 | 底层要 `import` 上层类型 | 包边界 + 边白名单（§4A） + 加 SPI |  |
| 两份真相 | 两处排序/去重各写一份 | 收进单点（4B.5 红灯 4） + 加 SPI |  |
| 契约缺字段 | 接口签名装不下新语境 | 先 L2 函数缝，签名稳定后再升 L3；一开始就立 L3 |  |

## #5. 生命周期与扩展
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 5.1 | 站点固定用模板方法（框架拥有 `runTurn` 管道），站内扩展用链（Hook 可组合） | 可读性与可组合性各取所长；OxyGent 管道（读一遍方法名画出管道图） + Spring AI Advisor 链（自由组链） |  |
| 5.2 | 横切织入可用接口 `default` 方法承载模板方法—实现者只写 `doXxx`、`listener`/日志/校验自动包住 | `langchain4j` `ChatModel.chat()` `default` 编排 `Listener` 包 `doChat()` |  |
| 5.3 | Hook 单一 `onEvent()` + `order()` 升序（同序按装配顺序，D-H3）；`fail-closed`：Hook 异常=最保守路径 | AgentScope Hook（priority 默认 100，天枢取 `order()`）；TRD SPI 表已记 |  |
| 5.4 | 并发标志 `fail-closed` 缺省：未声明=串行；保留 `@2 isConcurrencySafe` 缺省 `false`；dsh 同构 |  |  |

## #6. 失败与恢复
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 6.1 | 重试必分类：`transient` 判定（连接类/限流/5xx 才重试），逻辑错误立即失败 | dsh `transient()` 正则表；反例：OxyGent 无差别重试三次；挽留失败分流表=组件索引 3 行 |  |
| 6.2 | 重试带退避+上限+中断位恢复 | `Thread.currentThread().interrupt()` 后退出；dsh `TRANSIENT_BACKOFF_MS`；OxyGent 固定 `sleep` 是半成品 |  |
| 6.3 | 先救后报：可恢复错误扣留不外露，救活了当没发生；结束原因枚举里 `retry` 与终态分流 | 挽留 01 中断恢复（吸收进 `routine` 行） |  |
| 6.4 | 幂等靠确定性 ID（同键复用），先查后插的竞态窗口 | dsh `key('ack', trigger.id)`—Outbox 认出已存在直接复用 |  |
| 6.5 | 优雅停机三件：JVM shutdown hook + 活跃请求追踪 + 超时信号 | AgentScope `GracefulShutdownManager` 机制取形、单例形态禁（天枢停机管理归 Runtime 聚合，非全局静态） |  |

## #7. API 治理
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 7.1 | 稳定性标记法解：`@Experimental` / `@Internal`—扩展性三级承诺（冻结/稳定/演进）；`detekt` 规则约束 |  |  |
| 7.2 | `@since` 记 API 年龄；`@Deprecated` 不写理由的自动指向同一替代 | Spring AI `getDefaultOptions/getOptions` 范例 |  |
| 7.3 | Javadoc 写清输入语义与不变式，且不变式有运行时热法—版本本 | AgentScope system message 生命周期（冻结基线/每轮 fresh copy/禁直接注入，违者 `IllegalStateException`）；`HookEvent` Javadoc |  |
| 7.4 | SPI 发布配门面三段式文档：我提供什么 / 我不做什么 / 何时读我；研发规范门面协议；§66 已立 |  |  |

## #8. 测试
| # | 规则 | 依据/样本 | 可破条件 |
|---|---|---|---|
| 8.1 | **每个 SPI 配契约测试套件（TCK）**：abstract 基类逐条断言行为合同，所有实现必须通过才算实现—架构测试管结构，TCK 管行为 | 警告为双闸；`langchain4j` `EmbeddingStoreIT` abstract 契约基类；天枢落点：`LedgerStoreTCK`（三不变式逐条断言）、`HookTest`（`order`/default/节点决策合法）；业务子模块据实，测试类名 `test-jar` 的 `process-test-jar` 一致性 |  |
| 8.2 | 文档一致性测试：组件读 TRD 事件目录表 → `EventType` 枚举双向相等（改名都抓） | dsh `docs.spec.ts`（架构文档模块与 `src/` 严格双向相等）—15.3b 机制的第四钉 |  |
| 8.3 | 注入时钩子事件引擎可重测：同一输入两次运行事件流全等 | dsh `now emit` 均为 options |  |
| 8.4 | 每个 `public` 构件声明必须有 doc comment；**类/字段/方法与公开方法同列**（字段=装配合同） | dsh `class-docs.spec.ts`；天枢落点：`RepoCommentDisciplineTest`（跨模块扫描全部 `src/`） |  |
| 8.5 | `main.java` 里，`@Experimental` 前本写的“行内注释”但未从实现，D45 近似即可 |  |  |
| 8.6 | replay 测试=核心基石：录制模型响应经 `seam` 喂入 runtime（`Seam-ModelAdapter`）；TRD §8 已立；`langchain4j` `StreamingChatModelAdapter` 同构 |  |  |
| 8.7 | 测试注释写“怎么测”，不写意图复述；TCK 一则一条（2026-11-04：60 个测试文件 / 372 个 `@Test`，机械扫描 0 缺文档） | 每 `@Test` 参数化/工厂提供变体；缺“怎么测”或“断言”任一标签即构建红 | `RepoCommentDisciplineLineTest` |

### ## 8A. 执法登记：哪些条目会真的变红（2026-11-04 立）
> 定位：本规范此前只有 §8 的几条文档测试写了执法，其余靠评审。D45（字段注释编写）证明了代价：规范里写着，构建时不查，就会在下一轮施工里回归。本表把“有执法”与“只是建议”分开登记—未登记的条目是建议，不是契约约束；偏离须在 TRD §10 记账，但不阻止合并。

| # | 规则 | 执法手段 | 位置 | 覆盖边界（该实账） |
|---|---|---|---|---|
| 4A.1 | 包身份与父子文档同向 | `RepoPackageStructureTest.everyMainPackageDeclaresIdentity` / `parentDocsListTheirDirectSubpackages` | core `test/archtest`（扫全仓库） | 判“有身份声明”与“子包被提及”，不判声明是否语义正确—语义归评审 |
| 4A.2/4A.3 | 包组合与依赖方向 | `RepoPackageStructureTest.packageSetMatchesRegisteredLayout` / `crossPackageEdgesFollowDeclaredLayers` | 同上 | 只判顶层（核心/试点包）；层内细边归 `MemoryPackageLayoutTest` / `SelectionPackageLayoutTest`；依赖边按已登记白名单 |
| 4B.2/4B.4 | 生产注释（类型/类级字段/公开方法） | `RepoCommentDisciplineTest` | core `test/archtest`（扫全仓库） | `@Override` 豁免；跨声明行不在判列内（`package-info` 身份已由 `RepoPackageStructureTest` 负责） |
| 8.2 | 文档一致性（事件目录） | `LedgerCatalogConsistencyTest` | core；仅限账本事件 |  |
| 8.3 | 确定性序列化 | `LedgerEventPayloadOrderTest`（信封两阶段 Map 排序） / `EventRecordOrderTest`（保证 `LinkHash` 稳定） | core | 测试本身重构不构成 JVM 证据（D63 纯 JVM 验证）；`Map.of` 无参；其他 `Map` 递归由 JVM 的实现结构保证 |
| 3.1 | 契约 `Jackson` 类型 | `CorePublicJacksonTypeTest` | core `test/archtest`（反判扫 `target/classes`） | 扫公开导出包；打开公开的序列化类型 |
| 3.2 | 拒绝理由码（`deny` 带机器可读原因） | `DenyReasonCodeTest` | core `test/archtest`（扫全仓库 `src/main/java`） | 判“生产代码的字面量调用站”；反例：变量拼接的构造不扫（如 `deny(denied.reasonCode, ...)`）—这类无字面量的转发站天然不在范围内；码的 `null` 取值不判（词表由生产、框架只执法格式） |
| 4B | 抽象层级与模式 trade-off 提前预留 | 无门纂—评审按 §4B.5 四个红灯复盘，并用 §4B.6 分界表核对“必须现在定”的四类是否已定；SPI 数量由 §8.1 TCK 间接约束（立了 SPI 不 TCK 即漏） |  | 该不抽象的是语义判断；能机械化的只有“立了 L3 必须有测试”，且 TCK 尚未做成自动扫描 |
| §1–§7 | 其余条目（类型/命名/依赖/§3 数据/§5–§7 API） | 且 TCK 尚未做成自动扫描 |  | 靠人；偏离只记 TRD §10 |

> 两条用法：新规则预期要求长期一致，同趟落一条测试并在本表登记（“写下来”与“守住”分开记）；评审拿本表反查—被违反的若是登记项，说明测试有洞（补测试），不是补文档。

## #9. trade-off 查询索引（实现入口）
实现中遇到本规范未覆盖的 trade-off，先查此表回看样本原文，再裁决；裁决记 TRD §10。
| 主题 | 首选样本（仓库路径） | 次选 | 备注 |
|---|---|---|---|
| 上下文行传递（调用链/父子节点） | OxyGent `OxyRequest`（`callStack/nodeIdStack/fatherNodeId/preNodeIds` 字段群 + `call()` 克隆下传） | CC `CallContext`、dsh `ThreadRef` | 字段解构均 |
| 可变共享序列 | OxyGent `ChainedEventProcessor` | dsh Effects 队列 | 天枢账本 `append` 异步落盘的候选 |
| 幂等/确定性 ID | OxyGent `inputId5`（排序后哈希） | dsh `ports enqueue-after-commit` |  |
| 副作用与共享可变 | dsh `ports enqueue-after-commit` |  | 无—删一致性语义 |
| Hook 事件编排 | AgentScope sealed `HookEvent` | Spring AI Advisor 链 |  |
| SPI 行为契约测试 | `langchain4j` `EmbeddingStoreIT` | `dsh docs.spec.ts` / `class-docs.spec.ts` |  |
| 优雅停机 | AgentScope `GracefulShutdownManager` |  | 机制取形、单例弃 |
| 大键的序列化 | dsh role-scoped Pick | `Ledger` 三副面孔 |  |
| 追踪链在日志中的呈现 | OxyGent `callStack.join(" >>> ")` | 时间线打印（M0 验收③）的现成写法 |  |

## #10. 反例登记薄（看着像技巧、实为债—评代码时的负面判据）
| # | 反例 | 病灶 | 正解（本规范条目） |
|---|---|---|---|
| 1 | 上帝基类（OxyGent `BaseOxy`：生命周期+权限+持久化+重试+信号量+消息+ES 缓存一锅炖） | 横切能力耦合进继承链，每个子类背上全部债 | §5.1（管道归框架、扩展归链） |
| 2 | 静态全局 `Config` 读字段默认值 | 隐式依赖、测试不可并行 | §4.1（注入） |
| 3 | 无差别重试 | 参数错误重试三次还是错，还掩盖了 bug | §6.1（`transient` 分流） |
| 4 | 反射 `set` 字段的 `cloneWith` + 手写 40 行逐字段拷贝 | 拷贝逻辑与字段定义分离→必然漂移 | §1.1（record `withX`） |
| 5 | 裸 `Map` 数据主干 + 类型安全在主干让位 |  | §1.5 |
| 6 | Lombok `@Data` 用在继承体系（`@SuperBuilder`） | `equals/hashCode` 语义混乱、可变状态漏 | §1.1 |
| 7 | 全局单例停机管理器 | 生命周期归属被静态化 | §6.5（机制取形弃单） |

## #11. 本规范的地位与回修
> 瀑布关系：五仓库实证 → 本规范（固化）→ M0 实现（消费）→ 偏差裁决（TRD §10 记账）→ 本规范回写（回修）。它是 15.3b 回回路四类测量样本之外的第五类：写法偏差样本。
> 验收自己的方式：每条规则都能指到一个样本文件/行—做不到的条目删除；无实证的规范是审美偏好，不是工程判据。
> 跨文档索引：施工期工程技巧的权威出处索引见【15.3b.7】/【15.3b_practice_charter.md】（索引不复制正文，本文件仍是代码层规则的唯一真值）。
> 跨语言实证：① 五仓库均为 ts/java 单人主导风格样本，Go/Python 生态未来一套天枢跨语言（TS SDK）时按同一程序补采；② TCK/文档测试两条的成本在 M0 可能偏高，允许先定点测试（断言一个最小行为），M1 补全—占位测试在比测试完整更重要（防“以后再补”永不发生）。
