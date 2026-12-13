## #1. 门面（三段式）

*我提供什么：*

- `Tool` SPI 的 M1 完整契约（双读者契约+语义标志束）
- `Toolkit` 注册册（注解/工厂/接口三进料口，注册 tier 扫描+schema 派生+注册期 fail-loud 校验；MCP 进料口 C2 实现—协议归 integrations）
- `ExecutionPipeline`（单次调用六阶段管线—schema 校验→语义判定→守门→执行→塑形，纯函数化 §4.1c）
- `GroupPlanner` + 组级并发执行器（分组+屏障+ask，模型提交—Q-P1 已交付，D51）
- 结果塑形三代（value/render 分离 + 超限落盘 + 防自指）
- 错误回馈四件文案合同（框架形状检查，内归业务）

*我不做什么：*

- 不做 Gate/Guard 的裁决语义（M2 防线组件—本组件只预留 `ToolGate` SPI 的调用时序与 `gate/asked` / `gate/decided` 事件的发射位；不实现任何业务工具 [15.1b.2] 拒绝清单②—框架的每个示例工具都是渗漏）
- 不写领域 remedy 术语（错误教学三层分账—框架只写“模型通用用壳层”：schema 三类分 unknown tool/超限指路；不做工具发现/延迟加载的水位机制（deferred tools 挂 M3 随 ContextSource 的注入预写入—M1 工具数少，水位问题不存在）
- 不做异步工具形态（Q-P4 见 §9—SPI 签名预留，实现推迟）

一句话：实现业务工具时（§2 契约 + §3 标志束）；排查“为什么被拦/为什么串行”时（§4 管线 + §5 标志判定）；排查“结果为什么被截断落盘”时（§7 塑形）；改造 runtime [D] 站时（§8 接线合同）；给工具配审此时（§6 守门衔接—M1 只到 SPI 预留位）。

## #2. 合同：分层分账（15.1b.2 的组件级细化）

| 子件 | 归属 | 本组件职责 |
|---|---|---|
| 契约面（Tool SPI） | core | 语义标志束 + Toolkit 注册册（注解扫描/派生/校验） |
| 执行管线（六阶段） | core | 本文档 §4 |
| 并发调度（分组/屏障） | core | 本文档 §5 |
| 守门裁决（Gate/Decider/AutonomyLevel） | core | 只留 SPI，裁决器实现归 M2 防线，本文档 §6（衔接合同） |
| 结果塑形 | core | 本文档 §7 |
| 领域 remedy 文案 | 业务 | （15.1b.2 错误教学分账表）框架只管形状（四件检查） |
| 工具清单注入投影（schemas 白名单） | core | （M1 最简：全量注入）本文档 §2, §3 |

与 M0 现状的差异：M0 只做了管线的两小段；M0 的 `validateCalls`（unknown tool + args parse）是本组件 `lookup+schema` 的雏形；M0 的 `executeCalls` 串行循环是 M1 站的最简形态。M1 不是推倒—是同一条时间轴上 [B/C10] 两站的安装。

## #3. `Tool` SPI 与注册册面（M1 完整契约）

### #3.0 作者体验三 tier（注册面合同—本组件的用户界面）

**问题：** 工具作者是业务工程师，不是框架工程师。NCP 生态作者爽「一个函数+两三个字符串」不是因为契约薄，是因为成本被拆到看不见的层：schema 由 SDK 派生、语义声明可选+保守缺省、校验/守门/塑形全在宿主（9.0.b §3；第 5 章执行流水线对 NCP 原生同样生效）。本组件的注册面就像这个吸收结构——契约不削（削的是安全），是让作者看不见。

| Tier | 写法 | 语义能力 |
|---|---|---|
| Tier ① | 注解 | 业务方法挂 `@ToolMethod`，对象递给注册器；大多数业务客户；工具级静态标志 `@ToolMethod(readOnly=true,...)` + 缺省保守 |
| Tier ② | 工厂 | `ToolFactory.of(name, desc, schema, fn)` 一行装配；轻量工具/测试；静态标志构造参数+缺省保守 |
| Tier ③ | 接口 | `implements Tool` 全契约；精细控制派；全部：工具级静态 + per-input 语义（唯一通道） |

```java
// Tier ①：作者的全部代码—业务+注解，零装配样板
class ClaimTools {
    @ToolMethod(name = "vendor_profile", description = "查询商家画像，商家id为3-12位数字。",
        readOnly = true, concurrencySafe = true) // 静态标志：声明了就吃到并行分组
    public VendorProfile queryProfile(@ToolParam(value = "vendorId", description = "商家id") String vendorId) {
        return vendorRpc.query(vendorId);
    }
}

Toolkit toolkit = new Toolkit();
// 扫描+派生+注册期校验，一行
toolkit.registerTool(new ClaimTools());
var runtime = new AgentRuntime(adapter, toolkit.tools(), ...);
```

**三条裁决：**

1. 注解扫描在 core 的 Toolkit 里，不在 Spring 集成层（撤回前稿“归 integrations”的判决）；AgentScope `Toolkit.registerTool` 与 LangChainj `ToolSpecifications` 的注解扫描都在自家核心库—扫的是显式递进来的对象（实例侧可用、可传 fake 测试），不是全局 classpath 状态，可测性不毁。三家框架同构，天然不比行业保守。
2. 派生是原生：`@ToolMethod` 注册期从方法派生 JSON Schema（参数直接推）；`@ToolParam(inputSchema=...)` 显式覆盖覆盖派生值—派生生成 schema 无 description 血肉、违反契约面是模型的全部信念（5.1b），所以显式永远赢；两层并存。
3. 注册期校验 fail-loud：派生失败/注解残缺 / `@ToolParam` 缺 description / 重名冲突—启动即抛，不带病运行（“只能失败的调用不进审批流”的注册期版本）。NCP 的 `?? false` 教训是“运行期保守缺省”，不是注册期保守。
4. 静态标志注解可声明（镜像 NCP annotations）：`@ToolMethod` 携带 `readOnly` / `concurrencySafe` / `interruptible` / `requiresApproval` 四个 boolean 属性，缺省值—保守位与 CC 对 MCP 的 `readOnlyHint ?? false` 完全同构（9.1b discovery.ts:76：server 声明得到性能，不声明时保守缺省）。修正记录：初稿“注解 tier 一律 UNDECLARED”过严—NCP 作者可以静态声明 `readOnlyHint`，我们的注解 tier 没理由比 MCP 窄。

