# 客户端主题

:::warning 过时的文档
本文档已过时，仅留作修改参考。
:::

服务端可以向客户端下发一套主题包。客户端按内容哈希缓存主题包，同一个哈希只会下载一次；服务端更新主题后，客户端会在下次刷新服务器时自动切换。

主题包是普通文件，但**桌面客户端可以选择性地执行主页脚本**。脚本能力是一个编译特性（`script-home`），只存在于桌面客户端；服务端只负责打包和分发，不解析脚本。因此同一个主题包可以同时提供给开启和未开启该特性的客户端。

任何主题都必须提供完整的 `home.blocks` 回退；未开启特性、脚本缺失或脚本执行失败时，主页仍会正常显示这些区块。

## 配置

在服务器根目录的 `syncraft.toml` 中指向主题目录或主题压缩包：

```toml
[theme]
path = "theme"
```

`path` 相对于 Minecraft 服务器根目录。支持两种形式：

- 目录：目录根部必须含有 `theme.json`，其余文件会按相对路径打包；
- 压缩包：一个 `.zip` 文件，根部必须含有 `theme.json`。

服务端启动或重建 manifest 时会把主题打包为确定性 zip，因此主题内容不变时，哈希也不会变化。

## theme.json

主题包根部的 `theme.json` 同时可能是两种格式：

- **桌面客户端（GPUI）格式**：颜色、排版、字符与 `home.blocks` / `home.script`，见下文「桌面客户端主题」；
- **旧版 Web 主页格式**：`colors` / `fonts` / `home` 字符串，见下文「Web 主页」。

服务端只读取 `name`，其余字段原样打包，所以两种格式都能被接受。

## 桌面客户端主题

桌面客户端的 `theme.json` 以「四色 + 排版 + 字符 + 主页区块」为核心：

```json
{
  "name": "Aurora",
  "colors": { "ground": "211e20", "bar": "555568",
              "signal": "a0a08b", "ink": "e9efec" },
  "layout": { "font_size": 18, "row_height": 30, "home_width": 500,
              "home_inset": 15, "home_key_width": 120, "key_width": 170,
              "control_width": 260, "rule_dashes": 31 },
  "glyphs": { "solid": "█", "dot": "·", "rule": "-",
              "leader": "-", "prompt": ">" },
  "home": {
    "script": "home.js",
    "blocks": [ /* 完整的主页回退内容，与桌面客户端内置格式一致 */ ]
  }
}
```

- `home.blocks` 是**必需的回退**：即使包被同步到没有 `script-home` 特性的客户端，主页也能正常显示；
- `home.script` 是可选的主页脚本路径；字面量 `"builtin"` 使用客户端内嵌脚本（默认主题用它显示一言）；
- 客户端会把包内 `theme.json` 深合并到内置主题上，因此可以只覆盖颜色或只换 Logo。

### 主页脚本

开启 `script-home` 的桌面客户端会在沙箱中执行 `home.script`：

```js
globalThis.home = {
  // 替换某个字符；返回 null 保持原样。只在页面重建时调用。
  char(line, cell, ch, ctx) { return ch; },
  // 填写带 slot 的文本行；客户端约每 45ms 调用一次。
  text(slot, ctx) { return slot === "tagline" ? "..." : null; },
  // 主页点击；返回继续动画的毫秒数。
  click(ctx, x, y) { return 700; },
  // 每帧一次；返回与 ctx.glyphs 等长的 [dx, dy]。
  offsets(ctx) { return ctx.glyphs.map(() => [0, 0]); },
};
```

`text` 用于主题里声明了 `slot` 的文本块：`theme.json` 的 `text` 区块加上
`"slot": "tagline"`，脚本就可以逐帧返回该行的内容。默认主题用两个槽把大标题下面那一行
换成一言（`tagline`）并显示出处（`tagline-source`）：异步请求、逐字打出，每个新字符都会
获得一次打字震颤；换句时先逐字删除出处行，再逐字删除句子。

`ctx` 包含 `now`、客户端快照 `info`、主题排版 `theme`，以及（仅 `offsets`）每个字符的
`glyphs: [{ line, cell, x, y, w, h }]`。客户端另外提供：

```js
syncraft.shake(t, amplitude, frequency, jitter, seed) // -> [dx, dy]
syncraft.request(url)  // 异步 HTTP(S)，返回 id；失败 -1
syncraft.response(id)  // 未完成 null / 成功 string / 失败 false
syncraft.fetch(url)    // 同步 HTTP(S)，4s 超时，最多 1 MiB
syncraft.log(text)
```

**安全边界**：沙箱没有文件系统、模块加载器、环境变量或宿主对象；网络接口拒绝 `file://`，
所以脚本可以访问网络，但不能读取本机文件。`request` 同时最多 8 个请求，读取后立即丢弃；
`offsets` 每次请求最多调用一次，并受循环次数上限约束。

