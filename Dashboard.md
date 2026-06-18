# Dashboard

NuGet：`Shashlik.EventBus.Dashboard`

![dashboard](https://raw.githubusercontent.com/dotnet-shashlik/shashlik.eventbus/main/pictures/dashboard.png)

## 配置

```csharp
// 注册服务
services.AddEventBus()
    .AddRelationDb(options => options.UseConnection(DataType.MySql, "..."))
    .AddRabbitMQ(r => { /* ... */ })
    .AddDashboard(options =>
    {
        // 使用 Secret 认证（推荐）
        options.UseSecretAuthenticate("your-secret-key");

        // 或使用自定义认证类
        // options.UseAuthenticate<MyAuthenticate>();
    });

// 在 app.UseRouting() 之后
app.UseEventBusDashboard();
```

> **安全提示：** 未配置 `IEventBusDashboardAuthentication` 时，Dashboard 默认**拒绝所有请求**并返回 503。必须配置认证才能访问 Dashboard，避免发布/重试接口被未授权访问。

## 配置项 EventBusDashboardOption

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `UrlPrefix` | `/eventBus` | Dashboard 路由前缀 |
| `AuthenticateProvider` | `null` | 认证提供类，需实现 `IEventBusDashboardAuthentication` |
| `AuthenticateSecret` | 每次 Guid | `SecretCookieAuthenticate` 认证的 Secret 值 |
| `AuthenticateSecretCookieName` | `shashlik-eventbus-secret` | Cookie 名称 |
| `AuthenticateSecretCookieOptions` | 过期 2 小时 | Cookie 配置函数 |

## SecretCookieAuthenticate

内置的基于 Cookie + Secret 的认证方式：

1. 进入 Dashboard 页面时，检查 Cookie 值是否有效
2. 无效则跳转至 Secret 认证页面
3. 认证成功后使用 DataProtection 加密 Secret 并存储到 Cookie

> DataProtection 仅使用默认配置。分布式部署时应考虑 DataProtection 的配置，例如使用 Redis 或 EF Core 来存储密钥链，详见[官方文档](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-storage-providers)。

Cookie 默认仅设置过期时间 2 小时。如需提高安全性防止 CSRF 攻击，可配置 `SameSite`：

```csharp
.AddDashboard(options =>
{
    options.UseSecretAuthenticate("your-secret-key", null, _ => new CookieOptions
    {
        Expires = DateTimeOffset.Now.AddHours(2),
        SameSite = SameSiteMode.Strict
    });
})
```

## 自定义认证

实现 `IEventBusDashboardAuthentication` 接口：

```csharp
public class MyAuthenticate : IEventBusDashboardAuthentication
{
    public Task<bool> AuthenticateAsync(HttpContext context)
    {
        // 自定义认证逻辑
        return Task.FromResult(true);
    }
}
```

注册：

```csharp
.AddDashboard(options => options.UseAuthenticate<MyAuthenticate>())
```

## 多实例部署

Dashboard 支持多实例部署。重试器使用乐观锁机制（`TryLockPublishedAsync`/`TryLockReceivedAsync`），多个实例同时运行不会导致消息重复处理。

分布式部署时需注意 DataProtection 密钥共享配置。
