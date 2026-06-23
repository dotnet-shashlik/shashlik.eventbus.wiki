# Redis Stream (FreeRedis)

NuGet：`Shashlik.EventBus.Redis`

`Shashlik.EventBus.Redis` 使用 [FreeRedis](https://github.com/2881099/FreeRedis) 作为底层 Redis 客户端，提供：

- `AddRedisMQ`：基于 Redis Streams 的消息传输
- `AddRedisWorkerId`：基于 Redis 分布式协调的雪花 ID WorkerId 自动分配

两个扩展方法共用同一个 `EventBusRedisOptions` 实例和同一个 Redis 连接。

> 与 [StackExchange.Redis 版本](./Transfer.StackExchangeRedis) 功能完全等价。如已在项目中使用 FreeRedis 选择此包；如已使用 StackExchange.Redis（如已注册 `IConnectionMultiplexer`）建议选 StackExchange.Redis 版本。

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

`AddRedisMQ` 默认从 DI 容器中获取 `RedisClient` 实例。

### 方式三：仅使用 WorkerId

```csharp
services.AddEventBus()
    .AddRedisWorkerId(r =>
    {
        r.AppName = "OrderService";
    });
```

## 配置项 `EventBusRedisOptions`

| 配置项 | 默认值 | 适用 | 说明 |
|--------|--------|------|------|
| `RedisClientFactory` | `sp => sp.GetService<RedisClient>()` | MQ + WorkerId | RedisClient 实例获取工厂，MQ 与 WorkerId 共享 |
| `AppName` | `"DEFAULT"` | WorkerId | WorkerId 分配的应用标识，不同 AppName 互不干扰 |
| `MaxLength` | `10000` | MQ | 每个 Stream 消息堆积最大数量，防止内存溢出 |
| `ConsumerPoolSize` | `4` | MQ | 每个 EventHandler 的并发消费者数量 |
| `MaxLengthFactory` | `null` | MQ | 消息堆积最大数量动态配置器，优先级高于 `MaxLength` |

## 消息传输 (MQ)

- 基于 Redis Streams 的 Consumer Group 机制
- 同一 EventHandler 对应一个 Consumer Group，组内多消费者自动分担消息
- 启动时自动创建 Consumer Group（已存在则忽略）
- 消息处理成功后自动确认（`XAck`）
- `MaxLength` 通过 `XAdd` 的 `MAXLEN` 限制 Stream 长度，防止消息堆积

## WorkerId 分配

通过 Redis 协调多实例自动获得唯一 WorkerId，免去手动管理 `WORKER_ID` 环境变量。详见 [配置参考 - ID 生成器](./Configuration#id-生成器)。

**核心行为：**

- 启动时自动从 Redis 抢占空闲 WorkerId（0~1023）
- 后台定时续约避免租约过期
- 进程退出时主动释放占用的 WorkerId
- 不同 `AppName` 之间互不干扰
- 所有 WorkerId 都被占用时启动失败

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
