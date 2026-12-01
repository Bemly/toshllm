# SymPy 符号数学与 Scientific Tools 数值计算

**本文引用的文件**

**本文引用的文件**   
- [SymPyToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift)
- [ScientificToolsService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift)
- [MathGrounding.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift)
- [MathIntent.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathIntent.swift)
- [ToolCallPresentation.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift)
- [ChatMessageViews.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMessageViews.swift)
- [AppObjects.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift)
- [schema.py（SymPy）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py)
- [ops.py（SymPy）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/ops.py)
- [policy.py（SymPy agent）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/policy.py)
- [remote.py（SymPy 远程转发）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/remote.py)
- [test_agent.py（SymPy agent 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_agent.py)
- [engine_api.py（SymPy API 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_engine_api.py)
- [remote.py（SymPy remote 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_remote.py)
- [helpers_test_helper.py（SymPy helper 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_helper.py)
- [schema.py（Scientific）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/schema.py)
- [ops.py（Scientific）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/ops.py)
- [arrays.py（Scientific 数组）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py)
- [test_scientific.py（Scientific 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tests/test_scientific.py)

## 目录
1. [简介](#简介)
2. [项目结构与职责划分](#项目结构与职责划分)
3. [整体架构](#整体架构)
4. [核心组件](#核心组件)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性](#性能与可靠性)
8. [启用方式与降级行为](#启用方式与降级行为)
9. [使用示例](#使用示例)
10. [真实性校验：MathGrounding](#真实性校验mathgrounding)
11. [测试参考](#测试参考)
12. [故障排查](#故障排查)
13. [结论](#结论)

## 简介
本仓库为 ToshLLM，是本地运行的多模型聊天应用。其数学能力并不允许 LLM 直接执行任意 Python 代码；相反，Swift 端通过 `SymPyToolsService` 和 `ScientificToolsService` 暴露两类受控工具：

- **SymPy 工具集**：用于符号代数、微积分、变换、线性代数和验证类问题。它通过内置 Python 运行时调用 `tosh-sympy` MCP 服务器，并以受限的 schema 解析输入。
- **Scientific Tools 工具集**：用于有限范围内的 NumPy/SciPy 数值操作，包括结构化运算、数组计算、统计分析、信号处理和 ODE 求解等，但同样不开放任意脚本执行。

两者的输出会经过 Swift 端的可读化呈现，并在 Chat 轮次中由 `MathGrounding` 对最终回答中的数字进行“来源可验证”校验。

## 项目结构与职责划分
| 层次 | Swift 模块 | Python helpers | 职责 |
|---|---|---|---|
| 入口层 | `SymPyToolsService`、`ScientificToolsService`、`ToolCallPresentation` | — | 判断工具名、组装 Python 进程参数、格式化用户意图与结果 |
| 控制层 | `MathIntent`、`policy.py` | — | 分类用户请求是否属于数学计算、是否需要工具 |
| 一致性层 | `MathGrounding` | — | 从已验证工具结果抽取合法数字，阻止 LLM 凭空编造数值 |
| 可视化层 | `ChatMessageViews` | — | 渲染工具调用卡片、原始或人类可读结果 |
| 后端运行时 | — | `tosh-sympy`、`tosh-scientific` | 按 schema 执行 SymPy/NumPy/SciPy 操作，限制形状、大小与精度 |
| 测试层 | Swift 测试 + helpers tests | `tests/test_*` | 覆盖 agent、engine API、remote relay 与科学工具逻辑 |

```mermaid
graph TB
    subgraph "Swift 侧"
        chat["Chat 界面<br/>ChatMessageViews"]
        presentation["ToolCallPresentation"]
        sympy_svc["SymPyToolsService"]
        sci_svc["ScientificToolsService"]
        intent["MathIntent"]
        grounding["MathGrounding"]
    end

    subgraph "Python 运行时"
        server["Engine/MCP 服务器"]
        sympy_server["tosh-sympy/server.py"]
        scientific_server["tosh-scientific 同运行时的 scientific 服务端"]
        ops_sympy["tosh-sympy/ops.py"]
        ops_sci["tosh-scientific/ops.py"]
    end

    chat --> presentation
    chat --> intent
    chat --> grounding
    presentation --> sympy_svc
    presentation --> sci_svc
    sympy_svc --> server
    sci_svc --> server
    server --> sympy_server
    server --> scientific_server
    sympy_server --> ops_sympy
    scientific_server --> ops_sci
```

**图表来源**
- [ToolCallPresentation.swift:93-L148](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L93-L148)
- [SymPyToolsService.swift:18-L86](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L18-L86)
- [ScientificToolsService.swift:13-L27](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L13-L27)
- [schema.py（SymPy）:38-L122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L38-L122)
- [schema.py（Scientific）:23-L158](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/schema.py#L23-L158)

**章节来源**
- [SymPyToolsService.swift:18-L86](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L18-L86)
- [ScientificToolsService.swift:13-L78](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L13-L78)
- [ToolCallPresentation.swift:93-L179](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L93-L179)

## 整体架构
Chat 不会把用户的原始表达式当作 Python 源码传给 SymPy。典型流程如下：

1. `MathIntent` 先判断当前消息是否为计算请求。
2. 若需要工具，引擎会看到 `sympy_*` 与可能的 `scientific_*` 工具定义。
3. LLM 根据 MCP schema 构造 `operation` 与受限参数对象。
4. Swift 将 `arguments` 序列化为字符串交给 engine 调用。
5. Python 端的 `schema.check` 仅接受白名单操作和属性；非法字段立即报错。
6. Ops 层执行数学或数值计算，产出统一 JSON 结果。
7. Swift 把 `readable` 摘要写入工具卡片；`MathGrounding` 检查最终答案数字是否来自请求或已验证结果。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Intent as "MathIntent"
    participant Engine as "MCP 引擎"
    participant SymPy as "tosh-sympy"
    participant Sci as "tosh-scientific"
    participant View as "ToolCallPresentation / ChatMessageViews"

    User->>Intent: "简化 x² - 1"
    Intent-->>Engine: "可能需要 symPy_tools"
    Engine->>SymPy: "sympy_expression(operation=simplify, expression)"
    SymPy->>SymPy: "schema.check → ops.simplify"
    SymPy-->>Engine: '{"exact","numeric","warnings"}'
    Engine-->>View: "人类可读摘要"
    View-->>User: "等价形式与近似值"
```

**图表来源**
- [MathIntent.swift:20-L69](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathIntent.swift#L20-L69)
- [schema.py（SymPy）:38-L122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L38-L122)
- [SymPyToolsService.swift:18-L121](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L18-L121)
- [ToolCallPresentation.swift:93-L118](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L93-L118)

**章节来源**
- [MathIntent.swift:20-L138](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathIntent.swift#L20-L138)
- [symPyToolsService.swift:18-L200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L18-L200)

## 核心组件

### SymPyToolsService
负责发现 bundled `tosh-sympy` 运行时，生成 MCP server 参数，并识别哪些工具名属于 SymPy 数学领域。它还提供两件事：
- `input(arguments)`：展示用户在聊天里要求计算的表达式、方程组或矩阵片段。
- `readable(result)`：从完整 JSON 结果中抽取出人能看到的一行行文本。

该服务不是“运行任意 Python”，而是决定：
- 是否启动 `tosh_sympy/server.py`。
- 如何将 agent、approved servers、bundle extensions 传入 engine。
- 如何用 `timeout_ms` 限制单次 MCP 往返。

**章节来源**
- [SymPyToolsService.swift:18-L200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L18-L200)

### ScientificToolsService
提供受控的 NumPy/SciPy 数值工具路由规则与可读化摘要。它与 SymPy 共享 Python 运行时，但作为独立 MCP server name 启动，因此可以单独开启而不必同时提供 SymPy。

关键约束：
- `routingRule` 明确告诉模型：精确结果优先走 `sympy_*`，只有数值/近似值或数据任务才走 `scientific_*`。
- `input` 和 `readable` 只读取 schema 定义的键，不执行返回值中的任意 Python。

**章节来源**
- [ScientificToolsService.swift:13-L78](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L13-L78)

### MathIntent
Deterministic regex 与可选本地 LLM 分类器共同决定请求是否需要数学工具：
- 有公式结构且要求计算 → `computational`。
- 解释概念 → `conceptual`。
- 只说了要算但缺少必要参数 → `ambiguous`。
- 普通聊天或纯数字 → `no_math`。

**章节来源**
- [MathIntent.swift:16-L138](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathIntent.swift#L16-L138)

### ToolCallPresentation
将 Chat 中的 `ChatToolCall` 转换为可展示的人类可读内容：
- 以 tool 名区分 SymPy、Scientific、Shell、JS sandbox 等类别。
- SymPy/Scientific 工具被归类为 `.math`，标题来自 `operation`。
- `result` 字符串经过对应 Service 的 `readable` 后显示。

```mermaid
flowchart TD
    Call["ChatToolCall"] --> Name{"tool 名"}
    Name -->|以 "sympy_" 开头| SymPy["SymPyToolsService.input / readable"]
    Name -->|以 "scientific_" 开头| Sci["ScientificToolsService.input / readable"]
    SymPy --> Card["ToolCallCard(.math)"]
    Sci --> Card
    Card --> View["ChatMessageViews.ToolCallCard"]
```

**图表来源**
- [ToolCallPresentation.swift:93-L148](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L93-L148)

**章节来源**
- [ToolCallPresentation.swift:93-L179](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L93-L179)

## 详细组件分析

### SymPy 能力清单与安全边界
SymPy 后端通过 `schema.py` 定义四个顶层工具，再配合 `operations` 枚举形成可调接口。

| 工具名 | 主要操作 | 输入约束 | 输出与结果语义 |
|---|---|---|---|
| `expression` | simplify、expand、factor、cancel、together、apart、evaluate、differentiate、integrate、limit、series、summation、product、laplace_transform、inverse_laplace_transform、fourier_transform、inverse_fourier_transform | `expression` 必填，可选 `variable`、`order`、`lower`、`upper`、`point`、`direction`、`substitutions`、`assumptions`、`precision` | `exact`、可能附带 `latex`、`numeric`、`warnings`；无闭式时返回 `unevaluated` |
| `solve` | solve、solveset、nsolve、dsolve | `equations` 必填，可选 `variables`、`domain`、`function`、`variable`、`initial_conditions`、`initial_guess`、`precision` | 解集合、初始条件、精度警告；失败时为错误响应 |
| `matrix` | determinant、inverse、transpose、rank、rref、nullspace、eigenvalues、eigenvectors、multiply、linear_solve | `matrix` 必填，可选 `other` | 行列式、逆、秩、特征值、解向量等；结果经 SymPy 字符串化 |
| `verify` | equivalent、solution | `left`/`right` 或 `equations`+`solution`，可带变量与假设 | 相等差值、满足性、残差等 |

安全边界要点：
- 所有工具都通过 `schema.check(name, arguments)` 校验：未知工具、未知属性、非 `dict` 参数都会抛出异常。
- `additionalProperties: False` 阻止附加隐藏字段。
- 参数类型在 `ops._take`、`_precision` 等位置进一步约束整数与 math 字符串。
- 结果字段长度限制 `MAX_FIELD_CHARS = 6000`，列表项上限 `MAX_ITEMS = 64`。
- SymPy 不接收自由形式的 Python 代码；数学表达式经 `mathlang.parse_expression` 解析。

```mermaid
classDiagram
    class SymPySchema {
        +definitions()
        +check(name, arguments)
        <<tool definitions>>
    }

    class SymPOps {
        +MAX_FIELD_CHARS
        +MAX_ITEMS
        +Reply(text/items/value/done/open)
        +_decimal(value, precision)
        <<math execution>>
    }

    class Reply {
        +fields
        +warnings
        +text(value)
        +items(values)
        +value(value, precision, numeric)
        +done(**extra)
        +open(unevaluated, what)
    }

    SymPOps --> Reply : "构造输出"
```

**图表来源**
- [schema.py（SymPy）:38-L122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L38-L122)
- [ops.py（SymPy）:25-L120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/ops.py#L25-L120)

**章节来源**
- [schema.py（SymPy）:1-L122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L1-L122)
- [ops.py（SymPy）:1-L200](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/ops.py#L1-L200)

### Scientific Tools 能力清单
Scientific tools 同样使用 schema 白名单，并按领域划分为：

| 工具名 | 主要操作 | 输入 | 典型输出键 |
|---|---|---|---|
| `compute` | integrate、root、interpolate、evaluate | `expression`、`variable`、`lower`/`upper`、`bracket`、`initial_guess`、`x`/`y`、`at`、`kind` | `value`、`error_estimate`、`method`、`tolerance` |
| `linalg` | solve、inverse、determinant、rank、condition、eigen、svd、qr、least_squares、multiply、norm | `matrix`、`other` | `determinant`、`eigenvalues`、`solution`、`objective`、`parameters` |
| `optimize` | minimize、maximize、curve_fit、fit_residuals | `expression`、`initial_guess`、`bounds`、`constraints`、`x`/`y` | `objective`、`parameters`、`success` |
| `signal` | fft、psd、lowpass、highpass、bandpass、bandstop、peaks、convolve、correlate、ifft | `expression` 或 `values`、`sample_rate`、`duration`、`cutoff`、`other` | `dominant_frequencies`、频域统计 |
| `ode` | solve_ivp | `equations`、`initial_conditions`、`interval`、`at` | `final`、时间序列结果 |
| `stats` | describe、percentile、correlation、regression、ttest、confidence_interval、distribution | `values`/`x`/`y`、`mean`、`q`、`name`、`parameters`、`level`、`between` | `statistic`、`p_value`、`mean`、分布估计 |

与 SymPy 的关键区别：
- Scientific 侧重浮点计算，默认返回近似值。
- `arrays.py` 显式拒绝 NaN/Inf 输入和输出。
- 大数组不直接列全，而是给出 shape、min/max/mean/std 及首尾截断片段。

```mermaid
flowchart TD
    Input["JSON 参数"] --> Validate["array / number / matrix 校验"]
    Validate --> ShapeCheck{"形状与元素数合法？"}
    ShapeCheck -->|否| Error["SciError(limit_exceeded / invalid_dimensions)"]
    ShapeCheck -->|是| NumericOps["NumPy/SciPy 操作"]
    NumericOps --> FiniteCheck{"结果为有限实数？"}
    FiniteCheck -->|否| NonFinite["non_finite_result"]
    FiniteCheck --> Output["number()/values()"]
    Output --> Truncation{"结果是否超长？"}
    Truncation -->|是| Summarize["shape/min/max/mean/std/first/last"]
    Truncation -->|否| ListAll["最多列出 MAX_LISTED_VALUES 个值"]
```

**图表来源**
- [arrays.py（Scientific）:12-L212](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L12-L212)
- [ops.py（Scientific）:24-L120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/ops.py#L24-L120)

**章节来源**
- [schema.py（Scientific）:1-L158](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/schema.py#L1-L158)
- [ops.py（Scientific）:1-L200](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/ops.py#L1-L200)
- [arrays.py（Scientific）:1-L212](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L1-L212)

### Schema 与数据类型总结

| 约束范围 | SymPy | Scientific |
|---|---|---|
| 字符串表达式 | 字符串参数经 `parse_expression` 解析 | 字符串经 `numeric.parse` 或 `parse_equation` |
| 数字 | 支持整型/浮点转字符串；精度由 `precision` 控制 | float 输入，NaN/Inf 被拒绝 |
| 数组 | 通常以 string 表示或 SymPy 内部结构；大型列表限 `MAX_ITEMS` | `array()` 最多 1,000,000 元素，每边矩阵最大 1000 |
| 输出长度 | 单字段上限 6000 字符 | 默认列出 32 值，超出转为 shape + 摘要 |
| 浮点格式 | `sp.N(..., precision)` | 输出保留 12 位有效数字，复数拆成 `re`/`im` |

**章节来源**
- [ops.py（SymPy）:25-L120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/ops.py#L25-L120)
- [arrays.py（Scientific）:12-L212](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L12-L212)

## 依赖关系分析
Swift 与 Python 的运行期依赖呈分层设计：

```mermaid
graph LR
    SwiftUI["ChatMessageViews"] --> TP["ToolCallPresentation"]
    TP --> SPS["SymPyToolsService"]
    TP --> STS["ScientificToolsService"]

    MGMT["MathGrounding"] --> MPolicy["policy.py"]

    Engine["Engine/MCP"] --> PSServer["tosh-sympy/server.py"]
    Engine --> SciServer["tosh-scientific 入口"]
    PSServer --> PSchema["schema.py"]
    PSServer --> POps["ops.py"]
    SciServer --> SSchema["schema.py"]
    SciServer --> SOps["ops.py"]
    SciServer --> SArrays["arrays.py"]
```

**图表来源**
- [ToolCallPresentation.swift:93-L148](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L93-L148)
- [symPyToolsService.swift:18-L86](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L18-L86)
- [schama.py（SymPy）:38-L122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L38-L122)
- [schema.py（Scientific）:23-L158](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/schema.py#L23-L158)
- [arrays.py（Scientific）:12-L212](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L12-L212)

关键耦合点：
- Swift 仅依赖 tool 名前缀和 `arguments` JSON，不依赖 SymPy/Scientific 内部实现。
- Python schema 是 Swift 提示 LLM 选择工具的契约。
- Policy 与 `MathIntent` 重复实现相近的意图分类逻辑，分别作用于 agent 端与引擎引导阶段。

**章节来源**
- [policy.py（SymPy agent）:1-L200](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/policy.py#L1-L200)
- [MathIntent.swift:16-L138](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathIntent.swift#L16-L138)

## 性能与可靠性

| 维度 | 现状与建议 |
|---|---|
| Python 进程启动 | `tosh-sympy` Python 运行时位于 `resources/tosh-sympy/python/bin/python3`，首次启动存在导入 SymPy/NumPy 开销。应缓存 MCP server，而非每次对话重启。 |
| 并行 worker | SymPyToolsService 会为每个 enabled 工具集合启动 MCP server；agent、sympy、scientific 可共用同一 runtime。未看到显式并发线程池，应在引擎层面避免过多重叠重型工具。 |
| 重试 | Python error 会以 JSON `error.message` 返回，Swift 的 `readable` 可将其展示；具体重试策略在 MCP engine 控制，不是 SymPyToolsService 的职责。 |
| 超时 | `timeout_ms=30_000` 用于 sympy/scientific server，agent 可达 900,000ms，因为一步积分或求特征值可能较慢。 |
| 内存 | `MAX_ELEMENTS=1_000_000`、`MAX_MATRIX_SIDE=1000`、`MAX_FIELD_CHARS=6000`、`MAX_ITEMS=64` 均保护大数组和超长表达式。 |
| 何时优先用 Scientific Tools | 如果问题是数据驱动的统计、拟合、插值、离散信号处理、含小数矩阵或数值积分，优先走 `scientific_*`；否则用 SymPy 保证符号精确性。 |

**章节来源**
- [SymPyToolsService.swift:44-L86](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L44-L86)
- `RemoteRelay timeout`
- [arrays.py（Scientific）:12-L40](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L12-L40)
- [ops.py（SymPy）:25-L44](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/ops.py#L25-L44)

## 启用方式与降级行为

### 设置开关
- SymPy 工具开关：`UserDefaults.standard.bool(forKey: SettingsKeys.sympyEnabled)`
- Scientific 工具开关：`UserDefaults.standard.bool(forKey: SettingsKeys.scientificEnabled)`

Swift 通过 `isEnabled` 暴露两个布尔开关。

**章节来源**
- [SymPyToolsService.swift:18-L30](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L18-L30)
- [ScientificToolsService.swift:16-L25](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L16-L25)

### AppObjects 与运行时发现
`AppObjects` 持有全局应用级状态，如 `server`、`models`、`control` 等。数学工具服务自身不直接持有 `AppObjects`，而是在 `serverArguments` 中使用 `Bundle.main.resourceURL` 查找 bundled `tosh-sympy`。

查找顺序：
1. `resources/tosh-sympy/python/bin/python3` 必须可执行。
2. 否则 `runtimeDirectory` 返回 nil，导致不启动相关 MCP server。
3. 若脚本没有构建出这个 bundling Python，SymPy/Scientific 工具会在 Swift 侧不可见。

**章节来源**
- [AppObjects.swift:13-L30](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L13-L30)
- [SymPyToolsService.swift:23-L35](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L23-L35)

### 缺失 helpers 时的降级
当 `tosh-sympy` Python 不存在时：
- `runtimeDirectory` 返回 nil。
- `serverArguments` 可能只包含管理员批准的 shared servers 或扩展中内联的 entries。
- `isEnabled` 仍反映 user default 开关，但找不到 Python 时并不会强制拉起一个空白 server。

Swift 不会因 missing helper 而崩溃，只是不把 SymPy 数学工具加入 MCP tool list。

**章节来源**
- [SymPyToolsService.swift:23-L60](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L23-L60)

### 远程 SymPy server 转发
`SymPyToolsService.relayEntry` 启动 `tosh_sympy/remote.py`，将本地 stdio MCP 请求转发到远程 URL：
- 支持 HTTP Streamable 与 SSE 两种传输。
- 只在同源范围内跟随 redirect。
- 敏感 headers 通过环境变量注入，不在命令行出现。

```mermaid
sequenceDiagram
    participant Engine as "Engine"
    participant Relay as "tosh_sympy/remote.py"
    participant Remote as "远程 MCP server"

    Engine->>Relay: "tools/list / request"
    Relay->>Remote: "POST/GET with session header"
    Remote-->>Relay: "tool list or result"
    Relay-->>Engine: "MCP JSON over stdio"
```

**图表来源**
- [remote.py（SymPy）:1-L120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/remote.py#L1-L120)
- [SymPyToolsService.swift:88-L142](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L88-L142)

**章节来源**
- [remote.py（SymPy）:1-L266](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/remote.py#L1-L266)

## 使用示例

### 示例一：Simplify 符号表达式
用户：“简化 `x**2 - 1`”。

Chat 层表现：
- Swift 将调用展示为 `.math` 类型，标题为 “Simplify”。
- Code 面板显示表达式 `x**2 - 1`。
- Python 返回 `exact="(x - 1)*(x + 1)"`，可能还附带 `numeric`。
- `ToolCallPresentation` 使用 `SymPyToolsService.readable` 展示“等价形式”和“difference”等信息。

注意：此文档不应把实际聊天内容复制粘贴到最终 Markdown 正文中，如需查看可参考 `SymPyToolsService.input` 与 `SymPyToolsService.readable` 的处理路径。

**章节来源**
- [SymPyToolsService.swift:127-L168](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L127-L168)
- [schema.py（SymPy）:8-L41](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L8-L41)
- [ToolCallPresentation.swift:109-L118](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ToolCallPresentation.swift#L109-L118)

### 示例二：求解线性方程组
用户：“求解方程组 ...”。

Swift 侧：
- tool 名为 `solve`，operation 可以是 `solve`、`solveset`、`nsolve` 或 `dsolve`。
- `equations` 是字符串数组，每项是一个数学文本表达。
- `ToolCallPresentation.input` 会将多个方程拼接成多行文本供卡片阅读。

Python 侧：
- `schema.check` 限定允许的操作与参数键。
- `ops` 层对 `equations`、`variables`、`initial_conditions`、`domain` 等进行解析与大小限制。

展示：
- 人类可读文本显示求解结果、残差或不闭合情况。
- 若 SymPy 找不到闭式解，`reply.open` 会把 unevaluated 表达式放入 `unevaluated`。

**章节来源**
- [schema.py（SymPy）:43-L67](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L43-L67)
- [SymPyToolsService.swift:150-L168](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L150-L168)
- [ops.py（SymPy）:85-L120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/ops.py#L85-L120)

### 示例三：数组广播求均值
用户给出一串数值，希望求均值或描述统计数据。

Swift 侧：
- 选择 `scientific_stats` 或更合适的 Scientific tool。
- `ScientificToolsService.input` 会展示 `values`/`x`/`y` 的长度。
- `readable` 优先显示 `value`/`mean`/`statistic`/`p_value` 等关键字段。

Python 侧：
- `arrays.values` 会对有限长度的数组直接返回列表。
- 超大数组只返回 `shape`、`min`、`max`、`mean`、`std` 及首尾各 8 个值。
- NaN/Inf 输入会被 `SciError("non_finite_input")` 拒绝；NaN/Inf 输出也被禁止。

```mermaid
flowchart TD
    Data["数值列表"] --> Validate["arrays.array()"]
    Validate --> CheckFinite["检查非 NaN/Inf"]
    CheckFinite --> Stats["stats.describe / stats.mean"]
    Stats --> Result["返回 mean/statistic/p_value"]
    Result --> HumanReadable["ScientificToolsService.readable"]
```

**图表来源**
- [arrays.py（Scientific）:151-L212](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L151-L212)
- [ScientificToolsService.swift:31-L78](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L31-L78)

**章节来源**
- [arrays.py（Scientific）:12-L212](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L12-L212)
- [ScientificToolsService.swift:31-L78](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ScientificToolsService.swift#L31-L78)

## 真实性校验：MathGrounding

`MathGrounding` 的任务是保护聊天答案中的数字不被 LLM 随意编造。它从“上一轮的用户消息和已验证工具回复”建立可信集合，然后检查最终回答。

核心机制：
1. 收集本轮工具调用中被标记为成功的数学工具结果。
2. 从 JSON reply 中提取公开字段，如 `exact`、`numeric`、`value`、`solution`、`mean`、`p_value` 等。
3. 扫描答案中出现的所有数字常量或命名常数。
4. 若数字未在用户输入或工具结果中声明，则要求再次计算或丢弃该数字。
5. 如果没有可用工具或最后一轮仍未收敛，则自动生成“已验证结果摘要”。

这实现了以下策略：
- 计算结果必须由工具产出，不能靠 LLM 记忆补充。
- 如果工具拒绝或未完成，最后一步只能重述已有工具结果。
- 对于 SymPy 无法得到闭式的结果，安全回答中会用特定消息说明“未获得闭式”。

```mermaid
flowchart TD
    Answer["LLM 最终答案"] --> Scan["提取数字与常量"]
    Known["用户消息 + Validated results"] --> Compare["对比已知值集合"]
    Scan --> Compare
    Compare --> Missing{"存在未验证数字？"}
    Missing -->|否| Keep["保留原答案"]
    Missing -->|是| Retry["插入重试提示"]
    Retry --> FinalCheck{"是否最后一轮或已重试？"}
    FinalCheck -->|是| SafeAnswer["输出已验证结果摘要"]
    FinalCheck -->|否| Again["重新调用工具"]
```

**图表来源**
- [MathGrounding.swift:14-L200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L14-L200)

**章节来源**
- [MathGrounding.swift:14-L200](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MathGrounding.swift#L14-L200)

## 测试参考

### SymPy agent 行为
- `tests/test_agent.py` 使用脚本化的 engine，模拟 LLM、工具调用、拒绝与验证结果保留。
- 测试覆盖：
  - 有效结果在后来的拒绝消息中仍存活。
  - 没有有效结果时显示 unresolved 信息。
  - 多个结果都保留。
  - 新数字出现在答案中时会触发回退或重写。
  - 计算请求不能跳过工具。
  - 不完整请求通过 clarify 追问。
  - 纯解释型请求正常由 LLM 回答。
  - 客户端消息被拒绝。

**章节来源**
- [test_agent.py:1-L200](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_agent.py#L1-L200)

### SymPy engine API 与 helper
- `test_engine_api.py` 测试 engine 暴露的接口。
- `test_helper.py` 测试对称性或辅助逻辑（文件结构中存在于 helpers 下）。

**章节来源**
- [engine_api.py（SymPy 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_engine_api.py)
- [helpers_test_helper.py（SymPy 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_helper.py)

### SymPy remote relay
- `test_remote.py` 验证远程转发协议，应检查同源限制、SSE fallback、header 传递和超时行为。

**章节来源**
- [remote.py（SymPy remote 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tests/test_remote.py)

### Scientific tools
- `tests/test_scientific.py` 应覆盖科学工具的结构化参数校验、数组限制、非有限值处理和输出摘要。

**章节来源**
- [test_scientific.py（Scientific 测试）](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tests/test_scientific.py)

## 故障排查

| 现象 | 可能原因 | 建议 |
|---|---|---|
| 看不到 SymPy/Scientific 工具 | `runtimeDirectory` 没找到 bundled Python | 确认 `scripts/build-sympy.sh` 构建了 `resources/tosh-sympy/python/bin/python3` |
| tool call 报 unknown argument | LLM 传入了 schema 不允许的字段 | 检查 model 是否遵循 `inputSchema.additionalProperties=False` |
| 数值结果包含 NaN | 输入或计算中途溢出 | Scientific tools 会抛出 `non_finite_input` 或 `non_finite_result`；调整区间或容差 |
| 数值过大导致缓慢 | 数组或矩阵超过限制阈值 | Scientific 限制元素数为 1,000,000；SymPy 限制字段长度和结果项数 |
| 最终答案出现不在工具结果中的数字 | MathGrounding 判定为未验证值 | 让回答改用工具返回值，或在请求中补全所需数字 |
| 外部 SymPy server 请求失败 | 同源 redirect 被拒绝或远端无 streamable HTTP | 检查 `remote.py` 的同源策略、URL、headers env 和 transport |

**章节来源**
- [SymPyToolsService.swift:23-L35](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/SymPyToolsService.swift#L23-L35)
- [schema.py（SymPy）:38-L122](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/schema.py#L38-L122)
- [arrays.py（Scientific）:12-L80](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-scientific/tosh_scientific/arrays.py#L12-L80)
- [remote.py（SymPy）:1-L120](https://github.com/Bemly/toshllm/blob/main/helpers/tosh-sympy/tosh_sympy/remote.py#L1-L120)

## 结论
ToshLLM 的数学与科学计算通道并非“让 LLM 执行任意 Python”，而是一个由 Swift 控制、Python 执行的受控管道：

- Swift 端负责工具发现、参数展示和结果可读化。
- Python 端通过严格 schema 限制操作的名称、参数与结果体积。
- SymPy 提供符号精确运算，Scientific 提供受限 NumPy/SciPy 数值运算。
- `MathGrounding` 确保 Chat 最终答案的数字具有明确来源。
- 测试覆盖了 agent 流、engine API、remote relay 与科学工具输入输出。

在日常使用中，应避免把任意 Python 脚本交给这两个工具；如果需要大量数组处理，优先选择 Scientific Tools；如果需要精确符号推导、变换或代数恒等式，优先选择 SymPy。这样既能获得可靠的计算结果，又能维持可控的安全边界。