# AP-01 Program.cs、依赖注入与中间件执行顺序

## 问题

现代 ASP.NET Core 项目里的 `Program.cs` 到底在负责什么？`builder.Services`、`app.Use...`、`app.Map...` 这几类代码各自处在什么阶段，请求又是按什么顺序流过中间件和 Endpoint 的？

## 结论

1. 现代 ASP.NET Core 项目的 `Program.cs` 同时承担“构建应用”和“组装请求处理管线”两件事，入口已经从旧式 `Startup` 大幅收敛到一个文件。
2. `builder.Services` 阶段是在注册服务，它描述“应用有哪些能力可以被注入”；这个阶段还没有真正处理任何 HTTP 请求。
3. `app.Use...` 阶段是在把一个个中间件按顺序串成管线，顺序非常关键，因为请求会按注册顺序进入，再按相反顺序退出。
4. `app.Map...` 阶段是在声明最终可命中的 Endpoint；它决定哪些 URL、HTTP 方法和处理逻辑会挂到路由系统上。
5. 判断一段代码该放在哪个阶段的核心标准是：它是在“注册能力”、还是在“处理请求”、还是在“声明终点”。这三个职责不要混在一起理解。

## 证据

- 当前仓库采用的 `aspnet-core` 技能明确把 `Program.cs`、服务注册、Middleware、Routing 放在同一条主线下，说明它们共同构成现代 ASP.NET Core 的工程入口。
- ASP.NET Core 的最小托管模型以 `WebApplication.CreateBuilder(args)` 和 `builder.Build()` 为分界点，天然区分了“构建期”和“运行期”的代码组织。
- 实际运行行为可以通过自定义中间件直接观察：请求进入时先经过前置中间件，命中 Endpoint 后再按相反顺序回退，因此中间件顺序不是风格问题，而是行为问题。

## 主链路拆解

### 1. 创建 Builder

```csharp
var builder = WebApplication.CreateBuilder(args);
```

这一步主要是在准备应用的“构建上下文”。可以把它理解成一个尚未完成的应用蓝图，里面已经带上了常见基础设施：

- 配置系统
- 日志系统
- 服务容器
- 环境信息
- Web 宿主默认能力

这时你通常会做两类事：

- 注册服务
- 调整配置或日志

### 2. 注册服务

```csharp
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
```

这里的重点不是“执行功能”，而是“声明依赖”。注册后的服务会进入 DI 容器，后面在控制器、Endpoint、过滤器、中间件构造函数等位置按需注入。

可以把它理解成：

- 先把零件放进仓库
- 等请求真正到来时，再由框架按规则取用

常见误区：

- 误以为 `AddControllers()` 会立刻处理请求。不会，它只是注册控制器所需能力。
- 误以为所有对象都应该手动 `new`。在 ASP.NET Core 里，大量对象应由容器管理生命周期。

### 3. Build 应用

```csharp
var app = builder.Build();
```

`Build()` 是一个关键分界线。它意味着：

- 服务注册阶段基本结束
- 应用对象正式生成
- 接下来开始组装请求管线和声明路由

通常不要在 `Build()` 之后再回头做大规模服务注册，因为这会破坏入口结构的清晰度。

### 4. 组装中间件

```csharp
app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
```

中间件是请求处理管线上的一环。每个中间件都决定两件事：

- 当前请求我要不要做事
- 我要不要把请求交给下一个中间件

它的典型结构是：

```csharp
app.Use(async (context, next) =>
{
    // 请求进入时执行
    await next();
    // 请求退出时执行
});
```

顺序规则很重要：

```text
Request -> M1 -> M2 -> Endpoint -> M2 -> M1 -> Response
```

所以：

- 认证通常要先于授权
- 异常处理通常要尽量靠前
- 如果某个中间件不调用 `next()`，后面的逻辑就不会再执行

### 5. 声明 Endpoint

```csharp
app.MapGet("/ping", () => Results.Ok("pong"));
app.MapControllers();
```

