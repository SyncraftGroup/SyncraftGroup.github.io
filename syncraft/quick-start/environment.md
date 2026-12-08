# 环境检查

## 系统环境

你的系统需要是类 unix 系统，比如 Linux 或 MacOS。

## 网络环境

除了公网直连，Syncraft 的网络架构也支持使用内网穿透开服。详见示例：[内网穿透开服](../examples/using-frp)。

Syncraft 的 daemon 为每个注册的 Minecraft 实例开启一个信息端口。默认状态下，信息端口和游戏端口并存，互不干扰。信息端口传递文件、manifest 不需要 Minecraft 实例运行。

也可以开启可选的[单端口网关](../features/minecraft-gateway)：让 Syncraft 的信息端口同时处理 HTTP 请求和访问 Minecraft 实例的 TCP 流量，从而允许只暴露、穿透一个端口。该功能默认关闭。

在同一台机器上注册多个 Minecraft 实例，需要每个实例在各自的 `syncraft.toml` 里配置一个不同的信息端口。`syncraft.toml` 是每个 Minecraft 实例各自的配置文件，在[下一节](./installation)将会生成它。
