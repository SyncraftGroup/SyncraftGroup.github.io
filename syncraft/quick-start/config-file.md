# 配置文件

配置文件名为 `syncraft.toml`，位于你的 Minecraft 实例目录下，daemon 启动时读取。

已经被注册的 Minecraft 实例，其 `syncraft.toml` 将会被 daemon 监控，并在修改时进行热重载。

`syncraft init` 会为你生成默认的配置文件，你需要对其进行一定程度的修改。

下面是一个完整的配置文件示例，我们在后面会对每一块配置分别讲解。

::: details 展开查看完整示例

```toml
forbid = ["mods/old-client-only-mod.jar"]

[info]
name = "MyServer"
id = "myserver"
vanilla_version = "1.21.1"

[info.loader.Fabric]
loader_version = "0.16.10"

[network]
host = "127.0.0.1"
port = 3000
public_url = "https://mc.example.com:25566"
sign_manifest = false

# [network.tls]
# cert = "certs/fullchain.pem"
# key = "certs/privkey.pem"
# trusted_proxies = ["127.0.0.1"]

# 可选：单端口网关
# 同一端口同时承载 HTTP 和 Minecraft，并转发到本地 25565。
# 不配置时保持信息端口和游戏端口独立分发。
# [network.minecraft]
# host = "127.0.0.1"
# port = 25565
# proxy_protocol = false
# record_players = true

[server]
snapshot_retention = 32   # 保留的 manifest 快照数；0 = 不限制
download_concurrency = 4   # 建议客户端并发下载数（1-16）

[process]
command = "java"
args = ["-Xmx4G", "-jar", "server.jar", "nogui"]
autostart = false
auto_restart = true
authlib = true
ready_pattern = "Done ("

# [theme]
# path = "theme"

[[sync]]
source = "mods/"
target = "mods/"
mode = "minimal"

[sync.dir_filters]
mod_filter = true

[yggdrasil]
# 可选覆盖项；留空时使用 [network].public_url + "/yggdrasil"
# base_url = "http://example.com/yggdrasil"
skin_domains = ["example.com", "littleskin.cn"]
identity_falsification = false

# [yggdrasil.email]
# smtp_host = "smtp.example.com"
# smtp_port = 587
# username = "noreply@example.com"
# password = "your_password"
# from_name = "Syncraft"
```
:::

## 游戏版本信息

```toml
[info]
name = "MyServer"  # `name` 是展示名，将会显示在客户端
id = "myserver"    # `id` 是管理用名，建议以小写字母组成，默认生成自 `name`
vanilla_version = "1.21.1"  # 原版 Minecraft 版本

[info.loader.Fabric]        # 表示本服务器使用 Fabric
loader_version = "0.16.10"  # Fabric 版本
```

::: tip 修改 id
`info.id` 不建议随意修改。

`info.id` 用于 daemon 记忆，不能在 daemon 运行时更换；修改将在下一次 daemon 启动时应用。
:::

## 网络配置

### 基础网络配置

必填。

`network.port` 不会自动处理冲突，建议手动修改为合适的端口。

```toml
[network]
host = "127.0.0.1"     # 主机地址
port = 3000            # “信息端口”，仅服务该 Minecraft 实例。多服务器时需要各自使用不同端口
sign_manifest = false  # 使用 manifest 签名，当你使用纯 HTTP 时建议开启
public_url = "https://mc.example.com:25566"  # syncraft-server 服务的公网访问地址
```

::: important 公网地址
syncraft-server 使用 `public_url` 字段定义服务的公网地址。鉴于 syncraft-server 并不知道你的域名等信息，我们请用户自行填写地址。

例如，如果你的机器公网 IP 是 `114.514.1919.810`，且未使用 TLS（见下），则此处可填写：

```toml
public_url = "http://114.514.1919.810:3000"
```

再例如，你使用[内网穿透开服](../examples/using-frp)，且将自有域名 `cute.elaina.moe` 指向了你的隧道，并使用了 TLS，则此处可填写：

```toml
public_url = "https://cute.elaina.moe"
```

`public_url` 字段将用于：邮件验证链接、玩家皮肤 URL、authlib-injector 启动参数。
:::

### 证书与 HTTPS

可选，不填时使用 HTTP，填写后启用 HTTPS。

若你在 syncraft-server 前面已有反向代理（如 nginx）终止 TLS ，则无需填写。

```toml
[network.tls]
cert = "certs/fullchain.pem"
key = "certs/privkey.pem"

trusted_proxies = ["127.0.0.1"]  # 可选，限制 PROXY protocol 头的来源
```

### 单端口网关

可选，细节见：[单端口网关](../features/minecraft-gateway)

填写后将使用信息端口转发游戏端口的流量，使整体只需公开一个端口即可。不填写则关闭该功能。

```toml
[network.minecraft]
host = "127.0.0.1"  # Minecraft 实例的主机地址
port = 25565        # Minecraft 实例的服务器端口，即“游戏端口”
proxy_protocol = false  # 在转发流量中带代理协议头。内网穿透环境下，Velocity / Bungeecord 可以借本功能获得真实 IP
record_players = true   # 记录连接的玩家。内网穿透环境下，开启时由 syncraft-server 记录玩家的真实 IP
```

> ps：`proxy_protocol` 和 `record_players` 功能加入的背后是一段令人悲伤的故事 qaq

