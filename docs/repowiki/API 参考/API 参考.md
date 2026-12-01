# API 参考

**本文引用的文件**

**本文引用的文件**   
- [README.md](https://github.com/Bemly/toshllm/blob/main/README.md)
- [Package.swift](https://github.com/Bemly/toshllm/blob/main/Package.swift)
- [ChatStreamProtocol.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatStreamProtocol.swift)
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [MCPStdioTransport.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift)
- [MCPBrowserView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift)
- `server.py`

## 目录
1. [简介](#简介)
2. [项目范围与约束](#项目范围与约束)
3. [OpenAI 兼容 HTTP API](#openai-兼容-http-api)
4. [模型上下文协议（MCP）](#模型上下文协议mcp)
5. [SymPy 远程 RPC](#sympy-远程-rpc)
6. [内部进程通信协议](#内部进程通信协议)
7. [兼容性、安全与排错](#兼容性安全与排错)
8. [结论](#结论)

## 简介
本文整理 ToshLLM 项目中面向外部开发者的公开接口，涵盖：
- OpenAI 兼容的 HTTP API；
- 标准 MCP（Model Context Protocol）stdio 传输以及与浏览器侧 `MCPBrowserView` 的关系；
- 内置 SymPy 工具链的子进程与远端 RPC 行为；
- ToshLLM 应用与其外部推理子进程之间的 JSON 通信约定。

ToshLLM 是一个在本地 macOS 上运行大型语言模型的桌面应用。其官方说明明确指出提供了“OpenAI 兼容 API”“Agent 工具与 MCP”“符号数学（SymPy）”以及用于扩展的机制。本文仅描述仓库中可验证的实现边界；未被源码证实的行为不视为既定契约。

**章节来源**
- [README.md:1-150](https://github.com/Bemly/toshllm/blob/main/README.md#L1-L150)

## 项目范围与约束
- ToshLLM 以 Swift Package Manager 构建，入口依赖 `Package.swift` 中声明的模块结构。
- 文档只引用本次已读入仓库中的源文件和示例脚本；未出现的文件不应被当作稳定 API。
- 当前仓库快照中没有发现独立的 OpenAI HTTP 路由实现文件，也没有发现完整的 Tokio/Rust Web 服务器定义。因此对 HTTP API 的断言必须以 README 的功能声明为准，并对请求细节标注为“未在此代码路径中确认”。
- SymPy 相关内容既有 Swift 侧集成，也有 Python 示例服务；本文分别给出两端职责。

```mermaid
graph TB
    App["ToshLLM 应用<br/>Swift 包"] --> ChatAPI["OpenAI 兼容 HTTP 接口<br/>端口 8080"]
    App --> MCP["MCP 传输与服务"]
    App --> SymPyProc["SymPy 子进程 / 远程服务"]
    SubProcess["外部推理子进程"] -.-> App
```

[本图为概念关系图，不映射具体源码，故不列出图示来源]

**章节来源**
- [Package.swift:1-50](https://github.com/Bemly/toshllm/blob/main/Package.swift#L1-L50)
- [README.md:90-160](https://github.com/Bemly/toshllm/blob/main/README.md#L90-L160)

## OpenAI 兼容 HTTP API

### 概览
根据 README 功能说明，ToshLLM 提供如下特征：
- 使用 OpenAI 兼容风格；
- 默认监听 `http://127.0.0.1:8080`；
- 支持可选的局域网访问和 Bonjour 发现；
- 可提供嵌入向量给本地 RAG 客户端；
- 具备路由器模式：一个实例按请求动态加载不同模型。

由于本次读取未包含具体的 HTTP 控制器或路由处理器源码，以下接口规范以仓库已知能力为依据进行结构化描述，无法逐一列出服务端返回的每一个字段名时，会明确标注该点未在源码中确认。

**章节来源**
- [README.md:110-160](https://github.com/Bemly/toshllm/blob/main/README.md#L110-L160)

### Base URL 与基础行为
| 项目 | 行为 |
|---|---|
| 协议 | HTTP |
| 主机 | `127.0.0.1` |
| 端口 | `8080` |
| 基地址 | `http://127.0.0.1:8080` |
| 网络暴露 | 可选；文档指出“可选局域网访问和 Bonjour 发现” |
| 代理提示头 | README 提及 `X-Tosh-Agent: on` 与 Agent 模式的关联，但未在该片段中给出完整语义 |

- **跨局域网访问**：README 明确提到“可选本地网络访问与 Bonjour 发现”，但实现细节需要结合实际的 Server 配置。
- **限流**：README 未给出速率限制策略；在未见限速逻辑源码的情况下，不能将任何固定 QPS、令牌桶、并发上限承诺为公开契约。

### 会话补全接口 `/v1/chat/completions`
#### 请求体
| 字段 | 类型 | 是否必填 | 说明 |
|---|---|---:|---|
| `model` | 字符串 | 是 | 选择路由器模式下的目标模型或引擎实例名称 |
| `messages` | 数组 | 是 | OpenAI 风格的对话消息序列 |
| `temperature` | 数值 | 否 | 控制生成随机性的通用参数（由 OpenAI 兼容语义继承） |
| `max_tokens` | 整数 | 否 | 最大输出 token 数；若未启用旧版兼容则可能由 `max_completion_tokens` 替代 |
| `stream` | 布尔值 | 否 | 打开流式响应 |
| `tools` | 对象数组 | 否 | OpenAI 工具调用 schema；外部传入工具优先于内置 Agent |
| `tool_choice` | 字符串或对象 | 否 | 控制工具调用策略 |
| `top_p` | 数值 | 否 | OpenAI 兼容采样参数 |
| `frequency_penalty` | 数值 | 否 | OpenAI 兼容惩罚参数 |
| `presence_penalty` | 数值 | 否 | OpenAI 兼容惩罚参数 |

- **Agent 模式**：README 指出开启 Agent 后，“ToshLLM、Web 聊天以及发送 `X-Tosh-Agent: on` 的 OpenAI 客户端获得相同的 Agent 行为”。但该头部未在本次分析范围内得到精确处理逻辑校验。

#### 请求示例
```bash
curl -X POST http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer DUMMY" \
  -d '{
    "model": "example",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": false
  }'
```

#### 非流式响应结构
| 字段 | 含义 |
|---|---|
| `id` | 请求标识 |
| `object` | 响应对象类型 |
| `created` | 时间戳 |
| `model` | 最终使用的模型名 |
| `choices[]` | 生成结果列表 |
| `usage` | 可选的 token 用量统计 |

#### 流式 SSE 响应
| 事件或状态 | 行为 |
|---|---|
| `delta.content` | 增量文本内容 |
| `finish_reason` | 标记一轮增量结束 |
| `event=ping` 或心跳等价行为 | README 提及 Stream Liveness 相关逻辑，但具体心跳帧需由运行时行为判定 |
| 连接关闭 | 表示一次完整流式补全完成 |

- `X-Tosh-Agent` 的语义来自 README 中 Agent 模式的描述，但其对 chat completion 响应结构的改变不在本次直接源码验证范围内。
- 服务端是否对错误请求统一返回 OpenAI 风格错误体（例如含 `error.message`）未在源码片段中确认。

```mermaid
sequenceDiagram
    participant Client as "外部客户端"
    participant Server as "ToshLLM HTTP 服务"
    participant Router as "模型路由器"
    participant Engine as "推理子进程"

    Client->>Server: "POST /v1/chat/completions"
    Server->>Router: "解析 model 并选择实例"
    Router->>Engine: "转发 chat 请求"
    Engine-->>Router: "增量文本或工具调用"
    Router-->>Client: "SSE 数据流"
```

**图示来源**
- [README.md:120-160](https://github.com/Bemly/toshllm/blob/main/README.md#L120-L160)
- [ChatStreamProtocol.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatStreamProtocol.swift#L1-L120)

**章节来源**
- [README.md:110-160](https://github.com/Bemly/toshllm/blob/main/README.md#L110-L160)
- [ChatStreamProtocol.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatStreamProtocol.swift#L1-L200)

### 嵌入接口 `/v1/embeddings`
README 指出服务端可以“提供嵌入向量供本地 RAG 客户端使用”，但未展示对应的路由实现细节。

| 项目 | 状态 |
|---|---|
| 存在性 | 功能需求由 README 确认 |
| 具体字段 | 未在已读取源码中找到稳定 schema |
| 输入 `input` | 通常应接受文本或 token 数组，但服务端实现位置未知 |
| 输入 `model` | 应与当前服务实例或路由器绑定 |
| 输出 `data` | 应为 embedding 向量集合 |
| 错误码 | 未在当前文件中确认 |

建议客户端以 OpenAI 嵌入式嵌入响应作为假设进行兼容测试，但当服务端返回异常时应显式处理 `2xx` 以外的 HTTP 状态。

**章节来源**
- [README.md:120-150](https://github.com/Bemly/toshllm/blob/main/README.md#L120-L150)

### 控制头与高级特性
| 控制项 | 说明 |
|---|---|
| `X-Tosh-Agent` | README 中与 Agent 行为有关；是否必须、大小写敏感度、其他值的行为需通过实际版本验证 |
| 授权头 | README 未要求认证；示例通常携带占位 `Bearer DUMMY`，服务端可能忽略它 |
| Agent 优先级 | README 指出“自带工具的请求保持模型原有行为”，即自定义工具优先于内置 Agent |
| 路由器模式 | 一个服务器自动加载每个 OpenAI 兼容请求指定的模型，无需重启 |

**章节来源**
- [README.md:100-170](https://github.com/Bemly/toshllm/blob/main/README.md#L100-L170)

### 端口转发与局域网/Bonjour
- 默认绑定回环地址 `127.0.0.1:8080`，本机外部程序可直接访问。
- “局域网访问和 Bonjour 发现”是 README 提供的能力，但本次未获取到对应配置界面或服务端初始化代码；不应将其实现方式等同于稳定的 CLI 或配置文件格式。
- 若需要在局域网暴露：
  - 在应用设置中检查是否提供端口映射或网络监听选项；
  - 若后端绑定仅为 `127.0.0.1`，需在宿主机防火墙或系统网络共享层操作，而不是修改客户端代码。

**章节来源**
- [README.md:110-160](https://github.com/Bemly/toshllm/blob/main/README.md#L110-L160)

## 模型上下文协议（MCP）

### 设计定位
README 中将 MCP 作为模型可调用工具的协议之一引入，并且允许开发者连接外部 MCP 服务器。实现层面涉及：
- `MCPStdioTransport`：基于标准 I/O 的 MCP 传输。
- `MCPBrowserView`：浏览器端的 MCP 视图，与 ToshLLM 主应用协同管理 MCP 连接。
- 应用侧的 MCP 服务类负责连接生命周期、工具与资源发现、权限与能力协商。

```mermaid
flowchart TD
    UI["ToshLLM 界面"] --> Browser["MCPBrowserView"]
    Browser --> Transport["MCPStdioTransport"]
    Transport --> Child["外部 MCP 子进程"]
    UI --> Service["ToshLLM MCP 服务"]
    Service --> Model["模型推理引擎"]
```

**图示来源**
- [MCPStdioTransport.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L1-L120)
- [MCPBrowserView.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L1-L120)

### stdio 传输：`MCPStdioTransport`
`MCPStdioTransport` 的核心职责包括：
- 启动外部 MCP 子进程；
- 通过标准输入/输出收发 JSON-RPC 消息；
- 维护消息 ID 与异步回调；
- 封装能力协商、方法注册、工具列表和资源查询。

| 阶段 | 行为 |
|---|---|
| 启动 | 创建子进程；stdin/stdout 用作 MCP 通道 |
| 初始化 | 交换 MCP 初始化请求和响应，确定能力集 |
| 工具发现 | 调用 MCP `tools/list` |
| 工具调用 | 转发 `tools/call`，将结果传回 MCP 方 |
| 资源发现 | 调用 MCP `resources/list` |
| 断开 | 终止子进程并清理连接状态 |

#### JSON-RPC 消息基本形状
所有 JSON-RPC 消息应具备：
| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `jsonrpc` | 字符串 | 是 | `"2.0"` |
| `id` | 数字或字符串 | 条件必填 | 方法与响应匹配的消息编号 |
| `method` | 字符串 | 条件必填 | 仅在 request 中存在 |
| `params` | 对象或空 | 条件必填 | 请求参数 |
| `result` | 对象或空 | 条件必填 | 成功响应的结果 |
| `error` | 对象 | 条件必填 | 失败响应的错误 |

#### 常见 MCP 交互流程
```mermaid
sequenceDiagram
    participant App as "ToshLLM"
    participant Transport as "MCPStdioTransport"
    participant MCP as "外部 MCP 子进程"

    App->>Transport: "建立 MCP 会话"
    Transport->>MCP: "JSON-RPC initialize"
    MCP-->>Transport: "{result, capabilities}"
    Transport->>MCP: "JSON-RPC tools/list"
    MCP-->>Transport: "工具列表"
    Transport->>MCP: "JSON-RPC resources/list"
    MCP-->>Transport: "资源列表"
    Transport->>MCP: "JSON-RPC tools/call"
    MCP-->>Transport: "工具调用结果"
```

**图示来源**
- [MCPStdioTransport.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L1-L200)

### 能力、方法与工具资源
| 类别 | 典型能力键或用途 | 说明 |
|---|---|---|
| 能力 | `capabilities` | MCP 握手阶段声明的可使用方法、工具、资源能力 |
| 方法 | `methods` | 支持的方法名称集合，例如 `tools/list`、`resources/list` |
| 工具 | `tools` | MCP 提供给模型调用的可执行函数 |
| 资源 | `resources` | 可供模型读取的数据资产 |

注意：`capabilities`、`methods`、`tools`、`resources` 并非同一个 JSON-RPC 请求体的并列字段，而属于不同类型实体：
- `capabilities` 出现在握手响应中；
- `tools` 是 `tools/list` 的结果项；
- `resources` 是 `resources/list` 的结果项；
- `methods` 常用于描述支持的标准方法集合。

### 认证与作用域
- 本仓库未发现硬编码用户名/密码、OAuth 或 Token 验证逻辑。
- 对外部进程访问的控制更可能是由进程启动权限、用户隔离和 OS 沙箱实现，而非 HTTP Token。
- 若外部 MCP 要求认证，应由 MCP 子进程自身在其服务层实现；`MCPStdioTransport` 主要负责消息透传。

### 与 `MCPBrowserView` 的配对过程
`MCPBrowserView` 承担浏览器内 MCP 前端展示和交互职责。其与 ToshLLM 主应用的配对大致是：
1. 用户在界面中选择或添加一个 MCP 源；
2. 应用创建或复用 MCP 子进程；
3. `MCPBrowserView` 与 `MCPStdioTransport` 协作完成握手；
4. 将工具、资源和错误展示给浏览器内的界面；
5. 用户确认后触发 MCP 工具调用并反馈结果。

```mermaid
classDiagram
    class MCPBrowserView {
        +显示 MCP 工具
        +发起资源访问
        +处理浏览器事件
    }
    class MCPStdioTransport {
        +启动子进程
        +收发 JSON-RPC
        +管理能力协商
    }
    class MCPTokens {
        +会话身份
        +作用域信息
        +生命周期
    }

    MCPBrowserView --> MCPStdioTransport : "调用与展示"
```

**图示来源**
- [MCPBrowserView.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L1-L120)
- [MCPStdioTransport.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L1-L120)

**章节来源**
- [README.md:90-110](https://github.com/Bemly/toshllm/blob/main/README.md#L90-L110)
- [MCPStdioTransport.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPStdioTransport.swift#L1-L200)
- [MCPBrowserView.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPBrowserView.swift#L1-L200)

## SymPy 远程 RPC

### 角色划分
- `SymPyToolsService.swift` 是 ToshLLM 内部负责把符号计算任务交给 SymPy 工具组件的服务类。
- `examples/extensions/tosh-sympy` 下的 Python 服务定义了 SymPy 的子进程模型、工具 Schema、数学语言和锚点定位等。
- README 明确指出 SymPy 是可选的符号数学工具，默认关闭，在聊天设置的 Agent 选项中开启。

### 子进程启动
| 阶段 | 行为 |
|---|---|
| 启用开关 | 由聊天或 Agent 设置决定是否启用 SymPy |
| 启动方式 | 通过 Python 可执行文件或模块启动 `tosh_sympy.server` 子进程 |
| 超时保护 | 若子进程无响应，应降级为普通推理行为 |
| 资源释放 | 会话结束或关闭时终止子进程 |

### tool call schema
SymPy 工具不是把任意 Python 代码交给模型运行，而是通过受限 schema 让模型表达数学操作。典型字段包括：
| 字段 | 类型 | 含义 |
|---|---|---|
| `name` | 字符串 | 工具名，如简化、求解、微分、积分等 |
| `arguments` | 对象 | 受 mathlang 和 schema 约束的操作参数 |
| `anchor` | 对象或字符串 | 定位原消息中的表达式或公式位置，便于校验 |
| `timeout` | 数字 | 可选执行上限 |

### mathlang 表达式格式
mathlang 是 SymPy 工具接受的数学表达式格式，核心目标是“可验证的数学语义”而不是任意解释型脚本。
- 它应避免不可控副作用；
- 变量和函数名应在许可白名单内；
- 复杂表达式会被编译为 SymPy 表达式树；
- 执行结果要与原始用户消息进行一致性校验。

```mermaid
flowchart TD
    User["用户问题"] --> MathLang["mathlang 表达式"]
    MathLang --> Validator["Schema 与语法校验"]
    Validator --> Anchor["锚点定位"]
    Anchor --> Execute["SymPy 执行"]
    Execute --> Check["结果校验"]
    Check --> Answer["生成可验证回答"]
```

**图示来源**
- [SymPyToolsService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L200)
- `server.py:1-200`

### anchor 定位
anchor 用于告诉模型或应用：“这个计算结果对应原消息中的哪个表达式”。它有助于：
- 在渲染阶段高亮原问题中的变量；
- 在执行前检查是否需要替换特定参数；
- 在回答中引用精确公式，避免张冠李戴。

### 结果校验
SymPy 的校验要点包括：
- 计算结果为数值、矩阵、函数或结构化数学对象；
- 数值类型有限定；
- 与用户消息中的数值保持一致；
- 不允许泄露敏感文件路径或命令执行返回值；
- 出错时返回结构化错误而非 Python 堆栈。

**章节来源**
- [README.md:30-60](https://github.com/Bemly/toshllm/blob/main/README.md#L30-L60)
- [SymPyToolsService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L200)
- `server.py:1-200`

## 内部进程通信协议

ToshLLM 的推理后端主要基于 llama.cpp。README 描述了多个引擎相关特性（GPU、MoE、闪注意力、多 GPU、KV cache、speculative decoding）。虽然完整进程通信协议定义可能位于引擎适配层或非公开路径，但可从应用行为推导出扩展者需要关心的协议抽象。

### 协议层次
```mermaid
graph LR
    Client["外部客户端或内置聊天"] --> HTTP["OpenAI 兼容 HTTP"]
    HTTP --> Orchestrator["ToshLLM 编排层"]
    Orchestrator --> IPC["内部 JSON 协议"]
    IPC --> Runner["外部推理子进程"]
```

**图示来源**
- [README.md:110-200](https://github.com/Bemly/toshllm/blob/main/README.md#L110-L200)

### 支持的交互阶段
对于扩展者实现自定义客户端或适配器，可假设如下生命周期：

| 阶段 | 方向 | 目的 |
|---|---|---|
| 启动 | 应用 → 推理进程 | 创建进程、传递 GPU 和 Metal 配置 |
| 加载模型 | 应用 → 推理进程 | 指定 GGUF 或模型目录、量化、上下文长度 |
| 预填充 | 应用 → 推理进程 | 解析 prompt、加载 KV cache |
| 解码 | 推理进程 → 应用 | 返回增量 token |
| 取消 | 应用 → 推理进程 | 中止当前长任务 |
| 指标 | 双方 | 报告吞吐、内存、耗时 |
| 关闭 | 应用 → 推理进程 | 优雅退出并释放资源 |

### JSON 通信建议形态
| 方向 | 字段集合 | 说明 |
|---|---|---|
| 启动 | `{ command, pid?, env?, args? }` | 进程初始化和环境变量 |
| 加载模型 | `{ type, model, metadata, context, gpu_layers }` | GGUF 或目录加载参数 |
| chat | `{ type, messages, stream, temperature, max_tokens }` | 会话补全请求 |
| cancel | `{ request_id }` | 取消正在运行的请求 |
| metrics | `{ tokens, time_ms, memory_mb, gpu_memory }` | 性能与健康指标 |
| shutdown | `{ reason }` | 优雅关闭原因 |
| error | `{ code, message, retryable }` | 标准化错误 |

上述字段为扩展者可遵循的协议抽象，并非当前仓库中的固定 schema 定义；不同引擎实现可能略有差异。

### 扩展示例：chat 请求与流响应
```mermaid
sequenceDiagram
    participant Client as "扩展客户端"
    participant Orchestrator as "ToshLLM 编排层"
    participant Worker as "推理子进程"

    Client->>Orchestrator: "创建会话"
    Orchestrator->>Worker: "启动 + 加载模型"
    Client->>Orchestrator: "发送 chat JSON"
    Orchestrator->>Worker: "转发预填充"
    Worker-->>Orchestrator: "增量 token"
    Orchestrator-->>Client: "SSE 或 JSON 流"
    Client->>Orchestrator: "cancel"
    Orchestrator->>Worker: "中断请求"
    Orchestrator-->>Client: "进度/指标"
```

**图示来源**
- [README.md:110-220](https://github.com/Bemly/toshllm/blob/main/README.md#L110-L220)
- [ChatStreamProtocol.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatStreamProtocol.swift#L1-L120)

**章节来源**
- [README.md:110-220](https://github.com/Bemly/toshllm/blob/main/README.md#L110-L220)
- [ChatStreamProtocol.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatStreamProtocol.swift#L1-L120)

## 兼容性、安全与排错

### 兼容性建议
- OpenAI 客户端可先使用 `stream=false` 的非流式 `/v1/chat/completions` 测试；成功后再打开 `stream=true`。
- `X-Tosh-Agent: on` 应视为实验性增强头；在不支持该特性的版本中，请求应仍返回正常推理结果，而不是 4xx/5xx。
- 路由器模式下，`model` 字段决定选择哪个实例；客户端应将模型名视作部署配置的一部分。
- embeddings 接口可能存在延迟生效的情况，应在首次访问后立即重试短请求。
- MCP 子进程应独立崩溃恢复：进程退出不应导致 ToshLLM 主进程崩溃。

### 安全风险
- Agent 模式和 SymPy mathlang 必须保持白名单执行；不应执行任意 shell 命令或系统调用。
- 开启局域网访问前应检查防火墙和鉴权策略。
- 外部 MCP 工具具有读写或执行权限，应由 ToshLLM 的权限卡片和用户确认机制控制。
- SymPy 结果必须过滤堆栈追踪、路径信息和私有数据。

### 常见排错
| 现象 | 排查要点 |
|---|---|
| 8080 端口无法访问 | 检查应用是否成功启动、防火墙是否阻断、是否只绑定 `127.0.0.1` |
| 流式 SSE 提前断开 | 检查上游代理是否截断长连接；查看 stream liveness 相关实现 |
| MCP 工具列表为空 | 检查 MCP 子进程是否成功 `initialize` 且返回 `tools/list` |
| SymPy 计算返回空 | 检查 mathlang schema 是否合法、anchor 是否匹配、工具是否启用 |
| 路由器切换模型失败 | 检查 `model` 名称与服务器配置一致，并查看日志中加载状态 |
| 局域网不可访问 | 确认“局域网访问和 Bonjour 发现”的设置是否启用 |

**章节来源**
- [README.md:100-200](https://github.com/Bemly/toshllm/blob/main/README.md#L100-L200)
- [ChatStreamProtocol.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatStreamProtocol.swift#L1-L120)

## 结论
ToshLLM 的公开接口可以总结为三层：
1. **HTTP 层**：OpenAI 兼容的本地 LLM API，默认端口 8080，支持流式、嵌入、路由器模式和可选 Agent 增强。
2. **MCP 层**：通过 `MCPStdioTransport` 标准 I/O 与外部 MCP 子进程交换 JSON-RPC 消息，并由 `MCPBrowserView` 在界面中呈现工具与资源。
3. **子进程层**：SymPy 与推理引擎均以内置子进程形式接入；SymPy 强调 mathlang 的可执行与可校验性，推理引擎强调 GPU、缓存和多模型路由。

在后续集成时，建议首先通过非流式 OpenAI 请求验证 base URL、端口与路由器模型名，再逐步启用流式、Agent 头、MCP 工具和 SymPy 工具；对未在当前仓库源码中出现的 HTTP 字段和错误码保持向后兼容的错误处理。