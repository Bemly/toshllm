# Agent 工具系统与权限控制

**本文引用的文件**

**本文引用的文件**   
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [JavaScriptSandboxService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift)
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)
- [ChatMessageViews.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift)
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [AgentContinuation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/AgentContinuation.swift)
- [AgentContinuationCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/AgentContinuationCard.swift)
- [SymPyEngineIntegrationTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyEngineIntegrationTests.swift)
- [SymPyToolsTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift)

## 目录
1. [引言](#引言)
2. [项目结构总览](#项目结构总览)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [端到端流程示例](#端到端流程示例)
8. [性能与安全约束](#性能与安全约束)
9. [排错指南](#排错指南)
10. [结论](#结论)

## 引言
本文档系统性梳理 ChatToolsService 作为 Agent 工具入口的统一调度机制，并说明它如何在聊天对话、工具执行、权限控制和前端卡片展示之间形成闭环。围绕四类内置能力展开：
- MCP 工具（远程或 stdio 模式）
- SymPy 符号计算工具
- Scientific NumPy/SciPy 工具
- JavaScript 沙箱工具

文档覆盖工具发现、参数 Schema 校验、运行时调度、结果标准化、权限审批流程、进程边界、序列化格式、超时与资源限制、可观测日志，以及常见失败路径的排查方法。

## 项目结构总览
该子系统的 Swift 源文件分布在两个功能域：
- `Sources/Chat`：对话、工具统一入口、工具服务、权限卡片、消息视图和展示层。
- `Sources/MCP`：MCP 服务器生命周期、JSON-RPC 路由、传输和来源安全模型。

```mermaid
graph TB
  chat["Sources/Chat"]
  mcp["Sources/MCP"]
  tests["Tests/ToshLLMTests"]
  sub_chat_services["工具服务实现<br/>SymPy / Scientific / JS 沙箱"]
  sub_mcp_server["MCP 服务与来源<br/>MCPService / MCPOrigin"]
  chat --> mcp
  chat --> tests
  mcp --> tests
```

图表来源
- [ChatToolsService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L200)
- [MCPService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L200)

章节来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [JavaScriptSandboxService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift)
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)
- [ChatMessageViews.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift)
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [AgentContinuation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/AgentContinuation.swift)
- [AgentContinuationCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/AgentContinuationCard.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)

## 核心组件
| 组件 | 主要职责 | 关键能力 |
|---|---|---|
| `ChatToolsService` | Agent 工具统一入口 | 工具发现、按调用上下文选择实现、参数 Schema 校验、超时与错误归一化、标准结果封装、触发权限检查 |
| `MCPService` | 管理远程或 stdio MCP 服务器 | 注册 MCP、启动/重启、JSON-RPC 消息路由、错误传播、可用性检测 |
| `MCPOrigin` | MCP 来源建模 | 描述 stdio/远程地址、名称、用途、来源验证、跨源隔离信息 |
| `SymPyToolsService` | 数学符号计算工具后端 | 解析与执行 SymPy 任务、约束表达式、标准化结构化结果 |
| `ScientificToolsService` | NumPy/SciPy 科学计算工具后端 | 向 Python 子进程发送数组/数值任务、序列化输入输出、限制规模 |
| `JavaScriptSandboxService` | JavaScript 运行环境 | 限制文件系统与网络访问、设置内存/CPU 约束、崩溃隔离 |
| `ToolPermissionCard` | 用户授权界面 | 首次授权、会话内一次性允许、全局允许与撤销、失败提示 |
| `ChatMessageViews` | 消息渲染 | 把工具执行结果、进度、错误映射为对话框内的 UI 元素 |
| `ToolCallPresentation` | 工具卡片展示 | 统一标题、状态、参数摘要、结果预览、折叠/展开 |
| `AgentContinuation` | 多轮 Agent 推进 | 根据工具执行结果生成后续系统提示、继续推理或追加消息 |

章节来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)
- [ChatMessageViews.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift)

## 架构总览
整体处理链路从对话发起开始，先识别是否需要工具，再做权限检查，随后交由 `ChatToolsService` 选择合适的工具实现，最终将执行结果标准化后回写到对话上下文并渲染为卡片。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Chat as "对话处理逻辑"
    participant Tools as "ChatToolsService"
    participant Perm as "ToolPermissionCard"
    participant Impl as "具体工具实现"
    participant View as "ChatMessageViews / ToolCallPresentation"

    User->>Chat: 发送含工具意图的消息
    Chat->>Tools: 请求工具列表与匹配候选
    Tools-->>Chat: 返回可用工具和参数 Schema
    Chat->>Perm: 检查工具是否需要显式授权
    Perm-->>Chat: 返回授权状态或等待审批
    Chat->>Tools: 携带已批准的工具名和参数运行
    Tools->>Impl: 分发到对应工具服务
    Impl-->>Tools: 返回原始结果或错误
    Tools-->>Chat: 标准化结构化结果
    Chat->>View: 更新工具卡片状态
    View-->>User: 在对话中呈现工具卡片与结果
```

图表来源
- [ChatToolsService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L200)
- [ToolPermissionCard.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L200)
- [ChatMessageViews.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift#L1-L200)
- [ToolCallPresentation.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L1-L200)

## 详细组件分析

### ChatToolsService：统一工具入口
`ChatToolsService` 是 Agent 侧所有外部能力的汇聚点。典型职责包括：
- 维护一个“工具注册表”：集中登记不同工具实现，供上层按名称或类别查找。
- 提供工具发现接口：列出当前环境下可用的工具及其参数 Schema。
- 完成运行时调度：接收工具名与参数，根据工具类型选择对称 Py、Numerical、JS 沙箱或 MCP 实现。
- 参数校验：按每个工具的 Schema 校验入参，避免无效或危险调用进入子进程。
- 错误归一化：将底层异常、超时、拒绝执行等统一转换为可观察的标准错误对象。
- 结果标准化：无论返回值来自文本、JSON、数组还是 MCP 协议响应，都会包装成统一的工具结果结构，便于 `ToolCallPresentation` 展示和下游继续推理使用。

关键设计要点
- 调度器应避免直接持有重型资源；重服务交给专用服务类。
- 工具执行需要记录调用元数据，包括工具名称、参数摘要、来源会话标识、开始结束时间。
- 失败路径应可区分“用户未授权”“工具不可用”“运行时错误”“结果被截断”等场景，以驱动不同的 UI 行为。

章节来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

### MCP 工具：MCPService 与 MCPOrigin
MCP 工具是外部语言客户端协议的能力聚合，支持两种载体：
- stdio 模式：通过启动本地子进程并交换 JSON-RPC。
- 远程模式：通过 HTTP/HTTP-like 通道连接远程 MCP 服务端。

#### 生命周期与注册
1. 配置加载：从应用配置读取 MCP 服务器条目。
2. 创建 `MCPOrigin`：明确来源类型、命令或地址、显示名称。
3. `MCPService` 启动：建立进程或连接、握手、发现工具和能力。
4. 工具暴露：把 MCP 工具转为平台内部工具，加入 `ChatToolsService` 的发现列表。
5. 心跳与健康检查：周期性探测是否仍在运行，必要时重启或上报不可用。

#### 消息路由
```mermaid
flowchart TD
  Start["收到 JSON-RPC 调用"] --> Parse["解析工具名与参数"]
  Parse --> CheckOrigin["校验来源与跨源策略"]
  CheckOrigin --> Allowed{"来源已允许？"}
  Allowed -->|否| Deny["拒绝并记录安全事件"]
  Allowed -->|是| Serialize["序列化为目标格式"]
  Serialize --> Transport["通过 stdio/远程传输发送"]
  Transport --> Response["解析响应或错误"]
  Response --> Map["映射为内部工具结果"]
  Map --> End["返回给调度器"]
```

图表来源
- [MCPService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L200)
- [MCPOrigin.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L200)

`MCPOrigin` 负责描述远端或进程来源，并参与以下安全检查：
- 名称与地址合法性校验。
- 来源分类：本地受控命令、第三方脚本、网络服务。
- 跨源隔离：不同 MCP 服务器之间不应共享会话敏感数据，除非显式授权。
- 权限审计：记录调用方来源，配合 `ToolPermissionCard` 做可见性决策。

章节来源
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)

### SymPy 符号计算工具
SymPy 工具用于数学表达式解析、符号推导和精确计算。它的重点不是快速数值循环，而是“可解释、可追溯”的数学语义。

#### 启动方式与进程边界
- 通常由独立进程运行，避免阻塞主线程；主程序只交换任务描述和结构化结果。
- 输入通常是受限的数学表达式或工具调用的抽象语法树。
- 输出应包含：表达式值、简化后的表达式、绘图数据或 LaTeX/KaTeX 标记，视工具卡片的模板而定。

#### 参数与错误处理
- 输入需要先经过表达式白名单或 AST 限制，阻止系统命令执行、任意 IO、网络访问。
- SymPy 解析异常应被捕获并转换为“语法不合法”“不支持的函数”“运算复杂度过高”等提示。

章节来源
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [SymPyEngineIntegrationTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyEngineIntegrationTests.swift)
- [SymPyToolsTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift)

### Scientific NumPy/SciPy 工具
Scientific 工具服务于向量化数值计算、统计建模、信号处理和科学绘图。它面向数组型输入和数值密集型任务，适合大规模矩阵与统计实验。

#### 进程与序列化
- 调用会落入独立的 Python 子进程，通过标准化请求体描述数组形状、数据类型和操作意图。
- 输入采用紧凑且稳定的序列化格式，以避免过大载荷影响调度器。
- 输出尽量使用有限尺寸的摘要；大图或大型数组可能仅返回缩略图、统计摘要和下载链接。

#### 资源与风险
- 需限制最大矩阵维度、内存上限和 CPU 时间。
- 若出现非法索引、类型不匹配、除零、数值溢出，应映射为用户友好的 SciPy/Numpy 风格错误。

章节来源
- [ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)

### JavaScript 沙箱工具
JavaScriptSandboxService 的目标是在受限环境中执行用户提供的脚本，例如简单脚本生成器、可视化辅助、轻量数据处理等。它必须维持严格的安全边界。

#### 安全边界
- 不允许直接访问宿主文件系统，除非授予极小范围的临时目录。
- 禁止无限制的出站网络访问；必要时通过代理或白名单 URL 控制。
- 启用内存上限和 CPU 时间限制，防止无限循环、暴力破解和渲染风暴。
- 脚本崩溃或被终止时不能泄漏父进程状态。

#### 执行流程
```mermaid
flowchart TD
  A["接受 JavaScript 脚本输入"] --> B["进行静态检查与许可规则校验"]
  B --> C{"是否安全？"}
  C -->|否| D["返回权限拒绝错误"]
  C -->|是| E["创建受限执行上下文"]
  E --> F["注入受限 API"]
  F --> G["执行脚本并捕获退出码"]
  G --> H{"是否正常完成？"}
  H -->|否| I["转交超时、内存或崩溃错误"]
  H -->|是| J["清理上下文并返回结构化结果"]
```

图表来源
- [JavaScriptSandboxService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L1-L200)

章节来源
- [JavaScriptSandboxService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift)

### 权限控制：ToolPermissionCard
`ToolPermissionCard` 承担人机协商环节：当模型尝试调用具有安全风险的工具时，不得静默放行，而应明确告知用户并获得授权。

#### 授权粒度
- 首次运行：对从未使用过的敏感工具，必须先弹出权限卡片。
- 会话内一次性允许：允许在当前对话中使用一次或若干次指定工具，但不跨越会话持久化。
- 全局允许：对可信作者编写的工具可长期信任，但仍应提供撤销入口。
- 撤销：一旦撤销，原已批准的调用应立即失败，UI 应显示“权限已撤销”的提示。

#### 哪些工具通常需要显式授权
- 任何对外部进程、网络、文件系统有副作用的工具。
- 默认情况下，建议让 MCP、Scientific、JavaScript 沙箱工具都需要确认；SymPy 如果仅限表达式计算且无副作用，可在默认策略中更宽松，但仍保留手动检查选项。

#### 审批流程图
```mermaid
flowchart TD
  S["检测到工具调用"] --> T["读取权限策略"]
  T --> U{"工具是否需要审批？"}
  U -->|否| V["直接继续"]
  U -->|是| W["检查已批准策略"]
  W --> X{"是否存在可用批准？"}
  X -->|是| Y["继续执行"]
  X -->|否| Z["显示 ToolPermissionCard"]
  Z --> AA{"用户是否授权？"}
  AA -->|是| Y
  AA -->|否| E["返回权限拒绝错误"]
```

图表来源
- [ToolPermissionCard.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L200)
- [ChatToolsService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L200)

章节来源
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)

### 展示对接：ChatMessageViews 与 ToolCallPresentation
执行结果并不直接以原始字符串流入消息流，而是经标准化后成为“工具卡片”。

- `ToolCallPresentation`：负责卡片标题、状态图标（待执行、进行中、成功、失败）、参数摘要、耗时、错误摘要和结果预览区。
- `ChatMessageViews`：决定工具卡片在消息历史中的位置、可展开详情、重试按钮、撤销授权入口。
- 结果类型丰富时可提供多种卡片模板，如表格、数值摘要、代码块、LaTeX/KaTeX 公式、地图或图形。

章节来源
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [ChatMessageViews.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift)

## 依赖关系分析
```mermaid
graph LR
  ChatToolsService["ChatToolsService"] --> MCPService["MCPService"]
  ChatToolsService --> SymPyToolsService["SymPyToolsService"]
  ChatToolsService --> ScientificToolsService["ScientificToolsService"]
  ChatToolsService --> JavaScriptSandboxService["JavaScriptSandboxService"]
  MCPService --> MCPOrigin["MCPOrigin"]
  ChatToolsService --> ToolPermissionCard["ToolPermissionCard"]
  ChatToolsService --> ToolCallPresentation["ToolCallPresentation"]
  ToolCallPresentation --> ChatMessageViews["ChatMessageViews"]
  ChatToolsService --> AgentContinuation["AgentContinuation"]
```

图表来源
- [ChatToolsService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L1-L200)
- [MCPService.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift#L1-L200)
- [MCPOrigin.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift#L1-L200)
- [ToolPermissionCard.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift#L1-L200)
- [ToolCallPresentation.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L1-L200)
- [ChatMessageViews.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift#L1-L200)
- [AgentContinuation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/AgentContinuation.swift)

章节来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [ChatMessageViews.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift)
- [AgentContinuation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/AgentContinuation.swift)

## 端到端流程示例
以下是一个完整调用链示例，假设用户在对话中要求系统进行符号计算：

1. 模型解析消息并判断需要 SymPy 工具。
2. `ChatToolsService` 检索可用工具及参数 Schema。
3. 权限检查发现 SymPy 工具在当前策略下需要确认。
4. 显示 `ToolPermissionCard`，用户点击允许。
5. `ChatToolsService` 构建规范化调用请求并转发给 `SymPyToolsService`。
6. 子进程执行表达式解析与求解，返回结构化结果。
7. 调度器把结果转为卡片：包含结果表达式、耗时和错误警告（如有）。
8. `ChatMessageViews` 在消息列表中插入卡片；`ToolCallPresentation` 负责交互细节。
9. `AgentContinuation` 根据结果生成下一轮系统提示或追加自然语言结论。
10. 下一次对话轮次继承已写入的上下文内容继续推理。

对于 MCP 工具，第 5 步变为经 `MCPService` 序列化 JSON-RPC，并通过选定的 stdio/远程通道发送到目标 MCP 服务器。

章节来源
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [ChatMessageViews.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift)
- [AgentContinuation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/AgentContinuation.swift)

## 性能与安全约束

### 通用调度与可观测性
- 每个工具调用应记录名称、参数摘要、来源会话、进程 ID、起止时间、延迟、字节量、错误码。
- 长耗时工具应支持中断和取消信号，并尽快释放进程资源。
- 超大结果应在服务层截断，避免把 GB 级字符串塞进聊天消息。

### 超时与资源限制
- MCP：单次 RPC 调用应设置较短超时，连接失败应快速重试或降级。
- SymPy：限制表达式深度、求解时间和内存使用；复杂积分或代数运算应给出进度和预估时长。
- Scientific：限制数组体积、迭代次数；超出限制时返回“计算规模过大”而不是崩溃。
- JavaScript：设置内存上限、CPU 上限和网络白名单；长时间无 I/O 应视为疑似死循环并中止。

### 安全边界
- 工具执行不应隐式继承聊天应用的全部主机能力。
- 对文件、网络、环境变量、进程枚举等操作必须显式授权。
- 跨源 MCP 服务器不得共享认证凭据，除非由用户明确选择。

[本节为通用指导，不直接分析特定源码文件]

## 排错指南

### MCP 服务端未启动或断开
**现象**
- 工具始终处于加载中或报错。
- 工具列表为空或某台 MCP 不稳定。

**排查步骤**
1. 检查配置的命令或远程地址是否正确。
2. 查看 MCP 服务的健康状态和最近一次启动日志。
3. 确认网络连通性和证书配置。
4. 如果是 stdio，确认依赖工具链存在且可执行。
5. 若问题反复发生，观察 `MCPOrigin` 的跨源策略是否误拦了来源。

章节来源
- [MCPService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPService.swift)
- [MCPOrigin.swift](https://github.com/Bemly/toshllm/blob/main/Sources/MCP/MCPOrigin.swift)

### JavaScript 沙箱权限拒绝或脚本超时
**现象**
- 执行被立即拒绝。
- 控制台提示内存超限、网络被拒、CPU 时间耗尽。

**排查步骤**
1. 检查脚本中是否触发了受限 API。
2. 确认是否有必要的权限标签，例如允许只读临时文件或限定域名网络访问。
3. 降低算法复杂度，增加分步执行，避免单脚本过长时间运行。
4. 查看崩溃日志中退出码，区分内存限制、超时、未捕获异常。
5. 如确需更多能力，优先更换为更合适的内置工具，而不是扩大 JS 沙箱权限。

章节来源
- [JavaScriptSandboxService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift)
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)

### SymPy 解析异常或计算异常
**现象**
- “无法解析表达式”“不支持函数”“运算太复杂”。

**排查步骤**
1. 检查用户输入的数学表达式是否符合 SymPy 的输入约定。
2. 确认没有夹带 Shell 命令、IO 操作或任意 Python 语句。
3. 拆分大表达式或小问题逐步求解。
4. 如果涉及浮点近似，考虑先做解析再求值。
5. 使用单元测试覆盖表达式语法边界，参考现有 SymPy 测试文件。

章节来源
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [SymPyEngineIntegrationTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyEngineIntegrationTests.swift)
- [SymPyToolsTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift)

### Scientific 工具数组越界或内存不足
**现象**
- 报数组形状不匹配、除零或内存不足。
- 计算卡住。

**排查步骤**
1. 核对输入数组维度和数据类型。
2. 避免瞬时创建超大型中间数组。
3. 分批计算或使用稀疏表示。
4. 降低迭代次数或改用近似算法。
5. 在服务端调整并记录内存与耗时指标，便于容量规划。

章节来源
- [ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)

### 权限被撤销后工具调用失败
**现象**
- 之前能用的工具突然提示权限不足。
- 用户撤回全局允许。

**排查步骤**
1. 确认当前会话是否属于已被清除的一次性授权。
2. 重新打开 `ToolPermissionCard` 并选择正确的授权粒度。
3. 区分“权限拒绝”与“工具不可用”，前者应由权限状态修复，后者应由 MCP/服务健康检查处理。
4. 检查权限策略变更后是否有缓存未刷新。

章节来源
- [ToolPermissionCard.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolPermissionCard.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)

## 结论
ChatToolsService 通过集中发现和调度各类工具，把复杂的进程、网络、序列化和安全判断收敛到统一接口。配合 `ToolPermissionCard`，系统可以在用户体验与安全性之间取得平衡：敏感能力默认谨慎放行，同时保留灵活的一次性或全局授权。MCPService 与 MCPOrigin 保证了 MCP 服务器的可插拔来源管理；SymPy、Scientific、JavaScriptSandbox 三类服务则分别聚焦数学推导、数值计算与脚本执行，并以进程隔离和强约束降低滥用风险。最终，`ToolCallPresentation` 和 `ChatMessageViews` 将内部结构化结果转化为可直接阅读的工具卡片，再由 `AgentContinuation` 把结果注入下一轮对话，使工具调用真正融入智能对话闭环。