# 概览

Syncraft 由一系列子项目共同组成。

| 子项目 | 类型 | 功能 |
|---|---|---|
| `syncraft-protocol` | Rust Crate | 客户端与服务端交流协议 |
| `syncraft-core` | Rust Crate | 客户端启动器逻辑实现 |
| `syncraft-server` | Rust App | 服务端命令行工具 |
| `console_info` | Rust Crate | 终端 UI |
| `java_detect` | Rust Crate | 查找系统 Java |
| `mc-skin-avatar` | Rust Crate | 处理 Minecraft 皮肤 |
| `mod-type` | Rust Crate | 本地 mod 环境分析 |
| `pixel-controls` | Rust Crate | 客户端组件库 |
| `syncraft-gpui`| Rust App | 客户端启动器 |
| `syncraft_script` | Python Package | 指令脚本的 Python 绑定 |
| `syncraft-docs` | VitePress | 本文档 |

## syncraft-server

服务端主程序，单二进制文件，无外部依赖。既作为常驻 daemon 运行，又是短时连接的 CLI 工具。

生成 manifest、文件下载服务、Yggdrasil 服务、管理 Minecraft 实例、运行指令脚本、管理网关。

## syncraft-core

传统意义上的“Minecraft 启动器”逻辑实现，依据 Syncraft 的性质做了调整。原创架构。

多线程竞速资源下载、原版/Fabric/Forge/NeoForge 安装、文件同步、账号认证、启动参数构造、地址解析。

## syncraft-gpui

前端实现。在设计时尽量减少了使用负担，并力图与其他启动器做出风格区分。

像素终端风格、渲染服务端分发的自定义主页、启动游戏。

## syncraft_script

为 `.py` 指令脚本提供的 Python 包，通过本地 daemon socket 选择服务器并执行控制台命令、等待输出、读取状态/日志。