语义能力的精确分层 ==（修正后的连续阶梯，不是断层）：

> 声明能力 | Tier ① 注解 | Tier ② 工厂 | Tier ③ 接口
> --- | --- | --- | ---
> 工具级静态标志 | ✅ `@ToolMethod` 属性 | ✅ 构造参数 | ✅ override 常量 semantics
> per-input 语义 | `?? false` 保守（NCP 同构） | `?? false` 保守 | ✅ 唯一通道
> 没写任何声明 | `?? false` 保守（NCP 同构） | `?? false` 保守 | ✅ 唯一通道

意思：工具在 tier 声明 `readOnly=true, concurrencySafe=true` 即可吃到 M1 调度分组性能，不被迫升 Tier ③；`UNDECLARED` 只指“没写”，不写不等于写不了 per-input。要精细分开才 Tier ③—能力不降级。

### #3.1 双读者契约面（5.1b）

接口的每个成员分两种读者—**机器词汇（调度器/守门员的决策输入）** 与 **教学词汇（模型的信念来源）**。分离不是审美，是职责：渲染面进 model，决策面永不出现模型可见投影里。Tier ①② 是 Tier ③ 的糖；注册器产出的最终产物都是 `Tool`，管线对来源无感知。

```java
public interface Tool<Args> {
    // 教学词汇：进 tools 投影、模型可见 —
    String name();
    String description();
    default String inputSchemaJson() { /* argsType() record 组件派生—声明即 schema */ }
    default String searchHint() { return ""; } // 延迟检索关键词（M3 deferred 消费，先占位）

    // 机器词汇：调度器/守门员消费，模型不可见 —
    Class<Args> argsType();
    default ToolSemantics semantics(Args args) { return staticSemantics(); } // 类型判定
    default ToolSemantics staticSemantics() { return ToolSemantics.UNDECLARED; }
    ToolResult execute(Args args, ToolCallContext ctx); // 零手写 parse，框架已反解
}
```

**D30 泛型化注记（2026-11-02）：** 用户“类型约束在编译期发现问题”为正解；原 `execute(String argsJson)` 是 SPI 最大粗糙面—业务作者手写 parse、typo、键名静默 null（运行期捕获）。泛型化后：参数内部即 `ToolArgs` 框架位（多参数/标量场景）；三 tier 类型安全对齐。类型擦除的 raw 桥收口 `ToolFactory.execute/semanticsFor` 两处（不散装）；注解 tier 内部位 = `ToolArgs` 框架位（多参数/标量场景）。

**形态裁决：接口 + default 方法，不设抽象基类**（用户问“extends 抽象类行不行”的裁决，三重否定）：

1. `Tool` 没有骨架可复用—`name()` / `description()` / `schema()` / `execute()` 是纯数据、纯业务；`semantics()` 是 default 判定。抽象基类的存在理由是模板方法（框架持有骨架、子类填空），编码规范 5.1。这里没有骨架可复用—AgentScope 的 `AgentBase` / `AbstractBaseFormatter` 基座用在确有骨架的 `agent` / `formatter` 上；`Tool` 恰恰没有基类—两家分工同构，是判例不是巧合。
2. `extends` 吃掉业务的唯一继承位—业务工具类还要继承自家 RPC 基类就没了（Java 单继承）。库设计黄金规则：框架接口不给基类，除非框架真要持有骨架。
3. `default` 方法已承载全部静态缺省语义（`UNDECLARED`）、`searchHint` 缺省（空）；将来若真出现可复用形态（如分页读取），是 `ToolFactory` 组合件的事，不是基类的事。

**M0-M1 的破坏性变更：** Tool SPI 是冻结级—`extensibility.md` 稳定性表，变更走 schema + 迁移说明：① 新增 `inputSchemaJson()`（M0 的 `{"type":"object","properties":{}}` 假 schema 是 placeholder，M1 起 schema 投影—网关适配器已按 `spec.inputSchemaJson()` 序列化，无需改）；② 新增 `semantics()`；③ `ToolResult` 扩展（见 §3.4）。业务工具按迁移说明补两个方法。

**执行机制裁决：接口多态，无反射；反射执行（LangChain4j `Method.invoke` / Spring AI `MethodToolCallback`）只在注册 tier 的注解翻译器里出现一次（注解方法→Tool 实现的包装器内部），之后管线走的全是 `Tool.call()`。** 核心不再有 `Map<String, Tool>` 按名取实例—“框架执行工具”的精确含义：框架不执行任何工作，只把一次多次调用包进确定的时序、账本和边界里（三家生产同源：CC `tool.call()` / dsh 函数引用 / AgentScope Toolkit）。

### #3.2 `Toolkit` 注册册（core，三进料口单通道）

```java
public final class Toolkit {
    /** 进料口①：注解对象扫描（Tier ①）—转调 ToolFactory.scan，登记簿不藏生产车间。 */
    public void registerTool(Object annotatedInstance);

    /** 进料口②：工厂产物直注（Tier ② / ③）。 */
    public void registerTool(Tool tool);

    /** 进料口③：MCP 适配器—在 `tianshu-integrations/tianshu-mcp-client`（C2 实现）；MCP 工具→适配器→annotations→ToolSemantics 走保守映射（默认审批，opt-in 才让只读 hint 参与批—D11/D54）。 */
    public void registerMcpTool(Tool tool, String extensionId);

    // 装配入口：McpExtensions.register(ExtensionRegistry, McpServerSpec) — 协议知识不落 core
    public List<Tool> tools(); // 装配期取消清单递给 AgentRuntime（M0 的 List<Tool> 形状不变）
}
```

`ToolFactory`：Tool 的生产门户（Tier ② 对外 + 包装机制统一）

- `Tool t = ToolFactory.of(name, desc, schema, fn);` 静态便利
- `List<Tool> ts = ToolFactory.scan(new ClaimTools());` ts = ToolFactory 扫描 + 派生 + 校验（生产在此）
- MCP 进口（C2）：`McpExtensions.register(...)` 为 ToolFactory 之外独立装配器
- 产出的 McpTool 仍是 Tool—Task 级发现 / 握手失败放在装配期 fail-loud

