
# collector 组件详解

<cite>
**本文档引用的文件**
- [main.go](file://pkg\collector\cmd\collector\main.go)
- [controller.go](file://pkg\collector\controller\controller.go)
- [config.go](file://pkg\collector\confengine\config.go)
- [engine.go](file://pkg\collector\confengine\engine.go)
- [receiver.go](file://pkg\collector\receiver\receiver.go)
- [manager.go](file://pkg\collector\pipeline\manager.go)
- [exporter.go](file://pkg\collector\exporter\exporter.go)
- [processor.go](file://pkg\collector\processor\processor.go)
- [task.go](file://pkg\collector\define\task.go)
</cite>

## 目录
1. [简介](#简介)
2. [核心架构与职责](#核心架构与职责)
3. [数据处理流程](#数据处理流程)
4. [接收层实现](#接收层实现)
5. [流水线与处理器](#流水线与处理器)
6. [配置管理机制](#配置管理机制)
7. [并发与调度模型](#并发与调度模型)
8. [输出投递机制](#输出投递机制)
9. [性能表现与可扩展性](#性能表现与可扩展性)
10. [可观测性指标](#可观测性指标)

## 简介

`bk-collector` 是腾讯蓝鲸监控平台的 APM 服务端核心组件，作为数据收集中枢，负责接收来自多种开源监控系统（如 Prometheus、OpenTelemetry、Jaeger、Skywalking）以及自定义上报的数据。它对这些异构数据进行统一的清洗、转换和处理后，转发至蓝鲸 GSE 数据管道。

该组件采用模块化设计，分为引擎层、接收层、处理层、上报层和控制器五个主要部分，形成了一个高效、灵活且可扩展的数据处理框架。

## 核心架构与职责

`bk-collector` 的核心职责是作为一个高性能、高可靠的数据收集中枢。其整体架构遵循分层设计原则，各层职责明确：

*   **引擎层 (confengine)**: 负责加载和解析所有配置，为整个系统提供运行时参数。
*   **接收层 (receiver)**: 对外暴露多种协议接口，负责接收来自不同来源的原始数据。
*   **处理层 (processor & pipeline)**: 核心业务逻辑所在，通过可配置的流水线（Pipeline）对数据进行清洗、过滤、采样等操作。
*   **上报层 (exporter)**: 将处理完成的数据按照指定格式和目标进行投递。
*   **控制器 (controller)**: 作为系统的“大脑”，协调和管理上述所有组件的生命周期、启动、停止和重载。

```mermaid
graph TB
subgraph "外部数据源"
OTLP[OpenTelemetry]
Jaeger[Jaeger]
Skywalking[Skywalking]
Prometheus[Prometheus]
Beat[Elastic Beats]
end
subgraph "bk-collector"
Receiver[接收层\nReceiver] --> Pipeline[处理层\nPipeline]
Pipeline --> Exporter[上报层\nExporter]
Controller[控制器\nController] -.->|管理| Receiver
Controller -.->|管理| Pipeline
Controller -.->|管理| Exporter
ConfEngine[引擎层\nConfEngine] --> |提供配置| Controller
end
subgraph "下游系统"
GSE[GSE Agent]
ES[Elasticsearch]
InfluxDB[InfluxDB]
end
Exporter --> GSE
Exporter --> ES
Exporter --> InfluxDB
OTLP --> Receiver
Jaeger --> Receiver
Skywalking --> Receiver
Prometheus --> Receiver
Beat --> Receiver
```

**图示来源**
- [README.md](file://pkg\collector\README.md)

## 数据处理流程

`bk-collector` 的数据处理是一个典型的生产者-消费者模型，完整的处理流程如下：

1.  **请求接收**: 接收层监听特定端口，接收到 HTTP/GRPC/TARS 请求后，根据路径路由到对应的处理器。
2.  **记录生成**: 解析请求体，将原始数据封装成 `define.Record` 结构体，并发布到全局消息队列。
3.  **任务分发**: 控制器从消息队列中消费 `Record`，根据其数据类型查找对应的流水线（Pipeline），并创建一个 `Task` 任务。
4.  **流水线处理**: 任务被提交到原始任务队列 (`originalTasks`)。工作协程（Worker）从队列中获取任务，按顺序执行流水线中定义的每一个处理器（Processor）。
5.  **派生处理**: 如果某个处理器在处理过程中产生了新的数据（例如黄金指标提取），则会创建一个新的 `Record` 和 `Task`，并提交到派生任务队列 (`derivedTasks`) 进行后续处理。
6.  **结果投递**: 当任务成功通过所有处理器后，最终的 `Record` 被发送到上报层，由 `exporter` 转换为特定格式并投递给下游系统。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Receiver as "接收层"
participant Controller as "控制器"
participant Pipeline as "处理流水线"
participant Exporter as "上报层"
Client->>Receiver : 发送遥测数据 (HTTP/GRPC)
Receiver->>Receiver : 解析请求，创建 Record
Receiver->>Controller : 发布 Record 到全局队列
Controller->>Controller : 消费 Record，查找 Pipeline
Controller->>Controller : 创建 Task 并入队
loop 工作协程循环
Controller->>Pipeline : 从队列获取 Task
Pipeline->>Pipeline : 执行 Processor 1
Pipeline->>Pipeline : 执行 Processor 2
alt 产生派生数据
Pipeline->>Controller : 创建新 Task 并提交到派生队列
end
Pipeline->>Exporter : 处理完成，发送 Record
end
Exporter->>Exporter : 转换数据格式
Exporter->>GSE : 投递至 GSE Agent
```

**图示来源**
- [controller.go](file://pkg\collector\controller\controller.go#L250-L380)
- [exporter.go](file://pkg\collector\exporter\exporter.go#L80-L120)

## 接收层实现

接收层是 `bk-collector` 对外服务的入口，支持多种主流的监控数据协议。

### 支持的协议与路由

接收层通过内置的 HTTP 路由器和 GRPC/TARS 服务器，支持以下协议：

| 协议 | 数据类型 | HTTP 路径 |
| :--- | :--- | :--- |
| OTLP | Traces/Metrics/Logs | `/v1/traces`, `/v1/metrics`, `/v1/logs` |
| Jaeger | Traces | `/jaeger/v1/traces` |
| Skywalking | Traces | `/v3/segment`, `/v3/segments` |
| Zipkin | Traces | `/api/v2/spans` |
| Pushgateway | Metrics | `/metrics/job/{job}` |
| Remote Write | Metrics | `/prometheus/write` |
| Pyroscope | Profiles | `/pyroscope/ingest` |
| Beat | Logs | `/v1/beat` |

具体的路由规则可以在 `api.md` 文件中找到详细说明。

### 鉴权机制

为了保证数据安全，`bk-collector` 实现了多套鉴权方案：
*   **Token Key**: 在 URL 参数或请求头中携带 `X-BK-TOKEN`。
*   **Tenant ID Key**: 在 URL 参数或请求头中携带 `X-Tps-TenantID`。
*   **Basic Auth**: 使用用户名 `bkmonitor` 和 Token 作为密码。
*   **Bearer Auth**: 在请求头中使用 `Authorization: Bearer <token>`。

```go
// 示例：在 Go 客户端中使用 Bearer Auth
req.Header.Set("Authorization", fmt.Sprintf("Bearer %s", token))
```

**本节来源**
- [api.md](file://pkg\collector\api.md)
- [receiver.go](file://pkg\collector\receiver\receiver.go#L85-L119)

## 流水线与处理器

处理层是 `bk-collector` 的核心，其灵活性来源于可配置的流水线（Pipeline）和丰富的处理器（Processor）。

### 流水线 (Pipeline) 模型

流水线定义了数据处理的完整路径。一个流水线由一系列处理器组成，数据必须按顺序经过这些处理器。关键特性包括：
*   **类型区分**: 支持 `traces`, `metrics`, `logs` 等多种数据类型的独立流水线。
*   **派生支持**: 支持 `*.derived` 类型的流水线，用于处理从主流水线派生出的新数据。
*   **FanOut**: 允许在流水线中间节点进行一次性的分支处理。

流水线的配置示例：
```yaml
Pipeline: tokenchecker=>attributefilter=>resourcefilter=>sampler
```

### 处理器 (Processor) 接口

每个处理器都实现了统一的 `Processor` 接口，确保了处理逻辑的一致性。

```go
type Processor interface {
    Name() string
    IsDerived() bool
    IsPreCheck() bool
    Process(originalRecord *define.Record) (derivedRecord *define.Record, err error)
    Reload(config map[string]any, customized []SubConfigProcessor)
    MainConfig() map[string]any
    SubConfigs() []SubConfigProcessor
    Clean()
}
```

#### 内置处理器

`bk-collector` 提供了多种开箱即用的处理器：
*   **预检查类 (PreCheck)**: `tokenchecker`, `ratelimiter`, `licensechecker`。这类处理器必须置于流水线最前端，用于快速返回权限或限流错误。
*   **数据清洗类**: `attributefilter`, `resourcefilter`, `dbfilter`, `metricsfilter`。
*   **功能增强类**: `apdexcalculator`, `tracesderiver`, `servicediscover`。
*   **协议转换类**: `pproftranslator`。

**本节来源**
- [README.md](file://pkg\collector\README.md#%E5%A4%84%E7%90%86%E5%B1%82)
- [processor.go](file://pkg\collector\processor\processor.go#L15-L50)
- [manager.go](file://pkg\collector\pipeline\manager.go#L100-L150)

## 配置管理机制

`bk-collector` 采用三层配置管理机制，以满足不同场景下的需求。

### 配置层级

1.  **主配置 (Main Config)**: 进程的基础配置，如日志、端口等。
2.  **平台配置 (Platform Config)**: 由平台提供的通用数据处理配置。
3.  **子配置 (SubConfig)**: 针对特定应用（通过 Token 区分）的个性化配置。

这三者的优先级为：**子配置 > 平台配置 > 主配置**。当同名配置项存在时，优先级高的配置会覆盖优先级低的配置。

### 配置加载流程

1.  启动时，`confengine` 模块首先加载主配置。
2.  然后根据配置中的模式匹配（glob pattern）加载所有子配置文件。
3.  最后，`pipeline.Manager` 会合并这三种配置，构建最终的处理器实例和流水线。

```mermaid
flowchart TD
    Start([开始]) --> LoadMain["加载主配置"]
    LoadMain --> LoadSub["加载子配置文件"]
    LoadSub --> ParseSub["解析子配置"]
    ParseSub --> MergeProc["合并