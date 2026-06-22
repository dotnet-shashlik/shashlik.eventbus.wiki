# 配置参考

Shashlik EventBus 主要依赖消息存储介质和消息传输中间件。消息存储介质通常使用关系型数据库，因为对 ACID 事务有良好的支持，**对数据库的事务隔离级别最低要求为 `Read Committed`**，否则会影响对事务已提交的判断。

## 注册方式

最简配置（内存存储 + 内存队列，仅适用于测试）：

```csharp
services.AddEventBus()
    .AddMemoryQueue()
    .AddMemoryStorage();
```

自定义配置：

```csharp
services.AddEventBus(options => {
    options.Environment = "Production";
    options.RetryFailedMax = 60;
});
```

通过配置文件：

```csharp
services.AddEventBus(configuration.GetSection("EventBus"))
    .AddRelationDb(options => options.UseConnection(DataType.MySql, "连接字符串"))
    .AddRabbitMQ(configuration.GetSection("RabbitMQ"));
```

## EventBusOptions 配置项

### Environment 运行环境

- 默认值：`Production`
- 用于区分当前应用运行的环境。存储的数据和注册到消息中间件的事件/处理器名称后都会加上此后缀。如多个环境共用同一套消息中间件和存储，可通过此值区分。

### TransactionCommitTimeout 事务提交等待超时

- 默认值：`60`
- 单位：秒
- 发布事件后，EventBus 轮询 `ITransactionContext.IsDone()` 来确认事务是否已提交。该值为此轮询的超时时间。**必须小于 `StartRetryAfter`**。

### StartRetryAfter 重试器介入时间

- 默认值：`300`
- 单位：秒
- 消息首次发送或消费失败后，经过此时间重试器开始介入处理。

### RetryLimitCount 重试器单次处理数据量

- 默认值：`200`
- 重试器单次执行时读取的消息数量上限。

### RetryMaxDegreeOfParallelism 重试器并行度

- 默认值：`5`
- 重试器并发执行数量，数据量大时可根据 CPU 内核数调整。

### RetryFailedMax 最大重试次数

- 默认值：`60`
- 最小值：`5`
- 超过最大重试次数后需要人工介入。达到最大失败次数的记录不会被过期删除。

### RetryInterval 重试间隔

- 默认值：`5`
- 单位：秒
- 重试器两次执行之间的间隔时间。

### LockTime 重试锁定时长

- 默认值：`60`
- 单位：秒
- 重试器处理数据时通过乐观锁锁定消息，防止多实例重复处理。**必须小于 `RetryInterval`**。

### MessageExpireHour 成功消息过期时间

- 默认值：`72`
- 单位：小时
- 处理成功的消息在此时间后被过期清理器删除，减少存储压力。失败消息永不过期。

### DelayedMessageToleranceSeconds 延迟消息容忍度

- 默认值：`3`
- 单位：秒
- 延迟消息到达执行时间点后，若距离执行时间已不足此秒数，则变成立即执行，避免 Timer 调度精度问题。

### HandlerServiceLifetime 处理器 DI 生命周期

- 默认值：`Transient`
- 事件处理器注册到 DI 容器的生命周期类型。

## ID 生成器

Shashlik EventBus 内涉及两类 ID：

- `IMsgIdGenerator`：传输消息 ID，全局唯一，字符串类型，默认 `GuidMsgIdGenerator`（GUID）。一般无需调整。
- `IIdGenerator`：存储消息主键 ID，`long` 类型，作为关系型存储/消息存储表的主键列。**默认实现基于自定义雪花算法**，多实例部署时需要保证各实例 ID 不重复。

### 默认实现：雪花算法 (`SnowflakeIdGenerator`)

- 包：`Shashlik.EventBus`（已默认引用）
- 64 bit 布局：`1 bit 符号 | 41 bit 时间戳(毫秒) | 10 bit WorkerId | 12 bit 自增序号`
- 自定义纪元：`2024-01-01 00:00:00 UTC`
- 单实例单毫秒最多生成 4096 个 ID，最多支持 1024 个 Worker
- 线程安全：实例内部 `lock` 串行化生成
- WorkerId 来源（按优先级）：
  1. 环境变量 `WORKER_ID`（`0` ~ `1023`）
  2. 随机值（`Random.Shared.Next(0, 1024)`）
- 时钟回退：检测到 `timestamp < _lastTimestamp` 时抛出 `InvalidOperationException`
- 序列号回绕：单毫秒序号用尽后自旋到下一毫秒
- 雪崩式调用安全：高速并发调用下 ID 仍单调递增且全局唯一（单实例范围内）

#### 自定义 WorkerId

通过环境变量指定（最简）：

```bash
# bash / linux
export WORKER_ID=3
```