**生产与登记分账（架构纪律审计修正，2026-11-02）：** `registerTool(Object)` 的一行体验保留（内部转调 `ToolFactory.scan`），但 **扫描器/派生/注册期校验的主体代码在 ToolFactory**—Toolkit 是纯注册簿（重名冲突 fail-loud），生产归工厂（§3.2 的“包装机制统一门户”本来就指它）。职责各归其位：Toolkit 可独立测簿，ToolFactory 可独立测扫描派生。integrations 的 Spring 收集器调用面更干净。

单一进料产物类型（一切进料最终是 `Tool`）保证：MCP 适配器（C2 已实现）与注解扫描与手写工具 + 同一管线特权均等—9.0.b “MCP 工具不是二等公民”的结构保证，天然版。重名冲突在注册期抛（fail-loud）。MCP 的 schema 直通继承 `SchemaValidator` 三分类子集边界（不扩校验器，Q-P2）；边界档留见 `McpSchemaSubsetTest`。

### #3.3 `ToolSemantics` 语义标志束（新造，总纲 §2.2）

```java
public record ToolSemantics(
    boolean declared,        // false=业务没声明（UNDECLARED 占位值）
    boolean readOnly,        // 不改世界？
    boolean concurrencySafe, // 本次调用可并行？
    boolean interruptible,   // 可中断？
    boolean requiresApproval // 需审批？（M2 消费，M1 只入账）
) {
    // 构造收窄：工厂独占（见下方“禁位布尔”裁决）—canonical 构造器
    // 置 private 或包私有（record 语法可行性 M1 施工验证，不可行则静态工厂唯一入口）
}
```

**禁位布尔构造（架构纪律修正③，2026-11-02）：** `new ToolSemantics(false, true, false, false, true)` 是 boolean blindness—五个布尔的位置参数读也不懂（record 氧化多布尔并列可读性事故）。构造面立法：只经静态工厂 `ToolSemantics.UNDECLARED`（保守占位）/ `ToolSemantics.readOnlyBundle()`（只读即并行安全的常见束）/ `ToolSemantics.declare()`。

**施工裁决回写（2026-11-02，第一趟施工实测）：** Java 语言冲突两条—`Tool` 注解与 `interface Tool` 同名（javac 拒绝），注解更名 `@ToolMethod`；静态工厂 `readOnly()` / `declared()`；接口收口访问同名，改名 `readOnlyBundle()` / `declare()`（Builder 思路）；`ToolSemanticsImpl` 同文件包私有 record 实现，`ToolSemantics` 位置构造包外不可达。测试以反射断言执法。禁位布尔在外比 TRD 原案预期达成度更高。

**按输入判定语义，不是按工具判定（5.1b 核心实证：`bash ls` 并行、`bash rm -rf` 独占—标志束的入参是 argsJson）。** 全 fail-closed 默认（总纲 §2.2 已冻结）：不声明 = 当处理 `readOnly=false` / 不可并行 / 不可中断 / 需审批—`UNDECLARED` 的四个语义位全取保守值（`declared=false` 只是入账记录，不改变保守默认）。注解 tier（§3.0）与 MCP 进料口（§3.2）都落这里—**保守缺省是三个进料口共享的兜底，不是某一个 tier 的判别**。

### #3.4 `ToolResult`：值/呈现分离（预留 02 §2.6 的框架化）

M0 的 `record ToolResult(boolean ok, String output)` 升级为双轨：

```java
public record ToolResult(boolean ok, String render, Object value) {
    // value=null 合法（工具无结构化产出—如 CurrentTime）
    // render：给模型的交付物（塑形后）；value：给对账器/账本的原始事实
}
```

**value 类型裁决：`Object` 不用 `JsonNode`**（架构纪律修正①，2026-11-02）：白名单单管 core 依赖，但 SPI 签名是业务消费面—`JsonNode` 进链路公开 record 等于强迫每个手写工具 `new ObjectNode()`；手搓 JSON（D4 公开 API 不暴露序列化的精神同源，且与“账本 JSONL 无关契约”的 TS 轻量脚手架）。`Object` 任意 Jackson 可序列化对象，三个 tier 的 value 生产统一成一条：业务给对象，框架序列化—这样 tier 的 record/POJO 返回值与 tier 的 value 字段路径统一，消除同一种值两种生产方式的分叉。

- `value` 是对账器的对账单：对账不 parse 自然语言，读 `value` 做（挽留判例）。
- 版本 `tool/executed` 双份落（value 全量、render 塑形后摘要）。
- M0 兼容路径：`CurrentTime` 类无 value 工具输出 → `value=null` 不强制业务结构化产出。
- 注：tier 的返回值直接 `render`（record/P010 重写）返回类型经 Jackson 序列化为 `value`，给 String 落 `render`。
- M1 消费面：账本先落 `tool/executed` payload 扩展 `value` 字段；对账器（挽留式数字对账单）归业务/选型面，M1 不做。

### #3.5 错误消息四件合同（框架着形状，15.1b.2 分账表的执行抓手）

`ToolResult.ok=false` 时 `render` 必须四件套：**路径（哪个参数/哪步错）+ 原因（错在哪）+ 合法值（正确形状是什么）+ 出路（下一步怎么办）**。话术内容归业务。

**形态裁决（Q-P5 关闭，D57）：** 三层分工，形状由构造保证，兜底由运行期包校验，验收由 TCK。

- 主形态：`ToolError(path, reason, legalValues, remedy)` — 四段各自非空白由规范构造执法；`render()` 输出固定标签文本（路径：/ 原因：/ 合法值：/ 出路：）。业务与框架通用错误都经它构造。
- 运行期 Linter：`ErrorFeedbackLinter` — 保留为遗留/外部适配面（原文档“超过 2000 字符截断并标注”）。
- 路径工具：合法出路与出错类型中央兜底（D60）— 参数不合规→按该工具的通用启发，业务术语一字不改；Runtime 失败回滚的唯一出口（校验失败/工具失败）；框架通过 Linter（即原生四件套）；包装链路保留原文。
- 验收 Linter：`ErrorFeedbackContractTest` — 框架四类通用错误（unknown / schema / gate / tool-asserted）与两个 pilot 工具失败路径原生合规。

