# CP-07 结构体布局、字段对齐和 StructLayout 为什么关键

## 问题

在 `P/Invoke` 里，为什么结构体看起来“字段一样”还会传错？`StructLayout`、字段对齐、偏移和大小验证到底在解决什么问题？

## 结论

1. 结构体互操作的核心不是字段名字对上，而是托管侧内存布局必须与原生侧 ABI 预期一致；只要偏移、对齐或大小不一致，原生函数读到的就是错误数据。
2. `StructLayout` 是显式告诉运行时如何布置托管结构体内存的关键属性。没有它或用错它，结构体在互操作边界上就可能失真。
3. `LayoutKind.Sequential` 适用于大多数“按声明顺序布局”的原生结构体；`LayoutKind.Explicit` 适用于联合体或需要精确字段偏移控制的场景；默认行为不应在互操作中盲目信任。
4. `Pack`、字段类型宽度、字符集以及嵌套结构体都会影响最终大小和偏移，因此判断一个结构体是否可互操作，必须落到“实际字节布局”上验证。
5. 最稳的做法不是凭感觉写结构体，而是同时做三件事：对照原生定义、显式声明布局策略、用 `Marshal.SizeOf` 或等价方式验证大小。

## 证据

- 从 `CP-05` 和 `CP-06` 可以看出，互操作问题的本质都是“托管语义和原生预期是否精确对齐”；结构体只是把这种对齐要求推进到字节布局层。
- 原生 API 里大量函数都通过结构体传复杂参数和返回数据，例如窗口信息、文件信息、系统时间、句柄描述；一旦布局错位，错误往往不是编译期暴露，而是运行期静默读错。
- 现实中很多“字段值莫名其妙”“部分字段正确，后面全错”“x86 能跑、x64 崩”的案例，本质都是对齐、位宽或偏移理解不准确。

## 关键拆分

### 1. 为什么字段一样还会错

因为原生函数不认识 C# 字段名，它只认识内存里第 0 字节、第 4 字节、第 8 字节分别是什么。

所以结构体是否正确，取决于：

- 字段顺序
- 字段宽度
- 填充字节
- 对齐边界
- 总大小

只要其中一项不一致，原生侧就会按错误偏移解释数据。

### 2. LayoutKind.Sequential

适用场景：

- 原生结构体按声明顺序排列字段。
- 不需要人为指定每个字段的精确偏移。

示例：

```csharp
[StructLayout(LayoutKind.Sequential)]
internal struct Point
{
    public int X;
    public int Y;
}
```

意义：

- 告诉运行时按字段声明顺序布局。
- 但仍可能受对齐和 `Pack` 规则影响。

### 3. LayoutKind.Explicit

适用场景：

- 需要模拟 C/C++ `union`。
- 必须显式控制字段偏移。

示例：

```csharp
[StructLayout(LayoutKind.Explicit)]
internal struct NumberUnion
{
    [FieldOffset(0)] public int Int32Value;
    [FieldOffset(0)] public float FloatValue;
}
```

意义：

- 运行时不再按顺序猜布局，而是按你指定的偏移精确摆放字段。

### 4. Pack 和对齐

`Pack` 用来约束字段对齐粒度。例如：

```csharp
[StructLayout(LayoutKind.Sequential, Pack = 1)]
internal struct Header
{
    public byte Version;
    public int Length;
}
```

关注点：

- 原生侧如果按 4 字节对齐，`byte` 后面可能会插入填充。
- `Pack = 1` 会减少填充，但不能随便乱设，必须和原生定义一致。

常见坑：

- 看到大小不对就盲目加 `Pack = 1`。
- 忽略不同平台或编译设置下的原生对齐规则。

### 5. 字段类型宽度

即使布局顺序对了，字段宽度不对也一样会错。例如：

- 把原生 `BOOL` 误当成 `byte`
- 把指针相关字段误写成 `int` 而不是 `IntPtr`
- 把 16 位、32 位、64 位整数混写

这类错误会直接改变后续字段偏移。

## 一个大小与偏移的例子

```csharp
[StructLayout(LayoutKind.Sequential)]
internal struct Example
{
    public byte A;
    public int B;
}
```

直觉上很多人会以为大小是 `1 + 4 = 5`，但实际往往不是。原因是：

- `A` 先占 1 字节。
- 为了让 `B` 按对齐要求开始，运行时可能插入填充字节。
- 最终总大小可能是 8，而不是 5。

这就是为什么不能靠肉眼估算替代验证。

## 最小实践

```csharp
using System;
using System.Runtime.InteropServices;

[StructLayout(LayoutKind.Sequential)]
internal struct Example
{
    public byte A;
    public int B;
}

Console.WriteLine(Marshal.SizeOf<Example>());
```

练习要求：

- 先猜 `Example` 的大小，再用 `Marshal.SizeOf` 验证。
- 再尝试加上 `Pack = 1`，观察大小变化。
- 再写一个 `Explicit` 示例，验证两个字段重叠时的效果。

## 一个更稳的结构体验证顺序

1. 找到原生结构体定义。
2. 确认每个字段的原生宽度。
3. 选择 `Sequential` 还是 `Explicit`。
4. 必要时声明 `Pack`。
5. 验证 `Marshal.SizeOf`。
6. 如果可行，再进一步验证关键字段偏移。

## 易混点

- 字段名字对上，不代表布局就对。
- `Sequential` 不是“完全没有规则”，它仍受对齐影响。
- `Pack = 1` 不是万能修复按钮，错用会让布局离原生定义更远。
- `IntPtr` 的意义不是“偷懒写个通用整数”，而是表达指针宽度跟平台相关。

## 下一步

- 继续完成 `CP-08`：补一篇“回调、委托保活、函数指针和调用约定在 P/Invoke 中如何配合”的笔记，把封送问题推进到控制流反向进入托管代码的场景。
