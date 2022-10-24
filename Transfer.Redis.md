# RedisStream

Nuget： `Shashlik.EventBus.Redis`。

`Shashlik.EventBus.Redis`使用[FreeRedis](https://github.com/2881099/FreeRedis)作为基础工具包。

## 注册RedisStream消息传输

```c#

        /// <summary>
        /// 配置RedisStream
        /// </summary>
        /// <param name="eventBusBuilder"></param>
        /// <param name="action"></param>
        /// <returns></returns>
        public static IEventBusBuilder AddRedisMQ(this IEventBusBuilder eventBusBuilder, Action<EventBusRedisMQOptions>? action = null)
```

## 配置项

- `RedisClientFactory`：RediClient实例获取工厂方法,默认`ServiceProvider.GetService<RedisClient>()`;
- `MaxLength`：消息堆积最大数量,默认0不限制
- `MaxLengthFactory`：消息堆积最大数量动态配置器,优先级比`MaxLength`更高,这个可以根据不同的事件配置不同的堆积数量