与塑形的冲突裁决（D57）：失败反馈是模型沟通通道，`ResultShaper` 对 `ok=false` 不做摘要/预览截断—新输出“出路”切掉，等于把可恢复错误变成不可恢复；给聚合预算只捞 `ok=true` 成功块。代价：失败文案尺寸由工具作者负责（Linter 的截断兜底是最后一道）。

框架自写通用层文案（错误教学分账第一层）：`unknown tool`（附 available 清单）/ schema 三类分（`missing` / `unexpected` / `invalid-typed`，`missing` 与 `unexpected` 分清单）/ gate deny（by stage / verdict + 业务 remedy 作“出路”）/ 超限指路（§7 落盘后预览检索）。

### #3.6 投影白名单（dsh 纪律：模型只看它该消费的）

`toRequest` 的 `ToolSpec` 投影→白名单三段字：`name` / `description` / `inputSchemaJson` — `searchHint` / `ToolSemantics` / 判定结果 / `ToolResult.value` 永不出现模型可见面。M0 的 `Conversation.toRequest` 已按此形状（`name` + `description` + `schema` 三段字），M1 只是把假 schema 换真。

### #3.7 注册册面分账表

| 关注点 | 归属 | 依据 |
|---|---|---|
| 注解定义 + 扫描器 + schema 派生 + 注册期校验 | core | `tool` 包内 `Toolkit`；AgentScope / LangChain4j 同在核心库；实例作用域可测 |
| Spring 容器收集（bean 扫描 Toolkit） | integrations | 可选便利，非必需；用 Spring 的客户免手递；core 零 Spring 依赖不变 |
| 三 tier 的最终产物 `Tool` | 业务 | 框架翻译器，不管业务内容 |
| per-input 语义 | 仅 Tier ③ | 注解静态边界（§3.0 裁决 3） |
| MCP 进料口 | `integrations` | `tianshu-integrations/tianshu-mcp-client`（C2 安装，D54）；协议/传输/发现/适配全在隔离带，core 只收 `Tool` + 来源标记（9.1b 映射表为施工蓝本；D9 形态 3）；默认审批 D11，归属行 D10 |

## #4. `ExecutionPipeline`（单次调用六阶段）

### #4.1 阶段序（便宜在前—CC `toolExecution.ts` 判例，5.6b 校准）

```text
① lookup 注册表查名+别名回退 — 查不到 → 通用层文案回喂（不执行）
② schema 校验（JSON Schema） — 失败 → 三分类+remedy 回喂（不执行）
③ 语义判定（semantics(argsJson)） — 判定异常 → 按保守位处理（fail-closed）
④ gate（守门—M2 实装；M1 直通只入账） — deny → remedy 回喂（带出路）
⑤ execute（虚拟线程上阻塞执行） — 工具崩溃→FatalError（终止 Turn—M0 语义不变）
⑥ shape（结果塑形） — 超限 → 落盘 + 预览检索
```

**顺序的裁决（5.6b 偏差表：教学版“权限在校验前”已证伪）：** schema 校验免费且确定性，先便宜后贵；且语义判定/守门都要 `args` 已经 parse 完，`semantics(argsJson)` 无从判起。

**4.1b 执行形态终裁决：模板方法写死阶段序，不做 `executorList`（用户两轮追问的终稿）**

裁决共：六个阶段就是 `executeOnce()` 一个方法里的顺序调用段（编码规范 5.1 模板方法），**不建模为 `List<Executor>` 循环**。判据分两层：

1. 异构性判死统一接口：六阶段交换类型各异—①出 `Tool`、②出 parsed args、③出 `ToolSemantics`、④出 `GateDecision`、⑤出 `ToolResult`、⑥出塑形后 render，塞进统一 `PipelineContext` 意味着③号位取参数做④运行期强转—“把约束做成类型”（编码规范总纲）在第一行就丢了。CC 同款就是一个方法里的顺序代码块（`toolExecution.ts` `checkPermissionsAndCallTool`，不是列表）。
2. 阶段序是安全合同不是配置：`schema` 先于语义判定若可由装配重排，违反不报错—静默换序。六阶段属扩展性 × 永不开放区（`extensibility.md`），不是可组合中间件。

`executorList` 的两个合法归挡：同构短路的有序列表—模式本身是对的，位置错了：

| 宿主 | 主序 | 为什么 `executorList` 是对的 |
|---|---|---|
| M2 Gate 审批链路 | L1 规则调度→L2 置信度→L3 可逆分检→L4 人工，同签名 `(tool, args, semantics)->Decision` 短路 | 可组合。短路即设计语义—换图 62 附的本体 |
| M1 Hook 总线 | `onEvent` + order 有序列表，`fail-closed` | 横切需求的合法组合位（日志/审计/改参注入这类，不来横阶段序） |

一句话：**各做各事的同构阶段用 `executorList`，有类型交换的异构阶段用模板方法→六阶段守后者。Hook/审批链路守前者。真出现“execute 前后包一层”的需求，先问是不是 Hook 的活（M1 反正要上总线）。**

### #4.1c 管线形态终裁：纯函数化，入账归 Runtime（架构纪律审计修正②，2026-11-02）

`ExecutionPipeline` 不持有 `Ledger/Clock`—对照 `runtime.md` 合同：“Runtime 只拥有顺序、入账、异常路径三件事”，入账单点写在 Runtime。管线拿了 `Ledger` 即出现第二个账本写入者，且管线从此无法脱离账本测试（replay 可测性是编码规范 4.1 的地基）。

**形态：** 管线是纯决策件—入参 `(toolkit, gate, shaper, call)`（协作构件注入，管线自身零字段状态），返回 `sealed` 结果：

```java
/** 单次调用的管线终局。sealed 锁住“新增变体必须补 Runtime 入账”的编译期义务。 */
public sealed interface PipelineOutcome {
    record UnknownTool(String name, String remedy) implements PipelineOutcome {}
    record SchemaInvalid(String name, SchemaCheck check) implements PipelineOutcome {}
    record GateDenied(String name, GateDecision decision) implements PipelineOutcome {}
    record Executed(
        String name, ShapedResult result,
        ToolSemantics semantics, long elapsedMs,
        GateDecision decision
    ) implements PipelineOutcome {}
    record FatalCrash(String name, RuntimeException cause) implements PipelineOutcome {}
}
```

