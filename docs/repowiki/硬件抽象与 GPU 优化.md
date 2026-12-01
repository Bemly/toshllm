# 硬件抽象与 GPU 优化

**本文引用的文件**

**本文引用文件**
- [Hardware.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift)
- [GPUArchitectureClassifier.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift)
- [DflashControl.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashControl.swift)
- [DflashPolicy.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashPolicy.swift)
- [DflashMode.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashMode.swift)
- [MTPControl.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/MTPControl.swift)
- [VisionProjectorControl.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/VisionProjectorControl.swift)
- [Server.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift)
- [AutoMemoryPlan.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift)
- [test-wave64-fa.sh](https://github.com/Bemly/toshllm/blob/main/scripts/test-wave64-fa.sh)
- [radeon-rx.md](https://github.com/Bemly/toshllm/blob/main/docs/performance/radeon-rx.md)
- [radeon-pro-vega.md](https://github.com/Bemly/toshllm/blob/main/docs/performance/radeon-pro-vega.md)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详细分析](#组件详细分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本文面向希望在 Intel Mac 上使用 AMD dGPU 调优 LLM 推理的中级开发者，重点说明以下问题：
- 系统如何枚举 CPU、RAM、Metal GPU、eGPU、PCIe 带宽线索和 VRAM；
- 如何将 Metal 设备名分类为 RDNA/Radeon Pro/Tesla 等族裔；
- DFlash（草稿预测）与 Speculative Decoding 在内存规划中的联动；
- MTP 和视觉 projector/mmproj 如何依据模型能力进行匹配；
- AMD Metal 上 Flash Attention 启用条件、回退路径、对 PCIe 传输的影响；
- 它与 AutoMemoryPlan 和 Multi-GPU layer/tensor split-mode 的协作方式；
- 如何使用现有脚本和数据为 RX 6700 XT、双 RX 6900 XT/eGPU、VEGA 64 建立基准。

## 项目结构
本仓库把硬件抽象集中在 `Sources/Hardware`，并通过 `Servers/Server.swift` 和 `AutoMemoryPlan.swift` 暴露到服务启动管线；AMD Flash Attention 测试放在 `scripts/test-wave64-fa.sh`；实测文档位于 `docs/performance`。

```mermaid
graph TB
    App["应用层<br/>界面与设置"] --> Server["Server.swift<br/>引擎启动参数与环境"]
    Hardware["Hardware.swift<br/>CPU/RAM/GPU 枚举"] --> Server
    Classifier["GPUArchitectureClassifier.swift<br/>设备族裔分类"] --> Server
    DFlash["DflashControl / Policy / Mode<br/>草稿策略 UI 与规则"] --> Server
    MTP["MTPControl.swift<br/>多令牌预测开关"] --> Server
    Vision["VisionProjectorControl.swift<br/>mmproj 匹配 UI"] --> Server
    Server --> Engine["后端引擎<br/>Metal / Flash Attention / Multi-GPU"]
    Bench["test-wave64-fa.sh + 文档<br/>基准与回归验证"] --> Engine
```

**图示来源**
- [Hardware.swift:1-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L1-L95)
- [Server.swift:87-116](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L87-L116)
- [DflashControl.swift:1-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashControl.swift#L1-L95)
- [MTPControl.swift:1-73](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/MTPControl.swift#L1-L73)
- [VisionProjectorControl.swift:1-153](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/VisionProjectorControl.swift#L1-L153)
- [AutoMemoryPlan.swift:1-100](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L100)
- [test-wave64-fa.sh:1-65](https://github.com/Bemly/toshllm/blob/main/scripts/test-wave64-fa.sh#L1-L65)

**章节来源**
- [Hardware.swift:1-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L1-L95)
- [GPUArchitectureClassifier.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L1-L120)

## 核心组件
- **硬件信息结构体**：收集 CPU 品牌、核心数、逻辑线程、物理内存、机器型号、macOS 版本和 GPU 列表；可找出最佳 GPU、合计显存、参与多层切分的 GPU、Infinity Fabric Peer Group 和设备型号分组。
- **GPU 架构分类器**：从设备名称字符串推断 Apple Silicon、GCN/Vega、RDNA 1–4、Radeon Pro、Instinct、Tesla 等不同架构标签，供后续内核选择或显示。
- **DFlash 控制**：提供每模型的 Off/Auto/Forced 三种模式，并结合内存规划决定是否允许 Speculative Decoding。
- **MTP 控制**：关闭时退回每步生成一个 token；打开时交给引擎判断是否使用模型内嵌 MTP head 或外部 MTP draft。
- **Vision 控制器**：根据模型支持的投影维度自动选择 mmproj GGUF，或在用户覆盖后强制加载，并提供兼容性告警。
- **服务器与服务启动**：统一汇总可用 GPU、计算 Flash Attention 选择、Multi-GPU split-mode、AutoMemoryPlan 预览、以及最终引擎参数和环境变量。

**章节来源**
- [Hardware.swift:1-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L1-L95)
- [GPUArchitectureClassifier.swift:7-119](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L7-L119)
- [DflashControl.swift:9-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashControl.swift#L9-L95)
- [MTPControl.swift:9-73](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/MTPControl.swift#L9-L73)
- [VisionProjectorControl.swift:9-153](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/VisionProjectorControl.swift#L9-L153)
- [Server.swift:87-116](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L87-L116)

## 架构总览

```mermaid
flowchart TD
    A["启动前读取设置<br/>ServerSettings"] --> B["硬件检测<br/>CPU/RAM/GPU"]
    B --> C{"AMD GPU？"}
    C -->|是| D["GPUArchitectureClassifier 分类<br/>RDNA / GCN-Vega / Tesla / Xe..."]
    C -->|否| E["使用默认路径"]
    D --> F["决定 TOSH_FA_AMD 与 FA 路由"]
    F --> G["AutoMemoryPlan 预览动态 MoE 计划"]
    G --> H["评估 DFlash 内存预算"]
    H --> I["组合 --split-layer / --split-tensor<br/>multiGPU、VRAM reserve 等参数"]
    I --> J["启动后端引擎"]
```

**图示来源**
- [Hardware.swift:56-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L56-L95)
- [GPUArchitectureClassifier.swift:13-119](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L13-L119)
- [Server.swift:296-359](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L296-L359)
- [AutoMemoryPlan.swift:10-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L10-L120)
- [DflashControl.swift:35-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashControl.swift#L35-L95)

## 组件详细分析

### 硬件抽象：Intel Mac、Metal GPU、eGPU、VRAM、PCIe 拓扑
- **CPU 和内存**：通过系统调用获取处理器品牌、物理核、逻辑核、内存字节数、机器架构；将 SMBIOS `hw.model` 映射为用户友好机型名并构建当前 macOS 版本描述。
- **GPU 列表**：由后端控制器返回一组 `GPUDevice`，每个设备包含 index、名称、VRAM、是否集成、是否外部 eGPU、是否支持 BF16、Peer Group ID、对等设备数等字段；UI 用该数据列出 GPU、合并 Duo 显存和发现 Infinity Fabric 组。
- **PCIe 与链路拓扑**：代码未直接测量 PCIe 带宽，而是通过 `peerGroupID` 与 `peerCount` 识别可能共享桥接/Infinity Fabric 的对等设备，并以字母标注 Pairing Group，指导多选一张卡的兄弟卡。
- **带宽估算**：解码阶段按设备族和具体型号表反推 GB/s 标称带宽，并为 Vega/旧 GCN 系列降低实际解码效率系数；这对 RX 6700 XT、RX 6900 XT、VEGA 64 的 t/s 估计非常关键。

```mermaid
classDiagram
    class HardwareInfo {
        +string cpuBrand
        +int physicalCores
        +int logicalCores
        +double ramGB
        +string arch
        +string model
        +string osVersion
        +GPUDevice[] gpus
        +bestGPU()
        +combinedVramGB()
        +peerGroups()
    }

    class GPUDevice {
        +int index
        +string name
        +int vramMB
        +bool isIntegrated
        +bool isExternal
        +bool supportsBF16
        +uint64 peerGroupID
        +uint32 peerCount
    }

    HardwareInfo --> GPUDevice : "持有多个"
```

**图示来源**
- [Hardware.swift:13-55](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L13-L55)
- [Server.swift:17-28](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L17-L28)

**章节来源**
- [Hardware.swift:1-55](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L1-L55)
- [Hardware.swift:484-514](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L484-L514)
- [Server.swift:1823-1846](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1823-L1846)
- [Server.swift:2038-2046](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2038-L2046)

### GPU 架构分类器：RDNA、Radeon Pro、Tesla、GCN/Vega
分类器基于归一化后的设备名正则与数字段判断族裔：
- Apple Silicon：Apple 相关名称或含 “gpu” 的苹果设备。
- AMD：FirePro、Instinct、Radeon R9 4xxx、mobile RX 6000–8000 系列、Vega/VII、WX/W 工作站卡、Radeon Pro 工作显卡。
- NVIDIA：GeForce RTX/GTX、Quadro RTX、Tesla、A100、T4、V100、H100 等。
- Intel Arc：Xe2 Battlemage、Alchemist、Iris Xe。

注意：类名是分类逻辑本身，不是 `Hardware.swift` 中 `HardwareInfo` 的属性。它供 UI 显示、日志和潜在的内核分支使用；当前代码里并没有直接写“如果分类结果=RDNA 则强制 Flash Attention”，但分类结果是理解平台的重要输入。

```mermaid
classDiagram
    class GPUArchitectureClassifier {
        +architecture(name) string?
        -appleArchitecture(in) string?
        -amdArchitecture(in) string?
        -nvidiaArchitecture(in) string?
        -intelArchitecture(in) string?
        -number(in, pattern) int?
    }
```

**图示来源**
- [GPUArchitectureClassifier.swift:6-119](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L6-L119)

**章节来源**
- [GPUArchitectureClassifier.swift:13-119](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/GPUArchitectureClassifier.swift#L13-L119)

### DFlash、DflashPolicy、DflashMode 与 Speculative Decoding
- `DflashMode` 支持 off、auto、forced。UI 控件会持久化 per-model 设置，并在活动状态显示接受率。
- `DflashPolicy.autoEligible` 目前直接允许 auto 候选，`shouldWarn` 则在连续多个 VRAM 分数 ≥ 0.95 时发出警告。
- 真正限制启用的核心是 `DflashMemoryPlanner.plan`：
  - 它把目标模型的权重、固定 compute buffer、KV cache 和用户保留的 VRAM reserve 作为预算；
  - 预估草稿模型的 fixed graph + KV + 按层分配的权重；
  - 若剩余空间不足以容纳固定部分，则完全拒绝 DFlash；否则给出最大能分配的 draft layers。
  - 注释明确：llama.cpp 当前无法单独探测 target-linked graph 的实际占用，因此不能把 `-ngld auto` 留给模糊决策来安全承担离散 VRAM 过分配风险。

这意味着 DFlash 并不是只依赖模型族裔，而是依赖 `baseFileGB / baseLayers`、`draftFileGB / draftLayers`、context、KV 类型规模、MoE expert offload 比例与预留显存。

```mermaid
flowchart TD
    S["选择模型与上下文配置"] --> P["DflashMemoryPlanner.plan<br/>预算 = VRAM - reserve"]
    P --> CheckFixed["检查固定开销：<br/>目标 compute + KV + 草稿 graph + 草稿 KV"]
    CheckFixed --> FixedFit{"固定开销可放下？"}
    FixedFit -->|否| Reject["拒绝 DFlash"]
    FixedFit -->|是| CalcWeights["计算剩余空间可放多少个草稿层"]
    CalcWeights --> Layers["输出可分配草稿层数"]
    Layers --> Decision{"layers > 0？"}
    Decision -->|否| Reject
    Decision -->|是| Allow["允许 Speculative Decoding 以 layers 运行"]
```

**图示来源**
- [Hardware.swift:201-267](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L201-L267)
- [DflashControl.swift:17-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashControl.swift#L17-L95)
- [DflashPolicy.swift:6-15](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashPolicy.swift#L6-L15)
- [DflashMode.swift:7-23](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashMode.swift#L7-L23)

**章节来源**
- [Hardware.swift:201-267](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L201-L267)
- [DflashControl.swift:17-95](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashControl.swift#L17-L95)
- [DflashPolicy.swift:6-15](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashPolicy.swift#L6-L15)
- [DflashMode.swift:7-23](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashMode.swift#L7-L23)

### MTPControl 与 VisionProjectorControl：多模态能力的匹配
- **MTP**：不改变引擎自动选择 embedded head 还是 external MTP draft 的基本逻辑，只决定是否允许这种加速。开启表示“允许模型内部多步预测”；关闭等价“每步生成一个 token”。提示强调纯文本场景下接受率低反而可能更慢。
- **Vision projector**：
  - 通过 `mmprojOverride` 和 `mmprojPath` 管理当前 mmproj；
  - `compatibleProjectors` 过滤维度匹配的候选；
  - 如检测到维度不匹配，显示黄色三角警告，因为视觉头可能与模型张量不一致；
  - 切换 auto/off/指定文件时会重置 vision load flag，并让界面刷新候选列表。

```mermaid
sequenceDiagram
    participant UI as "设置界面"
    participant MM as "ServerSettings / 模型能力"
    participant VP as "VisionProjectorControl"
    UI->>VP: 选择 mmproj 或自动配对
    VP->>MM: 查询 compatibleProjectors
    alt 找到候选
        VP-->>UI: 显示“维度匹配”选项
    else 无候选
        VP-->>UI: 显示“自动/仅文本”
    end
    opt 用户选择非自动
        VP->>MM: 存储 mmprojOverride
        VP->>UI: 显示兼容或不匹配告警
    end
```

**图示来源**
- [MTPControl.swift:9-73](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/MTPControl.swift#L9-L73)
- [VisionProjectorControl.swift:12-153](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/VisionProjectorControl.swift#L12-L153)

**章节来源**
- [MTPControl.swift:9-73](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/MTPControl.swift#L9-L73)
- [VisionProjectorControl.swift:12-153](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/VisionProjectorControl.swift#L12-L153)

### AMD Metal 上的 Flash Attention：条件、回退与 PCIe 影响
- **何时启用 AMD kernel**：当 `effectiveFaAmd` 为真时，引擎进程获得环境变量 `TOSH_FA_AMD=1`；KV 值被量化且未启用该 kernel 时，标准 Flash Attention 会被要求为 on，但这在 AMD GPU 上会走 CPU 实现。
- **路由标签**：server 为 benchmark 或诊断提供 `amd-gpu`、`standard-cpu`、`standard-auto` 等标签，用以区分真正的 AMD Metal 加速与普通 llama.cpp Flash Attention。
- **与 KV 量化的关系**：
  - 有 AMD Flash Attention kernel：keys/values 使用 f16/q8_0/q4_0 都可保持在 GPU 快速路径；
  - 没有 AMD kernel：quantized KV values 会把 attention 压入 CPU，性能显著下降；文档建议此时主要量化 keys，value 保持 f16。
- **PCIe 传输影响**：
  - DFlash 的目标-link compute graph 和 KV 是固定 VRAM 负担；一旦 budget 不够，DFlash 会被关闭，避免频繁跨 PCIe 交换导致吞吐抖动；
  - tensor-split multi-GPU 会增加 reduction scratch buffer，从而增加设备间与 host/device 的数据压力；layer split 是无 allreduce 的顺序拆分，不会引入同样的一次性 scratch 放大；
  - eGPU 场景中，peer group 标识可用于提醒用户对等设备存在，但带宽瓶颈主要来自 PCIe/Thunderbolt 而非 GPU 内联带宽。

```mermaid
sequenceDiagram
    participant Set as "服务器设置"
    participant Srv as "Server.swift"
    participant Env as "引擎进程环境"
    participant Mem as "AutoMemoryPlan / DFlash planner"

    Set->>Srv: flashAttn、kvTypeK、kvTypeV、multiGPU、split-mode
    Srv->>Srv: 计算 effectiveFaAmd、kvNeedsFlashAttention
    alt KV value 量化且没开 AMD kernel
        Srv->>Env: 强制标准 FA on (CPU 路径)
    else 开启 AMD kernel
        Srv->>Env: 设置 TOSH_FA_AMD=1
        Srv->>Mem: 预览 dynamic MoE 计划
    end
    Mem-->>Srv: projected vram/host/kv/candidates
    Srv->>Srv: 添加 --split-mode、--fit-target、VRAM reserve
    Srv-->>Set: 输出 benchmark/engine arguments
```

**图示来源**
- [Server.swift:296-359](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L296-L359)
- [Server.swift:500-608](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L500-L608)
- [Server.swift:800-831](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L800-L831)
- [AutoMemoryPlan.swift:10-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L10-L120)

**章节来源**
- [Server.swift:296-359](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L296-L359)
- [Server.swift:500-608](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L500-L608)
- [Server.swift:800-831](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L800-L831)
- [Server.swift:1008-1145](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1008-L1145)
- [Server.swift:2046-2098](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2046-L2098)

### 与 AutoMemoryPlan、Multi-GPU split-mode 的协作
- `AutoMemoryPlan` 解析后端返回的动态 MoE 计划，包括 mode、reason、warnings、projected RSS/vram、host required、KV type、ubatch、ncmoe 等，并对外暴露 `fullGPU/fullHost/boundedHost/memoryConstrained/classicFallback/cannotLoad` 状态。
- 引擎会在 dry-run 模式下输出稳定 JSON plan；App 再用端口号对应文件名持久化与读取，用于 UI 摘要、benchmark 报告及失败原因解释。
- `Estimator` 中针对 multi-GPU tensor split 额外估算 reduction scratch 大小：设备越多、butterfly steps 越多，scratch 越大，这解释了为什么在某些情况下 open 所有 GPU 未必更快，而 layer split 可避免该一次性全缓冲放大。
- DFlash memory planner 的 input 包括 context、KV scale、MoE expert offload、base/draft file size 和 layers，正好与 AutoMemoryPlan 的 dmoe coverage、ncmoe、KV bytes 相互交叉校验。

```mermaid
flowchart LR
    Estimator["Estimator<br/>Dense/MoE 估算"] --> PlanPreview["AutoMemoryPlan.preview()<br/>dry-run JSON"]
    PlanPreview --> PlanFile["plan-port.json<br/>实际保存的计划"]
    RuntimeFile["plan-port.json.runtime<br/>运行时真实数据"] --> Dashboard["监控与 benchmark 报告"]
    DFlashPlanner["DflashMemoryPlanner"] --> SplitDecision["layer vs tensor split"]
    SplitDecision --> EngineArgs["--split-mode / --fit-target"]
```

**图示来源**
- [Hardware.swift:269-487](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L269-L487)
- [AutoMemoryPlan.swift:10-190](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L10-L190)

**章节来源**
- [Hardware.swift:269-487](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L269-L487)
- [AutoMemoryPlan.swift:10-190](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L10-L190)

### 基准与评测思路：RX 6700 XT、双 RX 6900 XT/eGPU、VEGA 64
项目已有两类重要参考：
1. **RDNA 文档**（RX 5000+）指出宽 tile、double buffering 等在 Q5_0/F16 等类型上的收益不同；Q5_K 在特定 matvec 网格上提升约 3%。
2. **GCN 文档**（VEGA/RX 400/500/VII）强调需要独立内核路径，同一设置可能对 GCN 翻倍、对 RDNA 持平甚至略降。

结合现有脚本 `test-wave64-fa.sh`，可按以下流程扩展基准：

| 步骤 | 操作 | 观察指标 |
|---|---|---|
| 驱动与宽度探测 | 运行基准命令输出 SIMD 宽度 | `SIMD-group width`，期望 wave64 为 64；若不匹配，脚本会降级到 wave32 路径说明 |
| 算子正确性 | 导出图 ops 并对 FLASH_ATTN_EXT 跑 `test-backend-ops` | 测试结果应全部 pass；同时检查 `SET_ROWS` |
| TurboQuant smoke | 使用 turbo4/turbo3 的 KV 类型跑一次短文本 | 不应出现 error/failed，并确保模型尺寸被记录 |
| 速度对比 | 分别以 `-fa auto` 和 `-fa 0` 比较 tg/吞吐量 | 相同上下文和 prompt 长度下，FA 开时应明显高于关；差距过小说明内核未命中 |
| 困惑度一致性 | 同一语料跑 `llama-perplexity -fa auto/0` | perplexity 必须一致；差异意味着 kernel 损坏或路径不正确 |

针对三块卡的建议重点：

- **RX 6700 XT**：重点关注 short-prompt wide tile 阈值、Q5_K matvec grid、以及 `llama-bench` 的 `probed SIMD-group width`；对照 radeon-rx.md 中 112 token floor 的区间。
- **双 RX 6900 XT/eGPU**：优先区分 pair/group；先用 Layer split 确保容量叠加，再小批量测 Tensor split scratch 和 all-reduce 开销；观察 Thunderbolt PCIe 带宽是否成为 KV prefetch/DFlash fixed graph 上传瓶颈。
- **VEGA 64 / Vega II Duo**：确认内核属于 GCN 独立路径；验证 MXFP4、Q8_0、IQ/Q4 family 的生成加速；注意 Vega 的 decode efficiency 系数比默认 RDNA 低，所以不要只用名义带宽估算 t/s。

```mermaid
flowchart TD
    Probe["探测 GPU SIMG 宽度"] --> Correctness["运行 Flash Attention 算子集"]
    Correctness --> TurboSmoke["turbo4/turbo3 短期推理"]
    TurboSmoke --> SpeedCompare["FA auto vs FA off 吞吐量"]
    SpeedCompare --> Perplexity["两种模式的 perplexity 对比"]
    Perplexity --> Decide["一致才认为内核正确"]
```

**图示来源**
- [test-wave64-fa.sh:8-65](https://github.com/Bemly/toshllm/blob/main/scripts/test-wave64-fa.sh#L8-L65)
- [radeon-rx.md:12-92](https://github.com/Bemly/toshllm/blob/main/docs/performance/radeon-rx.md#L12-L92)
- [radeon-pro-vega.md:14-95](https://github.com/Bemly/toshllm/blob/main/docs/performance/radeon-pro-vega.md#L14-L95)

## 依赖关系分析

```mermaid
graph LR
    Hardware["Hardware.swift"] --> Server["Server.swift"]
    Classifier["GPUArchitectureClassifier.swift"] --> Server
    DFlash["Dflash* 三个文件"] --> Server
    MTP["MTPControl.swift"] --> Server
    Vision["VisionProjectorControl.swift"] --> Server
    Server --> Auto["AutoMemoryPlan.swift"]
    Server --> TestScripts["test-wave64-fa.sh"]
```

- **耦合点**：
  - `Server.swift` 依赖 `availableGPUs()` 返回的 VRAM、integration、external、BF16、peerGroupID；
  - Flash Attention 路由既受 kvTypeK/vType 影响，也受 `effectiveFaAmd` 与 benchmark/setting 选择影响；
  - DFlash 内存决策依赖 `ModelSpec.fileGB/layers/expertGB/lazyGB`、KV geometry 与 `DflashPolicy`；
  - Multi-GPU split-mode 会同时影响 memory estimation、engine args 和 scratch buffer。

- **潜在循环依赖**：当前文件中未见直接 import 循环；但 UI 层通过 SwiftUI `@EnvironmentObject` 共享 `Localizer` 与 `ServerController`，属于松耦合通信而不是编译依赖。

**章节来源**
- [Server.swift:296-608](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L296-L608)
- [Hardware.swift:269-487](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L269-L487)

## 性能考量
- **命名带宽不等于真实解码带宽**：`bandwidthGBs` 只是卡级标称值，`decodeEfficiency` 对 Vega/老 GCN 系列乘以约 0.27 的系数，使 t/s 预测更接近实际；
- **KV 缓存大小敏感**：`ModelSpec.kvBytesPerToken` 会优先读取 GGUF geometry，避免多 head / GQA 模型低估 KV 空间从而撑爆驱动缓存；
- **Tensor split 的 scratch 放大**：当多 GPU 使用 tensor split 时，每设备和 butterfly step 都要保留中间矩阵；Layer split 更适合顺序利用多卡总容量；
- **DFlash 的固定 overhead**：草稿模型的 target-linked compute graph 即使权重不在 VRAM，也可能消耗显存和 KV；因此 planner 保守地把它计入 budget；
- **eGPU PCIe 传输**：即使 Metal 看到多 GPU，eGPU 通常仍经 Thunderbolt PCIe 总线连接；PCIe 抖动会放大 Prefill、KV persistence、DFlash graph/KV copy 的成本，需配合较小 ubatch 和合适的 FA 开关观察 timeline。

**章节来源**
- [Hardware.swift:201-487](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/Hardware.swift#L201-L487)
- [radeon-rx.md:71-125](https://github.com/Bemly/toshllm/blob/main/docs/performance/radeon-rx.md#L71-L125)
- [radeon-pro-vega.md:58-110](https://github.com/Bemly/toshllm/blob/main/docs/performance/radeon-pro-vega.md#L58-L110)

## 故障排查指南

| 现象 | 优先检查 | 定位方法 |
|---|---|---|
| Flash Attention 生效但速度不如预期 | `TOSH_FA_AMD` 是否为 1；是否误用 standard FA 在 GPU | 查看 `backend / Flash Attention` 标签；用 `test-wave64-fa.sh` 对比 fa auto/fa off 的 tg |
| 量化 KV values 很慢 | 是否关掉 AMD kernel 但 value 仍然量化 | 设置 value 类型为 f16；或打开 AMD kernel；查看 `kvTypeK/v` 与 FA 开关的交互提示 |
| 双 GPU 容量够却 OOM | 是否选了 tensor split；是否触发 reduction scratch | 临时切换到 layer split 测试；看 `AutoMemoryText` 的 reason 和 projected vram |
| eGPU 偶尔掉帧 | PCIe 传输峰值、DFlash fixed graph 拷贝 | Activity Monitor 跟踪 app GPU Memory；Metal System Trace 查看 blit/copy 事件 |
| AMD card 被归类错误或未加载新 kernel | 设备名是否包含预期数字段 | 打印 `name`、`peerGroupID`、`isExternal`；用 `probe` 脚本辅助查看 peer index/count |
| DFlash 总是 off | VRAM reserve 太高、draft layers 太小、budget 不足 | 查看 DFlash 接受率、`fractions >= 0.95` 次数，或降低 reserve |

常用工具建议：
- **vm_stat**：观察系统级 page activity 和 swap 压力，适用于长时间长上下文聊天中排查 RAM 不足。
- **pidinfo**：观察进程驻留页、文件映射和磁盘 IO，适合验证 conversation KV cache 是否落盘或反复回放。
- **Activity Monitor → Memory**：确认 process GPU Memory 增长是否符合计划；突然跳升常对应 prefill、eGPU 拷贝或 OOM 重分配。
- **Metal System Trace**：优先查看 `MTLCommandQueue`、`copy`、`compute dispatch`、`buffer allocation`；如果 GPU idle 但 latency 高，往往不是 ALU 而是 PCIe 传输或调度等待。

**章节来源**
- [test-wave64-fa.sh:8-65](https://github.com/Bemly/toshllm/blob/main/scripts/test-wave64-fa.sh#L8-L65)
- [DflashPolicy.swift:6-15](https://github.com/Bemly/toshllm/blob/main/Sources/Hardware/DflashPolicy.swift#L6-L15)
- [Server.swift:2218-2218](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L2218-L2218)

## 结论
`toshllm` 的硬件抽象并非只读 `uname`：它将 CPU、物理内存、Metal GPU、eGPU、Peer Group 和 VRAM 聚合为可供 UI 和服务启动层使用的结构化信息；再通过 `GPUArchitectureClassifier` 区分 Apple Silicon、GCN/Vega、RDNA、Radeon Pro、Tesla、Intel Arc 等平台族裔。

在 AMD dGPU 上调优的核心原则是：**先选内核，再看带宽**。首选 AMD Metal Flash Attention 以保证量化 KV 与长 prompt 路径停留在 GPU；随后用 `AutoMemoryPlan` 校准动态 MoE 和 KV cache 预算，用 layer split 或 tensor split 控制 multi-GPU 行为；最后用 `DflashMemoryPlanner` 防止 speculative decoding 的 fixed graph/KV 过度抢占 VRAM。

对于 RX 6700 XT、双 RX 6900 XT/eGPU 和 VEGA 64，建议复用 `test-wave64-fa.sh` 的正确性与困惑度基线，并用 Activity Monitor 和 Metal System Trace 把“ALU 慢”和“PCIe 慢”分开定位。这样既能得到可比基准，又能为后续内核或调度调整提供证据。