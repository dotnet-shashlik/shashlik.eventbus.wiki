# Redis Stream (FreeRedis)

NuGet：`Shashlik.EventBus.Redis`

`Shashlik.EventBus.Redis` 使用 [FreeRedis](https://github.com/2881099/FreeRedis) 作为基础工具包，提供：

- `AddRedisMQ`：基于 Redis Streams 的消息传输
- `AddRedisWorkerId`：基于 Redis 分布式协调的雪花 ID WorkerId 自动分配

两个扩展方法共用同一个 `EventBusRedisOptions` 实例和同一个 Redis 连接。

## 注册方式

### 方式一：MQ + WorkerId 完整配置

```csharp
// 注册 RedisClient 单例
services.AddSingleton(sp => new RedisClient("localhost:6379"));

services.AddEventBus()
    .AddRedisMQ(r =>
    {
        r.MaxLength = 10000;
        r.ConsumerPoolSize = 4;
    })
    .AddRedisWorkerId(r =>
    {
        r.AppName = "OrderService";
    });
```

### 方式二：仅使用 MQ

```csharp
services.AddEventBus()
    .AddRedisMQ();
```

`AddRedisMQ` 默认从 DI 容器中获取 `RedisClient` 实例（`ServiceProvider.GetService<RedisClient>()`）。

### 方式三：仅使用 WorkerId

```csharp
services.AddEventBus()
    .AddRedisWorkerId(r =>
    {
        r.AppName = "OrderService";
    });
```

> WorkerId 功能在多实例部署时尤其有用，详见 [配置参考 - ID 生成器](./Configuration#id-生成器)。

## 配置项 `EventBusRedisOptions`

| 配置项 | 默认值 | 适用 | 说明 |
|--------|--------|------|------|
| `RedisClientFactory` | `sp => sp.GetService<RedisClient>()` | MQ + WorkerId | RedisClient 实例获取工厂，MQ 与 WorkerId 共享 |
| `AppName` | `"DEFAULT"` | WorkerId | WorkerId 分配的应用标识，不同 AppName 互不干扰 |
| `MaxLength` | `10000` | MQ | 每个 Stream 消息堆积最大数量，防止内存溢出 |
| `ConsumerPoolSize` | `4` | MQ | 每个 EventHandler 的并发消费者数量，大于 1 时 Redis Streams 自动在同一 consumer group 内分发消息 |
| `MaxLengthFactory` | `null` | MQ | 消息堆积最大数量动态配置器，优先级高于 `MaxLength`，可根据不同事件配置不同数量 |

## 消息传输 (MQ) 内部机制

- 使用 Redis Streams 的 Consumer Group 机制，每个 EventHandler 对应一个 Consumer Group
- 同一 Consumer Group 内多个消费者（`{handlerName}#{index}`）自动分担消息
- 消息处理成功后 `XAck` 确认
- 启动时自动创建 Consumer Group（`XGroupCreate`，已存在则忽略）
- `MaxLength` 通过 `XAdd` 的 `MAXLEN` 限制 Stream 长度

## WorkerId 分配内部机制

### 抢占流程

```
实例启动 → 构造 RedisWorkerIdGenerator
  │
  ├─ 1. 注册续约定时器 (30s 一次)
  │
  └─ 2. 首次调用 NextId() 时
        │
        └─ AcquireWorkerId:
              for workerId in [0, 1024):
                  if SETNX(SHASHLIK:EVENTBUS_WORKERID:{AppName}:{workerId}, instanceId, 60) == true:
                      return workerId
              throw "No available WorkerId"
```

- 使用 `SETNX` 实现原子抢占，键值是当前实例的 GUID，过期时间 60 秒
- 抢占范围 0~1023，与雪花算法 10 bit WorkerId 匹配
- 所有 WorkerId 都被占用时抛出 `InvalidOperationException`

### 续约机制

- 每 30 秒（`_expireSeconds * 500ms`）执行一次
- 续约前先 `GET` 校验仍是本实例持有，避免续约别人的键
- 通过 `EXPIRE` 重置 TTL 为 60 秒

### 释放机制

- 进程退出时（`IAsyncDisposable`）若键仍由本实例持有则 `DEL` 删除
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
services.AddSingleton(sp => new RedisClient("localhost:6379,defaultDatabase=0"));

services.AddEventBus(options =>
{
    options.Environment = "Production";
})
    .AddRedisMQ(r =>
    {
        r.AppName = "OrderService";           // 与 WorkerId 共享
        r.MaxLength = 50000;
        r.ConsumerPoolSize = 8;
        r.MaxLengthFactory = msg =>
            msg.EventName.Contains("HighVolume") ? 100000 : 10000;
    })
    .AddRedisWorkerId(r =>
    {
        r.AppName = "OrderService";           // 与 MQ 共享
    })
    .AddRelationDb(opt => opt.UseConnection(DataType.MySql, "..."));
```
