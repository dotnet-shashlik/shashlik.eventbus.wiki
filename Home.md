# Shashlik.EventBus Wiki

基于 .NET 8+ 的开源事件总线解决方案，采用异步确保（本地消息表）思路，提供分布式事务最终一致性、延迟事件支持。

## 文档目录

- [架构设计](./Architecture)
- [配置参考](./Configuration)
- [事件发布](./Event.Publish)
- [事件订阅](./Event.Subscribe)

### 消息存储

- [关系型数据库存储](./Storage.RelationDb) — MySQL / PostgreSQL / SqlServer / Sqlite / Oracle 等
- [MongoDB 存储](./Storage.MongoDb)

### 消息传输

- [RabbitMQ](./Transfer.RabbitMQ)
- [Kafka](./Transfer.Kafka)
- [Pulsar](./Transfer.Pulsar)
- [Redis Stream](./Transfer.Redis)

### 其他

- [Dashboard](./Dashboard)
- [扩展接口](./Extensibility)

---

**已废弃页面：**

- ~~[MySql](./Storage.MySql)~~ → 已合并到 [关系型数据库存储](./Storage.RelationDb)
- ~~[PostgreSql](./Storage.PostgreSql)~~ → 已合并到 [关系型数据库存储](./Storage.RelationDb)
- ~~[SqlServer](./Storage.SqlServer)~~ → 已合并到 [关系型数据库存储](./Storage.RelationDb)
- ~~[Sqlite](./Storage.Sqlite)~~ → 已合并到 [关系型数据库存储](./Storage.RelationDb)
