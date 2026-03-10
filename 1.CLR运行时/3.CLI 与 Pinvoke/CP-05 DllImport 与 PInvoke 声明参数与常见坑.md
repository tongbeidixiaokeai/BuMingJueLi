# CP-05 DllImport / PInvoke 声明参数与常见坑

## 问题

写一个 `P/Invoke` 声明时，`DllImport` 上那些参数分别在控制什么？最常见的错误通常出在哪里？

## 结论

1. `DllImport` 的本质是告诉运行时：要去哪个原生库、找哪个导出符号、按什么字符集和错误处理约定把托管声明映射到原生函数。
2. `EntryPoint`、`CharSet`、`SetLastError`、`CallingConvention`、`ExactSpelling` 这些参数不是装饰项，而是直接决定“能不能调到正确函数”和“调完后能不能正确解释结果”的关键控制面。
3. 最常见的问题不是语法写错，而是声明和真实原生签名不一致，例如调用约定不对、字符串编码不对、返回值类型不对、缓冲区方向判断错误。
4. `DllImport` 只解决“声明入口”的一部分问题，它不自动替你处理所有内存生命周期和复杂类型封送；因此 `CP-05` 只是互操作的起点，不是终点。
5. 调 `P/Invoke` 时应先建立一个固定检查顺序：库名 -> 导出名 -> 调用约定 -> 参数类型 -> 字符集 -> 错误处理 -> 生命周期与封送细节。

## 声明模板

```csharp
using System.Runtime.InteropServices;

internal static class NativeMethods
{
    [DllImport(
        "kernel32.dll",
        EntryPoint = "GetSystemDirectoryW",
        CharSet = CharSet.Unicode,
        SetLastError = true,
        ExactSpelling = true)]
    internal static extern uint GetSystemDirectory(
        System.Text.StringBuilder lpBuffer,
        uint uSize);
}
```

## 证据

- 从前面的 `CP-01` 到 `CP-04` 可以看到，托管运行时在执行前非常依赖精确的元数据和签名信息；`P/Invoke` 恰恰是在托管边界上人为补一份“原生方法签名描述”。如果描述错了，运行时就会在最外层绑定错对象。
- 实际调用 Win32 API 时，很多函数同时存在 `A/W` 版本、不同调用约定或不同返回值语义，这意味着只写出一个方法名远远不够。
- 后续要做字符串、结构体、数组和回调封送时，都建立在“入口声明先正确”的前提上，因此必须先把声明参数打透。

## 核心参数拆分

### 1. 库名

第一个参数例如 `"kernel32.dll"`，告诉运行时去哪里找目标原生库。

关注点：

- 名字是否正确。
- 平台上是否真的存在该库。
- 是否有位宽或平台差异。

常见坑：

- Windows 能找到的库，在 Linux/macOS 下未必存在。
- 32 位和 64 位环境下依赖库不同。

### 2. EntryPoint

`EntryPoint` 指定要绑定的导出符号名。

作用：

- 托管方法名可以和原生导出名不同。
- 可以显式绑定到 `A/W` 后缀版本，避免模糊行为。

常见坑：

- 不写 `EntryPoint` 时默认按托管方法名找导出，方法名改了就可能失配。
- Win32 常见 `MessageBoxA` / `MessageBoxW` 这类导出，如果只依赖默认字符集推断，行为不够稳定。

### 3. CharSet

`CharSet` 控制字符串相关参数和名称解析策略，常见值有：

- `CharSet.Unicode`
- `CharSet.Ansi`
- `CharSet.Auto`

作用：

- 决定字符串如何封送。
- 在某些情况下影响是否自动追加 `A/W` 名称后缀查找。

常见坑：

- 以为 `CharSet` 只影响字符串内容，不影响导出名匹配。
- 用 `Auto` 逃避明确选择，结果让代码的跨平台或跨版本行为变得不透明。

### 4. SetLastError

`SetLastError = true` 的含义不是“自动抛异常”，而是告诉运行时：调用结束后需要保留原生侧的 last-error 值，供托管端读取。

通常配合：

```csharp
Marshal.GetLastWin32Error()
```

常见坑：

- 没有设置 `SetLastError = true` 却去读 `GetLastWin32Error()`。
- 调用原生函数后又执行了其他托管或原生调用，导致错误码读取时机变晚。

### 5. CallingConvention

`CallingConvention` 控制参数传递和调用栈清理约定。

常见值：

- `Winapi`
- `Cdecl`
- `StdCall`

常见坑：

- 调用约定不匹配时，最典型后果是栈损坏、随机崩溃或返回后行为异常。
- 以为“能跑一次”就说明调用约定正确，这在互操作里是很危险的误判。

### 6. ExactSpelling

`ExactSpelling = true` 表示按给定名称精确查找，不再做额外名称修饰或推断。

适用场景：

- 你已经明确指定 `EntryPoint = "XXXW"`。
- 你不想让名称解析依赖 `CharSet` 推断。

常见坑：

- 没有搞清名称解析规则时，`ExactSpelling` 开或不开都可能导致“偶然可用，迁移后失效”。

## 一个更稳的排查顺序

当声明失败或行为异常时，建议按下面顺序检查：

1. 库文件是否存在且架构匹配。
2. 导出名是否真的存在。
3. 调用约定是否匹配。
4. 参数个数、顺序、宽度是否一致。
5. 字符串和字符集是否一致。
6. 返回值和错误处理语义是否一致。
7. 是否还有后续封送和生命周期问题。

## 最小实践

```csharp
using System.Runtime.InteropServices;
using System.Text;

internal static class NativeMethods
{
    [DllImport("kernel32.dll", EntryPoint = "GetSystemDirectoryW", CharSet = CharSet.Unicode, SetLastError = true, ExactSpelling = true)]
    internal static extern uint GetSystemDirectory(StringBuilder lpBuffer, uint uSize);
}
```

练习要求：

- 解释这里为什么要显式写 `EntryPoint = "GetSystemDirectoryW"`。
- 说明把 `StringBuilder` 改成 `string` 后为什么就不适合作为输出缓冲区。
- 说明如果漏掉 `SetLastError = true`，后续诊断会损失什么信息。

## 易混点

- `DllImport` 不是“自动适配原生函数”的魔法层；声明错了，运行时不会替你猜对。
- `CharSet` 不只是文本编码选项，它还可能影响名称绑定逻辑。
- `SetLastError = true` 不等于自动异常处理，它只是保留错误码。
- 参数类型“看起来差不多”并不够，互操作要求签名精确对齐。

## 下一步

- 继续完成 `CP-06`：补一篇“字符串、缓冲区和数组在 P/Invoke 中如何封送”的笔记，把声明参数进一步推进到最常见的数据边界问题。
