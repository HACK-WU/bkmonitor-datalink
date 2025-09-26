# LogRecord日志记录结构

<cite>
**本文档引用的文件**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)
- [log_config_type.go](file://pkg/bk-log-sidecar/define/log_config_type.go)
- [constant.go](file://pkg/bk-log-sidecar/config/constant.go)
- [record.go](file://pkg/collector/define/record.go)
- [k8s.go](file://pkg/bk-log-sidecar/utils/k8s.go)
</cite>

## 目录
1. [引言](#引言)
2. [LogRecord数据结构设计](#logrecord数据结构设计)
3. [元数据与正文内容分离存储](#元数据与正文内容分离存储)
4. [关键字段解析](#关键字段解析)
5. [Kubernetes环境下容器日志采集流程](#kubernetes环境下容器日志采集流程)
6. [日志标签继承与覆盖机制](#日志标签继承与覆盖机制)
7. [日志过滤、采样和脱敏功能实现](#日志过滤采样和脱敏功能实现)
8. [典型日志条目示例及Elasticsearch映射建议](#典型日志条目示例及elasticsearch映射建议)

## 引言
本文详细阐述了LogRecord日志记录的数据结构设计，重点说明元数据（metadata）与正文内容（content）分离存储的设计理念及其对性能和可扩展性的影响。同时解析了日志级别、来源标识、时间戳精度等关键字段的作用，并结合bk-log-sidecar组件说明Kubernetes环境下容器日志的采集与结构化处理流程。

## LogRecord数据结构设计
LogRecord的核心数据结构定义在`pkg/collector/define/record.go`中，主要由两个部分组成：元数据（Metadata）和实际数据（Data）。这种分离式设计使得系统能够高效地处理大规模日志数据流。

```mermaid
classDiagram
class Record {
+RecordType RecordType
+RequestType RequestType
+RequestClient RequestClient
+Token Token
+Metadata map[string]string
+Data any
}
class LogPushData {
+Data []string
+Labels map[string]string
}
Record --> LogPushData : "contains"
```

**图源**
- [record.go](file://pkg/collector/define/record.go#L135-L142)

**本节来源**
- [record.go](file://pkg/collector/define/record.go#L135-L142)

## 元数据与正文内容分离存储
LogRecord采用元数据与正文内容分离存储的设计理念，这一设计具有以下优势：

1. **性能优化**：通过将高频访问的元数据单独存放，减少了I/O操作开销。
2. **可扩展性增强**：允许独立扩展元数据索引和服务，提高查询效率。
3. **灵活性提升**：支持动态添加或修改元数据而无需改变核心数据结构。

该设计体现在`Record`结构体中的`Metadata`字段为`map[string]string`类型，用于存储各种附加信息；而`Data`字段则使用`any`类型来容纳不同类型的实际日志内容。

**本节来源**
- [record.go](file://pkg/collector/define/record.go#L140-L141)

## 关键字段解析
### 日志级别
日志级别通过`RecordType`枚举值表示，包括`RecordLogs`, `RecordTraces`, `RecordMetrics`等，用于区分不同类型的日志数据。

### 来源标识
`Source`常量定义了多种数据源，如`SourceOtlp`, `SourceJaeger`, `SourcePyroscope`等，用以标识日志的原始来源。

### 时间戳精度
时间戳精度由`ProfileMetadata`结构体中的`StartTime`和`EndTime`字段保证，提供了纳秒级的时间分辨率。

这些关键字段共同构成了完整的日志上下文信息，有助于后续分析和故障排查。

**本节来源**
- [record.go](file://pkg/collector/define/record.go#L135-L142)
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L25-L30)

## Kubernetes环境下容器日志采集流程
在Kubernetes环境中，`bk-log-sidecar`组件负责容器日志的采集工作。其主要流程如下：

1. **初始化**：启动时读取环境变量获取当前节点名称。
2. **缓存初始化**：建立容器缓存并定期更新。
3. **事件订阅**：监听容器运行时事件，如创建、删除等。
4. **配置生成**：根据匹配规则生成实际的日志采集配置。
5. **重载代理**：通知`bkunifylogbeat`重新加载新配置。

此过程确保了即使在高并发场景下也能准确无误地完成日志采集任务。

```mermaid
sequenceDiagram
participant Kubelet
participant ContainerRuntime
participant BkLogSidecar
participant Bkunifylogbeat
Kubelet->>ContainerRuntime : 创建容器
ContainerRuntime->>BkLogSidecar : 发送创建事件
BkLogSidecar->>BkLogSidecar : 匹配日志配置
BkLogSidecar->>Bkunifylogbeat : 生成并写入配置文件
Bkunifylogbeat->>Bkunifylogbeat : 重载配置开始采集
```

**图源**
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go#L100-L200)

**本节来源**
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go#L100-L200)
- [runtime.go](file://pkg/bk-log-sidecar/define/runtime.go#L10-L20)

## 日志标签继承与覆盖机制
日志标签的继承与覆盖机制通过`ExtMeta`字段实现。当一个Pod被创建时，它可以从命名空间或其他资源继承预设的标签集合。此外，用户还可以通过自定义注解方式覆盖默认设置。

具体来说，在`StdOutLogConfig.Config()`方法中实现了标签继承逻辑：
- 如果启用了`AddPodLabel`选项，则会从Pod标签中提取相关信息；
- 若存在`ExtMeta`配置，则优先使用后者提供的元数据。

这种方式既保持了灵活性又不失一致性。

**本节来源**
- [log_config_type.go](file://pkg/bk-log-sidecar/define/log_config_type.go#L50-L80)
- [k8s.go](file://pkg/bk-log-sidecar/utils/k8s.go#L50-L70)

## 日志过滤、采样和脱敏功能实现
日志过滤、采样和脱敏功能紧密集成于整个日志管道之中。它们分别通过以下几个方面实现：

- **过滤**：利用`Filters`数组指定条件表达式，仅保留符合条件的日志条目。
- **采样**：基于概率算法随机丢弃部分日志，减轻后端压力。
- **脱敏**：识别敏感信息模式并进行替换或加密处理。

例如，在`BkLogConfigSpec`中可以定义多组过滤规则，每条规则包含索引、键名及操作符等元素。

**本节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L40-L50)
- [processor.go](file://pkg/collector/processor/processor.go#L100-L150)

## 典型日志条目示例及Elasticsearch映射建议
### 典型日志条目JSON输出示例
```json
{
  "data": "error occurred in service",
  "ext": {
    "zone": "gz",
    "id": "my-id"
  },
  "timestamp": "2023-01-01T00:00:00Z"
}
```

### Elasticsearch映射配置建议
为了充分发挥Elasticsearch的优势，推荐采用以下映射策略：
- 将`data`字段设为`text`类型以便全文搜索；
- 使用`keyword`类型存储`ext`对象内的各个属性，便于精确匹配；
- 对`timestamp`启用日期检测功能，方便按时间范围查询。

这样不仅能加快检索速度还能降低存储成本。

**本节来源**
- [logs_test.go](file://pkg/collector/exporter/converter/logs_test.go#L30-L50)
- [es_mapping.go](file://pkg/unify-query/es/es_mapping.go#L20-L40)