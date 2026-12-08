# 账号管理

Syncraft 内置了一个定制的 [Yggdrasil](https://yushijinhun.github.io/authlib-injector/en/yggdrasil-server-technical-specification.html) 服务，用于管理玩家账户。这使得 Syncraft 得以脱离各种登录方式混杂的状况，并将各种权利最大限度地留给腐竹。

## 配置 Yggdrasil

在 `syncraft.toml` 中，进行 Yggdrasil 服务的配置：
```toml
[yggdrasil]
server_name = "syncraft-yggdrasil"          # 可选，meta 接口上显示的服务名
# 可选覆盖项。留空时使用 [network].public_url + "/yggdrasil"。
# base_url = "https://myserver.com/yggdrasil"
skin_domains = ["myserver.com", "littleskin.cn"]  # 信任的皮肤域名列表
identity_falsification = false  # 身份伪造功能
skin_fallback = true  # 自动使用其他源的皮肤

# 可选，当无此项时，账号无需经过邮件验证即可注册
[yggdrasil.email]
smtp_host = "smtp.example.com"
smtp_port = 587
username = "noreply@example.com"
password = "your_smtp_password"
from_name = "Server Register"
```

若想自定义验证邮件的样式或文案，见[自定义邮件模板](../examples/email-template)。

在账号管理方面，Syncraft 不使用正版账号；但当 `skin_fallback` 开启且皮肤库中没有玩家的皮肤时，syncraft-server 会尝试请求角色名对应的正版皮肤。

## 安装 authlib-injector

authlib‑injector 是一个通过 JavaAgent 在运行时修改 Minecraft 的 authlib，从而让游戏使用自定义 Yggdrasil 验证服务器的工具。

syncraft-server 提供了便捷的指令来安装它。在 Minecraft 实例目录执行：

```bash
syncraft authlib inject
```

authlib-injector 需要在 Minecraft 实例的启动命令中以 Java 代理的形式附带。上述命令会尝试修改或创建启动脚本，并为你配置。

如果想撤回以上操作（卸载 authlib-injector），可在 Minecraft 实例目录执行：

```bash
syncraft authlib restore
```

::: info 使用 process 时自动安装
如果使用[服务端进程管理](./process)功能，syncraft-server 会自行安装 authlib-injector。
:::

## 身份伪造

::: warning 不安全的行为
身份伪造功能将**彻底破坏该 Yggdrasil 服务的安全性**，请阅读以下适用条件后慎重考虑。
:::

身份伪造 `identity_falsification` 适用于以下条件满足时：

 - 你的服务器（因都是熟人等原因）不需要账号安全系统；
 - 你希望不使用 Syncraft 的客户端也可以加入服务器；

身份伪造开启后，未认证的玩家加入服务器时，syncraft-server 会随机颁发一个 UUID，并向 Minecraft 实例宣称该用户合法。

该功能兼容 syncraft-server 的账号体系，你仍然可以使用 Syncraft 账号登录并使用上传的皮肤；也兼容 `skin_fallback`，未注册的玩家也可以获得他们角色名对应的正版皮肤。

## 手动管理账户

syncraft-server提供了几个指令来手动管理账户。

列出当前有效的所有账户：

```bash
syncraft account list
```

添加账户，用法为 `syncraft account add` + 邮箱 + 角色名 + 密码：

```bash
syncraft account add email@example.com CharName my_strong_password
```

**手动添加的账户无需通过邮箱验证。**

移除账户，用法为 `syncraft account remove` + 角色名：

```bash
syncraft account remove CharName
```
