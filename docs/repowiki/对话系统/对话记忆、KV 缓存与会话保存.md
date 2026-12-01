# 对话记忆、KV 缓存与会话保存

**本文引用的文件**

**本文引用的文件**   
- [toshllm/Sources/App/AppObjects.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift)
- [toshllm/Sources/App/ToshLLMApp.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift)
- [toshllm/Sources/Chat/ChatMemoryService.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift)
- [toshllm/Sources/Servers/Server.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift)
- [toshllm/Sources/Chat/ChatSettingsView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift)
- [toshllm/Sources/App/Docs.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift)
- [toshllm/Sources/App/Support.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/Support.swift)


## 目录

1. [简介](#简介)
2. [项目结构总览](#项目结构总览)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与冷启动特性](#性能与冷启动特性)
8. [常见问题与故障排查](#常见问题与故障排查)
9. [最佳实践与建议](#最佳实践与建议)
10. [结论](#结论)

## 简介

本文说明 ToshLLM 中与“对话记忆”“键值缓存（KV Cache）”“会话归档迁移”相关的设计边界：

| 概念 | 含义 | 主要归属 |
|---|---|---|
| **应用内对话记忆** | 用户在本机界面中看到的消息、系统提示词、摘要块、附件和工具调用结果。它是持久化的聊天历史记录。 | 聊天服务、引擎客户端、聊天视图层 |
| **服务端 KV Cache** | 模型推理时保存在 GPU、主机内存或混合路径上的注意力状态。它不是文本，而是加速后续 token 生成所需的状态。 | 推理引擎、Auto Memory Plan、Server |
| **外部客户端通过 API 看到的对话历史** | OpenAI 兼容接口暴露的 `messages`、历史上下文和工具调用结果。它通常由上层 JSONL 文件或引擎客户端构建，不等于 KV Cache。 | OpenAI 兼容接口实现（本仓库未在当前文件中包含具体实现） |

三者不能混为一谈：

1. 关闭 ToshLLM 后重新打开，如果存在可恢复的历史消息或可热加载的 KV 状态，应用可以快速恢复体验；
2. 另一个 OpenAI 兼容客户端连接本机端口时，共享的是“同一运行中的推理进程及其 KV Cache”，而不是独立读取 KV Cache 二进制文件；
3. 外部索引可以通过 `MemoryArchiveHook` 收到被“归档压缩”的消息片段，从而在模型外部建立语义检索，但该钩子不负责直接维护 KV Cache。

**章节来源**
- [toshllm/Sources/App/Docs.swift:110-129](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L110-L129)
- [toshllm/Sources/App/Docs.swift:204-214](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L204-L214)
- [toshllm/Sources/App/Docs.swift:377-396](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L377-L396)
- [toshllm/Sources/App/Docs.swift:473-515](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L473-L515)

## 项目结构总览

与本次文档目标相关的代码分布在以下模块中：

```mermaid
graph TB
    App["应用生命周期<br/>ToshLLMApp"] --> AppObjects["全局对象容器<br/>AppObjects"]
    App --> Server["推理服务器<br/>Server"]
    ChatMemory["对话工具与归档逻辑<br/>ChatMemoryService"]
    ArchiveHook["归档事件投递<br/>MemoryArchiveHook"]
    AutoPlan["自动内存计划<br/>AutoMemoryPlan"]
    ChatUI["聊天设置界面<br/>ChatSettingsView"]

    AppObjects --> Server
    ChatMemory --> ArchiveHook
    Server --> AutoPlan
    ChatUI --> AutoPlan
    ChatUI --> ChatMemory
```

**图表来源**
- [toshllm/Sources/App/ToshLLMApp.swift:29-34](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L29-L34)
- [toshllm/Sources/App/AppObjects.swift:12-29](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L12-L29)
- [toshllm/Sources/Servers/Server.swift:153-163](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L153-L163)
- [toshllm/Sources/Servers/Server.swift:831](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L831)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:125-156](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L125-L156)
- [toshllm/Sources/Chat/ChatMemoryService.swift:1-31](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L1-L31)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:1-23](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L1-L23)
- [toshllm/Sources/Chat/ChatSettingsView.swift:10-25](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift#L10-L25)

**章节来源**
- [toshllm/Sources/App/AppObjects.swift:12-29](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L12-L29)
- [toshllm/Sources/App/ToshLLMApp.swift:29-34](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L29-L34)
- [toshllm/Sources/Chat/ChatMemoryService.swift:1-31](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L1-L31)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:1-23](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L1-L23)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:10-156](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L10-L156)
- [toshllm/Sources/Chat/ChatSettingsView.swift:10-25](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift#L10-L25)

## 核心组件

### 应用全局对象：AppObjects

`AppObjects` 是应用级单例，持有对 `ServerManager.shared`、当前活跃 `Server`、模型库、VRAM 监控、本地化、评测控制器、搜索、配置档案、更新检查等对象的引用。它不直接保存每个会话的 KV Cache，但作为全局入口让多个窗口共享同一个服务器和运行时状态。

关键点：

- 通过 `static let shared = AppObjects()` 提供进程内全局访问。
- `@MainActor` 表明其主要所有权在主线程上管理。
- `server` 指向 `ServerManager.shared.active`，也就是当前活跃的推理实例。
- UI 通过环境对象传入各窗口，从而实现多窗口共享服务器和状态。

**章节来源**
- [toshllm/Sources/App/AppObjects.swift:12-29](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L12-L29)

### 对话记忆工具：ChatMemoryService

`ChatMemoryService` 定义的是“对话记忆工具集合”，而不是 KV Cache 文件系统本身。它对外暴露三个工具名和一个统一的启用开关：

| 工具 | 名称 | 作用 |
|---|---|---|
| 列出记忆 | `memory_list` | 返回当前对话中的轮次，包括已归档的范围 |
| 归档对话片段 | `memory_archive` | 把部分轮次从请求上下文中摘出，减少发送给模型的上下文 |
| 召回归档片段 | `memory_recall` | 根据查询语义检索已经归档的历史轮次 |

它提供的纯辅助方法定义了归档行为的基本语义：

- `archivedIndices` 计算必须跳过的消息索引；
- `clamped` 修正因消息数量缩小而越界的归档区间；
- `validate` 确保最后一个交互不会被归档；
- `archiveRefusal` 判断上下文是否太满；
- `preview` 为归档条目生成短预览；
- `matches` 基于本地化关键词匹配归档文本。

这里需要明确：**该组件并不负责读取磁盘中的 KV Cache 字节**。它的职责是让模型主动知道“哪些内容已从上下文移出”，并可在需要时召回真实文本，从而使模型仍能引用早期主题。

**章节来源**
- [toshllm/Sources/Chat/ChatMemoryService.swift:5-11](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L5-L11)
- [toshllm/Sources/Chat/ChatMemoryService.swift:17-31](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L17-L31)
- [toshllm/Sources/Chat/ChatMemoryService.swift:72-92](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L72-L92)
- [toshllm/Sources/Chat/ChatMemoryService.swift:97-133](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L97-L133)

### 归档事件投递：MemoryArchiveHook

`MemoryArchiveHook` 是一个 actor，用于将已经被 ChatMemoryService 摘出的对话片段发送到用户配置的 HTTP(S) 地址。它保证发送失败时不会丢失数据，并在重启后继续尝试。

数据结构要点：

| 字段 | 含义 |
|---|---|
| `event` | 固定为 `"memory_archive"` |
| `delivery_id` | UUID，跨重试稳定，允许外部去重 |
| `sent_at` | ISO 8601 时间戳 |
| `conversation.id/title` | 会话标识与标题 |
| `range.from/to/note` | 归档区间与原因说明 |
| `messages` | 每轮的 index、role、content |

关键行为：

- 队列目录位于应用支持目录下 `memory-archive-hook`；
- 每个待投递任务先原子写入磁盘 JSON，再尝试发送；
- 队列最多保留 500 条，超限时丢弃最旧任务；
- 使用指数退避重试；
- 2xx 成功删除文件，4xx 拒绝也删除文件，408/429 或网络错误则重试；
- 配置为空或缺少主机名时跳过投递；
- 可选 Bearer token 授权头。

这保证了“归档后的对话仍可与历史上下文关联”：即使模型不再把所有历史都放在每次请求里，外部索引仍可保留完整片段供未来召回。

**章节来源**
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:1-54](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L1-L54)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:59-92](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L59-L92)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:97-111](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L97-L111)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:113-140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L113-L140)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:142-164](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L142-L164)

