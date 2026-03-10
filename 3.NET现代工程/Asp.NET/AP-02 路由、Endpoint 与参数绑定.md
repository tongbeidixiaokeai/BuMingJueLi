# AP-02 路由、Endpoint 与参数绑定

## 问题

ASP.NET Core 收到一个 HTTP 请求后，是怎样把它匹配到某个 Endpoint 的？同一个处理器里的参数，又是如何从 route、query、header、body 或服务容器中被绑定出来的？

## 结论

1. 路由解决的是“这个请求应该由谁处理”，参数绑定解决的是“处理器需要的数据从哪里来”，这两件事相关但不是一回事。
2. Endpoint 匹配的核心输入通常包括请求路径、HTTP 方法和路由模板；只有路由先匹配成功，后续处理器才有机会执行。
3. 参数来源需要按类型和上下文判断。简单类型常来自 route 或 query，复杂类型通常来自 body，服务类型通常来自 DI 容器。
4. Minimal API 和 Controller 都有参数绑定机制，但 Minimal API 更强调“参数即约定”，Controller 更强调显式特性和模型绑定规则。
5. 搞清“路由命中”和“参数绑定失败”的区别非常重要。前者通常导致 404 或方法不匹配，后者更常表现为 400、空值、默认值或验证失败。

## 证据

- 当前目录前一篇 [AP-01 Program.cs、依赖注入与中间件执行顺序](./AP-01%20Program.cs%E3%80%81%E4%BE%9D%E8%B5%96%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%B8%AD%E9%97%B4%E4%BB%B6%E6%89%A7%E8%A1%8C%E9%A1%BA%E5%BA%8F.md) 已经建立了 `Use` 与 `Map` 的主链路，本篇是在此基础上继续回答“命中哪个 Endpoint”与“参数怎么进来”。
- ASP.NET Core 的 Endpoint Routing 设计本身就把“匹配终点”和“执行终点”拆开处理，这说明路由匹配不是业务代码副作用，而是请求处理模型的一部分。
- 实际开发中的常见错误也能验证这条边界：URL 写错、HTTP 方法不符、参数名不匹配、Body 结构不符，它们看起来都像“接口没工作”，但根因位于不同层次。

## 主链路拆解

### 1. 请求先进入路由系统

当请求进入 ASP.NET Core 后，框架会先看当前已注册的 Endpoint 集合，再结合请求信息做匹配。最常用的匹配维度包括：

- 请求路径，例如 `/todos/1`
- HTTP 方法，例如 `GET`、`POST`
- 路由模板，例如 `/todos/{id}`
- 某些额外约束，例如参数类型约束、分组前缀、元数据限制

如果没有任何 Endpoint 匹配成功，请求通常会落成：

- `404 Not Found`
- 或者命中错误路径下的其他结果

### 2. 路由模板决定路径如何拆解

例如：

```csharp
app.MapGet("/todos/{id}", (int id) => Results.Ok(id));
```

这里的路由模板 `/todos/{id}`` 表示：

- 前缀必须是 `/todos/`
- 后面还有一个路径段要被当成 `id`

如果请求是：

```text
GET /todos/123
```

那么路由系统会先认为这个 Endpoint 可以命中，然后再尝试把 `123` 绑定给处理器参数 `id`。

### 3. Endpoint 命中后才进入参数绑定

命中 Endpoint 之后，框架才开始回答：

- 这个处理器需要哪些参数？
- 每个参数从哪里取值？
- 取出来后要不要转换类型？
- 转换失败时要怎么处理？

例如：

```csharp
app.MapGet("/todos/{id}", (int id, string? keyword) =>
{
    return Results.Ok(new { id, keyword });
});
```

如果请求是：

```text
GET /todos/123?keyword=book
```

通常会得到：

- `id` 来自 route
- `keyword` 来自 query string

### 4. 常见参数来源

#### Route 参数

来自 URL 路径中的模板占位符：

```csharp
app.MapGet("/users/{userId}", (int userId) => Results.Ok(userId));
```

请求：

```text
GET /users/42
```

这里的 `userId` 通常来自 route。

#### Query 参数

来自 URL 问号后的键值对：

```csharp
app.MapGet("/users", (int page, string? keyword) => Results.Ok());
```

请求：

```text
GET /users?page=2&keyword=tom
```

这里的 `page` 和 `keyword` 一般来自 query。

#### Header 参数

需要显式声明来源时更清楚：

```csharp
app.MapGet("/trace", ([FromHeader(Name = "X-Trace-Id")] string? traceId) =>
    Results.Ok(new { traceId }));
