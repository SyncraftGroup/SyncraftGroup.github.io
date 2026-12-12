# 指令脚本

指令脚本用于定义一组向 Minecraft 实例发送的游戏内指令。本功能依赖[服务端进程](./process)，指令脚本的配置也在 `process` 配置下。

支持两种类型的指令脚本：`.mcfunction` 和 `.py`。

## 配置

可配置多条指令脚本。以下是一条名为 `save` 的示例指令脚本配置。

```toml
[[process.script]]
name = "save"             # 脚本名；便于从终端手动指定运行
trigger = "manual"        # manual | on_start | on_stop
file = "save.mcfunction"  # 指向的脚本文件
wait = true  # 默认为 true
wait_for = "Saved the game" # 等待 Minecraft 实例输出内容
timeout_secs = 60
```

### 触发器
`trigger` 表示脚本的触发器。可选的触发器如下：

 - `manual`：仅手动触发，如：`syncraft server script testserver save`；
 - `on_start`：Minecraft 实例启动完成后触发；
 - `on_stop`：在 `syncraft server stop <id>` 时运行。daemon 将先运行脚本，再执行 `stop` 指令；

手动触发：

```bash
syncraft server script <id> backup.mcfunction
```

其中 `<id>` 指在 `[process]` 中配置的 Minecraft 实例 id。

### 脚本文件

使用 `file` 项指定一个文件。相对于以下目录：`<Minecraft 实例>/syncraft/scripts`。例如：

 ```text
~/TestServer/syncraft/scripts/
  ├── save.mcfunction
  └── announce.py
```

## `.mcfunction` 脚本

`.mcfunction` 格式来自 [Minecraft 数据包规范](https://zh.minecraft.wiki/w/Java%E7%89%88%E5%87%BD%E6%95%B0?variant=zh-cn)。它本质是一个多行文本文件，每一行被视为一条指令，自上而下逐条执行。

Syncraft 的格式中还支持注释。空行和 `#` 开头的行将被忽略。

```txt
# 保存服务器
save-off
save-all
# 发送提示信息
say backup complete
save-on
```

## `.py` 脚本

`.py` 脚本通过本地 Unix socket 控制指定 Minecraft 实例，可能需要一定 Python 基础才能手动编写。

由于使用了 Python 这一泛用性语言，`.py` 脚本能做的事情显然比 `.mcfunction` 脚本多得多。启停服务器、读取日志、条件判断，并与外界通信……

你需要安装 Python，以及 Syncraft 提供的 Python 包：

```bash
git clone https://github.com/SyncraftGroup/syncraft_script.git
pip install ./syncraft_script
```

::: info 依赖的环境变量
`.py` 脚本依赖以下三个环境变量工作。daemon 在运行 `.py` 脚本时会自动设置这些环境变量。

| 环境变量 | 含义 |
|---|---|
| `SYNCRAFT_SERVER_ID` | 当前服务器 id |
| `SYNCRAFT_SOCKET` | daemon 控制 socket |
| `SYNCRAFT_SERVER_PATH` | Minecraft 服务器目录 |

**鉴于此，推荐通过 syncraft-server 命令来运行 `.py` 脚本。直接使用 Python 运行可能并不方便。**
:::

示例脚本配置：

```toml
[[process.script]]
name = "announce"
trigger = "on_start"  # 随实例启动
file = "announce.py"
wait = false  # 长寿脚本，无需等待，将直接转入后台
```

示例脚本：

```python
from syncraft_script import Server, SyncraftError
from datetime import datetime
import time

server = Server()

def broadcast(message: str):
    """向所有在线玩家广播消息"""
    server.command(f"say [Syncraft] {message}")

def main():
    # 启动公告
    broadcast("服务器管理脚本已启动！")

    last_announcement = 0
    last_save = time.time()

    try:
        while True:
            now = time.time()

            # 每小时发送一次公告
            if now - last_announcement >= 3600:
                current_time = datetime.now().strftime("%H:%M")
                broadcast(f"现在是 {current_time}，祝大家游戏愉快！")
                last_announcement = now

            # 每 30 分钟保存一次世界
            if now - last_save >= 1800:
                server.command(
                    "save-all",
                    wait_for="Saved the game",
                    timeout=60,
                )
                last_save = now

            time.sleep(5)

    except KeyboardInterrupt:
        raise
    except SyncraftError:
        raise

if __name__ == "__main__":
    main()
```
