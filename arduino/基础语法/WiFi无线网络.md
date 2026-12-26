# Arduino WiFi 无线网络

> 来源：根据 [Arduino 官方语言参考](https://docs.arduino.cc/language-reference/) 的 Wi-Fi 分类翻译整理，并加入中文注释和补充理解。Arduino 官方文档采用 CC BY-SA 4.0 许可。

## 完整示例（可直接运行）

连接家里 Wi-Fi，串口打印 IP 地址、信号强度，并扫描周围网络。把代码里的 SSID 和密码换成自己的即可。

### 接线

无需接线，用带 Wi-Fi 的开发板（如 UNO R4 WiFi、Nano 33 IoT、MKR WiFi 1010、Nano ESP32 等）通过 USB 连电脑。不同板子用的库不同，见下文概述，先按板子改 `#include` 那一行。

### 代码

```cpp
// 按板子二选一：UNO R4 WiFi 用 WiFiS3.h；MKR/Nano 33 IoT 用 WiFiNINA.h
#include <WiFiS3.h>

char ssid[] = "yourNetwork";      // Wi-Fi 名称（SSID），改成自己的
char pass[] = "secretPassword";   // Wi-Fi 密码，改成自己的

void setup() {
  Serial.begin(115200);
  while (!Serial) { ; }  // 等串口就绪（部分板子需要）

  Serial.print("正在连接 Wi-Fi: ");
  Serial.println(ssid);
  int status = WL_IDLE_STATUS;
  while (status != WL_CONNECTED) {          // 没连上就重试
    status = WiFi.begin(ssid, pass);        // 发起连接
    delay(2000);
    Serial.print(".");
  }
  Serial.println();
  Serial.println("连接成功！");
  Serial.print("IP 地址: ");
  Serial.println(WiFi.localIP());           // 本机 IP
  Serial.print("信号强度 RSSI: ");
  Serial.print(WiFi.RSSI());                // 单位 dBm，越接近 0 越强
  Serial.println(" dBm");

  int n = WiFi.scanNetworks();              // 扫描周围网络
  Serial.print("扫描到网络数: ");
  Serial.println(n);
  for (int i = 0; i < n; i++) {
    Serial.print(i);
    Serial.print(") ");
    Serial.print(WiFi.SSID(i));
    Serial.print("  RSSI=");
    Serial.println(WiFi.RSSI(i));
  }
}

void loop() {
  if (WiFi.status() != WL_CONNECTED) {      // 掉线自动重连
    Serial.println("Wi-Fi 已断开，尝试重连……");
    WiFi.begin(ssid, pass);
    delay(5000);
  }
  delay(1000);
}
```

### 运行效果

串口监视器（115200）先打印连接进度，连上后打印 IP 地址（如 `192.168.1.50`）和信号强度，然后列出周围 Wi-Fi 名称与信号。注意：不要把写了真实密码的代码提交到公开仓库（补充理解）。

---

## 概述

Wi-Fi API 源自 Ethernet 库，语言参考里给出的是各 Wi-Fi 板子通用的公共 API；具体板子可能还有额外功能，要看对应库的文档。示例里写的 `#include <WiFi.h>` 需要换成板子实际用的库：

| 板子 | 库 |
| --- | --- |
| GIGA R1 WiFi | `WiFi`（随核心内置） |
| UNO R4 WiFi | `WiFiS3`（随核心内置） |
| Portenta C33 | `WiFiC3`（随核心内置） |
| MKR 系列、Nano 33 IoT、Nano RP2040 Connect | `WiFiNINA`（库管理器另行安装） |
| Nano ESP32 | `WiFi`（Espressif 核心内置） |

ESP32/ESP8266 开发板也用 `WiFi.h`，函数大体相通但细节不同，详见仓库的 Esp32/Esp8266 目录（补充理解）。

## 连接与断开：WiFi.begin() / WiFi.disconnect() / WiFi.status()

### 说明

`WiFi.begin()` 初始化网络设置并发起连接；`WiFi.disconnect()` 断开当前网络；`WiFi.status()` 返回当前连接状态。

### 语法

```cpp
WiFi.begin(ssid);              // 连接开放网络（无密码）
WiFi.begin(ssid, pass);        // 连接 WPA 加密网络
WiFi.begin(ssid, keyIndex, key);  // 连接 WEP 加密网络（老式加密）
WiFi.disconnect();
int s = WiFi.status();
```

### 参数

| 参数 | 含义 |
| --- | --- |
| `ssid` | 要连接的 Wi-Fi 名称 |
| `pass` | WPA 网络密码（字符串） |
| `keyIndex` | WEP 密钥编号（最多 4 个密钥，选第几个） |
| `key` | WEP 密钥（十六进制字符串） |

### 返回值

`WiFi.begin()` 与 `WiFi.status()` 返回状态码，常用：

| 状态码 | 含义 |
| --- | --- |
| `WL_CONNECTED` | 已连接 |
| `WL_IDLE_STATUS` | 空闲/正在连接的临时状态 |
| `WL_NO_SSID_AVAIL` | 找不到该 SSID |
| `WL_CONNECT_FAILED` | 连接失败（密码错误等） |
| `WL_CONNECTION_LOST` | 连接丢失 |
| `WL_DISCONNECTED` | 已断开 |
| `WL_NO_SHIELD` | 没检测到 Wi-Fi 硬件 |
| `WL_SCAN_COMPLETED` | 扫描完成 |

## 静态 IP 与 DNS：WiFi.config() / WiFi.setDNS()

### 说明

`WiFi.begin()` 默认用 DHCP 自动获取地址；`WiFi.config()` 可手动设置静态 IP、DNS、网关和子网掩码。在 `begin()` 之前调用 `config()`，连接时就用静态地址；之后调用则会改掉已分配的地址。`WiFi.setDNS()` 单独设置 DNS 服务器。

### 语法

```cpp
WiFi.config(ip);
WiFi.config(ip, dns);
WiFi.config(ip, dns, gateway);
WiFi.config(ip, dns, gateway, subnet);
WiFi.setDNS(dns_server1);
WiFi.setDNS(dns_server1, dns_server2);
```

### 参数

| 参数 | 含义 |
| --- | --- |
| `ip` | 本机 IP 地址（`IPAddress` 或 4 字节数组） |
| `dns` / `dns_server1/2` | DNS 服务器地址 |
| `gateway` | 网关地址，可选，默认是本机 IP 末位改为 1 |
| `subnet` | 子网掩码，可选，默认 255.255.255.0 |

### 示例（补充理解）

```cpp
IPAddress ip(192, 168, 1, 177);   // 静态 IP，先确认没被其他设备占用
WiFi.config(ip);
WiFi.begin(ssid, pass);
```

## 查询连接信息

### 说明

连接后可查询当前网络的名称、路由器 MAC、信号强度、加密方式和本机地址；扫描后可用带序号的重载查询每个网络。

### 语法与返回值

```cpp
WiFi.SSID();            // 当前网络名称（字符串）；WiFi.SSID(i) 为扫描结果第 i 个
WiFi.BSSID(bssid);      // 路由器 MAC 地址，填入 6 字节数组
long r = WiFi.RSSI();   // 信号强度，单位 dBm；WiFi.RSSI(i) 同理
byte e = WiFi.encryptionType();  // 加密类型编码
WiFi.localIP();         // 本机 IP 地址
WiFi.subnetMask();      // 子网掩码
WiFi.gatewayIP();       // 网关地址
```

加密类型编码：TKIP(WPA)=2、CCMP(WPA)=4、WEP=5、NONE=7、AUTO=8。

## 扫描网络：WiFi.scanNetworks()

### 说明

扫描可用 Wi-Fi 网络，返回发现的数量；之后用 `WiFi.SSID(i)`、`WiFi.RSSI(i)`、`WiFi.encryptionType(i)` 逐个查看。

### 语法与返回值

```cpp
byte n = WiFi.scanNetworks();  // 返回扫描到的网络数量
```

扫描需要几秒钟，期间程序会等待（补充理解）。

## 服务器与客户端：WiFiServer / WiFiClient

### 说明

`WiFiServer` 在指定端口监听连接（做网页服务器等）；`WiFiClient` 主动连接远程服务器、收发数据。两者的 `print()`/`println()`/`write()` 与串口用法一致，客户端读取接口与 Stream 一致（见《Stream与Print》一篇）。

### 语法

```cpp
WiFiServer server(80);        // 创建监听 80 端口的服务器
server.begin();               // 开始监听
WiFiClient client = server.available();  // 取一个已连接的客户端（没有则为空）

WiFiClient client2;
client2.connect("example.com", 80);  // 连接远程服务器
client2.connected();          // 是否仍连接
client2.available();          // 可读字节数
client2.read();               // 读一个字节
client2.print("GET / HTTP/1.1\r\n\r\n");  // 发送数据
client2.stop();               // 断开连接
```

### 示例（补充理解，最小网页服务器）

```cpp
WiFiServer server(80);
// setup() 里连接 Wi-Fi 成功后调用 server.begin();
void loop() {
  WiFiClient client = server.available();
  if (client) {
    while (client.connected()) {
      if (client.available()) {
        char c = client.read();
        if (c == '\n') {  // 收到空行，请求结束，返回网页
          client.println("HTTP/1.1 200 OK");
          client.println("Content-Type: text/html");
          client.println();
          client.println("<h1>Hello from Arduino!</h1>");
          break;
        }
      }
    }
    client.stop();
  }
}
```

连上 Wi-Fi 后在浏览器打开串口打印的 IP 地址即可看到页面。

## 注意事项

- 库和板子必须对应：UNO R4 WiFi 用 `WiFiS3.h`、MKR/Nano 33 IoT 用 `WiFiNINA.h`，写错头文件会编译失败（补充理解）。
- `WiFi.begin()` 不是立刻连上，要循环检查状态直到 `WL_CONNECTED`，并给失败留重试/超时，不要死等（补充理解）。
- 只支持 2.4GHz Wi-Fi 的板子连不上 5GHz 频段，路由器双频合一时可能需要单独开 2.4GHz SSID（补充理解）。
- 静态 IP 要避开路由器 DHCP 分配范围，避免地址冲突（补充理解）。
- 密码写在代码里只适合自用；公开分享代码前务必删掉真实 SSID 和密码（补充理解）。
- `WiFi.RSSI()` 是负数，-40 dBm 比 -80 dBm 信号强（补充理解）。

## 常见问题

- **一直连不上**：核对 SSID/密码、频段（2.4GHz）、信号距离；打印 `WiFi.status()` 看是 `WL_NO_SSID_AVAIL` 还是 `WL_CONNECT_FAILED`。
- **编译报错**：头文件与板子不匹配，或 WiFiNINA 库还没从库管理器安装。
- **连上但浏览器打不开网页**：确认电脑与板子在同一局域网、IP 没写错、服务器已 `begin()`。
- **隔一段时间掉线**：在 `loop()` 里检测 `WiFi.status()` 并自动重连，如完整示例所示。

## 参考

- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Wi-Fi Overview](https://docs.arduino.cc/language-reference/en/functions/wifi/overview)
- [WiFi Network（WiFi 类）](https://docs.arduino.cc/language-reference/en/functions/wifi/wificlass)
- [WiFiServer](https://docs.arduino.cc/language-reference/en/functions/wifi/server)
- [IPAddress](https://docs.arduino.cc/language-reference/en/functions/wifi/ipaddress)
