# Redis Stream

NuGet：`Shashlik.EventBus.Redis`

`Shashlik.EventBus.Redis` 使用 [FreeRedis](https://github.com/2881099/FreeRedis) 作为基础工具包。

## 注册方式

### 方式一：手动配置

```csharp
services.AddEventBus()
    .AddRedisMQ(r =>
    {
        r.RedisClientFactory = sp => sp.GetRequiredService<RedisClient>();
        r.MaxLength = 10000;
        r.ConsumerPoolSize = 4;
    });
```

### 方式二：使用默认配置

```csharp
services.AddEventBus()
    .AddRedisMQ();
```

默认会从 DI 容器中获取 `RedisClient` 实例（`ServiceProvider.GetService<RedisClient>()`）。

## 配置项 EventBusRedisMQOptions

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `RedisClientFactory` | `sp => sp.GetService<RedisClient>()` | RedisClient 实例获取工厂 |
| `MaxLength` | `10000` | 每个 Stream 消息堆积最大数量，防止内存溢出 |
| `ConsumerPoolSize` | `4` | 每个 EventHandler 的并发消费者数量，大于 1 时 Redis Streams 自动在同一 consumer group 内分发消息 |
| `MaxLengthFactory` | `null` | 消息堆积最大数量动态配置器，优先级高于 `MaxLength`，可根据不同事件配置不同数量 |

## 内部机制

- 使用 Redis Streams 的 Consumer Group 机制，每个 EventHandler 对应一个 Consumer Group
- 同一 Consumer Group 内多个消费者（`{handlerName}#{index}`）自动分担消息
- 消息处理成功后 `XAck` 确认
- 启动时自动创建 Consumer Group（`XGroupCreate`，已存在则忽略）
- `MaxLength` 通过 `XAdd` 的 `MAXLEN` 限制 Stream 长度
