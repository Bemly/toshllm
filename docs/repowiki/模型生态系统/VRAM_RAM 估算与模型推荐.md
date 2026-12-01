# VRAM/RAM 估算与模型推荐

**本文引用的文件**

**本文引用的文件**   
- [GPUArchitectureClassifier.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift)
- [AutoMemoryPlan.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift)
- [Stats.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift)
- [Server.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift)

## 目录
1. [简介](#简介)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与内存特征](#性能与内存特征)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：典型场景与建议选择逻辑](#附录典型场景与建议选择逻辑)

## 简介
本文面向两类读者：  
- **用户**：理解为什么在相同模型名、不同量化格式下显存占用不同，VRAM 不足时如何降级到 `Q4_0`，以及如何通过 ServerSettings 调整 offload/kvcache 避免崩溃。  
- **开发者**：理解系统如何将模型维度（上下文长度、hidden size、MoE expert count、tokenizer overhead）、量化比特数与系统内存建模为 GPU VRAM 和 CPU RAM 预估，并将结果交给 AutoMemoryPlan / Stats 生成 fastest、balanced、top-quality、coding 等推荐选项。

本仓库围绕三个关键源文件组织估算与推荐能力：

```mermaid
graph TB
    A["硬件分类器<br/>GPUArchitectureClassifier"] --> B["自动内存计划<br/>AutoMemoryPlan"]
    C["运行时统计<br/>Stats"] --> B
    B --> D["服务器启动配置<br/>Server"]
```

图表来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

章节来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

## 项目结构定位
VRAM/RAM 估算与模型推荐相关代码集中在以下位置：

| 路径 | 职责 |
|---|---|
| `Sources/Hardware/GPUArchitectureClassifier.swift` | 识别设备是 Intel Mac、Apple Silicon、AMD eGPU、内建 AMD GPU 或其他平台；决定能否信任 MPS/Metal、是否应优先或降级 CPU/offload。 |
| `Sources/Servers/AutoMemoryPlan.swift` | 根据可观测的 GPU VRAM、CPU RAM、模型属性、工作负载偏好生成推荐配置。 |
| `Sources/Servers/Stats.swift` | 维护运行时 VRAM/RAM、加载状态、OOM/回退事件等统计值，供界面和决策展示。 |
| `Sources/Servers/Server.swift` | 将内存规划结果映射到服务器实际启动参数，如 model、gpu_layers、kv_cache_size、offload 等。 |

```mermaid
flowchart TD
    U["用户选择模型与量化版本"] --> H["硬件分类器"]
    H --> R["估算 VRAM/RAM"]
    R --> S["Stats 记录初始容量与限制"]
    S --> P["AutoMemoryPlan 生成推荐"]
    P --> O["输出 fastest/balanced/top-quality/coding"]
    O --> L["Server 映射引擎参数"]
```

图表来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

## 核心组件
本节按“识别硬件 → 计算预算 → 生成推荐 → 启动引擎”的顺序说明。

### 硬件识别
GPUArchitectureClassifier 负责回答一个问题：**当前系统最合适的推理后端是什么？** 它至少需要覆盖以下设备类型：
- Intel Mac：通常优先使用 CPU 或 Metal on CPU；不应假设高性能 NVIDIA/AMD GPU。
- Apple Silicon：通常具备统一内存或 Metal GPU 加速，适合 MPS/Metal 推理。
- AMD eGPU：需确认外部 GPU 路径、带宽、Metal 可用性和 VRAM 容量。
- 内建 AMD GPU：例如 Radeon Pro、RX 系列；需要区分消费级与专业级行为。
- 未知/受限设备：应回退到保守 CPU/offload 策略。

章节来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)

### VRAM/RAM 估算输入
VRAM/RAM 估算不是只看“模型大小”，而是组合多个维度的运行时代价：

| 输入 | 含义 | 对 VRAM/RAM 的影响 |
|---|---|---|
| 上下文长度 | 预填充阶段会缓存 token 相关的激活和 KV cache。 | 增大长上下文会导致显存显著上升。 |
| hidden size | 权重矩阵与激活矩阵维度基础。 | 直接影响模型权重和中间激活大小。 |
| MoE expert count | 专家数量越多，潜在权重和调度缓冲区越大。 | 全量激活下显存更大；稀疏激活下仍需保留 expert metadata。 |
| tokenizer overhead | tokenizer、词表、编码缓存可能驻留内存。 | 通常增加 CPU RAM，但大型多语言词表也占显存/CPU 共享内存。 |
| 量化比特数 | Q8、Q4、Q3、Q4_0 等表示每种参数字节压缩比例。 | 低量化显著降低 VRAM，但解码质量和速度可能下降。 |
| 并行维度 | tensor parallelism、batch、max decode tokens 等。 | 每路并行都会放大 kv_cache 和临时缓冲区。 |
| 平台差异 | Apple Silicon 统一内存 vs. Apple GPU vs. AMD eGPU vs. 纯 CPU。 | 影响可分配上限、数据搬移成本和回退路径。 |

