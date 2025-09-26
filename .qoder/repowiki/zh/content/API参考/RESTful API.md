
# RESTful API

<cite>
**本文档引用的文件**
- [server.go](file://pkg/bkmonitorbeat/http/server.go)
- [handler.go](file://pkg/unify-query/service/http/handler.go)
- [query.go](file://pkg/unify-query/service/http/query.go)
- [query_ts.go](file://pkg/unify-query/query/structured/query_ts.go)
</cite>

## 目录
1. [简介](#简介)
2. [API版本与基础URL](#apiversion-and-base-url)
3. [认证鉴权机制](#authentication-and-authorization)
4. [速率限制](#rate-limiting)
5. [核心功能端点](#core-endpoints)
   1. [时序数据查询 (/query/ts)](#query-ts)
   2. [原始数据查询 (/query/raw)](#query-raw)
   3. [带滚动的原始数据查询 (/query/raw_with_scroll)](#query-raw-with-scroll)
   4. [PromQL查询 (/query/promql)](#query-promql)
   5. [参考查询 (/query/reference)](#query-reference)
   6. [Exemplar数据查询 (/query/ts/exemplar)](#query-ts-exemplar)
   7. [结构体转PromQL (/query/ts/struct_to_promql)](#struct-to-promql)
   8. [PromQL转结构体 (/query/ts/promql_to_struct)](#promql-to-struct)
   9. [集群指标查询 (/query/ts/cluster_metrics)](#query-ts-cluster-metrics)
6. [请求参数详解](#request-parameters)
7. [响应格式](#response-format)
8. [分页、过滤与排序](#pagination-filtering-sorting)
9. [客户端调用示例](#client-examples)
10. [错误码说明](#error-codes)

## 简介
本API文档详细描述了蓝鲸监控平台（BlueKing - Monitor）中统一查询服务（unify-query）提供的RESTful API接口。该服务专注于数据采集、配置管理和告警处理等核心功能，为用户提供强大的时序数据和日志数据查询能力。API基于HTTP协议，使用JSON作为主要的数据交换格式，并通过Gin框架实现。

## API版本与基础URL
所有API端点均采用版本控制策略，当前版本为`v1`，通过在URL路径前缀`/query`后添加`/v1`来标识。然而，在所提供的代码片段中，路由定义直接位于`/query`路径下，表明实际部署可能将版本信息隐含在服务网关或反向代理配置中。

**基础URL**: `http(s)://<host>:<port>/query`

## 认证鉴权机制
API采用基于Token或JWT的认证鉴权机制。用户需要在HTTP请求头中提供有效的身份凭证以访问受保护的资源。虽然具体的Token验证逻辑未在提供的代码中直接体现，但通过`metadata.GetUser(ctx)`函数的调用可以推断，系统会在请求处理链的早期阶段解析并验证认证信息，并将其绑定到上下文（context）中供后续处理函数使用。

**必需的请求头**:
- `Authorization`: Bearer <your_token> (例如: `Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`)

## 速率限制
API实施了速率限制规则以防止滥用和保障服务稳定性。虽然具体的限流算法和阈值未在代码中明确定义，但可以通过以下方式间接观察：
- 使用`ants`库创建协程池（`QueryMaxRouting`），限制了并发处理的请求数量。
- 在`prometheus.NewInstance`中设置了`SingleflightTimeout`，用于合并相同查询以减少后端压力。

## 核心功能端点

### 时序数据查询 (/query/ts)
此端点是查询时序数据的核心接口，支持复杂的聚合、降采样和时间对齐操作。

**HTTP方法**: POST
**URL路径**: `/query/ts`
**请求头要求**:
- `Content-Type: application/json`
- `Authorization: Bearer <token>`
- `X-Bk-Scope-Space-Uid: <space_uid>` (可选，用于指定空间范围)

**请求体 (JSON Schema)**:
```json
{
  "space_uid": "string",
  "query_list": [
    {
      "table_id": "string",
      "field_name": "string",
      "conditions": {
        "field_list": [
          {
            "dimension_name": "string",
            "value": ["string"],
            "operator": "eq|neq|in|nin|regex|nregex"
          }
        ],
        "condition_type": "and|or"
      },
      "aggregate_method_list": [
        {
          "method": "avg|max|min|sum|count",
          "dimensions": ["string"]
        }
      ],
      "step": "string",
      "limit": 0,
      "from": 0
    }
  ],
  "metric_merge": "string",
  "order_by": ["string"],
  "start_time": "string",
  "end_time": "string",
  "step": "string",
  "timezone": "string"
}
```

**成功响应 (200)**: 返回符合Prometheus数据模型的`PromData`对象。
**错误响应 (400, 500)**: 返回包含错误信息的`ErrResponse`对象。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L37-L73)

### 原始数据查询 (/query/raw)
用于查询未经聚合的原始数据记录。

**HTTP方法**: POST
**URL路径**: `/query/raw`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**: 与 `/query/ts` 的请求体结构基本相同，但更侧重于获取原始字段。

**成功响应 (200)**: 返回一个包含`Total`, `List`, `ResultTableOptions`和`TraceID`的`ListData`对象。
**错误响应 (400, 500)**: 返回`ErrResponse`。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L198-L260)

### 带滚动的原始数据查询 (/query/raw_with_scroll)
针对大量原始数据的分批查询接口，利用Redis会话管理滚动状态。

**HTTP方法**: POST
**URL路径**: `/query/raw_with_scroll`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**: 在`/query/raw`的基础上增加了`scroll`和`clear_cache`字段。
- `scroll`: 字符串，表示滚动窗口超时时间（如"5m"）。
- `clear_cache`: 布尔值，是否强制清理现有缓存。

**成功响应 (200)**: 返回`ListData`对象，其中`Done`字段指示是否已读取完所有数据。
**错误响应 (400, 500)**: 返回`ErrResponse`。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L274-L389)

### PromQL查询 (/query/promql)
允许用户直接输入PromQL语句进行查询。

**HTTP方法**: POST
**URL路径**: `/query/promql`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**:
```json
{
  "promql": "string", // 必需的PromQL表达式
  "start_time": "string",
  "end_time": "string",
  "step": "string"
}
```

**成功响应 (200)**: 返回`PromData`对象。
**错误响应 (400)**: 当`promql`为空时返回。
**错误响应 (500)**: 查询执行失败。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L467-L521)

### 参考查询 (/query/reference)
一种高级查询模式，通常用于后台计算或复杂分析。

**HTTP方法**: POST
**URL路径**: `/query/reference`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**: 与 `/query/ts` 相同。

**成功响应 (200)**: 返回`PromData`对象。
**错误响应 (400, 500)**: 返回`ErrResponse`。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L535-L586)

### Exemplar数据查询 (/query/ts/exemplar)
查询与特定度量相关的样本数据（如日志行）。

**HTTP方法**: POST
**URL路径**: `/query/ts/exemplar`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**: 与 `/query/ts` 相同。

**成功响应 (200)**: 返回`PromData`对象。
**错误响应 (400, 500)**: 返回`ErrResponse`。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L136-L184)

### 结构体转PromQL (/query/ts/struct_to_promql)
将内部查询结构体转换为标准的PromQL字符串。

**HTTP方法**: POST
**URL路径**: `/query/ts/struct_to_promql`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**: 一个`QueryTs`对象。

**成功响应 (200)**: 返回一个包含`data`字段的JSON对象，其值为生成的PromQL字符串。
**错误响应 (400, 500)**: 返回`ErrResponse`。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L86-L122)

### PromQL转结构体 (/query/ts/promql_to_struct)
将标准的PromQL字符串解析为内部查询结构体。

**HTTP方法**: POST
**URL路径**: `/query/ts/promql_to_struct`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**:
```json
{
  "promql": "string", // 必需的PromQL表达式
  "start_time": "string",
  "end_time": "string",
  "step": "string"
}
```

**成功响应 (200)**: 返回一个包含`data`字段的JSON对象，其值为解析后的`QueryTs`结构体。
**错误响应 (400, 500)**: 返回`ErrResponse`。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L37-L73)

### 集群指标查询 (/query/ts/cluster_metrics)
专门用于查询集群级别的性能指标。

**HTTP方法**: POST
**URL路径**: `/query/ts/cluster_metrics`
**请求头要求**: 同 `/query/ts`

**请求体 (JSON Schema)**: 与 `/query/ts` 相同。

**成功响应 (200)**: 返回`PromData`对象。
**错误响应 (400, 500)**: 返回`ErrResponse`。

**Section sources**
- [handler.go](file://pkg/unify-query/service/http/handler.go#L403-L453)

## 请求参数详解
- **`space_uid`**: 指定查询的空间范围，用于多租户隔离。
- **`start_time` / `end_time`**: 支持多种时间戳格式（秒级、毫秒级、微秒级、纳