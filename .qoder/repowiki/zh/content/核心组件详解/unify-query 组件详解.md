
# unify-query 组件详解

<cite>
**本文档引用文件**  
- [main.go](file://pkg/unify-query/main.go)
- [root.go](file://pkg/unify-query/cmd/root.go)
- [service.go](file://pkg/unify-query/service/http/service.go)
- [service.go](file://pkg/unify-query/service/promql/service.go)
- [service.go](file://pkg/unify-query/service/influxdb/service.go)
- [README.md](file://pkg/unify-query/README.md)
- [settings.go](file://pkg/unify-query/config/settings.go)
- [metadata.go](file://pkg/unify-query/metadata/metadata.go)
- [influxdb.go](file://pkg/unify-query/influxdb/influxdb.go)
- [es.go](file://pkg/unify-query/es/es.go)
- [downsample.go](file://pkg/unify-query/downsample/downsample.go)
- [cache.go](file://pkg/unify-query/memcache/cache.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
unify-query 是蓝鲸监控平台中的统一查询模块，旨在为可观测数据提供统一的查询入口。该模块支持多种存储引擎，并兼容 PromQL 语法，能够实现跨数据源的聚合查询。其设计目标是简化多租户环境下的监控数据访问，同时提供高效的查询解析、执行计划生成和结果合并机制。通过与 InfluxDB、Elasticsearch 等后端存储系统的集成，unify-query 能够处理复杂的时序数据和日志数据查询需求。

**Section sources**
- [README.md](file://pkg/unify-query/README.md#L0-L3)

## 项目结构
unify-query 模块位于 `pkg/unify-query` 目录下，采用分层架构设计，各子目录职责明确：
- `cmd`: 命令行接口定义，包含服务启动逻辑。
- `config`: 配置管理，负责加载和初始化系统配置。
- `consul`: 与 Consul 服务发现和配置中心交互。
- `influxdb`, `es`: 分别封装对 InfluxDB 和 Elasticsearch 的访问逻辑。
- `query`: 查询处理核心，包括 PromQL 解析和结构化查询。
- `service`: 核心服务实现，如 HTTP 服务、PromQL 引擎等。
- `metadata`: 元数据管理，维护表结构、字段信息等。
- `memcache`: 缓存层，使用 Ristretto 实现高性能缓存。
- `downsample`: 降采样处理，支持 LTTB 等算法。
- `log`: 日志记录模块。

该结构体现了关注点分离原则，便于维护和扩展。

```mermaid
graph TB
subgraph "API 层"
HTTP[HTTP Service]
end
subgraph "查询处理层"
PromQL[PromQL Engine]
Structured[Structured Query]
end
subgraph "元数据管理层"
Metadata[Metadata Manager]
end
subgraph "数据源适配层"
InfluxDB[InfluxDB Adapter]
ES[Elasticsearch Adapter]
end
subgraph "基础设施层"
Cache[Cache Layer]
Config[Config Manager]
Consul[Consul Client]
end
HTTP --> PromQL
HTTP --> Structured
PromQL --> Metadata
Structured --> Metadata
Metadata --> InfluxDB
Metadata --> ES
InfluxDB --> Cache
ES --> Cache
Config --> Consul
```

**Diagram sources**
- [main.go](file://pkg/unify-query/main.go#L25-L27)
- [root.go](file://pkg/unify-query/cmd/root.go#L103-L107)

**Section sources**
- [main.go](file://pkg/unify-query/main.go#L1-L29)
- [root.go](file://pkg/unify-query/cmd/root.go#L1-L122)

## 核心组件
unify-query 的核心功能由多个协同工作的服务构成。主函数在 `main.go` 中定义，通过 Cobra 库启动命令行应用。`cmd/root.go` 文件中定义了 `rootCmd`，它初始化并按顺序启动一系列服务，包括 Consul、Redis、Trace、InfluxDB、TSDB、PromQL、HTTP 和 FeatureFlag 服务。这些服务共同构成了统一查询的基础框架。

**Section sources**
- [main.go](file://pkg/unify-query/main.go#L25-L27)
- [root.go](file://pkg/unify-query/cmd/root.go#L26-L122)

## 架构概览
unify-query 采用微服务架构模式，以 HTTP 服务为入口，接收来自用户的查询请求。请求首先经过中间件处理（如 JWT 认证、元数据注入），然后根据查询类型分发至 PromQL 引擎或结构化查询处理器。查询处理器利用元数据管理器获取表结构和路由信息，生成针对不同后端存储的执行计划。执行结果从 InfluxDB 或 Elasticsearch 获取后，在内存中进行合并和格式化，最终返回给客户端。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant HTTP as "HTTP 服务"
participant PromQL as "PromQL 引擎"
participant Metadata as "元数据管理器"
participant InfluxDB as "InfluxDB 适配器"
participant ES as "Elasticsearch 适配器"
participant Cache as "缓存层"
Client->>HTTP : 发送查询请求
HTTP->>HTTP : 执行中间件 (认证, 元数据)
alt PromQL 查询
HTTP->>PromQL : 解析 PromQL
PromQL->>Metadata : 获取表信息
Metadata-->>PromQL : 返回元数据
PromQL->>InfluxDB : 执行查询
PromQL->>ES : 执行查询
InfluxDB-->>PromQL : 返回结果
ES-->>PromQL : 返回结果
PromQL->>PromQL : 合并结果
PromQL-->>HTTP : 返回处理后结果
else 结构化查询
HTTP->>HTTP : 处理结构体查询
HTTP->>Metadata : 获取表信息
Metadata-->>HTTP : 返回元数据
HTTP->>InfluxDB : 执行查询
HTTP->>ES : 执行查询
InfluxDB-->>HTTP : 返回结果
ES-->>HTTP : 返回结果
HTTP->>HTTP : 合并结果
end
HTTP->>Cache : 缓存查询结果
HTTP-->>Client : 返回最终响应
```

**Diagram sources**
- [root.go](file://pkg/unify-query/cmd/root.go#L50-L100)
- [service.go](file://pkg/unify-query/service/http/service.go#L28-L36)
- [service.go](file://pkg/unify-query/service/promql/service.go#L19-L19)

## 详细组件分析

### HTTP 服务分析
HTTP 服务是 unify-query 的对外接口，基于 Gin 框架构建。它负责监听指定端口，接收 HTTP 请求，并通过注册的路由将请求分发到相应的处理器。服务实现了优雅重启和关闭机制，确保在配置重载或服务停止时不会丢失请求。

#### 对于 API/Service Components:
```mermaid
classDiagram
class HTTPService {
+wg sync.WaitGroup
+ctx context.Context
+cancelFunc context.CancelFunc
-server *http.Server
-g *gin.Engine
+Start(ctx context.Context)
+Reload(ctx context.Context)
+Close()
+Wait()
+Type() string
}
HTTPService --> gin.Engine : "使用"
HTTPService --> http.Server : "托管"
```

**Diagram sources**
- [service.go](file://pkg/unify-query/service/http/service.go#L28-L36)

**Section sources**
- [service.go](file://pkg/unify-query/service/http/service.go#L44-L133)

### PromQL 引擎分析
PromQL 引擎是 unify-query 的核心查询能力之一，允许用户使用 Prometheus 的查询语言来检索监控数据。该引擎在服务启动时初始化，配置了超时、回溯窗口、最大样本数等关键参数。

#### 对于 API/Service Components:
```mermaid
sequenceDiagram
participant User as "用户"
participant HTTP as "HTTP 服务"
participant PromQL as "PromQL 服务"
participant Engine as "PromQL 引擎"
User->>HTTP : POST /query/promql
HTTP->>PromQL : 调用 Start()
PromQL->>Engine : NewEngine(params)
PromQL->>Engine : SetDefaultStep(step)
PromQL-->>HTTP : 初始化完成
HTTP-->>User : 返回查询结果
```

**Diagram sources**
- [service.go](file://pkg/unify-query/service/promql/service.go#L19-L52)

**Section sources**
- [service.go](file://pkg/unify-query/service/promql/service.go#L27-L43)

### InfluxDB 服务分析
InfluxDB 服务负责管理与 InfluxDB 数据源相关的所有后台任务，包括存储实例、表信息、查询路由和 BCS 集群信息的动态刷新。它通过 Consul 获取配置，并周期性地更新本地缓存。

#### 对于复杂逻辑组件:
```mermaid
flowchart TD
Start([服务启动]) --> InitContext["初始化上下文"]
InitContext --> LoopStorage["启动 loopReloadStorage"]
InitContext --> LoopTableInfo["启动 loopReloadTableInfo"]
InitContext --> LoopRouter["启动 loopReloadRouter"]
InitContext --> LoopBCSInfo["启动 loopReloadBCSInfo"]
InitContext --> LoopDownsampled["启动 loopReloadDownsampledInfo"]
InitContext --> ReloadInfluxDBRouter["执行 reloadInfluxDBRouter"]
InitContext --> ReloadSpaceTsDbRouter["执行 reloadSpaceTsDbRouter"]
LoopStorage --> CheckCtx{"上下文是否取消?"}
CheckCtx --> |否| FetchStorage["从 Consul 获取存储信息"]
FetchStorage --> UpdateCache["更新本地缓存"]
UpdateCache --> Sleep["休眠一段时间"]
Sleep --> LoopStorage
CheckCtx --> |是| End([服务停止])
LoopTableInfo --> CheckCtx
LoopRouter --> CheckCtx
LoopBCSInfo --> CheckCtx
LoopDownsampled --> CheckCtx
```

**Diagram sources**
- [service.go](file://pkg/unify-query/service/influxdb/service.go#L26-L35)

**Section sources**
- [service.go](file://pkg/unify-query/service/influxdb/service.go#L48-L102)

## 依赖分析
unify-query 依赖于多个外部系统和服务，形成了一个复杂的依赖网络。核心依赖包括：

```mermaid
graph LR
A[unify-query] --> B[Consul]
A --> C[Redis]
A --> D[InfluxDB]
A --> E[Elasticsearch]
A --> F[Kafka]
A --> G[MySQL]
B --> H[配置管理]
B --> I[服务发现]
C --> J[元数据缓存]
C --> K[空间映射]
D --> L[时序数据存储]
E --> M[日志/指标搜索]
F --> N[消息队列]
G --> O[关系型数据存储]
style A fill:#f9f,stroke:#333
```

**Diagram sources**
- [root.go](file://pkg/unify-query/cmd/root.go#L60-L80)
- [consul.go](file://pkg/unify-query/consul/consul.go#L1-L10)
