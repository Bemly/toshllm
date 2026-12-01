# MCP（模型上下文协议）接口

**本文引用的文件**

**本文引用的文件**   
- [MCPStdioTransport.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPModels.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift)
- [MCPSettingsView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [ChatNative.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift)
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)
- [ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与健壮性](#性能与健壮性)
8. [故障排查指南](#故障排查指南)
9. [附录：MCP server 最小示例](#附录mcp-server-最小示例)

## 简介
本文说明 ToshLLM 中 MCP（Model Context Protocol，模型上下文协议）的实现方式、调用路径和安全边界。重点覆盖以下方面：
- 传输层：本地子进程 stdio 传输、Streamable HTTP / SSE / WebSocket 远端连接、消息分帧与超时。
- JSON-RPC schema：initialize、initialized、tools/list、tools/call、resources/list、resources/read 等消息结构。
- 鉴权与授权范围：origin 白名单、远程重定向保护、HTTP 头存储；以及 Chat 工具调用前的一次性授权界面。
- 集成上下文：从 Chat 工具到 MCPServer → Transport → 外部 MCP server 的数据流向，以及与 SymPyToolsService、ScientificToolsService 的并列关系。
- 可运行示例与调试步骤：列出 list→call 完整交互流程，并给出连接失败、未知 method、inputSchema 校验失败的排错方法。

本仓库中的 MCP 实现由 Swift 客户端组成；MCP server 本身是外部程序，通常用 Python 或 Node.js 实现。本文提供的 server 示例用于演示如何被该客户端发现与调用。

## 项目结构
ToshLLM 中的 MCP 能力集中在 `Sources/MCP` 目录下，并与 `Sources/Chat` 协同：
- `MCPStdioTransport.swift`：管理本地 MCP server 子进程的管道、请求编号、超时、取消和退出处理。
- `MCPOrigin.swift`：定义 MCP 远端的可信来源；拒绝跨 origin 重定向，用于 SSE、HTTP、WebSocket。
- `MCPBrowserView.swift`：浏览已发现 server 的工具、资源、模板及 prompt，完成资源附件插入和 prompt 插入。
- `MCPService.swift`：集中管理多服务器会话，负责连接、discover tools、调用 tool、列举 resource，以及在三种远端 transport 上发送 JSON-RPC。
- `MCPModels.swift`：描述 `MCPServer`、`MCPTransport`、错误类型、Resource/Prompt/Catalog 数据模型，以及 URI 模板展开逻辑。
- `MCPSettingsView.swift`：新增、编辑、测试、删除 MCP server，保存名称、命令/URL、transport、参数、环境变量、工作目录、超时、认证头，以及是否允许“引擎 agent”访问。
- `ChatToolsService.swift`：提供本地内置工具列表与执行入口，也承载对内置数学工具的权限判定逻辑；MCP server 的 `BuiltinToolInfo` 与之并列注册。
- `ChatNative.swift`：聊天编排入口之一，聚合可用工具并发起远程 MCP tool 调用。
- `ToolPermissionCard.swift`：用户每次触发可能写入数据的 MCP 工具时的确认界面。

```mermaid
graph TB
    subgraph "聊天与工具层"
        ChatNative["ChatNative<br/>工具汇总与调度"]
        ChatTools["ChatToolsService<br/>本地工具 API"]
        Permission["ToolPermissionCard<br/>单次授权界面"]
    end

    subgraph "MCP 服务层"
        MCPService["ToshMCPService<br/>连接 + 工具发现 + 调用"]
        Browser["MCPBrowserView<br/>资源与提示词浏览器"]
        Settings["MCPSettingsView<br/>服务器配置"]
        Models["MCPModels<br/>Server/Transport/Error"]
        Origin["MCPOrigin<br/>Origin 白名单"]
    end

    subgraph "传输层"
        Stdio["MCPStdioTransport<br/>stdio 子进程"]
        HTTP["HTTP / SSE<br/>Streamable + Legacy"]
        WS["WebSocket<br/>Sec-WebSocket-Protocol: mcp"]
    end

    subgraph "外部 MCP server"
        Server["外部 server<br/>JSON-RPC over transport"]
    end

    subgraph "同类工具服务"
        SymPy["SymPyToolsService"]
        Scientific["ScientificToolsService"]
    end

    ChatNative --> MCPService
    ChatTools --> Permission
    Browser --> MCPService
    Settings --> MCPService
    MCPService --> Stdio
    MCPService --> HTTP
    MCPService --> WS
    Stdio --> Server
    HTTP --> Server
    WS --> Server
    MCPService -.-> SymPy
    MCPService -.-> Scientific
    Browser --- Origin
```

**图表来源** 
- [MCPService.swift:1-484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L484)
- [MCPStdioTransport.swift:1-235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L1-L235)
- [MCPOrigin.swift:1-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L63)
- [MCPBrowserView.swift:1-264](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L1-L264)
- [MCPModels.swift:1-252](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L1-L252)
- [MCPSettingsView.swift:1-475](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L1-L475)
- [ChatToolsService.swift:1-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L287)
- [ChatNative.swift:1100-1150](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1132-L1140)

**章节来源** 
- [MCPStdioTransport.swift:1-235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L1-L235)
- [MCPOrigin.swift:1-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L63)
- [MCPBrowserView.swift:1-264](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L1-L264)
- [MCPService.swift:1-484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L484)
- [MCPModels.swift:1-252](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L1-L252)
- [MCPSettingsView.swift:1-475](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L1-L475)

## 核心组件
### MCPStdioTransport：本地子进程传输
- 启动外部 server：从配置的 `command` 解析可执行文件，补充 `/opt/homebrew/bin`、`/usr/local/bin` 等 PATH，设置标准输入、输出、错误管道和工作目录。
- 读写管道：stdout 以行分帧，每行是一个 UTF-8 JSON 对象；stderr 打印 server 启动或运行期日志。
- 请求匹配：每个请求带 `id`；返回消息若含 `error` 则转成远端错误，否则提取 `result` 回复等待方。
- 超时与取消：为每个 pending 请求建立截止时间；超过超时或取消后放弃响应；非 `initialize` 的请求在超时/取消后还会尝试发送 `notifications/cancelled`。
- 关闭与回收：停止读任务、清理可读回调、标记所有待办请求失败、终止子进程、关闭 stdin 写端。

```mermaid
flowchart TD
    Start["初始化 transport"] --> Resolve["解析 command 并增强 PATH"]
    Resolve --> Launch["创建 Process 与标准 IO 管道"]
    Launch --> ReadStdout["读取 stdout 字节"]
    ReadStdout --> Frame["按换行符分割 JSON-RPC 行"]
    Frame --> Deliver{"有 id？"}
    Deliver -->|否| Ignore["忽略通知或空行"]
    Deliver -->|是| Match{"找到等待的请求？"}
    Match -->|是| Reply["填充 result 或 error"]
    Match -->|否| Drop["丢弃重复/id 不匹配的响应"]
    Reply --> End["继续等待下一条"]
    Drop --> End
    Ignore --> End
```

**图表来源** 
- [MCPStdioTransport.swift:18-98](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L18-L98)
- [MCPStdioTransport.swift:100-180](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L100-L180)
- [MCPStdioTransport.swift:201-235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L201-L235)

**章节来源** 
- [MCPStdioTransport.swift:18-98](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L18-L98)
- [MCPStdioTransport.swift:100-180](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L100-L180)
- [MCPStdioTransport.swift:201-235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L201-L235)

### MCPOrigin：安全来源与重定向守卫
- `MCPOrigin` 仅接受包含 scheme、host 且不带 user/password 的 URL，并将 http/ws 归入 http origin，https/wss 归入 https origin，端口默认取 80 或 443。
- 旧版 SSE server 会通过 `event: endpoint` 广播可达端点；只有当该地址与 base URL 拥有相同 `MCPOrigin` 时才被接受。
- `MCPRedirectGuard` 拦截 HTTP 3xx 重定向和 WebSocket 握手重定向，一旦目标 origin 不一致就拒绝并把最终原因暴露给上层。

```mermaid
classDiagram
    class MCPOrigin {
        +string scheme
        +string host
        +int port
        +init(url) bool?
        +endpoint(announced, base) URL?
    }
    class MCPRedirectGuard {
        -MCPOrigin? origin
        -string? refused
        +init(url)
        +urlSession(willPerformHTTPRedirection)
        +check() throws
    }
    MCPOrigin <.. MCPRedirectGuard : "使用"
```

**图表来源** 
- [MCPOrigin.swift:1-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L63)

**章节来源** 
- [MCPOrigin.swift:14-63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L14-L63)

### MCPService：连接、发现、调用与编解码
- 单例 actor，维护每个 server 的会话、下次 `id`、sessionID、WebSocket、stdio transport 或 legacy SSE listener。
- 自动选择 transport：无 url 但配置了命令时走 stdio；ws/wss 走 WebSocket；其他 URL 先尝试 Streamable HTTP，失败后回退到 SSE。
- initialize 流程：发送 JSON-RPC `initialize`，要求返回字符串形式的 `protocolVersion`，再发送 `notifications/initialized`。
- tools：通过 `tools/list` 取得 `name`、`description`、`inputSchema`，转为内置 `BuiltinToolInfo`，并以 `mcp_<safe_server_name>_<safe_tool_name>` 形式暴露给 LLM。
- call：封装 `tools/call`，把 text、image、binary resource 或 resource_link 合并成统一结果文本，并收集图片 data URI。
- catalog/prompt/resource：通过 `resources/list`、`resourceTemplates/list`、`prompts/list`、`prompts/get`、`resources/read` 暴露给浏览器视图。

```mermaid
sequenceDiagram
    participant Chat as "ChatNative"
    participant Tools as "ChatToolsService"
    participant Service as "ToshMCPService"
    participant Session as "Session"
    participant Transport as "MCPStdioTransport/HTTP/WebSocket"
    participant Server as "External MCP Server"

    Chat->>Tools: "listEnabled(port)"
    Tools->>Service: "discoverTools()"
    Service->>Session: "connect(server)"
    alt "stdio"
        Session->>Transport: "start()"
    else "HTTP/SSE/WebSocket"
        Session->>Transport: "send('initialize', ...)"
    end
    Transport->>Server: "initialize"
    Server-->>Transport: "protocolVersion + capabilities"
    Transport-->>Service: "initialize result"
    Service->>Server: "notifications/initialized"
    Service->>Server: "tools/list"
    Server-->>Service: "[{name, description, inputSchema}]"
    Service-->>Chat: "[BuiltinToolInfo...]"

    Chat->>Service: "call(serverID, remoteName, arguments)"
    Service->>Server: "tools/call(name, arguments)"
    Server-->>Service: "{content, isError}"
    Service-->>Chat: "ToolExecutionResult"
```

**图表来源** 
- [MCPService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L200)
- [MCPService.swift:201-336](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L336)
- [MCPService.swift:337-484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L337-L484)
- [ChatNative.swift:1132-L1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1132-L1140)
- [ChatNative.swift:1740-L1745](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1745)

**章节来源** 
- [MCPService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L200)
- [MCPService.swift:201-484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L484)

### MCPBrowserView：资源、模板与提示词的浏览器
- 拉取 `MCPCatalog`，展示 resources、templates、prompts 列表，支持按 name、uri、template、description 过滤。
- Attach resource：调用 `readResource`，将文本内容作为 `ChatAttachment` 插入当前对话。
- Use template：解析 URI 模板变量，调用 `readTemplate` 生成 attachment。
- Prompt：弹窗让用户填写可选/必填参数，调用 `getPrompt` 后以 `role: content.text` 拼接好的消息插入提示词。

**章节来源** 
- [MCPBrowserView.swift:10-19](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L10-L19)
- [MCPBrowserView.swift:60-L187](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L60-L187)
- [MCPBrowserView.swift:201-L264](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L201-L264)

### MCPModels：数据结构与配置导入
- `MCPTransport`：automatic、stdio、streamableHTTP、serverSentEvents、webSocket。
- `MCPServer`：name、url、enabled、transport、timeoutSeconds、command、arguments、environment、workingDirectory、engineAccess、credentialAccount、addressLabel、isConfigured、engineReachable、sharedWithEngine、engineName。
- `MCPConfigImport.servers(fromJSON:)`：兼容第三方客户端的 `mcpServers` 或 `servers` 根块，导入 command/args/env/cwd/url/type/transport/disabled。
- `MCPServerStore`：持久化 server 列表到 `UserDefaults`，支持删除 Keychain 凭证。
- `MCPError`：invalidURL、invalidResponse、invalidConfig(reason)、launchFailed(reason)、remote(message)。
- Resource/Prompt/Template 模型包含 serverID、serverName、URI、name、可选描述与 mimeType，并提供 URI 模板变量解析。

**章节来源** 
- [MCPModels.swift:4-L67](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L4-L67)
- [MCPModels.swift:70-L155](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L70-L155)
- [MCPModels.swift:157-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L157-L200)
- [MCPModels.swift:202-L252](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L202-L252)

### MCPSettingsView：用户授权界面与服务器校验
- 添加/编辑服务器：校验本地 transport 必须填写 command，远程 transport 必须填写 http/https/ws/wss URL；可选 Headers 必须是 JSON 对象；credentials 存入 macOS Keychain。
- “测试连接”：断开已有会话，调用 `discoverTools()`，根据属于该 server 的远程 tool 数量显示连接状态。
- 引擎访问开关：如果 server 可被引擎 agent 访问，出现“Available to the server agent”，启用后该 server 会被视为 `sharedWithEngine`，让 engine 侧也能调用。
- 注意：此“engine access”控制的是 engine 代理是否可以到达 server，并非 chat 层 MCP tool 的即时授权；chat 层的每次 MCP tool 调用仍会经过 `ToolPermissionCard`。

**章节来源** 
- [MCPSettingsView.swift:1-L150](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L1-L150)
- [MCPSettingsView.swift:201-L404](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L201-L404)
- [MCPSettingsView.swift:426-L475](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L426-L475)
- [MCPModels.swift:70-L155](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L70-L155)

### 工具并行体系：MCP vs SymPy vs Scientific
- `ChatToolsService.listEnabled(port:)` 会根据配置决定是否加载 agent/tools、SymPyToolsService、ScientificToolsService 和用户扩展工具。
- MCP service 在 UI 侧通过 `ToshMCPService.shared.discoverTools()` 获取远程 tool，并将其包装成 `BuiltinToolInfo`，随后进入同一套 tool 列表、调度和授权流程。
- 这三者不是继承关系，而是并列工具提供者：本地内置函数、SymPy/Scientific 数学能力、外部 MCP server 都汇聚到 chat 的 `availableTools`。

**章节来源** 
- [ChatToolsService.swift:1-L119](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L119)
- [ChatToolsService.swift:120-L287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L120-L287)
- [ChatNative.swift:1132-L1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1132-L1140)
- [SymPyToolsService.swift:1-L50](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L50)
- [ScientificToolsService.swift:1-L50](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L1-L50)

## 架构总览
整体调用路径如下：
1. Chat 构建可用工具集合时，调用 `ToshMCPService.shared.discoverTools()`。
2. 每个启用的 MCP server 被连接，发送 `initialize`，随后 `notifications/initialized`，然后 `tools/list`。
3. MCP server 返回 tools，ToshLLM 将其转换成 JSON tool schema 并注入 `availableTools`。
4. 当 LLM 决定调用某个 MCP tool 时，ChatNative 识别出它属于某个 server，再通过 `ToshMCPService.call(serverID, name, arguments)` 调用 `tools/call`。
5. 工具结果被标准化为文本、图片占位和 image URIs，传回模型上下文。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Chat as "Chat Native"
    participant ToolList as "Tool 列表"
    participant MCP as "ToshMCPService"
    participant Trans as "Transport"
    participant Remote as "Remote MCP Server"

    User->>Chat: "发送问题"
    Chat->>ToolList: "扫描内置 + MCP tools"
    ToolList->>MCP: "discoverTools()"
    MCP->>Trans: "initialize"
    Trans->>Remote: "JSON-RPC initialize"
    Remote-->>Trans: "protocolVersion"
    MCP->>Trans: "notifications/initialized"
    MCP->>Trans: "tools/list"
    Trans->>Remote: "tools/list"
    Remote-->>Trans: "tools array"
    Trans-->>MCP: "mapped BuiltinToolInfo[]"
    Chat->>Chat: "LLM 选择 MCP tool"
    Chat->>Chat: "弹出 ToolPermissionCard"
    Chat->>MCP: "call(serverID, remoteName, params)"
    MCP->>Trans: "tools/call"
    Trans->>Remote: "tools/call"
    Remote-->>Trans: "content + optional images"
    Trans-->>MCP: "ToolExecutionResult"
    MCP-->>Chat: "结果注入 prompt/vision"
```

**图表来源** 
- [ChatNative.swift:1132-L1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1132-L1140)
- [ChatNative.swift:1740-L1745](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1745)
- [MCPService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L120)
- [MCPService.swift:201-L270](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L270)

**章节来源** 
- [ChatNative.swift:1132-L1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1132-L1140)
- [ChatNative.swift:1740-L1745](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1745)
- [MCPService.swift:1-L270](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L270)

## 详细组件分析

### 传输层：stdio 子进程生命周期
- `Process.run()` 后，stderr 的可读回调用于采集 server 启动阶段的诊断输出；stdout 使用 AsyncStream 累积字节并按 `\n` 拆分。
- `deliver(_:)` 只处理带 `id` 的消息：若有 `error`，构造 `MCPError.remote`；否则取出 `result` 对应 `Waiting.continuation`。
- `send(_:timeout:)` 为 request 记录 deadline；取消或超时时调用 `abandon`，非 initialize 请求还会向 server 发送 `notifications/cancelled`。
- 所有等待中的请求会在管道关闭后被统一 fail 掉；`stop()` 会关闭所有回调并终止进程。

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Starting : "start()"
    Starting --> Running : "process.isRunning"
    Running --> Requesting : "send(payload, id)"
    Requesting --> WaitingForReply : "pending[id]=Waiting"
    WaitingForReply --> Completed : "收到 result/error"
    WaitingForReply --> Cancelled : "cancelled/timeout"
    Cancelled --> Running : "继续服务"
    Completed --> Running
    Running --> Closing : "close(stop or EOF)"
    Closing --> NotStarted
```

**图表来源** 
- [MCPStdioTransport.swift:18-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L18-L120)
- [MCPStdioTransport.swift:120-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L120-L200)
- [MCPStdioTransport.swift:201-L235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L201-L235)

**章节来源** 
- [MCPStdioTransport.swift:18-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L18-L200)
- [MCPStdioTransport.swift:201-L235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L201-L235)

### 传输层：浏览器远端与重定向约束
- Streamable HTTP：POST application/json，Accept 同时接受 `application/json` 和 `text/event-stream`；服务端可以回普通 JSON 或通过事件流推送 JSON，同时可设置 `Mcp-Session-Id`。
- Legacy SSE：先保持长连接 `text/event-stream`，接收 `event:endpoint` 公告的 URL，再用该 URL POST 请求；公告端点必须同 origin。
- WebSocket：设置 `Sec-WebSocket-Protocol: mcp`；收到消息时按 `id` 匹配响应。
- 所有网络路径都会通过 `MCPRedirectGuard` 检查重定向，禁止把 server 私有头发送到未授权的 new host。

**章节来源** 
- [MCPService.swift:201-L484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L484)
- [MCPOrigin.swift:14-L63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L14-L63)

### JSON-RPC 消息模式
本项目使用的是 MCP 基于 JSON-RPC 的请求/通知/响应模式。ToshLLM 作为 client 主要发送以下方法：

| 类别 | JSON-RPC 字段 | ToshLLM 行为 | 关键业务含义 |
|---|---|---|---|
| 请求 initialize | jsonrpc=2.0、id、method=`initialize`、params={protocolVersion,capabilities.clientInfo} | 建立 connection，验证返回 protocolVersion | 协商协议版本与基本能力 |
| 通知 initialized | jsonrpc=2.0、method=`notifications/initialized`、params={} | 初始化完成后发送 | 告知 server 握手已完成 |
| 工具发现 | id、method=`tools/list`、params={} | 映射为 BuiltinToolInfo | 得到 remote tool 的 name/description/inputSchema |
| 工具调用 | id、method=`tools/call`、params={name,arguments} | 转换结果、收集图片、返回 ToolExecutionResult | 执行具体工具 |
| 资源发现 | id、method=`resources/list`、params={} | 生成 MCPResourceItem | 列举资源 uri/name/mimeType |
| 模板发现 | id、method=`resourceTemplates/list`、params={} | 生成 MCPResourceTemplateItem | 列举 URI 模板 |
| 提示词发现 | id、method=`prompts/list`、params={} | 生成 MCPPromptItem | 列举可渲染的提示词 |
| 资源读取 | id、method=`resources/read`、params={uri} | 返回 ChatAttachment | 读取资源文本或 blob |
| 提示词读取 | id、method=`prompts/get`、params={name,arguments} | 返回拼接消息 | 渲染带变量的提示词 |

字段约定（依据 ToshLLM 读取方式归纳）：
- JSON-RPC 公共字段：
  - `jsonrpc`: `"2.0"`
  - `id`: 整数，用于请求到响应的匹配；通知没有 id。
  - `method`: 字符串方法名；response 中没有 method。
  - `params`: 任意对象。
  - response 中若存在 `error` 字段，则是错误响应；否则期望 `result`。
- tools/list：result.tools 是数组，元素期望包含 name，可选 description/title，inputSchema。
- tools/call：
  - params.name：远程 tool 名。
  - params.arguments：tool 调用参数对象。
  - result.content：内容项数组，可包含 text、resource、data；也可含 isError。
- resources/list：result.resources 包含 uri、name，可选 description、mimeType。
- resources/read：result.contents 包含 text 或 blob。
- prompts/list：prompts 包含 name，可选 title/description/arguments。
- prompts/get：返回 messages，每条 message 含 role 与 content。

需要特别注意：**MCPService 在 tools/list 中直接传入原始 inputSchema 作为 BuiltinToolInfo.parameters，而没有做严格的 JSON Schema 校验**。实际客户端参数校验由上游 Chat/LLM/tool system 决定。

**章节来源** 
- [MCPService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L120)
- [MCPService.swift:201-L270](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L270)
- [MCPService.swift:120-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L120-L200)

### 鉴权与授权范围
ToshLLM 中存在两类不同概念：
- MCP server 级信任与重定向保护：`MCPOrigin` 和 `MCPRedirectGuard` 确保 HTTP/SSE/WebSocket 重定向不会把请求发送到用户配置的原始来源之外。
- 工具执行级授权：Chat 层对所有可能写入数据的工具显示 `ToolPermissionCard`；若 MCP tool 被封装为可写的 `BuiltinToolInfo`，也会出现在同一授权界面中。

`MCPOrigin` 的判定规则：
- URL 不能包含 user/password。
- host 必须非空且小写化。
- scheme 映射：http/ws → http origin；https/wss → https origin。
- 默认端口：https 443，其他 80。
- 对 legacy SSE endpoint 公告也做同样判断，拒绝指向不同 origin 的地址。

用户授权界面 `ToolPermissionCard` 提供一次性允许、总是允许、拒绝，以及针对 server ID 的“总是这个 server”选项；MCP 工具在调用路径上同样使用该卡片进行 per-call 授权。

“引擎 agent 可用”开关位于 MCP settings：
- 当 MCPServer.engineAccess 为 true，且 server 配置有效且可被引擎 reachable，则该 server 被视为 sharedWithEngine。
- 这是给 engine/server agent 开放 server 能力的开关，不等于 chat 工具调用的 per-tool 授权。

```mermaid
flowchart TD
    Network["远端网络请求"] --> RedirectCheck["MCPOrigin + RedirectGuard"]
    RedirectCheck --> SameOrigin{"是否与配置 origin 相同？"}
    SameOrigin -->|否| DenyNetwork["拒绝重定向并上报"]
    SameOrigin -->|是| AllowNetwork["继续请求"]

    ChatCall["Chat 调用 MCP tool"] --> PermissionCard["ToolPermissionCard 授权"]
    PermissionCard --> Allowed{"已授权？"}
    Allowed -->|否| RejectCall["拒绝工具执行"]
    Allowed -->|是| CallRPC["tools/call -> MCP server"]

    EngineApproval["MCPSettingsView: engineAccess"] --> EngineRoute["Engine Agent → MCP server"]
```

**图表来源** 
- [MCPOrigin.swift:14-L63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L14-L63)
- [MCPService.swift:270-L484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L270-L484)
- [ToolPermissionCard.swift:1-L65](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L65)
- [MCPSettingsView.swift:201-L404](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L201-L404)

**章节来源** 
- [MCPOrigin.swift:14-L63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L14-L63)
- [ToolPermissionCard.swift:1-L65](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L65)
- [MCPSettingsView.swift:201-L404](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L201-L404)

### 与 ChatToolsService、SymPyToolsService、ScientificToolsService 的关系
- `ChatToolsService` 提供本机工具发现和执行，并通过 `listEnabled(port:)` 控制 math tools 和 extension 工具；MCP tools 并不经过这条本地 `/tools` 链路，而是由 `ToshMCPService` 直接与外部 MCP server 通讯。
- `SymPyToolsService` 与 `ScientificToolsService` 是内置数学相关能力；它们与 MCP tools 一起汇总进可用的工具集合。
- 区别在于：SymPy/Scientific 由本地引擎 helper 实现，而 MCP tools 是用户配置的外部 JSON-RPC server 暴露的能力；两者在 UI 和行为上尽量统一，但底层路径不同。

```mermaid
graph TB
    A["工具发现入口"] --> B["ChatToolsService"]
    A --> C["ToshMCPService"]
    B --> D["本地内置工具"]
    B --> E["SymPyToolsService"]
    B --> F["ScientificToolsService"]
    C --> G["外部 MCP server"]
```

**图表来源** 
- [ChatToolsService.swift:120-L287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L120-L287)
- [MCPService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L120)

**章节来源** 
- [ChatToolsService.swift:120-L287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L120-L287)
- [SymPyToolsService.swift:1-L50](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L50)
- [ScientificToolsService.swift:1-L50](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L1-L50)

## 依赖关系分析
- `ChatNative` 依赖 `ToshMCPService` 提供远程工具。
- `ToshMCPService` 内部持有多个 `Session`，并依赖 `MCPStdioTransport`、URLSession、SSE 行解析、WebSocket 和 `MCPOrigin`。
- `MCPBrowserView` 依赖 `ToshMCPService.catalog()/readResource()/readTemplate()/getPrompt()`。
- `MCPSettingsView` 依赖 `MCPServerStore`、Keychain、`MCPConfigImport` 和 `ToshMCPService.disconnect()`。
- `ToolPermissionCard` 依赖 Chat 层的 `PendingToolPermission`，并对 MCP tool 使用同一个决策流程。

```mermaid
graph LR
    ChatNative["ChatNative"] --> ToshMCP["ToshMCPService"]
    ToshMCP --> Stdio["MCPStdioTransport"]
    ToshMCP --> Net["URLSession / WebSocket"]
    ToshMCP --> Origin["MCPOrigin"]
    Browser["MCPBrowserView"] --> ToshMCP
    Settings["MCPSettingsView"] --> Store["MCPServerStore"]
    Settings --> ToshMCP
    Permission["ToolPermissionCard"] --> ChatNative
```

**图表来源** 
- [ChatNative.swift:1132-L1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1132-L1140)
- [ChatNative.swift:1740-L1745](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1745)
- [MCPService.swift:1-L484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L484)
- [MCPBrowserView.swift:60-L187](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L60-L187)
- [MCPSettingsView.swift:1-L150](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L1-L150)
- [ToolPermissionCard.swift:1-L65](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L65)

**章节来源** 
- [ChatNative.swift:1132-L1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1132-L1140)
- [ChatNative.swift:1740-L1745](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1745)
- [MCPService.swift:1-L484](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L484)

## 性能与健壮性
- 子进程 I/O：stdout 通过 `AsyncStream` 避免阻塞共享线程池；stderr 限制单条读取上限；stdout chunk 上限为 65536；JSON 响应体在 HTTP 场景下最多缓冲 2MB。
- 并发安全：`MCPStdioTransport` 使用 actor，pending 请求以字典+token 防止重入；writer 专用 dispatch queue 把 write 移出 actor。
- 超时默认值：`send(payload,timeout:)` 使用 `max(5, timeoutSeconds)`，settings 默认 60 秒，UI 允许 5～600 秒调节。
- 资源限制：tool 输出在本地工具链上有独立截断策略；MCP tool 返回的二进制内容会以长度和 MIME 描述代替完整 base64，避免直接填满上下文。
- 失败恢复：Streamable HTTP 初次 `initialize` 失败时会自动回退到 legacy SSE；legacy SSE 关闭时会报错；WebSocket 消息只接受 JSON 格式并匹配 id。

建议：
- 对于计算型 MCP tool，应返回结构化 data 而不是超大文本；ToshLLM 会将二进制 blob 转换为 `[binary resource ...]` 提示。
- 对于图片，MCP server 应优先返回资源对象而非把大量 base64 直接放在纯文本里，否则会浪费 prompt token。
- 长耗时操作应在 server 端尽快返回 accepted 或中间结果；ToshLLM 的通用工具结果状态机对 pending/accepted/in_progress 等关键字有特殊处理。

[本节为通用指导，不涉及特定代码片段分析]

## 故障排查指南

### 1. 连接失败
常见现象：
- stdio：找不到命令或不是可执行文件；PATH 不包含常用 brew 位置。
- 远端：URL 无效、http/https/ws/wss 不被 accept。
- Streamable HTTP：首次 `initialize` 无法获得 protocolVersion。
- SSE：server 未公告 endpoint，或公告的 endpoint 不在 same origin。
- WebSocket：握手失败或被重定向到其他 origin。

排查步骤：
1. 打开 MCP 设置页点击“Test”。
2. 如果是 stdio，确认 executable 名称或绝对路径正确，环境变量和工作目录符合 server 预期。
3. 如果是远端，确认 URL scheme 合法，必要时在 Headers 中填写 Authorization 或其他 token，并保存到 Keychain。
4. 观察日志中 `MCP <server>` 的标准错误输出；MCPStdioTransport 会把 stderr 输出到 chat debug log。
5. 如果是 Streamable HTTP，确认 server 能返回 2xx JSON 或使用 `Mcp-Session-Id` 头。
6. 如果是 legacy SSE，确认第一条有意义的 `event:endpoint` 数据与 base URL 同 origin。

参考实现路径：
- [MCPStdioTransport.swift:18-L98](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L18-L98)
- [MCPService.swift:201-L336](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L336)
- [MCPOrigin.swift:14-L63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L14-L63)
- [MCPSettingsView.swift:134-L150](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L134-L150)

**章节来源** 
- [MCPStdioTransport.swift:18-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L18-L120)
- [MCPService.swift:201-L336](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L336)
- [MCPOrigin.swift:14-L63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L14-L63)
- [MCPSettingsView.swift:134-L150](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPSettingsView.swift#L134-L150)

### 2. 未知 method
表现：
- 请求的方法名不是 MCP 支持的 initialize、tools/list、tools/call、resources/list、resourceTemplates/list、prompts/list、resources/read、prompts/get，也没有作为通知发送。
- 上层抛出 invalidResponse 或 remote error。

排查步骤：
1. 检查 MCP server 是否正确识别 JSON-RPC payload。
2. 如果是自定义方法，请确认该方法是 `notifications/` 开头且不需要 id；否则必须匹配现有 JSON-RPC 请求流程。
3. 如果是老式 MCP server，确认它能兼容 streamable HTTP、SSE 或 WebSocket 至少一种。
4. 查看 ToshLLM 日志中是否有 invalidResponse 或 remote 错误信息。

参考实现路径：
- [MCPService.swift:120-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L120-L200)
- [MCPService.swift:201-L336](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L336)

**章节来源** 
- [MCPService.swift:120-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L120-L200)
- [MCPService.swift:201-L336](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L336)

### 3. inputSchema 校验失败
需要注意：
- ToshLLM 在 tools/list 中直接使用 MCP server 返回的 inputSchema 作为 BuiltinToolInfo 的 parameters，并未自行实施 JSON Schema 校验。
- 所以“inputSchema 校验失败”通常发生在上游工具框架、LLM 调用适配层或 MCP server 自己的参数解析阶段。

排查步骤：
1. 先确认 MCP server 的 `tools/list` 中 inputSchema 是否为合法 JSON object；若为空或不完整，ToshLLM 会回退为 `{type:"object"}`。
2. 确认 MCP server 的 `tools/call` 是否真正解析了 arguments，是否能兼容 client 传递的参数格式。
3. 检查 ToolPermissionCard 是否允许该 MCP tool 执行；拒绝时会中断调用链。
4. 如果是远程工具，先通过 MCP 设置页面的 Test 功能确认 tools/list 成功，再尝试实际调用。

参考实现路径：
- [MCPService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L120)
- [ToolPermissionCard.swift:1-L65](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L65)

**章节来源** 
- [MCPService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L120)
- [ToolPermissionCard.swift:1-L65](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L65)

## 结论
本项目中的 MCP 实现以 `ToshMCPService` 为中心，向上暴露统一的 discover 和 call 接口，向下通过 stdio、Streamable HTTP、SSE 或 WebSocket 与外部 MCP server 通信。安全面包括：
- 本地：仅执行受用户明确配置的可信 executable。
- 网络：严格限制同 origin，拒绝跨域重定向。
- 工具调用：沿用了 chat 工具的 per-call 授权机制，必要时要求用户授权。
- 引擎代理：单独控制 engine 能否访问某个 MCP server，但不替代 chat 层的工具授权。

要可靠对接 MCP server，最重要的是让 server 提供稳定的 JSON-RPC initialize + tools/list + tools/call 能力，并确保返回的 tool inputSchema 与实际 call 参数语义一致。

[本节为总结，不涉及具体代码分析]

## 附录：MCP server 最小示例

下面给出一个最简 MCP server 示例思路，分别覆盖 Python 和 server.js；你可以据此在本地搭建用于连通测试的环境，然后用 ToshLLM 的 MCP 设置页面添加该 server。

### 说明
- 标准输入/输出：每行一个 JSON-RPC 消息。
- 必须支持 methods：
  - initialize
  - notifications/initialized
  - tools/list
  - tools/call
- tools/list 返回 `name`、`description`、`inputSchema`。
- tools/call 返回 `content`，可选 `isError`。

### Python 最小示例结构要点
- 主循环：逐行读取 stdin JSON。
- 处理 `initialize`，返回 `protocolVersion` 和 basic capabilities。
- 接收 `notifications/initialized`，不做必要响应。
- 处理 `tools/list`，返回至少一个带 `name`、`description`、`inputSchema` 的 tool。
- 处理 `tools/call`，按 name 路由参数，并返回 text content。

### server.js 最小示例结构要点
- 使用 Node.js 的 process.stdin/process.stdout。
- 每次 readLine 后 parse JSON-RPC；reply 时 JSON.stringify + newline。
- 维护一个简单的 method handler map，至少实现 initialize、tools/list、tools/call。
- tools/list 返回固定 tool，例如 echo/text/hello。
- tools/call 读取 arguments.name 或等价参数，拼接文本作为 content 返回。

### list→call 最小交互顺序
1. client 发送 id=1、method=`initialize`、params={protocolVersion、capabilities.clientInfo}。
2. server 返回 id=1、result={protocolVersion、capabilities}。
3. client 发送无 id、method=`notifications/initialized`。
4. client 发送 id=2、method=`tools/list`、params={}。
5. server 返回 id=2、result={tools:[{name, description, inputSchema}]}.
6. client 发送 id=3、method=`tools/call`、params={name、arguments}。
7. server 返回 id=3、result={content:[...]，可选 isError=true/false}。

**章节来源** 
- [MCPService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L120)
- [MCPService.swift:201-L270](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L201-L270)
- [MCPModels.swift:4-L252](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L4-L252)