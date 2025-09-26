
# Configuration配置数据模式

<cite>
**本文档引用文件**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [config.go](file://pkg/bk-log-sidecar/config/config.go)
- [constant.go](file://pkg/bk-log-sidecar/config/constant.go)
- [config.go](file://pkg/bk-monitor-worker/config/config.go)
- [consul.go](file://pkg/bk-monitor-worker/store/consul/consul.go)
- [secret.go](file://pkg/collector/sidecar/secret.go)
- [config.go](file://pkg/collector/pipeline/config.go)
- [validator.go](file://pkg/collector/pipeline/validator.go)
- [validator.go](file://pkg/collector/processor/proxyvalidator/validator.go)
</cite>

## 目录
1. [引言](#引言)
2. [配置项层级组织与默认值管理](#配置项层级组织与默认值管理)
3. [环境变量覆盖机制](#环境变量覆盖机制)
4. [配置版本控制与变更追踪策略](#配置版本控制与变更追踪策略)
5. [基于Consul的配置监听与热更新实现](#基于consul的配置监听与热更新实现)
6. [配置校验规则（validator）与动态生效机制](#配置校验规则validator与动态生效机制)
7. [Kubernetes CRD配置资源定义与同步流程](#kubernetes-crd配置资源定义与同步流程)
8. [敏感信息加密处理方案](#敏感信息加密处理方案)
9. [配置文件YAML/JSON示例及迁移指南](#配置文件yamljson示例及迁移指南)

## 引言
本系统围绕蓝鲸智云监控平台的数据链路组件，构建了一套完整的Configuration配置管理体系。该体系涵盖从基础配置加载、运行时动态更新到安全存储的全生命周期管理，支持多层级配置结构、环境变量注入、分布式配置中心集成以及Kubernetes原生CRD扩展能力。通过Consul实现跨节点配置同步与热更新，并结合Secret机制保障敏感信息安全性。同时，系统内置了严格的配置校验规则和灵活的验证器插件架构，确保配置数据的合法性与一致性。

## 配置项层级组织与默认值管理
系统采用分层配置模型，将配置划分为多个逻辑模块，每个模块负责特定功能域的参数设置。核心配置结构包括日志采集、消息队列、存储后端、HTTP服务接口等。各模块内部进一步细分子配置项，形成树状层级结构。例如`store.redis`路径下包含`mode`、`sentinel`、`standalone`等多种部署模式的相关参数。

所有配置项均通过全局变量暴露，并在初始化阶段赋予合理的默认值。这些默认值既保证了系统的可运行性，又兼顾生产环境的安全性和性能要求。例如Redis连接超时时间为10秒，日志最大保留天数为1天，数据库最大空闲连接数为10个。这种设计使得用户可以在不修改任何配置的情况下快速启动服务，同时也便于后续按需调整。

```mermaid
flowchart TD
A["配置加载入口"] --> B["读取配置文件 bmw.yaml"]
B --> C["解析Viper配置对象"]
C --> D["初始化各模块变量"]
D --> E["日志模块: LoggerLevel, MaxSize..."]
D --> F["Broker模块: Redis连接参数"]
D --> G["存储模块: MySQL, Consul, BBolt"]
D --> H["Worker调度参数"]
D --> I["API网关与加密密钥"]
```

**图源**
- [config.go](file://pkg/bk-monitor-worker/config/config.go#L50-L477)

**本节来源**
- [config.go](file://pkg/bk-monitor-worker/config/config.go#L50-L477)

## 环境变量覆盖机制
系统支持通过环境变量对配置文件中的值进行覆盖，优先级高于静态配置文件。这一机制特别适用于容器化部署场景，允许在不同环境中动态注入配置而无需重建镜像。环境变量命名遵循前缀+路径转换规则：使用`BMW_`作为统一前缀，配置项的嵌套路径用下划线代替点号表示。例如`log.level`对应环境变量`BMW_LOG_LEVEL`。

该功能由Viper库自动完成绑定，开发者只需调用`viper.AutomaticEnv()`并设置前缀即可启用。系统还通过`SetEnvKeyReplacer(strings.NewReplacer(".", "_"))`注册键名替换器，实现路径到环境变量名称的无缝映射。此外，部分特殊配置如Pod标签键也支持通过环境变量自定义，默认值可通过`GetEnvDefault`函数设定。

**本节来源**
- [config.go](file://pkg/bk-monitor-worker/config/config.go#L450-L477)
- [constant.go](file://pkg/bk-log-sidecar/config/constant.go#L50-L60)

## 配置版本控制与变更追踪策略
系统实现了基于外部配置中心的版本控制机制，主要依赖Consul作为分布式KV存储来保存配置状态。每次配置变更都会记录其`ModifyIndex`，这是一个由Consul维护的单调递增序列号，可用于判断配置是否发生变化。当客户端请求获取配置时，会携带上一次的`ModifyIndex`进行长轮询，一旦发现索引更新即触发重新加载。

对于关键配置如采集任务或路由规则，系统还会在本地持久化一份快照，并记录最后更新时间戳。通过对比远程与本地元数据差异，可以精确追踪配置的历史变更轨迹。此外，所有配置操作（增删改）均会被记录到日志中，包含操作类型、影响范围及执行结果，为审计和故障排查提供依据。

```mermaid
sequenceDiagram
participant App as 应用程序
participant Client as Consul客户端
participant Server as Consul服务器
App->>Client : Get(key, lastIndex)
Client->>Server : HTTP GET /v1/kv/key?index=lastIndex
alt 配置未变
Server -->> Client : 保持连接直到超时或有更新
Server -->> Client : 返回新值和newIndex
else 配置已更新
Server -->> Client : 立即返回新值和newIndex
end
Client-->>App : 返回配置数据和newIndex
App->>App : 应用新配置并更新本地index
```

**图源**
- [consul.go](file://pkg/bk-monitor-worker/store/consul/consul.go#L100-L115)

**本节来源**
- [consul.go](file://pkg/bk-monitor-worker/store/consul/consul.go#L83-L115)

## 基于Consul的配置监听与热更新实现
系统通过封装Consul API实现了高可用的配置监听机制。`GetInstance()`函数确保整个进程中只有一个Consul连接实例，避免资源浪费。该实例封装了`Put`、`Get`、`Delete`等基本操作，并集成指标上报功能用于监控调用频次和延迟。

热更新流程如下：首先创建一个长期运行的goroutine监听指定前缀下的KV变化；每当检测到相关键被修改，立即触发回调函数重新加载配置；然后通知各个业务组件刷新内部状态；最后平滑切换至新配置而不中断服务。此过程完全异步非阻塞，不影响主流程性能。

值得注意的是，写入操作需要传入`modifyIndex`以实现CAS（Compare-And-Swap）语义，防止并发写冲突。读取操作则返回当前的`ModifyIndex`供下次监听使用，形成完整的变更检测闭环。

```mermaid
classDiagram
class Instance {
+Ctx context.Context
+Client *consulUtils.Instance
+APIClient *api.Client
+Open() error
+Put(key, val, modifyIndex, expiration) error
+Get(key) (uint64, []byte, error)
+Delete(key) error
+ListKeysWithPrefix(prefixPath) ([]string, error)
+Close() error
}
class Store {
<<interface>>
+Put(key, val, expiration) error
+Get(key) ([]byte, error)
+Delete(key) error
+Close() error
}
Instance ..|> Store : 实现
Instance --> api.Client : 使用
Instance --> consulUtils.Instance : 使用
```

**图源**
- [consul.go](file://pkg/bk-monitor-worker/store/consul/consul.go#L30-L142)

**本节来源**
- [consul.go](file://pkg/bk-monitor-worker/store/consul/consul.go#L30-L142)

## 配置校验规则（validator）与动态生效机制
系统内置多层次配置校验机制，确保输入数据的合法性。核心校验逻辑集中在`proxyvalidator`包中，定义了针对不同数据类型的验证器接口：

```go
type Validator interface {
    Validate(*define.ProxyData) error
}
```

具体实现包括时间序列数据校验器`timeSeriesValidator`和事件数据校验器`eventValidator`。前者检查`metrics`字段是否存在且为浮点数映射，维度名称符合命名规范；后者验证`target`、`event_name`等必填字段。时间戳校验支持防未来偏移保护，拒绝超过预设阈值的时间数据。

校验规则本身也可配置化，通过`Config`结构体传入参数如`MaxFutureTimeOffset`。系统根据`version`和`type`字段选择合适的验证器实例，实现策略的动态切换。若版本不匹配则返回空校验器，兼容旧版数据格式。

```mermaid
flowchart TD
Start([收到ProxyData]) --> Parse["解析JSON数据"]
Parse --> CheckType{"数据类型?"}
CheckType --> |TimeSeries| ValidateMetrics["校验metrics字段"]
CheckType --> |Event| ValidateTarget["校验target/event_name"]
ValidateMetrics --> ValidateDimension["校验dimension命名"]
ValidateTarget --> ValidateDimension
ValidateDimension --> ValidateTimestamp["校验timestamp有效性"]
ValidateTimestamp --> Normalize["标准化字段类型"]
Normalize --> Success["标记ProxyMetricType/ProxyEventType"]
Success --> End([返回nil])
ErrorPath[任意校验失败] --> Fail["返回错误信息"]
```

**图源**
- [validator.go](file://pkg/collector/processor/proxyvalidator/validator.go#L27-L292