### 自动内存计划：AutoMemoryPlan

`AutoMemoryPlan` 描述引擎选择内存模式的结果，包括：

- 动态 MoE、经典专家卸载、全 GPU、受限主机内存等模式；
- 上下文大小 `nCtx`；
- KV Cache 类型（F16、Q8、Turbo4 等）；
- 预估可用 VRAM、实际 RSS 或 VRAM 占用；
- 候选方案；
- 用户可见的模式标签和决策原因。

它通过 `preview` 以干跑方式调用引擎，不加载权重，仅在驱动缓存预热情况下快速获得计划。引擎运行的权威结果保存在 `<port>.json.runtime`。

**章节来源**
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:10-25](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L10-L25)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:27-70](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L27-L70)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:72-98](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L72-L98)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:125-174](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L125-L174)

### 服务器与 KV Cache 的计划位置

`Server` 会把自动计划信息注入到环境变量，例如把计划文件路径传给引擎；它还持有基准计划状态。KV Cache 的实际位置和字节数最终由引擎运行时的 plan 与 runtime 文件决定。

**章节来源**
- [toshllm/Sources/Servers/Server.swift:153-163](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L153-L163)
- [toshllm/Sources/Servers/Server.swift:831](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L831)

### 聊天设置界面与工具开关

`ChatSettingsView` 主要负责聊天设置页面的导航和展示，包括通用、采样、智能体、高级和 MCP 配置面板。它与 `ChatMemoryService` 的配合体现在：智能体面板介绍“工具、记忆和附件”，其中记忆对应归档与召回能力；但它不直接绑定 KV Cache 的字节存储位置。