`Map...` 系列的作用是把“可命中的终点”挂到路由系统上。常见形式包括：

- `MapGet` / `MapPost` 等 Minimal API
- `MapControllers()` 控制器路由
- `MapHealthChecks()` 健康检查
- `MapGroup()` 路由分组

这些 Endpoint 不是中间件的替代品。更准确地说：

- 中间件负责“路上怎么处理”
- Endpoint 负责“最后由谁接住请求”

### 6. 启动应用

```csharp
app.Run();
```

`Run()` 之后，应用才真正开始监听请求。前面所有代码本质上都在做启动前准备。

## 一张顺序图式理解

```text
Program.cs
  -> CreateBuilder
  -> builder.Services.Add...
  -> Build
  -> app.Use...
  -> app.Map...
  -> Run

HTTP Request
  -> Middleware 1
  -> Middleware 2
  -> Middleware 3
  -> Matched Endpoint
  -> Middleware 3 (return)
  -> Middleware 2 (return)
  -> Middleware 1 (return)
  -> HTTP Response
```

## 一个最小样例

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddHealthChecks();

var app = builder.Build();

app.Use(async (context, next) =>
{
    Console.WriteLine($"[M1 Before] {context.Request.Path}");
    await next();
    Console.WriteLine($"[M1 After] {context.Response.StatusCode}");
});

app.Use(async (context, next) =>
{
    Console.WriteLine("[M2 Before]");
    await next();
    Console.WriteLine("[M2 After]");
});

app.MapGet("/ping", () => Results.Ok(new { Message = "pong" }));
app.MapHealthChecks("/health");

app.Run();
```

访问 `/ping` 时，日志顺序通常会表现为：

```text
[M1 Before]
[M2 Before]
Endpoint executed
[M2 After]
[M1 After]
```

即使你没有手写“Endpoint executed”日志，也要在脑子里知道它位于中间位置。

## 容易混淆的点

### `builder.Services` 不是执行期代码

它只是把服务注册到容器里。真正实例化和使用服务，通常发生在请求处理阶段或应用运行过程中。

### `Use` 和 `Map` 解决的问题不同

- `Use` 更像沿途关卡。
- `Map` 更像最终目的地。

把两者混成一类，会导致你不知道为什么有些逻辑应该放中间件，有些应该放控制器或 Endpoint。

### 中间件顺序是行为约束，不是书写偏好

把 `UseAuthorization()` 写在 `UseAuthentication()` 前面，行为就可能直接出错。这里不是“看起来差不多”，而是执行链条不同。

### `Program.cs` 并不等于所有逻辑都堆进去

入口文件负责组装，而不是承载业务细节。随着项目变大，应该把扩展方法、模块注册、配置绑定、业务实现拆出去，但主链路仍应能从 `Program.cs` 一眼看清。

## 最小实践

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton<TimeService>();

var app = builder.Build();

app.Use(async (context, next) =>
{
    var start = DateTime.UtcNow;
    await next();
    Console.WriteLine($"Elapsed: {(DateTime.UtcNow - start).TotalMilliseconds} ms");
});

app.MapGet("/now", (TimeService service) => new { UtcNow = service.GetUtcNow() });

app.Run();

sealed class TimeService
{
    public DateTime GetUtcNow() => DateTime.UtcNow;
}
```

实践要求：

- 解释为什么 `TimeService` 可以直接出现在 `MapGet` 的参数里。
- 再新增一个中间件，观察两个中间件的进入和退出顺序。
- 故意写一个不调用 `next()` 的中间件，说明 `/now` 为什么不会命中。
- 把 `TimeService` 改成 `Scoped` 或 `Transient`，记录你对生命周期差异的初步理解。

## 下一步

- 继续写 AP-02：把 Endpoint 匹配、路由模板、Route/Query/Body/Header 参数来源拆开，建立“请求为什么会命中这个处理器”的清晰模型。
