# CP-06 字符串、缓冲区和数组在 PInvoke 中如何封送

## 问题

在 `P/Invoke` 中，托管侧的 `string`、`StringBuilder`、`byte[]`、`char[]`、普通数组看起来都像“数据容器”，但它们跨到原生边界时究竟分别怎么传？什么时候适合输入，什么时候适合输出？

## 结论

1. 互操作里的关键不是“这个类型能不能传”，而是“原生函数希望拿到的是只读输入、可写缓冲区、长度已知数组，还是调用后由调用方读取的新内容”。
2. `string` 更适合表达只读输入文本；`StringBuilder` 更适合表达可写字符串缓冲区；两者虽然都和文本有关，但在封送方向上完全不同。
3. 数组封送必须同时关注元素类型、长度来源和方向。只知道“这是个 `byte[]`”不够，还要知道长度由谁提供、谁负责写、写回多少数据。
4. 最常见的错误不是语法层面的，而是缓冲区容量不够、把输入参数误当输出缓冲区、忘记传长度、或误以为原生侧会自动知道托管数组边界。
5. 处理字符串和数组时，稳定做法是同时把三件事说清：字符集/元素类型、容量/长度、调用后结果如何读取。

## 证据

- 从 `CP-05` 可知，`DllImport` 只解决入口声明，不自动替你补齐真实数据边界语义；而字符串和数组正是最常见的数据边界。
- Win32 和其他原生 API 中，大量函数都采用“指针 + 长度”或“可写缓冲区 + 容量”的模式，这与托管端平常使用不可变字符串或自动扩容集合的体验差异很大。
- 真实故障里，很多“偶发乱码”“返回值正确但内容不对”“调完直接崩”本质上都不是函数找错，而是封送方向或缓冲区约束理解错了。

## 常见类型分工

### 1. string

适合场景：

- 作为输入文本传给原生函数。
- 调用期间不希望原生侧把它当可写缓冲区修改。

特点：

- 托管字符串本身是不可变的。
- 常与 `CharSet` 一起决定编码封送方式。

常见坑：

- 把 `string` 当成输出缓冲区用。
- 忽略字符集，导致 `A/W` 版本或编码行为不一致。

### 2. StringBuilder

适合场景：

- 原生函数需要写回文本到调用方提供的缓冲区。

特点：

- 可以在托管端预先分配容量。
- 调用后可直接读取写回结果。

常见坑：

- 忘记设置足够容量。
- 以为 `Length` 和 `Capacity` 是一回事。
- 没有结合返回值判断实际写入长度。

### 3. byte[] / char[] / 其他数组

适合场景：

- 传递连续内存块。
- 与原生 API 的“缓冲区 + 长度”模式对接。

关注点：

- 元素类型是否与原生侧匹配。
- 是否需要 `[In]`、`[Out]` 或双向。
- 长度由谁提供、是否存在实际写回长度参数。

常见坑：

- 只传数组，不传长度。
- 原生函数写回的长度超过托管端数组容量。
- 误以为数组长度总会自动被原生 API 感知。

## 三种典型模式

### 模式 1：只读输入字符串

```csharp
[DllImport("user32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
internal static extern int MessageBoxW(IntPtr hWnd, string text, string caption, uint type);
```

特点：

- `text` 和 `caption` 是输入参数。
- 原生侧读取内容，不应把它们当输出缓冲区修改。

### 模式 2：可写文本缓冲区

```csharp
[DllImport("kernel32.dll", EntryPoint = "GetSystemDirectoryW", CharSet = CharSet.Unicode, SetLastError = true, ExactSpelling = true)]
internal static extern uint GetSystemDirectory(StringBuilder lpBuffer, uint uSize);
```

特点：

- `lpBuffer` 是调用方准备好的输出缓冲区。
- `uSize` 是容量说明，不传就无法安全写回。

### 模式 3：二进制数组 + 长度

```csharp
[DllImport("someNative.dll")]
internal static extern int FillBuffer([Out] byte[] buffer, int bufferLength);
```

特点：

- 原生侧看到的是一块连续内存和它的长度。
- 结果是否有效，要结合返回值或额外长度参数解释。

## 一个更稳的判断顺序

遇到字符串或数组参数时，先按下面顺序判断：

1. 这是输入、输出，还是双向参数。
2. 原生侧看到的是文本还是字节序列。
3. 缓冲区容量由谁分配。
4. 实际写入长度如何返回。
5. 调用后应如何读取和截断结果。

## 最小实践

```csharp
using System.Runtime.InteropServices;
using System.Text;

internal static class NativeMethods
{
    [DllImport("kernel32.dll", EntryPoint = "GetSystemDirectoryW", CharSet = CharSet.Unicode, SetLastError = true, ExactSpelling = true)]
    internal static extern uint GetSystemDirectory(StringBuilder lpBuffer, uint uSize);
}

var buffer = new StringBuilder(260);
var written = NativeMethods.GetSystemDirectory(buffer, (uint)buffer.Capacity);
var text = buffer.ToString();
```

练习要求：

- 说明为什么这里必须把 `buffer.Capacity` 传给原生函数。
- 解释为什么 `StringBuilder` 比 `string` 更适合作为输出缓冲区。
- 再写一个 `byte[] + length` 的伪声明，说明如果只传数组不传长度会留下什么隐患。

## 易混点

- `string` 和 `StringBuilder` 都能表示文本，但封送语义完全不同。
- `byte[]` 不是“天然安全”的原生缓冲区替代品；长度和方向没有说清，一样会出问题。
- 有返回值不代表结果就在返回值里，很多 API 实际内容写在缓冲区里。
- 缓冲区容量和实际写入长度是两回事，调用后不能偷懒混用。

## 下一步

- 继续完成 `CP-07`：补一篇“结构体布局、字段对齐和 `StructLayout` 在 P/Invoke 中为什么关键”的笔记，把封送问题推进到更容易踩坑的内存布局层。