```powershell
# powershell / windows
$env:WORKER_ID = "3"
```

或在 `Dockerfile` / `docker-compose.yml` 中设置：

```yaml
environment:
  - WORKER_ID=3
```

> **注意**：`WORKER_ID` 必须在 `[0, 1023]` 范围内，否则构造时抛出 `ArgumentOutOfRangeException`。

#### 替换默认实现

```csharp
// 自定义实现
public class MyIdGenerator : IIdGenerator
{
    public long NextId() => /* ... */;
}

// 在 AddEventBus 之前注册
services.AddSingleton<IIdGenerator, MyIdGenerator>();

services.AddEventBus()
    .AddRelationDb(/* ... */)
    .AddRabbitMQ(/* ... */);
```

由于框架内部用 `TryAddSingleton` 注册默认实现，先注册的自定义实现会优先解析到。

### 分布式部署：Redis WorkerId 自动分配

单进程多实例部署时，若各实例使用随机 WorkerId 可能产生冲突。框架提供基于 Redis 分布式协调的 WorkerId 自动分配实现，通过 `SetNx` 抢占 0~1023 中空闲的 WorkerId 槽位。

#### FreeRedis 版本

- 包：`Shashlik.EventBus.Redis`
- 扩展方法：`AddRedisWorkerId`
- 复用 Redis 连接：与 `AddRedisMQ` 共用 `EventBusRedisOptions.RedisClientFactory`，两者配合时使用同一 Redis 实例

#### StackExchange.Redis 版本

- 包：`Shashlik.EventBus.StackExchangeRedis`
- 扩展方法：`AddStackExchangeRedisWorkerId`
- 复用 Redis 连接：与 `AddStackExchangeRedisMQ` 共用 `EventBusStackExchangeRedisOptions.ConnectionMultiplexerFactory`

#### 工作原理

1. **抢占**：实例启动时从 `0` 起依次尝试 `SHASHLIK:EVENTBUS_WORKERID:{AppName}:{workerId}` 键的 `SetNx`，成功即获得该 WorkerId
2. **续约**：每 30 秒（默认）通过 `Expire` 续约一次，避免被 Redis 误删
3. **释放**：进程退出时（`IAsyncDisposable`）若 key 仍由本实例持有则 `Del` 删除
4. **租约时长**：60 秒（默认），超过此时间未续约则其他实例可抢占
5. **AppName 隔离**：不同 `AppName` 的 WorkerId 互不影响，便于多应用共用同一 Redis

#### 注册示例（FreeRedis）

```csharp
// 注册 RedisClient 单例
services.AddSingleton(sp => new RedisClient("localhost:6379"));

services.AddEventBus()
    .AddRedisMQ()                 // MQ 传输
    .AddRedisWorkerId(r =>         // WorkerId 分配
    {
        r.AppName = "OrderService";
        // 可选: 自定义 RedisClient 工厂
        // r.RedisClientFactory = sp => sp.GetRequiredService<RedisClient>();
    });
```

#### 注册示例（StackExchange.Redis）

```csharp
// 注册 ConnectionMultiplexer 单例
services.AddSingleton<IConnectionMultiplexer>(_ =>
    ConnectionMultiplexer.Connect("localhost:6379,abortConnect=false"));

services.AddEventBus()
    .AddStackExchangeRedisMQ()
    .AddStackExchangeRedisWorkerId(r =>
    {
        r.AppName = "OrderService";
    });
```

> **最佳实践**：生产环境多实例部署推荐使用 `AddRedisWorkerId` / `AddStackExchangeRedisWorkerId`，避免手动管理 `WORKER_ID`。本地开发与单实例测试可继续使用 `WORKER_ID` 环境变量或随机值。

## 参数约束关系

启动时通过 `EventBusOptionsValidation` 校验参数，以下约束必须满足：

| 约束 | 说明 |
|------|------|
| `TransactionCommitTimeout > 0` | 事务等待必须有效 |
| `StartRetryAfter > 0` | 重试介入时间必须有效 |
| `TransactionCommitTimeout < StartRetryAfter` | 否则发布路径在重试路径启动前就放弃了 |
| `RetryInterval > 0` | 重试间隔必须有效 |
| `LockTime > 0` | 锁定时长必须有效 |
| `LockTime < RetryInterval` | 否则同一行在下次重试前锁未释放，会被重复拾取 |
| `RetryFailedMax >= 5` | 最大重试次数不能太小 |
| `RetryLimitCount > 0` | 单次数量必须有效 |
| `RetryMaxDegreeOfParallelism > 0` | 并行度必须有效 |
| `MessageExpireHour > 0` | 过期时间必须有效 |
| `Environment` 非空 | 环境标识不能为空 |
