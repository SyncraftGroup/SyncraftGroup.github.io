# 服务端安装 / 配置 / 使用

## 安装 syncraft-server

安装 syncraft-server，只需要将编译得到的二进制文件 `syncraft` 添加到你的环境变量中。

### 从仓库编译安装
``` bash
git clone https://github.com/SyncraftGroup/syncraft-server
cargo install --path syncraft-server --locked
```

以下，让我们假设 syncraft-server 已经添加到您的系统，并可以用命令 `syncraft` 访问。

## 守护进程

syncraft-server 同时也作为守护进程即 daemon 运行。Syncraft 的大部分功能都依赖 daemon。

### 安装守护进程

::: details Linux：使用 systemd （推荐）

syncraft-server 需要用一个命令将 daemon 注册到 systemd ，以实现常驻运行、开机自启。在任意位置终端运行：

```bash
syncraft daemon install
```
这将写入 `syncraft.service` 到你的 systemd 目录，并后台启动 daemon。

如果你想要从 systemd 中移除 daemon，只需运行：

```bash
syncraft daemon uninstall
```

如果你的环境中没有 systemd，见下方的 **Linux 备选 / MacOS / 容器环境**。
:::

::: details Linux 备选 / MacOS / 容器环境

没有 systemd 时，syncraft-server 支持使用自主实现的 daemon 管理。相比 systemd 方案，本方案**默认无法实现开机自启、自动重启**。

直接指令启动 daemon，systemd 不可用时，将会以本方案启动，无需安装：

```bash
sycnraft daemon start
```
:::

::: details 测试目的前台运行

daemon 还能直接运行在终端中，供测试使用。这不会安装 daemon，终端退出后 daemon 也会退出：

```bash
syncraft daemon foreground
```
:::

::: info Windows 不受支持
在 Windows 环境中，难以实现可靠的后台进程、sock 通信等，故 syncraft-server 不为 Windows 用户提供支持。
:::

### 管理守护进程

在安装 daemon 时应该已经将其启动。查看当前状态：

```bash
syncraft daemon status
```

连接到日志流（ctrl+c 退出）：

```bash
syncraft daemon logs
```

通常情况下，daemon 一经启动就不再需要过多操心。其它有关命令见 CLI 命令 - daemon。

## 配置工作区

切换到你的 Minecraft 实例目录下，运行初始化指令：

```bash
syncraft init
```

这将启动交互式配置流程，syncraft-server 会推断出它能推断的信息，另有一些信息需要你输入，遵循提示即可。

syncraft-server 会在你的 Minecraft 服务器目录下创建 `syncraft.toml` 和 `syncraft/` 目录，前者是属于本 Minecraft 实例的配置文件，后者是 syncraft-server 及其内建 Yggdrasil 服务的数据目录。初始化还会为整个当前目录（即你的 Minecraft 实例目录）创建本地 Git 仓库。

::: info 重置工作区 
在初始化指令后添加 arg `--force` 可以对已经初始化过的 Minecraft 实例目录进行重新初始化。这将丢弃 Syncraft 原先保留的所有信息。
:::

## 服务器的注册与管理

你的服务器只需运行一个 daemon，它可以管理许多个 Minecraft 实例。

在 daemon 运行时，向其注册当前目录下的 Minecraft 实例：

```bash
syncraft server add .
```
::: info 实例 id 与展示名
每个 Minecraft 实例在 daemon 中只有一个管理键：`syncraft.toml` 的 `[info].id`。注册时会直接使用它，不提供额外的 `--name` 覆盖；`[info].name` 只用于界面和日志展示，不能用于 `server run/stop/status/...`。

如果希望换一个管理 id，请先 `syncraft server remove <旧 id>`，再修改服务器目录下 `syncraft.toml` 的 `info.id`，最后重新执行 `syncraft server add .`。
:::

查看实例、移除实例：

```bash
syncraft server list
syncraft server remove <id>
```

其它实例管理命令见[服务端进程管理](../features/process)。

## 安装 authlib-injector

authlib-injector 是一个 Java 代理，可以将原本写死在 Minecraft 中的验证服务替换为第三方的 Yggdrasil 服务。这对于 Syncraft 的账号管理功能是必要的。

syncraft-server 也提供了一个命令，在大多数情况下它可以帮您为 Minecraft 实例安装 authlib-injector。在你的 Minecraft 实例目录下运行：

```bash
syncraft authlib inject
```

命令会自动下载 authlib-injector，并修改启动脚本（若原本有）或生成启动脚本（若原本没有）。

::: info
这个命令会将 authlib-injector 的地址设置为 `http://127.0.0.1:<port>/yggdrasil`。一般情况下，syncraft-server 和你的 Minecraft 实例应该是运行在同一台机器上的。与 Yggdrasil 相关的内容详见身份验证原理与 Yggdrasil。
:::

如果你认为安装出错，以下命令可卸载安装：

```bash
syncraft authlib restore
```

::: tip 手动配置
若想手动配置 authlib-injector， 建议阅读 [Littleskin 的教程](https://manual.littlesk.in/yggdrasil/authlib-injector)和本文档的身份验证原理与 Yggdrasil。
:::
