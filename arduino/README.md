# Arduino 笔记

这里整理 Arduino 编程笔记，主要参考 Arduino 官方语言参考，并结合自己的理解和示例重新组织成中文。

- 官方来源：[Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- 许可说明：Arduino 官方文档采用 CC BY-SA 4.0 许可，翻译整理内容会注明来源并遵循相同许可要求。

## 目录

```text
arduino/
├── README.md
└── 基础语法/
    ├── 基础语法.md
    ├── 数据类型与变量.md
    ├── 数字输入输出.md
    ├── 串口通信.md
    ├── 速查表.md
    └── ……
```

## 笔记索引

### 基础语法

- [基础语法](基础语法/基础语法.md)：程序结构、`setup()` 与 `loop()`、注释、语句与代码块
- [数字输入输出](基础语法/数字输入输出.md)：`pinMode()`、`digitalWrite()`、`digitalRead()`（翻译整理样例，待确认样式）
- [速查表](基础语法/速查表.md)：常用函数和常量速查
- 数据类型与变量（待整理）
- 串口通信（待整理）
- 运算符、控制结构、函数、数组与字符串（待整理）

### 后续主题

- 模拟输入输出：`analogRead()`、`analogWrite()` 等
- 时间与延时：`delay()`、`millis()`、`micros()` 等
- 中断：`attachInterrupt()` 等
- 数学、三角函数、随机数、字符判断、位与字节操作
- 高级输入输出：`tone()`、`pulseIn()`、`shiftIn()`、`shiftOut()` 等
- 通信接口：SPI、Wire（I2C）、Stream、Print
- USB 与 Wi-Fi：Keyboard、Mouse、WiFi 等
- 常用库与示例项目

## 整理进度

- [x] 建立 Arduino 目录和索引
- [x] 基础语法入门笔记
- [x] 数字输入输出样例（等待确认翻译整理样式）
- [ ] 程序结构：控制结构、自定义函数
- [ ] 变量与常量：数据类型、常量、类型转换、变量作用域
- [ ] 函数：模拟 I/O、时间、数学、字符、位与字节
- [ ] 函数：中断、通信、USB、Wi-Fi
- [ ] 补充自己的示例项目和排错记录
