# Arduino SPI 通信

> 来源：根据 [Arduino 官方语言参考](https://docs.arduino.cc/language-reference/) 的 SPI 分类翻译整理，并加入中文注释和补充理解。Arduino 官方文档采用 CC BY-SA 4.0 许可。

## 完整示例（可直接运行）

不用外接芯片也能验证 SPI：把 MOSI 与 MISO 短接做回环测试，发出什么就收回什么（补充理解）。

### 接线（以 UNO 为例）

- 引脚 11（COPI/MOSI）用杜邦线接到引脚 12（CIPO/MISO）。
- 引脚 10（CS）悬空即可，代码里把它设为输出并拉高。
- 注意：这只是自测接法，接真实器件时要去掉这根短接线（补充理解）。

### 代码

```cpp
#include <SPI.h>

const byte csPin = 10;

void setup() {
  Serial.begin(115200);
  pinMode(csPin, OUTPUT);
  digitalWrite(csPin, HIGH);  // 未选中器件时 CS 保持高电平
  SPI.begin();
}

void loop() {
  byte sendValue = 0x5A;  // 要发出的测试字节
  SPI.beginTransaction(SPISettings(1000000, MSBFIRST, SPI_MODE0));
  digitalWrite(csPin, LOW);              // 选中器件（回环测试中无实际器件）
  byte received = SPI.transfer(sendValue);  // 发一个字节，同时收回一个字节
  digitalWrite(csPin, HIGH);
  SPI.endTransaction();

  Serial.print("发出: 0x");
  Serial.print(sendValue, HEX);
  Serial.print("  收回: 0x");
  Serial.println(received, HEX);
  delay(1000);
}
```

### 运行效果

串口每秒打印一行 `发出: 0x5A  收回: 0x5A`，说明 SPI 收发通路正常。若收回 `0x00` 或 `0xFF`，先检查 11、12 是否真的短接。

---

## 概述

SPI 库让 Arduino 作为控制器（Controller）与 SPI 器件通信，库随每个 Arduino 平台自带，无需另行安装。使用前在程序顶部包含：

```cpp
#include <SPI.h>
```

SPI 是同步串行总线（补充理解）：控制器产生时钟 SCK，数据经 COPI（旧称 MOSI）发出、经 CIPO（旧称 MISO）收回，每个器件再用一根独立的 CS（片选，低电平有效）来选中。它是全双工的：发一个字节的同时必然收回一个字节，只想读时也要发一个无意义的字节（如 `0x00`）来产生时钟。

### 默认引脚

| 开发板 | 默认 SPI 引脚 |
| --- | --- |
| UNO R3 / UNO R4 / Leonardo / Zero | 10(CS)、11(COPI)、12(CIPO)、13(SCK) |
| Nano 系列 | 11(COPI)、12(CIPO)、13(SCK) |
| MKR 系列 | 8(COPI)、9(SCK)、10(CIPO) |
| Mega 2560 | 50(CIPO)、51(COPI)、52(SCK)、53(CS) |
| Micro | 14(CIPO)、15(SCK)、16(COPI) |

## SPISettings 与事务

### 说明

每个器件的速度、位序、模式可能不同，官方推荐为每个器件建一个 `SPISettings`，通信前用 `beginTransaction()` 应用设置，结束后 `endTransaction()`。事务期间，其他在中断里使用 SPI 的库会被阻止访问，直到事务结束；应尽量缩短事务时间以提高兼容性。

### 语法

```cpp
SPISettings settings(speed, bitOrder, dataMode);
SPI.beginTransaction(settings);
SPI.endTransaction();
```

### 参数

| 参数 | 含义 |
| --- | --- |
| `speed` | 最大时钟频率（Hz），如 `1000000` 表示 1MHz；实际速度取不高于此值的可用档位 |
| `bitOrder` | `MSBFIRST`（高位先行）或 `LSBFIRST`（低位先行） |
| `dataMode` | `SPI_MODE0`～`SPI_MODE3`，由时钟极性 CPOL 与相位 CPHA 组合决定 |

四种模式（补充理解，查器件数据手册确认）：

| 模式 | CPOL | CPHA |
| --- | --- | --- |
| `SPI_MODE0` | 0 | 0 |
| `SPI_MODE1` | 0 | 1 |
| `SPI_MODE2` | 1 | 0 |
| `SPI_MODE3` | 1 | 1 |

### 返回值

无。

## begin() 与 end()

### 说明

`SPI.begin()` 初始化 SPI 总线（把 SCK、COPI、CS 等设为输出等）；`SPI.end()` 停用 SPI 库。一般在 `setup()` 里调用一次 `begin()` 即可。

### 语法

```cpp
SPI.begin();
SPI.end();
```

### 参数与返回值

无参数，无返回值。

## transfer()

### 说明

在事务内传输数据：发出的同时收回等长数据。常见重载有单字节、16 位和缓冲区三种（补充理解）。

### 语法

```cpp
byte received = SPI.transfer(value);       // 传 1 字节，返回收到的字节
uint16_t received16 = SPI.transfer16(value16);  // 传 16 位
SPI.transfer(buffer, size);                // 原地传输：buffer 发出后被收回数据覆盖
```

### 参数

| 参数 | 含义 |
| --- | --- |
| `value` | 要发出的字节 |
| `buffer` | 数据缓冲区指针，传输后内容变为收到的数据 |
| `size` | 缓冲区字节数 |

### 返回值

单字节/16 位版本返回收到的数据；缓冲区版本无返回值，结果在原缓冲区里。

## usingInterrupt()

### 说明

如果某个器件的通信会在中断服务程序里发生，用 `SPI.usingInterrupt(interruptNumber)` 提前声明，这样 `beginTransaction()` 期间能正确屏蔽该中断，避免事务被打断。

### 语法

```cpp
SPI.usingInterrupt(interruptNumber);
```

## 已弃用的旧函数

`setBitOrder()`、`setClockDivider()`、`setDataMode()` 已弃用，新代码应改用 `SPISettings` + `beginTransaction()`。

## 注意事项

- 典型时序：`beginTransaction()` → CS 拉低 → 若干次 `transfer()` → CS 拉高 → `endTransaction()`（补充理解）。
- 多个器件共用 SCK/COPI/CIPO，各自一根 CS；同一时刻只能选中一个（补充理解）。
- 速度、位序、模式必须按器件数据手册设置，模式错了常表现为读到全 0、全 1 或错位数据（补充理解）。
- 只读寄存器时也要发占位字节产生时钟，收回的才是有效数据（补充理解）。
- CS 引脚要自己设为 `OUTPUT` 并在空闲时拉高，库不会替你管理（补充理解）。

## 常见问题

- **读数全是 0x00 / 0xFF**：检查 CS 是否拉低、接线 COPI/CIPO 是否接反、模式是否正确。
- **数据错一位**：多半是 `SPI_MODE` 选错或位序反了。
- **接上第二个器件就乱**：检查两个 CS 是否同时被拉低、空闲 CS 是否拉高。

## 参考

- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [SPI](https://docs.arduino.cc/language-reference/en/functions/communication/SPI)
