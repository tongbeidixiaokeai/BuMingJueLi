# AP-05 Minimal API 与 Controller

## 问题

在 ASP.NET Core 里做 Web API 时，应该优先用 Minimal API 还是 Controller？这两种风格到底差在哪里，分别适合什么场景，如何避免把“能跑”误当成“适合长期维护”？

## 结论

1. Minimal API 和 Controller 都能构建正式可用的 HTTP API，它们不是“玩具版”和“完整版”的关系，而是两种组织代码的方式。
2. Minimal API 更强调轻量、靠近入口、参数即约定，适合小型服务、边界清晰的接口、原型验证和基础设施型 API。
3. Controller 更强调结构分层、约定成熟、扩展点集中，适合接口数量较多、团队协作明显、需要统一过滤器与控制器习惯的大中型项目。
4. 选型的关键不在“哪个更新潮”，而在于项目规模、团队维护方式、横切需求密度，以及你希望把 HTTP 处理逻辑组织到哪里。
5. 对当前学习路线来说，应该两者都理解，但先把 Minimal API 当作掌握主链路的捷径，再用 Controller 建立更传统、更规模化的工程视角。

## 证据

- 当前目录前四篇笔记已经把 `Program.cs`、路由、配置、异常处理这些共同基础打通，说明两种风格共享大量底层设施，差异主要发生在代码组织层。
- ASP.NET Core 当前官方模型同时支持 Minimal API 和 Controller，并没有把其中一方定位为过渡方案，这说明它们都是长期存在的工程选项。
- 真实项目里的分歧通常不是“能不能做”，而是“后续几十个接口、多人协作、横切需求进来后，代码会不会迅速失控”，因此本篇必须从维护性角度比较，而不只是写法对比。

## 先给出一句话判断

可以先这样记：

- Minimal API：更扁平，更靠近入口，更适合快速组织少量 Endpoint
- Controller：更分层，更模块化，更适合持续扩展的一组资源接口

它们处理请求的底层能力很接近，但“代码放在哪里、团队怎么协作、项目长大后怎么收拾”差异很大。

## 核心差异拆解

### 1. 代码组织位置不同

Minimal API 常见写法：

```csharp
app.MapGet("/todos/{id}", (int id) => Results.Ok(new { Id = id }));
```

这种方式让 Endpoint 定义直接出现在入口附近，优点是：

- 很直观
- 很快能看到完整请求链路
- 对少量接口很省事

但接口一多时，`Program.cs` 或扩展注册文件容易变厚。

Controller 常见写法：

```csharp
[ApiController]
[Route("api/[controller]")]
public class TodosController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        return Ok(new { Id = id });
    }
}
```

它把同一资源的操作集中到一个类里，更适合把接口按领域分组。

### 2. 路由声明方式不同

Minimal API 多用：

- `MapGet`
- `MapPost`
- `MapPut`
- `MapDelete`
- `MapGroup`

Controller 多用：

- `[Route]`
- `[HttpGet]`
- `[HttpPost]`
- `[HttpPut]`
- `[HttpDelete]`

前者偏函数式、链式组织，后者偏特性驱动、类组织。

### 3. 参数绑定体验不同

Minimal API 更强调“参数签名就是约定”：

```csharp
app.MapGet("/todos/{id}", (int id, string? keyword) => ...);
```

Controller 更强调显式来源和模型绑定约定：

```csharp
public IActionResult Get([FromRoute] int id, [FromQuery] string? keyword)
```

在简单场景下，Minimal API 写起来更轻。

在复杂场景下，Controller 的显式性和传统习惯常常更利于多人协作与代码审查。

### 4. 横切扩展的挂载感受不同

两者都能做认证、授权、日志、异常处理、验证、OpenAPI，但体验不同。

Controller 更容易让人想到：

- 基类
- 过滤器
- 特性
- 约定式组织
- 一组资源共享行为

Minimal API 更容易让人想到：

- 路由分组
- Endpoint 过滤器
- 扩展方法
- 更局部、更函数式的组合

换句话说：

- Controller 的横切扩展更像“挂在类与动作上的体系”
- Minimal API 的横切扩展更像“挂在 Endpoint 和分组上的体系”

### 5. 文件膨胀风险不同

Minimal API 的主要风险不是能力不够，而是：

- Endpoint 越堆越多
- 注册代码横向展开
- 入口文件或模块文件失去可读性

Controller 的主要风险则更像：

- 类太多
- 动作方法太碎
- 目录层级变重
- 容易机械化地产生“控制器 + 服务 + DTO”模板代码

也就是说，两者都会乱，只是乱的方式不同。

