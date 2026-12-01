# 工具扩展与 Agent 系统

**本文引用的文件**

**本文引用的文件**   
- [toshllm/Sources/Chat/ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [toshllm/Sources/MCP/MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [toshllm/Sources/MCP/MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [toshllm/Sources/MCP/MCPStdioTransport.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift)
- [toshllm/Sources/MCP/MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- [toshllm/Sources/Chat/MathGrounding.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift)
- [toshllm/Sources/Chat/SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [toshllm/Sources/Chat/ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [toshllm/Sources/Chat/JavaScriptSandboxService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift)
- [toshllm/examples/extensions/clock/server.py](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py)
- [toshllm/examples/extensions/clock/extension.json](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/extension.json)
- [toshllm/examples/extensions/places/server.py](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py)
- [toshllm/examples/extensions/places/agent.py](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/agent.py)
- [toshllm/helpers/tosh-sympy/README.md](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/README.md)
- [toshllm/helpers/tosh-scientific/README.md](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/README.md)

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全特性](#性能与安全特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：编写第一个 MCP 工具与启用数值工具](#附录编写第一个-mcp-工具与启用数值工具)

## 引言

本文件系统阐述 ToshLLM 的工具扩展与 Agent 体系。Agent 不直接执行用户输入的自由代码，而是通过 `ChatToolsService` 统一发现、授权、调度、执行和呈现工具结果；数学类调用还由 `MathGrounding` 等钩子校验数字答案的来源，只允许将已验证的数值返回给最终自然语言答案。仓库中提供了四类扩展通道：

| 通道 | 目标 | 安全边界 | 典型能力 |
|---|---|---|---|
| MCP（Model Context Protocol） | 连接外部本地或远端工具服务器 | 重定向守卫、传输层请求超时、工作目录限定 | 文件、地图、知识库、API 封装等任意工具 |
| SymPy 符号数学 | 调用 Python 运行时中的符号计算模块 | 结构化操作参数，不在聊天窗口暴露 Shell 或自由 Python 执行 | 化简、求解、积分、导数、拉普拉斯变换、傅里叶变换等 |
| Scientific Tools 科学计算 | 调用 NumPy/SciPy 数值包装器 | 仅接受定义良好的数值结构和数组形状，不允许任意 Python 代码 | 矩阵运算、数值逼近、统计、信号处理 |
| JavaScript 沙箱 | 在受限 JS 环境中运行表达式 | 隔离宿主文件系统与网络访问 | 轻量数据格式转换、简单计算、JSON 处理 |

Agent 会先把工具清单合并到提示上下文中，让模型按需选择具体工具；对“是否需要数值工具”的判断则由设置开关与内置枚举共同控制。

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:105-137](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L105-L137)
- [toshllm/Sources/Chat/MathGrounding.swift:9-42](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L9-L42)

## 项目结构

工具相关实现分布在以下层次：

```mermaid
graph TB
    UI["界面层<br/>ChatToolViews / ToolPermissionCard"] --> Service["ChatToolsService<br/>统一工具调度"]
    Service --> Builtin["内置工具<br/>文件读写、Shell、JavaScript 沙箱"]
    Service --> Engine["本地引擎后端<br/>HTTP /tools 端点"]
    Engine --> SymPy["SymPy 符号数学"]
    Engine --> Scientific["Scientific Tools 数值计算"]
    Service --> MCP["ToshMCPService<br/>MCP 工具与服务目录"]
    MCP --> Browser["MCPBrowserView<br/>资源/Prompt 浏览"]
    MCP --> Transport["MCPOrigin + MCPStdioTransport"]
    MCP --> Web["WebSocket 远端服务器"]
    EngineHook["MathGrounding<br/>数字真实性钩子"] --> UI
    EngineHook --> SymPy
    EngineHook --> Scientific
```

**图示来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:105-137](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L105-L137)
- [toshllm/Sources/MCP/MCPService.swift:24-92](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L92)
- [toshllm/Sources/MCP/MCPStdioTransport.swift:19-51](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L19-L51)
- [toshllm/Sources/MCP/MCPOrigin.swift:9-53](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L9-L53)
- [toshllm/Sources/Chat/MathGrounding.swift:9-42](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L9-L42)

该结构中，“调度层”是 `ChatToolsService`，“协议层”是 MCP，“领域计算层”是 SymPy、Scientific 和 JavaScript 沙箱，“安全性层”则覆盖权限、重定向限制、工作目录和沙箱隔离。

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:20-137](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L20-L137)
- [toshllm/Sources/MCP/MCPService.swift:12-174](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L12-L174)

## 核心组件

### ChatToolsService：工具统一入口

`ChatToolsService` 承担以下职责：

1. **统一工具描述**：把本地后端、MCP 工具和扩展前缀工具映射为 `BuiltinToolInfo`，使不同来源的 tool definition、名称、是否写数据和上下文工作目录行为一致。
2. **权限判断**：维护每个工具的“始终允许”开关；bundled（内嵌）工具如 MapTool 和允许的数学工具可不二次询问权限。
3. **发现可用工具**：从本地引擎的 `/tools` 端点拉取列表，并按是否启用 SymPy、Scientific、MCP 或 extension 前缀进行过滤。
4. **执行工具**：发送 POST 请求，携带 `tool`、`params` 和可选 `x-tool-cwd` 工作目录头；支持普通结果、纯文本结果和流式 chunk。
5. **结果裁剪**：对可能占满对话上下文的工具输出应用字符上限，并保留尾部若干内容以便调试错误信息。
6. **统一序列化结果**：若工具返回 JSON 对象，则在展示前按键排序，保证下游比较和日志稳定。

关键数据模型：

| 类型 | 作用 | 重要字段/行为 |
|---|---|---|
| `BuiltinToolInfo` | 工具声明 | `displayName`、`name`、`writesData`、`usesCwd`、JSON definition、MCP server ID |
| `ToolExecutionResult` | 执行结果 | `content`、`isError`、`imageURIs` |
| `ToolResultLimit` | 结果上限 | 默认约两万字符；上下文接近满时可截短至两千字符 |
| `ToolResultStatus` | 异步任务语义 | 识别 accepted/pending 等状态，防止模型提前宣称任务完成 |

权限模型如下：

```mermaid
flowchart TD
    Start(["检查工具 '{name}'"]) --> CheckUserPerm{"用户配置始终允许？"}
    CheckUserPerm -->|是| Allowed["允许执行"]
    CheckUserPerm -->|否| CheckMap{"是否内置地图工具且无读写意图？"}
    CheckMap -->|是| Allowed
    CheckMap -->|否| CheckMath{"是否为捆绑数学工具且设置允许？"}
    CheckMath -->|是| Allowed
    CheckMath -->|否| Deny["需要授权或由上层决定是否隐藏"]
```

**图示来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:40-96](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L40-L96)

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:20-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L20-L287)

### MathGrounding：数字真实性钩子

`MathGrounding` 不是常规 HTTP 工具，而是 Agent 流程中的决策钩子。它负责：

- 收集本轮中所有“数学工具调用”及其成功结果。
- 解析这些调用的结构化 reply，包括工具名、操作名、输入、精确性标记和结果字段。
- 从最终回答中提取数字和常用数学常量。
- 判断这些数字和常量是否来自用户消息或经工具验证的结果。
- 如果存在未验证的数字或常量，决定是让 Agent 重试、直接生成“已验证结果摘要”，还是结束本轮。

这保证了 LLM 不能在工具之外自行构造数值答案；它必须基于工具返回的值陈述近似值，说明无法验证的部分，而不能凭空写出常数、公式或中间步骤。

**章节来源**
- [toshllm/Sources/Chat/MathGrounding.swift:9-195](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L9-L195)
- [toshllm/Sources/Chat/MathGrounding.swift:196-304](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L196-L304)

## 架构总览

Agent 与工具之间的主要交互可归纳为两条路径：

1. **内置计算工具路径**：Agent 调用本地引擎的 `/tools` 端点，该端点转发到文件工具、Shell、JavaScript 沙箱、SymPy、Scientific Tools 等。
2. **MCP 外部工具路径**：Agent 通过 `ToshMCPService` 发起 MCP JSON-RPC 方法调用，使用 stdio 或 WebSocket 与外部服务通信。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Agent as "Agent 对话流程"
    participant Hooks as "MathGrounding"
    participant Dispatch as "ChatToolsService"
    participant Engine as "本地引擎 /tools"
    participant Python as "SymPy / Scientific Python 运行时"
    participant JS as "JavaScript 沙箱"
    participant MCP as "ToshMCPService"
    participant Server as "外部 MCP 服务器"

    User->>Agent: "提出包含数值或外部资源的问题"
    Agent->>Hooks: "判断是否触发数学验证"
    Hooks-->>Agent: "需要工具计算 或 提供待验证值"
    Agent->>Dispatch: "选择工具并准备参数"
    alt 内置计算工具
        Dispatch->>Engine: "POST /tools"
        alt 符号数学
            Engine->>Python: "调用结构化 SymPy 操作"
            Python-->>Engine: "结构化结果"
        else 数值科学计算
            Engine->>Python: "调用受约束的 SciPy/NumPy 操作"
            Python-->>Engine: "数值结果"
        else JavaScript 沙箱
            Engine->>JS: "受限表达式执行"
            JS-->>Engine: "结果或错误"
        end
        Engine-->>Agent: "统一 ToolExecutionResult"
    else MCP 外部工具
        Agent->>MCP: "tools/call(name, arguments)"
        MCP->>Server: "MCP JSON-RPC tools/call"
        Server-->>MCP: "text/binary/resource/images"
        MCP-->>Agent: "文本+图像 URI 的统一结果"
    end
    Agent->>Hooks: "根据工具结果改写或终结答案"
    Hooks-->>User: "以工具验证过的值给出最终答案"
```

**图示来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:139-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L139-L287)
- [toshllm/Sources/MCP/MCPService.swift:24-92](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L92)
- [toshllm/Sources/Chat/MathGrounding.swift:99-181](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L99-L181)

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:105-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L105-L287)
- [toshllm/Sources/MCP/MCPService.swift:24-174](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L174)
- [toshllm/Sources/Chat/MathGrounding.swift:99-195](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L99-L195)

## 详细组件分析

### MCP 工具系统：MCPService、MCPOrigin、MCPStdioTransport、MCPBrowserView

#### MCPService 的职责

`ToshMCPService` 是一个 actor，集中管理已启用且不与引擎共享的 MCP 服务器会话。其核心能力包括：

- **发现 MCP 工具**：遍历存储的服务器，建立连接后调用 `tools/list`，并把远程工具的 `inputSchema` 映射成统一的 function definition。
- **调用 MCP 工具**：通过 `tools/call` 发起调用，把 text、resource、data、resource_link 等内容转成统一文本内容，并提取 Base64 图像为独立 URI。
- **编目外部资源**：调用 `resources/list`、`resources/templates/list`、`prompts/list`，供 `MCPBrowserView` 展示。
- **读取资源与模板**：通过 `resources/read` 取得附件文本；通过 uriTemplate 展开参数后读取。
- **读取 Prompt**：通过 `prompts/get` 拼接消息，再插入聊天。
- **断开会话**：终止 stdio 进程、取消 WebSocket 和旧版 SSE 监听。

```mermaid
classDiagram
    class ToshMCPService {
        +discoverTools() "[BuiltinToolInfo]"
        +call(serverID,name,arguments) "ToolExecutionResult"
        +catalog() "MCPCatalog"
        +readResource(resource) "ChatAttachment"
        +readTemplate(template,arguments) "ChatAttachment"
        +getPrompt(prompt,arguments) "String"
        +disconnect(serverID) "void"
    }
    class MCPServer {
        +id
        +name
        +enabled
        +workingDirectory
    }
    class MCPResourceItem
    class MCPPromptItem
    class MCPResourceTemplateItem

    ToshMCPService --> MCPServer : "管理会话"
    ToshMCPService --> MCPResourceItem : "读取"
    ToshMCPService --> MCPPromptItem : "读取 Prompt"
    ToshMCPService --> MCPResourceTemplateItem : "展开模板"
```

**图示来源**
- [toshllm/Sources/MCP/MCPService.swift:24-174](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L174)

#### 标准 I/O 传输与重定向守卫

`MCPStdioTransport` 用于启动本地 MCP 服务器进程，并通过管道逐行接收 JSON-RPC 消息：

- 根据 MCPServer 配置查找可执行命令，补充常见 Homebrew/本地安装路径。
- 注入 PATH、环境变量和工作目录。
- 使用非阻塞读取循环解析换行分隔的 JSON。
- 为每个请求设置截止时间，并在超时或取消时向服务端发送 `notifications/cancelled`。
- 如果进程关闭或服务端报错，统一传播错误。

`MCPOrigin` 和 `MCPRedirectGuard` 负责阻止 MCP 服务将后续请求重定向到其他主机或带凭据的地址，从而避免跨域泄露 Authorization 头部或请求体。

```mermaid
flowchart TD
    Configure["配置服务器命令与工作目录"] --> Launch["启动进程并注入 PATH、环境变量"]
    Launch --> ReadStdout["读取 stdout JSON 行"]
    Launch --> ReadStderr["读取 stderr 调试信息"]
    ReadStdout --> Parse{"JSON-RPC 响应？"}
    Parse -->|有 id| Resolve["完成等待的请求"]
    Parse -->|通知| Ignore["忽略无 id 的通知"]
    Resolve --> Timeout{"超过截止时间？"}
    Timeout -->|是| Cancel["发送取消通知并抛错"]
    Timeout -->|否| Continue["继续读入下一个消息"]
```

**图示来源**
- [toshllm/Sources/MCP/MCPStdioTransport.swift:19-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L19-L200)
- [toshllm/Sources/MCP/MCPOrigin.swift:9-53](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L9-L53)

#### MCPBrowserView：外部工具服务器的交互式资源入口

`MCPBrowserView` 是面向用户的 MCP 内容浏览器，用来连接 `ToshMCPService.shared.catalog()`，展示三类内容：

| 类别 | 用途 |
|---|---|
| 资源 | 从 MCP 服务器的资源 URI 读取文件、日志、配置或结构化数据 |
| 模板 | 用参数填充 `uriTemplate` 后读取对应资源 |
| Prompt | 向模型注入一段标准化的 Prompt 消息 |

它支持搜索、重复添加已附加资源、加载状态和错误视图，适合调试新开发的 MCP 工具所暴露的资源和 Prompt。

**章节来源**
- [toshllm/Sources/MCP/MCPBrowserView.swift:9-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L9-L200)

**章节来源**
- [toshllm/Sources/MCP/MCPService.swift:24-174](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L174)
- [toshllm/Sources/MCP/MCPOrigin.swift:9-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L9-L63)
- [toshllm/Sources/MCP/MCPStdioTransport.swift:19-235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L19-L235)
- [toshllm/Sources/MCP/MCPBrowserView.swift:9-264](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L9-L264)

### SymPy 符号数学工具

SymPy 工具属于“内置计算工具”路径。它在帮助库 `helpers/tosh-sympy` 中以 Python 服务形式提供，但不会把 Python 解释器或自由 Shell 暴露在聊天中。Agent 只能调用由 schema 定义的符号数学操作，例如：

- 化简表达式
- 解方程或不等式
- 求定积分或不定积分
- 求导数
- 计算拉普拉斯变换
- 计算傅里叶变换

这些操作通过结构化参数传入，而不是让用户编写 Python 代码。对于未能得到封闭形式的情况，助手应区分“近似数值结果”和“未计算的表达式”。

权限方面，`ChatToolsService.isAlwaysAllowed` 会在开启“允许数学工具”设置后放行由数学工具枚举识别的工具；同时 `isTool` 用于在 `/tools` 返回列表中筛选 SymPy 工具。

**章节来源**
- [toshllm/Sources/Chat/SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [toshllm/helpers/tosh-sympy/README.md](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/README.md)
- [toshllm/Sources/Chat/ChatToolsService.swift:58-117](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L58-L117)

### Scientific Tools 数值计算工具

Scientific Tools 对 NumPy/SciPy 进行包装，也位于 Python 运行时代码中。它的重点是**数值计算**，而不是让 Agent 编写任意 Python。Agent 应传递结构化操作、数组形状和数据，而不是一串脚本。

这类工具通常用于：

- 向量与矩阵运算
- 线性代数与数值优化
- 统计分布与估计
- 信号处理和频谱分析
- 插值和数值积分

由于结果可能是数组或矩阵，UI 层会将其序列化为可读文本，必要时配合图像 URI 呈现可视化结果。

**章节来源**
- [toshllm/Sources/Chat/ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [toshllm/helpers/tosh-scientific/README.md](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/README.md)
- [toshllm/Sources/Chat/ChatToolsService.swift:58-117](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L58-L117)

### JavaScript 沙箱

JavaScript 沙箱由 `JavaScriptSandboxService` 表示。按照 Agent 工具设计原则，它是一个受限执行环境：

- 不应直接暴露宿主文件系统 API；
- 不应直接发起不受控的网络请求；
- 更适合处理 JSON、字符串、表格数据的局部转换和简单计算；
- 更复杂的文件 IO、爬虫、数据库访问应交给 MCP 工具。

因此，当用户需求涉及文件读取、网页抓取或系统调用时，应优先使用 MCP，而不是强制把危险能力放入沙箱。

**章节来源**
- [toshllm/Sources/Chat/JavaScriptSandboxService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift)

### 工具声明 Schema 与统一表示

`ChatToolsService` 并不重新发明 MCP 的 inputSchema；它对不同来源做了归一化处理：

| 来源 | Schema 承载方式 |
|---|---|
| 本地引擎工具 | `/tools` 返回的 function definition |
| MCP 远程工具 | `tools/list` 的 `inputSchema`，缺失时使用最小 object schema |
| 用户手动注册扩展 | 由 extension 前缀匹配参与过滤，最终仍回到引擎的工具描述 |

对于 `BuiltinToolInfo`，统一字段包括：

| 字段 | 含义 |
|---|---|
| `displayName` | 对用户的友好名称 |
| `name` | 实际可调用工具名 |
| `definitionData` | 序列化的 OpenAI-style function definition |
| `writesData` | 工具是否具有写入或副作用 |
| `usesCwd` | 工具声明是否相对上下文工作目录执行 |
| `mcpServerID` | MCP 工具所属服务器标识 |
| `remoteName` | 原始远程工具名称，便于溯源 |

注意：**真正决定是否允许执行的并非 schema 本身，而是权限配置、内置白名单、数学工具开关和 Agent/扩展前缀过滤器。**

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:20-47](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L20-L47)
- [toshllm/Sources/MCP/MCPService.swift:35-66](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L35-L66)

## 依赖关系分析

### Agent、ChatToolsService 与三类工具的关系

```mermaid
graph LR
    Agent["Agent"] --> CT["ChatToolsService"]
    CT --> EN["本地引擎 /tools"]
    EN --> SY["SymPy 符号数学"]
    EN --> SC["Scientific Tools 数值计算"]
    EN --> JS["JavaScript 沙箱"]
    Agent --> MS["ToshMCPService"]
    MS --> MT["MCP 传输<br/>stdio / WebSocket"]
    MS --> EB["外部 MCP 工具服务器"]
    MG["MathGrounding"] --> Agent
```

**图示来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:105-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L105-L287)
- [toshllm/Sources/MCP/MCPService.swift:24-92](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L92)
- [toshllm/Sources/MCP/MCPStdioTransport.swift:19-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L19-L200)
- [toshllm/Sources/Chat/MathGrounding.swift:99-195](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L99-L195)

### 组件耦合说明

| 组件 | 被谁依赖 | 耦合方向 |
|---|---|---|
| `ChatToolsService` | Agent、权限卡片、工具展示卡片 | 向上抽象多种工具；向下依赖引擎 `/tools` |
| `ToshMCPService` | MCPBrowserView、Agent | 与 MCPServerStore 和两种传输解耦 |
| `MCPStdioTransport` | ToshMCPService | 只关心 MCP JSON-RPC 语义和进程生命周期 |
| `MCPOrigin` | ToshMCPService、网络任务委托 | 只实现原地址判定与跳转拒绝 |
| `MathGrounding` | Agent 流程 | 读取消息中的工具调用及结果，不改写工具实现 |

没有明显的循环依赖：工具协议在 MCP 层，通用调度在 ChatToolsService 层，业务钩子在 MathGrounding 层。

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:105-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L105-L287)
- [toshllm/Sources/MCP/MCPService.swift:24-174](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L174)
- [toshllm/Sources/MCP/MCPStdioTransport.swift:19-235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L19-L235)
- [toshllm/Sources/MCP/MCPOrigin.swift:9-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L9-L63)
- [toshllm/Sources/Chat/MathGrounding.swift:99-195](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L99-L195)

## 性能与安全特性

### 结果大小与上下文预算

`ChatToolsService.ToolResultLimit` 提供两类上限：

| 场景 | 默认限制 | 目的 |
|---|---:|---|
| 普通工具结果 | 约 20,000 字符 | 防止一个文件或网页占满上下文 |
| 上下文几乎满时的缩短 | 约 2,000 字符 | 保留开头和末尾片段，保留错误线索 |

截断策略保留前 `limit - tail` 字符，并附加省略信息与尾部 `tail = limit / 4` 字符。

此外，`ToolResultStatus` 对接受但未完成的异步任务提供特殊语义：当工具返回的字段指示 pending/accepted/queued/running 等状态时，模型不应宣称已完成。

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:48-104](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L48-L104)

### 超时与取消

| 位置 | 机制 |
|---|---|
| MCP Stdio | 每次请求可配截止时间，默认不小于 5 秒；超时会关闭 Waiting 条目并尝试向服务端发送取消通知 |
| 流式工具 | 迭代每条 SSE 风格 `data:` 行；若状态码失败，最多收集最多 1,000 字符错误细节抛出 `ChatToolsError.server` |
| 本地工具请求 | 统一通过 `URLSession.shared.data(for:)` 调用，失败时走统一响应校验 |
| MCP 远端重定向 | 自定义 delegate 拒绝离开原点的 3xx 重定向，并将“被拒绝重定向”作为错误上报 |

### 认证与边界

- 内置工具调用使用本地回环地址与可选 `Authorization: Bearer <activeAPIKey>`。
- MCP 标准 I/O 传输明确设置 `PATH`，追加常用二进制路径，避免 GUI 应用环境下找不到外部命令。
- MCP 传输将服务器当前目录设置为 `server.workingDirectory`，而非任意的模型猜测值。
- 外部工具通过 MCP 服务暴露资源与 Prompt，而不是直接开放完整文件系统。

**章节来源**
- [toshllm/Sources/Chat/ChatToolsService.swift:226-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L226-L287)
- [toshllm/Sources/MCP/MCPStdioTransport.swift:35-75](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L35-L75)
- [toshllm/Sources/MCP/MCPOrigin.swift:9-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L9-L63)

## 故障排查指南

### 现象：MCP 工具出现在列表中但不能执行

排查顺序：

1. 检查 MCP 服务器是否启用且未被设为“与引擎共享”。
2. 确认 `tools/list` 能正常返回工具数组。
3. 查看 MCP 传输是否正确启动，尤其是标准 I/O 模式下是否缺少 PATH 或可执行文件。
4. 若使用 HTTPS/WSS，确认重定向未被 `MCPOrigin` 拒绝。

相关定位代码：
- 工具发现过滤：[toshllm/Sources/MCP/MCPService.swift:24-43](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L24-L43)
- 工具调用映射：[toshllm/Sources/MCP/MCPService.swift:72-92](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L72-L92)
- 进程启动与环境：[toshllm/Sources/MCP/MCPStdioTransport.swift:35-75](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L35-L75)
- 重定向守卫：[toshllm/Sources/MCP/MCPOrigin.swift:29-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L29-L63)

### 现象：工具返回很长，导致对话卡顿

`ChatToolsService` 会对非空结果做截断，但大量二进制资源、Base64 图片和长网页仍会消耗 Token。建议：

- 优先让工具返回摘要链接或资源 URI，而不是全文 Base64。
- 使用 `MCPBrowserView` 读取资源附件，而不是让所有资源直接进入 prompt。
- 调整 `SettingsKeys.toolResultLimit` 降低默认上限。

相关定位代码：
- 结果截断逻辑：[toshllm/Sources/Chat/ChatToolsService.swift:48-75](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L48-L75)
- MCP 图像与二进制资源转文本：[toshllm/Sources/MCP/MCPService.swift:78-108](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L78-L108)

### 现象：数学问题给出了未在工具中计算出的数值

这是 `MathGrounding` 正在发挥作用的表现。Agent 不应直接信任 LLM 记忆中的数字；应：

1. 先调用合适的数学工具获得结构化结果。
2. 让 `MathGrounding` 检测最终答案中新出现的数字或常量。
3. 如果检测到未验证值，让模型重写答案或删除未验证部分；必要时再次调用工具。
4. 若所有数学工具被拒绝或结果为空，显示“已通过工具验证的内容 + 未完成部分”的安全摘要。

相关定位代码：
- 合法数学结果收集：[toshllm/Sources/Chat/MathGrounding.swift:12-42](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L12-L42)
- 未验证值判断与重试决策：[toshllm/Sources/Chat/MathGrounding.swift:99-181](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L99-L181)
- 数字解析与恒等号匹配：[toshllm/Sources/Chat/MathGrounding.swift:196-270](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L196-L270)

### 现象：JavaScript 沙箱无法访问文件或网页

这是预期安全行为。应将此类需求迁移到 MCP 工具或安全的后端服务，而不是扩大沙箱权限。

**章节来源**
- [toshllm/Sources/Chat/MathGrounding.swift:99-181](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L99-L181)
- [toshllm/Sources/Chat/ChatToolsService.swift:48-104](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L48-L104)
- [toshllm/Sources/MCP/MCPService.swift:78-108](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L78-L108)
- [toshllm/Sources/MCP/MCPStdioTransport.swift:35-75](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L35-L75)
- [toshllm/Sources/MCP/MCPOrigin.swift:29-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L29-L63)

## 结论

ToshLLM 的扩展系统与 Agent 设计遵循“协议统一、执行受限、结果可审计”的原则：

- `ChatToolsService` 隐藏了四种工具源的具体差异，把函数定义、权限和执行接口统一化。
- MCP 提供通用工具协议和强边界；`MCPOrigin` 和 `MCPStdioTransport` 防止越界重定向、保证进程生命周期和超时控制。
- SymPy 与 Scientific Tools 分别聚焦符号数学和数值计算，通过 Python 运行时提供可靠计算，但不暴露自由 Shell。
- JavaScript 沙箱仅提供有限脚本环境，复杂系统集成应交给 MCP。
- `MathGrounding` 把最终答案中的数字与 LLM 记忆隔离开，确保数值可追溯到用户输入或经过工具验证的结果。

这种分层既允许工程师扩展任意外部工具，又能避免让 Agent 获得不受控制的文件系统、网络或进程权限。

## 附录：编写第一个 MCP 工具与启用数值工具

### 开发第一个 MCP 工具

推荐使用 `examples/extensions/clock/server.py` 和 `examples/extensions/places/server.py` 作为参考。它们展示了 MCP 工具服务器如何：

- 导出工具元数据，包括名称、描述和 `inputSchema`。
- 处理 `tools/call` 请求。
- 返回 text、binary resource、resource_link 等 MCP 内容类型。
- 如需对外展示资源或 Prompt，可同时实现 `resources/list` 和 `prompts/list`。

建议开发流程：

1. 用 Python 或其他语言实现 MCP 服务器，使其遵循 MCP JSON-RPC。
2. 先在 `MCPBrowserView` 中测试 `resources/list` 与 `prompts/list`。
3. 再通过工具清单看到 `tools/list` 返回的自定义工具。
4. 在聊天中使用代理或人工点击资源/Prompt 进行端到端验证。

仓库示例路径：

- [toshllm/examples/extensions/clock/server.py](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py)
- [toshllm/examples/extensions/clock/extension.json](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/extension.json)
- [toshllm/examples/extensions/places/server.py](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py)
- [toshllm/examples/extensions/places/agent.py](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/agent.py)

这些示例重点说明的是：如何在外部服务中定义 MCP 能力的 metadata，以及如何把结果组织成 MCP 能够安全返回的数据结构。

### 启用 SymPy 与 Scientific 工具

这两个工具不是通过在聊天中输入 Python 代码启用的，而是：

1. 确保辅助 Python 运行时和依赖已正确安装。
2. 在设置中打开对应的数学工具开关。
3. 让 `ChatToolsService.listEnabled` 在本地引擎工具列表中发现并启用相应工具。
4. 对于 SymPy，优先选择能提供封闭形式的查询；若 SymPy 无法返回精确形式，应关注“无封闭形式”的处理提示。
5. 对于 Scientific Tools，使用结构化数值参数传递数组与形状，而不要传递任意脚本。

参考源码与文档路径：

- [toshllm/Sources/Chat/SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [toshllm/Sources/Chat/ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [toshllm/helpers/tosh-sympy/README.md](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/README.md)
- [toshllm/helpers/tosh-scientific/README.md](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/README.md)

### 工具开发与最佳实践清单

| 项目 | 建议 |
|---|---|
| 工具 Schema | 显式定义 inputSchema，不要假设模型会自动填充必填参数 |
| 副作用工具 | 将 `writesData` 设为 true，避免模糊行为 |
| 长时间任务 | 返回 pending 语义并明确告知模型“尚未完成” |
| 大结果 | 返回摘要、URI 或分页引用，避免全部 Base64 进入 prompt |
| 文件/网络访问 | 优先 MCP；JavaScript 沙箱只做受限数据处理 |
| 数学答案 | 只在工具返回已验证数值时使用；不伪造精度或常量 |
| 外部服务器地址 | 不要把敏感凭据放入公开公告 URL，否则会被 `MCPOrigin` 拒绝 |