天工是一个接管公司业务流程的 MCP。你告诉 AI 要做成一件事，它通过天工操作公司内部系统，从开始做到结束：查配置、看日志、查数据库、跑用例、发消息、部署、处理文档，都可以由它自己完成。

天工给 AI 两样东西：

- **操作页面的能力**：AI 像人一样使用已登录的内部系统，打开页面、点击、输入、读取内容。
- **各站点的命令**：对已有工具的站点，AI 直接调用它的命令，不用一步步操作页面。

登录状态来自你本人的 Chrome，AI 在一个看不见的浏览器里操作，不占用你的 Chrome。


## 1. 整体结构

### 1.1 结构

```
用户的 Chrome
    ↑
一个保持的连接（建立时用户授权一次）
    ↑
浏览器服务（天工的一部分，全机器一个，常驻）
    ↑
拥有
    ↑
Playwright 控制的浏览器（没有界面）
    ↑
本机内部通信
    ├─ mcp 进程 A（会话 A 专用）
    ├─ mcp 进程 B（会话 B 专用）
    └─ mcp 进程 C（会话 C 专用）
    ↑             ↑             ↑
Claude Code    Claude Code    Claude Code
会话 A          会话 B          会话 C
```

### 1.2 各部分的职责

| 部分 | 数量 | 负责 | 不负责 |
| ---- | ---- | ---- | ---- |
| mcp 进程 | 每个 Claude Code 会话一个 | 向 AI 提供工具；参数校验；失败提示；整理返回结果 | 连接 Chrome；运行浏览器；持有登录凭据 |
| 浏览器服务 | 全机器一个 | 连接 Chrome 并保持连接；读取登录状态；运行浏览器；执行页面操作；按会话隔离 | 向 AI 提供工具；判断业务结果 |
| 用户的 Chrome | 一个 | 保持用户本人的登录状态 | 被 AI 操作 |

mcp 进程的启动方式：Claude Code 每开一个会话，就启动一个 mcp 进程；会话结束、进程退出。


```
Claude Code — MCP(stdio) — mcp 进程 — 本机 HTTP — 浏览器服务（全机器一个，常驻）
                                    ↓
                            Playwright 浏览器（没有界面）
                                    ↓
                        Chrome 扩展 —→ 你的 Chrome（只读取登录状态）
                                 （扩展主动连过来）
```


## 快速开始

```bash
bash scripts/install.sh        # 安装 + 注册到 Claude Code
bash scripts/install.sh --dry-run  # 只检查环境，不改动任何东西
bash scripts/uninstall.sh      # 卸载
```

安装后重启 Claude Code 会话（MCP 在新会话启动时连接），在新会话里输入 `/mcp`，应显示 `tiangong ✓ Connected`。

### 前置条件

- Node ≥ 20
- Chrome 正在运行，并且已在要访问的站点上登录

### 安装 Chrome 扩展（手动，一次）

Chrome 不允许脚本代为安装扩展，所以这一步要自己做：

1. 打开 `chrome://extensions/`，打开右上角的「开发者模式」
2. 点「加载已解压的扩展程序」，选择本目录下的 `extension/`
3. 点一下 Chrome 工具栏里的「天工」扩展图标，应显示「已连接到天工的浏览器服务」

扩展用来读取你 Chrome 里的登录状态。扩展暂时没有连接时（比如浏览器服务刚重启），天工会先等几秒让它自动重连；仍连不上就报错，不会去连 Chrome 的调试接口，也不会弹授权窗口。确实需要这条退路：`tiangong/config.json` 里写 `{"login":{"allowCdpFallback":true}}`，然后重启浏览器服务。

### 安装脚本做了什么

| 步骤 | 内容 |
| ---- | ---- |
| 1 | 检查 Node 版本 ≥ 20 |
| 2 | `npm ci` 安装依赖；检查 Playwright 的浏览器，没有就下载 |
| 3 | 检查 `extension/config.json` 里的扩展密钥，没有就生成（已有的不覆盖） |
| 4 | 把浏览器服务登记为启动项：登录后自动运行，退出后自动重启 |
| 5 | 注册到 Claude Code（`--scope user`，所有项目可见） |

第 4 步会重启正在运行的浏览器服务，之后扩展会自动重新连接。

## 怎么用

