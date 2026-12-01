# 多服务器调度与 Profile

**本文引用的文件**

**本文引用文件 **
- [AppObjects.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift)
- [ToshLLMApp.swift](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift)
- [Server.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift)
- [Profiles.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Profiles.swift)
- [AutoMemoryPlan.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift)
- [SidebarServerRow.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift)
- [ServerOverviewView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift)
- [Stats.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift)
- [DashboardTab.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardTab.swift)
- [DashboardMetricsView.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardMetricsView.swift)
- [BenchmarksTab.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Benchmarks/BenchmarksTab.swift)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源隔离](#性能与资源隔离)
8. [诊断清单](#诊断清单)
9. [结论](#结论)

## 引言
本文说明 ToshLLM 如何在单个 macOS 应用中运行多个独立推理实例，并聚焦以下目标：
- 解释 ServerOverviewView 如何列出已配置的 Server。
- 说明 SidebarServerRow 显示的名称、模型、端口和连接状态来源。
- 描述 Profile 如何保存 ServerSettings 副本、模板及可复用配置。
- 绘制用户通过侧边栏切换 Server、新建会话、停止实例、删除配置的完整数据流。
- 说明 UI 状态变更如何触发 ServerManager 或单例控制器执行启动/停止/删除操作。
- 分析多实例对 CPU、RAM、VRAM、文件系统模型缓存的资源共享方式，以及 AutoMemoryPlan 与 Server.swift 在 VRAM 不足时的降级策略。
- 解释 Stats.swift 提供的全局系统指标，以及它们如何在 Dashboard / BenchmarksTab 中聚合；同时说明 per-server 指标（例如 prompt_tokens、generated_tokens、prompt_time_ms、generation_time_ms）的归属。
- 给出 Web UI 端口冲突处理、端口占用检测、服务发现和 Router 模式下的路由逻辑。
- 提供常见故障的诊断步骤。

## 项目结构
与多服务器调度直接相关的主要代码分布在以下模块：
- App：应用生命周期、全局 AppObjects 单例、主窗口环境注入。
- Servers：ServerController、ServerManager、ServerSettings、ProfileStore、AutoMemoryPlan、Stats、SidebarServerRow、ServerOverviewView。
- Dashboard & Benchmarks：从全局环境中读取 ServerController 与系统指标进行展示。

```mermaid
graph TB
    UI["UI 层<br/>SidebarServerRow / ServerOverviewView"]
    Env["SwiftUI 环境<br/>AppObjects.shared"]
    SM["ServerManager<br/>管理多实例"]
    SC["ServerController<br/>单实例控制"]
    SS["ServerSettings<br/>参数集合"]
    PS["ProfileStore / Profile<br/>配置文件快照"]
    AMP["AutoMemoryPlan<br/>内存计划"]
    S["llama.cpp server 进程<br/>对外 HTTP API 端口"]
    OS["macOS<br/>Metal / IOKit / Model FS"]

    UI --> Env
    Env --> SM
    SM --> SC
    SC --> SS
    SC --> AMP
    SC --> S
    PS --> SS
    S --> OS
    OS -->|GPU/RAM/模型缓存| OS
```

图表来源
- [AppObjects.swift:10-30](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L10-L30)
- [Server.swift:1579-1657](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1579-L1657)
- [Server.swift:1710-1727](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1727)
- [Profiles.swift:12-26](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Profiles.swift#L12-L26)
- [AutoMemoryPlan.swift:8-33](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L8-L33)

章节来源
- [ToshLLMApp.swift:16-54](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L16-L54)
- [ToshLLMApp.swift:55-93](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L55-L93)
- [AppObjects.swift:10-30](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L10-L30)

## 核心组件
本节按“谁负责什么”的方式梳理关键类职责。

- AppObjects
  - 作为应用级单例持有 ServerManager、active ServerController、ModelStore、VRAMMonitor、ProfileStore 等。
  - UI 通过 SwiftUI environmentObject 取得这些对象，因此一个值更新可影响主窗口、控制窗口和菜单栏。

- ServerManager
  - 维护 servers 列表和 activeID。
  - 默认创建第一个 ServerController（代表“全局设置”）。
  - 加载用户新增的附加实例。
  - 提供 freePort、addServer、removeServer、setActive、stopAll 等入口。

- ServerController
  - 每个进程对应一个 Controller，持有 State、startupPhase、profile、name、当前进程 pid 等。
  - effectiveSettings 计算该实例最终启动参数。
  - start / stop / restart 控制子进程生命周期和端口健康检查。

- ServerSettings
  - 集中 modelPath、port、threads、ngl、ctx、routerMode、localNetworkDiscovery、parallelSlots、KV cache 等所有引擎参数。
  - isSplitting、splitDeviceCount、effectiveSplitMode 描述多 GPU 分裂。

- Profile 与 ProfileStore
  - Profile 是 ServerSettings 的可编码命名快照。
  - ProfileStore 保存 profiles、activeProfileName、baselineConfig，并提供 saveCurrent/add/apply/clear/setAsDefault/delete 等操作。

- AutoMemoryPlan
  - 表示引擎的动态 MoE / KV 类型 / ubatch / arena / VRAM 预估。
  - preview 使用 TOSH_AUTO_DRY_RUN 干跑计划；planURL/runtimeURL 按端口持久化结果。

- SidebarServerRow / ServerOverviewView
  - 侧边栏行：显示名称、模型、Web UI 图标按钮、条件性删除图标，并选择 focus。
  - 概览视图：显示活跃状态、模型身份、端口/context/发现开关、自动内存计划提示、开始/停止/Web UI/删除/配置操作。

- Stats.swift（VRAMMonitor）
  - 通过 Metal 枚举设备、IOKit 查询加速寄存器、mach host_statistics64 采样。
  - 提供每设备 VRAM usedMB/totalMB/activityPercent 与系统 RAM used/total，不是 per-server 统计，而是系统级统计。

章节来源
- [AppObjects.swift:10-30](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L10-L30)
- [Server.swift:1579-1657](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1579-L1657)
- [Server.swift:1710-1727](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1727)
- [Profiles.swift:12-26](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Profiles.swift#L12-L26)
- [Profiles.swift:43-199](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Profiles.swift#L43-L199)
- [AutoMemoryPlan.swift:8-33](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L8-L33)
- [AutoMemoryPlan.swift:101-172](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L101-L172)
- [SidebarServerRow.swift:10-49](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L10-L49)
- [ServerOverviewView.swift:10-153](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L10-L153)
- [Stats.swift:1-21](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L21)
- [Stats.swift:27-64](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L27-L64)

## 架构总览
多实例架构的核心不是“多个 Swift main”，而是一个 Apple 应用内，由 ServerManager 管理若干个 ServerController，每个 Controller 启动一个独立的 llama.cpp server 子进程，各自监听不同端口。应用主界面和 Chat 仍然指向 active ServerController，但 Dashboard 会遍历 manager.servers 以显示所有实例。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Sidebar as "SidebarServerRow"
    participant Manager as "ServerManager"
    participant Active as "active ServerController"
    participant Overview as "ServerOverviewView"
    participant Engine as "llama.cpp server 进程"
    participant OS as "macOS Metal/IOKit"

    User->>Sidebar: "点击某个实例行"
    Sidebar->>Manager: "focusServer(server.id)"
    Manager-->>Sidebar: "activeID 变为目标实例"
    Overview->>Active: "读取 effectiveSettings/state"
    Note over Overview,Active: "名称、模型、端口、context、发现开关均基于 instance.settings"
    User->>Overview: "点击 Start"
    Overview->>Active: "start(effectiveSettings())"
    Active->>Engine: "启动子进程并绑定端口"
    Engine-->>OS: "分配 GPU/VRAM/CPU/RAM"
```

图表来源
- [SidebarServerRow.swift:25-49](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L25-L49)
- [Server.swift:1617-1657](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1617-L1657)
- [ServerOverviewView.swift:50-123](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L50-L123)
- [Server.swift:1856-1885](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1885)

## 详细组件分析

### Server 列表与显示：ServerOverviewView 与 SidebarServerRow
- ServerOverviewView 用于已打开服务器的详细卡片：
  - 标题根据 server.state 区分“活跃服务器”“主要服务器”“普通服务器”。
  - identity 部分在 routerMode 下显示“Router de modelos”标签；否则显示 ServerModelPicker。
  - connection 显示 port、(ctx/1024)k context 和 localNetworkDiscovery 文本。
  - 自动计划摘要来自 server.autoPlan 与 server.autoRuntime。
  - 若当前运行且系统自由 VRAM 过低（freeMB < 256 或 memoryUsedMB > 0.95 × memoryTotalMB），提示其他应用抢占预留内存，并提供 Replan 按钮重新 stop → 等待稳定 → start。
  - 底部提供 Web UI、Delete、Configure、Start/Stop。

- SidebarServerRow 用于侧边栏列表：
  - 图标颜色取决于 server.state（green 表示 running）。
  - 文本优先使用 path 对应的模型标题；modelPath 为空时回退到 manager.displayName(for:server)。
  - 当 server.profile != nil 时显示可删除图标，调用 manager.removeServer(server.id)。
  - selectServer 调用 control.focusServer(server.id)，并通过 enableAnimation 包裹动画。

需要特别指出的是：本仓库中的 SidebarServerRow 目前并未直接渲染 GPU 利用率、VRAM 字节数或请求指标；这些通常出现在 Dashboard 卡片或 Server TelemetryView 中。

```mermaid
flowchart TD
    A["选中 SidebarServerRow"] --> B{"server.profile 是否为空"}
    B -->|"是"| C["显示管理器显示名"]
    B -->|"否"| D["显示模型文件名标题"]
    C --> E["显示 Web UI 按钮"]
    D --> E
    E --> F{"profile != nil ?"}
    F -->|"是"| G["显示删除按钮<br/>manager.removeServer(id)"]
    F -->|"否"| H["不显示删除按钮"]
    E --> I["点击选择：<br/>control.focusServer(server.id)"]
```

图表来源
- [SidebarServerRow.swift:18-49](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L18-L49)
- [ServerOverviewView.swift:30-113](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L30-L113)

章节来源
- [ServerOverviewView.swift:10-153](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L10-L153)
- [SidebarServerRow.swift:10-49](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/SidebarServerRow.swift#L10-L49)

### Profile：保存 ServerSettings 副本与模板
Profile 是可编码的 ServerSettings 命名快照；ProfileStore 负责其持久化和应用。
- add(profile)：为新 profile 生成 UUID，覆盖同名条目，写入 UserDefaults。
- apply(p)：首次离开 no-profile 状态时记录 baselineConfig，然后 write + 设置 activeProfileName。
- clearActive()：恢复 baselineConfig（如果存在），清除 activeProfileName。
- setAsDefault(_ p)：把 snapshot 变成新的默认全局配置，不清除 profile 选择语义，只是不设 active profile。
- delete(p)：删除后移除可能匹配的 activeProfileName。
- write(_ p)：将 profile 字段写入 SettingsKeys 键空间，其中 engine 字段特殊转换 bundled/turbo/custom 路径。
- ServerManager.addServer(from base?) 会从 base 或全局 default 构造新实例 profile，并分配 freePort，必要时 pinned model。

这种设计允许用户为不同用途保存不同配置，并在主设置与多实例之间复用。

章节来源
- [Profiles.swift:12-26](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Profiles.swift#L12-L26)
- [Profiles.swift:43-199](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Profiles.swift#L43-L199)
- [Server.swift:1629-1644](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1629-L1644)

### 用户操作流程与 AppObjects 交互
- 切换到 Server：
  - 侧边栏调用 ControlPanelState.focusServer(server.id)。
  - ServerManager.active 根据 activeID 返回目标 ServerController。
  - 主界面通过 @EnvironmentObject var server = AppObjects.shared.server 读取 active 实例。

- 新建会话：
  - 主窗口 id=chat 且只有一个 Window，注释说明这使 ⌘N 成为“新对话”而非“新窗口”。ChatNative 等消费 app 环境的 server 与 manager。

- 启动服务器：
  - ServerOverviewView.start 调用 server.start(effectiveSettings())。
  - ServerController.start 校验二进制与模型路径、routerMode 预扫描模型、构建命令行参数并启动子进程。

- 停止服务器：
  - Stop 关闭语音输入控制器、取消健康检查任务、停止 Bonjour 发现，终止子进程，延迟 SIGKILL fallback，清理 EngineLock。

- 删除配置：
  - SidebarServerRow 显示 profile != nil 的删除按钮，点击调用 manager.removeServer(id)，Manager 先 stop 再移除并重置 activeID。

```mermaid
sequenceDiagram
    participant View as "ServerOverviewView"
    participant Ctrl as "ServerController"
    participant Man as "ServerManager"
    participant Proc as "子进程"

    View->>Ctrl: "start(effectiveSettings())"
    Ctrl->>Ctrl: "校验 binary/model/router"
    Ctrl->>Proc: "spawn server process"
    Proc-->>Ctrl: "process identifier"
    View->>Ctrl: "stop()"
    Ctrl->>Ctrl: "shutdown Audio/Speech/Discovery"
    Ctrl->>Proc: "terminate(+fallback kill)"
    Note over Ctrl,Man: "removeServer: stop → remove → reset activeID"
```

图表来源
- [ServerOverviewView.swift:76-123](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L76-L123)
- [Server.swift:1856-1885](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1885)
- [Server.swift:2271-2301](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2271-L2301)
- [Server.swift:1647-1657](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1647-L1657)

章节来源
- [ToshLLMApp.swift:55-72](https://github.com/Bemly/toshllm/blob/main/Sources/App/ToshLLMApp.swift#L55-L72)
- [Server.swift:1856-1885](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1885)
- [Server.swift:2271-2301](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2271-L2301)
- [Server.swift:1629-1657](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1629-L1657)

## 依赖关系分析
- AppObjects.shared 提供 App 生命周期根对象；ServerManager.shared 是多实例中心。
- SidebarServerRow / ServerOverviewView 既依赖 ServerController（状态）、也依赖 ServerManager（操作）、ControlPanelState（聚焦导航）、Localizer（本地化）。
- ServerController 依赖 ServerSettings（参数）、LocalModel scan（routerMode）、EngineLock（进程注册与孤儿清理）、AutoMemoryPlan（内存预览）。
- Dashboard 依赖全局 server、manager、vram、hardware，而不是只读单一实例。
- Stats.swift（VRAMMonitor）与 ServerController 无直接耦合；它被 Dashboard / MenuBar / View 作为全局观测源。

```mermaid
classDiagram
    class AppObjects {
        +server
        +manager
        +models
        +vram
        +profiles
        +control
    }
    class ServerManager {
        +servers
        +activeID
        +freePort()
        +addServer(name,from)
        +removeServer(id)
        +stopAll()
    }
    class ServerController {
        +state
        +profile
        +effectiveSettings()
        +start(settings)
        +stop()
    }
    class ServerSettings
    class Profile
    class ProfileStore
    class AutoMemoryPlan
    class VRAMMonitor

    AppObjects --> ServerManager : "持有"
    ServerManager --> ServerController : "管理列表"
    ServerController --> ServerSettings : "构建启动参数"
    ServerController --> AutoMemoryPlan : "预览计划"
    ServerManager --> Profile : "序列化/反序列化"
    ProfileStore --> ServerSettings : "写入默认键空间"
```

图表来源
- [AppObjects.swift:10-30](https://github.com/Bemly/toshllm/blob/main/Sources/App/AppObjects.swift#L10-L30)
- [Server.swift:1579-1657](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1579-L1657)
- [Server.swift:1710-1727](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1710-L1727)
- [AutoMemoryPlan.swift:8-33](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L8-L33)
- [Stats.swift:27-64](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L27-L64)

## 详细组件分析

### 端口与多实例调度
- 默认端口是 8080，Context 默认 16384，本地网络服务发现默认为关闭。
- ServerManager.freePort 在当前所有实例的端口集合基础上自增寻找可用端口；添加新实例时会为 profile.port 分配唯一值。
- URL 形式的计划/运行时文件都以端口命名：plan/port、runtime/port、actual/port。
- ServerOverviewView.connection 会根据当前实例是默认还是 profile 来显示有效 port、ctx、discovery。

需要注意：源码中的 freePort 扫描的是“已配置端口集合”，并非真正的网络端口占用检测；因此它避免的是同一应用内实例之间的重复端口，不能保证系统中未被第三方占用。

章节来源
- [Server.swift:1621-1627](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1621-L1627)
- [Server.swift:1629-1644](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1629-L1644)
- [AutoMemoryPlan.swift:86-106](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L86-L106)
- [ServerOverviewView.swift:118-140](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L118-L140)

### Router 模式与多模型目标路由
- ServerSettings.routerMode 启用“路由”模式：引擎不再固定绑定 modelPath，而是接收请求中的模型字段动态加载/卸载模型。
- ServerController.start(routerMode=true) 会扫描 modelsDirectory 中的本地模型，并拒绝没有模型的 router；同时检查 Turbo KV / MLA / 不支持混量化等兼容性。
- 多实例场景下，Router 模式适合“每个服务器暴露一组模型”；另一个方案是使用外部代理根据模型名称分发到不同端口，因为源码未在本仓库内的多 ServerController 中实现“按模型字段转发到另一个本地端口”。
- DashboardCard 在 routerMode=true 时显示“Router: serves all downloaded models”。

```mermaid
flowchart TD
    A["settings.routerMode"] --> B{"是否开启 Router?"}
    B -->|"是"| C["扫描模型目录"]
    C --> D{"是否存在模型？"}
    D -->|"否"| E["启动失败：没有模型"]
    D -->|"是"| F["检查 Turbo KV / MLA / Q4Mix"]
    F --> G["启动引擎并禁用固定模型绑定"]
    B -->|"否"| H["校验 settings.modelPath 存在"]
```

图表来源
- [Server.swift:1856-1885](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1885)
- [DashboardTab.swift:78-116](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardTab.swift#L78-L116)

章节来源
- [Server.swift:1856-1885](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1885)
- [DashboardTab.swift:78-116](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardTab.swift#L78-L116)

### 指标体系：per-server vs 全局
- Stats.swift 中的 VRAMMonitor 是**系统级**观察器，不是 per-server。它提供：
  - 所有 GPU 的 usedMB/totalMB/activityPercent/temperatureC/powerW。
  - 系统物理内存 usedMB/totalMB、fraction。
- DashboardMetricsView 汇总 VRAM、GPU 活动、系统 RAM、最近一次 generation tok/s、机型与 OS。
- ServerOverviewView 和 DashboardMetricsView 都读取 server.genSpeed，这是当前 active ServerController 提供的最新生成速度。
- 关于 prompt_tokens、generated_tokens、prompt_time_ms、generation_time_ms、KV-cache 占用：
  - 这些是典型推理指标字段，但在上述已读取的文件中并未看到显式 per-server 计数器字段；当前 UI 更多显示 genSpeed、requestCount、autoPlan。
  - KV cache 配置存在于 ServerSettings，如 cacheTypeK、cacheTypeV、cacheRAM、separateKV、persistCache，但这些配置项不等于实时 KV-cache 字节统计。
  - 因此，“per-server 指标”应理解为：引擎进程可能对外暴露的请求级指标，而本 UI 明确展示的指标包括 genSpeed、requestCount、autoPlan summary；其余通用硬件指标来自 Stats.swift 的系统级观测。

```mermaid
graph LR
    Engine["llama.cpp server"] -->|HTTP/日志/计划文件| UI["ServerOverviewView / Dashboard"]
    Stats["VRAMMonitor<br/>Stats.swift"] -->|GPU / RAM 全局样本| Dash["DashboardMetricsView"]
    Server["ServerController"] -->|genSpeed / requestCount| Dash
```

图表来源
- [DashboardMetricsView.swift:10-64](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardMetricsView.swift#L10-L64)
- [Stats.swift:27-64](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L27-L64)
- [ServerOverviewView.swift:45-73](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L45-L73)

章节来源
- [Stats.swift:1-21](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L21)
- [Stats.swift:27-171](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L27-L171)
- [DashboardMetricsView.swift:10-64](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardMetricsView.swift#L10-L64)
- [ServerOverviewView.swift:45-73](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L45-L73)
- [Server.swift:65-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L65-L120)

### AutoMemoryPlan 与 VRAM 不足降级
- AutoMemoryPlan.preview 启动一次 dry-run server，超时时间约 180 秒，等待一行 JSON plan；planURL 与 runtimeURL 使用 AppSupport/plans/{plan-{port}.json}、{runtime}.runtime。
- ProductState 包含 fullGPU / fullHost / boundedHost / memoryConstrained / classicFallback / cannotLoad。
- 当 VRAM 不足以运行全 GPU 或完整主机计划时，引擎可能退回到经典 offload 或其他受限模式；UI 通过 AutoMemoryText.summary + reason 展示。
- ServerOverviewView 额外检测：如果 server.state == .running 且系统内存压力显著（freeMB < 256 或 memoryUsedMB > 0.95 × memoryTotalMB），提醒“预留内存被其他应用占用”，并提供 Replan 按钮执行 stop + sleep + start，用当前空闲内存重新规划。

```mermaid
flowchart TD
    Start(["开始启动或重载"]) --> DryRun["AutoMemoryPlan.preview<br/>TOSH_AUTO_DRY_RUN"]
    DryRun --> Plan["解析 AutoMemoryPlan<br/>mode/state/memory"]
    Plan --> Decide{"是否支持/匹配硬件？"}
    Decide -->|"cannotLoad"| Fail["无法加载或不受支持"]
    Decide -->|"fullGPU/fullHost"| Launch["按计划启动引擎"]
    Run["运行中"] --> Watch{"自由 VRAM<br/>低于阈值？"}
    Watch -->|"是"| Warn["显示预留内存被占用警告"]
    Warn --> Replan["停止 → 等待稳定 → 再次启动"]
    Watch -->|"否"| Continue["继续运行"]
```

图表来源
- [AutoMemoryPlan.swift:8-33](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L8-L33)
- [AutoMemoryPlan.swift:36-80](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L36-L80)
- `AutoMemoryPlan.swift:101-172`
- [ServerOverviewView.swift:54-113](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L54-L113)

章节来源
- [AutoMemoryPlan.swift:8-33](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L8-L33)
- [AutoMemoryPlan.swift:36-80](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L36-L80)
- [AutoMemoryPlan.swift:101-172](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L101-L172)
- [ServerOverviewView.swift:54-113](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L54-L113)

### Web UI 端口冲突与端口占用检测
- 端口来源：
  - 默认 server port 来自 SettingsKeys.port（默认 8080）。
  - 多实例时 ServerManager.freePort 从 8080 起递增，避开已有实例端口。
- 冲突风险：
  - freePort 仅比较当前应用已知端口，不做 socket 探测。
  - 若另一个程序已占用 8080 或递增端口，ServerController 仍可能尝试 bind 该端口，导致启动失败。
- 建议排查：
  - 确认 8080、8112 及其他递增端口未被浏览器、其他 Python Node.js 或桌面应用占用。
  - 在系统终端查询占用（例如 lsof / netstat），并将问题实例迁移到更高端口。
  - 重启失败实例前，确保旧子进程已结束；ServerController.stop 会在 6 秒后 fallback kill 残留进程。

章节来源
- [Server.swift:1621-1627](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1621-L1627)
- [ServerOverviewView.swift:118-140](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L118-L140)
- [Server.swift:2291-2294](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2291-L2294)

### 服务发现与网络暴露
- ServerSettings.localNetworkDiscovery 控制本地局域网广播 / 暴露行为。
- ServerOverviewView 分别展示默认 server 与 profile server 的发现开关。
- DashboardTab 中也暴露了设置 discovery 的控件；当运行中的 primary 更改发现设置时，通过 restart 生效。
- 多实例模式下，每个实例独立决定是否在网络中可被发现；这不是一个全局统一网关。

章节来源
- [ServerOverviewView.swift:118-140](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L118-L140)
- [DashboardTab.swift:132-148](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardTab.swift#L132-L148)

## 性能与资源隔离
### 共享资源矩阵
- CPU 与线程：ServerSettings.threads 决定工作线程规模；多个实例并行运行会增加 CPU 负载。
- 主存 RAM：gguf 权重通常 mmap，但主进程、Python/扩展工具、图像/音频组件都会消耗 RAM；AutoMemoryPlan 会估算 RSS 和 arena。
- VRAM：每个金属 GPU 上运行的 engine 子进程共享同一个操作系统 GPU 上下文池；两个高负载实例可能出现显存争抢。
- 磁盘缓存：模型权重通过 gguf + modelPath 共享，多个实例可复用已下载的模型文件，不会复制整个大文件。

### 避免两个高负载实例同时抢占 GPU
- 限制并发 running 实例数量。
- 合理设置 threads、ngl、ctx、ubatch、ncmoe、dynamicMoeEnabled。
- 对 MoE 模型保留 ncmoe 非零，让专家参数量受控。
- 使用 separateKV、cacheRAM、kv type 控制 KV cache 大小。
- 利用 ServerOverviewView 的 AutoMemoryPlan note：若 free MB 很低，尽量在一个时间窗口只启动一个大模型实例。

章节来源
- [Server.swift:65-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L65-L120)
- [AutoMemoryPlan.swift:36-80](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L36-L80)
- [ServerOverviewView.swift:54-113](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L54-L113)

## 诊断清单
以下是常见问题及对应定位方法。

| 现象 | 可能原因 | 检查点与步骤 |
|---|---|---|
| 某个 Server 不显示指标 | 该实例不是 active；Dashboard MetricsView 读取全局 server.genSpeed。 | 1. 确认 Dashboard/MenuBar 选择的 server 是否是目标实例。<br>2. 检查 ServerOverviewView 中 requestCount 与 genSpeed 是否增长。<br>3. 确认 VRAMMonitor 有 GPU activityPercent 或至少 VRAM 数值。 |
| 另一个实例占满 VRAM | 多实例同时加载大模型；Metal/IOKit 统计为系统整体显存。 | 1. 减少 running 实例数量。<br>2. 检查 AutoMemoryPlan state 是否为 memoryConstrained/cannotLoad。<br>3. 降低 ctx、ubatch、ncmoe、loadVision、multiGPU count。<br>4. 使用 Replan 重新预算内存。 |
| 端口 8080/8112 冲突 | 另一应用已绑定端口；ServerManager.freePort 未做真实端口探测。 | 1. 查询系统端口占用。<br>2. 修改实例 port，或通过删除/重建实例获得新端口。<br>3. 确认 old llama-server 子进程已结束；必要时重启应用。 |
| Router 模式无法启动 | 未下载模型；或模型不兼容 turbo KV/MLA/Q4Mix。 | 1. 检查 LocalModel.scan 结果。<br>2. 查看 StartupPhase planning/loadingWeights 失败消息。<br>3. 关闭 usesTurboKV 相关选项或更换模型。 |
| 启动后很快变 failed | 二进制路径不存在、模型路径缺失、或 engine 进程意外退出。 | 1. 验证 serverBinary 与 modelPath 都存在。<br>2. 查看 ServerController.failed error 文本。<br>3. 检查 LogsTab / 引擎日志。 |
| 性能突然下降 | 外部应用抢夺 AutoMemoryPlan 预留内存。 | 1. 观察 VRAMMonitor.memoryUsedMB 与 freeMB。<br>2. 使用 ServerOverviewView 的 Replan。<br>3. 降低 parallelSlots、ubatch、vision encoder tokens。 |

章节来源
- [Server.swift:1856-1885](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1856-L1885)
- [Server.swift:2271-2301](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2271-L2301)
- [Server.swift:1621-1627](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1621-L1627)
- [ServerOverviewView.swift:54-123](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/ServerOverviewView.swift#L54-L123)
- [DashboardMetricsView.swift:22-64](https://github.com/Bemly/toshllm/blob/main/Sources/Dashboard/DashboardMetricsView.swift#L22-L64)
- [Stats.swift:27-64](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L27-L64)

## 结论
ToshLLM 的多实例模型建立在 ServerManager + ServerController 的基础之上：应用保持一个 active 实例用于聊天和基准测试，同时管理多个附加实例。Profile 机制让用户能保存 ServerSettings 的命名副本，在主设置和多实例之间复用；AutoMemoryPlan 在启动前预估显存与主机内存需求，并在运行期配合 UI 提供降级与重规划建议。

在多实例场景中最重要的约束不是 Swift 对象的封装边界，而是操作系统层面的共享资源：CPU、RAM、VRAM、Metal 驱动状态和模型文件系统。因此，最佳实践是以“同时运行实例数”和“每个实例的内存预算”为核心，而不是把所有大模型都设为同时 active。对于需要按模型名称自动转发流量的场景，应结合路由器模式或外部反向代理，而不是期望多 ServerController 内部自动按模型名分流。