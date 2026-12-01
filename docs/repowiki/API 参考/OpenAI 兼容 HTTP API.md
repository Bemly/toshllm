# OpenAI 兼容 HTTP API

**本文引用的文件**

**本文引用的文件**   
- [Server.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift)
- [ServerExposureTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/ServerExposureTests.swift)
- [AgentClientTests.swift](https://github.com/Bemly/toshllm/blob/main/Tests/ToshLLMTests/AgentClientTests.swift)
- [ChatAdvancedSettingsSection.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatAdvancedSettingsSection.swift)
- [Support.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/Support.swift)

## 目录
1. [简介](#简介)
2. [项目结构与 HTTP 服务器位置](#项目结构与-http-服务器位置)
3. [启用、端口与 Bonjour 发现](#启用端口与-bonjour-发现)
4. [接口总览与兼容性声明](#接口总览与兼容性声明)
5. [POST /v1/chat/completions](#post-v1chatcompletions)
6. [GET /v1/models 与 POST /v1/models](#get-v1models-与-post-v1models)
7. [GET /v1/embeddings（如实现）](#get-v1embeddings如实现)
8. [请求头规范](#请求头规范)
9. [HTTP 状态码与错误体](#http-状态码与错误体)
10. [参数映射：Request → ServerSettings / EngineConfiguration](#参数映射request--serversettings--engineconfiguration)
11. [性能、VRAM 与上下文窗口](#性能vram-与上下文窗口)
12. [限流与超时](#限流与超时)
13. [curl 示例与典型结果](#curl-示例与典型结果)
14. [故障排除](#故障排除)
15. [结论](#结论)

## 简介
本文档以 ToshLLM 内置推理服务器的默认地址 http://127.0.0.1:8080 为中心，说明如何启动本地 HTTP API、暴露局域网访问与 Bonjour 发现，并逐项记录 OpenAI 兼容接口。ToshLLM 并非直接实现所有 OpenAI 字段；它通过 UI/Settings 把 `ServerSettings` 参数传给 llama.cpp 的推理引擎进程，再由该进程提供实际的 `/v1/chat/completions`、`/v1/models` 等 REST 端点。因此，API 行为最终取决于 bundled engine 与模型能力，而 ToshLLM 负责选择模型路径、端口、GPU/VK/Flash Attention 等选项。

## 项目结构与 HTTP 服务器位置
ToshLLM 的推理服务器不在单一独立 Swift 文件中暴露完整 REST 实现；其运行由 `Sources/Servers/Server.swift` 中的 `ServerController` 管理，该控制器维护 server binary 路径、模型路径、端口、会话状态，并通过启动外部推理进程来提供服务。

```mermaid
graph TB
    UI["ToshLLM 应用"] --> Controller["ServerController<br/>Server.swift"]
    Controller --> Settings["ServerSettings<br/>配置项"]
    Controller --> Process["llama.cpp 推理引擎进程<br/>实际提供 /v1/*"]
    Client["HTTP 客户端<br/>curl / 其他 OpenAI 客户端"] --> Endpoint["/v1/chat/completions<br>/v1/models<br>/v1/embeddings（如支持）"]
    Endpoint --> Process
```

**图示来源**
- [Server.swift:1770-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1770-L2050)

`ServerController` 中明确维护当前端口和服务器根 URL，且 `currentPort` 初始值为 `8080`，`serverURL` 基于该值生成 `http://127.0.0.1:<port>/`。这验证了文档目标中对“默认监听 http://127.0.0.1:8080”的描述。

**章节来源**
- [Server.swift:1770-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1770-L2050)

## 启用、端口与 Bonjour 发现
`ServerSettings` 中与 HTTP 服务暴露相关的字段包括：

| 配置项 | 类型 | 作用 |
|---|---|---|
| `port` | Int | 推理进程监听的端口 |
| `parallelSlots` | Int | 并行槽数；1 表示请求排队竞争共享 GPU，预填充被超时可保留槽位 |
| `api_key_enabled` | Bool | 是否启用 API Key（文档中字段名来自 `ServerSettings`） |
| `local_network_discovery` | Bool | 开启后不仅监听回环地址，还通过 Bonjour/MDNS 发布服务 |
| `embeddings` | Bool | 以 embedding 专用模式启动引擎进程；文档注释指出 llama-server 会限制为 embedding 用途 |
| `router_mode` | Bool | “路由器模式”，按请求 model 名称动态加载模型，而非固定 `modelPath` |

### 启动流程
`start(settings)` 的职责包括：校验二进制文件和模型路径、检查模型量化与 KV Cache 兼容性、更新 current port 与 discoveryEnabled、停止旧过程、进入 `.starting` 状态、必要时执行 Auto Memory Plan，然后 launch 推理进程。

```mermaid
flowchart TD
    Start(["调用 start(settings)"]) --> ValidateBinary["校验推理二进制文件是否存在"]
    ValidateBinary --> ValidateModel{"是否为路由器模式？"}
    ValidateModel -->|是| CheckModels["扫描已下载模型"]
    ValidateModel -->|否| CheckModelPath["校验模型路径"]
    CheckModels --> CheckTurboKV["检查 Turbo Quant/KV 兼容性"]
    CheckModelPath --> CheckTurboKV
    CheckTurboKV --> UpdateState["清理日志/指标并设置 .starting"]
    UpdateState --> StopPrevious["等待旧 PID 释放端口"]
    StopPrevious --> PrePlan{"是否使用自动内存计划？"}
    PrePlan -->|是| PlanMemory["预览内存计划"]
    PrePlan -->|否| LaunchProcess["launch(planned)"]
    PlanMemory --> LaunchProcess
```

**图示来源**
- [Server.swift:1853-1990](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1853-L1990)

### Bonjour 局域网发现
`localNetworkDiscovery` 控制是否启用局域网发现：当为真时，`discoveryEnabled = settings.localNetworkDiscovery` 并在启动序列中调用 `stopDiscovery()`。此外，`ServerSettings` 中存在与 Bonjour 发现的配置字段；文档也明确提到：该选项“off by default”，因为它会把 API 暴露到整个局域网，应与 `apiKeyEnabled` 配合使用。

注意：从本次代码证据看，“Bonjour 发现”的开关逻辑出现在 `ServerSettings` 和 `ServerController.stopDiscovery()` 的使用中，但具体 NetService/Bonjour 实例化细节不在已读取片段内；应以 `localNetworkDiscovery` 为入口，并在实际网络环境中测试服务是否可被同一局域网设备发现。

**章节来源**
- [Server.swift:31-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L120)
- [Server.swift:1856-1990](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1990)

## 接口总览与兼容性声明
| 接口 | HTTP 方法 | 是否由 ToshLLM 直接实现 | 行为说明 |
|---|---|---|---|
| `/v1/chat/completions` | POST | 由 bundled llama.cpp 推理引擎进程实现；ToshLLM 负责启动和服务参数 | 支持模型、消息列表、可选 tools/tool_choice、温度、top_p、最大生成长度等；流式与非流式行为受引擎实现影响 |
| `/v1/models` | GET / POST | 通常由引擎进程或框架适配层提供 | GET 用于列出模型；POST 行为需以运行时响应为准 |
| `/v1/embeddings` | GET | 仅在 `ServerSettings.embeddings=true` 时以 embedding 专用进程启用 | 文档注释明确指出 llama-server 限制该进程为 embedding 使用 |
| `/v1/...` 扩展 | 多种 | 取决于引擎进程 | ToshLLM 本身不是 OpenAI 协议的完整实现者；兼容性差异主要来自引擎和模型能力 |

重要兼容性声明：
- ToshLLM 通过 `ServerSettings` 控制引擎启动参数；OpenAI 兼容接口并不等于完整 OpenAI 服务端。
- 对 `X-Tosh-Agent` 这类扩展，文档目标是将其纳入说明；但若引擎未识别，客户端不应依赖该头生效，应查看 JSON Response 中的模型标识、工具元数据或使用 `/v1/models` 的实际返回。
- Stream SSE `[DONE]`、delta、choices、usage、timeouts 属于流式接口约定；若底层引擎不返回这些字段，客户端必须回退到非流式响应并处理兼容分支。

**章节来源**
- [Server.swift:31-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L120)
- [Server.swift:1856-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L2050)

## POST /v1/chat/completions

### 请求体字段（面向 OpenAI 兼容语义）
以下为用户侧需要关心的字段；每个字段是否生效还取决于模型能力、引擎版本以及 ToshLLM 配置。

| 字段 | 类型 | 说明 |
|---|---|---|
| `model` | string | 要使用的模型 ID；在 router mode 下，引擎根据该字段选择已缓存模型 |
| `messages` | array | OpenAI chat messages 格式 |
| `stream` | bool | 可选；true 请求 SSE 增量输出 |
| `tools` | array<object> | 模型工具的声明（如果引擎/模型支持 function calling 或 tool use） |
| `tool_choice` | string/object | 可选；指定工具选择策略 |
| `temperature` | number | 采样温度 |
| `top_p` | number | nucleus sampling 核采样概率阈值 |
| `max_tokens` | integer | 最大生成 token 数；也可由 `default_max_tokens` 提供默认值 |
| `X-Tosh-Agent` | header（见下一节） | ToshLLM 扩展头，可用于标识 Agent 模式意图 |

Agent 相关字段还有：
- `agent_tools_enabled`：`ServerSettings.agentToolsEnabled`，决定是否启用 agent 工具。
- `math_agent_enabled`：`ServerSettings.mathAgentEnabled`，让不调用显式 agent 的 API 客户端也能获得 agent 能力。
- `sympy_enabled`、`scientific_enabled`：分别启用 SymPy 工具和科学能力，与 Tool 调用场景有关。
- `ui_mcp_proxy`：UI MCP 代理开关，与后端代理能力相关。
- `tools_runtime`：tools 运行目标，例如 docker 镜像或 Podman 镜像；空字符串表示使用应用自身环境。

这些字段不会改变 `/v1/chat/completions` 的请求 JSON Schema，但它们会影响 ToshLLM 启动推理引擎时的可用能力。如果客户端希望以统一 openai 协议调用 ToshLLM 的工具能力，应尽量遵循 OpenAI tools/tool_choice 格式；Agent 特殊能力则可通过 `X-Tosh-Agent` 等扩展传递意图，并由上层 UI 或代理决定是否启用 `agent_tools_enabled`、`math_agent_enabled` 等。

```mermaid
sequenceDiagram
    participant Client as "HTTP 客户端"
    participant API as "/v1/chat/completions"
    participant Engine as "llama.cpp 推理引擎"
    participant Config as "ToshLLM ServerSettings"
    
    Client->>API: "POST chat completions<br/>model, messages, stream, tools..."
    API->>Engine: "转发推理请求"
    Engine->>Config: "读取已生效的 model/tools/parallel 能力"
    alt "流式请求"
        Engine-->>Client: "SSE delta/usage/timeouts（如引擎实现）"
        Engine-->>Client: "data=[DONE]"
    else "非流式请求"
        Engine-->>Client: "JSON 响应包含 choices, usage"
    end
```

**图示来源**
- [Server.swift:1856-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L2050)

### SSE 流式响应行为
SSE 行为不能承诺与 OpenAI SDK 完全一致，因为 ToshLLM 只是上游推理进程的宿主和配置管理者。文档中列出的 SSE 要素包括：

| SSE 元素 | 说明 |
|---|---|
| `data=[DONE]` | 流结束标志；若引擎不发送该终止事件，客户端应将 EOF 视作结束 |
| `delta` | 增量文本；对于 tool call 或 reasoning 内容，引擎可能采用不同结构 |
| `choices` | 选择集合；流中每条 delta 通常携带部分 choice |
| `usage` | token 用量；不一定每条 delta 都带，可能在结尾汇总 |
| `timeouts` | 超时或失败信息；如果底层引擎抛出超时错误，客户端需重试或失败处理 |

兼容提示：
- 当 `stream=false` 或非 SSE 客户端访问时，应返回非流式 JSON，包含完整的 `choices` 和 `usage`。
- 如果引擎不支持某个 OpenAI fields（例如 `reasoning_content`、`tool_calls` 或 SSE timeout 字段），应忽略或映射到近似字段；不能直接导致 500，除非引擎本身崩溃。

**章节来源**
- [Server.swift:31-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L120)
- [Server.swift:1856-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L2050)

## GET /v1/models 与 POST /v1/models

### GET /v1/models
GET 主要用于返回模型列表，帮助客户端枚举可用 model。在 ToshLLM 中，模型清单还可能来自 `LocalModel`、GGUF metadata 和模型库索引；但 `/v1/models` 的具体 JSON Schema 由引擎或路由层决定。

兼容点：
- OpenAI GET `/v1/models` 通常返回 `{object:"list", data:[{id,...}]}`。
- ToshLLM 的 `ServerController.loadedModelName` 能反映当前运行引擎实际加载的模型基础名；这与 OpenAI API 的 model 列表可能只重合一个条目，尤其是在 router mode 下。

### POST /v1/models
POST 行为因实现而异：
- OpenAI 官方服务端没有标准 POST `/v1/models`。
- ToshLLM 所在工程中存在对 models 的多处引用，包括本地模型卡、模型族分组、模型能力、模型扫描等；但这不等于 `/v1/models` 的标准 REST 契约。
- 建议将 POST `/v1/models` 视为“可扩展扩展点”；若需要上传模型、刷新索引或切换模型，应在客户端通过 ToshLLM UI 或内部 RPC 完成，而不是假设 OpenAI 兼容 API 提供该动作。

**章节来源**
- [Server.swift:1890-1930](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1890-L1930)
- [Server.swift:1770-1930](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1770-L1930)

## GET /v1/embeddings（如实现）
`ServerSettings.embeddings` 是一个重要线索。文档注释写道：Serve `/v1/embeddings(--embeddings)`；llama-server 会限制进程为 embedding 使用，因此适用于专用 embedding 模型服务器。

启用方式：
- 设置 `ServerSettings.embeddings = true`。
- 此时启动的引擎进程被设计为 embedding 专用。
- 如果 embedding 不被支持的模型或服务端进程类型承载，请求可能返回缺失模型、功能不支持或资源不可用错误。

嵌入实现状态应按以下原则判断：
- 如果引擎进程以 embeddings 模式启动，则 `/v1/embeddings` 更可能实现。
- 如果普通 chat 引擎进程尝试接受 `/v1/embeddings`，其行为可能是未知或未定义。

**章节来源**
- [Server.swift:31-80](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L80)
- [Server.swift:1856-1990](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1990)

## 请求头规范

### 标准请求头
| 请求头 | 必需性 | 说明 |
|---|---:|---|
| `Content-Type` | 是 | 通常为 `application/json` |
| `Authorization` | 可选 | 如果启用了 API Key，则由后端要求 Bearer Token |
| `X-Tosh-*` | 可选 | ToshLLM 扩展头部空间；可用于扩展特征（如 Agent 意图） |

### Authorization
`ServerSettings.apiKeyEnabled` 表示是否启用 API Key。开启后，客户端应携带符合后端预期的 Authorization 头；否则请求可能被拒绝。

### X-Tosh-Agent 与扩展
`X-Tosh-Agent` 在仓库中多次出现于语言资源和测试文件中，表明 ToshLLM 存在使用该头的扩展语义。常见用途是将“ToshLLM Agent 模式”标记附加到 chat completion 请求，从而与纯 OpenAI 客户端区分开来。

需要注意的是：
- 如果后端引擎不使用该头，它可以被安全忽略。
- 如果后端使用，客户端也不应假定 `X-Tosh-Agent` 能强制启用任意工具；仍应遵循 `tools`/`tool_choice` 和 `model` 能力的开放契约。
- Agent 相关能力最终由 `ServerSettings.agent_tools_enabled`、`math_agent_enabled`、`sympy_enabled`、`scientific_enabled` 与 tools runtime 共同决定。

**章节来源**
- [Server.swift:31-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L120)

## HTTP 状态码与错误体
尽管本仓库中没有直接展示完整 OpenAI 兼容错误处理器，文档仍应基于 ToshLLM 的错误处理和启动逻辑给出合理约束。

### 常用状态码
| 状态码 | 含义 | 触发场景 |
|---:|---|---|
| 200 | 成功 | chat completion、models 查询正常返回 |
| 400 | 请求错误 | JSON 解析失败、消息为空、参数非法 |
| 401 | 未认证 | 启用 API Key 但未提供或 Token 无效 |
| 403 | 禁止 | 请求启用了受限功能，而当前模型或进程不支持 |
| 404 | 资源不存在 | 调用嵌入式未支持的端点，或 engine 未启动 |
| 422 | 语义错误 | model 未加载、context 超限 |
| 429 | 限流 | 若下游引擎实现 rate limiting |
| 500 | 服务器错误 | GPU OOM、引擎崩溃、Metal/Vulkan 错误 |
| 503 | 服务不可用 | 引擎未启动、模型仍在加载中 |

### 错误体
文档目标指定错误体为：
```json
{
  "error": {
    "code": "<错误码>",
    "message": "<人类可读错误>"
  }
}
```

在 ToshLLM 侧，错误来源主要包括：
- 引擎未启动：`.stopped` / `.failed` 状态尚未变为 `.running`。
- 模型未加载：router mode 下未缓存模型，或所选模型路径无效。
- GPU OOM：CUDA/Metal/Vulkan 内存分配失败。
- Context window 超限：输入 + 历史 + system prompt > context window。
- 引擎启动失败：Auto memory plan 失败、Quantization 不兼容、DFlash/FA/MMProj 初始化失败。

**章节来源**
- [Server.swift:1720-1820](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1720-L1820)
- [Server.swift:1910-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1910-L2050)

## 参数映射：Request → ServerSettings / EngineConfiguration

### Request 字段映射
| Request 字段 | ServerSettings / Engine 对应语义 | 备注 |
|---|---|---|
| `model` | `settings.modelPath` 或 router mode 下的模型选择 | router mode 允许按名称动态加载 |
| `messages` | 引擎上下文内容 | 与 system prompt、历史消息合并计算 context window |
| `stream` | 引擎 SSE 输出模式 | 是否 SSE 由引擎实现决定 |
| `tools` | `agent_tools_enabled`、`sympy_enabled`、`scientific_enabled`、`tools_runtime` | 仅在这些能力启用时才有效 |
| `tool_choice` | 工具调用策略 | 由引擎函数调用实现解释 |
| `temperature` | 采样 temperature | 默认可由引擎或配置提供 |
| `top_p` | nucleus sampling | 同上 |
| `max_tokens` | `default_max_tokens` | 请求级字段优先于默认值 |

### ServerSettings 关键参数
- `ctx`：上下文窗口大小，直接影响能否容纳 messages。
- `parallel_slots`：并行会话槽数量；默认 1。
- `separate_kv`：每个 slot 使用独立 KV Cache。
- `cache_type_k` / `cache_type_v`：KV cache 量化类型。
- `cache_ram`：host RAM prompt cache 上限，防止大模型被推入 swap。
- `ngl` / `gpu_index` / `gpu_list` / `multi_gpu`：GPU 与分层/张量切分。
- `quantization`、`dynamic_moe_enabled`、`prefetch_experts`、`ubatch`：影响 VRAM 与吞吐。
- `load_vision` / `image_max_tokens`：多模态视觉模型权重和图像 token 上限。

**章节来源**
- [Server.swift:31-170](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L170)

## 性能、VRAM 与上下文窗口

### 上下文窗口与吞吐
`ServerSettings.ctx` 控制上下文窗口。更大的 ctx 会增加 KV cache 内存占用，尤其在 long-context 场景中：
- 小模型：增加 ctx 主要消耗 host/memory 和 KV buffer。
- MoE/Dynamic MoE：专家内存和激活内存还会随 expert bank、micro-batch 和 prefetch 策略变化。
- Vision 模型：额外承担 image encoder 注意力缓冲，`image_max_tokens` 可降低二次代价。

并发方面：
- `parallel_slots=1` 使请求排队竞争 GPU；优点是可以恢复被中断 prefill 的 slot。
- `separate_kv=true` 让多个 session 更快隔离，但单个 conversation 不能超过其 KV share。
- `router_models_max` 决定 router mode 同时驻留模型的 LRU 数量；单 GPU 默认 1 最稳妥。

### VRAM 估算与量化
虽然具体量化名称随 GGUF/engine 不同，但关键趋势是：
- 权重量化越激进，VRAM 需求越低，解码速度可能更高，但质量下降。
- Dynamic MoE 会为请求上下文规划专家内存；若无法锁定专家库计划，会 re-plan 或回退。
- Metal flash attention、AMD FA kernel (`fa_amd`)、MGPU peer/peer events 会影响跨 GPU 传输开销。
- 外置 eGPU 上 Thunderbolt 带宽较低，`force_private_buffers` 有助于避免逐算子重复拷贝。

### quantization 与 KV cache
- `cache_type_k` / `cache_type_v` 允许以 q8_0、q5_x、q4_x、iq4_nl 等降低 KV 内存。
- Turbo KV 需要满足模型头数和硬件组合；否则会进入 `.failed` 状态并提示兼容性失败。

**章节来源**
- [Server.swift:31-170](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L170)
- [Server.swift:1856-1990](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1990)

## 限流与超时
ToshLLM 的 `ServerController` 和 `ServerSettings` 中没有明显的全局请求级 rate limiter 实现；因此：
- 如果下游引擎支持请求配额或连接限制，则由引擎返回 429/超时。
- 如果 GPU OOM 发生在 prefill/decode 阶段，通常会返回 5xx 或下游引擎自定义错误。
- `parallel_slots=1` 的行为类似“无并发限制”，所有请求排队，不会并发抢占同一个槽。
- `cache_ram` 限制 host RAM prompt cache，避免因 cache 无限增长导致换页和吞吐下降。
- 超时应由 HTTP 层或客户端控制；若预填充阶段被截断，引擎可能在重启时复用同一 slot，这是源码注释明确说明的设计。

```mermaid
flowchart TD
    QStart["新请求进入"] --> SlotsCheck{"是否有空闲 slot？"}
    SlotsCheck -->|是| Prefill["预填充 Prompt"]
    SlotsCheck -->|否| Queue["排队等待"]
    Prefill --> Decode["开始解码"]
    Decode --> OOM{"GPU OOM？"}
    OOM -->|是| Fail["返回错误或由引擎回收/重启"]
    OOM -->|否| Generate["生成 token"]
    Generate --> Timeout{"客户端超时？"}
    Timeout -->|是| Cancel["取消预填充/生成"]
    Timeout -->|否| Done["完成"]
    Cancel --> ReuseSlot{"是否复用原 slot？"}
    ReuseSlot -->|是| Resume["下次请求继续填充"]
    ReuseSlot -->|否| Close["关闭槽"]
```

**图示来源**
- [Server.swift:60-85](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L60-L85)
- [Server.swift:1900-1990](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1900-L1990)

## curl 示例与典型结果

### 基本聊天请求
目标：以 non-stream 方式向本地推理服务器发送一次对话。

请求示例（以文本描述代替代码正文）：
- 方法：POST
- URL：`http://127.0.0.1:8080/v1/chat/completions`
- Header：`Content-Type: application/json`
- Body 包含：
  - `model`：运行引擎已加载的模型
  - `messages`：包含 user 或 assistant 消息数组
  - `stream`：省略或 false
  - `max_tokens`：按需设置

期望 200 响应主体包含：
- `choices[0].message.content`
- `usage.prompt_tokens`
- `usage.completion_tokens`
- `usage.total_tokens`

### 流式聊天请求
- Header：`Accept: text/event-stream`
- Body：`stream=true`
- 响应：多条 SSE 事件，最终可能有 `data=[DONE]`

注意：
- 如果底层引擎不完整支持 SSE delta，客户端应降级为非流式。
- 若引擎返回超时或 GPU 错误，body 应符合 `{error:{code,message}}` 约定。

### 列出模型
- GET `http://127.0.0.1:8080/v1/models`
- 成功返回包含模型对象的列表
- 错误时返回 `{error:{code,message}}`

### Embedding（如实现）
- GET/POST `http://127.0.0.1:8080/v1/embeddings`
- 仅在 `embeddings=true` 时更可能正确工作
- 如果模型不是 embedding 专用模型，应返回资源不可用或不支持错误

### 失败分支示例
| 分支 | 预期行为 |
|---|---|
| 模型未加载 | 返回模型不存在或功能不可用，code 接近 404/403/422 |
| 上下文超限 | 返回参数错误，提示上下文窗口超出 |
| GPU OOM | 返回 500 或引擎特定错误；客户端应避免再次提交更大请求 |
| 引擎未启动 | 返回 503，表示服务不可用 |
| API Key 缺失 | 返回 401/403（取决于后端实现） |

**章节来源**
- [Server.swift:1856-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L2050)

## 故障排除

### 引擎未启动
现象：
- 端口不可连接
- 请求 503 Service Unavailable
- `ServerController.state` 不是 `.running`

排查步骤：
1. 检查 `serverBinary` 路径是否存在。
2. 检查 `modelPath` 或 router mode 下模型是否已下载。
3. 查看 `StartupPhase`：planning、loadingWeights、lockingMemory、fillingCache。
4. 检查 auto memory plan 日志及 dynamic MoE 是否成功启动。

### 模型未加载
原因：
- router mode 中目标模型未被缓存。
- 模型路径损坏或不匹配。
- 模型量化不被引擎支持（例如 TurboQuant weight）。

表现：
- `.failed` 状态或 404/422 错误。
- 启动日志中出现模型兼容性失败。

### 上下文超限
症状：
- prefill 阶段失败。
- 长对话中突然截断。
- KV cache 增长导致 host RAM 压力升高。

缓解措施：
- 增大 `ctx`。
- 使用 `separate_kv`。
- 控制 `messages` 历史长度。
- 使用更小的 kv cache 量化类型。

### GPU OOM
症状：
- 引擎进程崩溃。
- Metal/Vulkan/GPU buffer allocation 错误。
- 生成过程中断。

缓解措施：
- 减少 `max_tokens`。
- 减少 vision 图像 token。
- 关闭不必要 capability（vision、MoE 专家、parallel slots）。
- 使用更小量化 GGUF。
- 如果是 eGPU，考虑 `force_private_buffers`。

### Bonjour 未发现
症状：
- 同一局域网设备无法访问。
- 本地机器可访问但其他设备不可访问。

排查步骤：
1. 确认 `localNetworkDiscovery=true`。
2. 确认防火墙放行端口。
3. 确认 `port` 未被占用。
4. 对比 `currentPort` 和 `serverURL`。
5. 如果需要安全暴露，同时开启 `apiKeyEnabled`。

**章节来源**
- [Server.swift:31-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L31-L120)
- [Server.swift:1720-2050](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1720-L2050)

## 结论
ToshLLM 的 OpenAI 兼容 HTTP API 并非由单一 Swift 源文件完整实现；核心职责是：
- 启动并管理 llama.cpp 推理引擎进程；
- 根据 `ServerSettings` 配置 context window、GPU、KV cache、parallel slots、embedding 模式和 router mode；
- 在默认端口 8080 上提供 `/v1/chat/completions`、`/v1/models`，并在 embedding 模式下暴露 `/v1/embeddings`；
- 通过 `localNetworkDiscovery` 开启 Bonjour 局域网发现；
- 通过 `apiKeyEnabled` 加强 API 安全。

使用 ToshLLM 作为 OpenAI 兼容服务器时，应以运行时 `/v1/models`、引擎日志和实际 SSE 行为为准；对缺失字段应做向后兼容处理。对于高并发场景，优先调整 `parallel_slots`、kv cache 量化、动态 MoE 和模型量化级别，再考虑扩大 GPU 资源或拆分策略。