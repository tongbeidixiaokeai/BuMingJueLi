# NC-06 csproj 项目文件基础

## 问题

`.csproj` 到底在描述什么？`Project`、`PropertyGroup`、`ItemGroup`、`TargetFramework`、`PackageReference` 这些最常见节点分别承担什么职责？

## 结论

1. `.csproj` 本质上是 SDK 风格项目的构建声明文件，它不是“配置大杂烩”，而是在描述项目目标、输入项、依赖项和构建行为。
2. `Project` 是根节点，用来声明项目采用哪个 SDK；在现代 .NET 项目里，很多默认行为都来自这里指定的 SDK。
3. `PropertyGroup` 主要放项目级属性，例如目标框架、输出类型、可空上下文、隐式 using 等，它决定“这个项目按什么规则被构建”。
4. `ItemGroup` 主要放项目项，例如包引用、项目引用、内容文件、嵌入资源等，它决定“这个项目带哪些输入和依赖进入构建”。
5. 学懂 `.csproj` 的关键不是死记标签名，而是先区分“属性”和“项目项”这两类信息，再理解它们如何共同影响 restore、build、publish。

## 证据

- 当前我用 `dotnet new console` 生成了一个示例项目 `.tmp/CsprojShapeLab/CsprojShapeLab.csproj`，它采用了现代 SDK 风格写法，内容很短，但已经表达了目标框架、输出类型、隐式 using 和可空上下文等关键构建信息。
- 在上一节 [NC-05 dotnet SDK、CLI 与 Runtime 的关系](./NC-05%20dotnet%20SDK、CLI%20与%20Runtime%20的关系.md) 里已经明确，`dotnet build/publish` 走的是 SDK + MSBuild 链路，而 `.csproj` 正是这条链路的核心输入之一。
- 日常工程里大多数“为什么这个包被引进来”“为什么输出是 exe”“为什么目标框架变了之后编译报错”的问题，都能回到 `.csproj` 中找到源头。

## 一个最小示例

生成的控制台项目 `csproj` 大致像这样：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

这个例子很小，但已经足够说明现代 `.csproj` 的基本结构。

## 先看根节点 `Project`

```xml
<Project Sdk="Microsoft.NET.Sdk">
```

这一行至少表达了两层意思：

- 这是一个 SDK 风格项目
- 该项目默认采用 `Microsoft.NET.Sdk` 提供的一组构建规则和目标

也就是说，现代项目很多行为不是你手写出来的，而是 SDK 自动帮你带进来的。

## `PropertyGroup` 是什么

`PropertyGroup` 用来定义属性。属性更接近“项目级开关或参数”，例如：

- 目标框架是什么
- 输出产物是库还是可执行程序
- 是否开启可空引用类型分析
- 是否启用隐式 using
- 是否开启特定编译选项

### 常见属性 1：`TargetFramework`

```xml
<TargetFramework>net10.0</TargetFramework>
```

它表示项目面向 `net10.0` 这个目标框架构建。它会直接影响：

- 可用 API 面
- 生成产物的目标目录
- NuGet 依赖选择
- 运行时兼容边界

### 常见属性 2：`OutputType`

```xml
<OutputType>Exe</OutputType>
```

它决定输出形态。例如：

- `Exe` 通常表示可执行程序
- `Library` 通常表示类库

### 常见属性 3：`Nullable`

```xml
<Nullable>enable</Nullable>
```

它控制可空引用类型分析是否开启。这个属性不会直接改变 CLR 行为，但会改变编译期分析和警告行为。

### 常见属性 4：`ImplicitUsings`

```xml
<ImplicitUsings>enable</ImplicitUsings>
```

它让某些常用命名空间自动引入，减少模板项目里的样板代码。

## `ItemGroup` 是什么

`ItemGroup` 用来定义项目项。项目项更接近“参与构建的条目集合”，例如：

- `PackageReference`
- `ProjectReference`
- `Compile`
- `Content`
- `None`
- `EmbeddedResource`

如果 `PropertyGroup` 更像“规则和参数”，那 `ItemGroup` 就更像“输入清单和依赖清单”。

## `PackageReference` 为什么重要

典型形式：

```xml
<ItemGroup>
  <PackageReference Include="Serilog.AspNetCore" Version="9.0.0" />
</ItemGroup>
```

它表达的是：

- 当前项目依赖哪个 NuGet 包
- 使用哪个版本
- 该依赖会参与还原和后续构建

所以以后看到 NuGet 相关问题，第一反应应该去看 `.csproj` 或集中包版本管理文件，而不是先猜 IDE 出错。

## `ProjectReference` 和 `PackageReference` 的区别

### `ProjectReference`

表示当前项目依赖另一个本地项目，常见于多项目解决方案。

### `PackageReference`

表示当前项目依赖一个 NuGet 包，来源是包还原系统。

两者看起来都是“引用”，但来源、构建方式和版本管理方式完全不同。

## 多目标框架怎么表达

如果一个项目要同时面向多个目标框架，通常会写成：

```xml
<TargetFrameworks>netstandard2.0;net10.0</TargetFrameworks>
```

注意这里是 `TargetFrameworks`，复数形式。

它意味着：

- 同一份代码可能被编译多次
- 不同目标框架可能看到不同 API 面
- 包兼容性和条件编译复杂度会随之上升

所以多目标是能力，不是默认就该用的模式。

## 一个够用的理解框架

把 `.csproj` 先拆成三层看：

1. 这个项目采用哪个 SDK。
2. 这个项目有哪些属性开关。
3. 这个项目有哪些输入项和依赖项。

只要这三层关系清楚，后面再学习发布、测试、打包、条件构建就不会乱。

## 常见误解

### 误解 1：`.csproj` 只是记录项目名的地方

错。它是构建系统的核心输入之一，很多行为都从这里展开。

### 误解 2：`PropertyGroup` 和 `ItemGroup` 差不多

不对。前者偏属性参数，后者偏条目集合。理解这点后，很多 XML 看起来就不乱了。

### 误解 3：改了 `TargetFramework` 只是换个字符串

不对。它可能同时改变 API 可用性、依赖解析、输出目录和运行兼容边界。

## 最小实践

```powershell
dotnet new console -n CsprojStudyLab
dotnet add .\CsprojStudyLab\ package Serilog.AspNetCore
dotnet new classlib -n SharedLib
dotnet add .\CsprojStudyLab\ reference .\SharedLib\SharedLib.csproj
```

练习要求：

- 打开 `CsprojStudyLab.csproj`，观察加入包引用前后的变化。
- 再加入项目引用，比较 `PackageReference` 和 `ProjectReference` 的差异。
- 把 `TargetFramework` 改成另一个目标框架，再观察构建行为和输出路径变化。
- 尝试自己增加一个 `PropertyGroup` 属性，并说明它属于“规则参数”还是“输入项”。

## 下一步

- 继续写 NC-07：进入发布模型，把 framework-dependent、self-contained、single-file、AOT 放在一张对比表里，解决“到底该怎么发”和“为什么产物差异这么大”这两个高频问题。