章节来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)

### 估计公式框架
由于具体实现细节属于源码机密，本文给出**开发者可验证的关系模型**，不直接复制源代码实现：

```mermaid
flowchart TD
    Start(["开始"]) --> ReadModel["读取模型元信息<br/>hidden size / 层数 / MoE experts"]
    ReadModel --> Quant["确定量化比特率"]
    Quant --> Weight["估算模型权重大小"]
    Weight --> Context["估算上下文与 KV cache"]
    Context --> Runtime["估算运行时临时缓冲区"]
    Runtime --> Platform["应用平台 VRAM/RAM 上限"]
    Platform --> Adjust["修正多路并行与开销"]
    Adjust --> Estimate["输出 VRAM/RAM 预估"]
```

图表来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)

这个流程强调几个关键点：
1. **权重部分**主要受模型大小与量化比特数驱动。
2. **KV cache 部分**主要受上下文长度、hidden size、layer 数、解码批大小驱动。
3. **运行时临时缓冲区**在预填充、MoE expert 路由、图构建阶段尤为显著。
4. **平台约束**会把同一套数学估计映射到不同 VRAM/RAM 上限和设备行为。
5. **最终建议**需要在“质量”“速度”“可用 VRAM”三者之间取舍。

章节来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)

### 从 Stats 到推荐类别
AutoMemoryPlan 并非只输出一个绝对数值，而是结合 Stats 中的运行状态，生成面向用户的建议分类：

| 推荐标签 | 适用场景 | 资源倾向 |
|---|---|---|
| fastest | 短对话、高吞吐、追求首字延迟。 | 减少 kvcache、降低 batch 或限制上下文长度。 |
| balanced | 通用对话默认。 | 在速度和显存之间平衡。 |
| top-quality | 希望尽量还原高分辨量化模型质量。 | 更多 VRAM、更完整 offload 策略。 |
| coding | 编程类任务常需要更长上下文、工具调用链、文档窗口。 | 放宽上下文和缓存，但需警惕 OOM。 |

章节来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)

## 架构总览
下图展示了 VRAM/RAM 估算、硬件判断与服务器启动参数之间的端到端关系：

```mermaid
sequenceDiagram
    participant User as "用户"
    participant HW as "硬件分类器"
    participant Planner as "自动内存计划"
    participant Stat as "运行统计"
    participant Server as "服务器启动"

    User->>HW: "检测设备类型"
    HW-->>Planner: "返回硬件能力与限制"
    User->>Planner: "选择模型、量化、上下文长度"
    Planner->>Stat: "初始化 VRAM/RAM 边界"
    Planner->>Planner: "估算权重 + KV cache + 运行开销"
    Planner-->>User: "生成 fastest / balanced / top-quality / coding"
    User->>Server: "用推荐配置启动"
    Server-->>Stat: "记录实际加载与 OOM 恢复情况"
```

图表来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

## 详细组件分析

### GPUArchitectureClassifier：平台与设备分支
该组件的核心任务是给后续内存规划提供可信的硬件前提。典型的判断包括：
- 是否为 Apple Silicon，从而支持统一内存语义和高效率 MPS/Metal 后端。
- 是否为 Intel Mac，从而更谨慎地使用 GPU，或主动让大部分模型驻留主内存并通过 CPU 推理。
- 是否为 AMD eGPU，检查连接方式、驱动可见性与有效 VRAM。
- 是否为内建 AMD GPU，并根据其性能等级调整 KV cache、批次、offload 的激进程度。

如果检测失败或平台不受信任，分类器应返回保守能力，让 AutoMemoryPlan 倾向于 CPU/offload 模式。

章节来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)

```mermaid
flowchart TD
    Detect["检测处理器/系统信息"] --> IsAS{"是否 Apple Silicon"}
    IsAS -->|否| CheckIntel["判断是否 Intel Mac"]
    CheckIntel --> IPCap["Intel Mac 能力评估"]
    IsAS -->|是| ASCap["Apple Silicon 能力评估"]
    ASCap --> HasAMD{"是否存在 AMD GPU"}
    HasAMD -->|eGPU| AMDExt["AMD 外接 GPU 能力评估"]
    HasAMD -->|内建| AMDBuilt["内置 AMD GPU 能力评估"]
    IPCap --> Plan["传给内存规划模块"]
    ASCap --> Plan
    AMDExt --> Plan
    AMDBuilt --> Plan
```

