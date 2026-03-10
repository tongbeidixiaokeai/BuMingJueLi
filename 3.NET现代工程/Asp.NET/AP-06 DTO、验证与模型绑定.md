# AP-06 DTO、验证与模型绑定

## 问题

为什么 Web API 里常常要写 DTO，而不是直接把数据库实体或领域对象拿来当请求和响应模型？请求验证应该放在哪里做，DTO、验证和模型绑定之间又是什么关系？

## 结论

1. DTO 的核心价值不是“多写几个类”，而是明确 API 边界，让输入、输出和内部模型各司其职。
2. 不应把实体直接暴露给外部请求和响应，因为实体往往承载数据库结构、内部状态或不适合公开的字段，这会把 API 契约和内部实现绑死。
3. 输入 DTO 和输出 DTO 应分开思考。创建请求、更新请求、列表返回、详情返回通常不是同一种结构。
4. 模型绑定负责“把请求数据变成 .NET 对象”，验证负责“判断这个对象是否合法”，它们是连续但不同的两个阶段。
5. 验证不是最后补上的装饰，而是 API 契约的一部分。越早把输入规则定清楚，后续服务层和数据层越稳定。

## 证据

- 当前目录前几篇笔记已经建立了路由、参数绑定、异常处理和 API 风格差异，本篇是在这些基础上回答“请求对象该长什么样、边界如何收口”。
- 实际项目里最常见的接口腐化方式之一，就是直接把 EF Core 实体暴露给外部，导致字段泄露、过度绑定、版本演化困难和业务规则混乱。
- ASP.NET Core 的模型绑定和验证机制天然围绕“输入模型”工作，这本身就说明 API 输入边界应该是显式设计出来的，而不是顺手把内部对象拿来复用。

## 先建立三个层次

可以先把 API 数据模型分成三层：

- 请求输入模型
- 业务内部模型
- 响应输出模型

简化理解：

```text
HTTP Request
  -> Input DTO
  -> 业务处理 / 实体 / 领域对象
  -> Output DTO
  -> HTTP Response
```

如果这三层不分，短期省代码，长期会把：

- API 契约
- 数据库存储结构
- 业务内部状态

全部绑成一团。

## DTO 到底解决什么问题

### 1. 避免直接暴露实体字段

假设你有一个实体：

```csharp
public class User
{
    public int Id { get; set; }
    public string UserName { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public bool IsDeleted { get; set; }
    public DateTime CreatedAtUtc { get; set; }
}
```

如果直接把它当响应返回，风险很明显：

- `PasswordHash` 这类字段可能被误暴露
- `IsDeleted` 这类内部状态未必适合对外公开
- 响应结构会被数据库字段强行决定

更合理的响应 DTO 可能是：

```csharp
public record UserDto(int Id, string UserName, DateTime CreatedAtUtc);
```

### 2. 避免请求过度绑定

如果直接把实体拿来接收请求，例如：

```csharp
public IActionResult Create(User user)
```

外部请求就可能把不该由客户端控制的字段也传进来，例如：

- `Id`
- `IsDeleted`
- `CreatedAtUtc`
- 内部状态字段

更合理的输入 DTO 应该只开放允许提交的字段：

```csharp
public record CreateUserRequest(string UserName, string Password);
```

这样 API 契约更清楚，也更安全。

### 3. 输入和输出通常不是一个结构

创建请求需要的字段，和详情返回需要的字段，往往根本不是一回事。

例如：

- 创建用户时要 `Password`
- 返回用户详情时绝不能再返回 `Password`

所以常见拆分方式是：

- `CreateUserRequest`
- `UpdateUserRequest`
- `UserListItemDto`
- `UserDetailDto`

而不是一个万能 `UserDto` 打天下。

## 模型绑定和验证的关系

### 1. 模型绑定先发生

模型绑定先把 HTTP 请求数据映射成参数对象，例如：

```csharp
app.MapPost("/users", (CreateUserRequest request) => ...);
```

这里框架先做的是：

- 读取 JSON 请求体
- 尝试反序列化成 `CreateUserRequest`

如果连绑定都失败，例如 JSON 格式不对、类型不匹配，后面验证就谈不上了。

### 2. 验证在绑定后判断是否合法

绑定成功后，下一步才是判断：

- 用户名是否为空
- 密码长度是否达标
- 邮箱格式是否正确
- 数值范围是否合理

所以：

- 绑定回答“能不能变成对象”
- 验证回答“这个对象合不合法”

### 3. 两者不要混为一谈

例如：

- `price` 传了字符串而不是数字，这更像绑定/转换问题
- `price` 是数字，但小于 0，这更像业务或输入验证问题

这两类失败最终都可能表现为 `400`，但定位思路不同。

## 常见 DTO 拆分方式

### 创建请求 DTO

