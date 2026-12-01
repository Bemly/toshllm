# JavaScript 沙箱服务

**本文引用的文件**

**本文引用的文件 **
- [JavaScriptSandboxService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift)
- [ChatNative.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift)
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [ToshLLMTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests.swift)
- [ChatToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift)
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [MathGrounding.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift)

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
10. [附录：使用边界与数学真实性保障](#附录使用边界与数学真实性保障)

## 引言
本文件面向需要理解或维护 ToshLLM 中 JavaScript（JS）计算能力的工程读者。该 JS 能力不是通用脚本执行平台，而是一个最小能力的内部工具：用于在 Chat 工具链中运行“可限制范围的 JS 计算或格式化任务”，并作为 SymPy/Scientific/工具系统并列的补充能力存在。

安全设计的关键是：**不信任 Agent 生成的代码、输入和输出**。JS 沙箱负责执行过程隔离和能力裁剪；而 MathGrounding 则负责校验最终数字答案的真实性，即使 JS 被执行过，也不能绕过其约束。

## 项目结构
JS 沙箱能力主要分布在 Chat 层，由一个枚举型服务暴露工具接口，由 Chat 控制器路由调用，并由 UI 呈现结果。与其协同的是 SymPy、Scientific 工具服务以及 MathGrounding 真实性检查逻辑。

```mermaid
graph TB
    UI["聊天界面与工具卡片"]
    ChatNative["ChatNative<br/>请求路由"]
    ToolRegistry["工具能力注册表"]
    JSBox["JavaScriptSandboxService<br/>最小能力执行层"]
    SymPy["SymPyToolsService<br/>符号计算"]
    Scientific["ScientificToolsService<br/>科学计算"]
    MathG["MathGrounding<br/>数字答案真实性检查"]

    UI --> ChatNative
    ChatNative --> ToolRegistry
    ToolRegistry --> JSBox
    ToolRegistry --> SymPy
    ToolRegistry --> Scientific
    ChatNative --> MathG
```

**图表来源**
- [ChatNative.swift:1740-1765](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1765)
- [ChatNative.swift:4535-4560](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L4535-L4560)
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)
- [JavaScriptSandboxService.swift:8-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L8-L61)

**章节来源**
- [ChatNative.swift:1120-1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1120-L1140)
- [ChatNative.swift:1740-1765](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1765)
- [ChatNative.swift:4535-4560](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L4535-L4560)
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)

## 核心组件
| 组件 | 职责 | 关键行为 |
|---|---|---|
| `JavaScriptSandboxService` | 暴露 JS 工具名称、执行入口和回复格式化工具 | 提供 `toolName`、`execute(arguments:) -> async ToolExecutionResult`、`formatReply(logs:result:error:)`，并定义最大输出字符数常量 |
| `ChatNative` | 解析工具调用、注册 JS 工具、调度执行 | 将 `JavaScriptSandboxService.toolName` 加入可用工具列表，并在收到同名请求时调用 `execute(arguments:)` |
| `ToolCallPresentation` | 渲染 JS 工具的展示样式 | 当工具名称匹配 JS 工具名时走专属渲染分支 |
| `SymPyToolsService` / `ScientificToolsService` | 提供更强大的符号与数值计算能力 | 与 JS 沙箱并列，但不应被 JS 替代所有计算需求 |
| `MathGrounding` | 验证最终数值回答是否与真实数学一致 | 禁止把未经验证的 JS 计算结果当作最终不可质疑的答案 |

**章节来源**
- [JavaScriptSandboxService.swift:8-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L8-L61)
- [ChatNative.swift:1120-1140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1120-L1140)
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)

## 架构总览
JS 沙箱处于 Chat 工具链内部。Agent 可以生成 JS 代码片段，但该代码必须通过 JS 沙箱这个受控通道进入应用；主进程并不直接执行任意 JS。执行结束后，输出会被截断、格式化，并作为 `ToolExecutionResult` 回到 Chat 层。若最终结果包含数字断言，还需要经过 MathGrounding 的真实性和准确性检验。