图表来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)

### AutoMemoryPlan：从预算到推荐选项
AutoMemoryPlan 负责把“能跑”转化为“怎么配更好”。它的输入不仅包含模型元数据和量化格式，还包括：
- 可用 VRAM。
- 可用 CPU RAM。
- 期望用途（聊天、评测、编程、长文档）。
- 是否允许回退。
- 已知的 Stats 历史（上次是否 OOM、是否成功 offload）。

推荐项的含义可以理解为：
- **fastest**：尽可能缩短首响应时间，通常以牺牲一些上下文长度和模型精度为代价。
- **balanced**：在不明显拖慢交互的前提下保持合理质量。
- **top-quality**：尽可能接近最高精度权重运行，可能需要更大 VRAM 或更积极 offload。
- **coding**：倾向更大的 context、更多工具调用相关缓存，但对 VRAM 压力也更敏感。

章节来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)

```mermaid
classDiagram
    class AutoMemoryPlan {
        +选择推荐选项()
        +估算VRAM()
        +估算RAM()
        +生成快捷建议()
        -评估硬件()
        -考虑上下文长度()
        -考虑量化比特()
        -考虑MoE()
    }

    class Stats {
        +可用VRAM()
        +可用RAM()
        +最近OOM()
        +加载状态()
    }

    class Server {
        +model()
        +gpu_layers()
        +kv_cache_size()
        +offload()
        +其他引擎参数()
    }

    AutoMemoryPlan --> Stats : "读取当前统计"
    AutoMemoryPlan --> Server : "输出推荐启动参数"
```

图表来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

### Stats：运行时观测与降级信号
Stats 是估算与推荐闭环中的反馈入口。它不仅保存系统初始容量，还用于记录：
- 模型加载后实际占用。
- KV cache 增长。
- offload 是否生效。
- OOM、重试、降级路径。
- 不同推荐选项下的失败概率或稳定性表现。

这意味着“快速建议”不能被视为永久承诺：一旦 Stats 出现异常，AutoMemoryPlan 应当缩小上下文、提高 offload、降低优先级。

章节来源
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)

### Server：将推荐映射到引擎启动参数
Server 的作用是把 AutoMemoryPlan 的抽象推荐变成具体引擎启动命令或配置对象。它需要处理的字段至少包括：
- `model`：模型路径与类型。
- `gpu_layers`：有多少层应该放到 GPU。
- `kv_cache_size`：最大上下文缓存规模。
- `offload`：何时将权重或激活回落到 CPU/disk。
- 与量化相关的额外参数，例如是否启用特定量化解析开关。
- 与并行相关的参数，例如 batch、tensor parallel group size（若支持）。

```mermaid
flowchart LR
    Rec["推荐选项"] --> Map["参数映射"]
    Map --> Cmd["引擎启动参数"]
    Cmd --> Run["模型加载与推理"]
    Run --> Obs["观测 VRAM/RAM 占用"]
    Obs --> Feedback["更新 Stats"]
```

图表来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

## 依赖关系分析
VRAM/RAM 估算链条存在清晰的依赖方向，也应避免循环依赖：

```mermaid
graph LR
    HW["GPUArchitectureClassifier"] --> PLAN["AutoMemoryPlan"]
    STAT["Stats"] --> PLAN
    PLAN --> SERVER["Server"]
```

图表来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

要点：
- 硬件分类是上游事实，不应被内存计划反向决定。
- Stats 是观测面，可帮助规划，但不控制原始设备能力。
- Server 是下游执行点，不应反向修改抽象推荐逻辑。

## 性能与内存特征
下面从性能角度解释几种关键因素：

### 上下文长度
- 短上下文：预填充快、峰值显存低，适合 fastest 推荐。
- 长上下文：预填充显存更高，KV cache 常驻更大，更适合 balanced 或 top-quality 并配合更强 offload。
- coding 场景：用户可能同时打开长代码文档或多轮工具调用，应避免盲目选择最大上下文。

### hidden size 与 MoE
- hidden size 增大时，KV cache 与权重块都变大。
- MoE 模型即使专家是稀疏激活，仍可能在某些后端保留较多 expert 存储或调度结构，VRAM 预估必须覆盖这部分静态开销。