直接说就行，不需要触发词：

```
查一下 JSF 有哪些应用                          → jsf(command=apps)
查测试环境的 JMQ 主题                          → jmq-test(command=topics, args={"keyword":"test"})
打开泰山看某个接口的调用方                      → tiangong_open(site=taishan, page=jsf) → browser_observe
给 mtest.jdtest.net 的页面注入登录态并打开     → browser_navigate(session=xxx, action=open, url=...)
不确定哪个站点有部署相关的命令                  → tiangong_discover(keyword=部署)
不知道某个命令要传什么参数                      → 对应的站点工具传 _ref:true，只返回参数说明，不执行
```

### 会话（session）

浏览器工具都带一个 `session` 参数。同一个 `session` 名对应独立浏览器里的隔离上下文，不同会话之间互相看不到 Cookie 和页面。

第一次在某个会话里打开一个站点时，天工会自动读取你 Chrome 里这个站点的登录状态并写入该会话。同一个会话对同一个站点只注入一次。

一个会话里可以打开多个标签页。AI 的操作作用在当前标签页上；页面上的操作打开了新标签页时（比如点了一个在新标签页打开的链接），天工会自动切换到新标签页，并在返回里列出全部标签页。一个会话最多保留 10 个标签页。

## 不打扰正在使用的 Chrome

天工操作页面用的是没有界面的独立浏览器，不会在你的 Chrome 里打开标签页。读取登录状态时，扩展会在一个天工专用的 Chrome 窗口里打开站点，这个窗口在后台创建，不获取焦点。

## 工具一览

共 40 个工具：8 个固定工具，32 个站点工具。

### 固定工具

| 工具 | 用途 |
| ---- | ---- |
| `tiangong_discover` | 跨站搜索命令目录。不确定哪个站点有想要的命令时用 |
| `tiangong_open` | 打开京东内部中间件平台的页面，`site` + `page` 直达，不用手动拼网址 |
| `tiangong_doctor` | 健康检查：浏览器服务是否在运行、独立浏览器能否打开页面、Chrome 扩展是否已连接 |
| `browser_navigate` | 打开页面、关闭会话、后退、前进、刷新；管理会话里的标签页：列出（`tabs`）、新建（`newTab`）、切换（`switchTab`）、关闭（`closeTab`）；设置视口大小（`resize`） |
| `browser_observe` | 观察页面：可交互元素、正文、查找元素、控制台、网络请求、清空控制台和网络请求记录、截图（默认可视区域，`full_page:true` 截整个页面）、执行脚本读取状态 |
| `browser_act` | 操作页面：点击、输入、下拉选择、按键和松开一个键、上传、处理弹窗、滚动、拖拽、按坐标点、鼠标的按下移动和松开、填写整个表单、下载文件 |
| `browser_wait` | 等待条件：元素出现、文本出现、文本消失、一段时间、请求完成；下载文件用 `browser_act` 的 `download` 动作 |
| `browser_see` | 截图并描述页面外观。用于颜色、布局、遮挡这类读文本判断不了的问题 |

`browser_navigate` 不能接管你 Chrome 里已经打开的标签页，也不能把窗口切到前台，因为天工的浏览器没有界面。

**指定页面上的元素：** `browser_act` 用 `target` 参数指定要操作的元素，有四种写法：

| 写法 | 例子 | 什么时候用 |
| ---- | ---- | ---- |
| 元素引用 | `e12`、`f1e12` | 这是 `browser_observe` 返回的引用。页面上有多个同名元素时，用引用来区分 |
| 文字 | `"查询"` | 按文字查找，不限定元素的类型 |
| 类型加文字 | `button: 查询` | 知道元素的类型和文字时 |
| 选择器 | `#submit` | 元素没有出现在可交互元素列表里时，例如拖拽的区域 |

按文字查找时，如果在可交互元素列表里找不到，天工会再到整个页面上找光标是手形的元素。所以页面上不是按钮也不是链接的导航，也可以直接用它的文字点击，例如 `target:"电商保险"`。

**鼠标类动作：** 有四个动作直接操作鼠标，不经过页面元素：