```mermaid
sequenceDiagram
    participant Agent as "Agent"
    participant UI as "聊天界面"
    participant ChatN as "ChatNative"
    participant JSS as "JavaScriptSandboxService"
    participant Presenter as "ToolCallPresentation"
    participant MG as "MathGrounding"

    Agent->>UI: "提出计算或格式化请求"
    UI->>ChatN: "发起工具调用"
    ChatN->>ChatN: "识别 JavaScriptSandboxService.toolName"
    ChatN->>JSS: "execute(arguments)"
    JSS-->>ChatN: "ToolExecutionResult"
    ChatN->>Presenter: "渲染工具返回结果"
    ChatN->>MG: "对数字断言执行真实性检查"
    MG-->>ChatN: "确认或修正数学结论"
    ChatN-->>UI: "呈现最终消息"
```

**图表来源**
- [ChatNative.swift:1740-1765](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1765)
- [JavaScriptSandboxService.swift:38-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L38-L61)
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)

## 详细组件分析

### 安全设计
JS 沙箱应被视为工具链中极内层的隔离点，而不是可信执行环境的全部。它的安全目标是：

1. **不信任代码来源**  
   - JS 代码可能来自 Agent，也可能由用户触发或经 UI 辅助构造。  
   - 因此不能假定 JS 代码只包含无害计算。

2. **能力最小化**  
   - JS 沙箱仅提供必要的有限计算或格式化能力。  
   - 文档层面应理解为宿主运行时是否禁用了文件系统、网络 I/O、Worker、跨源访问、任意对象注入等敏感 API。仓库中未见完整宿主能力清单，实现细节需依据实际执行器（例如底层 Swift WebKit/WKWebView、CSP、禁用 API 策略）进一步审计，不能仅凭“这是沙箱”就断言已完全安全。

3. **输入与输出限制**  
   - 通过 `maximumOutputCharacters` 控制输出大小，避免超大响应阻塞 UI 或下游流程。  
   - `formatReply` 会将结果拼接日志、错误信息和可能的 truncation 标记。

4. **与工具系统的分层隔离**  
   - JS 沙箱只是 Chat 的一个工具。更复杂的数值处理应由 SymPy 或 Scientific 处理，而涉及“最终数字答案正确性”的路径应交给 MathGrounding。

```mermaid
flowchart TD
    Start["收到 JS 工具调用"] --> ParseArgs["解析 arguments"]
    ParseArgs --> RunCode["运行受限 JS 计算或格式化"]
    RunCode --> ResultType{"是否发生异常？"}
    ResultType -->|否| FormatOut["formatReply: logs + result"]
    ResultType -->|是| FormatErr["formatReply: logs + error"]
    FormatOut --> Truncate{"超过最大输出字符数？"}
    FormatErr --> Truncate
    Truncate -->|是| Cut["截断并追加省略标记"]
    Truncate -->|否| Return["返回 ToolExecutionResult"]
    Cut --> Return
```

**图表来源**
- [JavaScriptSandboxService.swift:38-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L38-L61)

