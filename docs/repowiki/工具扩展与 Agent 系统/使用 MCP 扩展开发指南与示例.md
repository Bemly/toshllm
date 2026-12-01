# 使用 MCP 扩展开发指南与示例

**本文引用的文件**

**本文引用的文件**   
- [extensions.md](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md)
- [server.py（Clock 示例）](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py)
- [extension.json（Clock 示例）](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/extension.json)
- [server.py（Places 示例）](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py)
- [agent.py（Places 示例）](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/agent.py)
- [extension.json（Places 示例）](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/extension.json)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPStdioTransport.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift)
- [MCPModels.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细开发步骤](#详细开发步骤)
6. [依赖分析](#依赖分析)
7. [性能与超时](#性能与超时)
8. [故障排查](#故障排查)
9. [迁移与升级](#迁移与升级)
10. [发布与安全](#发布与安全)
11. [结语](#结语)

## 引言
本文面向希望在 ToshLLM 中添加本地工具的开发者，目标是用仓库中的 examples/extensions 示例完成“第一个 MCP 扩展”。

你需要掌握的核心概念是：MCP 扩展本质上是一个或多个本地进程提供的工具集合。ToshLLM 作为 MCP 客户端，通过标准输入输出（stdio）、WebSocket 或基于 HTTP 的可流式传输协议发起 JSON-RPC 请求。这意味着每个扩展都是被操作系统隔离的独立程序；不应假设工具可以随意读取用户主目录、访问外部 API 或使用管理员权限。

仓库提供两个可复制的最小起点：
- clock：约几十行标准库 Python，实现一个 `now` 工具。
- places：完整示例，声明多个工具，并通过可选 Agent 回答地理位置问题。

**章节来源**
- [extensions.md:1-15](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L1-L15)

## 项目结构
以仓库中的示例为准，扩展目录的基本组织如下：

```mermaid
graph TB
    extensions["extensions 根目录"] --> clock_dir["clock/"]
    extensions --> places_dir["places/"]

    clock_dir --> clock_ext_json["extension.json"]
    clock_dir --> clock_server_py["server.py"]

    places_dir --> places_ext_json["extension.json"]
    places_dir --> places_server_py["server.py"]
    places_dir --> places_agent_py["agent.py"]

    clock_ext_json --> mcp_client["ToshLLM MCP 客户端"]
    clock_server_py --- clock_ext_json

    places_ext_json --> mcp_client
    places_server_py --- places_ext_json
    places_agent_py --- places_ext_json
```

| 文件 | 职责 | 适用场景 |
|---|---|---|
| `extension.json` | 定义扩展元信息、MCP server 启动方式、设置项以及是否启用 agent | 所有扩展都必须有 |
| `server.py` | 实现 MCP server：声明 TOOLS，处理 `initialize`、`tools/list`、`tools/call` | 声明本地 MCP 工具的最低配置 |
| `agent.py` | 作为 ToshLLM 的替代 Agent，用自身逻辑协调模型和工具 | 复杂工具编排时使用，例如 places |

在 clock 中，你可以直接复制 `clock/server.py` 和 `clock/extension.json` 开始；在 places 中，你会看到工具、Agent 和设置页面字段如何一起工作。

**图表来源**
- [extension.json（Clock 示例）:1-36](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/extension.json#L1-L36)
- [server.py（Clock 示例）:1-66](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L1-L66)
- [extension.json（Places 示例）:1-124](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/extension.json#L1-L124)
- [server.py（Places 示例）:1-200](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py#L1-L200)
- [agent.py（Places 示例）:1-200](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/agent.py#L1-L200)

**章节来源**
- [extensions.md:17-72](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L17-L72)

## 核心组件

### MCP server：本地工具的实际执行者
ToshLLM 启动的 MCP server 不需要第三方网络框架。clock 示例使用了标准库：接收 JSON-RPC 消息、列出工具、调用工具并写入 stdout。重点包括：
- 响应 `initialize` 并返回协议版本和服务名称。
- 响应 `tools/list` 返回 `TOOLS`。
- 响应 `tools/call` 根据 name 路由到对应函数。
- 所有消息均按行发送，且必须立即刷新标准输出。

clock 的 `answer` 函数展示了最简路由；如果收到未知 method，会返回错误码并抛出异常，让客户端识别为不支持的方法。

**章节来源**
- [server.py（Clock 示例）:27-66](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L27-L66)

### extension.json：扩展注册清单
`extension.json` 是 ToshLLM 发现扩展的唯一入口。它描述：
- 扩展标识、版本、作者、多语言名称和说明。
- 一个或多个 `servers`，每个 server 可以是本地进程或远程地址。
- `agent`（可选），由引擎作为 `--mcp-agent` 运行。
- `settings`，生成设置页面并把值作为环境变量注入进程。

clock 的 `extension.json` 只包含一个名为 `clock` 的 stdio server；places 则包含更多 settings，如单位、分类、自定义地点文件和可选服务密钥。

**章节来源**
- [extension.json（Clock 示例）:1-36](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/extension.json#L1-L36)
- [extension.json（Places 示例）:1-124](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/extension.json#L1-L124)
- [extensions.md:23-72](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L23-L72)

### Agent：复杂工具流程的控制者
places 的 `agent.py` 不是普通 MCP server，而是一个遵循 ToshLLM Agent 协议的本地进程。它的主要职责是：
- 连接到内置引擎的 HTTP 接口。
- 列举并过滤当前 Agent 可用的 tool。
- 将非本领域问题交还 Chat。
- 对位置相关回答进行摘要，并在条件满足时返回地图意图。
- 区分英文和西班牙语提示语。

Agent 适合封装“多步推理 + 多工具组合”的业务逻辑，而具体数据查询仍可放在 `server.py` 的工具里。

**章节来源**
- [agent.py（Places 示例）:1-200](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/agent.py#L1-L200)
- [extensions.md:118-139](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L118-L139)

## 架构总览
下图展示用户视角下的主要参与者及其关系：

```mermaid
sequenceDiagram
    participant User as "用户"
    participant UI as "聊天界面"
    participant Engine as "内置引擎"
    participant ChatSvc as "ChatToolsService"
    participant MCPSvc as "ToshMCPService"
    participant Transport as "MCPStdioTransport"
    participant Server as "MCP server.py"

    User->>UI: "提问"
    UI->>Engine: "进入工具调用阶段"
    Engine->>ChatSvc: "列出可用工具"
    ChatSvc->>MCPSvc: "discoverTools()"
    MCPSvc->>Transport: "连接并初始化 MCP server"
    Transport->>Server: "JSON-RPC tools/list"
    Server-->>Transport: "返回工具列表"
    Transport-->>MCPSvc: "工具定义"
    MCPSvc-->>Engine: "暴露 `<server>_tool_name`"
    Engine->>ChatSvc: "执行工具"
    ChatSvc->>MCPSvc: "tools/call(arguments)"
    MCPSvc->>Transport: "forward to server"
    Transport->>Server: "JSON-RPC tools/call"
    Server-->>Transport: "内容 + isError"
    Transport-->>ChatSvc: "ToolExecutionResult"
    ChatSvc-->>Engine: "截断后的结果文本"
    Engine-->>UI: "最终回复 / 卡片"
```

在这个流程中：
- MCP server 负责工具执行，不应承担对话控制。
- ToshMCPService 负责连接、发现资源和工具。
- MCPStdioTransport 负责子进程生命周期、管道读写和 JSON-RPC 超时。
- ChatToolsService 把 MCP 工具合并到内置工具链中，并对输出做边界限制。

**图表来源**
- [MCPService.swift:13-120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L13-L120)
- [MCPStdioTransport.swift:13-110](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L13-L110)
- [ChatToolsService.swift:201-287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L201-L287)

**章节来源**
- [MCPService.swift:13-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L13-L200)
- [MCPStdioTransport.swift:13-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L13-L200)

## 详细开发步骤

### 第 1 步：确认开发前提
- 工具运行在独立进程中。
- ToshLLM 通过 JSON-RPC 与工具通信。
- 默认通过 stdio；远程服务器可通过 Streamable HTTP、SSE 或 WebSocket 接入。
- 工具能获取的环境变量由 `extension.json` 中的 settings 决定，而不是任意主机文件系统。
- 不要假定工具拥有更高权限；用户批准的是整个扩展。

### 第 2 步：创建最小扩展（复制 clock）
复制 `examples/extensions/clock/`：
1. 在 ToshLLM 扩展文件夹中新建自己的目录。
2. 把 `server.py` 改为你的新工具。
3. 修改 `extension.json` 中的 `id`、`version`、`name`、`description` 和 `servers`。
4. 保留 `settings` 部分，用于存放用户选择。

此时你的 server.py 只需要实现三类 JSON-RPC 方法：
- `initialize`：返回协议版本、能力和服务端信息。
- `tools/list`：返回 `TOOLS`。
- `tools/call`：根据 name 调用内部函数。

建议直接参考以下文件路径：
- [Clock 工具声明与 now 函数](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L11-L43)
- [Clock JSON-RPC 路由](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L45-L66)

### 第 3 步：定义工具
每个工具应明确以下内容：
- `name`：工具在 MCP server 内唯一。
- `description`：向 LLM 解释何时以及如何调用；不要把敏感指令放进来。
- `inputSchema`：描述参数类型、必需字段、取值范围和含义。
- 返回值：包含文本内容、二进制资源、图片指示等；必要时设置 `isError`。

两个可直接类比实现的 Python 示例思路如下：

#### 示例 A：时钟工具（参考 clock）
- 工具名：`clock_now`
- 用途：返回某一 IANA 时区的当前时间。
- 输入：`zone` 字符串，默认可退回到环境变量。
- 输出：一条文本，包含 ISO 时间和时区；无效时区返回 `isError: true`。

参考路径：
- [工具列表与输入 schema](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L11-L26)
- [now 函数实现](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L28-L43)

#### 示例 B：距离计算器（参考 places 的 distance）
- 工具名：`place_distance`
- 用途：计算两个地点之间的距离，并返回统一单位。
- 输入：至少一个目标地点名称；可从 home place 推导起点。
- 输出：包含 from/to/place/unit/distance 的结构体。

参考路径：
- [distance 工具定义](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py#L118-L147)
- [places 工具族与常用校验](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py#L49-L172)

注意：实际编码时应复用仓库中已有的验证习惯，例如坐标范围检查、文件大小限制、JSON 解析失败时的回退处理。

### 第 4 步：编写运行脚本与调试
在终端手动测试 MCP server 时：
1. 确保 `python` 命令存在且能导入所需模块。
2. 在 macOS 上查看进程输出：
   - 使用 `Console.app` 搜索你的扩展名称或进程名。
   - 或者在 Terminal 中重定向 stderr，因为 server 退出但没输出 JSON-RPC 消息时，stderr 通常最先显示报错。
3. 验证 TCP 端口前，请确认你是本地 TCP 服务器；clock 示例没有监听端口，而是通过 stdio 收发消息。

常见 stdin/stdout 问题：
- 没有在每行结束后换行。
- 没有立即 flush stdout。
- 读取了非 `initialize/tools/list/tools/call/ping` 之外的方法却未返回响应。
- 打印了日志混入 JSON-RPC 输出。

参考路径：
- [MCPStdioTransport 子进程与管道实现](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L21-L140)

**章节来源**
- [server.py（Clock 示例）:11-66](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L11-L66)
- [server.py（Places 示例）:49-L200](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py#L49-L200)
- [MCPStdioTransport.swift:21-L140](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L21-L140)

### 第 5 步：在 ToshLLM 中注册扩展
扩展的安装位置有两种：
- 用户设置的 Extensions folder，通常为 `~/Library/Application Support/ToshLLM/Extensions`。
- 随应用发布的 bundled extensions，位于构建产物内部。

安装后：
1. 打开 Settings → Extensions。
2. 找到你的扩展。
3. 首次启用时需要信任该扩展。
4. 根据需要填写 `extension.json` 中定义的 settings。
5. 如果需要直接使用扩展的 Resource、Prompt 或 Template，可在 MCP Browser 中查找。

#### BuiltIn 与 External 的差异
- BuiltIn 工具是由引擎侧提供的工具，例如读文件、写文件、执行 shell 命令、数学工具等。
- External MCP 工具来自你注册的 `servers`，其名称会被映射为 `<server>_<tool>`。
- MCP service 会扫描已启用的非共享 server，并通过 `tools/list` 发现它们的 schema，随后包装成 `BuiltinToolInfo`。

参考路径：
- [外部工具发现与包装](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L25-L75)
- [内置工具白名单与能力判断](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L153-L210)

**章节来源**
- [extensions.md:17-72](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L17-L72)
- [MCPBrowserView.swift:13-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L13-L200)
- [MCPService.swift:25-L120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L25-L120)
- [ChatToolsService.swift:153-L210](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L153-L210)

### 第 6 步：与 Chat 系统集成
Agent 可以通过 Engine 暴露的工具调用 MCP server 的能力；当工具被 Chat 系统调用时，典型路径如下：

```mermaid
sequenceDiagram
    participant Chat as "聊天"
    participant ToolSvc as "ChatToolsService"
    participant Mcp as "MCPService"
    participant Trans as "MCPStdioTransport"
    participant Srv as "server.py"

    Chat->>ToolSvc: "execute(name, arguments, port)"
    ToolSvc->>Mcp: "call(serverID, remoteName, arguments)"
    Mcp->>Trans: "request tools/call"
    Trans->>Srv: "JSON-RPC tools/call"
    Srv-->>Trans: "content + isError?"
    Trans-->>Mcp: "结果对象"
    Mcp-->>ToolSvc: "ToolExecutionResult"
    ToolSvc-->>Chat: "可能截断的文本"
```

注意事项：
- MCP 工具的结果文本会被放入 prompt，因此需要避免返回巨大结果。
- ChatToolsService 会对过长结果进行首尾截断。
- 如果工具返回图片 blob，客户端会以 data URI 形式转发给视觉模型。
- `isError: true` 会传递给上层，帮助判断是否需要重试或报告错误。

参考路径：
- [MCPService 调用与内容解析](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L77-L140)
- [ToolExecutionResult 与结果限制](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L120)
- [HTTP 端执行入口](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L201-L287)

**图表来源**
- [MCPService.swift:77-L140](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L77-L140)
- [ChatToolsService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L120)

**章节来源**
- [MCPService.swift:77-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L77-L200)
- [ChatToolsService.swift:1-L287](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L287)

## 依赖分析

```mermaid
graph LR
    ExtJson["extension.json"] --> MCPService["MCPService.swift"]
    ServerPy["server.py / agent.py"] --> MCPService
    MCPService --> MCPStdio["MCPStdioTransport.swift"]
    MCPService --> ChatTools["ChatToolsService.swift"]
    ChatTools --> MCPService
    MCPModels["MCPModels.swift"] --> MCPService
    MCPOrigin["MCPOrigin.swift"] --> MCPService
    MCPBrowser["MCPBrowserView.swift"] --> MCPService
```

| 组件 | 依赖关系 | 行为 |
|---|---|---|
| `extension.json` | 由 ToshLLM 扩展系统加载 | 定义进程启动、设置项、Agent |
| `server.py` | 被 stdio transport 启动 | 实现 MCP JSON-RPC |
| `MCPService` | 使用 MCPStdioTransport、MCPModels | 发现工具、目录、Prompt |
| `MCPStdioTransport` | 使用系统进程与管道 | 子进程、stdin/stdout/stderr、JSON-RPC |
| `ChatToolsService` | 聚合内置与 MCP 工具 | 授权、调用、限制输出 |
| `MCPModels` | 定义传输、服务器模型 | import mcpServers 配置、存储 |
| `MCPOrigin` | 被远程 MCP 调用方使用 | 校验重定向与来源 |
| `MCPBrowserView` | 消费 MCPCatalog | 让用户浏览 resource/prompt/template |

**图表来源**
- [MCPService.swift:13-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L13-L200)
- [MCPStdioTransport.swift:13-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L13-L200)
- [MCPModels.swift:1-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L1-L200)
- [MCPOrigin.swift:1-L63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L63)
- [MCPBrowserView.swift:13-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L13-L200)

**章节来源**
- [MCPModels.swift:1-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L1-L200)

## 性能与超时
- stdio 通道以逐行解析 JSON-RPC 消息。服务器若阻塞读取 stdout，可能导致管道满、请求卡住。
- MCPStdioTransport 对每个请求设置超时，并在取消或超时时尝试发送取消通知。
- MCP server 应在长时间任务中尽早响应或分块产出，避免一次性输出极大结果。
- 超出上下文的工具结果会被 ChatToolsService 截断；大列表或网页应先筛选，再按需返回摘要。

建议优化方向：
- 优先返回结构化数据，由上层拼接摘要。
- 对图片和 Base64 二进制谨慎处理；MCPService 会将图片转换为 data URI，仍应控制大小。
- 对文件读取、网络请求加本地缓存。
- 对枚举类查询使用 `limit` 参数（参考 places 的 `limit`）。

**章节来源**
- [MCPStdioTransport.swift:142-L235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L142-L235)
- [MCPService.swift:77-L140](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L77-L140)
- [ChatToolsService.swift:1-L120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L120)

## 故障排查

### 1. extension.json 解析失败
症状：扩展不出现或处于禁用状态，设置页无法加载。

定位方法：
- 检查 `format` 是否为 `1`。
- 检查 `id` 是否仅含小写字母、数字和连字符，且不与其他扩展冲突。
- 检查 `servers`、`agent`、`settings` 的键是否符合文档。
- 如果从 mcpServers/servers 配置粘贴导入，注意顶层键必须是有效的 JSON。

参考路径：
- [MCPConfigImport 导入逻辑](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L41-L100)
- `扩展格式说明`

### 2. 工具重名或命名不可见
症状：找不到工具，或在 Chat 中名字不符合预期。

原因：
- MCP 工具在服务内部重复定义。
- 通过 ToshLLM 暴露的外部工具名称形如 `<server>_<tool>`；server 名称会经过 ASCII 化、下划线转换。
- 如果 server 与引擎共享，则由 engineAccess 决定是否加入 Chat 工具列表。

参考路径：
- [server 名称映射](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L20-L40)
- [discoverTools 外部工具发现](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L25-L75)

### 3. 输入 schema 不匹配
症状：工具未被调用，或调用时报参数错误。

定位方法：
- 检查 `inputSchema.properties` 中的 type 与 description。
- 检查 required 字段是否在参数中存在。
- 校验 enum、minimum、maximum、number/string 的边界。
- 对可选参数给出默认值和回退逻辑，例如 clock 的默认时区。

参考路径：
- [clock 工具 schema](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L11-L26)
- [places 工具 group](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py#L49-L172)

### 4. JSON-RPC 超时
症状：控制台报“timed out”，服务器进程仍存在。

可能原因：
- 服务器启动慢，但未正确完成 initialize。
- tools/call 长时间未返回。
- 标准输入被吞掉或客户端关闭导致进程结束。
- 工具内部阻塞操作没有监控取消事件。

参考路径：
- [send 超时与 abandon](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L162-L235)
- [MCP error 类型](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L101-L140)

### 5. stdout/stderr 被吞掉
症状：看不到 Python traceback，只看超时。

定位方法：
- MCPStdioTransport 会把 stderr 单独读出并记录；请优先查看 Console app 中带有 MCP 标签的日志。
- 确认工具每一行 JSON-RPC 都写在 stdout，不要混入 print 日志。
- 确保启动后立即 flush；clock 示例在每次写后 flush。

参考路径：
- [stderr 读取器](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L90-L130)
- [clock main 刷新 stdout](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L57-L66)

### 6. 远端 MCP 重定向失败
症状：HTTP/SSE/WebSocket 连接被拒绝，提示 redirect 到其他来源。

原因：
- 客户端会检查 origin；带用户名密码的 URL、不同 host/port/scheme 的重定向会被拒绝。
- 这是为了防止服务器把自定义 header 或 request body 发送到未信任的来源。

参考路径：
- [MCPOrigin 和重定向守卫](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L63)

**章节来源**
- [MCPModels.swift:1-L200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPModels.swift#L1-L200)
- [MCPOrigin.swift:1-L63](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L63)
- [MCPStdioTransport.swift:21-L235](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L21-L235)
- [extensions.md:17-L139](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L17-L139)

## 迁移与升级

### 工具 schema 变更策略
当新增 field 时，建议：
1. 把新 field 设为可选。
2. 在工具实现中检测旧字段和新字段，保持向前兼容。
3. 对缺失的新字段提供合理默认值。
4. 逐步弃用旧字段，再在下个主版本移除。

参考实践：
- clock 的 `now` 支持直接从 arguments 取 zone，也支持从环境变量取默认值。
- places 的 extra places 可以接受数组格式或对象格式，并对无效坐标给出 problem 收集。

参考路径：
- [clock 默认 zone 回退](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L28-L43)
- [places extra places 解析](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py#L106-L141)

### 版本号与用户提示
- 升级 `extension.json` 中 `version`。
- 如果变更影响 user experience，可在 `notice` 中说明变化。
- 如果新增 secret key 或高风险能力，不要在 `description` 中明文写出高权限指令；改用更保守的描述，例如“连接受控服务”“返回结构化数据”。
- 对于影响安全边界的变更，用户重新启用时需再次信任。

参考路径：
- [Clock 扩展元数据](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/extension.json#L1-L18)
- [Place 扩展设置 notice 与 secret](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/extension.json#L72-L124)

**章节来源**
- [server.py（Clock 示例）:28-L43](https://github.com/Bemly/toshllm/blob/main/examples/extensions/clock/server.py#L28-L43)
- [server.py（Places 示例）:106-L172](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/server.py#L106-L172)
- [extension.json（Places 示例）:72-L124](https://github.com/Bemly/toshllm/blob/main/examples/extensions/places/extension.json#L72-L124)

## 发布与安全

### 信任模型
- 用户批准的扩展可以在其运行环境中执行任意程序。
- 因此，本地工具应视为具有更高信任级别，但能力更窄：只提供完成业务所必需的最少工具。
- 不要把数据库密码、API 密钥、SSH 密钥或危险 shell 命令放入 tool description，因为描述可能出现在界面、日志或调试信息中。

### 推荐实践
- 使用 `secret` setting 保存凭据，由 Keychain 管理。
- 使用环境变量注入凭据，而非命令行参数。
- 对外部 API 调用增加超时、重试上限和错误码语义。
- 对文件访问增加类型、大小限制。
- 尽量返回结构化数据，减少大段明文。
- 对耗时任务暴露 cancel 或 status 字段，避免无限等待。
- 对可公开暴露的工具，先设计沙箱式输入：纯数值、受限名称、白名单路径。

### 与内置工具对比
| 维度 | BuiltIn | External MCP |
|---|---|---|
| 控制权 | 由引擎内置能力实现 | 由独立 MCP server 实现 |
| 可见性 | 通常由 `ChatToolsService` 和引擎控制 | 通过 `discoverTools` 注入 Chat |
| 安全边界 | 固定、有限、可审查 | 由 extension.json 和运行环境决定 |
| 扩展成本 | 需修改 ToshLLM 源码 | 可独立开发，标准库即可 |

**章节来源**
- [extensions.md:17-L72](https://github.com/Bemly/toshllm/blob/main/docs/extensions.md#L17-L72)
- [ChatToolsService.swift:153-L210](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L153-L210)

## 结语
开发 ToshLLM 的 MCP 扩展不需要复杂的网络框架。最简单的路径是从 clock 开始，确认 `initialize`、`tools/list`、`tools/call` 能正常工作；再参考 places 学习设置页面、环境变量、额外数据和 Agent 协作。始终牢记：MCP 扩展是受操作系统隔离的本地进程。它应当可信，但暴露出的能力应尽量狭窄、可审计、可扩展。

如果你只想让 Chat 调用一个简单工具，先改 clock；如果你要编排多个工具、分流问答并嵌入地图，再学习 places agent。当 schema 发生变化时，坚持可选新增、回退兼容，并用版本号和安全描述告知用户。