# Arduino USB 键盘 Keyboard

> 来源：根据 [Arduino 官方语言参考](https://docs.arduino.cc/language-reference/) 的 USB / Keyboard 分类翻译整理，并加入中文注释和补充理解。Arduino 官方文档采用 CC BY-SA 4.0 许可。

## 完整示例（可直接运行）

按一下按钮，开发板就像一把真键盘一样，向电脑输入一行文字。只在按钮按下时发送，避免程序一上电就乱打字。

### 接线

- 按钮一端接数字引脚 2，另一端接 GND（使用内部上拉，不需要外接电阻）。
- 开发板用 USB 线连电脑，先打开记事本等文本编辑器并把光标放进去，再按按钮。
- 需要支持原生 USB HID 的板子，如 Leonardo、Micro、Due、Zero、UNO R4 Minima/WiFi、GIGA R1 WiFi、Nano ESP32、MKR 系列；普通 Uno R3/Nano 的主芯片没有原生 USB，不能用这个库（补充理解）。

### 代码

```cpp
#include <Keyboard.h>

const int buttonPin = 2;   // 按钮接在 2 号引脚
int lastState = HIGH;      // 上一次按钮状态（上拉，未按为 HIGH）

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  Serial.begin(115200);
  Keyboard.begin();        // 开始模拟键盘
  Serial.println("就绪：按按钮发送一行文字");
}

void loop() {
  int state = digitalRead(buttonPin);
  if (lastState == HIGH && state == LOW) {  // 只在“刚按下”的瞬间触发
    delay(20);                              // 简单消抖
    Keyboard.println("Hello from Arduino!");  // 输入文字并回车
    Serial.println("已发送");
  }
  lastState = state;
}
```

### 运行效果

每按一次按钮，电脑当前光标处输入 `Hello from Arduino!` 并换行；串口监视器（115200）同步打印“已发送”，方便确认触发。

---

## 概述

键盘函数让基于 32u4 或 SAMD 芯片的开发板通过原生 USB 口向连接的电脑发送按键，板子在电脑看来就是一把普通键盘。库支持修饰键（Ctrl、Shift、Alt、GUI 等），修饰键与其他键同时按下时会改变该键的行为。

注意：不是所有 ASCII 字符都能用 Keyboard 库发送，特别是不可打印字符。

使用前要包含头文件：

```cpp
#include <Keyboard.h>
```

## 开始与停止：begin() / end()

### 说明

`begin()` 开始模拟键盘；`end()` 停止模拟。部分板子的 `begin()` 可传入键盘布局参数（如德语布局），默认是美式布局（补充理解）。

### 语法

```cpp
Keyboard.begin();
Keyboard.end();
```

### 参数与返回值

无参数（布局参数可选），无返回值。

## 输入文字：print() / println() / write()

### 说明

`print()` 逐字输入字符串；`println()` 输入后多敲一个回车；`write()` 按下并松开单个按键。

### 语法

```cpp
Keyboard.print("text");     // 输入一串文字
Keyboard.println("text");   // 输入文字并回车
Keyboard.write('a');        // 单击一个键
Keyboard.write(KEY_RETURN); // 单击回车键
```

### 参数

| 参数 | 含义 |
| --- | --- |
| 字符串 | 要输入的文字，如 `"Hello"` |
| 单个字符/键码 | `write()` 的参数，如 `'a'`、`KEY_TAB` |

### 返回值

`print()`/`println()`/`write()` 返回实际发送的字节数（补充理解，多数情况可忽略）。

## 按住与松开：press() / release() / releaseAll()

### 说明

`press()` 按下某个键并保持不放，直到 `release()` 松开该键，或 `releaseAll()` 松开全部按键。组合键（如 Ctrl+C）就靠这组函数实现。

### 语法

```cpp
Keyboard.press(KEY_LEFT_CTRL);  // 按住 Ctrl
Keyboard.press('c');            // 再按 C，组成 Ctrl+C
delay(100);
Keyboard.releaseAll();          // 全部松开
```

### 参数与返回值

参数是单个字符或键码常量；无返回值。

## 常用键码常量

| 常量 | 按键 |
| --- | --- |
| `KEY_LEFT_CTRL` / `KEY_RIGHT_CTRL` | 左/右 Ctrl |
| `KEY_LEFT_SHIFT` / `KEY_RIGHT_SHIFT` | 左/右 Shift |
| `KEY_LEFT_ALT` / `KEY_RIGHT_ALT` | 左/右 Alt |
| `KEY_LEFT_GUI` / `KEY_RIGHT_GUI` | 左/右 GUI（Windows 键 / Command 键） |
| `KEY_RETURN` | 回车 |
| `KEY_ESC` | Esc |
| `KEY_TAB` | Tab |
| `KEY_BACKSPACE` | 退格 |
| `KEY_DELETE` / `KEY_INSERT` | Delete / Insert |
| `KEY_HOME` / `KEY_END` | Home / End |
| `KEY_PAGE_UP` / `KEY_PAGE_DOWN` | PageUp / PageDown |
| `KEY_UP_ARROW` / `KEY_DOWN_ARROW` | 上/下方向键 |
| `KEY_LEFT_ARROW` / `KEY_RIGHT_ARROW` | 左/右方向键 |
| `KEY_F1` ～ `KEY_F12` | F1～F12 |
| `KEY_CAPS_LOCK` | Caps Lock |

## 注意事项

- **失控警告**：如果程序不停地调用 `Keyboard.print()`，会一直向电脑发按键，导致很难再给板子下载程序。官方建议加一个物理开关或只响应可控的输入来启停这个功能，确认准备好再调用发送函数。
- 调试时可以先用 `Serial.print()` 验证要发送的内容，确认无误再换成键盘发送。
- `press()` 后忘记 `release()`/`releaseAll()`，电脑会一直认为键被按住（补充理解）；组合键发完立刻 `releaseAll()` 是稳妥习惯。
- 输入法处于中文状态时，发送的字母可能被输入法拦截组字，先切到英文输入法再测试（补充理解）。
- 键盘布局不同，符号键位置可能对不上；中文字符不能直接用 `print()` 输入（补充理解）。
- 只在自己的电脑上使用模拟键盘功能，不要用它去操作他人的设备（补充理解）。

## 常见问题

- **编译报错找不到 Keyboard.h 或函数未定义**：板子不支持原生 USB HID，换 Leonardo、Micro、UNO R4 等支持的板子，并在 IDE 里选对板型。
- **一上电电脑就被乱打字、程序下不进去**：发送逻辑没有触发条件；先拔掉板子，改成按钮/开关触发后再上传，或按住复位键上传空程序（补充理解）。
- **按了按钮没反应**：确认光标在可输入的窗口里、输入法为英文、按钮接线和上拉设置正确。
- **组合键不生效**：检查是否先 `press()` 修饰键再 `press()` 字母键，最后 `releaseAll()`。

## 参考

- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Keyboard](https://docs.arduino.cc/language-reference/en/functions/usb/Keyboard)
