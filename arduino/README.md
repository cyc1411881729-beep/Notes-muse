# Arduino 笔记

这里整理 Arduino 编程笔记，主要参考 Arduino 官方语言参考，并结合自己的理解和示例重新组织成中文。每篇笔记开头都有一个可直接运行的完整示例。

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
    ├── 模拟输入输出.md
    ├── 时间与延时.md
    ├── 串口通信.md
    ├── 运算符.md
    ├── 控制结构.md
    ├── 自定义函数与预处理.md
    ├── 数组与字符串.md
    ├── 数学函数.md
    ├── 三角函数与随机数.md
    ├── 字符判断.md
    ├── 位与字节操作.md
    ├── 中断.md
    ├── 高级输入输出.md
    ├── SPI通信.md
    ├── I2C通信Wire.md
    ├── Stream与Print.md
    ├── USB键盘Keyboard.md
    ├── USB鼠标Mouse.md
    ├── WiFi无线网络.md
    ├── 常量与类型转换.md
    ├── 作用域与限定符.md
    └── 速查表.md
```

## 笔记索引

### 基础语法

- [基础语法](基础语法/基础语法.md)：程序结构、`setup()` 与 `loop()`、注释、语句与代码块
- [数据类型与变量](基础语法/数据类型与变量.md)：常用类型、取值范围、作用域、常量与类型转换
- [数字输入输出](基础语法/数字输入输出.md)：`pinMode()`、`digitalWrite()`、`digitalRead()`
- [模拟输入输出](基础语法/模拟输入输出.md)：`analogRead()`、`analogWrite()`、参考电压与分辨率
- [时间与延时](基础语法/时间与延时.md)：`delay()`、`delayMicroseconds()`、`millis()`、`micros()`
- [串口通信](基础语法/串口通信.md)：`Serial.begin()`、`print()`、`available()`、`read()` 等
- [速查表](基础语法/速查表.md)：常用函数和常量速查
- [运算符](基础语法/运算符.md)：算术、比较、布尔、位、复合与指针运算符
- [控制结构](基础语法/控制结构.md)：`if/else`、`switch`、`for`、`while`、`do...while`、`break/continue/return/goto`
- [自定义函数与预处理](基础语法/自定义函数与预处理.md)：函数定义、参数传递、`#define`、`#include`
- [数组与字符串](基础语法/数组与字符串.md)：`array`、字符数组、`String` 类常用方法
- [数学函数](基础语法/数学函数.md)：`abs()`、`min()`/`max()`、`constrain()`、`map()`、`pow()`、`sq()`、`sqrt()`
- [三角函数与随机数](基础语法/三角函数与随机数.md)：`sin()`/`cos()`/`tan()`、`random()`、`randomSeed()`
- [字符判断](基础语法/字符判断.md)：`isAlpha()`、`isDigit()` 等字符类别判断
- [位与字节操作](基础语法/位与字节操作.md)：`bit()`、`bitRead()`、`bitWrite()`、`lowByte()`/`highByte()` 等
- [中断](基础语法/中断.md)：`attachInterrupt()`、`detachInterrupt()`、`interrupts()`/`noInterrupts()`
- [高级输入输出](基础语法/高级输入输出.md)：`tone()`/`noTone()`、`pulseIn()`、`shiftIn()`/`shiftOut()`
- [SPI通信](基础语法/SPI通信.md)：`SPISettings`、`beginTransaction()`、`transfer()`
- [I2C通信Wire](基础语法/I2C通信Wire.md)：`Wire.begin()`、`beginTransmission()`、`requestFrom()`、地址扫描
- [Stream与Print](基础语法/Stream与Print.md)：`print()`/`write()`、`parseInt()`、`readStringUntil()` 等共用接口
- [USB键盘Keyboard](基础语法/USB键盘Keyboard.md)：`Keyboard.begin()`、`print()`、`press()`/`releaseAll()`、修饰键
- [USB鼠标Mouse](基础语法/USB鼠标Mouse.md)：`Mouse.move()`、`click()`、`press()`/`release()`、`isPressed()`
- [WiFi无线网络](基础语法/WiFi无线网络.md)：`WiFi.begin()`、`status()`、`scanNetworks()`、服务器与客户端
- [常量与类型转换](基础语法/常量与类型转换.md)：`HIGH`/`LOW`、引脚模式、整数/浮点常量、进制与后缀、`int()`/`byte()`/`float()` 等转换
- [作用域与限定符](基础语法/作用域与限定符.md)：变量作用域、`const`、`static`、`volatile`、`sizeof`、`PROGMEM` 与 `F()` 宏

### 后续主题

- 常用库与示例项目

## 整理进度

- [x] 建立 Arduino 目录和索引
- [x] 基础语法、数据类型与变量
- [x] 数字输入输出、模拟输入输出
- [x] 时间与延时、串口通信
- [x] 程序结构：控制结构、自定义函数、运算符
- [x] 数组与字符串、数学、三角函数、随机数、字符判断
- [x] 函数：位与字节、中断、高级输入输出
- [x] 函数：通信接口（SPI、Wire、Stream、Print）
- [x] 函数：USB（Keyboard、Mouse）、Wi-Fi
- [x] 变量与常量补充（常量与类型转换、作用域与限定符）
- [x] 补全速查表
- [ ] 补充自己的示例项目和排错记录
