# Subscribe

事件订阅使用接口`IEventHandler<>`，泛型参数即为事件类型，即表示该事件处理类订阅哪个事件，**值得注意的事，事件处理类必须注册为Service，大多情况下应该注册为`Transient`，另外一个事件处理类只能订阅一个事件**。事件处理类不关心是否为延迟事件。

IEventHandler：
```c#
    public interface IEventHandler<in TEvent> where TEvent : IEvent
    {
        /// <summary>
        /// 执行事件处理
        /// </summary>
        /// <param name="event">事件实例</param>
        /// <param name="items">附加数据</param>
        /// <returns></returns>
        Task Execute(TEvent @event, IDictionary<string, string> items);
    }
}
```

- `TEvent @event`： 事件实例对象
- `IDictionary<string, string> items`： 附加数据，EventBus已自动添加以下数据：
    -  "eventbus-msg-id"： 消息id
    -  "eventbus-send-at"： 消息发送时间
    -  "eventbus-delay-at"： 消息延迟执行时间
    -  "eventbus-event-name"： 事件名称


例：
```c#
    // 一个事件可以有多个处理类，可以分布在不同的微服务中
    // 用于发送短信
    public class NewUserEventForSmsHandler : IEventHandler<NormalEvent>
    {
        public async Task Execute(NormalEvent @event, IDictionary<string, string> items)
        {
            // 发送短信...
        }
    }
```