Runtime 对 outcome 做 **exhaustive switch** 逐变体入账（`tool/validated` / `gate/decided` / `tool/executed`）与回灌组装—`sealed` 保证 M2 新增变体时编译器强制 Runtime 补处理分支（类型锁往“新增阶段必须补入账”的不变式—扩展性纪律）。计时由 Runtime 的 `Clock` 在 `execute` 前后自记（`ElapsedMs` 进 `Executed` 变体），管线不注入时钟。

**M3-B 实况（D41-B10，2026-11-04）：** `Executed` 升六字段—`argsJson`（本次调用用参数原文；管线是唯一构造点，Runtime 不回捞请求）与 `decision`（④的真实裁决，由 `verdict/stage` 随 outcome 走）；`tool/executed.args` 随之升必填（schema v3）。轮末与崩溃冲刷两处统一入账，`args` 逐字不加工；PII 脱敏仍是 Q-C2 开放项。

一句话：**管线管“这次调用怎么收场”，Runtime 管“收场怎么入账”→入账单点不动摇。**

### #4.2 每阶段失败 = 回喂，不抛异常（错误即观察）

管线任何阶段失败都产出 `ToolResult.ok=false` 回喂下一轮（模型可见可自纠）。**唯一例外：⑤的工具崩溃（RuntimeException 逃出 `execute`）= FatalError 终止 Turn（M0 `executeCalls` 语义保留—`fail-closed`：工具契约外的崩溃不可信，不进模型上下文）。阶段产物以 `PipelineOutcome` 返还 Runtime，由 Runtime 入账（§4.1c—单写点纪律）。**

### #4.3 schema 校验的实装裁决（core 白名单内）

core 零 JSON Schema 库依赖（validator 库如 everit / org.everit 全是生态依赖，白名单只准 Jackson）—校验只做三分类子集：`required` 清单核对（missing）+ `properties` 未声明键核对（unexpected）+ 声明键的 `type` 核对（invalid-typed）。不做 full JSON Schema（`pattern` / `format` / `allOf` 等）—M1 工具参数不需要，full 校验按开放问题（Q-P2）。

## #5. 分组与调度（GroupPlanner+执行器—概念名 `ConcurrencyGroup` / `Barrier` 见总纲 §2.2）

### #5.1 问题与解（5.2b 三家同构）

模型一轮发 N 个调用：并行要乱序、上下文要顺序、兄弟间可能有隐式依赖—三约束互斥。解：**并发声明是契约的一部分（3.1 机器词汇），调度器只消费声明、模型看不见兄弟调用间的隐式依赖。只有工具自己能证明无依赖—所以 `concurrencySafe(argsJson)` 按输入判定，缺省 false。**

### #5.2 形态裁决：分组结构 M1 就位，真并发 M2 交付（Q-P1）

**件拆分（架构纪律审计修正④，2026-11-02）：`ConcurrencyGroup` 一个名字盖两件事—分组判定（M1 就位）与组执行（M1 串行）。类名承诺并发、名字说谎（读名字推理行为会得出错误结论—比不读更糟）。按真相拆：**

| 件 | 里程碑 | 职责 | 形态 |
|---|---|---|---|
| **GroupPlanner** | M1 | 模型序列调用列表→分组+屏障标记（§5.3 规则） | 纯函数，零副作用，分组规则直接单测 |
| **SerialCallExecutor** | M1 | 逐调用过管线，串行｜IO 站内实现（M2 已由并发执行器替换） | 串行 |
| 并发执行器（虚拟线程 `Fork-Join`） | M2（Q-P1 已交付，D51） | 组内并行、屏障独占、组级批 ask、模型序提交｜`AgentRuntime#executeGroup` 四相位（前置裁决—ask—执行—提交）；`GroupPlanner` 不动 | 并行 |

总纲 §2.2 的 `ConcurrencyGroup` / `Barrier` 词汇保留为概念名（分组产物类型 `Group` 的字段），类名不再用它承载“串行”的执行器概念与实现分账，名字各说各的真话。

**M1 只交付不并发：** `GroupPlanner` 按 §5.3 分组逻辑调用并写入 `Group` 标记，`SerialCallExecutor` 串行执行。`M1` 实际从未入 `barrier_wait` 占位序—屏障顺序由串行天然满足，以 `concurrencyGroup` 标记表达可分组即可；Q-P1 并发后由组边界结构性保证，同样不需要等待事件。

**Q-P1 已交付（2026-11-04，D51）：** 真并发执行器落在 `AgentRuntime` 的 [D] 站内 `executeGroup` 四相位，`GroupPlanner` 与分组规则等改动，三点合同：① 组级批量前置量—组内全部调用先按模型序上执行，执行方法是方向内闭环（4，D4 门禁 `CorePublicApiDTest` 保证 JDK21 并发类型不出现在 core 公开签名；② 顺序完成、模型序提交—等待全部兄弟结束后按模型序入队/回灌，阻塞屏障语义由组边界结构性保证；③ 语义判定写同线程—关闭（Q-P1b）。并发开启的入场证据链：M1 裁决要求“组内多调用 + 总耗时显著 > 最长单调用”的真实消费样本；本轮投产以注入先行交付机制，同 pilot 的时延收益仍待本校准（验收：机制已稳、收益未跑）。

裁决理由（与总纲）：M1 不经过真实消费写出的接口细节全是想象“同一条纪律”：M0 只有一个只读测试工具，M1 内 pilot 尚无一轮多调用且并行能省时间的消费样本—此时实现屏障/锁/调度顺序全是想象。结构先行（分组判定），行为按校准后才真实（与 7.5b 槽位同一条回路：Q-P1b 校准，机制制造合同）。M1 验收该“多工具同轮调用全经过结构测试”，真并发留 M2 随线（写互斥执行判定到一轮 §62）。

### #5.3 分组规则（冻结—GroupPlanner 的行为合同）

输入：模型序的调用列表 `[c1..cN]`，各自 `semantics(args).concurrencySafe()`

规则：连续的 `concurrencySafe` 调用成一组；遇到非安全调用，自成“屏障”

