# MySql

Nuget： `Shashlik.EventBus.MySql`。

## 注册MySql存储

```c#

        /// <summary>
        /// 使用连接字符串初始化注册mysql存储
        /// </summary>
        /// <param name="service"></param>
        /// <param name="connectionString">连接字符串</param>
        /// <param name="publishTableName">已发布消息表名，默认eventbus_published</param>
        /// <param name="receiveTableName">已接收消息表名，默认eventbus_received</param>
        /// <returns></returns>
        public static IEventBusBuilder AddMySql(
            this IEventBusBuilder service,
            string connectionString,
            string? publishTableName = null,
            string? receiveTableName = null);

        /// <summary>
        /// 使用DbContext注册mysql存储
        /// </summary>
        /// <param name="service"></param>
        /// <param name="publishTableName">已发布消息表名，默认eventbus_published</param>
        /// <param name="receiveTableName">已接收消息表名，默认eventbus_received</param>
        /// <typeparam name="TDbContext">数据库上下文类型</typeparam>
        /// <returns></returns>
        public static IEventBusBuilder AddMySql<TDbContext>(
            this IEventBusBuilder service,
            string? publishTableName = null,
            string? receiveTableName = null)
            where TDbContext : DbContext;

```