## Web 主页（旧版格式）

```json
{
  "name": "Aurora",
  "colors": {
    "paper": "#f7f7f4",
    "ink": "#141414",
    "muted": "#6b6b6b",
    "rule": "#d8d8d8",
    "track": "#e6e6e6",
    "signal": "#c81e1e",
    "theme": "#141414"
  },
  "fonts": [
    {
      "family": "Aurora Sans",
      "file": "fonts/aurora.woff2",
      "role": "ui",
      "weight": "400"
    },
    {
      "family": "Aurora Display",
      "file": "fonts/aurora-display.woff2",
      "role": "display",
      "weight": "700"
    }
  ],
  "home": "home.html"
}
```

### 颜色

`colors` 的键对应启动器的 CSS 变量，可省略任意项，未配置的颜色保持默认值。

| 键 | 默认值 | 用途 |
|----|--------|------|
| `paper` | `#ffffff` | 纸张 / 背景 |
| `ink` | `#111111` | 前景文字与硬边 |
| `muted` | `#6f6f6f` | 次要文字 |
| `rule` | `#dedede` | 分隔线 |
| `track` | `#e8e8e8` | 进度轨道 |
| `signal` | `#d71920` | 危险操作（退出登录、更换账号等） |
| `theme` | 跟随 `ink` | 品牌强调色 |

### 字体

`fonts` 中每一项都会生成一条 `@font-face`。`file` 是相对主题包根目录的路径。

| 字段 | 说明 |
|------|------|
| `family` | 字体族名称 |
| `file` | 字体文件路径（woff2 / woff / ttf / otf） |
| `role` | `ui`、`display` 或 `data`，默认 `ui` |
| `weight` | 可选，默认 `400`；`400` 与 `"400"` 均可 |
| `style` | 可选，`normal` 或 `italic` |

`role` 决定字体替换启动器的哪一部分：

- `ui`：正文与控件；
- `display`：大标题；
- `data`：路径、版本号等等宽信息。

同一声明可以写多个字体，客户端会按顺序组成回退链。

### 自定义主页

`home` 指向主题包内的 HTML 文件，可以是完整文档，也可以只是一段 HTML 片段。它只会显示在主页的空白画布中，不替换顶栏、底部启动按钮或其它页面。

> 这是旧版 Web 启动器的格式；桌面客户端读取同一字段时，如果它是对象（`{ "script", "blocks" }`）则按桌面主题处理，如果是字符串则忽略。

HTML 里的 CSS、图片、字体等资源直接用相对路径引用即可，无需写进 `theme.json`：

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <link rel="stylesheet" href="css/home.css">
</head>
<body>
  <h1>Aurora</h1>
  <img src="images/hero.webp" alt="">
</body>
</html>
```

```css
/* css/home.css */
body {
  background: url("../images/paper.png") center / cover;
  color: var(--ink);
  font-family: var(--font-display);
}
```

客户端会把包内的相对资源内联到文档中，因此这些文件不需要额外配置，也不会被外部网络访问。颜色与字体的 CSS 变量在主页文档中同样可用。

### 脚本作用域（旧版 Web 主页）

以下限制仅适用于上面描述的 iframe 式 Web 主页；桌面客户端的脚本沙箱见「主页脚本」。

主页可以包含 `<script>`，但脚本被限制在这个 iframe 内：

- iframe 使用 `sandbox="allow-scripts"`，没有 `allow-same-origin`，因此没有稳定的源，也无法读取宿主启动器的 DOM、存储或 Cookie；
- CSP 禁止 `fetch`、XHR、WebSocket 等网络请求（`connect-src 'none'`），脚本不能读取本地文件后再发送出去；
- 本地脚本文件 `js/app.js` 会被内联为 `data:` URL，外部脚本和外部资源不会被加载；
- Tauri 的 IPC 初始化脚本只注入主 frame，主页 iframe 里不存在 `window.__TAURI_INTERNALS__`；
- `iframe`、`object`、`embed`、`base` 与自动刷新仍会被移除；引用包外路径（`..`、绝对路径）不会被解析。

脚本可以使用 `var(--paper)`、`var(--ink)`、`var(--font-ui)` 等主题变量，也可以使用静态内联后的图片和字体。由于 CSP 禁止网络，请把脚本需要的数据直接写进主题包或 HTML。

没有配置 `home` 时，主页保持为空白画布。

## 缓存位置

客户端把解压后的主题包放在游戏目录：

```plain
.minecraft/.syncraft/themes/<hash>/
```

包是不可变的：哈希变了才会下载新的目录。删除该目录即可强制客户端重新获取主题。
