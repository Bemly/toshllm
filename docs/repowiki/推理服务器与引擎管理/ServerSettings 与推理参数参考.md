# ServerSettings 与推理参数参考

**本文引用的文件**

**本文引用的文件**
- [Sources/Servers/Server.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift)
- [Sources/Servers/AutoMemoryPlan.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift)

## 目录
1. [引言](#引言)
2. [项目结构与定位](#项目结构与定位)
3. [核心结构体总览](#核心结构体总览)
4. [架构总图](#架构总图)
5. [参数分类权威参考](#参数分类权威参考)
6. [显存规划与自动推断](#显存规划与自动推断)
7. [网络、会话与会话持久化](#网络会话与会话持久化)
8. [并行与多卡拆分](#并行与多卡拆分)
9. [Draft 模型与 Speculative Decoding、DFlash Draft](#draft-模型与-speculative-decodingdflash-draft)
10. [调试、遥测与日志](#调试遥测与日志)
11. [GGUF 元数据兼容性](#gguf-元数据兼容性)
12. [常见性能陷阱与排查](#常见性能陷阱与排查)
13. [推荐组合：Intel Mac + AMD RX 系列显卡](#推荐组合intel-mac--amd-rx-系列显卡)
14. [调优决策树](#调优决策树)
15. [JSONL 导出指南](#jsonl-导出指南)
16. [结论](#结论)

## 引言
本文件以 `Sources/Servers/Server.swift` 中的 `ServerSettings` 为主要权威依据，结合 `Sources/Servers/AutoMemoryPlan.swift`，把该结构体的数百个字段归纳成可操作的分类文档。目标是帮助读者按“影响面”理解参数：哪些管显存、哪些管 CPU/GPU 负载、哪些只是控制启动命令或运行时行为，以及它们之间的约束关系。

为避免纯枚举导致不可读，本参考不再逐行罗列所有 JSON 键名，而是按“基础模型配置、后端加速参数、MoE 与并行模式、显存相关项、语音输入、网络与会话、Web UI、调试与基准测试、默认值与解析规则”等维度组织；每个关键字段都说明默认语义、资源影响、限制条件和常见性能陷阱。

## 项目结构与定位
`ServerSettings` 是一个集中描述本地推理服务配置的 Swift 结构体，其职责是：
- 保存用户选择的模型路径、端口、线程数、上下文长度、GPU offload 方式等。
- 根据当前设备、可用 GPU、模型 GGUF 元数据和是否启用 MoE / 多卡拆分，推导实际要传给底层 `llama-server` 的命令行参数和环境变量。
- 同时维护 Web UI、路由模式、KV Cache 持久化、Speculative Decoding / DFlash Draft、工具调用等非生成式功能开关。
- 暴露可用于 llama-bench 的参数与环境，并把 Auto Memory Plan 的选择结果应用到 benchmark 和运行时。

```mermaid
flowchart TD
    A["用户设置<br/>UserDefaults/AppStorage"] --> B["ServerSettings.fromDefaults()"]
    B --> C{"是否路由模式？"}
    C -->|是| D["routerArguments 构建 INI 并启动"]
    C -->|否| E["arguments 构造 llama-server 参数"]
    E --> F{"是否使用 Auto Memory Plan？"}
    F -->|是| G["AutoMemoryPlan.preview(...)"]
    F -->|否| H["手动 ngl/ctx/ubatch/threads"]
    E --> I["environment 注入 GPU/VRAM/MoE/DFlash 环境变量"]
    G --> J["plan 写入计划文件"]
    I --> K["启动引擎进程"]
```

**图示来源**
- [Sources/Servers/Server.swift:520-700](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L520-L700)
- [Sources/Servers/AutoMemoryPlan.swift:1-80](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L80)

**章节来源**
- [Sources/Servers/Server.swift:1-200](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1-L200)
- [Sources/Servers/AutoMemoryPlan.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L120)

## 核心结构体总览
`ServerSettings` 可被粗略分成以下子对象和方法：
- **配置字段**：例如 `modelPath`、`port`、`ngl`、`ctx`、`threads`、`flashAttn`、`vramReserveMB`、`gpuIndex`、`splitMode` 等。
- **计算属性**：例如 `effectiveSplitMode`、`effectiveSplitGroupSize`、`effectiveUbatch`、`isSplitting`、`visionLoaded`、`kvNeedsFlashAttention` 等。
- **参数构造器**：`arguments`、`benchmarkArguments`、`chatUIArgs`、`extraUIMountArgs`、`routerPresetINI`、`routerArguments`。
- **环境构造器**：`environment`，负责写入 Metal、MoE、Tensor Group、MIOU head mirror、Auto KV mode 等环境变量。
- **GGUF/元数据辅助方法**：例如 `contextChoices`、`kvTypeChoices`、`modelSupportsTurboKV`、`modelUsesMLA`、`layerBalancedTensorSplit`、`routerCtx`。
- **默认解析器**：`fromDefaults()`，统一从应用持久化中读取并赋默认值。

```mermaid
classDiagram
    class ServerSettings {
        +String modelPath
        +Int port
        +Int ngl
        +Int ctx
        +Int threads
        +String flashAttn
        +Bool dynamicMoeEnabled
        +String splitMode
        +Bool multiGPU
        +Bool routerMode
        +Bool persistCache
        +Bool faAmd
        +String cacheTypeK
        +String cacheTypeV
        +arguments() [String]
        +environment() [String:String]
        +benchmarkArguments() [String]
        +effectiveSplitMode String
        +effectiveUbatch Int?
        +usesAutoPlan Bool
    }

    class AutoMemoryPlan {
        +String mode
        +String state
        +Int ubatch
        +Int ncmoe
        +Double reserveMib
        +preview(settings) AutoMemoryPlan?
    }

    ServerSettings --> AutoMemoryPlan : "使用计划构建参数/环境"
```

**图示来源**
- [Sources/Servers/Server.swift:400-700](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L400-L700)
- [Sources/Servers/AutoMemoryPlan.swift:1-80](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L80)

**章节来源**
- [Sources/Servers/Server.swift:400-765](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L400-L765)
- [Sources/Servers/AutoMemoryPlan.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L120)

## 架构总图
下图展示了 `ServerSettings` 如何与底层引擎、Metal 后端、Auto Memory Plan 和外部组件交互。注意图中箭头方向体现的是“服务端启动阶段”的控制流，而非单次 Token 生成流程。

```mermaid
sequenceDiagram
    participant App as "应用层<br/>ServerSettings"
    participant Plan as "AutoMemoryPlan"
    participant Engine as "llama-server / 后端引擎"
    participant GPU as "Metal/AAMD 设备"
    participant Disk as "KV Slot 存储"

    App->>App: fromDefaults()
    App->>Plan: preview(settings)
    Plan-->>App: plan.mode/ubatch/kv/ncmoe
    App->>App: arguments + environment
    App->>Engine: 启动进程
    Engine->>GPU: 加载权重、分配 KV、执行注意力
    Engine->>Disk: 可选 slot-save-path 持久化
    Engine-->>App: metrics/KV/RAM/VRAM 运行数据
```

**图示来源**
- [Sources/Servers/Server.swift:500-765](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L500-L765)
- [Sources/Servers/AutoMemoryPlan.swift:80-170](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L80-L170)

## 参数分类权威参考

### 一、基础模型与通用推理
这些参数决定“加载哪个模型、用多少上下文、线程数、offload 策略”。

| 字段 | 默认语义 | 主要影响 | 限制与注意事项 |
|---|---|---|---|
| `serverBinary` | 优先应用 bundle 内 `bin/llama-server`；否则回退开发路径 | 决定启动哪套引擎二进制 | “bundled/custom” 由 `engineKind` 解析；自定义路径不会自动验证。 |
| `modelPath` | 空字符串，由用户设置 | GGUF 路径、模型大小、MMProjector、MTP 能力探测均依赖它 | 缺失则无法正确生成 KV choices、Turbo KV、Draft MTP 等信息。 |
| `port` | `8080` | HTTP API/Web UI 端口 | 多实例必须不同；slot KV 目录按端口区分。 |
| `ngl` | `99` | `-ngl` 层 offload；负数或非负数有差别 | 非负时直接传数字；负数且未手工选择 Full GPU 时为 auto。 |
| `ctx` | `16384` | `-c` 上下文长度 | Auto Mode 下会被 Auto Memory Plan 覆盖；路由模式会按 VRAM 预算降半。 |
| `threads` | `6` | `-t` 推理线程数 | Intel Mac + 高核 CPU 可适当提升；CPU offload 时过多线程会增加 CPU RAM 带宽压力。 |
| `flashAttn` | `"auto"` | `-fa`；Quantized KV 可能强制为 on | AMD Metal Flash-Attention 由 `TOSH_FA_AMD` 配合；量化 KV 需要 FA。 |
| `noMmap` / `mlock` | true/false | `--load-mode none/mlock/mmap+mlock` | 两者共同决定加载模式；专家在 CPU 时对预填充速度影响明显。 |
| `jinja` | true | `--jinja` | MMProj / Tools / reasoning-preserve false 通常需要 Jinja。 |
| `cacheRAM` | `2048` MiB | `--cache-ram` 宿主 RAM prompt 缓存上限 | 过小容易换出；过大可能在大量对话时推大模型进入 swap。 |

典型风险：
- `ctx` 过大时 KV Cache OOM，尤其搭配 `n-cpu-moe`、Vision Projector 或多 slot。
- `noMmap=true` + `mlock=false` 对大型模型可能换页频繁。
- `flashAttn=on` 但硬件或驱动不支持 AMD Flash Attention kernel，会退化到 CPU。

**章节来源**
- [Sources/Servers/Server.swift:530-765](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L530-L765)

### 二、llama.cpp 后端参数：线程、批大小、Micro-batch、Flash Attention
`ServerSettings.arguments` 中把 `threads`、`-b/--batch-size`、`--ubatch-size`、`-fa` 转为 CLI。

| 字段 | 默认语义 | CPU/GPU/VRAM 影响 | 条件性 |
|---|---|---|---|
| `threads` | 6 | CPU 计算吞吐；过低拖慢 prefill 和 decode。 | 通用。 |
| `ubatch` | 0 | Micro-batch；对 MoE 预热很重要，但对 dense 模型可能更慢。 | 仅当 `effectiveUbatch` 有效时才传入 backend。 |
| `flashAttn` | `"auto"`；量化 KV 强制开启 FA | 现代 GPU 上加速 attention；不受支持时会回退。 | Quantized KV → FA on；否则走 `effectiveFaAmd`。 |
| `faAmd` | true | 设置 `TOSH_FA_AMD=1` | AMD Metal FA；Apple Silicon 上由其他逻辑控制。 |

重要细节：
- `effectiveUbatch` 只在启用了路由模式，或者检测到 MoE 模型且显式设置了 `ubatch > 0` 时生效。
- Micro-batch 增大会线性增加临时 VRAM，官方注释提到约每 512 tokens 增加 ~0.5 GiB（取决于模型）。
- 如果禁用 Auto Plan，`ubatch` 也会作为 `--batch-size` 传入后端。

**章节来源**
- [Sources/Servers/Server.swift:260-330](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L260-L330)
- [Sources/Servers/Server.swift:680-765](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L680-L765)

### 三、MoE 与并行模式：split-mode、tensor-parallelism、expert-tile、fused-expert
这部分参数控制 MoE expert 布局和跨卡分割。

| 字段 | 含义 | 资源影响 | 前置条件 / 兼容约束 |
|---|---|---|---|
| `dynamicMoeEnabled` | 启用 Dynamic MoE 记忆规划 | 允许 engine 动态放置少用 expert 到 RAM/磁盘，保留更多 VRAM 给上下文。 | 需 isMoE；且不在路由模式、不在多卡拆分。 |
| `executionMode` | `"auto"` / `"dmoe"` 等 | Auto 由 engine 选 dmoe/bounded/legacy_offload/full_gpu。 | Auto 下还会注入 `TOSH_AUTO_*`。 |
| `ncmoe` | `n-cpu-moe` 专家层数 | CPU expert offload；减少单卡 VRAM 占用，但 prefill/upload 成本上升。 | 与 Multi-GPU layer-split 一起时要做 `layerBalancedTensorSplit`。 |
| `prefetchExperts` | 预取专家 / 不重排 | 设置 `GGML_SCHED_PREFETCH_EXPERTS=1`、`GGML_CPU_NO_REPACK=1`。 | 超过召回 cliff 后可能崩溃卡顿；代码内部已做防御判断。 |
| `splitMode` | `"layer"` / `"tensor"` | Layer：每卡整层；Tensor：张量切分，有 allreduce。 | Tensor 要求模型可拆分且具备对应 GGUF flags。 |
| `multiGPU` | 尝试多卡全部分割 | 通过环境变量选择 2+ 物理 GPU。 | 集成 iGPU 不计入离散卡选择。 |
| `multiGPUCount` | 多卡数量 | 越大 prefill 越快、同步越多；越小生成越快。 | 至少 2 卡，且受离散卡总数限制。 |
| `splitGroupSize` | tensor group 大小 | 小群可减少跨卡等待。 | 必须在 `effectiveSplitMode == "tensor"` 且能整除设备数。 |
| `mgpuEvents` | 共享事件跨卡激活交换 | Tensor split 下显著提升生成速度。 | Layer split 下无作用。 |
| `mgpuPeer` | 同 peer group 下 die-to-die 拷贝 | Infinity Fabric Link 上提升预填充。 | 仅限 tensor split + peer group + events。 |

关键实现点：
- `effectiveSplitMode` 不是简单原样传递，而会根据模型张量切分限制降级为 `"layer"`。
- `layerBalancedTensorSplit` 会为带 `n-cpu-moe` 的多卡 layer split 做加权分层，避免最后一块 GPU 只承担全部 experts。
- Tensor group 仅在满足 `group size ∈ (1, N)` 且整除 N 时生效，并额外设置 `TOSH_MTL_QUEUE_DEPTH=256`。

**章节来源**
- [Sources/Servers/Server.swift:160-250](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L160-L250)
- [Sources/Servers/Server.swift:480-570](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L480-L570)

### 四、Draft 模型与 Speculative Decoding、DFlash Draft
当前源码中没有名为 `speculate_model` 或 `draft_n` 的直接字段。Speculative Decoding 主要通过三种路径构造：

1. **DFlash Draft（首选）**：若找到匹配的 DFlash draft，则使用 `draft-dflash`，同时设置 draft KV 类型为 `q8_0`。
2. **内置或下载 MTP draft**：若模型支持或已有 draft 文件，则使用 `draft-mtp`。
3. **仅启用 spec-type**：若模型自带 MTP 但无外部 draft，仍会设置 `spec-type=draft-mtp`。

| 概念 | 实际表现 | 资源影响 |
|---|---|---|
| “draft 模型” | 通过 `-md` 或 INI `model-draft` 指定 | 增大整体内存占用，尤其是 KV。 |
| “draft 层数” | `-ngld` / `gpu-layers-draft` | 越大 draft 速度越快但占更多 VRAM。 |
| “speculative width / draft_n” | 由 `mtpDraftWidthArgs`、`mtpDraftWidth`、`spec-draft-n-max` 间接控制 | 源码未暴露 `draft_n` 字段；宽度由模型能力与 GPU 架构推断。 |
| DFlash KV 压缩 | `cache-type-k-draft = q8_0`、`cache-type-v-draft = q8_0` | 显著降低 draft KV 在高上下文时的翻倍放大效应。 |
| 头部 Mirror | `TOSH_MIRROR_OUTPUT_HEAD=1` | Tensor split + DFlash 时保持输出头完整，防止 abort。 |

注意：
- Draft 仅在使用 Auto Plan 或计划模式为 `full_gpu` 时允许启动；Dynamic MoE 本身已经按上下文规划显存，不依赖独立 draft 模型。
- DFlash draft 在 tensor-split 场景下会把输出头镜像到每张卡；这不是普通 tensor TP 标准用法，而是针对 DFlash 的特判。

**章节来源**
- [Sources/Servers/Server.swift:600-700](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L600-L700)

### 五、KV Cache、RoPE 风格、Vocab、Persister、KV Quantization、TokEmbeddingQuant、LoRA Context
`ServerSettings` 中与 KV / Persister 最相关的字段如下：

| 字段 | 说明 | 影响 |
|---|---|---|
| `cacheTypeK` | KV-K 类型，如 `f16`、`q8_0`、`q4_0`、`turbo4`、`turbo3` 等 | 直接影响 context KV 显存。量化 KV 会强制 FA。 |
| `cacheTypeV` | KV-V 类型 | 同上；V 类型更重要，因为 attention V 矩阵通常更大。 |
| `separateKV` | 多 slot 时是否分别分配 context pool | 提高并发响应速度，但单个会话不能超出各自池。 |
| `persistCache` | 是否写 KV slot 文件 | 启用需要 AMD Flash Attention；没有 FA 时 V cache 转置恢复非常慢。 |
| `cacheReuse` | 复用 prompt 中间分支的 KV chunk | 快但近似；无 vision 模型时默认启用。 |
| `imageMaxTokens` | 图片 token 上限 | 视觉 encoder attention 随 token 平方增长，下调可防止视觉编码器 OOM。 |
| `loadVision` | 是否加载视觉 projector | 关闭可让视觉模型的文本路径少占 VRAM。 |
| 其他量化术语 | 源码未直接出现 `tokEmbeddingQuant`、`lora-context` 字段 | 若需要，应作为 custom extraArgs 或扩展字段接入；不应假定其存在于 `ServerSettings`。 |

约束：
- KV Turbo KV（`turbo4`、`turbo3`）需要模型 GGUF 的 attention key/value length 适配特定对齐尺寸，代码通过 `modelSupportsTurboKV` 检测。
- `kvNeedsFlashAttention` 只要 Auto Plan、或 K/V 任一非 f16，就认为需要 FA；这会影响 FA AMD kernel 的选择。

**章节来源**
- [Sources/Servers/Server.swift:220-330](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L220-L330)
- [Sources/Servers/Server.swift:830-900](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L830-L900)

### 六、音频 / 语音输入
当前 `ServerSettings` 本身不含 `whisper_model`、`speech_lang`、`voice_input_mode` 等字段。语音转写主要由 Audio/Speech 子系统处理，但服务器进程的环境会通过 `VideoRuntimeAvailability.augmentedPath` 补充 ffmpeg/ffprobe 的 PATH，使后端能通过视频管道解码媒体。

| 能力 | 在 `ServerSettings` 中的存在形式 | 建议 |
|---|---|---|
| whisper 模型 | 不属于 `ServerSettings` | 在语音/转录偏好中配置；不要强行编入 Server Settings JSON。 |
| speech language | 不属于 `ServerSettings` | 由 `SpeechLanguage` / 录音/转写界面控制。 |
| voice input mode | 不属于 `ServerSettings` | 由语音模块管理。 |
| 媒体解码路径 | `environment` 中增强 PATH | 确保 Linux/远程环境中 ffmpeg/ffprobe 可达。 |

因此，“音频/语音输入”应被归类为“应用级能力”，而非 `ServerSettings` 核心字段；只有当未来引入专门的 server-side transcription 参数时才迁移进来。

**章节来源**
- [Sources/Servers/Server.swift:766-790](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L766-L790)
- [Sources/Audio/SpeechModelsSettingsSection.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Audio/SpeechModelsSettingsSection.swift)
- [Sources/Audio/SpeechLanguage.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Audio/SpeechLanguage.swift)

### 七、网络与会话
| 字段 | 默认 | 行为 |
|---|---|---|
| `apiKeyEnabled` | false | 启用后会传 API key 给后端；远程开启 tools 时更安全。 |
| `localNetworkDiscovery` | false | 监听 `0.0.0.0`；若开放 tools 且未启用 API key，会使用 `--allow-unauthenticated-tools`，仅用于局域网。 |
| `parallelSlots` | 1 | 请求槽位数；0 表示 engine 自行决定。 |
| `separateKV` | false | 多槽时每个槽独立上下文池。 |
| `cacheRAM` | 2048 MiB | 宿主 prompt 缓存上限。 |
| `cacheReuse` | true | 近似的 prompt 分支复用。 |
| `reasoningInline` | false | 将思考内容合入 `content`，适合忽略 `reasoning_content` 的外部客户端。 |
| `defaultReasoning` | `"model"` | 设置 request-level thinking 开关；也可为 off/low/medium/high。 |
| `defaultMaxTokens` | 默认继承 chat 的 max tokens，最低兜底 2048 | 外部请求若无自身 limit 时使用。 |

安全提示：
- 启用 LAN discovery + tools + 无 API key 会让本地网段无认证访问 server；生产隔离环境不建议这样用。

**章节来源**
- [Sources/Servers/Server.swift:530-700](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L530-L700)

### 八、Web UI 端口与内置页面
| 字段 | 作用 |
|---|---|
| `port` | llama-server 的 HTTP 端口。 |
| `chatUIPath` / `chatUIArgs` | 启动 bundled web-ui；若不存在则只挂载 `/kvmem`、`/monitor`、`/strata`。 |
| `extraUIMountArgs` | 挂载静态 UI 资源。 |
| `uiMcpProxy` | 传递给后端 `--ui-mcp-proxy`。 |

注意：这里并没有独立的“webui_port”字段。Web UI 与 API 共用同一个 `llama-server --port`，除非另起一个进程。

**章节来源**
- [Sources/Servers/Server.swift:930-1030](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L930-L1030)

### 九、调试、遥测与基准
| 字段/能力 | 用途 |
|---|---|
| `benchPP` / `benchTG` / `benchDepth` | llama-bench prompt/tokens/depth；会 clamp 到合理区间。 |
| `benchmarkPlan` | 在 Dynamic MoE 模式下代替手工参数构建 benchmark 命令。 |
| `metrics` | 启动时固定传入 `--metrics`，供诊断观察指标。 |
| `verbose_prompts` | `ServerSettings` 未定义此字段；如需打印原始 prompts，应使用日志系统或扩展 logging，而不是假定它存在。 |
| `specMTP` | 遗留字段，仅用于解码旧设置；现在是否使用 MTP 由模型能力自动判断。 |

**章节来源**
- [Sources/Servers/Server.swift:600-720](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L600-L720)
- [Sources/Servers/AutoMemoryPlan.swift:80-170](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L80-L170)

### 十、额外参数与自定义环境
`extraArgs` 采用混合语法：
- 大写名称键值对当作环境变量。
- 其余作为 CLI 参数追加。
- 模型专属 extra args 合并在最后，优先级更高。

典型用法示例（以文字描述）：
- 添加 AMD GCN/Vega wave64 safe-mode：在 extraArgs 中加入大写环境变量键。
- 向 llama.cpp 透传 `_OVERRIDE_KWARGS=key=val`：必须以大写开头才会被识别为 env。
- 透传 `--override-kv key=str:foo`：不带大写前缀，当作普通 CLI。

注意：
- 自定义环境变量最后覆盖框架设置的值，用户可以覆盖 `TOSH_FA_AMD`、`TOSH_MGPU_EVENTS` 等，但要自行承担兼容性风险。

**章节来源**
- [Sources/Servers/Server.swift:560-590](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L560-L590)
- [Sources/Servers/Server.swift:790-860](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L790-L860)

## 显存规划与自动推断

### Auto Memory Plan 的关键字段
`AutoMemoryPlan` 是由引擎生成的结构化规划，包含：

| 字段 | 含义 |
|---|---|
| `mode` | `full_gpu` / `dmoe` / `dmoe_bounded` / `legacy_offload` / unsupported 等。 |
| `state` | 人类可读的计划状态，比如 FULL_GPU_OPTIMAL、DMOE_CAPACITY_REQUIRED 等。 |
| `kv` | 选择的 KV 类型。 |
| `nCtx` | 最终可用的上下文长度。 |
| `ubatch` | 最终 micro-batch。 |
| `ncmoe` | 专家 offload 层数。 |
| `reserveMib` / `arenaMib` / `minArenaMib` | VRAM headroom、专家 arena、最小 arena。 |
| `projectedFreeMib` | 预估空闲 VRAM。 |
| `hostRequiredMib` | 所需宿主 RAM。 |
| `bankMib` | 专家 bank 大小。 |
| `candidates` | 候选方案，含 private/free/arena 字节。 |

### n-cpu-moe 的计算与平衡
`layerBalancedTensorSplit` 在以下条件触发：
- 启用多卡 splitting。
- effective split mode 是 layer。
- `ncmoe > 0`。

它会读取 GGUF 的 `expertBytesPerLayer` 与 `otherBytesPerLayer`，并按设备均衡 total weight bytes，而不是平均“层数量”。这使得前若干 expert 层可以被划分到第一张卡，避免最后一个设备只承接全部 expert layers。

### 上下文批大小推算
`effectiveUbatch` 的逻辑可以概括为：
1. 如果没有显式 `ubatch > 0`，则为 nil。
2. 如果是路由模式或模型是 MoE，才接受该 ubatch。
3. 否则忽略 ubatch。

在 Auto Plan 下，backend 批大小由 engine 自己选择；`ServerSettings.arguments` 只有在手动显式模式且不处于 Auto Plan 时才传入 `--batch-size`。

### 自动推断流程图
```mermaid
flowchart TD
    Start["开始"] --> CheckAuto{"是否启用 Dynamic MoE<br/>且非路由/非多卡拆分<br/>且模型是 MoE？"}
    CheckAuto -->|否| Manual["使用手动 ngl/ctx/threads/ubatch"]
    CheckAuto -->|是| Preview["AutoMemoryPlan.preview(...)"]
    Preview --> Mode{"mode 是 full_gpu/dmoe/bounded/legacy_offload？"}
    Mode -->|full_gpu| AllOnGPU["模型与上下文放入 GPU"]
    Mode -->|dmoe/bounded| ExpertBank["专家 bank 使用 VRAM/RAM 混合"]
    Mode -->|legacy_offload| NCMoE["按 ncmoe 放专家到 CPU"]
    AllOnGPU --> Args["构造 arguments/environment"]
    ExpertBank --> Args
    NCMoE --> Args
```

**图示来源**
- [Sources/Servers/AutoMemoryPlan.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L120)
- [Sources/Servers/Server.swift:720-860](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L720-L860)
- [Sources/Servers/Server.swift:140-250](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L140-L250)

**章节来源**
- [Sources/Servers/AutoMemoryPlan.swift:1-170](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L170)
- [Sources/Servers/Server.swift:140-330](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L140-L330)

## 网络、会话与会话持久化
`ServerSettings` 提供的 Web/UI / 聊天接口相关能力集中在：
- `port`：唯一进程端口。
- `chatUIArgs`：启动内置网页版。
- `extraUIMountArgs`：挂载 `/kvmem`、`/monitor`、`/strata`。
- `persistCache`：是否写 KV slot 文件。
- `slotCacheDir(port)`：按端口命名空间存储 KV slot。
- `primarySlotCacheDir`：主服务器的 slot 目录。

KV slot 的文件命名签名还考虑了：
- K 缓存类型。
- V 缓存类型。
- Vision 是否加载。
这保证“相同 KV 布局才能恢复”，不同类型变化会产生冷预填充。

对于路由模式，每个模型会在 INI 里获得独立 `slot-save-path/<alias>` 子目录。

**章节来源**
- [Sources/Servers/Server.swift:520-590](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L520-L590)
- [Sources/Servers/Server.swift:930-1030](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L930-L1030)

## 并行与多卡拆分
### 拆分设备集合
- 如果 `gpuList` 有 ≥ 2 项，则精确使用这些索引。
- 否则 `multiGPU=true` 时，从 Metal 设备列表中筛选非集成 iGPU，再取至少 2 台。
- `multiGPUCount=0` 表示尽可能使用全部可用离散卡。

### 环境变量映射
- `GGML_METAL_DEVICE_LIST`：显式 GPU 列表。
- `GGML_METAL_DEVICES`：多卡拆分数量。
- `GGML_METAL_DEVICE_INDEX`：单卡索引。
- `GGML_METAL_SHARED_BUFFERS_DISABLE`：禁用共享 buffer（eGPU 或强制私有关键区）。
- `TOSH_MGPU_PEER` / `TOSH_MGPU_EVENTS` / `TOSH_MGPU_TENSOR_GROUP` / `TOSH_MTL_QUEUE_DEPTH`。
- `TOSH_MIRROR_OUTPUT_HEAD`：DFlash + tensor split。

常见错误：
- 在 layer split 上开启 `TOSH_MGPU_PEER`：没有张量跨卡通信需求。
- 在多卡拆分上忘记开 `mgpuEvents`：tensor split 下缺少 event 优化会降低生成速度。
- `splitGroupSize` 不能整除设备数或等于 1 或 N：此时不会传入有效 group。

**章节来源**
- [Sources/Servers/Server.swift:120-220](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L120-L220)
- [Sources/Servers/Server.swift:800-860](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L800-L860)

## Draft 模型与 Speculative Decoding、DFlash Draft
由于源码没有直接的 `speculate_model`、`spec_draft_width`、`max_draft_tokens` 或 `draft_n` 字段，任何“外部 JSON 中包含这些字段但不被 `ServerSettings` 解析”的情况都不应被视为本版本的标准字段。当前实现使用的是：
- `--spec-type`
- `-md`（draft 模型）
- `-ngld`（draft 层）
- `cache-type-k-draft` / `cache-type-v-draft`
- `spec-draft-sampling`
- `spec-draft-n-max`（由模型能力与 GPU 架构推断）

因此，如果你正在维护 JSONL 导出格式，应把“Draft 能力”理解为“由模型与后端自动决定的一组 launch argument”，而不是某个稳定可编辑的用户字段。

**章节来源**
- [Sources/Servers/Server.swift:600-700](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L600-L700)

## 调试、遥测与日志
本结构体并非纯粹的 JSON 配置载体，而是“用户设置 + 运行时推导 + 引擎命令行”的中间层。因此它天然不适合被当成“纯 JSON schema”。

真正应该保留给导出的内容通常包括：
- 用户明确选择的值：`modelPath`、`port`、`threads`、`ngl`、`ctx`、`flashAttn`、`cacheTypeK`、`cacheTypeV`、`splitMode`、`multiGPU`、`persistCache`、`routerMode` 等。
- 不应用于恢复运行时状态的字段：`plannedMode`、`benchmarkPlan`、`isSplitting`、`effectiveSplitMode`、`effectiveSplitGroupSize`、`layerBalancedTensorSplit`、`selectedGPUArchitecture`、`arguments`、`environment` 等。
- 只读诊断信息应放入单独遥测对象，例如 KV slot path、实际进程 ID、plan runtime JSON。

**章节来源**
- [Sources/Servers/Server.swift:1000-1100](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L1000-L1100)
- [Sources/Servers/AutoMemoryPlan.swift:80-170](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L80-L170)

## GGUF 元数据兼容性
`ServerSettings` 多次依赖 GGUF metadata 来缩小或扩大可用选项范围：

| 场景 | GGUF 依赖 |
|---|---|
| 可选上下文长度 | `trainedContext`；无则按 1M 上限生成 4k~1M 的幂次选择。 |
| KV Turbo 类型支持 | `attention.key_length`、`attention.value_length`、`embedding_length`、`attention.head_count`。 |
| MLA 模型识别 | `attention.key_length_mla` / `attention.value_length_mla`。 |
| Large attention head dim | `attention.key_length > 256`。 |
| Tensor split limit | GGUF metadata 中的张量标志与 block count。 |
| Router 上下文降半 | 模型文件大小、weight GB、compute GB 与 kvPerToken。 |

这意味着：同一份 `ServerSettings.json` 在不同 GGUF 文件上可能得到不同的最佳 KV 类型、best ubatch、best ngl 或 fallback mode。

**章节来源**
- [Sources/Servers/Server.swift:830-950](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L830-L950)
- [Sources/Servers/Server.swift:380-430](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L380-L430)

## 常见性能陷阱与排查

| 现象 | 常见原因 | 处置建议 |
|---|---|---|
| 预填充很慢 | `ubatch=0` 且 MoE；每次上传专家成本分散到单个 token。 | 对 MoE 适当提升 `ubatch`；或改用 Auto Memory Plan。 |
| Decode OOM | `ctx` 太大 + KV 量化不够 + 多 slot。 | 降 ctx；改 `cacheTypeK/V` 为 q8_0；减少 parallel slots 或改用 unified KV。 |
| FA 不生效 | AMD Metal FA kernel 不启用或不支持。 | 检查 `TOSH_FA_AMD`、`faAmd`；量化 KV 必须开 FA。 |
| 多卡拆分卡住 | layer split 却期望 tensor allreduce；或未开 peer/events。 | 正确区分 split mode，tensor split 配合 events/peer。 |
| 外置 eGPU 掉速 | Thunderbolt 上反复 streaming weights。 | 启用 `forcePrivateBuffers`；或使用独占 GPU。 |
| Speculative decoding 失败 | output head 被 vocab 切分到多个 card，但 DFlash selector 需要整行。 | 设置 `TOSH_MIRROR_OUTPUT_HEAD=1`，或使用非 DFlash draft。 |
| KV slot 恢复失败 | KV 类型或 vision 状态改变。 | 清理旧 slot 目录；确认 K/V 类型一致。 |
| Auto Plan 报 UNSUPPORTED | VRAM/RAM 不足，或模型几何不被接受。 | 降 ctx、升 KV quantization、关闭 vision、减少 parallel slots。 |

**章节来源**
- [Sources/Servers/Server.swift:200-350](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L200-L350)
- [Sources/Servers/Server.swift:780-860](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L780-L860)
- [Sources/Servers/AutoMemoryPlan.swift:170-314](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L170-L314)

## 推荐组合：Intel Mac + AMD RX 系列显卡

注意：AMD RX 与 Apple Silicon 对 Flash Attention、Tensor Split、Dynamic MoE 的支持并不完全一样。下面组合面向“可运行的基线”，不代表所有 RX 型号都能达到相同吞吐量。

| 场景 | 推荐设置 | 理由 |
|---|---|---|
| 单卡 AMD RX，中等 VRAM | `dynamicMoeEnabled=false`，`ngl=-1`，`splitMode="layer"`，`threads≈CPU核心数`，`ctx=32768~65536`，`cacheRAM=2048~4096` | Auto offload 更安全；避免强行 tensor split。 |
| 双卡 AMD RX，较大显存 | `multiGPU=true`，`splitMode="tensor"`，`splitGroupSize` 尽量小，`mgpuEvents=true`，`mgpuPeer=true`，`threads` 不必过高 | Tensor split 提升吞吐，但需足够 VRAM 避免 allreduce 瓶颈。 |
| MoE 模型 | `dynamicMoeEnabled=true`，优先用 Auto Plan；若非 Auto 则可设 `ncmoe` 让部分 expert 留 CPU；避免过高的 `ubatch`。 | MoE 专家上 CPU 能缓解 VRAM，但会影响预填充。 |
| Intel Mac + AMD RX 的 FA 风险 | 默认 `faAmd=true`，但不要盲目设为 `on`；先跑 bench，失败则回退 auto/off。 | 某些驱动/架构对 FA kernel 不稳定。 |
| DFlash Draft | 先在 single-GPU Full GPU 验证，再考虑 tensor split；不要假设 `draft_n` 可直接编辑。 | Output head mirror 开销存在，且只对特定 draft 有效。 |

典型建议顺序：
1. 先用 Auto Plan 跑一次预览，看 `full_gpu`、`dmoe`、`legacy_offload` 哪一个可行。
2. 若 MOE 且显存紧张，优先使用 Auto Plan；手动设 `ncmoe` 仅用于微调。
3. 若多卡且有足够 VRAM，尝试 `splitMode=tensor`，并打开 `mgpuEvents`。
4. 最后再看 Draft / DFlash 是否值得。

[本节为实践建议汇总，不直接分析具体代码行]

## 调优决策树

```mermaid
flowchart TD
    S["开始调优"] --> P0{"是否需要多模型路由？"}
    P0 -->|是| R1["启用 routerMode<br/>避免修改 ncmoe/mmproj 到 ServerSettings"]
    P0 -->|否| P1{"是否为 MoE 模型？"}
    P1 -->|是| P2{"启用 Dynamic MoE？"}
    P2 -->|是| DMoe["运行 AutoMemoryPlan.preview()<br/>优先选 full_gpu 或 dmoe"]
    P2 -->|否| NCMoE["手动设置 n-cpu-moe<br/>并观察 ubatch/prefetch"]
    P1 -->|否| P3{"是否有多卡拆分需求？"}
    P3 -->|是| TP["splitMode=tensor<br/>设置 mgpuEvents/mgpuPeer<br/>谨慎选择 splitGroupSize"]
    P3 -->|否| Batch["调整 batch / ubatch / threads"]
    DMoe --> KV["调整 cacheTypeK/cacheTypeV<br/>必要时启用 Turbo4"]
    NCMoE --> KV
    TP --> KV
    KV --> Draft{"是否启用 speculative decoding？"}
    Draft -->|是| DraftCheck["先全卡 GPU 运行<br/>再试 tensor split + draft mirror"]
    Draft -->|否| End["压测与回归验证"]
    Batch --> Draft
```

**图示来源**
- [Sources/Servers/Server.swift:120-220](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L120-L220)
- [Sources/Servers/Server.swift:400-700](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L400-L700)
- [Sources/Servers/AutoMemoryPlan.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L1-L120)

## JSONL 导出指南

### 应保留的持久化字段
适合写入 JSONL 的字段应反映“用户意图”或“可重建配置的最小集”：
- 模型与接口：`serverBinary`、`modelPath`、`port`。
- 推理参数：`threads`、`ctx`、`ngl`、`flashAttn`、`cacheTypeK`、`cacheTypeV`、`cacheRAM`。
- 并行与拆分：`multiGPU`、`multiGPUCount`、`splitMode`、`splitGroupSize`、`gpuIndex`、`gpuList`。
- MoE：`dynamicMoeEnabled`、`executionMode`、`ncmoe`、`prefetchExperts`。
- 视图与会话：`persistCache`、`cacheReuse`、`parallelSlots`、`separateKV`、`loadVision`、`imageMaxTokens`。
- 网络与安全：`apiKeyEnabled`、`localNetworkDiscovery`、`extraArgs`。
- 默认值来源：`defaultReasoning`、`defaultMaxTokens`。

### 不应直接序列化或仅用作调试的字段
- 运行时推导结果：`effectiveSplitMode`、`effectiveSplitGroupSize`、`effectiveUbatch`、`isSplitting`、`tensorSplitDowngraded`、`visionLoaded`、`usesAutoPlan`。
- 命令行与计划文件：`arguments`、`benchmarkArguments`、`environment`、`plannedMode`、`benchmarkPlan`。
- 动态结构：`layerBalancedTensorSplit`、`selectedGPUArchitecture`、`gpuLabel`。
- 内部常量或辅助键：`defaultTemplateKwargs`、`unauthenticatedToolsArguments(...)` 的结果。

### 示例：导出记录（文字说明）
一条完整的 JSONL 记录可以是如下结构的简化摘要（示例不包含真实数值）：
```json
{
  "export_version": 1,
  "client": "toshellm",
  "timestamp": "2026-11-30T12:00:00Z",
  "settings": {
    "modelPath": "...",
    "port": 8080,
    "threads": 6,
    "ctx": 16384,
    "ngl": -1,
    "flashAttn": "auto",
    "cacheTypeK": "f16",
    "cacheTypeV": "f16",
    "cacheRAM": 2048,
    "parallelSlots": 1,
    "separateKV": false,
    "multiGPU": false,
    "splitMode": "layer",
    "splitGroupSize": 0,
    "dynamicMoeEnabled": false,
    "executionMode": "auto",
    "ncmoe": 0,
    "persistCache": false,
    "cacheReuse": true,
    "loadVision": true,
    "imageMaxTokens": 0,
    "apiKeyEnabled": false,
    "localNetworkDiscovery": false,
    "routerMode": false,
    "extraArgs": ""
  },
  "run_context": {
    "plan_state": "UNSET",
    "plan_runtime_path": null,
    "plan_file_path": null,
    "actual_vram_mb": null,
    "actual_rss_mb": null
  }
}
```

其中 `plan_file_path` 指向 `plans/plan-{port}.json`，`plan_runtime_path` 指向对应的 `.runtime` 文件；真正的运行结果应由这些衍生文件解释，而不是重复塞进 `ServerSettings`。

**章节来源**
- [Sources/Servers/AutoMemoryPlan.swift:80-120](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/AutoMemoryPlan.swift#L80-L120)
- [Sources/Servers/Server.swift:980-1034](https://github.com/Bemly/toshllm/blob/main/Sources/Servers/Server.swift#L980-L1034)

## 结论
`ServerSettings` 不仅是 JSON 映射，更是一个“参数翻译层”：它在保存用户意图的同时，主动根据 GGUF 元数据、Metal 设备、MoE 模型和 Auto Memory Plan 决定最终的 `llama-server` 启动方式。

使用时请遵守以下原则：
- 优先阅读 `arguments` 和 `environment` 的实际产物，不要只看字面 JSON。
- 调整顺序应为：先确定是否拆分与拆分模式，再设 tensor-group/n-cpu-moe，然后调 batch/ubatch，最后才考虑 speculative draft。
- 在 Intel Mac + AMD RX 环境下，谨慎对待 Flash Attention、Tensor Split 和 Dynamic MoE；始终用 Auto Memory Plan 和 llama-bench 验证。
- JSONL 导出应区分“用户配置”和“运行期结果”；后者应由 plan/runtime/metrics 文件承载，而不宜污染 `ServerSettings` 主结构。