## 文件同步配置

详细信息见：[文件同步](../features/file-sync) 与 [同步机制详解](../developer/sync-internals)。

### 文件移除

可选的顶层键：若要使用，确保本行位于整个文件的最顶行。

将会移除客户端匹配的文件。

```toml
forbid = ["mods/old-client-only-mod.jar"]
```

### 文件同步

列表，可填写多项，下面以两项为例。

```toml
[[sync]]
source = "mods/"   # 位于服务器的文件/目录。相对于 Minecraft 实例目录
target = "mods/"   # 客户端的目标文件/目录。相对于 `.minecraft` 目录
mode = "minimal"   # 同步模式，详细说明见“文件同步”章节

# 可选：目录过滤器
# 此项将应用到它上面紧邻的 `[[sync]]`（这里是 `mods/`）
[sync.dir_filters]
mod_filter = true  # 使用模组过滤器
ignore = ["server-only"]  # 忽略项，不同步，覆盖 `mod_filter`
preserve = ["server-only/keep.jar"]  # 保留项，始终同步，覆盖 `ignore`

[[sync]] 
source = "MyServerFiles/ServerResourcePack_v1.2.0.zip"
# 这里在 `target` 消除了文件版本号；`source` 和 `target` 可以异名
target = "resourcepacks/ServerResourcePack.zip"
mode = "strict"

# `source` 是文件时 `dir_filters` 无效
```

模组过滤器在本地分析 jar，不请求网络。启用 `sync[].dir_filters.mod_filter` 后，syncraft-server 会判断 mod 是否需要在客户端安装，并排除仅服务端的 mod。

对于分析置信度不足的情况，`syncraft publish` 时会询问是否同步；用户的选择会写入 `[sync.dir_filters]` 的 `preserve` / `ignore` 中，可手动修改撤回。

模组过滤器仅在 `syncraft publish` [发布更新](../features/file-sync#使用-Git-管理更新)时运行，并且有缓存行为。

细节查看：[文件同步 - 模组过滤器](../features/file-sync#模组过滤器)

### 服务端配置

可选。

```toml
[server]
snapshot_retention = 32    # 保留的 manifest 快照数；0 = 不限制
download_concurrency = 4   # 向客户端建议的并发下载数（1-16）
```

### 同步主题

可选，主题部分细节见：[客户端主题](../features/theme)。

```toml
[theme]
path = "theme"  # 主题目录或主题 zip；相对服务器根目录 
```

## 进程管理

可选，建议开启。细节见：[进程管理](../features/process)。

类似 [MCSM](https://docs.mcsmanager.com/zh_cn/) ，或者代替 screen 使用。

开启时，可以使用[指令脚本](../features/scripts)功能。

```toml
[process]
command = "java"      # `java` 使用安装的环境 Java，或填写 `java` 二进制文件路径。
args = ["-Xmx4G", "-jar", "server.jar", "nogui"]  # 启动参数
autostart = false     # daemon 启动时自动启动本 Minecraft 实例
auto_restart = true   # 进程退出后自动尝试重启
authlib = true        # 使用 authlib-injector，会自动向 `args` 中添加启动参数。
ready_pattern = "Done ("   # 一般 Minecraft 服务端会在启动完成时在日志中输出 “Done (xx.xxs)”
process.scripts = []  # 指令脚本
```

命令行用法与 `.mcfunction` / `.py` 脚本见：[服务端进程](../features/process) 与 [指令脚本](../features/scripts)。

## Yggdrasil 配置

### 基础 Yggdrasil 服务配置

Syncraft 不知道你将用什么地址分发/连接 syncraft-server，所以通常需要通过 `[network].public_url` 告知它信息端口的公网地址，Yggdrasil 地址会由 `public_url + "/yggdrasil"` 自动推导。

```toml
[network]
# 信息端口公网地址（含协议与非默认端口，不含路径）
public_url = "https://your-syncraft.com:25566"

[yggdrasil]
# 可选覆盖项；留空时使用 [network].public_url + "/yggdrasil"
# base_url = "http://your-syncraft.com/yggdrasil"
skin_domains = ["your-syncraft.com", "littleskin.cn"]  # 允许 Minecraft 从 syncraft-server 获取皮肤
identity_falsification = false  # 身份伪造
```

若你的 Yggdrasil 服务并不在信息端口的 `/yggdrasil` 路径下，可填写 `[yggdrasil].base_url` 直接覆盖推导结果。

`skin_domains` 项来自早期 Minecraft 的一个 bug：[MC-78491](https://bugs.mojang.com/browse/MC/issues/MC-78491)。自此以后 Minecraft 仅允许从白名单内的地址下载皮肤。authlib-injector 可以修改这个白名单，需要你在此处添加所需的地址。

`identity_falsification` 设为 true 时，syncraft-server 将使用[身份伪造](../account#身份伪造)。

### 邮件验证服务

可选。syncraft-server 支持使用邮箱验证注册，填写时启用。

```toml
[yggdrasil.email]
smtp_host = "smtp.example.com"
smtp_port = 587
username = "noreply@example.com"
password = "your_password"
from_name = "Syncraft"
```

这些信息来自你的 SMTP 服务商。如果需要学习配置 SMTP 服务，或者想自定义验证邮件的内容/样式，见：[邮件验证与自定义邮件](../examples/using-email)
