# Pulsar

NuGet：`Shashlik.EventBus.Pulsar`

## 注册方式

### 方式一：手动配置

```csharp
services.AddEventBus()
    .AddPulsar(r =>
    {
        r.ServiceUrl = "pulsar://localhost:6650";
    });
```

### 方式二：通过配置文件

```csharp
services.AddEventBus()
    .AddPulsar(configuration.GetSection("Pulsar"));
```

配置文件示例：

```yaml
Pulsar:
  ServiceUrl: "pulsar://localhost:6650"
  ConsumerPoolSize: 4
```

### 方式三：自定义 PulsarClient 工厂

```csharp
services.AddEventBus()
    .AddPulsar(r =>
    {
        r.PulsarClientFactory = serviceProvider =>
        {
            return new PulsarClientBuilder()
                .ServiceUrl("pulsar://localhost:6650")
                .Build();
        };
    });
```

## 配置项 EventBusPulsarOptions

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `ServiceUrl` | `pulsar://localhost` | 服务地址 |
| `ConsumerPoolSize` | `4` | 每个 EventHandler 的消费者池大小 |
| `PulsarClientFactory` | `null` | 自定义 PulsarClient 实例工厂，优先级高于 `ServiceUrl` |

## 内部机制

- 生产者使用 Producer 池，用完归还；发送失败时标记 Producer 无效，归还时丢弃
- 消费者按 `ConsumerPoolSize` 创建多个 Consumer
- 消息处理成功后 `AcknowledgeAsync`，失败则 `NegativeAcknowledgeAsync`