## 什么时候更适合 Minimal API

下面这些场景通常更适合先选 Minimal API：

- 项目体量小到中等
- 接口数量不多，或能自然按少量模块分组
- 更看重开发速度和入口可见性
- 主要是内部 API、基础设施 API、后台任务配套 API
- 团队已经接受“按 Endpoint 分组 + 扩展方法”这种组织方式

例如：

- 健康检查与诊断端点
- 小型后台服务接口
- 内部工具 API
- 原型验证项目
- 边界清晰的 BFF 或网关辅助接口

## 什么时候更适合 Controller

下面这些场景通常更适合 Controller：

- 资源接口较多
- 团队成员对 MVC/Controller 约定更熟悉
- 需要更稳定的按资源分组方式
- 需要较多基于类或方法特性的组织手段
- 代码审查和职责划分更希望围绕“一个控制器一组资源”展开

例如：

- 中大型业务 API
- 团队协作周期长的项目
- 接口需要长期扩展和版本化
- 已经基于 Controller 形成团队习惯的系统

## 一个最小对比样例

### Minimal API 写法

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/todos/{id}", (int id) =>
{
    return Results.Ok(new TodoDto(id, $"Todo-{id}"));
});

app.MapPost("/todos", (CreateTodoRequest request) =>
{
    var created = new TodoDto(1, request.Title);
    return Results.Created($"/todos/{created.Id}", created);
});

app.Run();

record TodoDto(int Id, string Title);
record CreateTodoRequest(string Title);
```

特点是：

- 路由、参数、返回都很集中
- 看一个文件就能明白接口行为
- 非常适合快速起步

### Controller 写法

`Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

`TodosController.cs`

```csharp
[ApiController]
[Route("api/[controller]")]
public class TodosController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        return Ok(new TodoDto(id, $"Todo-{id}"));
    }

    [HttpPost]
    public IActionResult Create([FromBody] CreateTodoRequest request)
    {
        var created = new TodoDto(1, request.Title);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }
}

public record TodoDto(int Id, string Title);
public record CreateTodoRequest(string Title);
```

特点是：

- 入口更干净
- 资源接口更集中
- 更容易随着业务按控制器维度扩展

## 不要用错误问题来选型

以下问题通常问错了：

- “Minimal API 能不能做正式项目？”能。
- “Controller 是不是过时了？”不是。
- “哪个性能一定更高？”这通常不是决定性差异。

真正该问的是：

- 接口会不会迅速增多？
- 团队习惯按资源类组织还是按模块注册组织？
- 横切需求更适合挂在 Endpoint 还是控制器体系？
- 谁来维护这套代码，半年后还能不能快速定位？

## 一个实用的折中策略

很多项目并不需要绝对二选一，可以采用：

- 核心业务 API 走 Controller
- 小型基础设施端点、诊断端点、内部钩子走 Minimal API

或者：

- 前期用 Minimal API 快速起步
- 当资源边界和团队协作方式稳定后，再把大块业务迁到 Controller

前提是：

- 不要在同一个业务边界里混得太乱
- 目录结构和约定要清晰

## 容易混淆的点

### Minimal API 少代码，不等于更易维护

如果几十个接口都散在注册文件里，没有清晰模块边界，后期会比 Controller 更难收拾。

### Controller 更正式，不等于一定更重

如果按资源合理拆分，Controller 其实能让大项目结构更稳定，并不只是“老派写法”。

### 选型不是性能竞赛

大多数业务项目里，真正的瓶颈更常来自数据库、网络、序列化和业务设计，而不是“用了 Controller 还是 Minimal API”。

### 学习顺序和生产选型不是同一问题

学习时先看 Minimal API，往往更容易理解主链路；生产里是否继续用它，要看项目复杂度和团队协作方式。

## 最小实践

```csharp
// 版本 A：Minimal API
app.MapGet("/products/{id}", (int id) => Results.Ok(new { Id = id }));

// 版本 B：Controller
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult GetById(int id) => Ok(new { Id = id });
}
```

实践要求：

- 用同一个“商品查询 + 商品创建”需求分别写一版 Minimal API 和 Controller。
- 比较两版代码中：入口可读性、资源聚合度、参数显式程度、后续扩展空间。
- 假设接口从 2 个增长到 30 个，再说明你会倾向保留哪种组织方式。
- 用自己的话写一句结论：这两者的差异，到底是“能力差异”还是“组织差异”。

## 下一步

- 继续写 AP-06：把 DTO 拆分、输入输出模型、验证入口和“不要直接暴露实体”的原因整理成一篇 DTO/验证专题笔记。
