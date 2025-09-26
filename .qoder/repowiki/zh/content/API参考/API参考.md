
# API参考

<cite>
**本文档中引用的文件**
- [api.md](file://pkg/collector/api.md)
- [server.go](file://pkg/sliwebhook/server.go)
- [server.go](file://pkg/transfer/http/server.go)
</cite>

## 目录
1. [简介](#简介)
2. [数据接收API](#数据接收api)
3. [SLI Webhook API](#sli-webhook-api)
4. [Transfer HTTP API](#transfer-http-api)
5. [认证鉴权机制](#认证鉴权机制)
6. [错误码与故障排查](#错误码与故障排查)

## 简介
本API参考文档全面覆盖蓝鲸监控数据链路系统暴露的所有公共接口。文档基于`api.md`、`server.go`等核心源文件中的路由定义，精确记录了各服务的HTTP方法、URL路径、请求头、请求体Schema和响应格式。同时明确了系统的认证鉴权机制、速率限制策略和版本控制方案，并提供了curl命令示例和客户端调用片段，帮助开发者快速集成。

## 数据接收API
数据接收器（Receiver）提供了一系列标准化的接入路由，用于接收来自不同监控协议和数据源的数据。

### 接入路由 (HTTP)
以下为支持的各类数据上报协议及其对应的RESTful端点：

| 协议 | HTTP方法 | URL路径 |
|------|----------|--------|
| Prometheus Pushgateway | POST/PUT | `/metrics/job@base64/{job}/{labels:.*}` |
| Prometheus Pushgateway | POST/PUT | `/metrics/job@base64/{job}` |
| Prometheus Pushgateway | POST/PUT | `/metrics/job/{job}/{labels:.*}` |
| Prometheus Pushgateway | POST/PUT | `/metrics/job/{job}` |
| Prometheus Remote Write | POST | `/prometheus/write` |
| OpenTelemetry (Traces) | POST | `/v1/traces` |
| OpenTelemetry (Metrics) | POST | `/v1/metrics` |
| OpenTelemetry (Logs) | POST | `/v1/logs` |
| Jaeger (Traces) | POST | `/jaeger/v1/traces` |
| SkyWalking (Traces) | POST | `/v3/segment` |
| SkyWalking (Traces) | POST | `/v3/segments` |
| Zipkin (Traces) | POST | `/api/v2/spans` |
| Pyroscope (Profiles) | POST | `/pyroscope/ingest` |
| Beat | POST | `/v1/beat` |
| FTA 事件 | POST | `/fta/v1/event` |
| LogPush | POST | `/v1/logpush` |

**Section sources**
- [api.md](file://pkg/collector/api.md#L4-L70)

## SLI Webhook API
SLI Webhook服务用于接收外部告警系统推送的告警事件，并将其转换为Prometheus指标格式。

### 核心端点
```mermaid
flowchart TD
A["POST /api/v1/alerts"] --> B[解析JSON请求体]
B --> C{验证告警格式}
C --> |有效| D[缓存告警标签]
C --> |无效| E[返回400 Bad Request]
D --> F[更新Prometheus计数器]
F --> G[返回200 OK]
H["GET /metrics"] --> I[返回当前快照]
```

#### 告警接收端点
- **HTTP方法**: `POST`
- **URL路径**: `/api/v1/alerts`, `/api/v2/alerts`
- **请求头**: `Content-Type: application/json`
- **请求体Schema**:
  ```json
  [
    {
      "annotations": {"string": "string"},
      "labels": {"string": "string"}
    }
  ]
  ```
- **成功响应**: `HTTP 200 OK`
- **失败响应**: `HTTP 400 Bad Request` (格式错误), `HTTP 500 Internal Server Error` (服务器错误)

#### 指标获取端点
- **HTTP方法**: `GET`
- **URL路径**: `/metrics`
- **响应格式**: 文本格式的Prometheus指标，包含所有最近接收到的告警。
- **特殊端点**: `/admin/metrics` 提供完整的Prometheus监控指标。

**Diagram sources**
- [server.go](file://pkg/sliwebhook/server.go#L90-L93)

**Section sources**
- [server.go](file://pkg/sliwebhook/server.go#L74-L102)
- [server.go](file://pkg/sliwebhook/server.go#L176-L207)

## Transfer HTTP API
Transfer模块提供了一个可配置的HTTP服务器，用于处理数据转发任务。

### 服务器配置
通过`NewServer`函数创建一个带身份验证的HTTP服务器实例。

```mermaid
classDiagram
class Server {
+*define.BaseTask BaseTask
+*http.Server Server
+conf define.Configuration conf
}
class AuthHandler {
+Handler http.Handler
+Token string
+PublicPrefix []string
}
Server --> http.Server : "组合"
Server --> define.BaseTask : "组合"
AuthHandler --> http.Handler : "包装"
```

#### 启动与停止
- **启动流程**: 调用`Start()`方法，先启动基础任务，再通过`ListenAndServe()`开启HTTP监听。
- **停止流程**: 调用`Stop()`方法，根据配置决定是否执行优雅关闭(`Shutdown`)。

#### 认证中间件
服务器内置`AuthHandler`作为中间件，支持基于Token的路径豁免认证：
- **认证Token**: 从配置中读取`ConfAuthToken`。
- **豁免路径**: 配置项`ConfAuthExemptPath`指定无需认证的公开路径前缀。

**Diagram sources**
- [server.go](file://pkg/transfer/http/server.go#L22-L26)
- [server.go](file://pkg/transfer/http/server.go#L71-L84)

**Section sources**
- [server.go](file://pkg/transfer/http/server.go#L71-L84)
- [server.go](file://pkg/transfer/http/server.go#L10-L15)

## 认证鉴权机制
系统支持多种灵活的认证方式，以适应不同的客户端环境和安全要求。

### 支持的认证方式
| 认证类型 | 请求类型 | 携带位置 | 示例值 |
|---------|----------|----------|-------|
| Token Key | HTTP | Query Param 或 Header | `X-BK-TOKEN=your_token` |
| Token Key | HTTP | Header | `X-BK-TOKEN: your_token` |
| TenantId Key | HTTP | Query Param 或 Header | `X-Tps-TenantID=your_tenant_id` |
| Basic Auth | HTTP | Authorization Header | `Authorization: Basic bkmonitor:your_token` |
| Bearer Auth | HTTP | Authorization Header | `Authorization: Bearer your