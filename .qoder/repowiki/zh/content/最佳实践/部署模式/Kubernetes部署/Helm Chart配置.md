
# Helm Chart配置

<cite>
**本文档引用的文件**  
- [Chart.yaml](file://pkg/bk-log-sidecar/helm/Chart.yaml)
- [values.yaml](file://pkg/bk-log-sidecar/helm/values.yaml)
- [configmap.yaml](file://pkg/bk-log-sidecar/helm/templates/configmap.yaml)
- [daemonset.yaml](file://pkg/bk-log-sidecar/helm/templates/daemonset.yaml)
- [rbac.yaml](file://pkg/bk-log-sidecar/helm/templates/rbac.yaml)
- [serviceaccount.yaml](file://pkg/bk-log-sidecar/helm/templates/serviceaccount.yaml)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml)
</cite>

## 目录

1. [介绍](#介绍)  
2. [项目结构](#项目结构)  
3. [核心组件](#核心组件)  
4. [架构概览](#架构概览)  
5. [详细组件分析](#详细组件分析)  
6. [依赖分析](#依赖分析)  
7. [性能考虑](#性能考虑)  
8. [故障排除指南](#故障排除指南)  
9. [结论](#结论)

## 介绍
本文档系统讲解Helm Chart在`bk-log-sidecar`模块中的目录结构与模板语法应用，重点分析`values.yaml`的参数化设计原则。说明如何通过`Chart.yaml`定义元数据和依赖关系，并利用模板函数实现环境差异化配置。指导用户根据实际部署需求调整副本数、资源限制和健康检查探针等关键参数。同时提供安全最佳实践，包括敏感信息加密存储和RBAC权限最小化配置。

## 项目结构
`bk-log-sidecar`的Helm Chart位于`pkg/bk-log-sidecar/helm`目录下，包含标准的Helm结构：`Chart.yaml`定义元数据，`values.yaml`提供默认配置，`templates/`目录存放Kubernetes资源模板，其中`crds/`子目录用于管理自定义资源定义（CRD）。

```mermaid
graph TD
A[Helm Chart]
A --> B[Chart.yaml]
A --> C[values.yaml]
A --> D[templates/]
D --> E[configmap.yaml]
D --> F[daemonset.yaml]
D --> G[rbac.yaml]
D --> H[serviceaccount.yaml]
D --> I[crds/]
I --> J[crd-bklogconfigs.yaml]
```

**Diagram sources**  
- [Chart.yaml](file://pkg/bk-log-sidecar/helm/Chart.yaml#L1-L10)
- [values.yaml](file://pkg/bk-log-sidecar/helm/values.yaml#L1-L5)
- [configmap.yaml](file://pkg/bk-log-sidecar/helm/templates/configmap.yaml#L1-L20)
- [daemonset.yaml](file://pkg/bk-log-sidecar/helm/templates/daemonset.yaml#L1-L30)

**Section sources**  
- [Chart.yaml](file://pkg/bk-log-sidecar/helm/Chart.yaml#L1-L10)
- [values.yaml](file://pkg/bk-log-sidecar/helm/values.yaml#L1-L5)

## 核心组件
本Chart的核心组件包括：
- **DaemonSet**：确保每个节点运行一个日志采集Sidecar实例
- **ConfigMap**：存储Sidecar的配置文件
- **ServiceAccount & RBAC**：为Sidecar提供访问Kubernetes API所需的最小权限
- **CRD (BkLogConfig)**：定义日志采集的自定义资源类型

这些组件通过Helm模板动态渲染，支持多环境部署。

**Section sources**  
- [daemonset.yaml](file://pkg/bk-log-sidecar/helm/templates/daemonset.yaml#L1-L100)
- [configmap.yaml](file://pkg/bk-log-sidecar/helm/templates/configmap.yaml#L1-L50)
- [rbac.yaml](file://pkg/bk-log-sidecar/helm/templates/rbac.yaml#L1-L40)
- [serviceaccount.yaml](file://pkg/bk-log-sidecar/helm/templates/serviceaccount.yaml#L1-L20)

## 架构概览
该Helm Chart采用典型的Sidecar模式，通过DaemonSet在每个节点上部署日志采集器，并通过RBAC机制保障安全性。配置通过ConfigMap注入，行为由CRD `BkLogConfig` 控制。

```mermaid
graph TB
subgraph "Kubernetes Cluster"
DS[DaemonSet]
CM[ConfigMap]
SA[ServiceAccount]
RBAC[RBAC Role/Binding]
CRD[CRD: BkLogConfig]
end
DS --> CM : 使用配置
DS --> SA : 使用身份
SA --> RBAC : 绑定权限
CRD --> DS : 驱动配置生成
```

**Diagram sources**  
- [daemonset.yaml](file://pkg/bk-log-sidecar/helm/templates/daemonset.yaml#L1-L100)
- [configmap.yaml](file://pkg/bk-log-sidecar/helm/templates/configmap.yaml#L1-L50)
- [rbac.yaml](file://pkg/bk-log-sidecar/helm/templates/rbac.yaml#L1-L40)
- [serviceaccount.yaml](file://pkg/bk-log-sidecar/helm/templates/serviceaccount.yaml#L1-L20)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml#L1-L200)

## 详细组件分析

### DaemonSet 配置分析
DaemonSet模板定义了Sidecar容器的镜像、资源限制、挂载卷及启动参数。通过`{{ .Values }}`引用`values.yaml`中的配置项，实现参数化部署。

#### 资源限制与请求
可通过`resources.limits`和`resources.requests`字段设置CPU和内存限制，建议生产环境明确指定以避免资源争抢。

#### 健康检查探针
配置了`livenessProbe`和`readinessProbe`，使用HTTP或Exec方式检测容器状态，确保服务稳定性。

```mermaid
flowchart TD
Start([Pod启动]) --> InitVolume["挂载主机路径<br/>如:/var/log, /data/bklog"]
InitVolume --> PullImage["拉取镜像<br/>{{ .Values.image.repository }}:{{ .Values.image.tag }}"]
PullImage --> SetEnv["设置环境变量<br/>从ConfigMap和Secret加载"]
SetEnv --> StartContainer["启动Sidecar容器"]
StartContainer --> LivenessProbe["执行存活探针检查"]
LivenessProbe --> ProbeSuccess{"检查成功?"}
ProbeSuccess --> |是| Running["正常运行"]
ProbeSuccess --> |否| Restart["重启容器"]
Running --> ReadinessProbe["执行就绪探针检查"]
ReadinessProbe --> Ready{"准备就绪?"}
Ready --> |是| ServeTraffic["接收流量"]
Ready --> |否| NotReady["暂不转发流量"]
```

**Diagram sources**  
- [daemonset.yaml](file://pkg/bk-log-sidecar/helm/templates/daemonset.yaml#L40-L100)

**Section sources**  
- [daemonset.yaml](file://pkg/bk-log-sidecar/helm/templates/daemonset.yaml#L1-L100)

### values.yaml 参数化设计
`values.yaml`文件集中定义了所有可配置参数，遵循分层命名规范，便于覆盖和继承。

#### 主要参数分类：
- `image`: 镜像仓库、标签、拉取策略
- `resources`: CPU/内存请求与限制
- `nodeSelector`, `tolerations`: 节点调度策略
- `logConfig`: 日志采集路径、格式、过滤规则
- `securityContext`: 安全上下文配置

支持通过`--set key=value`或自定义values文件进行环境差异化配置。

**Section sources**  
- [values.yaml](file://pkg/bk-log-sidecar/helm/values.yaml#L1-L100)

### Chart.yaml 元数据与依赖
`Chart.yaml`定义了Chart的基本信息，如名称、版本、API版本等。若Sidecar依赖其他Chart（如Prometheus Exporter），可在`dependencies`字段声明。

当前Chart未显式声明外部依赖，但依赖于CRD `BkLogConfig` 的存在，通常由Operator先行安装。

**Section sources**  
- [Chart.yaml](file://pkg/bk-log-sidecar/helm/Chart.yaml#L1-L20)

## 依赖分析
该Chart内部组件间依赖清晰：
- DaemonSet 依赖 ConfigMap 提供配置
- DaemonSet 依赖 ServiceAccount 进行身份认证
- ServiceAccount 依赖 RBAC 角色绑定获取权限
- Sidecar逻辑依赖 CRD `BkLogConfig` 实现动态配置发现

无外部Chart依赖，但需确保CRD已注册至集群。

```mermaid
graph LR
DS --> CM
DS --> SA
SA --> RB
RB --> R
DS --> CRD
```

**Diagram sources**  
- [daemonset.yaml](file://pkg/bk-log-sidecar/helm/templates/daemonset.yaml#L1-L100)
- [configmap.yaml](file://pkg/bk-log-sidecar/helm/templates/configmap.yaml#L1-L50)
- [rbac.yaml](file://pkg/bk-log-sidecar/helm/templates/rbac.yaml#L1-L40)
- [serviceaccount.yaml](file://pkg/bk-log-sidecar/helm/templates/serviceaccount.yaml#L1-L20)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml#L1-L200)

**Section sources**  
- [rbac.yaml](file://pkg/bk-log-sidecar/helm/templates/rbac.yaml#L1-L40)
- [serviceaccount.yaml](file://pkg/bk-log-sidecar/helm/templates/serviceaccount.yaml#L1-L20)

## 性能考虑
- **资源限制**：合理设置`resources`防止资源耗尽
- **日志采集范围