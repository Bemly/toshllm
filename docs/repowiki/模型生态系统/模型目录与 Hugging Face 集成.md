# 模型目录与 Hugging Face 集成

**本文引用的文件**

**本文引用的文件 **
- [Catalog.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Catalog.swift)
- [HubEndpoint.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift)
- [Search.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift)
- [ModelsTab.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift)
- [ModelFamilyGroup.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelFamilyGroup.swift)
- [ModelPublishDate.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelPublishDate.swift)
- [GGUFFile.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift)
- [ModelName.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelName.swift)
- [Models.swift](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Models.swift)

## 目录
1. [引言](#引言)
2. [项目结构与职责划分](#项目结构与职责划分)
3. [核心组件](#核心组件)
4. [系统架构总览](#系统架构总览)
5. [关键组件详解](#关键组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与网络特性](#性能与网络特性)
8. [面向初学者的 Hugging Face 仓库说明](#面向初学者的-hugging-face-仓库说明)
9. [实际用例 walkthrough](#实际用例-walkthrough)
10. [故障排查与端到端调试](#故障排查与端到端调试)
11. [结论](#结论)

## 引言
本文围绕 ToshLLM 的“模型目录”与 Hugging Face 集成展开，重点解释四个角色：
- `Catalog`：提供本地预置、按硬件推荐的聚合视图，并用于文本/视觉/代码/MoE/推理能力的分类。
- `HubEndpoint`：封装基础地址、镜像解析、URL 改写和下载入口。
- `SearchStore`：实现 Hugging Face 上的关键词搜索、趋势排序、家族分组、发布时间线、分页限制以及分支级 GGUF 文件浏览。
- UI 层 `ModelsTab`：整合“推荐/浏览/我的模型”，并提供筛选、排序、量化版本定位等交互路径。

同时说明 ModelPublishDate 如何通过发布时间和 base_model 信息构造时间线；ModelName/ModelFamilyGroup 如何形成“家族树”；GGUFFile 如何处理分片和重复仓库告警。

## 项目结构与职责划分

```mermaid
graph TB
    UI["ModelsTab<br/>模型标签页"] --> Catalog["Catalog<br/>内置模型+硬件推荐"]
    UI --> Search["SearchStore<br/>Hugging Face 搜索与趋势"]
    Search --> Hub["HubEndpoint<br/>基础地址/镜像/下载"]
    Search --> GHF["GitHub/Fetch<br/>趋势与搜索结果"]
    Search --> Files["GGUFFile<br/>分片合并/项目文件过滤"]
    UI --> Family["ModelFamilyGroup<br/>按作者/家族分组"]
    UI --> DateNode["ModelPublishDate<br/>发布时间与 base_model 时间线"]
    UI --> Name["ModelName<br/>标题/量化/家族/能力标记"]
    UI --> Local["LocalModel/ModelStore<br/>本地扫描与下载"]
```

**图表来源**
- [ModelsTab.swift:1-60](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift#L1-L60)
- [Catalog.swift:8-185](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Catalog.swift#L8-L185)
- [Search.swift:12-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L1-L120)
- [HubEndpoint.swift:8-94](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift#L8-L94)
- [ModelFamilyGroup.swift:6-34](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelFamilyGroup.swift#L6-L34)
- [ModelPublishDate.swift:8-66](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelPublishDate.swift#L8-L66)
- [GGUFFile.swift:6-136](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift#L6-L136)
- [ModelName.swift:12-200](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelName.swift#L12-L200)

本目录以“用户任务”为组织单位：推荐浏览、Hugging Face 探索、本地模型管理。底层统一使用 `HubEndpoint` 访问 Hugging Face，并通过 `ModelName`/`GGUFFile` 把原始仓库结构转换成可理解的能力、大小、量化和文件组。

**章节来源**
- [ModelsTab.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift#L1-L120)
- [Catalog.swift:8-60](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Catalog.swift#L8-L60)

## 核心组件

### Catalog：模型聚合视图与分类
`Catalog.models` 是一个常量数组，每个元素代表一个可直接下载和运行的 GGUF 模型条目，包含名称、描述、Hugging Face 直达 URL 和 `ModelSpec` 元数据（参数量、层级数、是否 MoE、文件体积等）。该类型还提供：
- `isVision`：标记视觉多模态模型（例如带 mmproj 的视觉项目器）。
- `isMoE`：通过 `ModelSpec.isMoE` 表达混合专家架构。
- `isCoder`：通过文件名中是否含 “coder” 推断编程/Agent 用途。
- `spec(forLocal:)`：将已安装本地模型的名称映射到已知 catalog 条目，回填 KV 字节数和权重拆分信息。
- `recommendations(for:)`：根据当前硬件检测 VRAM/RAM，给出 Fast/Balanced/Quality/Coding 四选一推荐，并自动去重。

在 ModelsTab 的“推荐”页，系统还会用 `CatalogFilter` 对目录做前端分类：
- 全部
- 文本：非 vision
- 视觉：vision 模型
- 编程：isCoder
- MoE：isMoE
- 推理：名称或描述中含 reasoning/GPT-OSS 等语义判断

这意味着“分类器”并非严格调用独立模型，而是从 Catalog 元数据和 ModelName 中提取规则化标志，再组合成用户可见的分类界面。

**章节来源**
- [Catalog.swift:8-185](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Catalog.swift#L8-L185)
- [ModelsTab.swift:61-180](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift#L61-L180)

### HubEndpoint：Hugging Face 基础地址、认证与端点差异
`HubEndpoint` 负责把逻辑请求映射到真实网络地址，主要职责包括：
- 支持默认 `huggingface.co`、官方 mirror `hf-mirror.com`、用户自定义镜像。
- 设置优先级：选择项 > 环境变量 `HF_ENDPOINT` > 默认。
- 校验基础 URL：只接受 http/https，必须带 host，不能有 query/fragment，且不能是空 path 的 hub 域名。
- `resolve(url, base:)`：当目标指向 huggingface.co 时，替换 scheme/host/port/user/password/path prefix，从而透传到镜像。
- `canonical(url, base:)`：把 mirror 链接还原成 huggingface.co 形式，保证同名仓库产生一致 checksum、source 记录与更新检查。
- `data(from:)` 与 `data(for:)`：封装 `URLSession.shared.data`，前者直接改 URL，后者允许调用方传入 `URLRequest`（便于 Range 探测）。

注意：当前 `HubEndpoint` 没有硬编码 API token，也没有显式的重试与 rate limit 控制；它更偏向“通道路由”。认证相关通常由上层调用环境决定，例如镜像服务本身的访问机制、系统代理、网络栈行为，或者未来扩展的请求头注入。

**章节来源**
- [HubEndpoint.swift:8-94](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift#L8-L94)
- [Models.swift:42-49](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Models.swift#L42-L49)

### SearchStore：关键词搜索、趋势排序、分页与文件树
`SearchStore` 是 Explore 页面的主控制器，对外暴露的状态包括：
- `query`：搜索关键词
- `sort`：trend/download/likes/recent
- `results`：匹配的 repo 列表
- `files`：每个 repo 的 GGUF 文件缓存
- `visionRepos`：GGUF tree 中包含 `mmproj*` 的 repo
- `draftRepos`：DFlash/DSpark/MTP 兼容草稿
- `expanded`：当前展开的文件树
- `loadingTrending`/`searching`/`didSearch`/`headerMoE`/`headerSplit`：加载、并发探测与内存估计辅助状态

处理流程如下：

#### 趋势页面
1. 如果尚未加载，进入 `loadTrending(force:)`。
2. 优先使用用户选择的 `sort.apiValue` 调用 `/api/models?filter=gguf&sort=...&direction=-1&limit=requestLimit`。
3. 如果返回为空，回退到 downloads 排序，确保页面不空。
4. 结果经 `usable()` 过滤并截取前 20 个。

#### 关键词搜索
1. 输入框变化后执行 `search()`。
2. 构建 `/api/models?search=...&filter=gguf&sort=...&direction=-1&limit=requestLimit`。
3. 反序列化为 `[HFRepo]`，应用 `usable()`。
4. 清空上一次的文件树和展开项。

#### 排序与分页策略
- `HFSortOrder` 将 trending/downloads/likes/recent 翻译成 Hugging Face API 值：`trendingScore/downloads/likes/lastModified`。
- recent 模式为了提高阈值过滤效果，会把 `requestLimit` 提升到 100；其他排序为固定的 20。
- `usable()` 对 recent 进一步过滤：仅保留 download ≥ 500 的 repo，再从结果中取前 20 条。这起到“趋势指标过滤”的作用。

```mermaid
flowchart TD
    Start["用户在 Browse 页改变搜索/排序"] --> CheckRecent{"排序是否为最新发布？"}
    CheckRecent -->|是| SetRecentLimit["设置 requestLimit=100"]
    CheckRecent -->|否| SetNormalLimit["设置 requestLimit=20"]
    SetRecentLimit --> BuildURL["构建 /api/models?<search|filter|sort|direction|limit>"]
    SetNormalLimit --> BuildURL
    BuildURL --> Fetch["通过 HubEndpoint.data(from:) 获取 JSON"]
    Fetch --> Decode["解码为 HFRepo 数组"]
    Decode --> FilterRecent{"recent 模式？"}
    FilterRecent -->|是| MinDownloads["过滤 downloads < 500"]
    FilterRecent -->|否| KeepAll["保留所有结果"]
    MinDownloads --> Truncate["最多保留 20 条"]
    KeepAll --> Truncate
    Truncate --> Done["刷新 results + 清空文件树"]
```

**图表来源**
- [Search.swift:24-74](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L24-L74)
- [Search.swift:76-110](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L76-L110)
- [Search.swift:120-140](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L120-L140)

**章节来源**
- [Search.swift:8-140](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L8-L140)

### ModelFamilyGroup：按作者/家族分组展示
`ModelFamilyGroup` 主要用于本地模型分组：
- 以 `ModelName.forPath(path).family` 作为分组键。
- 同一 group 内的模型先按参数规模升序，再按文件大小、名称排序；没有显式参数标注的会沉底。
- 未知家族被归入 “Others”，并排在最后。
- 最终按 family 字典顺序排列。

因此，“家族树”并不是 Hugging Face 原生目录结构，而是应用根据文件名中的 model name、author、size 标签推导出的本地集合索引。它在模型选择器中帮助用户区分 Llama/Qwen/GLM 等不同厂商/架构系列。

**章节来源**
- [ModelFamilyGroup.swift:6-34](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelFamilyGroup.swift#L6-L34)
- [ModelName.swift:150-200](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelName.swift#L150-L200)

### ModelPublishDate：发布时间线与 base_model 引用
`ModelPublishDate` 读取单个 Hugging Face 模型的 `createdAt`，并根据 `base_model` 字段选择“更早的基础模型发布日期”，从而避免微调版/量化版把发布时间线推后。具体过程：
1. 调用 `/api/models/<repository>`。
2. 使用内部 `Info` 结构体解析 createdAt 和 cardData.base_model。
3. 若存在 base_model 且其创建时间早于自身，则以 base 的时间作为最终发布时间。
4. 使用 `actor Cache` 按 repository 维度做异步内部分配缓存。
5. 如果基仓库不存在、网络不可用或 HTTP 状态不是 200，则返回 nil。

这个组件与趋势排序、发布时间线和“重复仓库/quantized version”识别配合：量化仓库通常在基础仓库之后出现，而发布时间以基础模型为准能更好反映架构发布时间。

**章节来源**
- [ModelPublishDate.swift:8-66](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelPublishDate.swift#L8-L66)

### GGUFFile：分片模型、项目文件过滤与命名族派生
`GGUFFile` 负责解析 Hugging Face repo tree 中的 `.gguf` 文件：
- 忽略 projector(`mmproj`) 和 draft(DFlash/MTP)。
- 识别 `-NNNNN-of-NNNNN.gguf` 分片格式，要求 index 连续、total 一致、第一个为 primary。
- 将同组分片合并为 `GGUFModelFiles`，size 为各分片总和。
- 对本地磁盘也支持计算总大小。

这对重复仓库识别很重要：同一 repo 中出现多个同名但不同量化版本（Q4_K_M、Q6_K、Q8_0、MXFP4 等）或分片模型时，应用不会简单当成 N 个独立大模型，而是尽量合并为一个“完整模型实体”供 UI 展示。

**章节来源**
- [GGUFFile.swift:6-136](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift#L6-L136)

## 系统架构总览

```mermaid
classDiagram
    class Catalog {
        +models : [CatalogModel]
        +spec(forLocal)
        +recommendations(hw)
    }
    class CatalogModel {
        +name
        +detail(spanish)
        +urlString
        +spec
        +isVision
        +isMoE
        +isCoder
    }

    class SearchStore {
        +query
        +sort
        +results
        +files
        +visionRepos
        +draftRepos
        +loadTrending()
        +search()
        +toggleFiles(repo)
        +reload()
    }

    class HubEndpoint {
        +base(choice,custom,environment)
        +currentBase
        +validBase(text)
        +isHub(url)
        +resolve(url,base)
        +canonical(url,base)
        +data(from)
        +data(for)
    }

    class ModelFamilyGroup {
        +family
        +models
        +grouped(models)
    }

    class ModelPublishDate {
        +date
        +repository
        +fetch(repository)
    }

    class GGUFFile {
        +models(entries)
        +totalSize(path)
        +isProjector(path)
        +isDraft(path)
    }

    class ModelName {
        +title
        +quant
        +family
        +paramsB
        +forPath(path)
    }

    Catalog --> CatalogModel
    Catalog --> ModelSpec
    SearchStore --> HubEndpoint
    SearchStore --> GGUFFile
    ModelFamilyGroup --> ModelName
    ModelPublishDate --> HubEndpoint
    ModelName --> GGUFMetadata
```

**图表来源**
- [Catalog.swift:8-60](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Catalog.swift#L8-L60)
- [Search.swift:24-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L24-L120)
- [HubEndpoint.swift:8-94](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift#L8-L94)
- [ModelFamilyGroup.swift:6-34](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelFamilyGroup.swift#L6-L34)
- [ModelPublishDate.swift:8-66](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelPublishDate.swift#L8-L66)
- [GGUFFile.swift:6-136](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift#L6-L136)

## 关键组件详解

### Catalog 的分类逻辑
Catalog 的分类不是基于训练数据的 classifier，而是结构化标记加启发式规则的组合：

| 类别 | 判定方式 | 说明 |
| --- | --- | --- |
| 文本 | !isVision | CatalogModel 未标记为视觉 |
| 视觉 | isVision | 名称如 Gemma/Pixtral/Qwen3-VL 等 |
| 编程 | name 含 “coder” | 用于 Agent/代码场景 |
| MoE | spec.isMoE | Qwen3-A3B、Gemma-4-26B-A4B、GPT-OSS |
| 推理 | 名称含 GPT-OSS 或描述含 “reasoning” | 偏好长链思考类模型 |

此外，`spec(forLocal:)` 会将本地 GGUF 文件名匹配回 catalog 条目，从而复用推荐系统中的 size、参数、架构估计。

```mermaid
flowchart TD
    Input["CatalogModel"] --> VisionCheck{"isVision ?"}
    VisionCheck -->|是| Vision["视觉类别"]
    VisionCheck -->|否| Text["文本类别"]
    Input --> Coder{"name 含 coder ?"}
    Coder -->|是| Code["编程类别"]
    Coder -->|否| NonCode["非编程"]
    Input --> MoECheck{"spec.isMoE ?"}
    MoECheck -->|是| MoE["MoE 类别"]
    MoECheck -->|否| Dense["稠密模型"]
    Input --> ReasonCheck{"description/name 含 reasoning/GPT-OSS ?"}
    ReasonCheck -->|是| Reason["推理能力"]
    ReasonCheck -->|否| NormalReason["无明确推理标记"]
```

**图表来源**
- [Catalog.swift:8-60](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Catalog.swift#L8-L60)
- [ModelsTab.swift:94-118](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift#L94-L118)

**章节来源**
- [Catalog.swift:8-185](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Catalog.swift#L8-L185)
- [ModelsTab.swift:61-150](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift#L61-L150)

### HubEndpoint 请求链路
```mermaid
sequenceDiagram
    participant Client as "搜索/浏览组件"
    participant SE as "SearchStore"
    participant HE as "HubEndpoint"
    participant Net as "URLSession"
    participant HF as "Hugging Face"

    Client->>SE: 调用 loadTrending()/search()
    SE->>HE: data(from: models_api_url)
    HE->>HE: resolve(base, url)
    alt 使用镜像或自定义端点
        HE-->>Client: 返回新 URL
    else 直接使用 huggingface.co
        HE-->>Client: 保持原 URL
    end
    HE->>Net: shared.data(from)
    Net->>HF: GET /api/models?...
    HF-->>Net: JSON
    Net-->>HE: Data + Response
    HE-->>SE: (Data, URLResponse)
    SE->>SE: decode([HFRepo])
```

**图表来源**
- [Search.swift:60-110](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L60-L110)
- [HubEndpoint.swift:60-94](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift#L60-L94)

### 文件树与 DFlash/MoE 探测
展开 repo 后，SearchStore：
1. 拉取 `/api/models/<repo>/tree/main`。
2. 过滤所有 `.gguf` 项。
3. 检测是否含 mmproj；如果是则加入 visionRepos。
4. 将同组分片合并为 HFFile。
5. 使用 `probeHeaders` 并行探测每个文件的 GGUF 头，判断是否 MoE。
6. 对大于等于 8GB 的大 MoE 文件进一步读取 tensor table 片段，尝试解析权重拆分结构。
7. 针对 DFlash 草案：查找同名 repo 中满足 `dflash.target_layers` 的存在性，并结合 quantization 偏好 q8_0/q6/q4_k_m/q4。

这部分体现了搜索不只是静态结果，还做了后端能力探测。

**章节来源**
- [Search.swift:110-170](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L110-L170)
- [Search.swift:170-320](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L170-L320)
- [GGUFFile.swift:38-136](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift#L38-L136)

## 依赖关系分析

```mermaid
graph LR
    ModelsTab["ModelsTab"] --> Catalog["Catalog"]
    ModelsTab --> Search["SearchStore"]
    Search --> HubEndpoint["HubEndpoint"]
    Search --> GGUF["GGUFFile"]
    ModelsTab --> Name["ModelName"]
    ModelsTab --> Family["ModelFamilyGroup"]
    ModelsTab --> PublishDate["ModelPublishDate"]
    Search --> DownloadURL["downloadURL(...)<br/>resolve/main"]
```

耦合特点：
- UI 层依赖多个 domain 对象，承担展示和组织责任。
- `SearchStore` 是离 UI 最近的网络消费者，集中了 Hugging Face API 调用逻辑。
- `HubEndpoint` 是单一职责的通道层，隔离基础地址切换。
- `ModelName`/`GGUFFile` 负责“文件字符串 → 语义信息”的双向转换。
- 未发现 `SearchStore` 与 `Catalog` 的直接导入依赖；它们分别服务于推荐和远程浏览两个入口。

潜在循环依赖风险较低：目录结构中模块职责清晰，主要是单向消费。

**图表来源**
- [ModelsTab.swift:1-80](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift#L1-L80)
- [Search.swift:24-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L24-L120)
- [HubEndpoint.swift:8-94](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift#L8-L94)

**章节来源**
- [ModelsTab.swift:1-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelsTab.swift#L1-L120)
- [Search.swift:24-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L24-L120)

## 性能与网络特性

### 查询与分页
- 趋势/搜索结果一次请求获取 `requestLimit` 条数据。
- recent 模式额外增加采样量，以便按下载次数过滤后仍保留足够结果。
- 最大显示为 20 个 repo，适合桌面/macOS 窗口浏览；如需更多应扩展到服务端分页游标。

### 缓存策略
- `ModelPublishDate` 使用 `actor Cache` 保存 `(Date, repository)` 映射。
- `SearchStore.visionRepos`、`files`、`headerMoE`、`headerSplit`、`draftProbes` 都是内存级临时状态。
- 没有全局 Disk/NSCache 级别的 Hugging Face 查询缓存；频繁展开不同 repo 可能触发多次 tree/main 查询。

### 网络开销控制
- DFlash/MoE 探测使用 Range 请求读取有限字节范围，避免完整 GGUF 下载。
- 大型 MoE 拆分探测依次试探 1MB 和 32MB 头范围，减少带宽。
- 并行探测使用 `withTaskGroup`，提高吞吐但不无限并发。
- `HubEndpoint.data(for:)` 复用 `URLSession.shared`，HTTP/2 下共享连接。

### 可靠性与错误处理
当前代码在网络失败处大多使用 `try? await ...` 并静默降级：
- 趋势加载失败时会回退另一个排序。
- search 失败时会清空 results。
- 文件树读取失败时跳过。
- 头探测失败时使用 filename 启发式回退。
- `ModelPublishDate.info` 在非 200 状态时返回 nil。

这些设计让界面不至于因单次 Hugging Face 请求失败而崩溃，但也意味着开发者很难直接看到错误消息。

### Rate Limit 与 Token
当前实现没有显式的：
- 重试计数器
- 指数退避
- Hugging Face Token 注入
- 显式速率限制锁或并发限制器

因此在高并发展开多个 repo 或反复刷新 Browse 页时，可能遇到：
- 429 Too Many Requests
- 401 Unauthorized（如果需要鉴权的私有或 gated repo）
- 403 Forbidden（某些 gated model）
- 超时或 DNS 解析失败

**章节来源**
- [Search.swift:110-200](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L110-L200)
- [ModelPublishDate.swift:40-66](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelPublishDate.swift#L40-L66)
- [HubEndpoint.swift:60-94](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift#L60-L94)

## 面向初学者的 Hugging Face 仓库说明

### 仓库基本结构
- **模型文件**：大多数本地推理使用 GGUF 格式的权重文件，后缀 `.gguf`。
- **分片**：超大模型会被拆分成多个文件，命名通常为 `weight-00001-of-00005.gguf`、`00002-of-00005.gguf` 等。它们必须在同一个 repo 内组成完整模型。
- **README**：仓库根目录的 Markdown，描述模型用法、许可证、配置、安全信息等。
- **配置文件**：可能包括 `*.json`、`*.yaml`、`config.json`、tokenizer 文件和 tokenizer_vocabulary 等。
- **LICENSE**：许可证文件，表示模型是否能商用、是否需要署名、是否需要申请权限。
- **视觉项目器**：多模态视觉模型常带 `mmproj*.gguf` 文件，用来把图片投影进语言模型。
- **Quantization 变体**：同一个 model 可能有 Q4_K_M、Q6_K、Q8_0、MXFP4 等多个量化版本，体积和速度不同。

### ToshLLM 的理解方式
- 应用扫描 `.gguf`，忽略 projector 和 draft，再通过正则合并分片。
- 文件名中的量化格式（如 Q4_K_M、Q6_K、BF16、F16、MXFP4）会被 `ModelName` 解析出来，帮助用户在不同精度之间比较。
- 通过 author/family/size token 形成“家族树”，比如 Llama/Qwen/GLM/MoE 系列。

**章节来源**
- [GGUFFile.swift:6-136](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift#L6-L136)
- [ModelName.swift:12-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelName.swift#L12-L120)
- [Search.swift:110-150](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L110-L150)

## 实际用例 walkthrough

### 用例一：在 ModelsTab 中按 Family 筛选 Llama/Mixtral 系列
注意：当前代码的 ModelName 家族映射表中明确包含 Llama/Qwen/GLM 等家族，但没有固定 Mixtral 作为一个顶级 family 常量。Mixtral 通常会由其 author 或名称特征归入 GLM/Llama 以外的某个 maker 分组，或在 unknown families 中被放到 Others。

交互路径：
1. 打开 ModelsTab 的“推荐”或“我的模型”页。
2. 查看 `ModelFamilyGroup.grouped(models)` 分组后的家族列表。
3. 找到 Llama；如果 Mixtral 未被归类为单独 family，则需在其所属 maker 区块中查找，或检查 ModelName.family 映射表是否能识别 Mixtral。
4. 在模型列表中按参数规模排序：相同 family 内从小到大，便于评估设备可行性。

由于代码目前展示的是 ModelName 定义的 family，并不等同于 Hugging Face 官方 taxonomy，因此“按 Llama/Mixtral 系列”更准确的说法是“按作者/生成器命名的家族分组”。

**章节来源**
- [ModelFamilyGroup.swift:10-34](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelFamilyGroup.swift#L10-L34)
- [ModelName.swift:150-200](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelName.swift#L150-L200)

### 用例二：按最新发布排序
1. 在 Browse 页面选择排序为 “最新发布”。
2. `SearchStore.sort == .recent`。
3. `requestLimit=100`，然后 `usable()` 过滤 downloads < 500。
4. 最终最多显示 20 个最近发布且有下载量的 GGUF 模型。
5. 若结果为空，用户可切换到 Trending 或 Downloads，因为 recent 只是上游热门度较弱的发现入口。

**章节来源**
- [Search.swift:14-33](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L14-L33)
- [Search.swift:120-140](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L120-L140)

### 用例三：在多个同名 repo 中定位带 Q6_K 量化的具体分支
这里要区分两种情况：

#### 1）Browse 页（Hugging Face 远程）
1. 输入关键词，例如 Llama 或 Mixtral。
2. 结果可能是多个 repo，每个 repo 展开后可见其 `main` 分支 GGUF 文件列表。
3. 如果某个 repo 有多个量化版本，文件名里会有 Q4_K_M、Q6_K、Q8_0 等。
4. `SearchStore.toggleFiles(repo)` 会遍历 `/tree/main`，过滤 `.gguf` 文件，并按大小排序。
5. `ModelName` 可从文件名提取 quant，从而帮助识别 Q6_K。
6. 如果想确认量化是否正确，可点击 Hugging Face 链接查看 README 和 License。

#### 2）“我的模型”本地库
1. 应用扫描本地模型文件夹，忽略 mmproj 和 draft。
2. 将同名分片合并为一个模型。
3. `ModelName.forPath(name)` 解析出 title/quant/family/badges。
4. 若同一名字存在多个大小不同的本地 gguf，它们在本地库中以不同 `LocalModel.sizeBytes` 呈现。
5. 找到包含 Q6_K 的版本后，用户可以查看详情、复制或启动推理。

```mermaid
flowchart TD
    UserSearch["用户在 Browse 搜索"] --> Results["得到若干 GGUF repo"]
    Results --> Expand["点击展开某 repo 文件树"]
    Expand --> Files["加载 /tree/main 的 .gguf 列表"]
    Files --> Merge["GGUFFile 合并分片"]
    Merge --> QuantParse["ModelName 解析 Q6_K"]
    QuantParse --> Locate["用户选择 Q6_K 对应分支/下载 URL"]
```

**图表来源**
- [Search.swift:110-150](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L110-L150)
- [GGUFFile.swift:38-110](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift#L38-L110)
- [ModelName.swift:60-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelName.swift#L60-L120)

**章节来源**
- [Search.swift:110-150](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L110-L150)
- [GGUFFile.swift:38-110](https://github.com/Bemly/toshllm/blob/main/Sources/Models/GGUFFile.swift#L38-L110)
- [ModelName.swift:60-120](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelName.swift#L60-L120)

## 故障排查与端到端调试

### 常见现象与可能原因
| 现象 | 可能原因 | 建议定位方式 |
| --- | --- | --- |
| Browse 页空白 | trending 请求返回空，或网络不可用 | 检查 Hugging Face 连通性、`HF_ENDPOINT` 配置、DNS |
| Recent 排序没有结果 | 新发布模型 download 不足 500，被过滤 | 切换到 Trending 或 Downloads，增大服务端采样或降低阈值 |
| 展开文件后看不到量化 | tree/main 返回为空或被过滤 | 检查 repo 是否有 GGUF 文件、用户名/分支名是否正确 |
| DFlash/MoE 探测失败 | 服务器拒绝 Range 请求或文件 truncated | 关闭详细探测，回退到文件名猜测 |
| 429/401/403 | rate limit、token 缺失或权限受限 | 检查镜像鉴权、gated model 审批、API token 配置 |
| 下载中断 | 网络抖动或 partial-resume 校验失败 | 检查 `ResumableDownload.responsePlan` 分支、磁盘空间 |

### 网络请求与缓存诊断
- 查看 `HubEndpoint.currentBase` 的实际基础地址：它来自 `SettingsKeys.hubEndpoint`、`hubEndpointCustom` 和 `ProcessInfo.environment["HF_ENDPOINT"]`。
- 所有网络请求最终走 `HubEndpoint.resolve(url)`，可在该位置记录原始 URL 与重写后的 URL。
- SearchStore 中使用 `try? await HubEndpoint.data(...)`，错误被吞掉；建议在调试版本加入日志，记录：
  - 原始 URL
  - 解析后的 URL
  - 请求耗时
  - HTTP status code
  - JSON 解码结果长度
- `ModelPublishDate.fetch` 只对 HTTP 200 成功计数，可通过日志观察非 200 次数，评估 token 是否过期。

### Rate Limit 与重试改进建议
当前代码没有内置重试，建议在 SearchStore 中引入有限次重试和指数退避：
- 对 429、5xx 和网络超时可重试。
- 每次等待延迟随重试次数递增。
- 重试不超过 3 次，避免隐藏长时间卡顿。
- 对 user-triggered reload 和自动 background probe 使用不同 backoff。

Rate limit 还可以结合：
- 每秒钟最大并发请求数限制。
- per-host 限流。
- Hugging Face Token 使用专用账号与配额。

### Token 与权限
- Hugging Face 公开 GGUF 通常无需 token。
- 需要 gated approval 的 repo 或私有镜像可能需要授权。
- 未来可在 `HubEndpoint.data(for:)` 上添加可选 `Authorization` header，或通过环境变量传入 token。
- 建议在 UI 中提示用户：如果 401/403 持续出现，检查是否已批准模型或是否误用了无鉴权的 mirror。

### 端到端调试清单
1. 确认 Hugging Face 可直连，或通过镜像可达。
2. 在 Settings 中确认 Hub Endpoint 选择。
3. 打开 Browse，先搜 Trending，再搜关键词。
4. 展开一个 known-good GGUF repo，验证 tree/main 和 `.gguf` 列表。
5. 检查 visionRepos 是否包含 mmproj 模型。
6. 对 large MoE 观察 headerMoE/headerSplit 是否探测成功。
7. 对 DFlash 草稿，确认是否存在满足 target_layers 的文件。
8. 如仍失败，输出 resolved URL、HTTP status、response body length。

**章节来源**
- [HubEndpoint.swift:20-94](https://github.com/Bemly/toshllm/blob/main/Sources/Models/HubEndpoint.swift#L20-L94)
- [Search.swift:110-200](https://github.com/Bemly/toshllm/blob/main/Sources/Models/Search.swift#L110-L200)
- [ModelPublishDate.swift:40-66](https://github.com/Bemly/toshllm/blob/main/Sources/Models/ModelPublishDate.swift#L40-L66)

## 结论
ToshLLM 的模型目录通过四层协作完成本地、云端与 UI 的统一体验：
- `Catalog` 把精选模型映射到可理解的分类，并以硬件估算推荐候选。
- `HubEndpoint` 把 huggingface.co 地址统一抽象为可镜像、可 canonical 的网络入口。
- `SearchStore` 实现关键词搜索、趋势发现、分页控制和 GGUF tree 探索，并兼顾 DFlash/MoE 的能力探测。
- `ModelFamilyGroup`/`ModelPublishDate`/`ModelName`/`GGUFFile` 把原始仓库结构转换为“家族树/发布时间线/量化识别/分片合并”的用户友好视图。

对于初学者，它把复杂的 Hugging Face 仓库结构转化为可读的名称、量化、大小与功能标签；对于开发者，它是一个以轻量网络抽象为基础、可继续增强重试/Token/RateLimit/错误可视化的良好起点。