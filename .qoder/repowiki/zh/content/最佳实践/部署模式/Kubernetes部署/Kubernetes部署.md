
# Kubernetes部署

<cite>
**本文档引用的文件**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml)
- [main.go](file://pkg/bk-log-sidecar/main.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)
- [server.go](file://pkg/sliwebhook/server.go)
- [config.go](file://pkg/sliwebhook/config.go)
- [utils.go](file://pkg/sliwebhook/utils.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本文档全面介绍基于Kubernetes平台的云原生部署方式，利用Operator和Helm Chart实现自动化运维。重点解析Custom Resource Definition（CRD）定义文件，展示如何通过bklogconfig等自定义资源声明日志采集配置。说明Operator控制器的工作原理及其对资源生命周期的管理能力。提供Helm Chart模板结构分析，指导用户根据实际需求定制values.yaml配置。演示Webhook配置注入流程，保障Pod创建时自动注入sidecar容器。

## 项目结构
本项目采用模块化设计，主要包含日志侧车、监控工作器、采集器、操作符等多个功能模块。其中，`pkg/bk-log-sidecar`目录为核心组件之一，负责日志采集配置的管理和Sidecar容器的注入。`pkg/sliwebhook`模块则用于接收Prometheus告警并聚合为指标。

```mermaid
graph TD
subgraph "核心模块"
A[pkg/bk-log-sidecar]
B[pkg/sliwebhook]
C[pkg/operator]
D[pkg/collector]
end
subgraph "辅助工具"
E[scripts]
F[pkg/utils]
end
A --> G[Helm Charts]
B --> H[Prometheus]
C --> I[Custom Resources]
D --> J[Data Processing]
```

**图表来源**
- [main.go](file://pkg/bk-log-sidecar/main.go#L1-L122)
- [server.go](file://pkg/sliwebhook/server.go#L1-L208)

**章节来源**
- [main.go](file://pkg/bk-log-sidecar/main.go#L1-L122)
- [server.go](file://pkg/sliwebhook/server.go#L1-L208)

## 核心组件
本系统的核心组件包括BkLogConfig CRD、Operator控制器、Helm Chart以及SLI Webhook服务。这些组件协同工作，实现了从配置声明到自动化部署的完整闭环。

**章节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L1-L161)
- [server.go](file://pkg/sliwebhook/server.go#L1-L208)

## 架构概述
系统采用典型的Kubernetes Operator模式，通过自定义资源(BkLogConfig)声明日志采集需求，由Operator控制器监听资源变化并驱动Sidecar容器的配置更新。同时，SLI Webhook服务作为独立组件接收外部告警事件。

```mermaid
graph TB
subgraph "Kubernetes集群"
CRD[BkLogConfig CRD]
Operator[Operator控制器]
Sidecar[Sidecar容器]
end
subgraph "外部系统"
Prometheus[Prometheus]
Webhook[SLI Webhook]
end
Prometheus --> |告警推送| Webhook
CRD --> |资源变更| Operator
Operator --> |配置更新| Sidecar
Webhook --> |指标暴露| Prometheus
style CRD fill:#f9f,stroke:#333
style Operator fill:#bbf,stroke:#333
style Sidecar fill:#f96,stroke:#333
```

**图表来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L1-L161)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go#L1-L75)

## 详细组件分析

### BkLogConfig CRD分析
BkLogConfig是核心的自定义资源定义，用于声明日志采集配置。它包含了数据ID、输入源、路径匹配、编码格式等多种配置选项，并支持通过标签选择器精确匹配目标Pod。

```mermaid
classDiagram
class BkLogConfig {
+string dataId
+string input
+[]string path
+string encoding
+bool package
+int packageCount
+string scanFrequency
+string closeInactive
+string ignoreOlder
+string cleanInactive
+MultilineConfig multiline
+map[string]string extMeta
+string logConfigType
+bool allContainer
+string namespace
+NamespaceSelector namespaceSelector
+string workloadType
+string workloadName
+[]string containerNameMatch
+[]string containerNameExclude
+LabelSelector labelSelector
+LabelSelector annotationSelector
+string delimiter
+[]Filter filters
+bool addPodLabel
+bool addPodAnnotation
+bool isBcsConfig
+map[string]RawExtension extOptions
}
class BkLogConfigSpec {
+BkLogConfig config
}
class BkLogConfigStatus {
+string observedGeneration
+string conditions
}
BkLogConfig --> BkLogConfigSpec : "spec"
BkLogConfig --> BkLogConfigStatus : "status"
```

**图表来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L1-L161)

**章节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L1-L161)

### Operator控制器分析
Operator控制器负责监听BkLogConfig资源的变化，并相应地更新Sidecar容器的配置。当检测到资源创建、更新或删除时，控制器会触发配置重新生成和代理重载。

```mermaid
sequenceDiagram
participant K8sAPI as Kubernetes API
participant Controller as BkLogConfig控制器
participant Sidecar as BkLogSidecar
participant Agent as bkunifylogbeat
K8sAPI->>Controller : 资源变更事件
Controller->>Controller : 处理Reconcile请求
Controller->>Sidecar : 获取当前配置状态
Sidecar->>Sidecar : 生成实际配置
Sidecar->>Agent : 重载代理配置
Agent-->>Sidecar : 配置生效确认
Sidecar-->>Controller : 操作完成
Controller-->>K8sAPI : 更新资源状态
```

**图表来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go#L1-L75)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go#L1-L692)

**章节来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go#L1-L75)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go#L1-L692)

### Helm Chart结构分析
Helm Chart提供了标准化的部署方式，其CRD模板定义了BkLogConfig资源的结构和验证规则。通过values.yaml文件，用户可以灵活定制部署参数。

```mermaid
flowchart TD
    Start([Helm Install]) --> ParseValues["解析values.yaml"]
    ParseValues --> ValidateInput{"输入有效?"}
    ValidateInput -->|否| ReturnError["返回错误"]
    ValidateInput -->|是| RenderTemplates["渲染模板"]
    RenderTemplates --> ApplyCRD["应用CRD定义"]
    ApplyCRD --> CreateResources["创建自定义资源"]
    CreateResources --> WaitForReady["等待资源就绪"]
    WaitForReady --> End([部署完成])
    
    style Start fill:#f96