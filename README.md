# DDD Frame Archetype Standard

面向较完整业务服务的 Spring Boot DDD（领域驱动设计）工程骨架。除分层结构外，示例还覆盖持久化、Redis、消息、任务与分库分表等常见集成点。

## 模块说明

| 模块 | 职责 |
| --- | --- |
| `ddd-frame-archetype-std-app` | 应用启动、配置和运行环境装配。 |
| `ddd-frame-archetype-std-domain` | 业务规则、聚合、实体和值对象。 |
| `ddd-frame-archetype-std-trigger` | HTTP、定时任务、消息消费等入站入口。 |
| `ddd-frame-archetype-std-infrastructure` | MyBatis、Redis、消息和外部系统适配。 |
| `ddd-frame-archetype-std-types` | 共享异常、响应模型、枚举与通用类型。 |
| `ddd-frame-archetype-std-api` | 对外暴露的服务契约。 |
| `scaffold-std` | 标准骨架的 Maven Archetype 模板。 |

## 快速开始

需要 JDK 8+ 与 Maven 3.8+。

```bash
mvn clean verify
mvn -pl ddd-frame-archetype-std-app -am spring-boot:run
```

启动前应在 `ddd-frame-archetype-std-app/src/main/resources` 中配置 MySQL、Redis、RocketMQ 及分片数据源。`docs/dev-ops` 提供本地环境与样例数据，生产环境请使用独立、安全的配置与凭据。

## 分层约定

领域模型保持技术无关；`trigger` 负责接收外部输入，`infrastructure` 负责技术实现，`app` 只负责装配和运行。新增业务应优先在 `domain` 中表达规则，再通过适配器连接外部系统。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
