# Webhook 集成

<cite>
**Referenced Files in This Document**   
- [server.go](file://pkg/sliwebhook/server.go)
- [config.go](file://pkg/sliwebhook/config.go)
- [receiver.go](file://pkg/ingester/http/receiver.go)
- [payload.go](file://pkg/ingester/define/payload.go)
</cite>

## 目录
1. [简介](#简介)
2. [核心组件](#核心组件)
3. [SLI Webhook 服务](#sli-webhook-服务)
4. [Ingestor Webhook 接收器](#ingestor-webhook-接收器)
5. [数据结构与有效载荷](#数据结构与有效载荷)
6. [事件处理流程](#事件处理流程)
7. [配置管理](#配置管理)
8. [性能与监控](#性能与监控)

## 简介
本文档详细说明了外部系统如何通过HTTP回调与本平台进行交互。重点介绍以 `sliwebhook/server.go` 为核心的Webhook集成接口，定义了接收Webhook事件的HTTP端点、预期的请求方法和有效载荷的数据结构。同时涵盖 `operator` 和 `ingester` 组件中类似的Webhook风格接口。

## 核心组件
本平台的Webhook集成主要由以下几个核心组件构成：
- **SLI Webhook 服务**: 负责接收和处理来自外部系统的告警通知。
- **Ingestor Webhook 接收器**: 处理各种数据源推送的数据事件。
- **Operator Webhook 服务器**: 管理Kubernetes资源的变更事件。

**Section sources**
- [server.go](file://pkg/sliwebhook/server.go#L1-L209)
- [receiver.go](file://pkg/ingester/http/receiver.go#L1-L209)

## SLI Webhook 服务

### HTTP端点与路由
SLI Webhook 服务提供了以下HTTP端点：

```mermaid
graph TD
A[HTTP Server] --> B[/api/v1/alerts]
A --> C[/api/v2/alerts]
A --> D[/metrics]
A --> E[/admin/metrics]
B --> |POST| F[alertsRoute]
C --> |POST| F
D --> |GET| G[metricsRoute]
E --> |GET| H[promhttp.Handler]
```

**Diagram sources**
- [server.go](file://pkg/sliwebhook/server.go#L50-L65)

### 请求处理机制
当接收到POST请求时，服务会执行以下步骤：
1. 读取请求体内容
2. 解析JSON格式的告警数据
3. 将告警转换为Prometheus格式
4. 缓存告警信息

```mermaid
sequenceDiagram
participant Client as "外部系统"
participant Server as "SLI Webhook 服务"
participant Cache as "告警缓存"
Client->>Server : POST /api/v1/alerts
Server->>Server : 读取请求体
Server->>Server : JSON反序列化
alt 解析成功
Server->>Cache : 缓存告警
Server-->>Client : 200 OK
else 解析失败
Server-->>Client : 400 Bad Request
end
```

**Diagram sources**
- [server.go](file://pkg/sliwebhook/server.go#L150-L185)

**Section sources**
- [server.go](file://pkg/sliwebhook/server.go#L50-L209)

## Ingestor Webhook 接收器

### 接收器架构
Ingestor Webhook 接收器采用注册表模式管理多个数据源的接收实例。

```mermaid
classDiagram
class Receiver {
+DataSource *DataSource
+Plugin *HttpPushPlugin
+Backend IBackend
+Init()
+Push(payload Payload) error
+CheckAuth(token string) bool
+ConvertEvents(v interface{}) ([]Event, error)
+UnmarshalEvents(rawData []byte) (interface{}, error)
+Close()
+UpdateMetric(isSuccess bool, count int)
}
class Subscriber {
+RegisterFn func(*DataSource)
+UnregisterFn func(*DataSource)
+ListDataSources func() []DataSource
+PluginRunMode string
}
Receiver "1" --o "0..*" receiverRegistry : 注册
Subscriber ..> Receiver : 使用
```

**Diagram sources**
- [receiver.go](file://pkg/ingester/http/receiver.go#L10-L50)

### 认证与数据处理
接收器支持基于Token的身份验证，并提供灵活的数据解析能力。

```mermaid
flowchart TD
Start([开始]) --> Auth["验证Token"]
Auth --> Valid{"认证通过?"}
Valid --> |是| Parse["解析原始数据"]
Valid --> |否| Return401["返回401 Unauthorized"]
Parse --> Extract["提取事件数据"]
Extract --> Transform["转换为标准格式"]
Transform --> Send["发送到后端"]
Send --> End([结束])
```

**Diagram sources**
- [receiver.go](file://pkg/ingester/http/receiver.go#L70-L150)

**Section sources**
- [receiver.go](file://pkg/ingester/http/receiver.go#L1-L209)

## 数据结构与有效载荷

### 告警数据结构
SLI Webhook 服务期望接收的告警数据格式如下：

```mermaid
erDiagram
ALERT {
map[string]string Labels
map[string]string Annotations
}
PAYLOAD {
array[Alert] alerts
}
PAYLOAD ||--o{ ALERT : 包含
```

**Diagram sources**
- [server.go](file://pkg/sliwebhook/server.go#L30-L35)

### 通用有效载荷结构
Ingestor 组件使用的通用有效载荷结构：

```mermaid
classDiagram
class Payload {
+events []Event
+PluginID string
+DataID int
+IgnoreResult bool
+Clean() ([]byte, error)
+CleanEachEvent() ([][]byte, error)
+AddEvents(events ...Event)
+GetEventCount() int
}
class Event {
map[string]interface{}
}
Payload "1" --o "0..*" Event : 包含
```

**Diagram sources**
- [payload.go](file://pkg/ingester/define/payload.go#L10-L40)

**Section sources**
- [payload.go](file://pkg/ingester/define/payload.go#L1-L71)

## 事件处理流程
完整的Webhook事件处理流程如下：

```mermaid
sequenceDiagram
participant External as "外部系统"
participant SLI as "SLI Webhook"
participant Ingestor as "Ingestor"
participant Backend as "后端存储"
External->>SLI : 发送告警
SLI->>SLI : 验证并缓存
SLI->>Ingestor : 转发处理
Ingestor->>Ingestor : 数据转换
Ingestor->>Backend : 存储数据
Backend-->>Ingestor : 确认
Ingestor-->>SLI : 确认
SLI-->>External : 200 OK
```

**Diagram sources**
- [server.go](file://pkg/sliwebhook/server.go#L150-L185)
- [receiver.go](file://pkg/ingester/http/receiver.go#L70-L150)

## 配置管理
SLI Webhook 服务的配置结构如下：

```mermaid
classDiagram
class Config {
+Http HttpConfig
+Logger logger.Options
+RefreshInterval time.Duration
+Validate()
}
class HttpConfig {
+Listen string
}
Config "1" --o "1" HttpConfig
Config "1" --o "1" logger.Options
```

**Diagram sources**
- [config.go](file://pkg/sliwebhook/config.go#L15-L30)

**Section sources**
- [config.go](file://pkg/sliwebhook/config.go#L1-L49)

## 性能与监控
系统内置了全面的性能监控指标：

```mermaid
graph TD
    A[监控指标] --> B[requests