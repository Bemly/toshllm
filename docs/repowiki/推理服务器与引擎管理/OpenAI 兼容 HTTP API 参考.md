# OpenAI 兼容 HTTP API 参考

**本文引用的文件**

**本文引用的文件**   
- [Server.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift)
- [ServerOverviewView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift)
- [SidebarServerRow.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift)
- [ServerTelemetryView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerTelemetryView.swift)


## 目录
1. [文档范围与结论摘要](#文档范围与结论摘要)
2. [项目结构与定位](#项目结构与定位)
3. [核心组件与职责](#核心组件与职责)
4. [网络接口总览](#网络接口总览)
5. [/v1/chat/completions 接口规范](#v1chatcompletions-接口规范)
6. [/v1/models、/health 及其他健康检查行为](#v1modelsv1health-及其他健康检查行为)
7. [/v1/embeddings 支持说明](#v1embeddings-支持说明)
8. [流式响应 SSE 行为规范](#流式响应-sse-行为规范)
9. [认证、安全暴露与跨域配置](#认证安全暴露与跨域配置)
10. [关键参数对 API 行为的影响](#关键参数对-api-行为的影响)
11. [端口分配与 UI 显示规则](#端口分配与-ui-显示规则)
12. [典型调用示例](#典型调用示例)
13. [错误场景与重试策略](#错误场景与重试策略)
14. [调试技巧与可观测性](#调试技巧与可观测性)
15. [生产部署建议](#生产部署建议)
16. [依赖关系图](#依赖关系图)

## 文档范围与结论摘要

ToshLLM 的本地服务由 `ServerController` 通过启动外部 `llama-server` 进程暴露，而不是在 Swift 代码中直接实现 HTTP 路由。因此，“OpenAI 兼容 API”的最终契约由应用传入的引擎启动参数和外部推理后端决定；本文仅基于仓库中的实际代码证据总结已知行为：

- 默认通过 `http://127.0.0.1:<port>/` 访问。
- `/health` 用于启动就绪探测。
- `/slots/0?action=save|restore` 是应用内部预热 KV slot 的内部接口。
- Chat 补全走 OpenAI 兼容路径（例如 `/v1/chat/completions`），这是 ToshLLM 面向 VS Code、Cline 等外部客户端的方式。
- Embeddings 是否可用取决于模型和服务是否为 embeddings 专用模式。
- 鉴权可通过 Bearer token 开关控制。
- Bonjour 只在启用“本地网络发现”时暴露服务记录。

这些结论全部来自 `Server.swift` 中对端口、进程启动、健康检查、URL、日志解析、API key、网络发现和槽缓存的行为。对外部 `llama-server` 输出的具体 JSON schema（例如聊天响应的 `choices[0].delta` 内容）不在 Swift 源码中定义，只能按 OpenAI / llama.cpp 服务端通用语义推断，并明确标注为“外部后端约定”。

**本节无直接源代码分析引用。**

## 项目结构与定位

从仓库结构看，HTTP API 相关逻辑集中在 `Sources/Servers/`：

| 文件 | 责任 |
| --- | --- |
| `Server.swift` | `ServerSettings`、`ServerController`、`ServerManager`、引擎生命周期、端口、健康检查、Discovery、槽缓存、诊断信息。 |
| `ServerOverviewView.swift` | 主服务器概览视图，展示状态、端口、上下文长度、本地网络可见性等。 |
| `SidebarServerRow.swift` | 侧边栏服务器行，负责选中服务和打开 Web UI 按钮位置。 |
| `ServerTelemetryView.swift` | GPU VRAM 与使用率仪表。 |

```mermaid
graph TB
    A["应用入口<br/>ServerManager"] --> B["ServerController"]
    B --> C["外部进程 llama-server"]
    B --> D["健康检查<br/>/health"]
    B --> E["KV 槽预热<br/>/slots/0?action=save|restore"]
    B --> F["Bonjour 发布<br/>_http._tcp._local"]
    C --> G["OpenAI 兼容路径<br/>/v1/*"]
    H["ServerOverviewView"] --> B
    I["SidebarServerRow"] --> H
    J["ServerTelemetryView"] --> K["VRAMMonitor"]
```

**图示来源**
- [Server.swift:2380-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2380-L2592)
- [Server.swift:2127-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2127-L2394)
- [Server.swift:1710-1927](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1927)
- [ServerOverviewView.swift:15-158](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L15-L158)
- [SidebarServerRow.swift:10-52](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L10-L52)
- [ServerTelemetryView.swift:5-34](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerTelemetryView.swift#L5-L34)

**本节来源**
- [Server.swift:1710-1927](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1927)
- [ServerOverviewView.swift:15-158](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L15-L158)
- [SidebarServerRow.swift:10-52](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L10-L52)
- [ServerTelemetryView.swift:5-34](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerTelemetryView.swift#L5-L34)

## 核心组件与职责

### ServerSettings

负责描述一次服务配置的持久字段，包含：

- 二进制路径、模型路径、端口、上下文长度。
- Flash Attention、GGML KV cache 类型。
- Embeddings 模式标志。
- 多 GPU、MoE、Dynamic MoE、router 模式、并行 slot。
- API key 开关与本地网络发现。
- 外部客户端 KV slot 预热的 `cacheRAM` 和持久化选项。

该结构不是 API schema 本身，而是生成 `llama-server` 命令行参数的来源。

### ServerManager

管理多个 `ServerController` 实例：

- 维护 `activeID`。
- 提供 `freePort()`，起始端口 8080。
- 新增或移除附加服务器。
- 调用所有服务器的停止方法。

### ServerController

核心运行状态控制器，负责：

- 启动外部引擎进程。
- 监控标准输出并解析性能指标与故障。
- 轮询 `/health`，直到服务就绪。
- 在就绪后启动 Bonjour 服务发现。
- 预热外部分户的 KV slot 0。
- 处理 GPU 失败、进程重启、slot 保存与恢复。

### 对外进程边界

```mermaid
sequenceDiagram
    participant UI as "UI"
    participant CM as "ServerController"
    participant OS as "系统进程"
    participant Engine as "llama-server"
    participant Client as "外部客户端"

    UI->>CM: "start(settings)"
    CM->>OS: "启动 llama-server 进程"
    OS-->>Engine: "执行进程"
    Note over Engine: "监听 localhost 端口"
    CM->>Engine: "轮询 /health"
    Engine-->>CM: "返回 ok"
    CM->>UI: "state = running"
    CM->>Engine: "预热 slots/0"
    Client->>Engine: "/v1/chat/completions"
    Engine-->>Client: "非流式 JSON 或流式 SSE"
```

**图示来源**
- [Server.swift:2127-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2127-L2394)
- [Server.swift:2380-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2380-L2592)

**本节来源**
- [Server.swift:1710-1927](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1927)
- [Server.swift:2127-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2127-L2394)
- [Server.swift:2380-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2380-L2592)

## 网络接口总览

根据 `Server.swift`，可确认的网络端点如下：

| URL 路径 | 方法 | 用途 | 访问地址 | 鉴权 | 备注 |
| --- | ---: | --- | --- | --- | --- |
| `/health` | GET | 健康检查、启动就绪 | `http://127.0.0.1:<port>` | 未显式校验 | App 用响应体中是否含 `ok` 判断就绪。 |
| `/slots/0?action=save\|restore` | POST | 应用内部 KV slot 预热 | `http://127.0.0.1:<port>` | 若启用 API key，则携带 Authorization | 保存或恢复固定会话前缀。 |
| `/v1/chat/completions` | 通常为 POST | OpenAI 兼容聊天补全 | `http://127.0.0.1:<port>` | 取决于外部后端与 app 设置 | 由 `llama-server` 提供实际 JSON。 |
| `/v1/models` | 通常为 GET | OpenAI 兼容模型列表 | `http://127.0.0.1:<port>` | 取决于外部后端 | 通常返回已加载模型的标识名。 |
| `/v1/embeddings` | 通常为 POST | OpenAI 兼容嵌入 | `http://127.0.0.1:<port>` | 取决于外部后端与配置 | 需要模型以 embeddings 方式提供。 |
| `/` 和其他子路径 | 可能 GET | Web UI、模型路由等 | `http://127.0.0.1:<port>` | 由外部后端决定 | 如内置控制台、路由配置等。 |

其中 `/health` 和 `/slots/0` 在 Swift 中有直接访问实现；其他 `/v1/*` 路径由外部推理后端暴露，App 只是把其视作 OpenAI 兼容接口使用。

**本节来源**
- [Server.swift:2162-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2207)
- [Server.swift:2267-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2267-L2394)
- [Server.swift:2395-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2395-L2592)

## /v1/chat/completions 接口规范

### 请求

| 类别 | 要求 |
| --- | --- |
| 目标 | OpenAI 兼容聊天补全。 |
| 方法 | 通常为 POST。 |
| 基本 URL | `http://127.0.0.1:<webui_port>/v1/chat/completions` |
| Content-Type | `application/json`。 |
| Authorization | 仅在启用 API key 时发送 `Authorization: Bearer <key>`。 |
| model | 模型名称或别名；router 模式下可使用路由别名。 |
| messages | OpenAI 风格消息数组；System prompt 使用 `role == system`。 |
| stream | `true` 时启用流式 SSE。 |
| max_tokens | 请求级生成上限，可被默认值覆盖。 |
| temperature、top_p 等 | 由下游后端接受。 |
| tools | 工具调用时使用 OpenAI 工具格式。 |
| spec decode / draft model | 由 `llama-server` 的参数解析；Swift 侧只负责决定是否传相关引擎参数或路由。 |

对于 OpenAI SDK、Python requests、curl 的调用，应遵守 OpenAI / llama.cpp 的聊天补全约定；Swift 源码没有实现自己的 chat completion parser，所以 JSON schema 应以 `llama-server` 和 OpenAI API 为准。

### 非流式响应

OpenAI 兼容的非流式响应一般包含：

| 字段 | 含义 |
| --- | --- |
| id | 请求 ID。 |
| object | `chat.completion` 或等价值。 |
| created | 时间戳。 |
| model | 实际使用的模型名。 |
| choices[0].finish_reason | `stop`、`length`、工具中断或其他后端值。 |
| choices[0].message.content | 最终文本或系统提示生成的完整结果。 |
| usage | prompt tokens、completion tokens、total tokens。 |
| reasoning_content 或 content 中包含 `<think>` | 如果启用了内联推理字段。 |

当用户开启 `reasoningInline` 时，外部客户端会收到推理内容直接出现在 `content` 中，而不是独立的 `reasoning_content` 字段。

### 流式响应

流式 SSE 逐 token 推送增量片段：

| SSE 字段 | 含义 |
| --- | --- |
| event | 通常是 `message` 或后端约定的事件名。 |
| data | JSON 块，表示一个增量。 |
| choices[0].delta | 当前增量内容。首次事件可能是系统消息，后续是 assistant delta。 |
| choices[0].delta.role | assistant 标记。 |
| choices[0].finish_reason | 最后一个数据块中出现，常用值为 `stop` 或 `length`。 |
| usage | 可能出现在某个数据块中统计本次请求用量。 |
| done 或 finish_reason 结束 | 出现 `finish_reason` 后，客户端应认为流结束。 |

客户端处理断连的建议：

1. 缓冲收到的 delta content。
2. 遇到超时或连接断开，先重连并重新发最后一次请求。
3. 若后端支持，按 conversation id 或 session id 续传。
4. 忽略重复的初始空 message。
5. 将 `finish_reason != nil` 作为可靠结束信号。
6. 对长上下文做增量拼接，避免每次重建整个 history。
7. 如果后端在 `data` 之外额外传递完成信号，则以它为准。

上述行为是对 OpenAI 兼容 SSE 约定的说明；实际事件名称和字段顺序可能与 `llama.cpp` 的输出一致，但 Swift 代码本身不生成这个协议。

**本节来源**
- [Server.swift:33-69](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L33-L69)
- [Server.swift:2162-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2207)

## /v1/models、/health 及其他健康检查行为

### /health

- 方法：GET。
- URL：`http://127.0.0.1:<port>/health`。
- 目的：启动就绪探针。
- 成功判定：Swift 检查响应文本中是否包含 `ok`。
- 失败行为：若 10 分钟内无法读到 `ok`，ServerController 会进入 failed 状态并终止引擎。

健康检查循环最多轮询 300 次，间隔约 2 秒，最大耗时约 10 分钟，以适应大模型多卡分片加载。

```mermaid
flowchart TD
    Start["启动外部引擎"] --> HealthLoop["轮询 /health"]
    HealthLoop --> Check{"响应中包含 ok？"}
    Check -->|是| Ready["设置为 running"]
    Ready --> AutoRuntime["读取自动内存计划状态"]
    AutoRuntime --> SlotWarming["恢复外部分户 KV slot 0"]
    SlotWarming --> Discover["必要时发布 Bonjour 服务"]
    Check -->|否| Wait["等待 2 秒"]
    Wait --> LoopCount{"超过 ~300 次？"}
    LoopCount -->|否| HealthLoop
    LoopCount -->|是| Fail["标记失败并终止引擎"]
```

**图示来源**
- [Server.swift:2395-2461](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2395-L2461)

### /v1/models

Swift 侧没有自定义 JSON。它是 OpenAI 兼容查询，通常返回已加载模型或其别名。若使用 router 模式，模型名可能是一个可路由别名；若指定了 embedding 模式，则 `/v1/models` 可能只显示 embedding 能力模型。

### /

根路径用于 Web UI 和内嵌控制台。`ServerController.webChatURL` 会将语言、GPU 名称和后端类型作为查询参数拼到 http://127.0.0.1 的地址上，这样 Web UI 能够报告真实运行环境。

**本节来源**
- [Server.swift:2162-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2207)
- [Server.swift:2395-2461](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2395-L2461)

## /v1/embeddings 支持说明

`ServerSettings.embeddings` 标志明确表示该服务用于 embeddings：

- 注释说 llama-server 会限制进程只做嵌入任务。
- 它适合专用的 embedding 模型服务。
- 是否真正开放 `/v1/embeddings` 仍取决于 `llama-server` 如何响应；Swift 侧只是把这一标志传给引擎。

若嵌入端点未实现或未启用，常见表现是：

- HTTP 404。
- 返回不包含 embedding 能力的模型列表。
- 某些引擎会拒绝向 text-only 模型提交 embedding 请求。

客户端应在首次调用时检测 404 或模型能力，并在不可用时降级为本地 embedding 方案或提示用户加载 embedding 模型。

**本节来源**
- [Server.swift:49-52](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L49-L52)

## 流式响应 SSE 行为规范

ToshLLM 把 OpenAI 兼容流式响应交给外部后端，但应用层会对流式产生的性能指标做二次消费：

1. 外部引擎在日志中打印 “tokens per second” 和 “eval time”。
2. `consume(text)` 解析出 prompt eval 速度或 generate speed。
3. 生成速度更新到 `genSpeed`、`genHistory`，并递增 `requestCount`。
4. 如果检测到 `draft acceptance = ...`，还会更新 `dflashAcceptance`。

因此对于流式消费者来说：

| 阶段 | 客户端行为 |
| --- | --- |
| 第一个 data 块 | 接收 `delta`，不要假设已经得到完整 content。 |
| 中间数据块 | 追加 `delta.content`，同时刷新 UI。 |
| 最后 data 块 | `choices[0].finish_reason` 出现时停止接收新块。 |
| 连接断开 | 使用指数退避重连并重试最后一条消息；不要无限重试同一个断点。 |
| 长时间无增量 | 应实现心跳或活跃检测；llama.cpp 流通常频繁推送 token。 |
| 资源耗尽或 OOM | 不应立即重试，需要清空上下文或减少输入。 |

```mermaid
flowchart TD
    Send["POST /v1/chat/completions?stream=true"] --> FirstChunk["收到第一条 data"]
    FirstChunk --> Append["合并 delta.content"]
    Append --> Continue{"收到更多 data？"}
    Continue -->|是| Append
    Continue -->|否且 finish_reason=nil| Timeout["超时或断连：重试最后一次消息"]
    Continue -->|finish_reason≠nil| Done["流结束：渲染最终内容"]
```

**图示来源**
- [Server.swift:2475-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2475-L2592)

**本节来源**
- [Server.swift:2475-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2475-L2592)

## 认证、安全暴露与跨域配置

### 认证方式

- API key 开关来自 `SettingsKeys.apiKeyEnabled`。
- 内部对 `slots/0` 的调用会读取 `ServerSettings.activeAPIKey()` 并以 `Bearer` 头发送。
- Bonjour 记录的 `auth` 字段会反映 API key 是否启用：

  - `bearer`：表示使用了 bearer token 认证。
  - `none`：未启用 API key。

- 启动横幅会在日志中隐藏 `--api-key` 的实际值。

```mermaid
flowchart LR
    User["外部客户端"] --> Auth{"是否启用 API Key？"}
    Auth -->|是| Bearer["添加 Authorization: Bearer <key>"]
    Auth -->|否| Plain["无鉴权头"]
    Bearer --> Engine["llama-server 验证"]
    Plain --> Engine
    Engine --> Discovery["Bonjour auth 字段=bearer 或 none"]
```

**图示来源**
- [Server.swift:2267-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2267-L2394)
- [Server.swift:2540-2572](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2540-L2572)
- [Server.swift:2127-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2127-L2207)

### 安全建议

- 默认绑定 `127.0.0.1`，降低局域网暴露风险。
- `localNetworkDiscovery` 打开 Bonjour 时发现器，但仍需配合 API key。
- 不建议在未加鉴权和反向代理的情况下让 API 直接监听公网。
- 远程访问应通过防火墙、本地隧道、SSH tunnel 或带 HTTPS + JWT/OAuth 的反向代理。
- 不要在公共 Wi-Fi 或共享主机上暴露本地推理端口。
- 如果必须开放网络，最小化 CORS 白名单，并把模型目录限制为只读。
- 使用 API key 时应限制客户端信任域，防止被无关脚本滥用本地推理。

Swift 代码没有显式的跨域响应头生成逻辑，跨域配置应由反向代理或外部后端自身提供。

**本节来源**
- [Server.swift:2162-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2207)
- [Server.swift:2267-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2267-L2394)
- [Server.swift:2540-2572](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2540-L2572)

## 关键参数对 API 行为的影响

| 参数 | Swift 中的行为 | 对 API 的影响 |
| --- | --- | --- |
| `webui_port` / `settings.port` | 影响 `currentPort`、`freePort()`、`serverURL`、`webChatURL`、Discovery。 | 改变客户端访问的端口。 |
| `listen_host` / `bind_address` | 本仓库中未在 `ServerController` 看到显式 bind 参数变量；默认构造为 `127.0.0.1`。 | 默认只监听本机回环；跨进程引擎的具体监听主机通常由其 CLI 决定。 |
| `keep_alive` | Swift 侧未在此文件中发现对应字段。 | 若下游 `llama-server` 支持，可能影响连接复用、idle timeout、并发 slot。 |
| `cache_prompt` | Swift 侧未在本文件中找到同名字段；有 `cacheRAM`、`persistCache`、`externalSlotFile(port).path`。 | 若下游引擎支持 prompt cache，会影响冷启动和连续对话预热。 |
| `embeddings` | 声明为 `llama-server restricts the process to embedding use`。 | 可能只提供 embedding 端点。 |
| `apiKeyEnabled` | 影响 Bonjour 记录和内部请求 Authorization。 | 决定是否要求 Bearer token。 |
| `localNetworkDiscovery` | 控制 NetService 发布 `_http._tcp.`。 | 允许局域网设备通过 mDNS 发现服务。 |
| `parallelSlots` | 并发槽数量。 | 影响本地多路请求并发度与 VRAM 占用。 |
| `ctx` | 上下文大小。 | 上下文超限会触发 OOM 或 buffer 拒绝。 |
| `defaultMaxTokens` | 外部请求无 max_tokens 时使用。 | 影响默认生成长度。 |
| `reasoningInline` | 把推理内容放进 `content`。 | 外部客户端不会只看 `reasoning_content`。 |
| `routerMode` | 切换模型路由器模式。 | `/v1/models` 和 chat model 字段可能变为别名或动态加载。 |
| `persistCache` | 持久化 conversation KV slot。 | 外部客户端首次请求更慢，但有预热的 slot 时会显著减少冷启动延迟。 |
| `specMTP / MTP / draft-dflash` | 存在 `specMTP`、`draft-dflash`、`draft acceptance` 解析逻辑。 | 影响 spec decoding、MTP、DFlash 等加速路径及诊断。 |

特别需要注意：`listen_host`、`bind_address`、`keep_alive`、`cache_prompt` 没有在提供的 `Server.swift` 源码片段里作为 `ServerSettings` 字段直接可见。它们如果是 `llama-server` CLI 参数的一部分，应该出现在 `settings.arguments` 中；Swift 源码没有直接解析这些字段的字符串语义。因此文档中对其影响只能保持保守：若引擎确实启用这些参数，则行为遵循外部后端；否则 Swift 代码不会单独改变 API 语义。

**本节来源**
- [Server.swift:33-169](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L33-L169)
- [Server.swift:2162-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2207)
- [Server.swift:2475-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2475-L2592)

## 端口分配与 UI 显示规则

### 默认端口与冲突避免

`ServerManager.freePort()` 的分配算法是：

1. 收集已有服务器的端口。
2. 如果当前服务器没 profile，使用默认端口 8080。
3. 从 8080 开始向上查找未被占用的端口。

每次 `addServer` 都会重置 `p.port = freePort()`，并为实例绑定模型选择。

### ServerController 的运行端口

- `currentPort` 初始化默认为 8080。
- `runningPort` 只有在 `state == .running` 时才返回 `currentPort`。
- 健康检查、Web UI URL、Discovery、slot 操作都以 `currentPort` 为准。

### ServerOverviewView 显示

- 显示主服务器还是 profile 服务器的端口：`server.profile == nil ? port : settings.port`。
- 显示上下文长度：`context / 1024` 的 k 值。
- 显示本地网络可见性：`discovery` 决定显示“局域网”或“仅本机”。

### SidebarServerRow 显示

- 主要显示当前选中的服务器名称或模型标题。
- 不显示端口号；它负责点击选中服务器，并提供 Web UI 按钮。

```mermaid
classDiagram
    class ServerManager {
        +servers: [ServerController]
        +activeID: UUID
        +freePort() int
        +addServer(name, from) ServerController
        +removeServer(id) void
    }

    class ServerController {
        +id: UUID
        +name: string
        +profile: Profile
        +effectiveSettings() ServerSettings
        +state: State
        +runningPort: Int
        +serverURL: URL
        +webChatURL: URL
    }

    class ServerOverviewView {
        +connection(settings)
    }

    class SidebarServerRow {
        +body
    }

    ServerManager --> ServerController : "创建和管理"
    ServerOverviewView --> ServerController : "观察运行状态"
    SidebarServerRow --> ServerController : "选择并展示"
```

**图示来源**
- [Server.swift:1570-1666](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1570-L1666)
- [Server.swift:1710-1927](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1927)
- [ServerOverviewView.swift:15-158](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L15-L158)
- [SidebarServerRow.swift:10-52](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L10-L52)

**本节来源**
- [Server.swift:1588-1666](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1588-L1666)
- [Server.swift:1710-1755](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1755)
- [Server.swift:2162-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2207)
- [ServerOverviewView.swift:15-158](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L15-L158)
- [SidebarServerRow.swift:10-52](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L10-L52)

## 典型调用示例

以下示例描述请求结构，不复制仓库源码。请将 `<webui_port>` 替换为 `ServerOverviewView` 显示的端口号。

### curl：非流式聊天

- 方法：POST
- URL：`http://127.0.0.1:<webui_port>/v1/chat/completions`
- 内容类型：`application/json`
- 可选头：`Authorization: Bearer <api_key>`
- Body：包含 `model`、`messages`、`max_tokens`、`temperature` 等。
- Stream：省略或设为 false。

适用于测试基本问答、System prompt、单轮回复和非流式渲染。

### curl：流式聊天

- 方法：POST
- URL：同上
- 内容类型：`application/json`
- Body：相同字段，加上 `"stream": true`
- 可选头：同非流式

建议使用 `curl --no-buffer` 避免系统缓冲延迟，或使用支持 SSE 的终端客户端。

### Python requests：非流式聊天

- 使用 `requests.post` 调用 `/v1/chat/completions`。
- headers 设置 `Content-Type` 与 `Authorization`。
- 从 `response.json()["choices"][0]["message"]["content"]` 获取文本。
- 若出现 401，检查 API key。
- 若出现 5xx 或 socket error，使用重试。

### Python requests：流式 SSE

- `stream=True`。
- 逐行解析 `data:` 行，跳过空行和 `[DONE]`。
- 聚合 `choices[0].delta.content`。
- 以 `finish_reason` 结束。

### Swift URLSession 或 OpenAI SDK

- Swift 原生 SDK 可以直接包装本地 base URL 指向 `http://127.0.0.1:<port>`。
- URLSession 直调时需要自行拼装 JSON 和 SSE decoder。
- Swift 客户端应避免阻塞主线程，使用异步任务和背压。
- 若 OpenAI SDK 不支持自定义 baseURL，需要注入 HTTP client。

### System Prompt 和多轮对话

- 在 `messages` 最前面插入 `role == system`。
- 之后交替 `user` 和 `assistant`。
- 历史过长时应结合 `ctx` 和压缩策略。
- 若启用 `reasoningInline`，助手回答可能包含思维过程。

### 工具调用

- 提供 `tools` 字段，使用 OpenAI 函数或工具 schema。
- 助手返回 tool call request。
- 客户端执行工具后追加 tool result 继续对话。
- 工具能力由引擎与 model 决定；ToshLLM 本身还暴露 MCP、Agent Tools 等更高阶集成，但它们不属于 OpenAI 兼容 `/v1/chat/completions` 的最小契约。

### Spec decode / draft model

- Swift 代码中存在 `specMTP`、`draft-dflash`、`draft acceptance` 等行为线索。
- Spec decoding 通常涉及候选模型或草稿 token。
- Swift 侧会监测类似 `draft acceptance =` 的诊断信息并更新 `dflashAcceptance`。
- 具体传输字段取决于 `llama-server`；如果外部 OpenAI SDK 不支持特定参数，应直接通过底层 HTTP 或引擎支持的字段传递。

**本节来源**
- [Server.swift:33-69](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L33-L69)
- [Server.swift:2475-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2475-L2592)

## 错误场景与重试策略

### 模型未加载或损坏

| 现象 | 源码线索 | 建议 |
| --- | --- | --- |
| 架构不支持 | 诊断包含 “unknown model architecture”。 | 使用模型正确变体。 |
| 模型损坏或不完整 | 诊断包含 “invalid magic”“failed to load model”“error loading model”。 | 重新下载 GGUF。 |
| tokenizer 或 quantization 不匹配 | 诊断包含 “invalid ggml type”。 | 使用标准量化或兼容构建。 |
| MTP 缺失 | 诊断提及 “doesn't contain mtp layers”。 | 下载支持 MTP 的版本。 |

**错误重试建议**：不要无限重试同一坏模型；修复或更换模型后再试。

### 上下文超限或 VRAM OOM

| 现象 | 源码线索 | 建议 |
| --- | --- | --- |
| GPU 拒绝大块分配 | 诊断提到 “failed to allocate buffer, size=”、“ggml_gallocr_reserve”。 | 减少上下文或图片 token 数。 |
| OOM | 诊断包含 “out of memory”“insufficient memory”“kiogpucommandbuffercallbackerroroutofmemory”。 | 提高 MoE CPU offload，降低 ctx。 |
| 预分配 tensor 格式不支持 | 诊断提到 BF16 或不支持的 ops。 | 改用 F16 或量化权重。 |
| 图像 vision encoder 过大 | `imageMaxTokens` 可限制单图 token 上限。 | 降低图片分辨率或多图 token 量。 |

### 模型不存在或 Router 未加载

- 若 router 模式下未下载模型，启动会失败并提示找不到模型。
- chat 请求中指定尚未载入的 alias 时，应由下游后端路由或返回模型未找到错误。
- 客户端应先通过 `/v1/models` 取得有效模型名。

### 端口冲突

- 启动时若地址已被占用，诊断会返回中文/英文混合提示“address already in use/couldn't bind”。
- 解决：修改端口或删除旧进程。

### 429 限流

Swift 源码中没有 429 状态码生成逻辑。若出现 429，应视为下游后端限流：

- 短期重试。
- 指数退避。
- 限流 header（如 `Retry-After`）存在时优先遵从其值。
- 避免立即风暴重试。

### 通用重试矩阵

| 错误类型 | 是否可重试 | 建议策略 |
| --- | --- | --- |
| 网络中断 | 是 | 指数退避、限重试次数。 |
| 超时 | 是 | 短重试，但不重放已完成增量。 |
| 429 | 是 | 使用后端推荐的重试间隔。 |
| 401/认证失败 | 否 | 检查 API key。 |
| 404 端点不存在 | 否 | 检查 URL 和后端是否启用 embedding。 |
| 5xx | 条件可重试 | 对幂等请求重试，对长流只重试未确认增量。 |
| OOM | 通常否 | 缩小上下文或释放模型。 |
| 模型损坏 | 否 | 修复模型。 |
| GPU 驱动崩溃后自动重启 | 是 | 重新发送上一条消息。 |

```mermaid
flowchart TD
    Call["发送请求"] --> Response{"HTTP 状态？"}
    Response -->|"200"| Ok["正常响应"]
    Response -->|"200 但流中断"| Partial["按增量重试"]
    Response -->|"401"| NoRetry401["停止重试：认证失败"]
    Response -->|"404"| NoRetry404["停止重试：端点无效"]
    Response -->|"429"| Retry429["按 Retry-After 重试"]
    Response -->|"5xx"| MaybeRetry["幂等重试一次或几次"]
    Response -->|"OOM/模型错误"| FixModel["缩小上下文或更换模型"]
```

**图示来源**
- [Server.swift:2282-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2282-L2394)
- [Server.swift:2475-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2475-L2592)

**本节来源**
- [Server.swift:2282-2394](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2282-L2394)
- [Server.swift:2395-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2395-L2592)

## 调试技巧与可观测性

### 查看本地日志

- `ServerController.logBuffer` 保留最近日志，上限约 120,000 字符，保留后段 80,000 字符。
- 每场会话写入单独文件，位于 `ServerController.logsDirectory`。
- 日志顶部会输出版本、引擎、模型、GPU、环境变量和命令行参数（API key 已脱敏）。
- 启动阶段会经过 planning → loadingWeights → lockingMemory → fillingCache 等阶段，便于诊断加载卡顿。

### 观察流式增量

- 使用 `curl --no-buffer` 减少操作系统缓冲造成的延迟。
- 观察 SSE `event: message`、`data: {"choices":[...],"delta":{}}`。
- 关注最后一块的 `finish_reason`。
- 若 UI 刷新缓慢，可能是 UI 层而非后端慢；应对比 `ServerTelemetryView` 中的生成速率。

### 使用 /v1/models 验证模型列表

- 在 chat 请求前查询 `/v1/models`。
- 如果返回为空，检查是否启动了正确的模型或 router。
- 如果返回模型与实际 chat 不一致，检查 alias、router mode 或模型选择。

### 通过 Server Telemetry View 对比指标

- 监控 GPU activity %。
- 监控 VRAM used/total。
- 观察 `genSpeed` 曲线，判断是首 token 慢还是整体解码慢。
- 如果使用 DFlash/spec decode，观察 `dflashAcceptance`，它会被日志中的 `draft acceptance =` 值更新。

```mermaid
graph LR
    Logs["服务日志"] --> Diagnosis["错误诊断文本"]
    Logs --> Metrics["tokens per second 指标"]
    Metrics --> UI["ServerOverviewView 指标"]
    Metrics --> Telemetry["ServerTelemetryView VRAM/GPU"]
    ModelList["/v1/models"] --> Validation["验证模型别名与能力"]
    SSE["SSE 流"] --> StreamingDebug["调试增量与 finish_reason"]
```

**图示来源**
- [Server.swift:2127-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2127-L2592)
- [ServerTelemetryView.swift:5-34](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerTelemetryView.swift#L5-L34)

**本节来源**
- [Server.swift:1756-1927](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1756-L1927)
- [Server.swift:2127-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2127-L2592)
- [ServerTelemetryView.swift:5-34](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerTelemetryView.swift#L5-L34)

## 生产部署建议

1. **默认只监听本机**：Swift 侧以 `http://127.0.0.1:<port>/` 构造地址，避免意外公网暴露。
2. **强制启用 API key**：生产环境应在上游代理层也增加身份验证。
3. **不使用局域网广播**：除非确有需要，关闭 `localNetworkDiscovery`。
4. **使用反向代理**：如需远程访问，使用 Nginx/Caddy/tunnel 进行 TLS 终结、IP 白名单和限流。
5. **资源隔离**：给本地推理服务限制 CPU/RAM/VRAM，避免影响宿主机器。
6. **自动重启保护**：注意 Swift 对“十分钟内重复 GPU 失败不自动重启”的限制，防止反复闪退。
7. **监控 VRAM**：当 `usedMB / totalMB` 接近 1 时，应立即扩容或缩减模型上下文。
8. **流量控制**：结合 `parallelSlots`、`ctx`、`max_tokens` 控制峰值负载。
9. **模型版本锁定**：对外部模型使用固定文件名或别名，避免部署中途模型漂移。
10. **日志保留**：定期清理 server log 目录，避免磁盘写满导致服务异常。

**本节来源**
- [Server.swift:2162-2207](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2207)
- [Server.swift:2267-2592](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2267-L2592)

## 依赖关系图

```mermaid
graph TD
    Settings["ServerSettings"] --> Controller["ServerController"]
    Manager["ServerManager"] --> Controller
    Overview["ServerOverviewView"] --> Controller
    Sidebar["SidebarServerRow"] --> Overview
    Telemetry["ServerTelemetryView"] --> VRAM["VRAMMonitor"]
    Controller --> Health["/health"]
    Controller --> Slot["/slots/0?action=save|restore"]
    Controller --> Bonjour["_http._tcp.mDNS"]
    Controller --> Process["llama-server"]
    Process --> V1Chat["/v1/chat/completions"]
    Process --> V1Models["/v1/models"]
    Process --> V1Embed["/v1/embeddings(可能)"]
```

**图示来源**
- [Server.swift:33-169](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L33-L169)
- [Server.swift:1570-1666](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1570-L1666)
- [Server.swift:2162-2572](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2162-L2572)
- [ServerOverviewView.swift:15-158](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L15-L158)
- [SidebarServerRow.swift:10-52](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L10-L52)
- [ServerTelemetryView.swift:5-34](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerTelemetryView.swift#L5-L34)