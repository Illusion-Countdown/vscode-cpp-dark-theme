# C++ Personal Dark Theme

个人定制的 VS Code 深色配色主题，主要针对 **C++** 和 **Python** 编写体验优化。

## 核心配色

| 元素 | 色值 | 说明 |
| --- | --- | --- |
| 注释 | `#6E6E6E`（斜体） | 柔和深灰 |
| `#pragma` / 条件编译指令 | `#A8A8A8` | 亮灰 |
| `<<` `>>` / 重载运算符 / `cout` | `#FFFFFF` | 纯白 |
| `::` / 命名空间前缀 / 数字 | `#C8F5E0` | 浅葱色 |
| `public` / `private` / `protected` | `#5A5A5A` | 深灰弱化 |
| `template` | `#5A3A8A` | 深紫 |
| 内置类型 (`int`/`char`/`double` 等) | `#4090e1` | 蓝色 |
| `class` 关键字 | `#9FD0E8` | 浅天蓝 |
| 普通变量 | `#B8D4EC` | 柔浅蓝 |
| 函数参数 | `#909090` | 灰 |
| 大括号 `{}` | `#C0C0C0` | 银灰 |
| 字符串 | `#f7bee0` | 浅粉 |
| 类型名 (`string`/`pair`/`map` 等) | `#E0E0E0` | 柔白 |
| 内联提示 (`editorInlayHint.*`) | `#5A5A5A`（透明背景） | 弱化不干扰阅读 |

## 安装使用

### 方式 1：本地直接放入扩展目录
将本仓库整个文件夹复制到：
- Windows: `%USERPROFILE%\.vscode\extensions\cpp-personal-dark-theme-1.0.0`
- macOS / Linux: `~/.vscode/extensions/cpp-personal-dark-theme-1.0.0`

重启 VS Code，按 `Ctrl+K` `Ctrl+T` 选择 **`C++ Personal Dark`**。

### 方式 2：打包为 `.vsix` 安装
```bash
npm install -g @vscode/vsce
vsce package
code --install-extension cpp-personal-dark-theme-1.0.0.vsix
```
