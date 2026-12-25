# Notes-muse

我的编程学习笔记仓库，用 Markdown 记录和整理编程与嵌入式开发相关知识，方便长期查阅、复习和持续补充。

笔记以“能快速找到、能看懂、能直接用”为目标：每个主题尽量包含概念说明、语法、参数、返回值、示例代码、注意事项和参考链接。

## 目录结构

```text
Notes-muse/
├── README.md
├── arduino/
│   ├── README.md
│   └── 基础语法/
│       ├── 基础语法.md
│       ├── 数据类型与变量.md
│       ├── 数字输入输出.md
│       ├── 模拟输入输出.md
│       ├── 时间与延时.md
│       ├── 串口通信.md
│       ├── 运算符.md
│       ├── 控制结构.md
│       ├── 自定义函数与预处理.md
│       ├── 数组与字符串.md
│       ├── 数学函数.md
│       ├── 三角函数与随机数.md
│       ├── 字符判断.md
│       ├── 速查表.md
│       └── ……
├── Esp32/
│   └── README.md
├── Esp8266/
│   └── README.md
├── python/
│   └── README.md
└── github/
    ├── README.md
    └── GitHub使用笔记.md
```

> 说明：`arduino/基础语法/` 下的笔记会随着翻译整理进度逐步补齐；`Esp32/`、`Esp8266/`、`python/` 先建索引，后续再往里面加笔记。Git 不保存空目录，所以每个目录至少放一个 `README.md` 索引。

## 当前重点：Arduino

从 Arduino 官方语言参考开始，翻译并整理成中文笔记，先做一小部分确认样式，再决定是否按同样样式继续。

- 官方来源：[Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- 索引页：[arduino/README.md](arduino/README.md)
- 样例笔记：[arduino/基础语法/数字输入输出.md](arduino/基础语法/数字输入输出.md)

## 笔记格式约定

每篇主题笔记尽量按下面的结构写：

````markdown
# 主题名称

> 来源与状态说明

## 完整示例（可直接运行）
开头先给一个能直接复制运行的完整程序，包含接线、代码和运行效果。

## 概述
这个主题解决什么问题，什么时候用。

## 函数名()

### 说明
函数的作用。

### 语法
```cpp
函数名(参数)
```

### 参数
- `参数名`：含义、类型、取值范围。

### 返回值
返回什么，没有返回值时写“无”。

### 示例
```cpp
// 可运行的最小示例，注释用中文
```

### 注意事项
容易踩的坑、边界情况、不同开发板的差异。

## 参考
- 官方文档链接
````

## 命名约定

- 目录名按主题命名，如 `arduino/`、`Esp32/`、`Esp8266/`、`python/`。
- 笔记文件名使用中文主题名，如 `基础语法.md`、`数字输入输出.md`，方便在 Obsidian 和 GitHub 中直接阅读。
- 每个主题目录放一个 `README.md` 作为索引，链接到该目录下的笔记。
- 代码示例标注语言，如 `cpp`、`python`，保证 GitHub 和 Obsidian 都能正确高亮。

## 来源与许可

- 本仓库是个人学习笔记，内容会结合官方文档和实践经验重新整理。
- Arduino 官方文档采用 Creative Commons Attribution-ShareAlike 4.0（CC BY-SA 4.0）许可；翻译整理自 Arduino 官方文档的内容会注明来源链接，并遵循相同的许可要求。
- Arduino 及 Arduino 标志是 Arduino S.r.l. 的商标，本仓库与 Arduino 官方无关。
