# 文件同步

**文件同步**是 Syncraft 的第一个功能，可以让你以发布更新的形式向客户端同步文件。

## 配置文件同步列表

在 `syncraft.toml` 中配置要同步的文件。

在合适位置插入一个 `[[sync]]` 块，即可定义一条文件同步规格。每个 `[[sync]]` 块形如：

```toml
[[sync]]
source = "some_dir/"  # 服务端的目录或文件
target = "some_dir/"  # 客户端的目录或文件
mode = "minimal"      # 同步模式，见下文

# 可选：仅当 source 是目录时生效
# [sync.dir_filters]
# mod_filter = true
# ignore = ["server-only"]
# preserve = ["server-only/keep.jar"]
```
::: tip 填写的规范
为了避免混淆，我们推荐在文件夹目录后加 `/` ，而在文件后不加。
:::

每个 `[[sync]]` 块表示**“从服务端的 `some_dir` 同步到客户端的 `some_dir`”**，这很直观，但这里仍有一些行为要澄清：

 - 当 `source` 和 `target` 均为文件时，**同步该文件**；
 - 当 `source` 和 `target` 均为目录时，**递归同步目录中的所有内容**；
 - 当 `source` 是文件，而 `target` 是目录时，表示**将文件同步到该目录内**；

::: tip 无后缀名文件
当 `source` 是文件，而 `target` 没有扩展名时，默认认为是最后一种情况。如果确实需要向客户端同步一个无后缀名文件，可以显式指定：

```toml
[[sync]]
source = "list.txt"
target = "config_file"  # 名字没有扩展名，但本意是文件
target_is_dir = false
```
:::

### 同步模式

文件同步模式（`sync[].mode`）定义了同步时的行为。

它填写为一个小写的字符串，可选的模式如下：

| 模式 | 同步文件行为 | 同步目录行为 |
|---|---|---|
| `strict` | 要求哈希值匹配 | 禁止目录内有其他文件 |
| `minimal` | 要求哈希值匹配 | 允许目录内有其他文件 |
| `ifmissing` | 仅要求文件名一致 | 仅要求目录存在 |

**如果服务单的某次更新移除了某些文件（包括 `minimal` 和 `ifmissing` 模式），客户端也会同步移除这些文件。**

如果只是想从客户端删除某些文件，使用顶层键 `forbid`：

```toml
forbid = ["mods/old-client-only-mod.jar"]
```

**这一行必须放在整个 `syncraft.toml` 的顶部（除注释）。**

## 使用 Git 管理更新

syncraft-server 内置了 Git 来管理服务端更新。在 Minecraft 实例目录下运行：

```bash
syncraft git status
```

你可以在输出中看到当前的文件修改状况。在确认无误后，运行：

```bash
# 'syncraft git publish' 的缩略
syncraft publish
```

syncraft-server 将会打开编辑器（默认为 vim），你需要在其中编辑提交信息。

**提交信息将作为更新通告展示在客户端，故不必遵循任何提交信息规范，使服务器成员看明白即可。**

:::info
vim 被普遍预装在类 unix 系统中。修改环境变量 `SYNCRAFT_EDITOR` 来配置使用其他编辑器。
:::
  
**如果想取消提交，将提交信息留空。**关闭编辑器时，所有以 `#` 开头的行将被作为注释忽略，余下内容若非空，syncraft-server 将执行提交操作。

提交后，本次更新将在客户端启动游戏时自动同步到客户端。

## 模组过滤器

Syncraft 的模组过滤器具有较好的泛用性。它通过分析 Mixin 和入口等多种途径判断模组运行环境，无需网络。

模组过滤器会推断每个模组的运行环境，当认为**模组能在客户端运行且有功能**时才允许其同步到客户端。

对某个同步目录启用：

```toml
[[sync]]
source = "mods/"
target = "mods/"
mode = "minimal"

[sync.dir_filters]
mod_filter = true
ignore = ["server-only"]
preserve = ["server-only/keep.jar"]
```

较为重要的行为：

- `ignore` / `preserve` 的路径相对于 `sync[].source`。
- `preserve` 优先于 `ignore`，`ignore` 优先于 `mod_filter` 的自动判断。
- 普通项是精确匹配；`regex:` / `re:` 前缀表示正则匹配。

分析结果置信度不高时，`syncraft publish` 会交互式询问是否同步，并把选择写回 `[sync.dir_filters]` 的 `preserve` / `ignore`。如果选择有误，直接编辑或删除对应条目即可撤回。

当一个目录（假设包含一些模组）已经被同步，此时再打开 `mod_filter`，`syncraft publish` 仍会触发模组过滤器。被过滤掉的模组在此次更新同步时会被客户端以正常方式移除。

::: warning 不可完全相信过滤器
Minecraft 模组的情况复杂程度超乎大多数人的想象，模组过滤器不能保证所有分析结论都正确。

模组过滤器的存在本意是减少需要为每个模组文件分别写一条配置才能区分模组类型的情况。仅对模组过滤器的结果进行修正可以将配置文件控制在合理的长度。

每次 `syncraft publish` 时都会输出当前模组过滤器的所有决定，推荐进行人工核查，错误的条目利用 `ignore` 和 `preserve` 修正。
:::