| 动作 | 参数 | 用途 |
| ---- | ---- | ---- |
| `drag` | `target` 是起点，`to` 是终点 | 把一个元素拖到另一个元素上 |
| `clickAt` | `x`、`y` | 点击页面上的某个位置。坐标的原点在页面左上角，单位是像素 |
| `mouseDown`、`mouseMove`、`mouseUp` | `mouseMove` 需要 `x`、`y` | 按下、移动、松开鼠标。三个配合起来可以做拖拽，用于 `drag` 不起作用的页面 |

**填写整个表单：** 动作是 `fillForm`，参数 `fields` 是一个列表，每一项用 `target` 指定元素，用 `value` 给出要填的内容。勾选框的 `value` 填 `true` 或 `false`，下拉框填选项的文字。

**下载文件：** 动作是 `download`，用 `target` 指定触发下载的元素，例如导出按钮。天工会点击它，等下载完成后把文件保存到 `~/tiangong/downloads/`，并返回文件的完整路径。同名文件已经存在时在后面加序号，不覆盖已有的文件。

**后退会退到这一个空白页：** 每个会话最初都有一个空白页，打开的第一个页面排在它后面，在浏览历史里最前面。会到达这个空白页，页面上没有任何内容。再后退时，天工会说明没有可以后退到的页面。

### tiangong_open 页面速查

| 站点 | 可用 page | 参数 |
| ---- | ---- | ---- |
| `xingyun` | `home, app, appDeploy, appInstance, appLog, apps` | `app=应用名` |
| `ducc` | `home, ns` | `namespace=命名空间` |
| `ducc-test` | `home, ns` | `namespace=命名空间（测试站）` |
| `jmq-test` | `home, topic` | - |
| `taishan` | `home, jes, jsf, jmq, dongdal, dongjob, donginspect` | - |
| `jsf-test` | `home, interface` | `name=接口全名` |
| `r2` | `home, diffCreate, diffResult` | `taskId=回放任务 ID` |
| `dongjob` | `home, tasks` | `app=应用名, env=环境` |
| `joyspace` | `home, doc` | `docId=文档 ID` |
| `digger` | `home, app` | `app=应用名` |
| `starb` | `home, databases, clusters` | - |
| `phevos` | `home` | - |
| `easy-job-test` | `home, triggers, history` | `app=应用名` |
| `phevos-designer` | `home` | - |
| `bigdata, easybi, jdpan, easytrack, dongmonitor, pmp` | `home` | - |
| 其他任意站点 | 域名首页 | - |

`tiangong_open` 只负责打开页面，站点本身在天工里有没有工具是另一回事。例如 `jdpan`、`pmp` 可以用 `tiangong_open` 打开，但天工没有为它们提供站点工具。

### 站点工具（21 个站点，32 个工具）

每个站点一个读工具，有写命令的站点再加一个 `_write` 工具。



每个工具的命令列表和触发信号写在工具说明里，参数说明在调用时附带，也可以用 `_ref:true` 主动查询。命令的定义以 `adapters/` 下的代码为准。

**只开放测试环境的平台：** 行云、EasyJob、DeepTest 这三个平台都区分生产环境和测试环境。天工为每个平台提供测试站的工具，生产站的代码放在 `adapters/` 下，但没有开放给 AI：`xingyun`、`deeptest`。这三个目录里的代码没有在天工里运行过，启用之前需要先验证。

**暂时没有提供站点工具的平台：** `jdpan`、`dongjob`、`dongmonitor`、`logbook`、`pmp` 的命令还没有搬到天工里。

## 写命令的规则

- **天工对写命令一律要求确认。** 第一次调用写命令时不要传 `confirm`，这时不会执行，返回的是将要执行的内容和这条命令的说明。确认要执行后，在 `args` 里加上 `"confirm": true`，重新调用。确认和命令的其他参数放在同一层，写在 `args` 外面不生效。执行前 AI 应先向你说明这条命令会做什么。

  ```
  joyspace_write(command="edit", args={"doc-id": "...", "mode": "inspect"})            # 不执行，返回将要执行的内容
  joyspace_write(command="edit", args={"doc-id": "...", "mode": "inspect"}, "confirm": true)  # 执行
  ```

