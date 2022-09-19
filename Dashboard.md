# Dashboard

Nuget： `Shashlik.EventBus.Dashboard`。

![dashboard](https://raw.githubusercontent.com/dotnet-shashlik/shashlik.eventbus/main/pictures/dashboard.png)

[demo->](https://github.com/dotnet-shashlik/shashlik.eventbus/blob/v2.1.0/src/samples/Shashlik.Dashboard.Demo/Program.cs)

## 配置

```c#
    builder.Services.AddEventBus()
    .AddMySql<DataContext>()
    .AddMemoryQueue()
    .AddDashboard();

    
    // after var app = builder.Build(); app.UseRouting();
    app.UseEventBusDashboard();
```


## 配置项`EventBusDashboardOption`

- `DefaultUrlPrefix`：路由前缀，默认值`/eventBus`
- `AuthenticateProvider`：认证提供类，默认值`null`，需要实现`IEventBusDashboardAuthentication接口`，`null`不需要认证。