**章节来源**
- [toshllm/Sources/Chat/ChatSettingsView.swift:7-21](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift#L7-L21)
- [toshllm/Sources/Chat/ChatSettingsView.swift:80-120](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift#L80-L120)
- [toshllm/Sources/Chat/ChatSettingsView.swift:122-198](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift#L122-L198)

## 架构总览

下图展示了“会话记忆 → 上下文规划 → 推理进程 → 外部客户端”的主要边界。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant ChatUI as "聊天设置与消息流"
    participant Server as "推理服务器"
    participant Engine as "推理引擎"
    participant KV as "KV Cache"
    participant Disk as "计划与归档文件"
    participant External as "外部 OpenAI 兼容客户端"

    User->>ChatUI: "修改对话上下文策略"
    ChatUI->>Server: "应用设置并准备下一次请求"
    Server->>Engine: "传递上下文、工具、参数"
    Engine->>KV: "预填充与增量更新"
    User->>External: "连接本机端点"
    External->>Engine: "复用同进程上下文"
    Note over KV,Server: "KV Cache 是推理进程内的注意力状态"

    User->>ChatUI: "归档历史消息"
    ChatUI->>Engine: "停止将归档轮次放入请求"
    ChatUI->>Disk: "归档消息片段写盘"
    Disk-->>External: "外部索引通过钩子获得历史"
```

**图表来源**
- [toshllm/Sources/Servers/Server.swift:153-163](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L153-L163)
- [toshllm/Sources/Servers/Server.swift:831](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L831)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:125-174](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L125-L174)
- [toshllm/Sources/Chat/ChatMemoryService.swift:72-133](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L72-L133)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:59-140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L59-L140)

**章节来源**
- [toshllm/Sources/Servers/Server.swift:153-163](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L153-L163)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:125-174](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L125-L174)
- [toshllm/Sources/Chat/ChatMemoryService.swift:72-133](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L72-L133)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:59-140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L59-L140)

## 详细组件分析

### ChatMemoryService：对话记忆工具的语义设计

#### 类与方法关系

```mermaid
classDiagram
    class ArchivedBlock {
        +id
        +from
        +to
        +note
        +date
        +covers(index) bool
    }

    class ChatMemoryService {
        +listName
        +archiveName
        +recallName
        +toolNames
        +isEnabled bool
        +previewCharacters int
        +maximumRecallCharacters int
        +tools
        +archivedIndices(blocks) Set~int~
        +clamped(blocks, count) [ArchivedBlock]
        +validate(from,to,messageCount,summarized) (Int, Int)?
        +archiveRefusal(used, limit) Int?
        +preview(text) String
        +matches(query,blocks,texts,limit) [Int]
    }

    ChatMemoryService --> ArchivedBlock : "操作归档区段"
```

**图表来源**
- [toshllm/Sources/Chat/ChatMemoryService.swift:5-11](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L5-L11)
- [toshllm/Sources/Chat/ChatMemoryService.swift:17-31](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L17-L31)
- [toshllm/Sources/Chat/ChatMemoryService.swift:72-133](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L72-L133)

#### 处理流程：何时归档

```mermaid
flowchart TD
    Start(["开始归档判断"]) --> CheckEnabled["检查记忆工具是否启用"]
    CheckEnabled --> ContextUsage["统计已用上下文"]
    ContextUsage --> HasLimit{"模型上下文上限已知？"}
    HasLimit -->|否| AllowArchiving["允许归档判断，但不按百分比限制"]
    HasLimit -->|是| CheckFill["检查填满比例"]
    CheckFill --> EnoughRoom{"剩余空间足以容纳下一轮？"}
    EnoughRoom -->|是| NoArchive["不归档"]
    EnoughRoom -->|否| ValidateRange["校验起始、结束索引与已总结范围"]
    ValidateRange --> Valid{"范围有效且不在最后一条？"}
    Valid -->|否| Reject["拒绝归档"]
    Valid -->|是| PerformArchive["执行归档并从上下文移除"]
    PerformArchive --> End(["完成"])
```

**图表来源**
- [toshllm/Sources/Chat/ChatMemoryService.swift:72-92](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L72-L92)
- [toshllm/Sources/Chat/ChatMemoryService.swift:97-110](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L97-L110)

#### 复杂度与一致性要点

- `archivedIndices` 会将所有归档区段的索引合并为集合，时间复杂度约为 `O(total blocks)`。
- `clamped` 会遍历并裁剪归档区段，防止超出当前消息总数；空结果返回 `nil`，避免留下无效占位。
- `validate` 排除“正在回答的最后一条轮次”，确保归档操作不会把用户刚收到的回复隔离掉。
- `matches` 使用分词过滤，并按归档索引倒序检索，命中数达到上限时提前终止。

**章节来源**
- [toshllm/Sources/Chat/ChatMemoryService.swift:72-133](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L72-L133)

### MemoryArchiveHook：归档数据的离线备份与恢复

#### 事件投递时序

```mermaid
sequenceDiagram
    participant Chat as "聊天记录与工具"
    participant Hook as "MemoryArchiveHook"
    participant QueueDir as "磁盘队列目录"
    participant Net as "URLSession"
    participant Remote as "外部存档服务"

    Chat->>Hook: "send(conversationID,title,from,to,note,messages)"
    Hook->>QueueDir: "写入 JSON 排队文件"
    Hook->>Hook: "trim() 保留最新 500 条"
    Hook->>QueueDir: "drain() 读取最早文件"
    Hook->>Net: "POST application/json"
    Net->>Remote: "HTTP 请求"
    alt "2xx"
        Remote-->>Net: "成功"
        Net-->>Hook: "delivered"
        Hook->>QueueDir: "删除文件"
    else "4xx 拒绝"
        Remote-->>Net: "拒绝"
        Net-->>Hook: "rejected"
        Hook->>QueueDir: "删除文件"
    else "408/429 或网络错误"
        Remote-->>Net: "重试或失败"
        Net-->>Hook: "retry"
        Hook->>Hook: "指数退避"
        Hook->>QueueDir: "保留并重试"
    end
```

**图表来源**
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:59-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L59-L77)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:83-111](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L83-L111)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:113-164](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L113-L164)

#### 重启后恢复流程

应用退出前无法保证全部网络请求已完成；因此钩子在应用启动时调用 `resume()`，重新扫描磁盘中的 JSON 队列，并按顺序重试。

```mermaid
sequenceDiagram
    participant System as "macOS 应用启动"
    participant App as "AppDelegate / ToshLLMApp"
    participant Hook as "MemoryArchiveHook"
    participant Disk as "memory-archive-hook 目录"

    System->>App: "applicationDidFinishLaunching"
    App->>Hook: "resume()"
    Hook->>Disk: "读取 pending .json 文件"
    loop "按文件名排序"
        Hook->>Hook: "decode 并 POST"
        alt "成功或被拒绝"
            Hook->>Disk: "删除队列文件"
        else "需重试"
            Hook->>Hook: "指数退避"
        end
    end
```

**图表来源**
- [toshllm/Sources/App/ToshLLMApp.swift:29-34](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L29-L34)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:83-92](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L83-L92)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:113-140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L113-L140)

**章节来源**
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:59-164](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L59-L164)
- [toshllm/Sources/App/ToshLLMApp.swift:29-34](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L29-L34)

### AutoMemoryPlan：模型规模、VRAM/RAM 与 KV Cache 的关系

#### 关键属性映射

| 属性或派生字段 | 用途 |
|---|---|
| `nCtx` | 计划上下文长度，直接影响 KV Cache 容量 |
| `kv` | KV 数据类型，如 F16、Q8、Turbo4 |
| `mode` | 是否启用 Dynamic MoE、专家卸载、全 GPU 等模式 |
| `dmoe.coverageState` | 解释受限主机内存模式下专家覆盖率是否良好 |
| `projectedFreeMib` | 计划后预估剩余 VRAM |
| `reservedArena` | 动态 MoE 专家缓存空间 |
| `isUnsupported` | 硬件或配置不可安全加载 |
| `autoPickedTurbo4` | Turbo4 是否被 Auto 自动选择 |

#### 模式判定逻辑

```mermaid
flowchart TD
    Start(["解析引擎计划"]) --> Mode{"读取 product.mode"}
    Mode -->|PLAN_FULL_GPU| FullGPU["全 GPU"]
    Mode -->|PLAN_FULL_HOST_DMOE| FullHost["全主机动态 MoE"]
    Mode -->|PLAN_BOUNDED_DMOE| BoundedCheck{"是否节省宿主 RAM 或覆盖良好？"}
    BoundedCheck -->|是| BoundedGood["有界主机动态 MoE，视为受控"]
    BoundedCheck -->|否| MemoryConstrained["主机内存不足"]
    Mode -->|PLAN_CLASSIC_NCMOE| Classic["经典专家卸载"]
    Mode -->|PLAN_UNSUPPORTED| CannotLoad["无法安全加载"]
    Other["其他模式字符串"] --> Fallback{"回退映射"}
    Fallback --> ClassicOrFull["根据 mode/full_gpu/legacy_offload 推断"]
```

**图表来源**
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:81-98](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L81-L98)

#### 对用户界面的影响

Auto Memory Plan 会通过 summary 和 reason 输出上下文大小、KV 类型、专家缓存、VRAM 余量等信息；这些会影响用户在设置中对上下文窗口的调整预期，以及是否接受 KV 量化以降低内存占用。

当引擎选择 Turbo4 时，系统会提示这是 Auto 选择的更省内存但可能有质量折损的策略；当 KV 类型为 Q8 时，会提示这种量化是为了给专家缓存留出空间。

**章节来源**
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:81-123](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L81-L123)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:228-314](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L228-L314)

### 全局缓存的生命周期与并发行为

#### AppObjects 的全局对象生命周期

`AppObjects` 的实例在整个应用中只创建一次。多个 SwiftUI 窗口通过 `environmentObject` 共享其中的 `server`、`models`、`vram`、`loc` 等对象。这意味着：

- 多个对话窗口通常共享同一个 `Server` 主进程；
- VRAM 监控和应用级状态在窗口之间可见；
- 如果进程结束，进程内 KV Cache 也会随引擎进程释放。

#### 启动行为

`AppDelegate.applicationDidFinishLaunching` 在应用启动时：

1. 恢复 `MemoryArchiveHook` 的积压发送任务；
2. 忽略系统 SIGTERM，自己接管优雅关闭；
3. 立即启动默认服务的引擎；
4. 同步图像 Web UI 偏好。

```mermaid
flowchart TD
    Launch["应用启动"] --> ResumeHook["恢复归档钩子"]
    Launch --> InstallSigterm["安装 SIGTERM 处理"]
    Launch --> StartServer["启动活跃服务器"]
    Launch --> SyncWebUI["同步图像 Web UI 偏好"]
    Graceful["SIGTERM"] --> StopAll["停止所有服务、音频、图像服务"]
    Graceful --> Terminate["终止应用"]
```

**图表来源**
- [toshllm/Sources/App/ToshLLMApp.swift:15-34](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L15-L34)
- [toshllm/Sources/App/ToshLLMApp.swift:36-76](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L36-L76)

**章节来源**
- [toshllm/Sources/App/AppObjects.swift:12-29](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L12-L29)
- [toshllm/Sources/App/ToshLLMApp.swift:15-34](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L15-L34)
- [toshllm/Sources/App/ToshLLMApp.swift:36-76](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L36-L76)

## 依赖关系分析

KV Cache 相关依赖链如下：

```mermaid
graph TB
    Chat["对话工具<br/>ChatMemoryService"] --> Hook["归档钩子<br/>MemoryArchiveHook"]
    Settings["聊天设置<br/>ChatSettingsView"] --> Tools["工具开关"]
    Auto["自动计划<br/>AutoMemoryPlan"] --> Runtime["引擎 plan/runtime"]
    Server["服务器<br/>Server"] --> Env["计划文件路径环境变量"]
    Server --> Runtime
    AppObj["AppObjects"] --> Server
    UI["多窗口 UI"] --> AppObj
```

**图表来源**
- [toshllm/Sources/Chat/ChatMemoryService.swift:17-31](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L17-L31)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:59-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L59-L77)
- [toshllm/Sources/Chat/ChatSettingsView.swift:10-25](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift#L10-L25)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:102-156](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L102-L156)
- [toshllm/Sources/Servers/Server.swift:831](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L831)
- [toshllm/Sources/App/AppObjects.swift:12-29](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L12-L29)

**章节来源**
- [toshllm/Sources/Chat/ChatMemoryService.swift:17-31](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatMemoryService.swift#L17-L31)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:102-156](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L102-L156)
- [toshllm/Sources/Servers/Server.swift:831](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L831)
- [toshllm/Sources/App/AppObjects.swift:12-29](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L12-L29)

## 性能与冷启动特性

### “热加载后无需重新预填充”的原因

根据文档注释：

- **上下文越大，KV Cache 内存越大**；
- 对某些 GPU，第一次响应需要较长预处理时间，因为 prompt 处理的吞吐有限；
- **后续请求可以复用 cache**，变为增量更新。

这说明 KV Cache 的主要价值在于避免重复编码历史 context。如果上一次运行中的 KV Cache 能够恢复，新请求可以直接进入增量阶段，而不必对相同的历史再次做完整 prefill。

不过需要注意：知识库中提到的“预热”“第一次响应需要几分钟”更多出现在“某些类别的 GPU 上”和客户端输入 token 特别大的场景；同时文档指出 vision/mmproj 模式下会禁用 `cache-reuse` 和持久化对话缓存，但“正常内存中的 prompt 缓存仍启用”。

**章节来源**
- [toshllm/Sources/App/Docs.swift:110-129](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L110-L129)
- [toshllm/Sources/App/Docs.swift:204-214](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L204-L214)
- [toshllm/Sources/App/Docs.swift:473-515](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L473-L515)

### KV Cache size 与冷启动时间

KV Cache size 主要由以下因素决定：

| 因素 | 影响 |
|---|---|
| 上下文长度 `nCtx` | 越大意味着越多 token 的注意力状态需要保存 |
| KV 数据类型 | F16 占用更高，Q8 更低，Turbo4 是 Auto 选择的内存优化策略 |
| 设备类型 | GPU、主机 RAM、混合分配会影响加载速度和换页风险 |
| 动态 MoE | 专家缓存 arena 占用与 KV Cache 共同占用内存资源 |
| 并发对话数 | 每个并发 slot 可能持有自身 KV State |

冷启动时间与 KV Cache size 通常呈正相关：更大的 KV 状态需要更长的初始编码或恢复时间。不过本仓库中尚未给出确切的线性公式；只能确认上下文增长与 KV 内存增长是直接相关关系，并且可通过 KV 量化、压缩和归档来降低上下文压力。

### 磁盘空间不足与钩子降级

`MemoryArchiveHook` 使用固定大小的磁盘队列：

- 超过 500 个待投递 JSON 时，最旧的会被删除；
- 如果外部服务拒绝，不会反复重试，防止同一消息堆积；
- 如果服务宕机，则使用指数退避，最长间隔可达约 300 秒；
- 如果配置中没有有效 URL，整个投递直接被跳过，不影响主对话循环。

这是一种安全降级：归档数据不会因外部服务不可用而无限增长，也不会阻塞对话本身。

**章节来源**
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:83-111](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L83-L111)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:142-164](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L142-L164)

## 常见问题与故障排查

### 1. 缓存文件过大导致启动慢

**现象**  
KV Cache 对应的上下文很大，首次处理很长，或者恢复大量历史上下文较慢。

**诊断方向**

- 查看自动计划的上下文大小和 KV 类型；
- 检查 Auto Memory Plan 的 VRAM headroom 是否为负或极小；
- 对于长对话，考虑启用摘要或归档减少送入模型的上下文长度；
- 若使用的是外部大输入客户端，限制其 `maxInputTokens`。

**缓解建议**

- 适度降低上下文窗口；
- 将 KV 类型调整为更省的 Q8 或接受 Turbo4；
- 利用 ChatMemoryService 的归档功能减少常驻上下文；
- 控制外部客户端发送的 prompt 体积。

**章节来源**
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:228-314](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L228-L314)
- [toshllm/Sources/App/Docs.swift:473-515](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L473-L515)

### 2. 磁盘权限失败

**现象**  
归档钩子无法写入 `memory-archive-hook` 目录，或计划 JSON 无法读写。

**可能原因**

- 应用支持目录无写入权限；
- 外部存档服务地址为空、缺少 scheme 或 host；
- Secret 为空字符串时被当作无密钥。

**建议操作**

- 确认应用对应用支持目录可写；
- 检查存档钩子的 URL 使用 http/https 且有 host；
- 如需认证，设置有效的 secret；
- 查看日志中关于 memory archive hook 的警告信息。

**章节来源**
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:45-54](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L45-L54)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:59-77](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L59-L77)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:113-140](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L113-L140)

### 3. KV Cache 与模型不匹配导致的幻觉

**现象**  
对话出现不稳定、遗忘上下文、重复、错误引用或幻觉增加。

**常见原因**

- KV 类型与 Flash Attention 或后端要求不匹配；
- 在 AMD GPU 上使用量化 KV values 可能带来速度退化；
- 上下文过长导致模型注意力窗口内重要信息被压缩；
- Vision/mmproj 场景下启用了不同缓存策略；
- 外部客户端输入 token 过大，使首轮请求长时间且上下文膨胀快。

**缓解建议**

- 优先让 Auto Memory Plan 决定合适的 kv 类型；
- 如果 Auto 选了 Turbo4，理解它是以速度/质量平衡换取内存；
- 对大输入客户端限制 input token；
- 必要时切换回 F16/Q8；
- 保持上下文策略、压缩策略和归档策略一致。

**章节来源**
- [toshllm/Sources/App/Docs.swift:293-295](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L293-L295)
- [toshllm/Sources/App/Docs.swift:562-566](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L562-L566)
- [toshllm/Sources/App/Docs.swift:473-515](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L473-L515)
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:228-314](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L228-L314)

### 4. 清理与迁移建议

**清理 KV Cache 相关文件**

- 计划文件位于应用支持目录下的 `plans/plan-<port>.json` 及 `.runtime`、`.actual` 变体；
- 归档钩子队列位于 `memory-archive-hook` 目录；
- 不要在应用运行时手工删改运行中的计划文件或引擎中间状态，否则可能导致计划与实际不一致。

**迁移建议**

- 升级模型或更改 KV 类型后，建议使用新的对话测试首响速度；
- 如果发现旧的长期对话占用过多上下文，优先通过 chat 的摘要、归档机制减少持续上下文；
- 若长期使用外部客户端，确保限制其输入长度，避免频繁重建大规模 KV 状态。

**章节来源**
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:102-123](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L102-L123)
- [toshllm/Sources/Chat/MemoryArchiveHook.swift:43-54](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/MemoryArchiveHook.swift#L43-L54)
- [toshllm/Sources/App/Docs.swift:562-566](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L562-L566)

## 最佳实践与建议

### 用户关闭 ToshLLM 后重新打开，相同会话如何快速恢复

1. 应用启动时恢复归档钩子的待送队列；
2. 如果引擎支持并配置了 KV Cache 的持久化或热加载，重新启动时可以尽量复用上次运行中的上下文状态；
3. 外部客户端连接到同一本机端口时，只要服务端进程仍在运行，就能共享已有 KV 状态；
4. 如果进程已退出，新请求可能仍需一次较重预填充；但若存在持久化对话历史，消息列表可恢复，仅 KV 状态取决于引擎支持的恢复能力。

```mermaid
flowchart TD
    Close["用户关闭 ToshLLM"] --> ProcessAlive{"进程是否仍存活？"}
    ProcessAlive -->|是| Reconnect["新客户端连接本机端口"]
    Reconnect --> ShareKV["共享进程内 KV Cache"]
    ProcessAlive -->|否| Restart["重新创建引擎进程"]
    Restart --> Prefill["可能需要重新预填充"]
    Prefill --> UseHistory["使用持久对话历史"]
```

**图表来源**
- [toshllm/Sources/App/ToshLLMApp.swift:29-34](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L29-L34)
- [toshllm/Sources/App/Docs.swift:473-515](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L473-L515)

### 另一个 OpenAI 兼容客户端连接本机端口时如何共享缓存

- 共享对象是同一个推理进程及其 KV Cache，而不是外部客户端自行读取二进制缓存文件。
- 外部客户端只是发送符合 OpenAI 协议结构的请求；服务端将其转为引擎请求；
- 如果两个客户端都连接到同一服务实例，它们共享该实例的调度状态、并发 slot、工具调用历史和 KV 缓存；
- 如果连接到不同端口或服务实例，则各自拥有独立的 KV Cache。

**章节来源**
- [toshllm/Sources/App/Docs.swift:473-515](https://github.com/Bemly/toshllm/blob/main/Sources/App/Docs.swift#L473-L515)

### AutoMemoryPlan 怎样影响 ChatSettingsView 的设置预期

虽然 `ChatSettingsView` 没有直接绑定 KV Cache 文件大小，但 Auto Memory Plan 输出的摘要中包含：

- 上下文窗口大小（例如 `32K`）；
- KV Cache 类型（F16、Q8、Turbo4）；
- VRAM 余量；
- Dynamic MoE 专家缓存大小；
- 是否是 Auto 选择的 Turbo4；
- 是否因内存不足回退。

这些信息应引导用户：

- 是否需要降低上下文窗口；
- 是否接受 KV 量化以减少内存；
- 是否在移动端或显存较小设备上避免超大上下文；
- 是否需要限制外部客户端的输入 token。

**章节来源**
- [toshllm/Sources/Servers/AutoMemoryPlan.swift:228-314](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L228-L314)
- [toshllm/Sources/Chat/ChatSettingsView.swift:122-198](https://github.com/Bemly/toshllm/blob/main/Sources/Chat/ChatSettingsView.swift#L122-L198)

## 结论

本项目的对话记忆体系由三层组成：

1. **应用内对话记忆**：由聊天工具和消息流维护，包括可归档的历史。
2. **服务端 KV Cache**：由引擎进程持有，主要用于加速注意力计算，不应与文本历史等价。
3. **外部客户端看到的对话历史**：通过 OpenAI 兼容接口暴露，可能与 KV Cache 无关，也不应假定它能直接从 KV Cache 文件读取。

`ChatMemoryService` 通过工具让模型主动放弃部分上下文；`MemoryArchiveHook` 让被放下的历史仍可被外部系统索引和回忆；`AutoMemoryPlan` 根据模型规模和可用资源选择合适的上下文与 KV 策略；`AppObjects` 和 `Server` 在多窗口和应用生命周期内维持全局缓存和服务状态。

合理使用这些组件的关键是区分“文本历史”和“推理缓存”：前者适合持久化和检索，后者适合性能和上下文连续性。二者都应受到上下文容量、磁盘空间和内存预算的共同约束。