执行序（Q-P1）：并行组内虚拟线程并发；再屏障独占执行（前组全部结束后才开始）

提交序：一律模型序（缓冲乱序完成，按提交顺序回灌—会话日志权威性优先于执行时序）

### #5.4 级联取消（Q-P1 已定：不级联）

**写失败不级联取消兄弟调用（挽留 02 §2.4b 裁决，与 CC 的 Bash 级联分歧处：挽留 pilot 3-6 轮组任务里依赖判定交给模型—它看到第一个结果后才发下一个依赖调用；CC 的 Bash 级联是“链式依赖：`mkdir` 失败后续无意义”的长任务场景）。天枢框架立场：默认不级联取消。**

**Q-P1 并发下落地（D51）：** 并行组某个调用用 `FatalCrash` 时 **不取消已在执行的兄弟—执行器等待全部兄弟结束，先按模型序把已执行事实入账 `tool/executed`，再以撤销调用名收场 `tool/skipped`，最终该组视为不继续。理由：并发下“取消”只能作用于尚未开始的任务，而事实是兄弟可能已经跑完；取消语义会制造“跑了但没账”的黑洞，违反 append-only 哲学。级联作为可配置行为的位置仍在，但默认冻结为不级联。**

`task/aborted`：框架可为配置行为的位置仍在，但默认冻结为不级联。

## #6. 守门衔接（M2 的地基在 M1 里—总纲 §1D 安全横切表）

### #6.1 SPI 预留（M1 只立调用时序）

```java
public interface ToolGate {
    /** 每次调用 ④ 阶段被调；M2 安装裁决器，M1 默认实现=直通（只入账）。 */
    GateDecision check(Tool tool, String argsJson, ToolSemantics semantics);
}
```

`gate/asked` / `gate/decided` 事件的发射位在管线 ④ 阶段；账本 schema 已冻结这两个事件类型—M1 只入账 `gate/decided` 但 `rule/allow`（直通门），M2 才有真实裁决器。`AllowAllGate` 作为默认实现进 core（测试用），生产装配在 selection—不留隐式跳过路径（时序与事件固定，M2 换裁决器不改管线）。M1 直通门是显式的 `==`。

### #6.2 阶梯裁决的框架合同（挽留 02 实证校准，M2 实装）

便宜的先拦（L1 规则门免费→L2 置信度门函数→L3 可逆分检→L4 人工）—阶梯是 Gate 实现的内部结构，M2 防线组件 TRD 定义。本组件只冻结三条横切纪律（M2 必须遵守，管线侧立法）：

| 纪律 | 出处 |
|---|---|
| ① 审批缓存只存 pass 侧—deny 必须每次真判（数据状态可能变化；30 天频控窗口滚动，下轮计数已不同）；升级重试不重问（同 key 已确认的档位不二次弹窗） | 挽留 02 §2.3；Codex orchestrator |
| ② 驳回回退：同任务同任连拒 3 次→升级人工裁决（防误判锁死—门自身不能放大成循环卡死） | 挽留 02 §2.3；CC `delicTracking.ts` |
| ③ deny 永不抛异常，`remedy` 回喂模型—拒绝给出出路（可换方案），不作循环；挽留 02 §2.3；12.0b `fail-closed` 家族 | 挽留 02 §2.3 |

环境可逆性 E1-E4 与守门强度对偶（挽留 02 §2.5）：部署纪律—先审计环境哪些动作真不可逆、先改环境确定性防线；漏网也能恢复、损失上限被结构封死，剩下那一小撮才用量最严的守门。文档义务：框架不持有环境档案—`AutonomyLevel`（M2）消费业务申报的可错档位位置。这条是“体系归框架/内容归业务”的又一实例；对偶排布规律进 TRD、环境审计归业务表。

## #7. 结果塑形（三代全链路）

### #7.1 预览→落盘→预览检索校验（CC `toolResultStorage` + dsh spill 同构）

```text
render 预算 → 原样回灌
render 预算 → 全量落盘（账本关联文件）→ 预览回灌 → 预览末尾检索方法
```

失败反馈豁免（D57）：`ok=false` 不落盘、不换预览—四件合同要求“出路”必须原样到达模型，截断即失约；尺寸由业务与 Linter（§3.5）兜底。

预览检索校验（回环）：“完整结果已存【路径】，可用 read 工具带 `offset` / `limit` 分页查看”—不是“存了”就完了，错误消息又一次承担教学。

参数表跟本账（三本账同源：预算值/预览长度不拍死—初值 30k 预算/2k 预览，CC 判例），运行期从账本 `usage` 积累校准。

落盘事件归本账 `tool/executed` 事件关联，不另设存储—真相在账本不在旁路。

### #7.2 防自指（read 类工具特例）

Read 类工具（返回内容可能被再读取）→预算法外豁免 + 分页优先：工具自带 `offset` / `limit` 参数模型侧预算控制（description 里载明）。正常路径模型自己分页；预算只把“一把读全量”的异常路径立法：`ToolSemantics` 的判定器若标 `read` 类（`readOnly` 内容可再读），管线对其跳过落盘（防“read 落盘→指向文件→再 read”的自循环链）。备注位置 M2；施工注记：M1 无内置 read 工具，避免消费者自写。Javadoc 已留记，M2 工具面出现 read 类时执法。

### #7.4 工具清单的缓存纪律（D31—KV cache 对工具组织的约束）

> 用户问“工具的组织要遵循 kv cache—10.0.c.11 军规的 tools 面收口。”
> Q-Q4 定时对齐开关：网关不透出 cached_tokens（纯吞吐/延迟优化非实税）—军规仍立，动机是吞吐。M1 无痛点所以此纪律不扩施工。

