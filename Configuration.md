# Configuration

Shashlik EventBus 主要依赖有消息存储介质和消息传输中间件，消息存储介质通常使用关系型数据库，因为对 ACID 事务有良好的支持，**值得注意的是，对数据库的事务隔离级别最低要求为`Read Committed`**，否则会影响对事务已提交的判断，从而导致不可预估的后果。消息中间件常用的如 RabbitMQ、Kafka、RocketMQ、ActiveMQ 等等，Shashlik EventBus 暂时仅支持 RabbitMQ 和 Kafak。后续会根据大家的反馈来集成更多的消息中间件。

最简配置，即使用内存存储和内存消息：

```c#
    service
        .AddEventBus()
        .AddMemoryQueue()
        .AddMemoryStorage();
```

自定义配置:
```c#
    service
        .AddEventBus(options => {
            // 自定义配置
        });

```

## `EventBusOptions` 配置项

### `Environment` 运行环境

- 默认值：Production
- 参数说明：用于区分当前应用运行的环境，如果你有多个应用使用了相同的消息中间件和存储介质配置，或者说你的开发、测试环境都使用的同一套运行环境，您可以通过设置该值以区分，比如Development、Test。在存储的数据和注册到消息中间件的事件和事件处理类名称后都会加上此后缀。

### `ConfirmTransactionSeconds` 确认事务是否已提交时间

- 默认值：60 * 3
- 参数说明：单位`秒`，当事件发布以后，EventBus会有相应的处理机来查询事件对应的本地事务是否已提交。这个查询时间不可能是无限的，在重试机开始工作前，必须完成确认。需要小于`StartRetryAfterSeconds`参数值。

### `StartRetryAfterSeconds` 重试器介入处理的时间

- 默认值：60 * 5
- 参数说明：事件首次发布成功或接收成功以后，但是消息发送或者事件的业务处理失败，在5分钟以后，重试器开始对这条记录进行重试处理。

### `RetryMaxDegreeOfParallelism` 重试器执行并发量

- 默认值: 5
- 参数说明：重试器每次获取到的数据，使用多少并发量来并发处理。

### `RetryLimitCount` 重试器单次处理数据量

- 默认值: 100
- 参数说明：重试器单次处理数据量。

### `RetryFailedMax` 事件最大重试次数

- 默认值: 60
- 参数说明：事件最大重试次数，超过最大重试次数后，需要人工介入该条记录进行干预。达到最大失败次数的记录不会被过期删除。

### `RetryIntervalSeconds` 失败记录重试间隔时间

- 默认值: 60 * 2
- 参数说明：单位`秒`，事件处理失败后，再次重试的时间间隔，不同于`StartRetryAfterSeconds`，`StartRetryAfterSeconds`表示重试器在事件直接处理失败后什么时候介入，`RetryIntervalSeconds`表示重试器已经介入后，还是处理失败的重试间隔。

### `RetryWorkingIntervalSeconds` 重试器工作时间间隔

- 默认值: 5
- 参数说明：单位`秒`，每5秒执行1次重试机制，重试相关的参数值请根据你的实际并发量、失败量、失败概率来灵活配置，实际上你的应用经常由重试器来执行的话，那么说明你的程序健壮性太差了。应该改进的业务处理代码，而不是来配置这些参数。

### `SucceedExpireHour` 处理成功的消息过期删除时间

- 默认值: 24 * 3
- 参数说明：单位`小时`，为了减少存储介质的数据压力，为定时删除已过期的成功数据。