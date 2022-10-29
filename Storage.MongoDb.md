# MongoDb

Nuget： `Shashlik.EventBus.MongoDb`。

## 注册MongoDb存储

```c#

        /// <summary>
        /// 使用连接字符串初始化注册MongoDb存储
        /// </summary>
        /// <param name="eventBusBuilder"></param>
        /// <param name="connectionString">连接字符串</param>
        /// <param name="publishTableName">已发布数据表名，默认值eventbus_published</param>
        /// <param name="receiveTableName">已接收数据表名，默认值eventbus_received</param>
        /// <returns></returns>
        public static IEventBusBuilder AddSqlServer(
            this IEventBusBuilder eventBusBuilder,
            string connectionString,
            string? publishCollectionName = null,
            string? receiveCollectionName = null);


        /// <summary>
        /// 使用配置节点注册MongoDb存储
        /// </summary>
        /// <param name="eventBusBuilder"></param>
        /// <param name="configurationSection">配置节点</param>
        /// <returns></returns>
        public static IEventBusBuilder AddMongoDb(
            this IEventBusBuilder eventBusBuilder,
            IConfigurationSection configurationSection);

        /// <summary>
        /// 使用自定义配置注册sqlserver存储
        /// </summary>
        /// <param name="eventBusBuilder"></param>
        /// <param name="optionsAction">自定义配置</param>
        /// <typeparam name="TDbContext"></typeparam>
        /// <returns></returns>
        public static IEventBusBuilder AddMongoDb(this IEventBusBuilder eventBusBuilder,
            Action<EventBusMongoDbOptions>? optionsAction = null);

```

## 配置项

- `PublishedCollectionName`：已发布消息集合名称，默认值`eventbus_published`
- `ReceivedCollectionName`：已接收消息集合名称，默认值`eventbus_received`
- `DataBase`：数据库名称，默认值`eventbus`
- `ConnectionString`：MongoDb数据库连接字符串，默认值`mongodb://localhost`


## 事务上下文

`MongoDb`事务支持需要集群支持，其事务上下文获取方式有：

1. `new MongoDbTransactionContext(clientSessionHandle)`
2. `clientSessionHandle.GetTransactionContext()`