| 纪律 | 落法 | 状态 |
|---|---|---|
| ① `#register` 后稳定前提：`tools` 数组在请求布局 `system` 后 messages 前（10.0.c.11），乱序/重排=前缀击穿（第 0 分歧字节起 KV 全作废） | Toolkit Javadoc 升格（注册顺序从实现细节升级为契约面） | ✅ 立法 |
| ② 运行期内工具集 `diff`：run 期间增删工具=击穿；动态卸载/新会话刷新 Toolkit（同时保护本版本 replay 语义） | 动态表真实现需求出现时立法（两级通知） | ✅ 立法 |
| ③ 轮间清单 diff 可见：每个轮次“账本要看得见”一轮间 `tools` 序列化 diff 非零 = 换 | `ToolkitStabilityTest` 钉死（同一 Toolkit 两次组装表校验稳定字节等—运气升为断言；PayloadKeys 执法同打法） | ✅ 执法 |
| ④ `deferred` 水位（工具多藏 schema）｜已排 M3 `ContextSource` 注入预算—清单水位属下文域 | M3 |
| ⑤ `cacheStats` 消费面 | 挂 Q-M6：网关命中不可见（Q-M4），我们能测的是“我们没设前缀”—命中率是网关的事，前稳定是我们的事 | M2 |

### #7.3 聚合预算（轮级池）

单条不超限但一轮 N 条合起来超预算。**初稿“按轮加总 N×单条预算降级”数学上不可达（单条全部 `max` 时轮总值 = N×max，降级路径 dead code—第二趟施工实测推翻原书案）：改为 ==独立注入的轮级池== `roundBudgetChars`（默认 2×单条预算，全构造可校准），轮内累计池把最大的块降级为预览+落盘（§5.6b 件五防呆二）。M1 随单轮执行同判（结构在，成本为零）。失败块不参与降级（D57）：预算只统计成功块，失败反馈是自组织通道，其“出路”不得被轮聚合切掉。**

**入账时序裁决（第二趟施工，2026-11-02）：** 轮聚合可能事后改写 `render` / `spillPath`—执行时即入账会记中间值，破坏“真相在版本”的裁决。`gate/decided` 按调用顺序即时入账（时序不变）；`tool/executed` 整批聚合后由 Runtime 冲刺→聚合后终值；`FatalCrash` 先冲刺已执行事实再崩溃（M0“已发生的事不因崩溃蒸发”保留）。

## #8. 接线合同（runtime [D] 站改造）

包结构已落位（2026-11-02 分层手术）：本组件代码分布为

- `io.tianshu.tool`（契约根：`Tool` / `ToolSemantics` / `ToolMethod` / `ToolParam` / `ToolCallRequest`）
- `tool.pipeline`（`ExecutionPipeline` + `PipelineOutcome` + `SchemaValidator`）
- `tool.schedule`（`GroupPlanner`）
- `tool.gate`（`ToolGate` / `GateDecision`）
- `tool.registry`（`Toolkit` + `ToolFactory`）
- `tool.shaping`（`ResultShaper` / `ShapedResult`）

同构（分层三件 4A.1 的首个完成样本）。跨包依赖两件稳：`ToolSemanticsImpl` 包私有锁定优先于 registry。

| 现状（M0） | M1 目标｜改动点 |
|---|---|
| `validateCalls`：args parse | 管线①②阶段（schema 三类）｜方法体替换为 `ExecutionPipeline` 调用 |
| `executeCalls`：for 循环串行 | 管线③–⑥阶段（语义判定/直通门/执行）｜同上 |
| `ToolResult(boolean, String)` | `record` 扩展（SPI 迁移） |
| `ToolSpec` 只 `name` / `schema` | 其 schema 白名单三段投影｜`Conversation.toRequest` 不变形状 |
| 事件 `tool/executed` 单薄 | `+value` 字段、`+concurrencyGroup` 标记｜`ledger.md` 两行记注 |
| 无 Gate 调用 | ④ 阶段 `AllowAllGate` 直通 + 入账｜管线内新增站 |
| `Map<String, Tool>` 构造遍 | `Toolkit` 注册册（三进料口）｜装配入口升级，`AgentRuntime` 收 `toolkit.tools()` |
| [D] 内联串行 | `GroupPlanner` + 组级并发执行器 + 管线 outcome switch 入账｜[D] 站实装（§4.1c / §5.2；M2 并发执行器替换串行执行器，Q-P1/D51） |

Runtime 仍是薄编排层（`runtime.md` 合同不变）：管线被 [D] 站调用，Runtime 不感知阶段细节，只消费终产物（回灌列表 + 入账指令）。

## #9. 开放问题

| # | 问题 | 状态 |
|---|---|---|
| Q-P1b | 语义判定定量重复执行 | 已关闭（Q-P1 施工，D51）：`ExecutionPipeline#adjudicate` 四重参数接收 `PlannedCall.semantics`，管线③不再重判—分组判定即管线判定。唯一重入是人类修改后 `args` 语义改变（改参可能改变语义，必须重判）。镜像条目 `runtime.md` 56A K1 同题关闭 |
| Q-P1 | 并发开启时点与级联取消 | 已关闭（2026-11-04，D51）：并发执行器交付—组级批量前置（ask 暂停组，D1 关闭）；虚拟线程执行（D4 门禁）、乱序完成+模型序提交、屏障结构性独占。真实 pilot 的时延收益仍待校准 |
| Q-P2 | `fail-closed` Schema 校验是否引入 `pattern` 等 | 已定（第一趟施工）：不引入—三分类子集 `SchemaValidator` 已交付，`missing` / `unexpected` / `invalid-typed` 分流清单；null args 类型这类重边界 |
| Q-P3 | `description` 的 args 动态构造 | 已关闭（CC `description(args)` 同构—按参数变化的教学文案）：M1 静态，何时需要动态？消费触发 |
| Q-P8 | `ToolCallContext` 调用环境—`ToolCallContext` 输入默认—`ctx` 多附 `attachments`（D29，2026-11-02 提前一个里程碑—dubbo attachments 等） | 契约已担保（agentId / sessionId / TaskLedger 只读一面—TaskContext 草图）；签名固化 `execute(call, ctx)` + `ToolGate.check(tool, call, ctx, semantics)`；M2 实现即插 |
| Q-P7 | 统一 tier—`schema` 派生的类型暴露面 | 已关闭：`String` / `int` / `long` / `boolean` / `double` / `float`（包装）一层 `record` 组件再一层，越界抛 `IllegalStateException` 带方法全名 |
| Q-P4 | 异步工具形态（Q12：start / 结果事件回送—SPI 签名预留） | 已实现默认开关：真实长工具出现再实装（业务侧） |
| Q-P5 | 错误消息四件的形状检查—Linter 组件是否强依赖 | 已已定（D57，M13）：三层分工—`ToolError` 结构类型保证四件套（四段非空白+固定标签）；`ErrorFeedbackLinter` 对合文本原样通过、对横串包装且原文保留、超长原因截断并标注；配套 `ErrorFeedbackContractTest` TCK 断言四类通用错误与 pilot 工具失败路径原生合规。`ResultShaper` 不截断失败反馈 |
| Q-P6 | 重放注入协议的录制夹具（Q14 第一件：录放双态 adapter 的夹具存稿 / 随机性固定） | 管线测试消费 `record/replay` 的定义判定器（07 TRD seam 判定器）｜M1 施工时 |

