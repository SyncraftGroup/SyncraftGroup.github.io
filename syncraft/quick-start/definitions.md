# 名词阐释

Syncraft 是一个比较复杂的应用，我们对用到的名词进行阐释。

你可以先看这一节，或者你可以先跳过，但记得看不懂时可回来查找。

我们在大部分名词上都放了指向这一节的超链接。

## 应用部分

  - **Syncraft**：指代整个 Syncraft 项目体系，包括客户端和服务端。
  - **syncraft-server**：特指服务端二进制文件。
    - **daemon/守护进程**：类似 docker 的守护进程，在你的服务器机器上常驻运行。
    - **CLI/命令行**：syncraft-server 提供的终端工具，通常在终端内用 `syncraft` 访问。
    - **Minecraft 实例**：一个实际存在的 Minecraft 服务端，受到 syncraft-server 的管理。
    - **指令脚本**：`.mcfunction` 或 `.py` 脚本，用于在服务器内批量/智能运行指令。
    - **Yggdrasil**：Mojang 官方实现的一种具有特定协议的服务，用于 Minecraft 的账号管理与验证。syncraft-server 内部实现了这种服务。
    - **authlib-injector**：一个已经被广泛使用的工具，通过 Java 代理注入原版的 Minecraft，使它使用第三方的 Yggdrasil 服务。
  - **syncraft-core**：特指客户端逻辑实现。

## 协议/网络部分

  - **信息端口**：daemon 为每个 Minecraft 实例开启的端口，用于获取版本信息、同步文件等。
  - **游戏端口**：由 Minecraft 实例开启的端口，即平常所说的服务器端口。通过这个端口进入游戏。
  - **单端口网关**：syncraft-server 提供的一个可选功能，将游戏端口通过透明转发挂载到信息端口之后，使服务器只需要暴露一个端口。
  - **manifest**：由 syncraft-server 生成的 Json 文件，向 Syncraft 的客户端描述一个 Minecraft 实例的状态。manifest采用增量更新、快照留存。
