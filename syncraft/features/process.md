# 进程管理

通常腐竹会使用 screen、tmux 等终端复用器或 systemd 系统服务来后台运行和管理 Minecraft 实例。syncraft-server 可以接管这件事。

以下功能列表仅表示原生支持性。比如定时关闭服务器，也可以通过安装插件、模组等实现，不在以下列表统计范围之内。

| 功能 | screen/tmux | systemd | syncraft |
|---|---|---|---|
| 后台运行 | ✅（detach） | ✅（系统服务） | ✅（daemon 维护） |
| 查看日志 | ✅（attach） | ✅（journalctl） | ✅（server console） |
| 交互式控制台 | ✅（attach） | ❌（系统服务无终端） | ✅（server console） |
| 远程指令 | ❌ | ✅（rcon） | ✅（server exec） |
| 命令补全（若提供） | ✅ | ❌ | ❌ |
| 有色输出 | ✅ | ❌（pipe） | ❌（pipe） |
| 自启/重启/定时关闭 | ❌（基本不考虑） | ✅（.service 文件） | ✅（syncraft.toml） |
| 一键启动 | ❌（基本不考虑） | ✅（.service 文件） | ✅（syncraft.toml） |
| 指令脚本 | ❌ | ❌ | ✅（feature 之一） |

## 配置

```toml
[process]
# 不写时自动寻找 run.sh / start.sh
command = "java"
args = ["-Xmx4G", "-jar", "server.jar", "nogui"]
working_dir = "."

# daemon 启动时自动拉起
autostart = false
# 异常退出后自动重启
auto_restart = true
restart_delay_secs = 5
stop_timeout_secs = 30

# 自动注入 authlib-injector
authlib = true
# 就绪检测，用于 on_start 脚本
ready_pattern = "Done ("

# 可选环境变量
# [process.env]
# JAVA_HOME = "/usr/lib/jvm/java-21-openjdk"
```

`command` 也可以是启动脚本：

```toml
[process]
command = "./run.sh"
args = []
```

`authlib` 为 true 时，syncraft-server 会自行确保 authlib-injector 安装，不需要你手动在 `args` 中填写参数。authlib-injector 要求 `server.properties` 中 `online-mode=true`，syncraft-server 不会自动修改，但会输出警告。

## 命令

```bash
syncraft server add <path>          # 注册 Minecraft 实例
syncraft server remove <id>         # 移除 Minecraft 实例
syncraft server list                # 列出注册的 Minecraft 实例
syncraft server run <id>            # 在任意目录启动指定实例，启动后返回
syncraft server run <id> --fg       # 启动并附着 stdin/stdout
syncraft server run <id> --raw      # 相当于终端前台运行启动命令
syncraft server run <id> --no-authlib
syncraft server stop <id> [--force]
syncraft server restart <id>
syncraft server status <id>
syncraft server console <id>        # 打开已运行实例的交互式控制台
syncraft server exec <id> "say hi"  # 直接在对应实例运行指令
syncraft server exec <id> --wait-for "Saved the game" "save-all"
syncraft server logs <id> --lines 100
syncraft server logs <id> --follow
syncraft server script <id> backup.mcfunction
syncraft server goto <id>           # 快速 cd 到实例目录
syncraft server goto --print <id>   # 只打印路径，适合 cd "$(...)"
```

若命令中不写 id，则默认使用当前目录实例。若机器上只注册了一个实例，则无论如何都定位到那个实例。

`syncraft server run` 在 daemon 未运行时不会自动拉起 daemon。

`--raw` 不使用 daemon，也不配置 authlib-injector ，只是便于调试的快捷前台启动。

### 终端体验：

- `server console` / `server logs --follow` 会实时打印 Minecraft 实例日志；
- `server console` / `server logs --follow` 时 Ctrl+C 只断开当前连接，**不会影响** Minecraft 实例；
- 要停止服务器请显式执行 `syncraft server stop <id>`，或直接在 Minecraft 实例执行 `stop` 指令；
