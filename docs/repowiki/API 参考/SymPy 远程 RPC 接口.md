# SymPy 远程 RPC 接口

**本文引用的文件**

**本文引用的文件 **   
- [server.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py)
- [schema.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py)
- [mathlang.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py)
- [anchor.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py)
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [MathTranscriptionService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift)
- [MathGrounding.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift)
- [SymPyToolsTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [进程生命周期与资源边界](#进程生命周期与资源边界)
6. [统一 tool call 协议](#统一-tool-call-协议)
7. [支持的工具列表与调用载荷](#支持的工具列表与调用载荷)
8. [返回值与标准化结果 schema](#返回值与标准化结果-schema)
9. [数学表达式语言 mathlang](#数学表达式语言-mathlang)
10. [锚点与解释信息 anchor](#锚点与解释信息-anchor)
11. [校验、安全与执行策略](#校验安全与执行策略)
12. [客户端示例：curl 和 Python](#客户端示例curl-和-python)
13. [依赖与交互关系分析](#依赖与交互关系分析)
14. [性能特性](#性能特性)
15. [故障排查指南](#故障排查指南)
16. [结论](#结论)

## 简介
本文件说明 ToshLLM 内置的 SymPy 远程服务 tosh-sympy 的 RPC 接口，以及它与 Swift 端工具链的关系。重点包括：

- tosh-sympy 作为标准输入输出上的 MCP server，对外提供 `/tools`、`initialize`、`ping`、`tools/list` 和 `tools/call`。
- Swift 侧通过 SymPyToolsService 启动 bundled Python runtime；MathTranscriptionService 为每次数学调用附加用户原文与上下文；MathGrounding 在回合结束时校验模型回答中的数值是否来自受信任来源。
- tosh_sympy 内部的 schema 定义工具契约；mathlang 提供受限语法解析器；anchor 将计算输入锚定到用户文本，防止 LLM 篡改参数。

该文档不提供源码复制，而是以路径定位实现位置，并辅以 Mermaid 图示帮助理解流程、结构和约束。

## 项目结构
本次 RPC 文档主要涉及两类代码：

- Python 远程运行时（bundler）位于 helpers/tosh-sympy 下。
  - server.py：MCP stdio server、Worker 池、超时回收、JSON-RPC 分发。
  - schema.py：tool list 与输入校验。
  - mathlang.py：限制型数学表达式解析器。
  - anchor.py：从“请求 + 实际调用”中抽取一致性与语义片段。
- Swift 宿主位于 Sources/Chat。
  - SymPyToolsService.swift：构造 MCP servers、传入信任密钥、可读化结果。
  - MathTranscriptionService.swift：抽取 request/context、二次复核、拒绝码与澄清工具。
  - MathGrounding.swift：汇总已验证结果，发现未 grounding 的数字或常量。

```mermaid
graph TB
    subgraph "Swift 应用"
        STS["SymPyToolsService<br/>构造 RPC 服务器参数"]
        MTS["MathTranscriptionService<br/>追加请求源与信任密钥"]
        MG["MathGrounding<br/>答案校验与兜底提示"]
    end

    subgraph "Python 运行时 helpers/tosh-sympy"
        SVC["server.py<br/>MCP stdio server + Worker"]
        SCH["schema.py<br/>tool definitions + check()"]
        ML["mathlang.py<br/>受限解析器 Context/_Parser"]
        AN["anchor.py<br/>一致性检查 Source"]
    end

    STS --> SVC
    MTS --> SVC
    MG -. "读取 validated result" .-> MTS
    SVC --> SCH
    SVC --> ML
    SVC --> AN
```

**图表来源**
- [SymPyToolsService.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L120)
- [server.py:1-120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L1-L120)
- [schema.py:1-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L122)
- [MathTranscriptionService.swift:1-100](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift#L1-L100)
- [MathGrounding.swift:1-100](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L1-L100)

**分节来源**
- [server.py:1-220](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L1-L220)
- [SymPyToolsService.swift:1-160](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L160)
- [Schema:definitions 行为见 schema.py:84-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L84-L122)

## 核心组件
| 组件 | 位置 | 职责 | 关键暴露点 |
|---|---|---|---|
| tosh-sympy MCP server | [server.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py) | 接收 initialize/ping/tools/list/tools/call，管理 Worker，执行超时和内存保护。 | JSON-RPC over stdio |
| tool schema | [schema.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py) | TOOLS 定义、definitions() 生成 MCP tool list、check() 校验 operation 和参数。 | definitions(), check() |
| 数学解析器 | [mathlang.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py) | Context/_Parser 把文本转为 SymPy 对象，不直接 eval 或 exec。 | MAX_SOURCE_CHARS/MAX_TOKENS/MAX_DEPTH 等上限 |
| 表达锚点 | [anchor.py](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py) | 解析 LaTeX、自然数词、公式、矩阵、条件，做一致性和不确定性判断。 | Source、CONSISTENT/INCONSISTENT/UNCERTAIN/NODE |
| Swift MCP 启动器 | [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift) | 注入 python/bin/python3、tosh_sympy/server.py，传递 TOSH_TRUST_KEY，封装 readable/input。 | serverArguments, runtimeDirectory, readable |
| 转录复核层 | [MathTranscriptionService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift) | 抽取用户消息为 request/context，必要时发起本地 /v1/chat/completions 复核。 | execute(), review(), source() |
| 答案接地层 | [MathGrounding.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift) | 记录 turn 内所有数学结果，检测未 grounding 数字/常量，给出兜底文本。 | step(), safeAnswer(), ungrounded() |

**分节来源**
- [server.py:1-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L1-L340)
- [schema.py:1-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L122)
- [mathlang.py:1-200](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L1-L200)
- [anchor.py:1-250](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L1-L250)
- [SymPyToolsService.swift:1-203](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L203)
- [MathTranscriptionService.swift:1-170](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift#L1-L170)
- [MathGrounding.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L1-L200)

## 架构总览
tosh-sympy 不是直接暴露 HTTP API 给普通客户端；它由 Swift 应用通过 bundled Python runtime 以 MCP stdio 协议启动。Agent 模式则允许引擎内部以同一个 server 协调 agent、sympy、scientific 工具集。

```mermaid
sequenceDiagram
    participant App as "Swift 应用"
    participant MCPS as "MCP 引擎"
    participant PyS as "server.py"
    participant Wrk as "Worker/worker.py"
    participant SCh as "schema.py"
    participant Mla as "mathlang.py"

    App->>MCPS: "--mcp-servers-json<br/>包含 sympy 服务器"
    MCPS->>PyS: initialize
    PyS-->>MCPS: {capabilities.tools, serverInfo}
    MCPS->>PyS: tools/list
    PyS->>SCh: definitions()
    SCh-->>PyS: tool list
    PyS-->>MCPS: [{"name":"expression","inputSchema":...}]

    MCPS->>PyS: tools/call {name:"expression",arguments:{...}}
    PyS->>Wrk: worker.call(...)
    Wrk->>Mla: parse(context, expression)
    Mla-->>Wrk: SymPy AST / error
    Wrk-->>PyS: {"success":true/false,...}
    PyS-->>MCPS: {content:[{"type":"text","text":json}], isError:false?}
```

**图表来源**
- [SymPyToolsService.swift:60-160](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L60-L160)
- [server.py:220-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L340)
- [schema.py:84-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L84-L122)
- [mathlang.py:200-400](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L200-L400)

**分节来源**
- [SymPyToolsService.swift:12-80](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L12-L80)
- [server.py:180-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L180-L340)

## 进程生命周期与资源边界

### Python 子进程启动
- Swift 端的 SymPyToolsService 会寻找 bundled resource directory 下的 `tosh-sympy/python/bin/python3`，再拼接 `tosh_sympy/server.py`，通过 engineServers/mcpServersArguments 组装 `--mcp-servers-json`。
- server.py 的 main() 读取 stdin/stdout 流式 JSON-RPC，注册 SIGTERM/SIGINT/SIGHUP 后立即退出，避免僵尸进程。
- Worker.start() 用 `subprocess.Popen` 启动 `tosh_sympy/worker.py TOOLSET`，环境变量设置 PYTHONHASHSEED、TOSH_SYMPY_BACKSTOP_SECONDS，scientific 工作集还会设置线程相关变量。

**分节来源**
- [SymPyToolsService.swift:24-80](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L24-L80)
- [server.py:33-62](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L33-L62)
- [server.py:70-110](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L70-L110)
- [server.py:280-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L280-L340)

### Worker 进程池与空闲回收
- server.py 内维护单个 Worker 实例及 last_used 时间戳。
- main() 循环读 stdin；若 Worker 活跃且超过 IDLE_SECONDS 未使用，会停止它以释放资源。
- Worker._read() 通过 libproc 物理内存统计判断是否超 MEMORY_LIMIT；stdout 响应长度超过 MAX_REPLY_BYTES 视为 output_too_large；stderr 被丢弃，崩溃时返回 worker_crashed。

```mermaid
flowchart TD
    Start(["main() 开始"]) --> Loop["select(stdin, 5s)"]
    Loop --> Readable{"有数据?"}
    Readable -->|否| IdleCheck{"Worker 活跃且空闲 > IDLE_SECONDS?"}
    IdleCheck -->|是| StopW["stop()"]
    IdleCheck -->|否| Loop
    Readable -->|是| ParseLine["累积行直到换行符"]
    ParseLine --> Handle["_handle(message, worker)"]
    Handle --> Next{"下次消息"}
    Next --> Loop
    StopW --> Loop
```

**图表来源**
- [server.py:220-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L340)

**分节来源**
- [server.py:70-160](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L70-L160)
- [server.py:220-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L340)

### MathTranscriptionService 与 MathGrounding 的角色
- MathTranscriptionService 不直接执行业务计算，而是确保：
  1) 调用带 user message 文本 `_source` 与 trust key `_trust`；
  2) 如果 Python 返回 needs_review，再用本地聊天补全接口做一次一致性判断；
  3) 对 transcription_mismatch、needs_review 两类错误启用 MathTurnGuard，强制下一轮只能修正数学调用或澄清问题。
- MathGrounding 收集本轮已成功的数学工具结果，检测最终回答中出现的未 grounding 数字或常数名，并在 finalizing/required 模式下替换成 safeAnswer 或 again/finalize。

**分节来源**
- [MathTranscriptionService.swift:16-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift#L16-L120)
- [MathGrounding.swift:20-160](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L20-L160)

## 统一 tool call 协议

### RPC 传输通道
- 通道：stdio JSON-RPC 2.0，每行一个 JSON 对象。
- server 版本：VERSION="1.1.0"，PROTOCOL="2024-11-05"。
- 可识别方法：
  - `initialize`：返回 capabilities.tools 和 serverInfo。
  - `ping`：空响应。
  - `tools/list`：返回 tool 定义。
  - `tools/call`：执行具体工具。
  - `notifications/cancelled`：取消进行中的 agent 任务。

**分节来源**
- [server.py:220-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L340)

### 通用 payload 字段
- RPC 层 `params.name`：工具名，例如 `expression`、`solve`、`matrix`、`verify`。
- RPC 层 `params.arguments`：工具输入字典。
- 安全前缀字段：
  - `_source`：由 MathTranscriptionService 填入的用户原文和上下文。
  - `_trust`：SymPyToolsService.trustKey；仅匹配时才把私有字段放回到 plain arguments。
  - `_reviewed`：第二次执行前追加的一致标记。
- 外部不可信客户端不能伪造这些字段；否则会收到 warnings：“fields starting with _ are reserved for Tosh and were ignored”。

**分节来源**
- [server.py:220-290](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L290)
- [SymPyToolsService.swift:20-30](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L20-L30)
- [MathTranscriptionService.swift:70-105](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift#L70-L105)

### 成功失败包装
- 底层工具总是返回 dict，外层 tools/call 将其转为 JSON 字符串放在 content[0].text 中。
- response.isError 取决于 success=false 且 timed_out 不存在；timeout 不被视为异常失败，因为它是“有效调用但超出预算”。

**分节来源**
- [server.py:250-295](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L250-L295)

## 支持的工具列表与调用载荷

### TOOLS 定义概览
schema.py 的 TOOLS 定义了 four 个核心工具族：

| 工具名 | description | operations | 主要参数 | 返回值常见字段 |
|---|---|---|---|---|
| `expression` | 单表达式的代数、微积分、变换等。 | simplify, expand, factor, cancel, together, apart, evaluate, differentiate, integrate, limit, series, summation, product, laplace_transform, inverse_laplace_transform, fourier_transform, inverse_fourier_transform | expression, variable, order, lower, upper, point, direction, substitutions, assumptions, precision | exact, unevaluated, numeric, warnings, interpreted_input |
| `solve` | 方程、方程组、不等式、常微分方程。 | solve, solveset, nsolve, dsolve | equations, variables, domain, function, variable, initial_conditions, initial_guess, precision | solutions/solution/root/roots, exact, numeric |
| `matrix` | 精确线性代数。 | determinant, inverse, transpose, rank, rref, nullspace, eigenvalues, eigenvectors, multiply, linear_solve | matrix, other | determinant/eigenvalues/nullspace/literal result |
| `verify` | 判断等价性、代解验证。 | equivalent, solution | left, right, equations, solution, function | equivalent, satisfied, checks/residual |

注意：文档要求应严格以 schema.py 为准。尽管问题描述提到 `evaluate`、`symbolics`、`numcalc`，实际实现中：
- `evaluate` 存在于 expression.operations。
- `symbolics`、`numcalc` 并未出现在 TOOLS 列表中；若客户端看到，应怀疑是第三方扩展或科学工具集的不同命名空间，而不是本文件定义的默认 SymPy tools。

**分节来源**
- [schema.py:1-84](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L84)

### inputSchema 生成规则
definitions() 为每个工具构建：
- name：工具名。
- description：TOOLS.description。
- inputSchema.type=object。
- properties.operation 枚举为 tool.operations。
- 合并 tool.properties。
- required 固定包含 ["operation"] 加上 tool.required。
- additionalProperties=false。
- annotations 固定为 readOnlyHint=true、openWorldHint=false。

**分节来源**
- [schema.py:84-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L84-L122)

### 调用顺序与错误分支
```mermaid
flowchart TD
    A["tools/call(name, arguments)"] --> B["_trusted(arguments)<br/>去除 _x 字段"]
    B --> C["worker.call(name, arguments)"]
    C --> D{"payload ≤ MAX_REQUEST_BYTES ?"}
    D -->|否| E["return {success:false, error.code='input_too_large'}"]
    D -->|是| F{"Worker alive?"}
    F -->|否| G["start() → worker.py TOOLSET"]
    F -->|是| H["写入 JSON 行并等待"]
    G --> H
    H --> I{"返回是 dict?"}
    I -->|是| J["返回 reply"]
    I -->|否| K["stop() → 分类错误 code"]
    K --> L["{success:false,<br/>error: timeout/memory_limit/output_too_large/worker_crashed}"]
```

**图表来源**
- [server.py:70-160](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L70-L160)
- [server.py:250-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L250-L340)

**分节来源**
- [schema.py:1-84](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L84)
- [server.py:60-160](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L60-L160)

## 返回值与标准化结果 schema

### 基本结构
服务端返回的是 JSON 字符串，内容遵循以下常用字段：

| 字段 | 类型 | 含义 |
|---|---|---|
| success | boolean | 是否成功。 |
| operation | string | 实际执行的 operation。 |
| exact | string \| null | 精确形式，例如 `"9"`、`"-1/6"`、`"π⁴/15"`。 |
| unevaluated | string | 无法求闭式或保留原样的表达式。 |
| numeric | string | 近似数值字符串。 |
| difference | string | verify.equivalent 左右差值。 |
| satisfied | boolean | verify.solution 是否满足。 |
| checks | array | 多项残余或检查条目，可能含 residual。 |
| warnings | array[string] | 非致命警告，包括精度、截断、非法占位等。 |
| interpreted_input | array[string] | anchor 解析出的键值对列表，如 “expression: ...”、“limits: [...]”。 |
| error.code | string | 错误码：invalid_expression、input_too_large、transcription_mismatch、no_closed_form、timeout、memory_limit、output_too_large、runtime_unavailable、worker_crashed 等。 |
| error.message | string | 人类可读原因。 |
| timed_out | boolean | 是否因计算超时触发恢复流程。 |
| partial.exact | string | 恢复阶段可能的中间精确结果。 |

Swift 层的 SymPyToolsService.readable() 优先展示 interpreted_input 中 human-readable 片段，并在错误情况下显示 message、unevaluated 和 partial.exact。测试用例还覆盖 equivalent、satisfied、warnings、numeric 的前置文本。

**分节来源**
- [SymPyToolsService.swift:120-203](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L120-L203)
- [SymPyToolsTests.swift:200-424](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift#L200-L424)
- [server.py:250-295](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L250-L295)

### 测试中的断言要点
- disabled/enabled/runtime 存在与否时，serverArguments 行为。
- sympy/scientific/agent 三个 MCP server 名称与 args。
- agent-only、approved remote relay、header env 变量名。
- readable 输出包含 exact/value/error 首行与 interpreted_input。
- refused 调用会被当作 context 排除，successful non-math tool 结果可进入 context。

**分节来源**
- [SymPyToolsTests.swift:15-199](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift#L15-L199)

## 数学表达式语言 mathlang

### 设计原则
- 不直接使用 sympify、parse_expr、eval 或 exec。
- 所有输入经 tokenizer → `_Parser` 递归下降解析器 → SymPy AST。
- 限制项包括最大字符数、token 数、嵌套深度、整数位数、幂比特、阶乘参数等。

**分节来源**
- [mathlang.py:1-45](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L1-L45)

### 变量与假设
- Context.declared 声明可作普通变量的名字集合；DECLARABLE 只允许 `e`，避免欧拉数 e 被误用作变量。
- assumptions 只接受 ASSUMPTIONS 中的字符串集合，如 real、positive、integer 等。
- functions 可以绑定符号化的函数变量，但 RESERVED 名字会被拒绝。

```mermaid
flowchart TD
    V["Context.__init__(assumptions, functions, declared)"] --> A["校验变量名"]
    A --> B{"是否在 DECLARABLE 中?"}
    B -->|是| C["允许为变量但不允许覆盖 e"]
    B -->|否| D["创建 Symbol(assumptions)"]
    A --> E{"是否 Reserved 常量/函数?"}
    E -->|是| F["抛出 invalid_arguments"]
    E -->|否| D
```

**图表来源**
- [mathlang.py:46-100](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L46-L100)
- [mathlang.py:190-210](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L190-L210)

**分节来源**
- [mathlang.py:46-120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L46-L120)
- [mathlang.py:180-210](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L180-L210)

### 函数约定
FUNCTIONS 白名单覆盖初等函数、双曲函数、反三角函数、舍入/取整、实部虚部/共轭、阶乘/二项式/Gamma/Beta、zeta/LambertW、分布类 Heaviside/DiracDelta、Min/Max、gcd/lcm/Mod、导数 diff/Derivative、积分 integrate/Integral、求和 summation/Sum、连乘 product/Product、极限 limit。

- `_bounded` 对 factorial/gamma/binomial 参数做整数大小检查。
- `_range` 支持 `(var,a,b)` tuple 或扁平三参语法；tuple_functions 控制哪些函数会读取括号里的 range。
- diff 接受变量及 0-20 的阶次；integrate/summation/product 接受 2-4 个参数。

**分节来源**
- [mathlang.py:100-190](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L100-L190)

### 数值精度控制
- schema 层属性 precision 可用于数值或求解工具指定精度。
- server.py 中 scientific 模式设置 BLAS/OMP 线程数为 `TOSH_SCIENTIFIC_THREADS`（默认 1）。
- mathlang 中浮点 literal 被当作精确 Rational；过大指数或过长整数字面量会抛 too_large。
- worker 层面还有 MEMORY_LIMIT、TIMEOUT_SECONDS 等资源级边界。

**分节来源**
- [schema.py:1-40](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L40)
- [server.py:33-62](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L33-L62)
- [mathlang.py:300-360](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L300-L360)

## 锚点与解释信息 anchor

### 作用
anchor.py 不对数学问题进行求解，只是解析用户原始文本和 tool call 的实际参数，判断它们是否一致，并输出 interpreted_input，以便 UI 和 MathGrounding 能追踪哪些数值和符号是可信来源。

### Source 解析能力
Source 会提取：
- 公式列表 formulas。
- 赋值 assignments，如 `a = 3`。
- 独立数值 standalone，包括正文、条件边界、矩阵元素和英文数词转换后的值。
- 区间 ranges from X to Y、between A and B。
- 点序列 points。
- 初始条件 conditions，例如 y(0)=1、y'(π/2)=0。
- 单位 hertz/kHz 与 seconds。
- LaTeX 结构：frac/sqrt/int/sum/prod/lim、下标上标、\pi/\infty 等。

```mermaid
flowchart TD
    Raw["用户消息文本"] --> Clean["_format_numbers + translate"]
    Clean --> Matrices["[[]] 矩阵解析"]
    Clean --> Lists["[1,2,3] 数值列表"]
    Clean --> Points["(x,y) 点序列"]
    Clean --> Conditions["y(0)=1, y'(π)=..."]
    Raw --> Latex["_tex LaTeX→数学表达式"]
    Raw --> Prose["_formulas 抽取公式片段"]
    Matrices --> Source["Source: matrices/lists/named/conditions/ranges"]
    Lists --> Source
    Points --> Source
    Conditions --> Source
    Latex --> Source
    Prose --> Source
```

**图表来源**
- [anchor.py:80-250](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L80-L250)
- [anchor.py:400-600](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L400-L600)

**分节来源**
- [anchor.py:1-80](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L1-L80)
- [anchor.py:80-250](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L80-L250)

### 与工具链集成
- MathTranscriptionService.source(messages:) 使用最后一个 user role 作为 request，前面有效的 tool 结果作为 context，并把它们传给 Python。
- 若 Python 返回 needs_review，Swift 向本地 /v1/chat/completions 发送审核请求，期望返回 consistent/inconsistent/uncertain。
- anchored interpreted_input 会在 SymPyToolsService.readable() 中以 “▸ key: value” 形式呈现给用户，辅助定位差异。

**分节来源**
- [MathTranscriptionService.swift:24-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift#L24-L120)
- [SymPyToolsService.swift:120-203](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L120-L203)

## 校验、安全与执行策略

### schema.check()
- 不允许未知工具名。
- arguments 必须是对象。
- operation 必须在工具定义的枚举中。
- 除 operation 外，所有 key 必须属于 tool.properties、tool.accepted 或公共键 assumptions/precision/substitutions。
- 未知参数会抛 ValueError，错误信息包含第一个非法键和允许键列表。

**分节来源**
- [schema.py:1-84](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L84)
- [schema.py:110-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L110-L122)

### mathlang 安全检查
- 禁止 eval/exec。
- 限制 MAX_SOURCE_CHARS、MAX_TOKENS、MAX_DEPTH。
- 禁止关键字名、过长变量名、特殊标识符。
- 禁止 e 被当成变量覆盖欧拉数。
- 幂运算过大会提前中断。
- factorial/gamma/binomial 的整数参数超限被拒绝。
- 数字字面量超长或指数过多会被认为 too_large。

**分节来源**
- [mathlang.py:1-190](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L1-L190)

### 传输与资源边界
| 边界 | 默认值/逻辑 | 说明 |
|---|---|---|
| MAX_REQUEST_BYTES | agent=64KiB；scientific=1024KiB；sympy=64KiB | 单次 RPC payload 上限。 |
| MAX_REPLY_BYTES | 96KiB | worker stdout 一行的上限。 |
| STARTUP_SECONDS | 30s | worker ready 响应时限。 |
| TIMEOUT_SECONDS | TOSH_SYMPY_TIMEOUT_MS/1000，范围 0.1-20s | 计算预算。 |
| RECOVERY_SECONDS | 5s | 超时后允许 worker 报告进度。 |
| MEMORY_LIMIT | TOSH_SYMPY_MEMORY_MB MB，范围 64-16384 | 物理内存上限，macOS via proc_pid_rusage。 |
| IDLE_SECONDS | 300，范围 1-86400 | 空闲后关闭 worker。 |

**分节来源**
- [server.py:33-62](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L33-L62)
- [server.py:90-160](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L90-L160)

### 信任密钥与隐私字段
- TOSH_TRUST_KEY：SymPyToolsService.trustKey 每次启动生成；helper 进程通过环境变量接收。
- 只有 HMAC compare_digest(_trust, TRUST_KEY) 为真时，_source 和 _reviewed 才被放入 plain arguments；否则作为 warning 提示外部字段被忽略。
- 这防止模型自己编造 trusted source 来绕过 anchor 审查。

**分节来源**
- [SymPyToolsService.swift:20-30](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L20-L30)
- [server.py:220-260](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L260)

### Agent 执行策略配合
- agent tool set 使用 tosh_sympy.agent；server.py 将 agent.DEFINITION 作为唯一 tool，并把工具结果放在异步线程里处理。
- Swift 层可通过 --mcp-agent-explicit 要求只让引擎内部 agent 访问代理服务器，外部客户端只能通过正式 API 开关启用。
- approved servers 通过 TOSH_AGENT_SERVERS 暴露给 agent，使其能编排其他 MCP 服务。

**分节来源**
- [SymPyToolsService.swift:30-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L30-L120)
- [server.py:240-280](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L240-L280)
- [SymPyToolsTests.swift:98-170](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift#L98-L170)

## 客户端示例：curl 和 Python

由于该服务通常以 MCP stdio 形式运行于引擎管理的进程中，直接 curl 并不适合。更合理的演示分为两个层次：

1) Swift 内部调用路径
   - 启动 bundled runtime。
   - 拿到 tools/list。
   - 构造 expression/solve/matrix/verify 调用。
   - 解析 content[0].text 得到 JSON。
   - 使用 SymPyToolsService.readable() 生成面向用户的短文本。

2) 直接 Python 脚本（用于开发调试 Python 端）
   - 不依赖 Swift 工程。
   - 用 asyncio + websockets 或 mcp SDK 与任意 stdio MCP server 通信。
   - 若只想测试 tosh_sympy 自身，可以用脚本手动启动 `python -I -B helper/tosh-sympy/tosh_sympy/server.py sympy` 并通过 stdin/stdout 交换 JSON-RPC。

下面给出“思路型”伪步骤清单，而非完整源码复制：

- 第一步：获取 tool list
  - 通过 MCP client 发送 initialize。
  - 发送 tools/list。
  - 预期返回 tool 数组，其中 name 包含 expression、solve、matrix、verify。
- 第二步：发送表达式
  - tools/call.name=expression。
  - arguments={operation:"simplify", expression:"(x+1)**2", variable:"x"}。
  - 读取 result.content 中的 JSON。
- 第三步：解析结果
  - 如果是 successful，取出 exact/numeric/warnings。
  - 如果不成功，查看 error.code、timed_out、interpretated_input。
- 第四步：UI 呈现
  - 用 readable() 的首行 exact/value/difference/satisfied 等信息。
  - 后续附上 interpreted_input。

```mermaid
sequenceDiagram
    participant Dev as "开发者脚本"
    participant Client as "MCP client"
    participant Server as "server.py"
    participant Tools as "schema + mathlang"

    Dev->>Client: 创建 stdio/网络 MCP 客户端
    Client->>Server: initialize
    Server-->>Client: serverInfo, capabilities
    Client->>Server: tools/list
    Server-->>Client: [{name:"expression"}, ...]
    Client->>Server: tools/call(expression,{...})
    Server->>Tools: validate + parse
    Tools-->>Server: SymPy result or error
    Server-->>Client: {content:[json], isError:false?}
```

**图表来源**
- [server.py:220-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L340)
- [schema.py:84-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L84-L122)
- [SymPyToolsTests.swift:60-98](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/SymPyToolsTests.swift#L60-L98)

## 依赖与交互关系分析

```mermaid
classDiagram
    class SymPyToolsService {
        +isEnabled: Bool
        +isTool(name): Bool
        +runtimeDirectory(): URL?
        +serverArguments(...): [String]
        +input(arguments): String?
        +readable(resultString): String
    }

    class MathTranscriptionService {
        +isMathTool(name): Bool
        +source(messages): Dict?
        +execute(name, arguments, source, port): ToolExecutionResult
        +review(source, reply, operation, port): String
        +clarifyTool: Dict
    }

    class MathGrounding {
        +ungrounded(answer, sources, results): [String]
        +step(messages, answer, closing, finalizing, regrounded, required): MathFinalStep
        +safeAnswer(results, calls): String
    }

    class SymPyServer {
        +initialize()
        +ping()
        +tools_list()
        +tools_call()
        +main()
    }

    class Schema {
        +definitions()
        +check(name, arguments)
    }

    class MathlangParser {
        +Context
        +_Parser
        +FUNCTIONS
        +CONSTANTS
    }

    class Anchor {
        +Source
        +CONSISTENT
        +INCONSISTENT
    }

    SymPyToolsService --> MathTranscriptionService : "使用 readable() / isTool()"
    MathTranscriptionService --> SymPyServer : "execute / review"
    MathGrounding --> MathTranscriptionService : "读取成功结果"
    SymPyServer --> Schema : "definitions / check"
    SymPyServer --> MathlangParser : "解析表达式"
    SymPyServer --> Anchor : "一致性解释"
```

**图表来源**
- [SymPyToolsService.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L120)
- [MathTranscriptionService.swift:1-170](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift#L1-L170)
- [MathGrounding.swift:1-160](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L1-L160)
- [server.py:220-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L220-L340)
- [schema.py:1-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L122)
- [mathlang.py:1-210](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L1-L210)
- [anchor.py:1-250](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L1-L250)

**分节来源**
- [SymPyToolsService.swift:1-203](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L1-L203)
- [MathTranscriptionService.swift:1-170](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathTranscriptionService.swift#L1-L170)
- [MathGrounding.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L1-L200)
- [server.py:1-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L1-L340)
- [schema.py:1-122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L122)
- [mathlang.py:1-470](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L1-L470)
- [anchor.py:1-400](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L1-L400)

## 性能特性
- SymPy 表达式解析时间复杂度主要受 token 数、嵌套深度和 SymPy AST 构建影响；parser 显式限制 MAX_TOKENS 和 MAX_DEPTH，避免 LLM 输入爆炸式树。
- 幂运算和大整数运算通过 bit_length 和 MAX_POWER_BITS、MAX_INT_DIGITS 限制，避免无限展开。
- worker 通过 libproc/proc_pid_rusage 采样进程物理占用，结合 select 循环检测输出缓冲增长，及时终止 memory_limit。
- BLAS 与 OpenBLAS 线程默认控制在 1，避免 SymPy 子进程与主模型争抢 CPU。
- agent 模式在单独线程中运行一轮 computation，避免阻塞 MCP 消息循环。

**分节来源**
- [mathlang.py:20-60](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L20-L60)
- [mathlang.py:280-380](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L280-L380)
- [server.py:33-120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L33-L120)
- [server.py:240-280](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L240-L280)

## 故障排查指南

| 症状 | 可能原因 | 排查步骤 |
|---|---|---|
| tools/list 为空 | Swift 端 symPy 服务禁用、找不到 bundled runtime、或未开启 mathTools。 | 检查 SymPyToolsService.isEnabled、runtimeDirectory；确认 Python 二进制存在。 |
| tools/call 报错 “method not found” | JSON-RPC method 写错或用了不受支持的端点。 | 确认使用 initialize/ping/tools/list/tools/call。 |
| return content 是字符串而不是 JSON | 这是正常；Python 工具返回 JSON 字符串包裹在 text 字段里。 | 先用 JSON 解码 content[0].text 再检查 success/error。 |
| input_too_large | arguments 序列化字节超过 64KiB（sympy 或 agent 外的其它 set 有不同上限）。 | 精简 equation/matrix/substitutions，或改用分批/降维。 |
| expression is longer than... / nested too deeply | mathlang 限制作业长度和深度。 | 缩短表达式、拆分子问题、避免重复嵌套括号。 |
| unexpected character / expected ) but found | 语法不符合 restricted grammar，比如使用了不在白名单里的函数。 | 改用最接近的白名单函数；不要直接写 eval 类命令。 |
| 'xxx' is a reserved name | 变量名为关键字、非法开头、过长、或用 __ 。 | 改为合法字母开头的简短名称。 |
| Euler's number cannot be used as a variable | 变量名 e 被保留；需要使用变量时应在 declarations 明确处理。 | 改名或使用 service 提供的 declarable 机制。 |
| timed_out | 计算超过 TOSH_SYMPY_TIMEOUT_MS。 | 增加环境超时；简化表达式；降低 precision 或切换数值求解。 |
| memory_limit | 子进程物理内存高于 MEMORY_LIMIT。 | 减少表达式规模；避免展开超大矩阵或无限级数。 |
| output_too_large | JSON 回复超过 96KiB。 | 限制返回结果；对大向量/矩阵做摘要或抽样；调整下游消费者。 |
| worker_crashed | worker.py 进程崩溃，或被系统因内存杀死。 | 检查 Python 版本、依赖库安装；减小工作负载；观察系统日志。 |
| transcription_mismatch / needs_review | anchor 检测到调用与用户请求不一致。 | 让用户直接写出表达式，或修正 missing formula/data/limits/conditions/method。 |
| no_closed_form | SymPy 无法找到闭式解，但仍可能返回 numerical 或 unevaluated。 | 改用数值求解 operation 或明确要求 approximate/numeric。 |
| 最终答案出现不在工具结果中的数字 | MathGrounding 判定未 grounding。 | 让模型只复述 validated results；必要时重新跑 math tool。 |

**分节来源**
- [server.py:90-160](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L90-L160)
- [server.py:250-340](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/server.py#L250-L340)
- [mathlang.py:100-210](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/mathlang.py#L100-L210)
- [anchor.py:1-80](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/anchor.py#L1-L80)
- [MathGrounding.swift:120-304](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L120-L304)

## 结论
tosh-sympy 的 RPC 接口是一个经过多层校验的数学工具通道：

- Swift 负责启动与配置 MCP server。
- schema.py 定义唯一的工具契约。
- server.py 负责 JSON-RPC、worker 资源控制和超时/内存/输出大小保护。
- mathlang.py 保证表达式只在受限语法和白名单函数内计算。
- anchor.py 把调用约束回用户原始意图。
- MathTranscriptionService 和 MathGrounding 共同确保最终答案只引用已被验证的计算结果，从而降低“模型编造中间步骤数字”的风险。

在实际使用中，应该优先通过 UI 或官方 client 调用工具 list 和 tools/call，并以 SymPyToolsService.readable 展示的文本为主；对于需要长期运维的场景，还要根据负载调整 TIMEOUT_SECONDS、MEMORY_LIMIT 和 THREADS。