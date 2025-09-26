# CRD资源扩展

<cite>
**本文档引用的文件**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [groupversion_info.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/groupversion_info.go)
- [zz_generated.deepcopy.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/zz_generated.deepcopy.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)
- [update-codegen.sh](file://pkg/bk-log-sidecar/hack/update-codegen.sh)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml)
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
本手册旨在指导开发者为operator组件添加新的自定义资源类型，基于现有的v1alpha1 API组。文档详细说明了Go类型定义、DeepCopy代码生成、控制器逻辑实现以及Webhook验证集成，并提供创建一个新的监控配置资源（如PrometheusTarget）的端到端示例。

## 项目结构
项目结构遵循Kubernetes Operator的标准布局，主要包含API定义、控制器逻辑和客户端生成代码。

```mermaid
graph TD
A[根目录] --> B[pkg]
B --> C[bk-log-sidecar]
C --> D[api\bk.tencent.com\v1alpha1]
C --> E[controllers]
C --> F[hack]
```

**图表来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

**章节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

## 核心组件
核心组件包括CRD的Go类型定义、DeepCopy代码生成器、控制器逻辑及RBAC权限配置。

**章节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [zz_generated.deepcopy.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/zz_generated.deepcopy.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

## 架构概述
系统架构围绕Kubernetes CRD展开，通过Controller监听资源变化并执行相应操作。

```mermaid
graph LR
A[用户定义CR] --> B[Kubernetes API Server]
B --> C[Controller Manager]
C --> D[BkLogConfigReconciler]
D --> E[处理业务逻辑]
E --> F[更新状态]
```

**图表来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

## 详细组件分析
### BkLogConfig类型分析
BkLogConfig是CRD的核心类型，定义了日志配置的规范和状态。

#### 类图
```mermaid
classDiagram
class BkLogConfig {
+TypeMeta TypeMeta
+ObjectMeta ObjectMeta
+Spec BkLogConfigSpec
+Status BkLogConfigStatus
+IsNeedMatchType() bool
+IsContainerType() bool
+IsNodeType() bool
+IsMatchBkEnv() bool
}
class BkLogConfigSpec {
+DataId int64
+Input string
+Path []string
+ExcludeFiles []string
+Encoding string
+Package bool
+ScanFrequency string
+CloseInactive string
+IgnoreOlder string
+CleanInactive string
+Multiline MultilineConfig
+ExtMeta map[string]string
+LogConfigType string
+AllContainer bool
+Namespace string
+NamespaceSelector NamespaceSelector
+WorkloadType string
+WorkloadName string
+ContainerNameMatch []string
+ContainerNameExclude []string
+LabelSelector LabelSelector
+AnnotationSelector LabelSelector
+Delimiter string
+Filters []Filter
+AddPodLabel bool
+AddPodAnnotation bool
+IsBcsConfig bool
+ExtOptions map[string]runtime.RawExtension
}
class BkLogConfigStatus {
}
BkLogConfig "1" -- "1" BkLogConfigSpec : 包含
BkLogConfig "1" -- "1" BkLogConfigStatus : 包含
```

**图表来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)

#### 序列图
```mermaid
sequenceDiagram
participant User as 用户
participant API as Kubernetes API Server
participant Controller as BkLogConfigReconciler
participant Sidecar as BkLogSidecar
User->>API : 创建/更新BkLogConfig
API->>Controller : 发送事件
Controller->>Controller : Reconcile逻辑
Controller->>Sidecar : 调用deleteConfigByName
Controller->>Sidecar : 调用generateActualBkLogConfig
Sidecar-->>Controller : 返回结果
Controller-->>API : 更新状态
API-->>User : 响应完成
```

**图表来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

### 控制器逻辑分析
控制器负责监听BkLogConfig资源的变化并执行相应的业务逻辑。

#### 流程图
```mermaid
flowchart TD
Start([开始]) --> GetResource["获取BkLogConfig资源"]
GetResource --> CheckExist{"资源存在?"}
CheckExist --> |否| DeleteConfig["删除配置"]
CheckExist --> |是| DeleteConfig["删除旧配置"]
DeleteConfig --> GenerateConfig["生成新配置"]
GenerateConfig --> ReloadAgent["重载代理"]
ReloadAgent --> End([结束])
style DeleteConfig fill:#f9f,stroke:#333
style GenerateConfig fill:#bbf,stroke:#333
```

**图表来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

**章节来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

## 依赖分析
系统依赖于Kubernetes API、controller-runtime库及其他内部模块。

```mermaid
graph TD
A[BkLogConfig] --> B[metav1]
A --> C[runtime]
A --> D[config]
E[BkLogConfigReconciler] --> F[client.Client]
E --> G[runtime.Scheme]
E --> H[BkLogSidecar]
```

**图表来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

**章节来源**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

## 性能考虑
在设计CRD时需考虑以下性能因素：
- 避免频繁的API调用
- 合理设置缓存策略
- 优化资源查询范围

## 故障排除指南
常见问题及解决方案：
- **资源未生效**：检查控制器是否正常运行
- **配置不正确**：验证CRD定义与实际需求匹配
- **权限不足**：确认RBAC配置正确

**章节来源**
- [bklogconfig_controller.go](file://pkg/bk-log-sidecar/controllers/bklogconfig_controller.go)

## 结论
通过本手册，开发者可以顺利地为operator组件添加新的自定义资源类型，确保系统的可扩展性和稳定性。