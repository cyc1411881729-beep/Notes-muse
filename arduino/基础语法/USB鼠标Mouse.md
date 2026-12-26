# Arduino USB 鼠标 Mouse

> 来源：根据 [Arduino 官方语言参考](https://docs.arduino.cc/language-reference/) 的 USB / Mouse 分类翻译整理，并加入中文注释和补充理解。Arduino 官方文档采用 CC BY-SA 4.0 许可。

## 完整示例（可直接运行）

用摇杆移动电脑光标、按钮当左键，并用一个开关控制功能启停，避免一上电就接管鼠标。

### 接线

- 摇杆 X 轴接 A0，Y 轴接 A1，摇杆电源接 5V、GND 接 GND。
- 左键按钮接数字引脚 2 与 GND；启停开关接数字引脚 3 与 GND（都用内部上拉）。
- 需要支持原生 USB HID 的板子，如 Leonardo、Micro、Due、Zero、UNO R4 Minima/WiFi、GIGA R1 WiFi、Nano ESP32、MKR 系列；普通 Uno R3/Nano 不能用这个库（补充理解）。
- 开关断开（引脚 3 为 HIGH）时不控制鼠标；开关闭合（引脚 3 为 LOW）时才移动光标。

### 代码

```cpp
#include <Mouse.h>

const int clickPin = 2;    // 左键按钮
const int enablePin = 3;   // 启停开关，闭合（LOW）才控制鼠标
bool lastClick = false;

void setup() {
  pinMode(clickPin, INPUT_PULLUP);
  pinMode(enablePin, INPUT_PULLUP);
  Serial.begin(115200);
  Mouse.begin();           // 开始模拟鼠标
  Serial.println("就绪：闭合开关后可用摇杆移动光标");
}

void loop() {
  if (digitalRead(enablePin) == HIGH) {  // 开关未闭合，不接管鼠标
    if (Mouse.isPressed(MOUSE_LEFT)) Mouse.release(MOUSE_LEFT);
    return;
  }

  int x = analogRead(A0);  // 摇杆 X：0～1023，居中约 512
  int y = analogRead(A1);  // 摇杆 Y
  int dx = map(x, 0, 1023, -10, 10);  // 映射成每次移动的步长
  int dy = map(y, 0, 1023, -10, 10);
  if (abs(dx) < 2) dx = 0;  // 死区：居中附近不漂移
  if (abs(dy) < 2) dy = 0;
  if (dx != 0 || dy != 0) {
    Mouse.move(dx, dy, 0);  // 相对移动，第三个参数是滚轮
  }

  bool click = (digitalRead(clickPin) == LOW);
  if (click && !lastClick) Mouse.press(MOUSE_LEFT);    // 按下左键
  if (!click && lastClick) Mouse.release(MOUSE_LEFT);  // 松开左键
  lastClick = click;

  delay(10);  // 控制移动速度
}
```

### 运行效果

闭合开关后，推摇杆光标随之移动，推得越偏移动越快；按住按钮相当于按住鼠标左键，可拖动窗口。断开开关立刻停止控制，串口监视器（115200）打印就绪提示。

---

## 概述

鼠标函数让基于 32u4 或 SAMD 芯片的开发板通过原生 USB 口控制连接电脑的光标。光标位置更新始终是**相对**的：每次移动都是相对于上一次位置的偏移，而不是跳到某个绝对坐标。

使用前要包含头文件：

```cpp
#include <Mouse.h>
```

## 开始与停止：begin() / end()

### 说明

`begin()` 开始模拟鼠标；`end()` 停止模拟。

### 语法

```cpp
Mouse.begin();
Mouse.end();
```

### 参数与返回值

无参数，无返回值。

## 移动光标：move()

### 说明

把光标相对移动一段距离，并可同时滚动滚轮。

### 语法

```cpp
Mouse.move(x, y, wheel);
```

### 参数

| 参数 | 含义 |
| --- | --- |
| `x` | 水平移动量，正数向右、负数向左 |
| `y` | 垂直移动量，正数向下、负数向上（补充理解） |
| `wheel` | 滚轮滚动量，正负决定方向 |

三个参数都是有符号字节，范围 -128～127；需要移动更远就多次调用（补充理解）。

### 返回值

无。

### 示例（补充理解）

```cpp
Mouse.move(50, 0, 0);    // 光标右移 50
Mouse.move(0, -30, 0);   // 光标上移 30
Mouse.move(0, 0, 3);     // 滚轮滚动
```

## 按键：click() / press() / release() / isPressed()

### 说明

`click()` 完成一次按下加松开；`press()` 按下并保持（拖动时用）；`release()` 松开；`isPressed()` 查询某键当前是否处于按下状态。

### 语法

```cpp
Mouse.click();                 // 单击左键（默认）
Mouse.click(MOUSE_RIGHT);      // 单击右键
Mouse.press(MOUSE_LEFT);       // 按住左键
Mouse.release(MOUSE_LEFT);     // 松开左键
bool down = Mouse.isPressed(MOUSE_LEFT);  // 是否按着
```

### 参数

| 常量 | 按键 |
| --- | --- |
| `MOUSE_LEFT` | 左键（默认值） |
| `MOUSE_RIGHT` | 右键 |
| `MOUSE_MIDDLE` | 中键（滚轮键） |

可用按位或组合多个键，如 `MOUSE_LEFT | MOUSE_RIGHT`（补充理解）。

### 返回值

`isPressed()` 返回 `bool`；其余无返回值。

## 注意事项

- **失控警告**：如果程序不停地调用 `Mouse.move()`，光标会被一直接管，很难再给板子下载程序。官方建议加一个物理开关或只响应可控的输入来启停，确认准备好再调用移动函数。
- 调试时可以先用 `Serial.print()` 验证要发送的移动量，确认无误再真正移动光标。
- `move()` 是相对移动，没有“移动到屏幕某坐标”的绝对定位；要定位只能从已知位置累加偏移（补充理解）。
- 摇杆/电位器读数有抖动，居中附近要加死区，否则光标会自己漂移（补充理解）。
- `press()` 后忘记 `release()`，电脑会一直认为键被按住，可能拖动文件或窗口（补充理解）；启停开关断开时也要主动松开。
- 只在自己的电脑上使用模拟鼠标功能（补充理解）。

## 常见问题

- **编译报错找不到 Mouse.h**：板子不支持原生 USB HID，换支持的板子并选对板型。
- **光标乱飞、程序下不进去**：移动逻辑没有启停控制；先断开开关或拔掉板子，改好代码再上传（补充理解）。
- **光标方向反了**：把 `dx` 或 `dy` 取负，或交换摇杆接线（补充理解）。
- **光标自己慢慢漂**：摇杆居中值偏离 512，加大死区或先校准居中值（补充理解）。

## 参考

- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Mouse](https://docs.arduino.cc/language-reference/en/functions/usb/Mouse)
