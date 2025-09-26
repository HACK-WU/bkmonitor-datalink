# Metric指标数据结构

<cite>
**本文档引用文件**
- [promfmt.go](file://pkg/operator/common/promfmt/promfmt.go)
- [selfstats/event.go](file://pkg/bkmonitorbeat/tasks/selfstats/event.go)
- [builder.go](file://pkg/collector/internal/metricsbuilder/builder.go)
- [metric.go](file://pkg/influxdb-proxy/backend/influxdb/metric.go)
- [pushgateway.go](file://pkg/collector/exporter/converter/pushgateway.go)
- [gather.go](file://pkg/bkmonitorbeat/tasks/selfstats/gather.go)
</cite>

## 目录
1. [引言](#引言)
2. [核心字段定义与业务含义](#核心字段定义与业务含义)
3. [指标类型实现机制与使用场景](#指标类型实现机制与使用场景)
4. [数据采集、传输与存储流程中的序列化与反序列化](#数据采集传输与存储流程中的序列化与反序列化)
5. [Prometheus格式与内部格式转换逻辑](#prometheus格式与内部格式转换逻辑)
6. [自定义指标扩展指导](#自定义指标扩展指导)
7. [序列化样例](#序列化样例)
8. [结论](#结论)

## 引言
本文件深入分析bkmonitor-datalink系统中Metric指标数据的结构设计，涵盖其在监控场景下的核心字段定义、指标类型实现机制、跨组件数据流转过程及格式转换逻辑。文档旨在为开发人员提供全面的技术参考，以支持对现有指标系统的理解与扩展。

## 核心字段定义与业务含义
Metric指标的核心字段包括`name`（名称）、`labels`（标签）、`value`（值）和`timestamp`（时间戳），这些字段共同构成了可度量、可追踪的监控数据单元。

- **name**：表示指标的唯一标识符，用于区分不同类型的监控项，如`cpu_usage`或`memory_available`。
- **labels**：一组键值对，用于描述指标的维度信息，例如主机名、服务实例等，增强数据的多维分析能力。
- **value**：实际测量得到的数值，通常为浮点型，反映某一时刻的具体状态或累计变化。
- **timestamp**：记录该指标采集的时间点，单位一般为毫秒级Unix时间戳，确保时序数据的准确排序与查询。

这些字段的设计遵循Prometheus数据模型规范，并结合平台需求进行了适配优化。

**Section sources**
- [event.go](file://pkg/bkmonitorbeat/tasks/selfstats/event.go#L19-L23)
- [builder.go](file://pkg/collector/internal/metricsbuilder/builder.go#L16-L20)

## 指标类型实现机制与使用场景
系统支持多种Prometheus标准指标类型，每种类型适用于不同的监控场景：

### Counter（计数器）
- **定义**：单调递增的累积值，仅允许增加，常用于统计请求数、错误数等。
- **实现机制**：通过`GetCounter()`获取原始值，在采集阶段直接上报累计值。
- **使用场景**：HTTP请求总数、任务执行次数。

### Gauge（仪表盘）
- **定义**：可任意增减的瞬时值，反映当前状态。
- **实现机制**：调用`GetGauge().GetValue()`读取最新值，无需累积处理。
- **使用场景**：内存占用、温度传感器读数。

### Histogram（直方图）
- **定义**：将观测值分布到预设区间（桶）中，同时记录总和与计数。
- **实现机制**：解析`GetHistogram()`返回的桶分布、样本总和与数量，生成多个衍生指标（如`_sum`, `_count`, `bucket`）。
- **使用场景**：请求延迟分布、响应大小统计。

此外还支持Summary类型，用于计算分位数，但不依赖外部配置的桶边界。

**Section sources**
- [gather.go](file://pkg/bkmonitorbeat/tasks/selfstats/gather.go#L120-L207)
- [pushgateway.go](file://pkg/collector/exporter/converter/pushgateway.go#L130-L182)

## 数据采集传输与存储流程中的序列化与反序列化
Metric数据在从采集端到存储端的全链路中经历多次序列化与反序列化操作，确保高效传输与兼容性。

### 数据采集（bkmonitorbeat）
采集模块通过Prometheus客户端库拉取指标，将其封装为`dto.MetricFamily`对象。随后遍历每个`Metric`并提取标签、时间戳与值，构造内部通用结构`common.MapStr`进行本地缓存。

```mermaid
flowchart TD
A[Prometheus Target] --> B{采集周期触发}
B --> C[拉取MetricFamily]
C --> D[解析Counter/Gauge/Histogram]
D --> E[构建MapStr事件]
E --> F[发送至report模块]
```

**Diagram sources**
- [gather.go](file://pkg/bkmonitorbeat/tasks/selfstats/gather.go#L120-L207)

### 数据传输（transfer）
transfer组件接收来自多个beat的数据流，利用Protobuf进行高效序列化传输。接收到的数据包首先被反序列化为中间表示形式，再根据路由规则转发至下游influxdb-proxy或Kafka队列。

### 数据存储（influxdb-proxy）
influxdb-proxy作为写入代理，接收来自transfer的指标数据，将其映射为InfluxDB兼容的Line Protocol格式写入后端TSDB。在此过程中，`labels`被转换为tag，`metrics`中的字段转为field，`timestamp`保留纳秒精度。

```mermaid
flowchart LR
Transfer --> InfluxDBProxy --> InfluxDB
```

**Diagram sources**
- [pushgateway.go](file://pkg/collector/exporter/converter/pushgateway.go#L130-L182)
- [metric.go](file://pkg/influxdb-proxy/backend/influxdb/metric.go#L0-L217)

## Prometheus格式与内部格式转换逻辑
系统需在Prometheus文本格式与内部二进制格式之间进行双向转换，以满足暴露接口与高性能处理的需求。

### 内部格式 → Prometheus文本
使用`promfmt.FmtBytes`函数将`[]Metric`结构体数组格式化为标准Prometheus行协议输出：
```go
type Metric struct {
	Name   string
	Labels []Label
}
```
该函数按`{name}{label_set} value\n`格式逐行写入缓冲区，支持高并发安全输出。

### Prometheus文本 → 内部格式
通过解析器将文本流拆分为独立行，提取指标名、标签集与值，填充至`promMapper`结构体以便后续ETL处理。此过程由collector组件完成，支持动态重标签（relabeling）与过滤。

**Section sources**
- [promfmt.go](file://pkg/operator/common/promfmt/promfmt.go#L0-L43)
- [pushgateway.go](file://pkg/collector/exporter/converter/pushgateway.go#L130-L182)

## 自定义指标扩展指导
开发者可通过以下方式扩展自定义指标类型或修改现有结构：

1. **新增指标类型**：继承`prometheus.Collector`接口，实现`Describe()`与`Collect()`方法，注册至全局Registry。
2. **修改序列化逻辑**：在`exporter/converter`层添加新的转换规则，适配特定目标系统。
3. **调整标签策略**：通过`relabel.Config`配置动态添加、删除或重命名标签。
4. **性能优化建议**：避免高频创建临时对象，复用`sync.Pool`管理`Metric`实例；控制标签基数防止爆炸式增长。

**Section sources**
- [promfmt.go](file://pkg/operator/common/promfmt/promfmt.go#L13-L16)
- [builder.go](file://pkg/collector/internal/metricsbuilder/builder.go#L16-L20)

## 序列化样例
### JSON序列化样例
```json
{
  "metrics": {
    "cpu_usage": 85.6,
    "memory_used": 2147483648
  },
  "dimension": {
    "host": "server-01",
    "region": "gz"
  },
  "timestamp": 1700000000000
}
```

### Protobuf序列化样例
```protobuf
message MetricPoint {
  string name = 1;
  map<string, string> labels = 2;
  double value = 3;
  int64 timestamp_ms = 4;
}
```

上述格式分别用于HTTP API交互与内部高速通信通道。

**Section sources**
- [event.go](file://pkg/bkmonitorbeat/tasks/selfstats/event.go#L19-L23)
- [builder.go](file://pkg/collector/internal/metricsbuilder/builder.go#L16-L20)

## 结论
bkmonitor-datalink系统的Metric指标结构设计充分借鉴了Prometheus生态的最佳实践，同时针对大规模分布式环境进行了性能与可靠性优化。通过对核心字段的明确定义、多类型指标的支持以及高效的序列化机制，实现了灵活、可扩展的监控数据管道。未来可进一步引入OpenTelemetry标准，提升跨系统互操作性。