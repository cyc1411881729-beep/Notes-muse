# Arduino I2C 通信（Wire 库）

> 来源：根据 [Arduino 官方语言参考](https://docs.arduino.cc/language-reference/) 的 Wire 分类翻译整理，并加入中文注释和补充理解。Arduino 官方文档采用 CC BY-SA 4.0 许可。

## 完整示例（可直接运行）

I2C 地址扫描器：逐个地址试探，把总线上应答的器件地址打印出来。接传感器前先跑它，能确认接线和地址（补充理解）。

### 接线（以 UNO 为例）

- 器件 SDA 接 A4，SCL 接 A5，VCC/GND 按器件要求接（注意 3.3V 器件不要接 5V，补充理解）。
- SDA、SCL 需要上拉电阻；很多传感器模块自带，裸芯片要外加（常用 4.7kΩ 到 VCC，补充理解）。

### 代码

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin();  // 作为控制器加入 I2C 总线
  Serial.println("开始扫描 I2C 地址...");
}

void loop() {
  int found = 0;
  for (byte address = 8; address < 120; address++) {
    Wire.beginTransmission(address);
    byte error = Wire.endTransmission();  // 0 表示该地址有器件应答
    if (error == 0) {
      Serial.print("发现器件，地址 0x");
      Serial.println(address, HEX);
      found++;
    }
  }
  Serial.print("扫描完成，共发现 ");
  Serial.print(found);
  Serial.println(" 个器件");
  delay(5000);
}
```

### 运行效果

每 5 秒扫描一轮。例如接了常见 OLED 屏会打印 `发现器件，地址 0x3C`；什么都不接则打印共发现 0 个。

---

## 概述

Wire 库用于与 I2C 器件通信，所有 Arduino 板都支持。I2C 只用两根线（SDA 数据、SCL 时钟），靠 7 位地址区分器件，常用于传感器、显示屏、时钟芯片等外部组件。使用前包含：

```cpp
#include <Wire.h>
```

Wire 继承自 Stream，所以读写函数与串口风格一致：用 `read()` / `write()`，旧的 `send()` / `receive()` 已被取代。

### 默认引脚

| 开发板 | I2C 引脚 |
| --- | --- |
| UNO R3、Nano 系列 | A4(SDA)、A5(SCL)，数字排针上也有 SDA/SCL |
| UNO R4 系列 | A4(SDA)、A5(SCL)；Qwiic 接口为另一组总线，用 `Wire1` |
| Leonardo、Micro | D2(SDA)、D3(SCL) |
| MKR 系列 | D11(SDA)、D12(SCL) |
| Mega 2560 | D20(SDA)、D21(SCL) |
| Due、Zero、UNO WiFi Rev2 | 20(SDA)、21(SCL) |

部分板有第二组 I2C（如 `Wire1`、`Wire2`），用法与 `Wire` 相同。

## begin()、end() 与 setClock()

### 说明

`Wire.begin()` 以控制器身份加入总线；`Wire.begin(address)` 以该地址的外设（Peripheral）身份加入。`Wire.end()` 退出总线。`Wire.setClock(clock)` 设置时钟频率，标准模式 100kHz、快速模式 400kHz（补充理解：器件不支持时不要强行提速）。

### 语法

```cpp
Wire.begin();
Wire.begin(address);
Wire.end();
Wire.setClock(400000);
```

### 参数与返回值

`address` 为 7 位地址（0～127）；均无返回值。

## 控制器发送：beginTransmission() / write() / endTransmission()

### 说明

向外设写数据分三步：`beginTransmission(address)` 开始，`write()` 把字节排入缓冲区（此时还没真正发出），`endTransmission()` 才把排队的字节发出去。`endTransmission(false)` 表示发送后不发停止条件、保持总线占用（重复起始，常用于先写寄存器地址再读，补充理解）。

### 语法

```cpp
Wire.beginTransmission(address);
Wire.write(value);
Wire.write(string);
Wire.write(data, length);
byte result = Wire.endTransmission();
byte result2 = Wire.endTransmission(stop);
```

### 参数

| 参数 | 含义 |
| --- | --- |
| `address` | 目标器件 7 位地址 |
| `value` | 单个字节 |
| `string` | 字符串（逐字节排队，不含结尾 `\0`，补充理解） |
| `data` / `length` | 字节数组及长度 |
| `stop` | `true`（默认）发停止条件；`false` 保持连接 |

### 返回值

`write()` 返回实际排队的字节数。`endTransmission()` 返回状态码（补充理解）：0 成功；1 数据太长超过缓冲区；2 地址无应答（NACK）；3 数据无应答；4 其他错误。扫描器正是靠状态码 0 判断器件存在。

## 控制器接收：requestFrom() / available() / read()

### 说明

`requestFrom(address, quantity)` 向外设请求若干字节，之后用 `available()` 查已收到字节数、`read()` 逐字节取走。带 `stop` 参数的版本可控制是否发停止条件。

### 语法

```cpp
byte count = Wire.requestFrom(address, quantity);
byte count2 = Wire.requestFrom(address, quantity, stop);
int n = Wire.available();
int value = Wire.read();
```

### 返回值

`requestFrom()` 返回实际收到的字节数（可能少于请求数）；`available()` 返回可读字节数；`read()` 返回一个字节，无数据时返回 -1（补充理解）。

### 示例（先写寄存器地址，再读 2 字节，补充理解）

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin();
}

void loop() {
  Wire.beginTransmission(0x68);  // 示例器件地址，按实际器件修改
  Wire.write(0x00);              // 要读的寄存器地址
  Wire.endTransmission(false);   // 不释放总线，紧接着读

  Wire.requestFrom(0x68, 2);     // 请求 2 字节
  while (Wire.available()) {
    byte data = Wire.read();
    Serial.print("读到: 0x");
    Serial.println(data, HEX);
  }
  delay(1000);
}
```

