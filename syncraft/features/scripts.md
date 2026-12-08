# 指令脚本

:::warning 过时的文档
本文档已过时，仅留作修改参考。
:::

指令脚本用于向 Minecraft 服务端发送控制台命令。它们依赖[服务端进程](./process)功能：进程由 syncraft daemon 管理时，脚本才能通过 daemon 的本地 socket 发送 stdin。

## 目录

```text
<Minecraft 目录>/syncraft/scripts/
├── backup.mcfunction
└── announce.py
```

## `.mcfunction`

```text
# 空行和以 # 开头的行会被忽略
save-off
save-all
say backup complete
save-on
```

执行：

```bash
syncraft server script <id> backup.mcfunction
```

## `.py`

Python 脚本通过本地 Unix socket 控制指定服务器：

```bash
pip install ./python
syncraft server script <id> announce.py
```

`syncraft server script` 会设置：

| 环境变量 | 含义 |
|---|---|
| `SYNCRAFT_SERVER_ID` | 当前服务器 id |
| `SYNCRAFT_SOCKET` | daemon 控制 socket |
| `SYNCRAFT_SERVER_PATH` | Minecraft 服务器目录 |

示例：

```python
from syncraft_script import Server

server = Server()
server.command("say hello")
server.command("save-all", wait_for="Saved the game", timeout=60)
```

`syncraft_script.Transport` 是传输层抽象；当前提供 `UnixTransport`，并为以后带鉴权的远程 syncraft 链接保留 `HttpTransport`。

## 触发脚本

在 `syncraft.toml` 中声明：

```toml
[[process.script]]
name = "backup"
trigger = "manual"          # manual | on_start | on_stop | on_crash
file = "backup.mcfunction"
wait_for = "Saved the game"
timeout_secs = 60
```

`server script <id> backup` 会优先匹配该配置，其次在脚本目录查找同名 `.mcfunction` / `.py`。

## 限制

- 需要 daemon 正在运行；
- `.py` 需要可用的 `python3`，并已安装 `syncraft-script`（或手动设置 `PYTHONPATH`）；
- 脚本的输出进入服务器日志，命令完成检测依赖 `wait_for` 文本；
- 目前不提供任意 shell hook；需要 shell 操作时请在服务器目录中自行管理。
