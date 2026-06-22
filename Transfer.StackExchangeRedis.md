# Redis Stream (StackExchange.Redis)

NuGet：`Shashlik.EventBus.StackExchangeRedis`

`Shashlik.EventBus.StackExchangeRedis` 使用 [StackExchange.Redis](https://github.com/StackExchange/StackExchange.Redis) 作为基础工具包，提供：

- `AddStackExchangeRedisMQ`：基于 Redis Streams 的消息传输
- `AddStackExchangeRedisWorkerId`：基于 Redis 分布式协调的雪花 ID WorkerId 自动分配

两个扩展方法共用同一个 `EventBusStackExchangeRedisOptions` 实例和同一个 `IConnectionMultiplexer` 连接。

> 与 [FreeRedis 版本](./Transfer.Redis) 功能完全等价，仅底层客户端库不同。选择建议：
> - 已在项目中使用 FreeRedis → 选 `Shashlik.EventBus.Redis`
> - 已在项目中使用 StackExchange.Redis（如已注册 `IConnectionMultiplexer`）→ 选 `Shashlik.EventBus.StackExchangeRedis`
> - 新项目无历史包袱 → 推荐 `Shashlik.EventBus.StackExchangeRedis`，社区更活跃、API 更标准

## 注册方式

### 方式一：MQ + WorkerId 完整配置

```csharp
// 注册 IConnectionMultiplexer 单例
services.AddSingleton<IConnectionMultiplexer>(_ =>
    ConnectionMultiplexer.Connect("localhost:6379,abortConnect=false"));

services.AddEventBus()
    .AddStackExchangeRedisMQ(r =>
    {
        r.MaxLength = 10000;
        r.ConsumerPoolSize = 4;
    })
    .AddStackExchangeRedisWorkerId(r =>
    {
        r.AppName = "OrderService";
    });
```

### 方式二：仅使用 MQ

```csharp
services.AddEventBus()
    .AddStackExchangeRedisMQ();
```

`AddStackExchangeRedisMQ` 默认从 DI 容器中获取 `IConnectionMultiplexer` 实例（`ServiceProvider.GetService<IConnectionMultiplexer>()`）。

### 方式三：仅使用 WorkerId

```csharp
services.AddEventBus()
    .AddStackExchangeRedisWorkerId(r =>
    {
        r.AppName = "OrderService";
    });
```

> WorkerId 功能在多实例部署时尤其有用，详见 [配置参考 - ID 生成器](./Configuration#id-生成器)。

### 方式四：自定义 IConnectionMultiplexer 工厂

```csharp
services.AddEventBus()
    .AddStackExchangeRedisMQ(r =>
    {
        r.ConnectionMultiplexerFactory = sp =>
        {
            // 可在此处自定义 ConfigurationOptions（密码、SSL、集群、超时等）
            var options = ConfigurationOptions.Parse("localhost:6379,abortConnect=false");
            options.Password = "your-password";
            options.ConnectTimeout = 5000;
            return ConnectionMultiplexer.Connect(options);
        };
    });
```

## 配置项 `EventBusStackExchangeRedisOptions`

| 配置项 | 默认值 | 适用 | 说明 |
|--------|--------|------|------|
| `ConnectionMultiplexerFactory` | `sp => sp.GetService<IConnectionMultiplexer>()` | MQ + WorkerId | `IConnectionMultiplexer` 实例获取工厂，MQ 与 WorkerId 共享 |
| `AppName` | `"DEFAULT"` | WorkerId | WorkerId 分配的应用标识，不同 AppName 互不干扰 |
| `MaxLength` | `10000` | MQ | 每个 Stream 消息堆积最大数量，防止内存溢出 |
| `ConsumerPoolSize` | `4` | MQ | 每个 EventHandler 的并发消费者数量，大于 1 时 Redis Streams 自动在同一 consumer group 内分发消息 |
| `MaxLengthFactory` | `null` | MQ | 消息堆积最大数量动态配置器，优先级高于 `MaxLength`，可根据不同事件配置不同数量 |

## 消息传输 (MQ) 内部机制

- 使用 Redis Streams 的 Consumer Group 机制，每个 EventHandler 对应一个 Consumer Group
- 同一 Consumer Group 内多个消费者（`{handlerName}#{index}`）自动分担消息
- 消息处理成功后 `XAck`（`StreamAcknowledgeAsync`）确认
- 启动时自动创建 Consumer Group（`StreamCreateConsumerGroupAsync` + `MKSTREAM`，已存在则捕获 `BUSYGROUP` 异常忽略）
- `MaxLength` 通过 `StreamAddAsync` 的 `maxLength + useApproximateMaxLength` 限制 Stream 长度
- 单次 `StreamReadGroupAsync` 拉取 1 条消息（`count: 1`），配合空轮询 `Task.Delay(10)` 降低 Redis 压力

## WorkerId 分配内部机制

### 抢占流程

```
实例启动 → 构造 StackExchangeRedisWorkerIdGenerator
  │
  ├─ 1. 注册续约定时器 (30s 一次)
  │
  └─ 2. 首次调用 NextId() 时
        │
        └─ AcquireWorkerId:
              for workerId in [0, 1024):
                  if StringSet(SHASHLIK:EVENTBUS_WORKERID:{AppName}:{workerId}, instanceId, 60s, NotExists) == true:
                      return workerId
              throw "No available WorkerId"
```

- 使用 `StringSet(..., When.NotExists)` 实现原子抢占，键值是当前实例的 GUID，过期时间 60 秒
- 抢占范围 0~1023，与雪花算法 10 bit WorkerId 匹配
- 所有 WorkerId 都被占用时抛出 `InvalidOperationException`

### 续约机制

- 每 30 秒（`_expireSeconds * 500ms`）执行一次
- 续约前先 `StringGet` 校验仍是本实例持有，避免续约别人的键
- 通过 `KeyExpire` 重置 TTL 为 60 秒

### 释放机制

- 进程退出时（`IAsyncDisposable`）若键仍由本实例持有则 `KeyDeleteAsync` 删除
- 保证快速故障转移（异常退出时 60 秒 TTL 内其他实例无法抢占，60 秒后可抢占）

### 多实例隔离

- Key 前缀格式：`SHASHLIK:EVENTBUS_WORKERID:{AppName}:{workerId}`
- 不同 `AppName` 互不干扰，便于多应用共用同一 Redis
- 同 `AppName` 多实例自动分配不同 WorkerId
- 多个应用进程之间不共享 WorkerId，因为 `AppName` 不同

### 异常处理

| 异常 | 行为 |
|------|------|
| Redis 不可用（启动时） | 构造时立即抛出 |
| Redis 续约失败 | 记录错误日志，下个周期重试 |
| 所有 WorkerId 被占用 | 抛出 `InvalidOperationException("No available WorkerId")` |
| `WorkerId` 越界 | 抛出 `ArgumentOutOfRangeException` |

## 完整示例

```csharp
services.AddSingleton<IConnectionMultiplexer>(sp =>
{
    var config = ConfigurationOptions.Parse("localhost:6379,abortConnect=false");
    config.Password = Configuration["Redis:Password"];
    return ConnectionMultiplexer.Connect(config);
});

services.AddEventBus(options =>
{
    options.Environment = "Production";
})
    .AddStackExchangeRedisMQ(r =>
    {
        r.AppName = "OrderService";           // 与 WorkerId 共享
        r.MaxLength = 50000;
        r.ConsumerPoolSize = 8;
        r.MaxLengthFactory = msg =>
            msg.EventName.Contains("HighVolume") ? 100000 : 10000;
    })
    .AddStackExchangeRedisWorkerId(r =>
    {
        r.AppName = "OrderService";           // 与 MQ 共享
    })
    .AddRelationDb(opt => opt.UseConnection(DataType.MySql, "..."));
```

## API 对照表 (FreeRedis vs StackExchange.Redis)

| 功能 | FreeRedis (`RedisClient`) | StackExchange.Redis (`IDatabase` / `IServer`) |
|------|---------------------------|------------------------------------------------|
| 发送消息 | `XAddAsync(key, maxLen, "*", field, value)` | `StreamAddAsync(key, field, value, maxLength, useApproximateMaxLength)` |
| 读取消息 | `XReadGroupAsync(group, consumer, blockMs, stream, ">")` | `StreamReadGroupAsync(stream, group, consumer, StreamPosition.NewMessages, count)` |
| 确认消息 | `XAckAsync(stream, group, id)` | `StreamAcknowledgeAsync(stream, group, id)` |
| 创建消费组 | `XGroupCreateAsync(stream, group, MkStream:true)` | `StreamCreateConsumerGroupAsync(stream, group, "0", createStream:true)` |
| 抢占 WorkerId | `SetNx(key, value, seconds)` | `StringSet(key, value, expiry, When.NotExists)` |
| 续约 WorkerId | `Expire(key, seconds)` | `KeyExpire(key, expiry)` |
| 删除 WorkerId | `Del(key)` | `KeyDelete(key)` |
| 读取续约值 | `Get(key)` | `StringGet(key)` |