## 外设回调：onReceive() / onRequest()

### 说明

当 Arduino 本身作外设时：`onReceive(handler)` 注册“收到控制器数据时调用”的函数，参数为收到的字节数；`onRequest(handler)` 注册“控制器来读时调用”的函数，在里面用 `write()` 回数据。回调在中断上下文中执行，应尽量简短（补充理解）。

### 语法

```cpp
Wire.onReceive(receiveHandler);  // void receiveHandler(int count)
Wire.onRequest(requestHandler);  // void requestHandler()
```

## 超时配置

较新版本的 Wire 支持总线超时，防止总线异常时程序锁死，官方建议始终启用：

```cpp
Wire.setWireTimeout(3000, true);  // 超时微秒数、超时后是否复位总线
bool timedOut = Wire.getWireTimeoutFlag();
Wire.clearWireTimeoutFlag();
```

（参数细节因核心版本略有差异，以所用板卡核心的 Wire 实现为准，补充理解。）

## 注意事项

- 地址是 7 位的（0～127）；数据手册若给 8 位地址，要右移一位丢掉最低位。地址 0～7 保留，第一个可用地址是 8。
- SDA、SCL 必须有上拉电阻；部分板（如 Mega 2560 的 20/21 脚）板载上拉。
- Wire 缓冲区只有 32 字节，单次传输超过部分会被丢弃；大块数据要分包（补充理解）。
- `write()` 只是排队，真正发送在 `endTransmission()`；忘记调用它数据就发不出去（补充理解）。
- 3.3V 与 5V 器件混接时注意电平兼容，必要时用电平转换（补充理解）。

## 常见问题

- **扫描不到器件**：查 SDA/SCL 是否接反、上拉是否存在、供电电压、地址是否写成 8 位。
- **读数一直是 0xFF**：多半没应答，先跑扫描器确认地址。
- **程序卡死在 Wire 调用**：总线被拉死或器件异常，启用 `setWireTimeout()` 并检查接线。

## 参考

- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Wire](https://docs.arduino.cc/language-reference/en/functions/communication/wire)