```

请求头里的 `X-Trace-Id` 会被绑定到 `traceId`。

#### Body 参数

复杂对象在 `POST`、`PUT`、`PATCH` 等请求里通常来自 body：

```csharp
app.MapPost("/todos", (CreateTodoRequest request) =>
    Results.Created($"/todos/1", request));

sealed class CreateTodoRequest
{
    public string Title { get; set; } = string.Empty;
}
```

此时框架会尝试把 JSON 请求体反序列化为 `CreateTodoRequest`。

#### 服务参数

如果参数类型注册在 DI 容器里，框架也可能直接从服务容器取值：

```csharp
app.MapGet("/time", (TimeService service) => Results.Ok(service.Now()));
```

这类参数不来自 HTTP 报文，而来自应用运行时能力。

## 一个最小心智模型

```text
HTTP Request
  -> 路由匹配
     -> 找到候选 Endpoint
     -> 检查路径/方法/约束
  -> Endpoint 命中
     -> 参数绑定
        -> route
        -> query
        -> header
        -> body
        -> services
  -> 执行处理器
  -> 返回结果
```

## Minimal API 中的常见绑定直觉

### 简单类型优先看 route / query

```csharp
app.MapGet("/products/{id}", (int id, int page) => Results.Ok(new { id, page }));
```

直觉上：

- `id` 更可能从 route 取
- `page` 更可能从 query 取

请求：

```text
GET /products/5?page=2
```

### 复杂类型优先看 body

```csharp
app.MapPost("/products", (CreateProductRequest request) => Results.Ok(request));
```

如果是 JSON 请求体：

```json
{
  "name": "Keyboard",
  "price": 199
}
```

则 `request` 通常从 body 绑定。

### 服务类型来自 DI

```csharp
app.MapGet("/clock", (ClockService clock) => Results.Ok(clock.UtcNow));
```

只要 `ClockService` 已注册，框架就能注入它。

## Controller 中的常见绑定方式

Controller 风格更强调显式声明：

```csharp
[ApiController]
[Route("api/[controller]")]
public class TodosController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult GetById([FromRoute] int id, [FromQuery] string? keyword)
    {
        return Ok(new { id, keyword });
    }

    [HttpPost]
    public IActionResult Create([FromBody] CreateTodoRequest request)
    {
        return CreatedAtAction(nameof(GetById), new { id = 1 }, request);
    }
}
```

这时参数来源更容易从特性上直接看出来：

- `[FromRoute]`
- `[FromQuery]`
- `[FromHeader]`
- `[FromBody]`
- `[FromServices]`

## 容易混淆的点

### 404 不一定是控制器没写好

很多时候只是路由根本没命中，例如：

- 路径拼错
- 忘了前缀
- HTTP 方法不对
- 路由模板和实际 URL 不匹配

### 参数名不匹配会导致取值失败

例如模板写的是 `{id}`，但参数写成 `todoId`，如果没有额外映射规则或显式声明，就可能绑定不到预期值。

### Body 不能无限随意混用

一个请求体通常对应一个主要 body 模型。把多个复杂对象同时当作 body 来源，会让绑定规则变得混乱。

### 空值、默认值、400，要区分具体是哪一层出了问题

- 路由没命中：更像 404
- 类型转换失败：可能是 400 或绑定失败
- 没传 query：可能得到 `null` 或默认值
- Body 结构不符：可能反序列化失败或模型校验失败

## 最小实践

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<SearchService>();

var app = builder.Build();

app.MapGet("/todos/{id}", (
    int id,
    string? keyword,
    [FromHeader(Name = "X-Trace-Id")] string? traceId,
    SearchService searchService) =>
{
    return Results.Ok(new
    {
        Id = id,
        Keyword = keyword,
        TraceId = traceId,
        Source = searchService.Name
    });
});

app.MapPost("/todos", (CreateTodoRequest request) => Results.Ok(request));

app.Run();

sealed class SearchService
{
    public string Name => "DI";
}

sealed class CreateTodoRequest
{
    public string Title { get; set; } = string.Empty;
    public bool Completed { get; set; }
}
```

实践要求：

- 请求 `GET /todos/10?keyword=abc`，观察 `id` 和 `keyword` 的来源。
- 再加上请求头 `X-Trace-Id`，观察 header 绑定结果。
- 向 `POST /todos` 发送一份 JSON，请验证 body 如何映射到对象。
- 故意把 `id` 改成非数字，记录这是“路由没命中”还是“类型绑定失败”。

## 下一步

- 继续写 AP-03：把 `appsettings.json`、环境变量、环境名、日志级别和最小多环境实验整理成一篇“配置、日志与环境”专题笔记。
