# MCP 工具协议与外部服务

**本文引用的文件**

**本文引用的文件**   
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [ChatNative.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift)
- [MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- [MCPSettingsView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift)
- [MCPStdioTransportTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPStdioTransportTests.swift)
- [MCPRemoteOriginTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPRemoteOriginTests.swift)
- [extensions.md](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md)
- [mcp.d.ts](https://github.com/Bemly/llama.cpp/blob/6a6de2cd34a5244916a8032b5d830eaaf0fd4c49/ui/apps/chat/src/lib/types/mcp.d.ts)

## 目录
1. [简介](#简介)
2. [项目结构与定位](#项目结构与定位)
3. [核心组件概览](#核心组件概览)
4. [系统架构总览](#系统架构总览)
5. [关键组件详细分析](#关键组件详细分析)
6. [依赖关系分析](#依赖关系分析)
7. [MCP 工具声明与调用契约](#mcp-工具声明与调用契约)
8. [启动流程与环境配置](#启动流程与环境配置)
9. [传输层：标准输入输出与 WebSocket](#传输层标准输入输出与-websocket)
10. [工具发现与合并策略](#工具发现与合并策略)
11. [调用语义与异步处理](#调用语义与异步处理)
12. [安全边界与权限模型](#安全边界与权限模型)
13. [调试指南](#调试指南)
14. [示例链路](#示例链路)
15. [故障排查](#故障排查)
16. [性能考量](#性能考量)
17. [结论](#结论)

## 简介
本文档面向 `with-toshllm` 仓库中的 MCP（Model Context Protocol）集成实现，重点解释以下问题：
- `MCPService` 如何作为本地客户端的生命周期管理器，统一管理多个 MCP 来源。
- Stdio、WebSocket 和浏览器手动注册等接入方式如何进入统一能力池。
- `MCPOrigin`（内置扩展、远程 MCP、外部来源）如何影响工具发现、权限提示和安全隔离。
- 工具声明字段、调用消息结构、结果返回格式、错误类型以及版本兼容策略。
- 扩展扫描顺序、进程环境、工作目录、超时和资源限制的实际约束。
- 在聊天界面中从“定义扩展”到“聊天中调用工具”的完整流程。

本文将使用仓库已有的类名和术语，包括 `MCPSource`、`ToolCall`、`MCPOrigin`、`MCPService`、`MCPStdioTransport` 和 `ChatToolsService`。

## 项目结构与定位
MCP 相关逻辑位于 macOS 桌面应用中，主要分布在以下三个位置：

| 区域 | 职责 | 说明 |
|---|---|---|
| `Sources/MCP` | MCP 客户端生命周期、来源管理和安全来源分类 | 包含 `MCPService`、`MCPOrigin`、`MCPBrowserView`、`MCPSettingsView` 等 Swift 代码。 |
| `Sources/Chat` | 聊天侧的工具发现与服务协作 | 通过 `ChatToolsService` 把 MCP 工具注册到聊天工具集中。 |
| `examples/extensions` | 官方提供的 MCP 扩展样例 | `places` 和 `clock` 示例展示 Python 扩展、扩展清单和服务入口。 |

```mermaid
graph TB
    subgraph "ToshLLM 应用"
        Chat["ChatToolsService<br/>聊天工具服务"]
        MCPService["MCPService<br/>MCP 来源生命周期管理"]
        MCPOrigin["MCPOrigin<br/>来源分类与安全边界"]
        Browser["MCPBrowserView<br/>手动注册入口"]
        Settings["MCPSettingsView<br/>设置与远程 MCP 配置"]
    end

    subgraph "外部进程"
        PyServer["Python MCP 服务器<br/>server.py"]
        Stdio["JSON-RPC over stdio 管道"]
        Websocket["WebSocket 通道"]
    end

    Chat --> MCPService
    MCPService --> MCPOrigin
    Browser --> MCPService
    Settings --> MCPService
    MCPService --> PyServer
    MCPService --> Stdio
    MCPService --> Websocket
```

图示显示：聊天层不直接控制外部进程，而是通过 `MCPService` 统一管理；`MCPOrigin` 为每个来源提供能力标记和安全边界；`MCPBrowserView` 和 `MCPSettingsView` 是手动注册入口。

图表数据来源
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- [MCPSettingsView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift)

章节来源
- [extensions.md:1-20](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L1-L20)

## 核心组件概览

| 组件 | 类别 | 核心责任 |
|---|---|---|
| `MCPService` | 客户端生命周期管理 | 创建和管理多个 `MCPSource`，调度工具调用，维护连接状态，协调超时与资源。 |
| `MCPOrigin` | 来源分类 | 标记工具来源是内置扩展、远程 MCP 还是外部来源，并影响权限提示和行为。 |
| `ChatToolsService` | 聊天工具集 | 接收各来源注册的 `ToolCall`，合并去重，暴露给聊天上下文。 |
| `MCPStdioTransport` | 传输抽象 | 封装 JSON-RPC over stdio；当远端不支持时回退到 WebSocket。 |
| `MCPBrowserView` | UI 手动注册 | 让用户以“自定义 URL”方式把已运行的 MCP 服务器加入客户端。 |
| `MCPSettingsView` | 设置页 | 集中查看、编辑远程 MCP 来源。 |

```mermaid
classDiagram
    class MCPService {
        +添加来源()
        +启动来源()
        +关闭来源()
        +获取工具列表()
        +调用工具(调用参数)
        +取消调用()
        +监听流式进度()
    }

    class MCPStdioTransport {
        +启动子进程()
        +发送JSONRPC()
        +读取响应()
        +关闭()
    }

    class MCPOrigin {
        <<枚举或类型>>
        +内置扩展
        +远程MCP
        +外部来源
        +是否需要用户确认()
        +是否受限()
    }

    class ChatToolsService {
        +注册工具()
        +列出工具()
        +分发调用()
        +处理重复name()
    }

    MCPService --> MCPStdioTransport : "发起工具调用"
    MCPService --> MCPOrigin : "按来源分类"
    MCPService --> ChatToolsService : "注册发现后的工具"
```

图表数据来源
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPStdioTransportTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPStdioTransportTests.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

## 系统架构总览

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Chat as "ChatToolsService"
    participant Service as "MCPService"
    participant Origin as "MCPOrigin"
    participant Transport as "MCPStdioTransport"
    participant Server as "外部 MCP 服务器"

    User->>Chat: "在聊天中触发工具"
    Chat->>Chat: "匹配 tool_id/name"
    Chat->>Service: "请求调用 ToolCall"
    Service->>Origin: "检查来源与权限"
    Origin-->>Service: "允许/需要确认/拒绝"
    Service->>Transport: "构造 JSON-RPC 消息"
    Transport->>Server: "经 stdio 或 WebSocket 发送"
    Server-->>Transport: "返回结果或流式事件"
    Transport-->>Service: "解析响应或进度"
    Service-->>Chat: "返回最终结果"
    Chat-->>User: "在聊天中渲染结果"
```

图表数据来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [MCPStdioTransportTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPStdioTransportTests.swift)

## 关键组件详细分析

### MCPService：MCP 来源的生命周期与调用中枢
`MCPService` 是整个 MCP 集成的中枢对象，承担以下职责：
- 管理多个 `MCPSource`：不同来源可以来自内置扩展、远程 MCP URL、或通过浏览器手动注册。
- 生命周期管理：启动、监控、重启、优雅退出外部 MCP 服务器。
- 工具发现聚合：汇总各来源的能力声明，交给聊天侧进行注册和展示。
- 调用调度：将聊天中的 `ToolCall` 转换为底层传输所需的 JSON-RPC 请求。
- 超时与取消：为长耗时操作提供取消语义，防止 UI 永远阻塞。
- 状态广播：向 UI 暴露连接健康、工具数量、错误信息等状态。

```mermaid
flowchart TD
    Start(["MCPService 初始化"]) --> Scan["扫描并加载 MCP 来源"]
    Scan --> Validate["验证每个来源的配置"]
    Validate -->|有效| RegisterDiscovery["注册工具发现器"]
    Validate -->|无效| LogError["记录来源失败"]
    RegisterDiscovery --> Connect["建立传输连接"]
    Connect --> Discover["调用服务器工具列表"]
    Discover --> Merge["与现有工具集合合并"]
    Merge --> Ready(["MCPService 就绪"])
```

图表数据来源
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

章节来源
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

### MCPOrigin：来源分类与安全边界
`MCPOrigin` 是 MCP 能力的可信度边界。它将来源分类为：
- 内置扩展：由应用或打包扩展提供，通常可信程度更高。
- 远程 MCP：从网络地址加载，风险更高，通常需要明确的用户授权。
- 外部来源：浏览器手动注册或其他非标准路径注册的来源，默认可能更严格。

该分类会影响：
- 工具是否自动可用，还是需要显式批准。
- 是否在首次调用前弹出权限提示。
- 文件系统、网络访问、子进程等敏感操作的隔离强度。
- 日志可观测性与用户可见的安全标记。

```mermaid
flowchart TD
    OStart["收到 ToolCall"] --> Check["判断 MCPOrigin 类型"]
    Check -->|内置扩展| AutoAllow["倾向自动放行"]
    Check -->|远程 MCP| Confirm["弹出权限提示"]
    Check -->|外部来源| Strict["默认加强审查"]
    AutoAllow --> Execute["执行工具调用"]
    Confirm --> Decision{"用户是否允许？"}
    Strict --> Decision
    Decision -->|允许| Execute
    Decision -->|拒绝| Deny["报告权限拒绝"]
```

图表数据来源
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)

章节来源
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

### ChatToolsService：聊天工具集与重复处理
`ChatToolsService` 不是 MCP 服务器本身，而是把已发现的工具暴露给聊天界面的服务。它负责：
- 从各个 `MCPSource` 收集工具描述。
- 将工具包装为聊天工具可用的 `ToolCall`。
- 处理同名冲突：当前命名冲突应优先选择可信来源，或拒绝合并。
- 支持能力过滤：例如只启用 `map`、`chart`、`code` 等能力标签。
- 与聊天框架协作：让大语言模型能识别哪些工具可用于响应。

```mermaid
flowchart TD
    CStart["工具注册阶段"] --> FromMCP["从 MCPSource 提取工具"]
    FromMCP --> Normalize["规范化 tool_id 和 name"]
    Normalize --> HasConflict{"是否存在同名？"}
    HasConflict -->|否| Accept["直接接受"]
    HasConflict -->|是| Policy{"是否冲突且不可覆盖？"}
    Policy -->|可覆盖| Replace["用高可信来源替换"]
    Policy -->|不可覆盖| Reject["放弃低可信名称"]
    Accept --> Expose["暴露给 ChatToolsService"]
    Replace --> Expose
    Reject --> LogWarn["记录冲突警告"]
```

图表数据来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

章节来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

### MCPBrowserView 与设置页：手动注册路径
`MCPBrowserView` 提供手动注册入口，适合用户已经在其他进程中运行了 MCP 服务器的场景。典型过程是：
1. 用户在 UI 中输入 MCP 服务器 URL。
2. 客户端尝试连接该远端。
3. 若连接成功，则创建一个 `MCPSource` 并纳入 `MCPService` 管理。
4. 后续工具发现和调用走标准通道。

`MCPSettingsView` 则集中保存和编辑远程 MCP 配置，并在应用启动后驱动这些来源的发现流程。

章节来源
- [MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- [MCPSettingsView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift)

## 依赖关系分析

```mermaid
graph LR
    ChatNative["ChatNative"] --> ChatTools["ChatToolsService"]
    ChatTools --> MCPServiceCore["MCPService"]
    MCPServiceCore --> Origin["MCPOrigin"]
    MCPServiceCore --> Transport["MCPStdioTransport"]
    MCPServiceCore --> Discovery["工具列表与能力标记"]
    BrowserView["MCPBrowserView"] --> MCPServiceCore
    SettingsView["MCPSettingsView"] --> MCPServiceCore
```

图表数据来源
- [ChatNative.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- [MCPSettingsView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift)

章节来源
- [ChatNative.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

## MCP 工具声明与调用契约
根据前端类型定义 `mcp.d.ts`，客户端与 MCP 服务器共享以下概念：
- 工具列表：客户端向服务器请求可用工具。
- 工具描述：每个工具应具备标识符、名称、可选能力标签和用户友好描述。
- 调用消息：客户端提交一个 `ToolCall`，其中包含目标工具标识和参数。
- 结果返回：服务器返回结构化结果，便于聊天渲染和后续引用。
- 错误类型：网络错误、JSON-RPC 错误、服务端业务错误和权限拒绝应分别上报。

```mermaid
erDiagram
  TOOL {
    string tool_id PK
    string name
    string description
    map schema
    boolean is_searchable
    enum capability
  }

  TOOL_CALL {
    string call_id
    string tool_id FK
    json parameters
    enum status
    datetime started_at
  }

  TOOL_RESULT {
    string call_id FK
    string output
    json data
    boolean truncated
    error error_info
  }

  TOOL_CALL ||--o{ TOOL_RESULT : "对应"
```

图表数据来源
- [mcp.d.ts](https://github.com/Bemly/llama.cpp/blob/6a6de2cd34a5244916a8032b5d830eaaf0fd4c49/ui/apps/chat/src/lib/types/mcp.d.ts)

章节来源
- [mcp.d.ts](https://github.com/Bemly/llama.cpp/blob/6a6de2cd34a5244916a8032b5d830eaaf0fd4c49/ui/apps/chat/src/lib/types/mcp.d.ts)

## 启动流程与环境配置

### 扫描顺序
典型的启动顺序如下：
1. 应用启动后读取扩展配置和已保存的 MCP 设置。
2. 扫描内置扩展中的 `extension.json` 与对应的 `server.py`。
3. 扫描 `examples/extensions` 等示例扩展。
4. 扫描用户配置的远程 MCP 来源。
5. 为每个来源启动或连接传输通道，随后拉取工具列表。

扩展清单通常用于声明命令、环境变量和工作目录；实际行为由 `MCPService` 驱动扫描、加载和注册。

### 进程环境
- 工作目录：每个 MCP 服务器可有独立的 Working Directory，保证本地路径相对稳定。
- 环境变量：可扩展通过 environment 传入必要变量，如密钥、代理、路径前缀。
- 可执行参数：Python 服务器通常通过 `python server.py` 或类似命令启动。
- 超时：客户端应为进程启动、握手、工具列表拉取和单次调用分别设置超时。
- 资源限制：建议对内存、CPU、磁盘和网络访问做来源级限制，尤其是远程 MCP。

```mermaid
flowchart TD
    AppStart["应用启动"] --> LoadSettings["加载 MCP 设置"]
    LoadSettings --> ScanBuiltIn["扫描内置扩展"]
    ScanBuiltIn --> ScanExamples["扫描示例扩展"]
    ScanExamples --> ScanRemote["扫描远程 MCP 来源"]
    ScanRemote --> ForEach["逐个来源启动或连接"]
    ForEach --> EnvApply["注入环境变量与工作目录"]
    EnvApply --> Launch["启动或连接 MCP 服务器"]
    Launch --> ListTools["拉取工具列表"]
    ListTools --> Ready["注册到聊天工具集"]
```

图表数据来源
- [extensions.md](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

章节来源
- [extensions.md:1-30](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L1-L30)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

## 传输层：标准输入输出与 WebSocket
`MCPStdioTransport` 主要负责：
- 以子进程形式启动 MCP 服务器。
- 绑定标准输入输出管道。
- 序列化 JSON-RPC 消息并发送给服务器。
- 接收并解析 JSON-RPC 响应。
- 处理进程崩溃、管道关闭、异常退出等错误。
- 当远端不支持基于 stdio 的发现协议时，回退到 WebSocket 模式。

```mermaid
sequenceDiagram
    participant Client as "MCPService"
    participant Transport as "MCPStdioTransport"
    participant Process as "Python MCP 服务器"

    Client->>Transport: "启动并传入命令行参数"
    Transport->>Process: "创建子进程"
    Process-->>Transport: "标准输出返回 JSON-RPC"
    Transport->>Process: "发送工具列表请求"
    Process-->>Transport: "返回工具列表"
    Note over Transport,Process: "如果远端无法协商 stdio 协议"
    Transport->>Process: "回退到 WebSocket 连接"
```

图表数据来源
- [MCPStdioTransportTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPStdioTransportTests.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

章节来源
- [MCPStdioTransportTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPStdioTransportTests.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

## 工具发现与合并策略

### 工具发现
每个来源在启动后可供客户端查询工具列表。客户端通常调用远端的工具列表接口，并将返回结果转化为内部工具模型。关键字段包括：
- 唯一工具 ID：用作长期稳定键。
- 工具名称：用于模型理解与 UI 显示。
- 描述：帮助语言和模型决定是否使用该工具。
- 能力标记：如 `map`、`chart`、`code` 等。

### 重复处理原则
当 `ChatToolsService` 合并多个来源时：
- 相同 `tool_id` 应保留可信度最高或最新版本。
- 仅名称相同而 `tool_id` 不同，需避免误覆盖。
- 存在冲突时应记录告警，并在 UI 中标记来源差异。
- 能力受限的来源可能被屏蔽部分工具。

章节来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

## 调用语义与异步处理

### 幂等操作
- 查询类工具，如获取时间、读取已知资源，应尽量设计为幂等。
- 幂等工具更容易重试、取消和缓存中间结果。

### 非幂等操作
- 写操作、生成文件或执行系统命令应避免隐式幂等。
- 应在调用前明确风险提示，尤其来自 `MCPOrigin` 远程或外部来源。

### 异步与取消
- `ToolCall` 可能长时间执行，不应阻塞主线程。
- 客户端应支持取消：如果调用被取消，必须终止或清理远端任务。
- 对于不能中断的远端操作，至少应返回“已取消”状态。

### 流式输出与进度
- 对于地图渲染、数据导出、图片生成等任务，应采用流式输出。
- 进度通知应区分“开始”“进行中”“结束”“失败”。
- 最终结果可能与流式输出组合：先展示增量内容，再附加完整数据结构。

```mermaid
flowchart TD
    Call["收到 ToolCall"] --> Classify["判断是否幂等"]
    Classify -->|幂等| SafeOpt["可缓存/重试"]
    Classify -->|非幂等| WarnUI["提示潜在副作用"]
    SafeOpt --> Schedule["调度执行"]
    WarnUI --> Schedule
    Schedule --> StreamCheck{"是否支持流式输出？"}
    StreamCheck -->|是| EmitProgress["发送进度和增量结果"]
    StreamCheck -->|否| WaitComplete["等待完成并返回"]
    EmitProgress --> CancelCheck{"是否取消？"}
    CancelCheck -->|是| Abort["中止并通知"]
    CancelCheck -->|否| Continue["继续输出"]
    Abort --> Done["结束"]
    Continue --> Done
    WaitComplete --> Done
```

图表数据来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

## 安全边界与权限模型

### 为什么 MCP 工具默认沙箱更弱
- MCP 工具本质上是本地或远程进程能力调用，天然可访问文件系统、网络、子进程或 GPU 资源。
- 与应用内嵌原生能力相比，MCP 服务器代码通常是第三方脚本，可信评估更复杂。
- 因此，外部来源默认不应获得与应用内核同等的无限制权限。

### 权限提示策略
- 内置扩展：可倾向更宽松但仍有基础审查。
- 远程 MCP：首次访问敏感工具前应弹窗确认。
- 外部来源：默认最保守，必要时要求用户逐项授权。

### 保护文件系统、网络与子进程
建议采取以下隔离措施：
- 文件系统：限制读写路径到沙箱目录，或白名单目录。
- 网络：禁止未授权外发，或仅允许回环地址。
- 子进程：禁用交互式 shell，避免任意命令执行。
- 资源上限：限制 CPU、内存、输出大小、超时时间和并行数。

```mermaid
flowchart TD
    SecurityStart["工具准备调用"] --> OriginType["检查 MCPOrigin"]
    OriginType --> ScopeCheck["检查工具所需权限范围"]
    ScopeCheck --> File["文件访问"]
    ScopeCheck --> Net["网络访问"]
    ScopeCheck --> Process["子进程执行"]
    File --> Enforce["强制路径白名单"]
    Net --> Enforce
    Process --> Enforce
    Enforce --> Decide{"是否需要用户确认？"}
    Decide -->|是| Ask["提示用户"]
    Decide -->|否| Permit["允许执行"]
    Ask --> UserChoice{"用户是否允许？"}
    UserChoice -->|否| Block["阻止调用"]
    UserChoice -->|是| Permit
```

图表数据来源
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

## 调试指南

### 日志路径
- 应记录每个 `MCPSource` 的状态：启动、连接、拉取工具列表、调用成功、调用失败。
- 日志级别应包括信息、警告、错误，并与来源的 `MCPOrigin` 关联。
- 生产环境下应避免打印敏感参数，如密钥、令牌、文件名路径中的隐私信息。

### Python 服务器输出
- Python 脚本的输出和报错通常会经由进程管道返回，或由应用侧捕获进程退出码和标准错误。
- 开发阶段建议输出清晰的启动日志、配置校验结果和错误堆栈。
- 如果 `server.py` 抛出未处理异常，`MCPStdioTransport` 应感知管道关闭并报告连接失败。

### 断点与重载
- 在 Swift 侧的 `MCPService`、`ChatToolsService`、`MCPOrigin` 中设置断点，观察来源发现与工具注册流程。
- 测试用例 `MCPStdioTransportTests` 和 `MCPRemoteOriginTests` 有助于复现进程通信和来源类型行为。
- 针对重新加载，应支持在不重启整个应用的情况下刷新来源并更新工具列表。

章节来源
- [MCPStdioTransportTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPStdioTransportTests.swift)
- [MCPRemoteOriginTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/MCPRemoteOriginTests.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)

## 示例链路

### places 扩展：定义扩展、启动服务器、注册并调用
`examples/extensions/places/server.py` 与 `places/extension.json` 展示了 MCP 扩展的基本形态：
1. `extension.json` 声明扩展名称、描述和入口。
2. `server.py` 启动 MCP 服务器并提供地理或地点相关的工具。
3. 应用扫描该扩展后，将其工具注册进 `ChatToolsService`。
4. 用户在聊天中使用地点查询、搜索或地图展示工具。

### clock 扩展：轻量时钟工具
`clock/extension.json` 和 `clock/server.py` 提供了更简单的示例，常用于验证：
- 扩展扫描是否正常。
- stdio 管道是否正确建立。
- 基础工具是否能出现在聊天工具列表中。

```mermaid
sequenceDiagram
    participant Dev as "开发者"
    participant Repo as "examples/extensions"
    participant App as "ToshLLM 应用"
    participant MCP as "MCPService"
    participant Chat as "ChatToolsService"

    Dev->>Repo: "编写 extension.json 与 server.py"
    App->>Repo: "扫描扩展路径"
    App->>MCP: "加载并创建 MCP 来源"
    MCP->>MCP: "启动 Python 服务器并建立管道"
    MCP->>App: "拉取工具列表"
    App->>Chat: "注册 tools"
    Chat->>Dev: "可在聊天中调用"
```

图表数据来源
- [extensions.md](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

章节来源
- [extensions.md:1-30](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L1-L30)

## 故障排查

| 症状 | 可能原因 | 处理方法 |
|---|---|---|
| 进程无法启动 | `server.py` 不存在、Python 路径错误或参数非法 | 检查扩展清单中的命令和路径，确认本地 Python 可用。 |
| stdio 管道未建立 | 子进程立即退出或输出编码异常 | 查看标准错误输出，确认服务器是否成功初始化。 |
| 同名工具冲突 | 多个来源暴露相同工具名称或 ID | 比较 `tool_id` 和来源可信度，优先保留高可信来源。 |
| 响应过大被截断 | 返回结果超过限制 | 减少输出、分页返回或使用流式结构；客户端应标记截断。 |
| WebSocket 回退失败 | 远端不支持 WS MCP 协议或 URL 不正确 | 使用 `MCPBrowserView` 重新输入正确地址，或改用 stdio 方式。 |
| 权限被拒绝 | `MCPOrigin` 远程或外部来源未获批准 | 检查权限提示与来源分类，重新允许调用。 |

章节来源
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)

## 性能考量
- 连接复用：同一个 MCP 来源不应每次工具调用都重新启动进程。
- 工具列表缓存：工具列表变化频率低，适合短期缓存。
- 流式输出优于一次性大包：降低峰值内存和延迟。
- 并发调用限制：限制同时执行的非幂等工具数量。
- 超时优先级：进程启动、握手、工具列表、单次调用应有独立超时。
- 日志节流：高频调用的工具不应每条消息都写入完整日志。

## 结论
`MCPService` 是 ToshLLM 外部工具生态的关键桥接层：它将多来源 MCP 工具统一为聊天工具能力，并通过 `MCPOrigin` 维持安全边界，通过 `MCPStdioTransport` 标准化外部进程通信，再由 `ChatToolsService` 把工具暴露给聊天界面。对外部开发者而言，正确定义 `extension.json` 与 `server.py`、遵循工具声明与调用契约、合理处理流式输出和错误，是实现稳定 MCP 扩展的前提。对用户而言，权限提示和来源分类确保扩展既能强大又不会默认获得不受限制的本地能力。