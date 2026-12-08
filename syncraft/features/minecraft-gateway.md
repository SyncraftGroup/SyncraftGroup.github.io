# 单端口网关

Syncraft 默认不关联**信息端口**和**游戏端口**。一般情况下有两种选择：

 - 告知服务器成员两个地址及其差别，使他们自行输入；
 - 利用文件同步功能同步 `servers.dat` ，使客户端服务器列表中出现指定地址服务器；

开启本功能后，syncraft-server 的信息端口可以同时接收并处理：

 - 访问 syncraft-server 的 HTTP 请求 -> 内部处理后回复；
 - 连接 Minecraft 实例的 TCP 流量 -> 记录玩家 IP 信息后做透明转发；

本功能是使用内网穿透（frp）开服的极大利好。关于内网穿透开服的 frp 侧配置、域名配置等见：[内网穿透开服实践](../examples/using-frp)。

## 配置

```toml
[network]
host = "0.0.0.0"
port = 25566
# 只接受来自 frpc / 隧道的 PROXY protocol 头
# （当你使用内网穿透时）
trusted_proxies = ["127.0.0.1"]

[network.minecraft]
# 真正的 Minecraft 服务端地址；建议只监听回环
host = "127.0.0.1"
port = 25565
# 如果 Minecraft 实例支持 PROXY protocol（Paper/Purpur/Velocity），
# 开启后 Minecraft 实例能获得真实 IP
proxy_protocol = false
# 记录玩家声明的登录名和 IP
record_players = true
```
### 开启前

:::mermaid
flowchart TB
  direction TB
  BP["玩家（客户端）"]
  BL["启动器 / HTTP"]
  BG["Minecraft 客户端"]
  BS["syncraft-server"]
  BM["Minecraft 实例"]
  BP -->|"HTTP / TLS"| BL --> BS
  BP -->|"TCP"| BG --> BM
:::

### 开启后
:::mermaid
flowchart TB
  direction TB
  AP["玩家（客户端）"]
  AG["syncraft 网关"]
  AS["syncraft-server"]
  AM["Minecraft 实例"]
  AP -->|"HTTP / TLS & TCP"| AG
  AG -->|"HTTP / TLS"| AS
  AG -->|"MC-TCP"| AM
:::

## 玩家名 + IP 记录

syncraft 将在网关层记录：

- 客户端声明的玩家名；
- 来源 IP 和端口；
- 连接时间、协议版本；

记录写入：

```text
<Minecraft 实例>/syncraft/data/player_sessions.jsonl
```

## 限制

  - 不支持 Bedrock、Query、语音模组等 UDP 服务；
  - 隧道带宽与 syncraft 的文件下载共享；
  - `network.*`、`network.minecraft.*`、TLS 变更需要重启 daemon；
  - 信息端口和 Minecraft 实例仍然一一对应；