- **禁止名单里的命令，确认了也不执行。** 名单在各适配器目录下的 `deny-write.json`。目前名单是空的。原来名单里是 `joyspace` 的 `trash`（删除文档），这条命令已于 2026-12-08 停用。要禁止它，把它的命令名加进对应站点 `deny-write.json` 的 `deny` 列表，保存后生效，不需要重启。
- 确认是 AI 在调用时用参数表示的，不是你在弹窗上确认。它依赖 AI 遵守规则，不能阻止 AI 在第一次调用时就直接带上确认。

## 安全模型

- **登录凭据只在浏览器服务内部使用。** 从 Chrome 读取后直接写入独立浏览器的上下文，不写入磁盘，不传给 MCP 进程、不出现在 AI 看到的内容里。返回给 AI 的只有数量。
- **浏览器服务只接受带正确密钥的请求。** 密钥在服务启动时生成，保存在 `~/.tiangong/`，只有当前用户可读。这不是严密的安全边界：能以你的身份读取这个文件的程序都能调用服务。
- **你的 Chrome 只被读取。** 扩展的权限用于读取 Cookie 和站点存储，不修改任何内容。

## 目录结构

```
clients/mcp/        MCP 进程：向 AI 提供工具。不接触浏览器，也不接触登录凭据
  index.js          启动入口，工具定义，调用分发，健康检查
  metadata.js       命令清单：启动时向浏览器服务取
  executor.js       站点工具的执行：参数校验、结果整理
  gate.js           写命令的禁止名单
  client.js         与浏览器服务通信；服务没运行时把它启动起来
browser/            5 个浏览器工具
  tools.js          检查参数、调用浏览器服务、把结果整理成文字
  remedies.js      失败提示：AI 用错时，在返回里附上正确的做法
  see.js            browser_see：截图并交给看图模型
  see-description.js  browser_see 的工具说明
server/             浏览器服务（全机器一个，常驻）
  main.js           启动入口，处理请求
  sessions.js       按会话隔离的浏览器上下文；记录每个会话里的标签页和当前页面
  extension-bridge.js  与 Chrome 扩展的连接，通过它读取登录状态；连接状态用 Socket.IO 自带的心跳感知
  login.js          读取登录状态时统一的取舍规则（扩展优先，等待重连，调试接口按配置打开）
  config.js         运行配置（~/.tiangong/config.json，进程启动时读一次）
  inject.js         把登录状态写入一个会话
  page.js           页面操作：打开、观察、操作、等待、截图
  adapters.js       加载适配器，登记命令
  adapter-page.js   给适配器用的页面对象
  chrome.js         Chrome 调试接口的连接方式（仅在配置打开 login.allowCdpFallback 时才会用）
  secret.js         服务的密钥与端口文件
  util.js           内部共用的小工具
extension/          Chrome 扩展：读取登录状态
adapters/          适配器，一个目录对应一个站点，共 21 个目录
registry/          适配器登记命令和报错时用的模块，以及已停用站点的名单
scripts/           install.sh / uninstall.sh；另外有两个排查用的脚本
test/unit/         单元测试
test/verify/       端到端验证
paths.js           路径常量
```

## 运行验证

```bash
npm test                          # 单元测试
node test/verify/<名称>.js        # 端到端验证，逐个运行
```

| 验证 | 需要什么 |
| ---- | ---- |
| `server`、`mcp-process` | 不需要 Chrome，不需要网络。它们使用临时实例和临时目录 |
| `site-tools`、`adapters-load`、`browser-tools-remedies` | 正式服务在运行 |
| `browser-tools-local`、`browser-actions-new`、`browser-download`、`browser-tabs`、`browser-actions-batch3`、`browser-actions-batch4` | 正式服务在运行，以及临时目录 |
| `browser-tools-real` | 正式服务在运行，能访问被打开的站点 |
| `login-state-read`、`login-state-write` | 正式服务在运行，Chrome 扩展已连接，Chrome 里已登录目标站点 |
| `adapters-run` | 同上，并且能访问各内网站点 |
| `scripts/verify-stable-refs.mjs` | 正式服务在运行，Chrome 扩展已连接。它在真实页面上检查元素引用是否可靠。升级 Playwright 之后要运行一次 |

除了 `server` 和 `mcp-process`，其余验证都通过正式登记的浏览器服务运行，不使用 Chrome 的调试接口，不会弹授权窗口。`server` 和 `mcp-process` 要测试服务没运行、崩溃后恢复的情况。
