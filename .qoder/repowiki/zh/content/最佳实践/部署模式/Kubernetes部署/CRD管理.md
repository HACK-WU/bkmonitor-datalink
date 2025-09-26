
# CRD管理

<cite>
**本文档引用的文件**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml)
- [groupversion_info.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/groupversion_info.go)
- [constant.go](file://pkg/bk-log-sidecar/config/constant.go)
- [bklog_sidecar.go](file://pkg/bk-log-sidecar/controllers/bklog_sidecar.go)
</cite>

## 目录
1. [简介](#简介)
2. [CRD设计与实现](#crd设计与实现)
3. [bklogconfig资源结构定义](#bklogconfig资源结构定义)
4. [API类型文件声明](#api类型文件声明)
5. [CRD YAML清单注册流程](#crd-yaml清单注册流程)
6. [资源版本控制策略](#资源版本控制策略)
7. [验证模式与高级配置](#验证模式与高级配置)
8. [自定义资源操作示例](#自定义资源操作示例)

## 简介
本文档深入解析Custom Resource Definition（CRD）的设计与实现，重点介绍bklogconfig资源的结构定义和字段含义。说明如何通过API类型文件声明自定义资源模式，以及CRD YAML清单文件在集群中的注册流程。展示资源版本控制策略（v1alpha1/v1beta1），并解释验证模式、默认值和保留策略等高级配置选项。提供实际示例演示创建、更新和删除自定义资源的操作命令。

## CRD设计与实现
Custom Resource Definition（CRD）是Kubernetes扩展API的核心机制，允许用户定义自定义资源类型。在本项目中，bklogconfig资源通过CRD机制实现日志采集配置的声明式管理。CRD的设计遵循Kubernetes API约定，包含Group、Version和Kind三个核心要素。

CRD实现基于controller-runtime框架，通过kubebuilder工具生成代码骨架。`+kubebuilder`注解用于指导代码生成器创建必要的API注册、序列化和验证代码。CRD的生命周期由Kubernetes API服务器管理，支持Namespaced作用域，确保资源隔离性。

**Section sources**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L1-L20)
- [groupversion_info.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/groupversion_info.go#L1-L10)

## bklogconfig资源结构定义
bklogconfig资源采用标准的Kubernetes资源结构，包含TypeMeta、ObjectMeta、Spec和Status四个主要部分。Spec字段定义了日志采集的期望状态，包含数据ID、输入源、路径匹配、编码格式等配置项。Status字段记录资源的观察状态，目前为空占位符。

资源通过LogConfigType字段区分三种采集模式：std_log_config（标准输出）、container_log_config（容器日志）和node_log_config（节点日志）。匹配规则支持命名空间选择器、工作负载类型、容器名称匹配等多种条件，提供灵活的资源关联能力。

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
+ExcludeFiles []string
+Encoding string
+LogConfigType string
+NamespaceSelector NamespaceSelector
+LabelSelector LabelSelector
+Filters []Filter
+ExtOptions map[string]RawExtension
}
class BkLogConfigStatus {
}
BkLogConfig --> BkLogConfigSpec : "spec"
BkLogConfig --> BkLogConfigStatus : "status"
BkLogConfigSpec --> NamespaceSelector : "contains"
BkLogConfigSpec --> LabelSelector : "contains"
BkLogConfigSpec --> Filter : "contains"
```

**Diagram sources**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L23-L72)

**Section sources**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L23-L124)

## API类型文件声明
API类型文件位于`pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/`目录下，通过Go结构体定义资源模式。`bklogconfig_types.go`文件使用json标签控制序列化行为，确保字段正确映射到API对象。关键注解包括：
- `+kubebuilder:object:root=true` 标识根对象
- `+kubebuilder:subresource:status` 启用状态子资源
- `+kubebuilder:resource:path=bklogconfigs,singular=bklogconfig,scope=Namespaced` 定义资源属性
- `+genclient` 生成客户端代码

`groupversion_info.go`文件定义API组版本信息，注册SchemeBuilder用于类型注册。常量定义在`config/constant.go`中，如StdLogConfig、ContainerLogConfig等枚举值，确保类型安全。

**Section sources**
- [bklogconfig_types.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/bklogconfig_types.go#L1-L20)
- [groupversion_info.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/groupversion_info.go#L1-L45)
- [constant.go](file://pkg/bk-log-sidecar/config/constant.go#L1-L60)

## CRD YAML清单注册流程
CRD YAML清单文件`crd-bklogconfigs.yaml`位于helm模板目录中，通过Helm Chart部署到Kubernetes集群。该文件定义了bklogconfigs.bk.tencent.com自定义资源，包含以下关键配置：

- **group**: bk.tencent.com 指定API组
- **names**: 定义资源的复数、单数、种类名称
- **scope**: Namespaced 表示命名空间作用域
- **versions**: 支持v1alpha1版本，标记为served和storage
- **schema**: OpenAPI v3验证模式，描述所有字段类型和约束

部署时，Kubernetes API服务器验证CRD定义并创建相应的REST端点。控制器通过动态客户端或生成的客户端库与自定义资源交互，实现业务逻辑。

```mermaid
flowchart TD
A["编写CRD YAML清单"] --> B["通过kubectl或Helm部署"]
B --> C["Kubernetes API服务器验证"]
C --> D["创建REST端点"]
D --> E["控制器发现新资源类型"]
E --> F["开始监听资源事件"]
```

**Diagram sources**
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml#L1-L50)

**Section sources**
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml#L1-L200)

## 资源版本控制策略
项目采用渐进式版本控制策略，当前使用v1alpha1版本标识实验性API。版本控制体现在两个层面：

1. **CRD版本**: 在versions数组中声明多个版本，指定一个作为storage版本。未来可添加v1beta1版本进行向后兼容的演进。
2. **API组版本**: 通过groupversion_info.go中的SchemeGroupVersion常量定义，遵循语义化版本规范。

版本迁移时，建议使用转换 webhook 实现不同版本间的自动转换。当前实现中，v1alpha1版本已标记为storage:true，表示是持久化存储的主版本。

**Section sources**
- [groupversion_info.go](file://pkg/bk-log-sidecar/api/bk.tencent.com/v1alpha1/groupversion_info.go#L30-L38)
- [crd-bklogconfigs.yaml](file://pkg/bk-log-sidecar/helm/templates/crds/crd-bklogconfigs.yaml#L10-L20)

## 验证模式与高级配置
CRD定义中包含丰富的验证和高级配置选项：

- **验证模式**: 使用OpenAPI v3 schema验证字段类型、格式和约束。例如dataId为int64，encoding为string。
- **默认值**: 通过omitempty标签实现可选字段的默认省略。
- **保留策略**: ExtOptions字段使用`+kubebuilder:pruning:PreserveUnknownFields`注解，确保未知字段不被修剪