
# Kubernetes集成故障排查

<cite>
**本文档引用文件**  
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)
- [runtime_containerd.go](file://pkg/bk-log-sidecar/controllers/runtime_containerd.go)
- [k8s.go](file://pkg/bk-log-sidecar/utils/k8s.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文档旨在为Kubernetes集成过程中常见的CRD资源定义错误、Operator控制器异常以及Pod自动注入失败等问题提供系统化的故障排查方案。通过深入分析自定义资源定义（CRD）、控制器协调循环机制和Sidecar注入Webhook调用流程，帮助用户快速定位并解决从API Server到控制器的完整调用链问题。

## 项目结构
本项目的目录结构清晰地划分了不同功能模块，主要包括日志侧车（bk-log-sidecar）、监控工作器（bk-monitor-worker）等关键组件。其中与Kubernetes集成最相关的部分位于`pkg/bk-log-sidecar`目录下，该目录包含了CRD定义、控制器实现及运行时支持等功能。

```mermaid
graph TD
subgraph "核心组件"
A[pkg/bk-log-sidecar]
B[pkg/operator]
C[pkg/collector]
end
subgraph "API定义"
D[api/bk.tencent.com/v1alpha1]
E[controllers]
F[config]
end
subgraph "工具与辅助"
G[utils]
H[define]
I[hack]
end
A --> D
A --> E
A --> F
A --> G
A --> H
A --> I
```

**图示来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)

**节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)

## 核心组件
文档中涉及的核心组件包括BkLogConfig CRD、BkLogConfigReconciler控制器以及BkLogSidecar主服务。这些组件共同实现了日志配置的动态管理和Sidecar容器的自动化注入功能。

**节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)

## 架构概述
整个系统采用典型的Operator模式设计，通过监听Kubernetes集群中的自定义资源变化来触发相应的处理逻辑。当检测到新的BkLogConfig资源创建或更新时，控制器会重新生成实际的日志采集配置，并通知代理程序进行重载。

```mermaid
sequenceDiagram
participant API as Kubernetes API Server
participant Controller as BkLogConfigReconciler
participant Sidecar as BkLogSidecar
participant Agent as bkunifylogbeat
API->>Controller : 创建/更新BkLogConfig
Controller->>Sidecar : 触发generateActualBkLogConfig
Sidecar->>Sidecar : 匹配Pod和容器
Sidecar->>Sidecar : 生成实际配置
Sidecar->>Agent : reloadBkunifylogbeat
Agent-->>Sidecar : 配置重载完成
Sidecar-->>Controller : 处理完成
```

**图示来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)

## 详细组件分析
### BkLogConfig CRD分析
BkLogConfig是用于定义日志采集规则的自定义资源，其结构包含Spec和Status两个主要部分。Spec字段描述了期望的状态，如数据ID、输入源路径、编码格式等；而Status则记录了当前观测到的状态信息。

#### 类图展示
```mermaid
classDiagram
class BkLogConfig {
+TypeMeta
+ObjectMeta
+Spec BkLogConfigSpec
+Status BkLogConfigStatus
}
class BkLogConfigSpec {
+DataId int64
+Input string
+Path []string
+Encoding string
+LogConfigType string
+NamespaceSelector NamespaceSelector
+WorkloadType string
+ContainerNameMatch []string
}
class BkLogConfigStatus {
}
BkLogConfig --> BkLogConfigSpec
BkLogConfig --> BkLogConfigStatus
```

**图示来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)

### 控制器协调循环分析
BkLogConfigReconciler负责监听BkLogConfig资源的变化事件，并执行相应的协调操作。每当