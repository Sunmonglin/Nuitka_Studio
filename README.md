# Nuitka Studio

**Make Python Packaging Easier.**

Nuitka Studio 是一款基于 Python 和 PySide6 开发的 Windows 图形化 Python 程序打包工具，底层使用 [Nuitka](https://github.com/Nuitka/Nuitka) 实现 Python 项目的编译与打包。

本项目将 Nuitka 常用的命令行参数整合到图形化界面中，让用户无需频繁编写复杂的命令，即可完成 Python 项目的打包配置、编译执行和结果管理。

## 项目简介

Nuitka Studio 致力于让 Python 程序打包变得更加直观、简单。

对于不熟悉 Nuitka 命令行参数的用户，可以通过可视化界面选择项目、配置编译选项，并实时查看编译过程。

**当前版本：V1.0.0**

## 功能特性

### 1. 图形化操作界面

- 简洁直观的桌面操作界面。
- 可视化选择 Python 项目入口文件。
- 集中配置常用打包参数。
- 无需手动编写完整的 Nuitka 命令。

### 2. 编译参数配置

- 支持 Onefile 单文件打包模式。
- 支持 Standalone 独立目录打包模式。
- 支持控制台窗口显示与隐藏。
- 支持程序图标设置。
- 支持 LTO 编译优化选项。
- 支持 Qt 相关插件配置。
- 支持额外模块、资源文件等打包配置。

### 3. 项目依赖处理

- 提供 Python 项目依赖分析辅助功能。
- 支持相关模块的打包配置。
- 支持根据项目实际情况调整编译参数。

### 4. 编译过程管理

- 实时显示编译日志。
- 显示编译进度。
- 展示 CPU 使用情况。
- 支持终止编译任务。
- 提供编译错误信息，便于排查问题。

## 软件截图

![用户界面](Nuitka Studio.png)

## 运行环境

| 项目 | 说明 |
|---|---|
| 操作系统 | Windows 10 / Windows 11 |
| 软件版本 | V1.0.0 |
| 开发语言 | Python |
| GUI 框架 | PySide6 |
| 核心打包工具 | Nuitka |

实际编译环境需要根据 Python 项目及所选编译参数进行配置。

## 下载与安装

前往 GitHub 项目的 Releases 页面，下载最新发布的 Windows 安装包。

安装步骤：

1. 下载 Nuitka Studio 安装程序。
2. 运行安装程序。
3. 根据安装向导完成安装。
4. 启动 Nuitka Studio。
5. 选择 Python 项目并配置打包参数。

## 基本使用流程

1. 启动软件。
2. 选择需要打包的 Python 入口文件。
3. 选择 Onefile 或 Standalone 等打包模式。
4. 根据项目需要设置图标、依赖、资源文件及编译选项。
5. 点击开始编译。
6. 通过日志窗口观察编译过程。
7. 编译完成后，在输出目录中查看生成的程序。

## 注意事项

- 本软件是 Nuitka 的图形化辅助工具，并不改变 Nuitka 本身的编译机制。
- 编译前请确保本机 Python 环境及 Nuitka 编译环境正常。
- 不同项目可能需要额外配置第三方依赖、动态库、资源文件或插件。
- 部分编译选项可能影响程序兼容性和最终文件大小。
- 建议在目标 Windows 环境中测试打包结果。

## 技术栈

- Python
- PySide6
- Nuitka

## 后续计划

- 编译环境自动配置。
- 独立 Python 运行环境。
- MinGW64 编译工具链自动管理。
- 编译缓存管理。
- 第三方依赖处理优化。
- 更多编译参数与项目配置支持。

以上为后续开发方向，具体功能以未来版本实际发布内容为准。

## 致谢

感谢以下开源项目及其开发者：

- [Nuitka](https://github.com/Nuitka/Nuitka)
- [PySide6](https://doc.qt.io/qtforpython-6/)

---

**Nuitka Studio — Make Python Packaging Easier.**
