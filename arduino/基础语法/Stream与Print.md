# Arduino Stream 与 Print

> 来源：根据 [Arduino 官方语言参考](https://docs.arduino.cc/language-reference/) 的 Stream 与 Print 分类翻译整理，并加入中文注释和补充理解。Arduino 官方文档采用 CC BY-SA 4.0 许可。

## 完整示例（可直接运行）

在串口监视器里输入一行文字或数字，程序用 Stream 的解析函数读出来再打印回去。不需要任何接线。

### 接线

无，USB 连接电脑即可。串口监视器波特率选 115200，行尾选“换行符”。

### 代码

```cpp
void setup() {
  Serial.begin(115200);
  Serial.setTimeout(100);  // 解析等待超时 100ms，避免久等
  Serial.println("输入一个整数并回车，例如 42");
}

void loop() {
  if (Serial.available() > 0) {
    long value = Serial.parseInt();       // 从输入流里解析整数
    String rest = Serial.readStringUntil('\n');  // 读掉这一行剩余部分
    Serial.print("解析到整数: ");
    Serial.println(value);
    Serial.print("十六进制: 0x");
    Serial.println(value, HEX);           // Print 的格式化输出
  }
}
```

### 运行效果

输入 `42` 回车，串口打印 `解析到整数: 42` 和 `十六进制: 0x2A`。输入带文字的内容如 `abc42`，`parseInt()` 会跳过非数字字符找到 42（补充理解）。

---

## 概述

`Print` 是抽象基类，为不同输出设备提供统一的打印接口，定义 `write()`、`print()`、`println()`；`Stream` 继承自 `Print`，在此基础上定义读取与解析函数。两者一般不直接调用，而是通过使用它们的类间接使用：

- 依赖 Stream 的有：`Serial`、`Wire`、Ethernet、SD 等。
- 使用 Print 的有：`Serial`、LiquidCrystal、Ethernet、WiFi 等。

也就是说，`Serial.print()`、`lcd.print()`、网络客户端的 `print()` 用法一致，`Serial.parseInt()` 与其他流的解析也一致（补充理解）。串口本身的用法见《串口通信》一篇，本篇讲这套共用接口。

## Print：write() / print() / println()

### 说明

`write()` 发送原始字节；`print()` 把数据转成可读文本发送；`println()` 与 `print()` 相同，但末尾加回车换行（`\r\n`）。

### 语法

```cpp
size_t n1 = obj.write(value);
size_t n2 = obj.write(buffer, size);
size_t n3 = obj.print(value);
size_t n4 = obj.print(value, format);
size_t n5 = obj.println(value);
size_t n6 = obj.println();  // 只输出一个换行
```

### 参数

| 参数 | 含义 |
| --- | --- |
| `value` | 字节、字符、字符串、`String`、整数、浮点数等 |
| `buffer` / `size` | 字节数组及长度（`write` 原样发送） |
| `format` | 整数用 `BIN`/`OCT`/`DEC`/`HEX`；浮点数表示保留的小数位数 |

### 返回值

实际写出的字节数（`size_t`），多数情况下可忽略。

### 示例（补充理解）

```cpp
Serial.print(255, HEX);   // 打印 FF（不带 0x 前缀）
Serial.println(3.14159, 2);  // 打印 3.14
Serial.write(65);         // 发送字节 65，监视器显示字符 A
```

注意 `print(65)` 打印的是文本 `65`，`write(65)` 发送的是字符 `A`，这是最常见的混淆点（补充理解）。

## Stream 读取：available() / read() / peek()

### 说明

`available()` 返回已到达、可读取的字节数；`read()` 取走一个字节；`peek()` 只看下一个字节不取走。

### 语法与返回值

```cpp
int n = stream.available();  // 可读字节数
int c = stream.read();       // 一个字节（0～255），无数据返回 -1
int p = stream.peek();       // 下一个字节但不取走，无数据返回 -1
```

## Stream 批量读取

### 说明

把一段数据读进缓冲区或 `String`，都受超时限制（见下文 `setTimeout()`）。

### 语法与返回值

```cpp
size_t n = stream.readBytes(buffer, length);              // 返回实际读到的字节数
size_t m = stream.readBytesUntil(terminator, buffer, length);
String s1 = stream.readString();          // 读到超时为止
String s2 = stream.readStringUntil(terminator);  // 读到终止符为止（不含终止符）
```

`readBytesUntil()` 遇到终止符就停，终止符本身不存入缓冲区（补充理解）；缓冲区要预留位置并自己补字符串结尾 `\0` 才能当 C 字符串用（补充理解）。

## Stream 查找：find() / findUntil()

### 说明

在输入流中查找目标字符串，读过的内容会被丢弃。常用于跳过协议头、定位关键字（补充理解）。

### 语法与返回值

```cpp
bool ok1 = stream.find(target);                 // 找到返回 true，超时返回 false
bool ok2 = stream.findUntil(target, terminator);  // 找 target，但先遇 terminator 则失败
```

## Stream 解析：parseInt() / parseFloat()

### 说明

从流中解析出整数或浮点数：跳过前面的非数字字符，读到非数字字符或超时为止。`parseInt()` 可带跳过字符参数（补充理解，如千分位逗号）。

### 语法与返回值

```cpp
long i = stream.parseInt();     // 解析不到数字时超时返回 0
float f = stream.parseFloat();  // 同理返回 0.0
```

## 配置与缓冲：setTimeout() / getTimeout() / flush()

### 说明

`setTimeout(ms)` 设置上述阻塞读取/解析的超时（默认 1000ms）；`getTimeout()` 读回当前设置。`flush()` 等待输出缓冲区发送完毕（对串口而言，补充理解）。

### 语法

```cpp
stream.setTimeout(100);
unsigned long t = stream.getTimeout();
stream.flush();
```

## 注意事项

- 解析类函数（`parseInt`、`readString`、`find` 等）是阻塞的，最长等到超时；主循环对实时性有要求时把超时调小，或自己用 `available()` + `read()` 逐字节拼（补充理解）。
- `parseInt()` 返回 0 既可能表示输入了 0，也可能表示没解析到，要区分需先判断输入内容（补充理解）。
- `readString()` 要等满超时才返回，感觉“反应慢”多半是默认 1000ms 超时；用 `readStringUntil('\n')` 配合行尾发送更跟手（补充理解）。
- `print()` 浮点数默认保留 2 位小数，需要更多位要显式给位数（补充理解）。
- 同一套接口在 `Serial`、`Wire`、文件、网络流上通用，学会一处处处可用；但每个类的缓冲区大小、是否阻塞等细节仍看各自实现（补充理解）。

## 常见问题

- **输入后要等 1 秒才有反应**：`readString()`/`parseInt()` 的默认超时，用 `setTimeout()` 调小或改用行尾终止符。
- **打印数字变成乱码/字符**：把 `print()` 写成了 `write()`。
- **解析结果少了负号或小数**：`parseInt()` 不处理小数点，带小数要用 `parseFloat()`。

## 参考

- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Stream](https://docs.arduino.cc/language-reference/en/functions/communication/stream)
- [Print](https://docs.arduino.cc/language-reference/en/functions/communication/print)