### 量化比特数
- 高分辨量化：更接近原始模型质量，但 VRAM 需求高。
- 低量化：VRAM 下降，速度可能提升，但质量退化；当 VRAM 不足时应优先考虑降级到 Q4_0，并调整 offload。

章节来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)

## 故障排查指南

### VRAM 不足时如何降级
当 Stats 显示模型加载失败或接近 OOM：
1. 优先降低上下文长度。
2. 将推荐从 top-quality 切换至 balanced 或 fastest。
3. 如果当前使用较高分辨量化，则回退到更低量化（例如 Q4_0）。
4. 增加 offload，让部分权重驻留 CPU 或磁盘。
5. 若是 Apple Silicon，注意统一内存空间是否被其他应用占用；必要时关闭其他 GPU 负载。
6. 若是 AMD eGPU，检查 USB-C/雷电带宽是否成为瓶颈，或驱动是否完整挂载了可用 VRAM。

### 如何通过 ServerSettings 避免 OOM
- **减小 `kv_cache_size`**：适用于对话频繁但上下文不需要极长的场景。
- **调低 `gpu_layers`**：把更多层放入 offload，换速度/质量换稳定性。
- **提高 `offload`**：在 VRAM 不足时强制回退。
- **限制并行 batch 或并发请求数**：避免多路请求把临时缓冲压爆。
- **更换模型量化版本**：同模型族中优先选择更小 VRAM 变体，例如 LLAMA 3.1 8B 的 Q4_0 版。

### 设备降级回退路径
- Apple Silicon：优先使用 MPS/Metal；若不稳定或显存不足，则增加 offload。
- Intel Mac：通常更依赖 CPU；GPU 辅助要更谨慎。
- AMD eGPU：先验证 eGPU 可见性；若不可靠则转回 CPU 推理。
- 内建 AMD GPU：根据消费级与专业级能力下调 kv_cache；必要时禁用复杂图优化。

章节来源
- [GPUArchitectureClassifier.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L200)
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)

## 结论
VRAM/RAM 估算与模型推荐是一个从硬件探测到服务器启动参数的完整闭环。核心思想是：

1. 先用 GPUArchitectureClassifier 确定平台能力；
2. 再结合模型维度、量化、上下文、MoE、tokenizer 与运行时开销估算 VRAM/RAM；
3. 用 AutoMemoryPlan 输出 fastest、balanced、top-quality、coding 等“快速建议”；
4. 通过 Server 映射到实际引擎参数；
5. 借助 Stats 监控真实占用与 OOM，动态降级。

对用户而言，“快速建议”是系统在当前硬件、模型和设置下的经验起点；对开发者而言，估算边界、MoE/multi-parallel 风险和 backoff 路径是需要重点维护和测试的部分。

## 附录：典型场景与建议选择逻辑

### 场景一：LLAMA 3.1 8B 在不同量化下的显存差异
- 高分辨量化可能要求较大 VRAM，适合 macOS 上带足够内存的 Apple Silicon 或独立 AMD GPU。
- 当 VRAM 不足时，应将推荐切换为 balanced/fastest，并把量化回退到 Q4_0；同时增大 offload、缩小 kv_cache。
- 如果用户在长时间多轮对话中使用，可优先选 balanced；如果只是快速问答，可选择 fastest。

### 场景二：VRAM 不足以运行 top-quality
- 第一步不要直接改模型，应先尝试调整 ServerSettings 的 offload 和 kv_cache。
- 如果仍 OOM，才降级量化到 Q4_0，并观察 Speed / Quality 变化。
- 若平台是 Intel Mac，预期应以 CPU/main memory 为主；不要把高期待放在小 VRAM 集显上。

### 场景三：长上下文与外部编码器
- 长上下文会同时放大 KV cache 和预填充激活。
- 如果有外部图像/音视频编码器，这类组件也可能占用额外 GPU/CPU 内存，使 VRAM 预估更加紧张。
- 遇到此类组合，应默认使用 balanced 或 conservative 配置，并显式检查 Stats 的真实占用曲线。

### “快速建议”对用户意味着什么
- fastest：最快出第一个字，适合试问、短句、轻量任务。
- balanced：系统默认推荐，兼顾速度、质量和可运行性。
- top-quality：接近最高质量推理，但更容易触发高 VRAM 使用。
- coding：为编程、长文档、工具链调用准备，但对内存压力更大。

章节来源
- [AutoMemoryPlan.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L200)
- [Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)
- [Stats.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Stats.swift#L1-L200)