```csharp
public sealed class CreateProductRequest
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

职责是：

- 只描述创建时允许客户端提交的字段

### 更新请求 DTO

```csharp
public sealed class UpdateProductRequest
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

职责是：

- 描述更新动作允许修改的字段

### 列表输出 DTO

```csharp
public sealed record ProductListItemDto(int Id, string Name, decimal Price);
```

职责是：

- 提供列表所需最小信息
- 避免把详情字段全带出去

### 详情输出 DTO

```csharp
public sealed record ProductDetailDto(
    int Id,
    string Name,
    decimal Price,
    string Description,
    DateTime CreatedAtUtc);
```

职责是：

- 提供详情页真正需要的字段

这样做的好处是：

- 不同接口返回结构更贴合使用场景
- 后续调整字段影响面更可控

## 验证应该放在哪里

### 1. 输入结构上的基本规则放在输入模型附近

例如：

- 必填
- 长度限制
- 数值范围
- 字符串格式

这些规则本质上属于 API 契约本身，应该尽量靠近输入 DTO。

### 2. 业务规则验证放在业务层

例如：

- 用户名是否已存在
- 商品是否已下架不能购买
- 当前状态是否允许重复提交

这些更像业务判断，不适合全都挤进 DTO 验证里。

可以先记成：

- DTO 验证：这个输入形状基本合法么？
- 业务验证：这个请求在当前业务上下文中允许么？

### 3. 不要把所有验证都塞到控制器或 Endpoint 里

如果每个接口都手写一堆：

```csharp
if (string.IsNullOrWhiteSpace(request.Name)) ...
if (request.Price < 0) ...
```

随着接口变多，代码会迅速变碎。

更好的方向是：

- 把基础输入规则靠近 DTO
- 把业务规则放进服务层
- 控制器或 Endpoint 主要负责协调和返回结果

## 一个最小样例

### 不推荐的写法：直接暴露实体

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public bool IsDeleted { get; set; }
    public DateTime CreatedAtUtc { get; set; }
}

app.MapPost("/products", (Product product) =>
{
    return Results.Ok(product);
});
```

问题在于：

- 输入边界不清晰
- 客户端能传哪些字段不受控
- 响应会把内部字段一起带出去

### 更合理的写法：输入输出分离

```csharp
public sealed class CreateProductRequest
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public sealed record ProductDto(int Id, string Name, decimal Price);

app.MapPost("/products", (CreateProductRequest request) =>
{
    var entity = new Product
    {
        Id = 1,
        Name = request.Name,
        Price = request.Price,
        CreatedAtUtc = DateTime.UtcNow
    };

    var response = new ProductDto(entity.Id, entity.Name, entity.Price);
    return Results.Created($"/products/{entity.Id}", response);
});
```

这样请求和响应的契约都更清楚。

## 容易混淆的点

### DTO 不是为了“显得专业”

DTO 存在的理由是边界控制，而不是形式主义。如果一个接口确实极小，也不等于要机械拆出十几个类型；关键是明确边界。

### 不要把 DTO 和实体强行一比一映射

DTO 是 API 契约模型，不是数据库镜像。它应该服务于接口语义，而不是服务于表结构对齐。

### 验证通过，不代表业务就一定能执行

输入合法，只说明请求形状没问题；并不代表当前库存够、当前状态允许、当前用户有权限。

### 模型绑定成功，不等于数据可信

反序列化成功只能说明“长得像”，不能说明“这个值就是合理的”。这正是验证存在的必要性。

## 最小实践

```csharp
public sealed class CreateOrderRequest
{
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
}

public sealed record OrderDto(int Id, string CustomerName, decimal TotalAmount);

app.MapPost("/orders", (CreateOrderRequest request) =>
{
    if (string.IsNullOrWhiteSpace(request.CustomerName))
    {
        return Results.Problem(
            title: "CustomerName is required.",
            statusCode: StatusCodes.Status400BadRequest);
    }

    if (request.TotalAmount <= 0)
    {
        return Results.Problem(
            title: "TotalAmount must be greater than 0.",
            statusCode: StatusCodes.Status400BadRequest);
    }

    var response = new OrderDto(1, request.CustomerName, request.TotalAmount);
    return Results.Created("/orders/1", response);
});
```

实践要求：

- 把输入 DTO 和输出 DTO 明确拆开，不要直接返回请求对象。
- 再给 `CreateOrderRequest` 增加一个内部不应由客户端提交的字段，说明为什么不能直接暴露实体。
- 比较“绑定失败”和“验证失败”的差异，分别构造一个示例请求。
- 用自己的话总结：DTO 真正保护的到底是什么边界。

## 下一步

- 继续写 AP-07：把 OpenAPI、Swagger、健康检查与基础接口可观测性整理成一篇实践笔记。
