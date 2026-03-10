# NC-05 dotnet SDK、CLI 与 Runtime 的关系

## 问题

平时我们一直在用 `dotnet` 命令，但 `dotnet`、SDK、CLI、Runtime、Target Framework 到底分别是什么？开发、构建、运行时到底依赖谁？

## 结论

1. `dotnet` 是统一入口命令，但它背后同时承载了“开发工具入口”和“运行时宿主入口”两种角色，不能把它简单等同于 SDK 或 Runtime 其中之一。
2. SDK 主要服务于开发阶段，负责模板、还原、编译、发布、MSBuild 集成等能力；没有 SDK，很多 `dotnet new/build/test/publish` 都无法执行。
3. Runtime 主要服务于执行阶段，负责让已经构建好的应用真正跑起来；没有合适的 Runtime，应用即使编译成功也可能启动失败。
4. Target Framework 描述的是“这份程序集面向哪个 .NET API/运行时目标构建”，它决定兼容边界，不等于当前机器上实际正在使用的 SDK 版本。
5. 判断一个问题属于“开发链路”还是“运行链路”，先看它发生在 `restore/build/publish`，还是发生在 `dotnet app.dll` / 应用启动阶段，这能快速缩小排查面。

## 证据

- 当前机器 `dotnet --info` 显示 SDK 版本为 `10.0.103`，同时 Host 版本为 `10.0.3`，这直接说明 SDK 和运行宿主在概念上是分开的。
- 当前机器还安装了多个 SDK 版本：`5.0.408`、`8.0.100`、`9.0.101`、`10.0.100-rc.1`、`10.0.103`，说明开发工具链支持多版本并存。
- 同一台机器上还安装了多个 `Microsoft.NETCore.App` 和 `Microsoft.AspNetCore.App` 运行时版本，说明应用运行依赖的并不是“某一个 SDK”，而是实际可用的共享运行时。

## 一张关系图

```text
dotnet 命令
  -> CLI 入口: new / restore / build / test / publish
       -> 依赖 SDK + MSBuild + 模板/工作负载/工具链
  -> 运行入口: dotnet app.dll
       -> 依赖 host + 对应 Runtime

项目文件
  -> TargetFramework / 包引用 / 构建配置
       -> 影响编译目标与产物形态
```

## 先拆开几个概念

### 1. `dotnet` 命令

`dotnet` 是统一入口。你每天敲的：

- `dotnet new`
- `dotnet restore`
- `dotnet build`
- `dotnet test`
- `dotnet publish`
- `dotnet MyApp.dll`

表面上都长得一样，但背后不是同一条能力链。

### 2. CLI

CLI 可以理解成命令行交互层。它负责把你输入的命令映射到对应的 SDK 功能或运行宿主行为。

所以 CLI 更像“使用入口”，而不是全部能力本体。

### 3. SDK

SDK 是开发工具包，重点解决这些问题：

- 创建项目模板
- 还原 NuGet 包
- 调用 MSBuild 执行编译
- 执行测试、发布、打包等流程
- 提供某些开发期 workload 和工具支持

如果机器只有 Runtime 没有 SDK，通常你能运行现成应用，但不能完成完整开发构建链路。

### 4. Runtime

Runtime 是运行时环境，重点解决：

- 托管程序如何启动
- 共享框架如何被解析
- CoreCLR 如何被加载
- BCL 和运行时组件如何提供给应用执行

它关注的是“怎么跑”，不是“怎么产出”。

### 5. Target Framework

`TargetFramework` 或 `TargetFrameworks` 出现在项目文件中，用来声明这份项目产物面向哪个目标框架，例如：

- `net8.0`
- `net9.0`
- `net10.0`
- `netstandard2.0`

它表达的是编译目标和 API 面，不是“机器当前安装了什么”。

## 开发阶段和运行阶段怎么区分

### 开发阶段

典型命令：

- `dotnet new`
- `dotnet restore`
- `dotnet build`
- `dotnet test`
- `dotnet publish`

这类问题常见依赖：

- SDK 是否安装
- `global.json` 是否锁定版本
- 项目文件是否正确
- NuGet 还原是否正常
- MSBuild 目标是否可执行

### 运行阶段

典型命令：

- `dotnet MyApp.dll`
- 直接启动已发布产物

这类问题常见依赖：

- 对应 Runtime 是否安装
- Host 能否解析共享框架
- 发布模式是否匹配部署环境
- 依赖程序集和运行时配置是否完整

## 一个容易混淆的点

### “我装了 .NET，为什么还不能 build？”

因为“装了 .NET”这句话不够精确。

它可能只意味着：

- 你装了 Runtime，但没装 SDK
- 你装了低版本 SDK，但项目需要更高版本
- 你装了 SDK，但 `global.json` 锁到了别的版本

所以以后看到这类问题，先问清楚是少 SDK、少 Runtime，还是版本解析错了。

## 当前机器给出的直观例子

从当前环境看：

- SDK 最新稳定版本是 `10.0.103`
- Host 版本是 `10.0.3`
- 安装了多个 `Microsoft.NETCore.App` 与 `Microsoft.AspNetCore.App`
- 当前目录没有 `global.json`

这意味着：

- 本机开发链路默认可选用已安装 SDK 中的合适版本
- 某些应用可以按共享运行时模式执行
- 如果未来某仓库加了 `global.json`，SDK 选择行为就可能发生变化

## 一个够用的判断框架

当你遇到问题时，先问这四个问题：

1. 失败发生在构建前后，还是发生在应用启动时？
2. 当前机器缺的是 SDK，还是缺的是 Runtime？
3. 项目目标框架是什么，和机器已安装能力是否匹配？
4. 是否有 `global.json`、发布模式或部署环境在改变默认行为？

这比笼统地说“是不是 .NET 版本不对”更有信息量。

## 最小实践

```powershell
dotnet --info
dotnet --list-sdks
dotnet --list-runtimes
dotnet new console -n DotnetToolchainLab
dotnet build .\DotnetToolchainLab\
dotnet .\DotnetToolchainLab\bin\Debug\net10.0\DotnetToolchainLab.dll
```

练习要求：

- 记录哪几个命令体现“开发阶段”，哪几个命令体现“运行阶段”。
- 用自己的话解释 `dotnet` 命令为什么既像工具箱入口，又像应用启动器。
- 打开生成项目的 `csproj`，观察 `TargetFramework` 并说明它和本机安装 SDK/Runtime 的关系。
- 写出一个“能 build 但不能 run”或“能 run 某应用但不能 build 新项目”的场景。

## 下一步

- 继续写 NC-06：进入 `csproj` 项目文件，梳理 `PropertyGroup`、`ItemGroup`、`TargetFramework`、`PackageReference` 这些最常见的工程化基础元素。