**章节来源**
- [JavaScriptSandboxService.swift:8-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L8-L61)
- [ToshLLMTests.swift:2280-2309](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests.swift#L2280-L2309)

### 执行模型
- **代码来源**：由 Chat 工具调用进入，常见场景是 Agent 根据问题生成一段 JS，或由用户在界面上触发的计算任务。`ChatNative` 通过判断工具名称决定是否交给 JS 沙箱。
- **传入上下文**：调用参数来自 `arguments: [String: Any]`，具体字段含义取决于前端或 Agent 构建方式；测试用例中也以数组形式传入参数，表明工具调用侧对参数结构有一定约束。
- **执行生命周期**：`execute(arguments:)` 返回异步结果，说明执行可能在后台线程或队列中进行；最终调用 `finish(...)` 将结构化结果交回上层。
- **返回值大小限制**：`maximumOutputCharacters` 用于防止过大文本。
- **异常映射**：如果执行过程中出现错误信息，会进入 `formatReply(..., error:)` 分支；最终 UI 显示错误信息而不是抛出 Swift 异常。

需要注意：JS 代码本身的具体执行引擎（例如是否为 WebView sandboxed context、是否启用 CSP、是否禁用 `document.cookie`、`fetch`、`WebSocket`、`Web Worker`、`eval` 扩展等）不能从当前 Swift 源码直接推断出来，必须结合运行时宿主配置审查。

**章节来源**
- [ChatNative.swift:1740-1765](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1765)
- [JavaScriptSandboxService.swift:38-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L38-L61)
- [ToshLLMTests.swift:2309-2309](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests.swift#L2309-L2309)

### 调用约定与 ChatToolsService 桥接
- **Swift 启动入口**：JS 工具由 `ChatNative` 在可用工具列表中注册，并以 `JavaScriptSandboxService.toolName` 标识。
- **执行函数签名**：  
  - 执行方法为 `execute(arguments: [String: Any]) async -> ToolExecutionResult`。  
  - 返回类型不是裸字符串，而是带状态的执行结果对象，便于 UI 区分成功、失败、警告和截断。
- **工具分发流程**：当 ChatNative 收到请求且 `request.name == JavaScriptSandboxService.toolName` 时，调用 `JavaScriptSandboxService.execute(arguments:)`。
- **与 ChatToolsService 的关系**：ChatToolsService 主要用于其他外部工具或服务型能力的统一执行包装（例如端口通信、参数展开）。JS 沙箱是 ChatNative 直调的服务，而不是通过 ChatToolsService 的远程工具协议执行；两者都属于 Chat 层能力体系，但分工不同。

```mermaid
sequenceDiagram
    participant Controller as "ChatNative"
    participant Service as "JavaScriptSandboxService"
    participant Reply as "ToolExecutionResult"

    Controller->>Controller: "检查 request.name"
    Controller->>Service: "execute(arguments)"
    Service->>Service: "formatReply(logs, result, error)"
    Service-->>Controller: "Reply"
```

**图表来源**
- [ChatNative.swift:1740-1765](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1765)
- [JavaScriptSandboxService.swift:38-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L38-L61)

**章节来源**
- [ChatNative.swift:4535-4560](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L4535-L4560)
- [ChatNative.swift:1740-1765](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1765)
- [ChatToolsService.swift:187-187](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatToolsService.swift#L187-L187)

### UI 呈现
`ToolCallPresentation` 中包含一个与 JS 工具名匹配的分支，这意味着 JS 计算结果可以拥有独立的展示样式。通常包括：

- **普通计算结果**：以工具块形式展示，适合表达式求值、格式化数据等。
- **日志与警告**：`formatReply` 支持 logs，UI 可据此区分正常输出与诊断信息。
- **错误信息**：当有 error 时，UI 应该显式提示工具执行失败，而不掩盖原始错误或调试日志。
- **截断提示**：当输出超过 `maximumOutputCharacters`，会在尾部附加截断标记，帮助使用者意识到结果不完整。

```mermaid
flowchart TD
    Read["读取 ToolCallPresentation"] --> Match{"工具名是否为 JS 工具？"}
    Match -->|否| Default["默认工具呈现"]
    Match -->|是| JSCase["JS 工具呈现分支"]
    JSCase --> HasError{"是否存在 error？"}
    HasError -->|是| ErrorBlock["展示错误信息和安全提示"]
    HasError -->|否| HasResult{"是否存在 result？"}
    HasResult -->|是| ResultBlock["展示 JS 计算结果"]
    HasResult -->|否| EmptyBlock["无内容呈现"]
```

**图表来源**
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)
- [JavaScriptSandboxService.swift:54-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L54-L61)

**章节来源**
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)
- [JavaScriptSandboxService.swift:54-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L54-L61)
- [ToshLLMTests.swift:2291-2304](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests.swift#L2291-L2304)

### 使用场景
适合 JS 的计算任务示例：
- 简单算术运算、单位换算、字符串格式化、JSON/数组整理、基础统计。
- 轻量数据预处理或清洗。
- 快速原型验证一个表达式是否合理。

不适合 JS 的任务：
- 大型符号推导；优先用 SymPy。
- 需要高精度或科学计算的复杂任务；优先用 Scientific 工具。
- 需要访问磁盘、网络、操作系统 API 的任务；这些应由更有明确权限边界的专用系统承担。
- 需要保证数学证明或严谨推理的复杂任务。

优先级建议：
1. 如果能用 SymPy/Scientific 完成，应优先使用它们，因为它们是更专业的数学与科学计算层。
2. 如果只需要简单计算或格式化，可使用 JS 沙箱。
3. 任何涉及数字断言的结果都应根据上下文交由 MathGrounding 审视。

**章节来源**
- [SymPyToolsService.swift:1-10](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L10)
- [ScientificToolsService.swift:1-10](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L1-L10)
- [JavaScriptSandboxService.swift:12-12](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L12-L12)

### 调试与诊断
常见调试线索：
- **JS 报错**：错误信息会通过 `formatReply(..., error:)` 回到 UI；若 UI 只显示“工具失败”，需要检查日志是否能透传。
- **输出过长**：超过 `maximumOutputCharacters` 后会截断；开发者可通过测试中对长度断言的行为定位问题。
- **日志混杂 warn 前缀**：测试案例中包含类似日志项，说明某些调试或中间输出可能与 warn 语义接近，但在当前实现中并未强制按严重级别分类显示。
- **性能瓶颈**：JS 沙箱不适合大对象序列化或长循环密集计算；应迁移到 SymPy/Scientific 或原生工具。
- **内存风险**：大量字符串拼接、大 JSON、无限递归或长期驻留上下文可能导致 UI 卡顿和内存压力；应在上层记录执行时长和结果大小。
- **日志位置**：  
  - JS 沙箱逻辑位于 `JavaScriptSandboxService.swift`。  
  - 调用路由位于 `ChatNative.swift`。  
  - UI 呈现逻辑位于 `ToolCallPresentation.swift`。  
  - 行为测试位于 `ToshLLMTests.swift`。

**章节来源**
- [JavaScriptSandboxService.swift:54-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L54-L61)
- [ToshLLMTests.swift:2291-2304](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests.swift#L2291-L2304)

### 与 MathGrounding 的关系
MathGrounding 的职责不是运行任意代码，而是对“数字答案是否正确”施加真实性约束。因此：

- 允许执行 JS 不代表可以跳过数学真实性检查。
- 如果 AI 或工具链基于 JS 给出最终数值结论，仍应让 MathGrounding 审核该结论。
- 如果 MathGrounding 无法证实、或发现不一致，结果不应作为确定的事实呈现给用户。
- 对于严格数学推导，SymPy/Scientific 通常是比任意 JS 更可验证的实现选择。

```mermaid
flowchart TD
    Input["任何数字结论"] --> JSPass{"是否由 JS 产生？"}
    JSPass -->|是| CheckMG["提交 MathGrounding 校验"]
    JSPass -->|否| CheckMG
    CheckMG --> Valid{"能通过真实性检查？"}
    Valid -->|是| Present["作为可靠数字结果呈现"]
    Valid -->|否| Flag["标注不确定性或修正答案"]
```

**图表来源**
- [MathGrounding.swift:1-20](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L1-L20)

**章节来源**
- [MathGrounding.swift:1-20](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L1-L20)

## 依赖关系分析
JS 沙箱的依赖集中在 Chat 层：

- 向上依赖 `ChatNative` 的请求路由和工具注册。
- 向右依赖 `ToolCallPresentation` 的结果展示。
- 并行依赖 SymPy/Scientific，三者属于同一工具能力集合，但不应互相替代。
- 横向受 MathGrounding 的最终真实性约束影响，尤其是数值相关结果。

```mermaid
graph LR
    ChatNative["ChatNative"] --> JSBox["JavaScriptSandboxService"]
    JSBox --> Presentation["ToolCallPresentation"]
    SymPy["SymPyToolsService"] --- JSBox
    Sci["ScientificToolsService"] --- JSBox
    MG["MathGrounding"] -. 约束 .-> ChatNative
```

**图表来源**
- [ChatNative.swift:1740-1765](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L1740-L1765)
- [ChatNative.swift:4535-4560](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatNative.swift#L4535-L4560)
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)

## 性能与安全特性

### 性能特性
- **异步执行**：`execute(arguments:)` 是异步返回，有助于避免阻塞 UI 主线程。
- **输出上限**：`maximumOutputCharacters = 8_192`，测试断言也覆盖截断长度行为，可作为容量预算的一部分。
- **不适用场景**：大矩阵运算、大规模数据处理、长时间 CPU 占用任务应交给 SymPy/Scientific 或原生工具。

### 安全特性
- **最小能力原则**：JS 沙箱应只提供必要的计算或格式化能力。
- **输入不信任**：Agent 生成的 JS 和参数应视为可疑输入。
- **输出管控**：截断避免大负载传播。
- **错误封装**：执行错误转为工具结果，而不是直接抛出导致整体崩溃。
- **最终验证**：数字答案仍需 MathGrounding 审阅。

**章节来源**
- [JavaScriptSandboxService.swift:12-12](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L12-L12)
- [ToshLLMTests.swift:2300-2304](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests.swift#L2300-L2304)

## 故障排查指南
| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| JS 工具返回空或无效结果 | 参数结构不符合预期 | 检查 ChatNative 转发时的 `arguments` |
| 结果被截断 | 输出超过 `maximumOutputCharacters` | 减少中间日志或改用更强工具 |
| UI 显示工具失败 | JS 执行抛错 | 查看 formatReply 的错误分支和日志 |
| 数值答案看起来正确但不能信赖 | 未充分验证 | 引入 MathGrounding 约束，并用 SymPy/Scientific 复核 |
| UI 卡顿 | JS 产生过大字符串或重型计算 | 迁移至 SymPy/Scientific，限制输入规模 |
| 想定位 JS 行为 | 缺少执行日志 | 增加 logs 字段并通过 ToolCallPresentation 呈现 |

**章节来源**
- [JavaScriptSandboxService.swift:38-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L38-L61)
- [ToolCallPresentation.swift:77-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L77-L77)
- [ToshLLMTests.swift:2291-2309](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests.swift#L2291-L2309)

## 结论
JS 沙箱服务是 ToshLLM Chat 工具链中的一个有限能力入口。它适合简单的 JS 计算或格式化任务，但不适合作为通用脚本执行平台。其安全性依赖于宿主运行时隔离、输入输出限制和上层工具编排。对称地，SymPy 和 Scientific 提供更强的数学和科学计算能力，而 MathGrounding 则确保最终数字结论的可信度。工程实践中应坚持最小能力原则、不信任来源、严格限制输出，并对数字断言进行独立真实性检查。

## 附录：使用边界与数学真实性保障

### 决策参考表
| 任务类型 | 推荐方案 | 理由 |
|---|---|---|
| 简单数值或字符串处理 | JS 沙箱 | 快速、轻量、易于嵌入对话 |
| 代数推导、表达式简化 | SymPy | 符号正确性与可解释性更好 |
| 科学计算、数值精度要求高 | Scientific | 更强的专业领域能力 |
| 任意文件、网络、系统级操作 | 专用工具或服务 | 应有明确权限模型，而非 JS 沙箱 |
| 需要确定性数学答案 | MathGrounding | 最终真实性检查不可省略 |

**章节来源**
- [SymPyToolsService.swift:1-10](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L10)
- [ScientificToolsService.swift:1-10](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L1-L10)
- [JavaScriptSandboxService.swift:8-61](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/JavaScriptSandboxService.swift#L8-L61)
- [MathGrounding.swift:1-20](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L1-L20)