## #10. 测试合同（M1 验收）

验收判据全部为可测试（TCK 化—占位测试先立比完整更重要，编码规范诚实实验②）：

| # | 验收｜断言形态 |
|---|---|
| ① | 语义标志束 `fail-closed`：未声明工具的四个语义位全保守；声明异常按保守处理｜契约测试 |
| ② | `concurrencySafe` 按输入判定（`ls` 并行 / `rm` 独占—测试工具双参同判）｜行为测试 |
| ③ | 管线阶段序：schema 校验先于语义判定（构造 schema 失败 + 语义崩溃双工具，断言只报 schema 错）｜行为测试 |
| ④ | schema 三分类：`missing` / `unexpected` / `invalid-typed` 各自文案分清单｜契约测试 |
| ⑤ | 错误回馈四件合同（M13，D57）：(a) `ToolError` 四段非空白，`render` 恰含四个固定标签；(b) `ErrorFeedbackLinter` 对合文本原样通过、对横串包装且原文保留、超长原因截断并标注；(c) Runtime 校验失败与工具失败回灌文本全部四标签齐；(d) `ResultShaper` 不截断失败反馈，给聚合只筛成功块｜契约/行为测试 |
| ⑥ | 工具崩溃 = `FatalError` 终止 Turn（M0 语义回归）｜行为测试 |
| ⑦ | `value` / `render` 双份落：版本 `tool/executed` 双份落（value 全量、render 塑形后）；`value=null` 合法｜契约测试 |
| ⑧ | 塑形三代：超限→落盘文件存在可读 + 预览含检索指令；`read` 类豁免不自吞；一轮加总预算｜行为测试 |
| ⑨ | 分组结构：多调用同轮一并按并发安全标记一致、屏障调用后组重开；提交序恒模型序｜契约测试 |
| ⑩ | `gate` / `decider` 与回拨 TOOL 消息仍按模型序；`[alpha, beta, exclusive, gamma, delta]` 断言屏障调用的执行窗口晚于前两组；`concurrencyGroup=0/1/2/2/2`；组内两个 ASK 只有一条 `gate/decided`｜行为测试 |
| ⑪ | 直通门默认：`AllowAllGate` 每次执行｜行为测试 |
| ⑫ | 投影白名单：请求体 `tools` 数组只含 `name` / `description` / `parameters` 三键（防字段渗漏回归）｜契约测试 |
| ⑬ | 注解 tier：`@ToolMethod` 对注册派生—`schema` 正确（`record` 参数 `inputSchema` + `ToolParam` 缺 `description` 注册期抛 + 重名冲突注册期抛）｜契约测试 |
| ⑭ | 三 tier 汇流：同管线零差异—注解工具/工厂工具/接口工具走同一六阶段管线（各造一个同功能工具，管线事件序列全同）｜行为测试 |
| ⑮ | 静态标志注解：`@ToolMethod(readOnly=true, concurrencySafe=true)` 工具进并行组标记；不声明则保守组（`false` 同 MCP）｜行为测试 |
| ⑯ | 管线纯函数化：`ExecutionPipeline` 零 `Ledger` / `Clock` 注入、可脱离账本单测；`PipelineOutcome` sealed 五变体，Runtime exhaustive switch 入账（新增变体编译期强制补分支—契约测试）｜契约测试 |
| ⑰ | 语义束构造：库 grep 无位置布尔构造 `ToolSemantics`（只经静态工厂/命名连锁）；`Toolkit` 与 `ToolFactory` 同构，在 factory 包、`Toolkit` 只负责 import｜契约测试 |
| ⑱ | `value` 序列化单输出：`tier value=Object` 与 tier 返回值经同一路径序列化进输出（断言 `tool/executed` 的 value 字段两种来源同形）｜契约测试 |
| ⑲ | 真链路 smoke：内部网关上当模型多轮多工具调用走全管线（M0 smoke 的扩展—统一用 `/tmp` 一次性收纪律，CI 不依赖网关）｜行为测试 |
| ⑳ | 施工注记：单测面 D102–D107 已全编（125 测试）；① 的“三链”该组件编译期 + `ScriptedAdapter` 捕获断言成立（gateway 出站体为 OpenAI 方包装 `{"type":function;name,description,parameters}`；白名单在 function 子对象内）；② 待网关实测 | 人工验收 |

**M1 边界宣言（与 M0 同款）：** 并发并行（Q-P1）、M2 已交付、D51；Gate 裁决语义（M2 已交付）、`deferred` 工具水位（M3）、异步形态（Q-P4）、对账簿（业务侧）。

**D4 门禁（随 Q-P1 落地）：** `CorePublicApiDTest` 反射扫描 core 公开签名（含泛型实参/通配符上界/类型变量上界），`java.util.concurrent.*` 或 `java.lang.Thread*` 出现在公开执行器线程模型不改动方。验证红注：注入 `public static ExecutorService leak()` 实测红，删除后绿。

版本：0.1（2026-11）
上游：【总 TRD §2.2 工具域】（`../TRD.md`）、【§1D 安全合同】（`../TRD.md`）、【15.1b.2 职责分账】（`../15.1b framework_design_contract.md`），概念与边界以总纲为准，细节以本文档为准。
实证来源：第 5 章 b 系列（5.0b / 5.1b / 5.2b / 5.6b）三家源码锚点 + 校验锚 02 号 TRD（工具层与同一生产 pilot 第 3 份，L1 阶梯 / E1-E4 / 塑形 / remedy 文案库的直接出处）。
深度目标：读完本文档可以直接改写 `tianshu-core` 的 `tool` 包与 runtime 的 [D] 站改造。
